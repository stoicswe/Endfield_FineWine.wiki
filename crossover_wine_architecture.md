# CrossOver Wine Architecture

## Overview

The Endfield_FineWine project implements a custom-patched CrossOver Wine architecture that enables **Arknights: Endfield** to run on Apple Silicon macOS. This architecture combines multiple novel technical solutions to overcome compatibility barriers that previously made this game impossible to run on macOS.

### Key Architectural Components

- **Patched Wine Modules**: Surgical replacement of 3 core Wine modules with anti-cheat compatibility fixes
- **Rosetta 2 Signal Handling**: Two novel bug fixes for macOS-specific exception handling
- **Graphics Translation Pipeline**: DirectX 11 → Metal via DXMT or D3DMetal backends
- **Anti-Cheat Compatibility**: dw-proton patches for ACE kernel driver compatibility
- **Build System**: Custom x86_64-only Wine build with minimal dependencies

## Technical Architecture

### 1. Wine Module Replacement Strategy

Instead of rebuilding the entire CrossOver app, the project implements a **surgical module swap** approach:

```bash

# Swap only 3 critical modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

**Why only 3 modules?**
- All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries
- Reduces compatibility risk and build complexity
- Maintains CrossOver's proprietary components intact

### 2. Rosetta 2 Bug Fixes

#### Fix 1: Multi-byte NOP Exception Handling

**Problem**: VMProtect emits hundreds of thousands of `0F 1F` NOP instructions, but Rosetta 2 incorrectly raises illegal instruction faults on them.

**Solution**: In `dlls/ntdll/unix/signal_x86_64.c`, decode and skip multi-byte NOPs:

```c
static void handle_cet_nop(struct x86_64_context *ctx, uint64_t rip)
{
    if (ctx->cs == 0x1b && ctx->ip >= 0x140000000) {
        // Check for 0F 1F multi-byte NOP
        uint8_t *insn = (uint8_t *)rip;
        if (insn[0] == 0x0F && (insn[1] & 0xF0) == 0x10) {
            // Decode and skip the NOP
            int len = decode_nop_length(insn);
            ctx->ip += len;
            return;
        }
    }
    // Original CET NOP handling...
}
```text

#### Fix 2: Privileged Instruction Classification

**Problem**: ACE kernel driver reads `mov rbx, cr3` as an anti-VM probe. Under Rosetta 2, this generates an invalid opcode fault instead of #GP, causing ACE to abort with "driver error 13."

**Solution**: In `segv_handler`, check for privileged instructions before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`:

```c
static void segv_handler(struct x86_64_context *ctx, int sig, siginfo_t *si, void *ucontext)
{
    // ... existing code ...
    
    // Check if this is a privileged instruction
    if (is_privileged_instr(ctx->ip, ucontext)) {
        deliver_exception(ctx, EXCEPTION_PRIV_INSTRUCTION);
        return;
    }
    
    // Default to illegal instruction
    deliver_exception(ctx, EXCEPTION_ILLEGAL_INSTRUCTION);
}
```javascript

### 3. Anti-Cheat Patch Port (dw-proton)

#### Kernel Module Backports (17 functions)

The following `ntoskrnl.exe` functions were backported to satisfy ACE kernel driver requirements:

```c
// Example: KeAcquireGuardedMutex implementation
NTSTATUS KeAcquireGuardedMutex(PKGUARDED_MUTEX Mutex)
{
    // Guarded mutex implementation for ACE compatibility
    // Handles synchronization primitives expected by ACE-BASE.sys
}

// Example: PsGetProcessImageFileName implementation
NTSTATUS PsGetProcessImageFileName(PEPROCESS Process, PWCHAR Buffer, ULONG BufferLen)
{
    // Returns process image file name for ACE kernel driver
    // Implements anti-cheat kernel service stubs
}
```python

#### KiUser*Dispatcher Int3 Spoof

**Purpose**: Defeat ACE's TenProtect dispatcher hooking by returning controlled breakpoints:

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    const WCHAR *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    if ((wcsstr(name, L"Endfield.exe") || wcsstr(name, L"EM-Win64-Shipping.exe")) ||
        GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", ...))
        return TRUE;
    return FALSE;
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\nint3\nint3\nint3");
}

FARPROC get_proc_address(LPCSTR name)
{

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (!strcmp(name, "KiUserApcDispatcher") ||
         !strcmp(name, "KiUserCallbackDispatcher"))) {
        return (FARPROC)&int3_stub;
    }

# endif

    // ... rest of function
}

# endif

```javascript

#### NtDelayExecution QPC Timing

**Purpose**: Replace relative waits with high-resolution QueryPerformanceCounter spin loops to avoid ACE timing checks:

```c
NTSTATUS NtDelayExecution(BOOL Alertable, PLARGE_INTEGER Delay)
{
    if (Delay->QuadPart < 0) {
        // Negative timeout: use QPC busy-wait
        timeout_t when = -Delay->QuadPart;
        LARGE_INTEGER now, diff;
        
        NtQueryPerformanceCounter(&now, NULL);
        when += now.QuadPart;
        
        for (;;) {
            NtQueryPerformanceCounter(&now, NULL);
            diff = (when - now.QuadPart + 9) / 10; // QPC 100ns → µs
            
            if (diff <= 0) break;
            
            struct timeval tv;
            tv.tv_sec = diff / 1000000;
            tv.tv_usec = diff % 1000000;
            
            if (select(0, NULL, NULL, NULL, &tv) != -1) break;
        }
    }
    // ... handle positive timeouts ...
}
```python

### 4. Graphics Translation Pipeline

#### Backend Selection Architecture

CrossOver supports multiple graphics backends for Endfield:

```bash

# Bottle configuration keys

CX_GRAPHICS_BACKEND=d3dmetal    # DirectX 11/12 → Metal
CX_GRAPHICS_BACKEND=dxmt        # DirectX 11 → Metal (DXMT)
CX_GRAPHICS_BACKEND=dxvk        # DirectX 11 → Vulkan → MoltenVK
```bash

#### Recommended Configuration

```bash

# For optimal performance on Apple Silicon

CX_GRAPHICS_BACKEND=dxmt
WINEMSYNC=1                    # Mach semaphore sync
D3DM_ENABLE_METALFX=1          # DLSS upscaling
```bash

#### Launch Options

```bash

# Direct game launch with DX11 enforcement

./scripts/launch-endfield.sh

# Or explicit wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

## Build Process

### Dependencies

```bash

# Required tools

brew install bison mingw-w64 meson pkg-config

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install
```bash

### Build Script Overview

```bash

# !/bin/bash

# scripts/build-wine.sh - Build patched Wine

# Step 1: Dependencies

./scripts/build-wine.sh deps

# Step 2: Fetch CrossOver Wine source

./scripts/build-wine.sh fetch

# Step 3: Apply patches

./scripts/build-wine.sh apply

# Step 4: Configure (64-bit only, under Rosetta)

./scripts/build-wine.sh configure

# Step 5: Build

./scripts/build-wine.sh build
```bash

### Build Configuration

```bash

# Configure options for minimal 64-bit build

./configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x
```bash

## Module Swap Implementation

### Automated Deployment

```bash

# scripts/swap-into-crossover.sh - Deploy patched modules

./scripts/swap-into-crossover.sh
```bash

### Manual Deployment (for auditing)

```bash

# Copy CrossOver to staging

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap modules with backups

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

## Code Signing and Bundle Integrity

### Signing Process

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Ad-hoc sign the outer bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify signature

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Bundle Identifier Management

```bash

# Change bundle identifier for isolation

defaults write "$APP/Contents/Info.plist" CFBundleIdentifier "com.codeweavers.CrossOvEF"

# Patch launcher templates

# (unpack, modify, re-sign Menu Helper and Bottle Helper)

```javascript

## Performance Characteristics

### Memory Usage Comparison

| Backend | RAM Usage | FPS (M4 Pro) | Notes |
|---------|-----------|-------------|-------|
| DXMT + `-force-d3d11` | 8-12 GB | ~120 FPS | Recommended |
| D3DMetal | ~16 GB | ~60 FPS | Slower but functional |
| DXVK | ~12 GB | ~45-60 FPS | Heavy shader compilation |

### CPU Bottlenecks

- **Rosetta 2 JIT overhead**: Every x86_64 instruction block is translated to ARM64 at runtime
- **Unity IL2CPP main thread**: Extremely hot, pegs at least one core at ~100% sustained
- **Unified memory pressure**: 5-6 GB GPU VRAM competes with system RAM

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution**: Ensure you're using CrossOver 26.3 specifically. The swapped modules must match the build's Wine 11.0 ABI.

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**: Click Cancel (not Move to Trash), then re-run `./scripts/swap-into-crossover.sh`. The script re-seals the bundle with a new ad-hoc signature.

#### Issue: ACE "driver error 13" persists

**Solution**: Verify you're launching the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), not the stock one. Check that all 3 patched modules are present.

#### Issue: Launcher window closes immediately

**Solution**: Use the direct wine path instead of the GUI Start button:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Logging

```bash

# Lightweight logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Wine-specific debugging

WINEDEBUG=+ntoskrnl,+module,+loaddll scripts/launch-endfield.sh
```bash

## Integration with NotProton

### Steam Play Integration

```bash

# Register FineWine in NotProton

./scripts/notproton-register.sh

# Configure Steam

1. Right-click Arknights: Endfield → Properties → Compatibility
2. Check "Force the use of a specific Steam Play compatibility tool"
3. Select "CrossOver 26.3 - Endfield FineWine - Rosetta"
4. Add launch option: `-force-d3d11`
```sql

## License and Attribution

### Project Licensing

- **Original tooling, scripts, documentation**: GNU GPL-3.0-or-later
- **Patches (`patches/` directory)**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights
- **CrossOver, GPTK, game**: User-provided under their own licenses

### Credits

- **dw-proton / Dawn Winery**: Linux ACE/Endfield patches
- **CodeWeavers CrossOver**: Foundation
- **Apple Game Porting Toolkit**: D3DMetal
- **Khronos Group MoltenVK**: Vulkan-on-Metal layer
- **WineHQ Bug 45083**: Prior art framing the Rosetta VMProtect problem

## Future Development

### Planned Improvements

1. **Upstream Rosetta Fixes**: Submit the two signal handling fixes to CodeWeavers
2. **Native ARM64 Support**: Investigate FEX or native arm64 Wine builds
3. **Enhanced Graphics**: Further optimize DXMT performance
4. **Documentation Automation**: Improve build documentation generation

### Research Areas

- ARM64/FEX compatibility for Endfield
- Further ACE kernel driver analysis
- Native macOS graphics integration
- Performance optimization for 16GB Macs

This architecture represents a significant achievement in macOS compatibility, enabling a previously "Installs, Will Not Run" game to achieve near-native performance through careful patching and optimization.

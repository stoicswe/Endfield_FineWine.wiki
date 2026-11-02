# dwproton_ace_patches

## Overview

The **dwproton_ace_patches** page documents the collection of patches derived from the Linux **dw-proton** project that enable **Arknights: Endfield** to run on Apple Silicon macOS under CrossOver Wine. These patches specifically address the **ACE (Anti-Cheat Expert)** anti-cheat system, allowing it to operate on macOS in the same way it does on Windows.

### Why These Patches Are Necessary

Arknights: Endfield's ACE anti-cheat requires specific Windows kernel APIs and system behaviors that are not natively available in CrossOver Wine on macOS. Without these patches, the game would fail during ACE initialization, typically with errors like "driver error 13" or unimplemented function calls in `ntoskrnl.exe`.

## Patch Categories

### 1. Kernel API Backports (`ntoskrnl.exe`)

The dw-proton patches implement stubs for 17 missing kernel functions that ACE depends on:

```c
// Example: PsGetProcessImageFileName implementation
NTSTATUS PsGetProcessImageFileName(
    PEPROCESS Process,
    PWCHAR Buffer,
    ULONG BufferLen
) {
    // Implementation that returns process image name
    // without requiring actual kernel access
}
```javascript

**Key Functions:**
- `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex`
- `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`
- `PsGetThreadProcess`, `PsGetProcessImageFileName`
- `SeLocateProcessImageName`, `PsReferencePrimaryToken`
- `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`
- `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`
- `PsGetContextThread`, `KeCapturePersistentThreadState`

### 2. Dispatcher Spoof (`kernel32.dll`)

ACE's TenProtect shell hooks into `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debuggers. The dw-proton patches spoof these symbols:

```c
// In kernel32/module.c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

static BOOL needs_int3_hack(void) {
    const WCHAR *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    return (!wcsicmp(name, L"Endfield.exe") ||
             (!wcsicmp(name, L"EM-Win64-Shipping.exe")) ||
             GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", ...));
}

# endif

```html

### 3. Timing Compatibility (`ntdll.so`)

ACE performs timing-sensitive checks that require precise wait operations:

```c
// NtDelayExecution replacement using QPC
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

### 4. Rosetta 2 Compatibility Fixes (`signal_x86_64.c`)

Two critical fixes for Rosetta 2 translation issues:

#### Fix 1: Multi-byte NOP Handling

```c
// Handle 0F 1F multi-byte NOPs that Rosetta faults on
case 0x1F:
    // Decode instruction length and skip past it
    // These NOPs have no side effects, so skipping is safe
    rip += decode_nop_length(rip);
    return EXCEPTION_CONTINUE_EXECUTION;
```text

#### Fix 2: Privileged Instruction Classification

```c
// Correctly classify mov cr3 as privileged instruction
if (is_privileged_instr(opcode)) {
    return EXCEPTION_PRIV_INSTRUCTION;
}
return EXCEPTION_ILLEGAL_INSTRUCTION;
```bash

## Technical Architecture

### Patch Application Process

The patches are applied in a specific order during the Wine build process:

```bash

# Build process overview

./scripts/build-wine.sh all          # 1. Build patched Wine (deps → fetch → patch → configure → build)

# Patch application (stage 2)

git apply patches/stage2-dwproton/0001-em-backports.patch
git apply patches/stage2-dwproton/misc/0002-dw.patch
git apply patches/stage2-dwproton/misc/0004.patch
```bash

### Module Swap Architecture

Instead of replacing the entire CrossOver app, the patches surgically swap only three core modules:

```bash

# Swap the 3 patched modules into CrossOver

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

## Implementation Guide

### Prerequisites

```bash

# Required tools and dependencies

brew install bison mingw-w64 meson pkg-config

# Rosetta 2 must be installed

softwareupdate --install-rosetta --agree-to-license

# CrossOver 26.3 must be licensed and installed

```bash

### Building the Patched Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (this applies all patches)

./scripts/build-wine.sh all

# This will:

# 1. Install dependencies

# 2. Fetch CrossOver 26.3 Wine source

# 3. Apply all 24 patches

# 4. Configure for 64-bit only

# 5. Build the patched Wine

```bash

### Deploying to CrossOver

```bash

# Deploy patched modules into CrossOver

./scripts/swap-into-crossover.sh

# This will:

# 1. Create a copy of CrossOver.app

# 2. Swap in the patched modules

# 3. Re-sign the bundle

# 4. Move it to /Applications/CrossOver_Endfield_Patch.app

```bash

### Creating the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# This creates a Windows 11 64-bit bottle with:

# - D3DMetal backend

# - DLSS enabled

# - MSync enabled

```javascript

## Testing and Verification

### Basic Functionality Test

```bash

# Test that the game launches past ACE

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Logging

```bash

# Enable comprehensive debug logging

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh,+process \
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  --debugmsg err+all
```bash

## Performance Considerations

### Memory Usage

The patches impact memory usage in the following ways:

- **ntoskrnl.exe stubs**: Minimal overhead (~1-2 MB)
- **int3 dispatcher spoof**: Negligible impact
- **QPC timing**: Minimal CPU overhead

### CPU Impact

The patches introduce minimal CPU overhead:

```c
// NtDelayExecution QPC implementation
// Busy-waits with high-resolution timing
// No system calls during wait period
```text

## Troubleshooting

### Common Issues

#### Issue: ACE "driver error 13"

**Symptoms:** Game fails during ACE initialization with "driver error 13"

**Solution:** Verify that all three patched modules are loaded:
```bash

# Check if patched modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```bash

#### Issue: White screen after game update

**Symptoms:** Game renders white screen after update

**Solution:** Force DirectX 11 renderer:
```bash

# Launch with DirectX 11

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  -force-d3d11
```bash

#### Issue: Module loading order problems

**Symptoms:** Mods don't load properly

**Solution:** Ensure proper load order by using the chain mechanism:
```bash

# Set up mod chain (see mod-injection documentation)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

## Advanced Configuration

### Custom Bottle Settings

```bash

# Create bottle with custom settings

BACKEND=dxmt MSYNC=1 UPDATE=1 ./scripts/create-bottle.sh
```bash

### Graphics Backend Selection

```bash

# Set graphics backend in bottle configuration

echo "CX_GRAPHICS_BACKEND=dxmt" >> bottle/cxbottle.conf
```bash

## References and Resources

### Related Documentation

- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) - ACE anti-cheat analysis
- [13-working-solution.md](13-working-solution.md) - Complete working solution
- [14-ace-core-regression.md](14-ace-core-regression.md) - ACE-CORE regression fixes
- [graphics-performance.md](graphics-performance.md) - Graphics backend configuration

### Upstream Projects

- **dw-proton (Dawn Winery)** - Original ACE patches for Linux
- **WineHQ Bug 45083** - Rosetta VMProtect problem reference
- **3Shain/dxmt** - DXMT graphics backend with NGX fix

### Build Scripts

- `scripts/build-wine.sh` - Main build script
- `scripts/swap-into-crossover.sh` - Module deployment script
- `scripts/create-bottle.sh` - Bottle creation script

## License and Attribution

The dw-proton patches are derived from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. This repository maintains the patches under the **LGPL-2.1-or-later** license (Wine's license).

```markdown
Patches (`patches/`):
- These are modifications to Wine, so they remain LGPL-2.1-or-later
- The `stage2-dwproton/` patches originate from the dw-proton project
- Upstream authors' rights are preserved
```text

## Future Development

### Planned Enhancements

1. **ACE-CORE Integration** - Complete support for the newer ACE-CORE driver
2. **Native ARM64 Support** - Port patches for future native arm64 CrossOver builds
3. **Graphics Optimization** - Further improvements to DXMT and D3DMetal performance
4. **Mod Loader Integration** - Full support for XXMI/EFMI modding framework

### Research Areas

- Rosetta 2 timing precision improvements
- ACE driver integrity verification emulation
- Cross-platform patch compatibility

## Conclusion

The dwproton_ace_patches provide a comprehensive solution for running Arknights: Endfield on Apple Silicon macOS. By porting the Linux dw-proton ACE patches to CrossOver's Wine build, this project enables the game's anti-cheat system to operate correctly on macOS while maintaining compatibility with the existing graphics stack and mod loading infrastructure.

The patches are minimal, focused, and maintain the principle of "surgical module replacement" — only modifying the three core Wine modules needed to satisfy ACE's requirements, leaving all other functionality intact.

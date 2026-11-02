# dwproton_ace_patches — How It Works

## Overview

The **dwproton_ace_patches** page documents the anti-cheat compatibility patches that enable Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine. These patches are essential because the game's ACE (Anti-Cheat Expert) anti-cheat system requires specific Windows kernel APIs that standard Wine doesn't implement.

## Why These Patches Are Necessary

### ACE Architecture Overview

ACE (Anti-Cheat Expert) is Tencent's anti-cheat system that combines:
- **User-mode components** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`)
- **Kernel driver** (`ACE-BASE.sys`) with Windows kernel API dependencies

When running under Wine/CrossOver:
- The real Windows kernel driver cannot be loaded
- ACE's user-mode components still initialize but require Wine to provide kernel API stubs
- Without these patches, ACE fails with "driver error 13" or similar messages

### The Problem

The game attempts to load ACE during initialization, which:
1. Calls unimplemented `ntoskrnl.exe` functions (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`)
2. Probes for Wine-specific environment indicators
3. Performs timing checks sensitive to sleep granularity

Without patches, the game either:
- Fails to launch with unimplemented function errors
- Crashes with ACE driver errors
- Enters infinite loops during exception handling

## Patch Categories

### 1. Kernel API Backports (em-backports)

**Purpose**: Provide Wine implementations of Windows kernel functions that ACE calls

**Key Functions Implemented**:
- `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` - Mutex primitives
- `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsGetThreadProcess` - Process metadata
- `SeLocateProcessImageName`, `PsReferencePrimaryToken` - Security functions
- `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback` - Bug check handling
- `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges` - Memory management
- `PsGetContextThread`, `KeCapturePersistentThreadState` - Thread tracking

**Implementation Details**:
```c
// Example: PsGetProcessImageFileName implementation
NTSTATUS PsGetProcessImageFileName(
    PEPROCESS Process,
    PWCHAR Buffer,
    ULONG BufferLen)
{
    // Wine-specific implementation that extracts process image name
    // from Wine's internal process tracking
}
```text

### 2. KiUserDispatcher Int3 Spoof (kernel32.dll)

**Purpose**: Defeat ACE's environment detection by spoofing dispatcher entry points

**Mechanism**:
- ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress`
- These are used by ACE to detect debugger presence and intercept APC/callbacks
- The patch returns a 4-byte `int3` (`0xCC`) stub instead of real dispatcher addresses

**Code Implementation**:
```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    if ((p = wcsrchr(name, '/')) || (p = wcsrchr(name, '\\')))
        name = p + 1;
    return (!wcsicmp(name, L"Endfield.exe")) ||
           (!wcsicmp(name, L"EM-Win64-Shipping.exe")) ||
           (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)) && _wtoi(env) == 1);
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\nint3\nint3\nint3");
}

BOOL get_proc_address(LPCSTR name, FARPROC *addr)
{
    if (needs_int3_hack() &&
        (!strcmp(name, "KiUserApcDispatcher") || !strcmp(name, "KiUserCallbackDispatcher")))
    {
        *addr = (FARPROC)&int3_stub;
        return TRUE;
    }
    // ... rest of function
}

# endif

```javascript

### 3. NtDelayExecution QPC Timing (ntdll.so)

**Purpose**: Replace relative waits with high-resolution QueryPerformanceCounter spin loops

**Problem**: ACE performs timing checks sensitive to sleep granularity. Standard Wine `NtDelayExecution` uses coarse-grained sleeps that can trigger ACE timeouts.

**Solution**: Busy-wait using QPC for high-resolution timing

```c
NTSTATUS NtDelayExecution(BOOL Alertable, PLARGE_INTEGER Delay)
{
    if (Delay->QuadPart < 0) {
        timeout_t when = -Delay->QuadPart, diff;
        LARGE_INTEGER now;
        NtQueryPerformanceCounter(&now, NULL);
        when += now.QuadPart;
        
        for (;;) {
            struct timeval tv;
            NtQueryPerformanceCounter(&now, NULL);
            diff = (when - now.QuadPart + 9) / 10; /* QPC 100ns ticks → µs */
            if (diff <= 0) break;
            tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
            if (select(0, NULL, NULL, NULL, &tv) != -1) break;
        }
    }
    // ... rest of function
}
```javascript

## Technical Implementation Details

### Rosetta 2 Compatibility Fixes

The patches include two critical Rosetta 2 bug fixes:

#### Fix 1: Multi-byte NOP Handling

**Problem**: VMProtect emits hundreds of thousands of `0F 1F` NOPs. Rosetta 2 raises illegal instruction faults on some forms of these NOPs.

**Solution**: In `segv_handler`, decode NOP length and advance RIP past instruction:
```c
case 0x1F: // Multi-byte NOP
{
    UINT8 opcode = fetch_opcode(rip);
    if (opcode == 0x1F) {
        // Decode modrm, SIB, displacement to get instruction length
        UINT32 len = decode_nop_length(rip);
        rip += len;
        continue; // Skip to next instruction
    }
    break;
}
```text

#### Fix 2: Privileged Instruction Classification

**Problem**: ACE's `mov rbx, cr3` anti-VM probe generates different exceptions under Rosetta vs. real x86.

**Solution**: Check instruction privilege before delivering exception:
```c
if (is_privileged_instr(opcode)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
} else {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
}
```bash

### Module Swap Architecture

The patches are deployed through a surgical module replacement strategy:

```bash

# Swap the three core modules into CrossOver

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Graphics Backend Considerations

The patches work with all CrossOver graphics backends:

| Backend | Compatibility | Notes |
|---------|---------------|-------|
| **D3DMetal** | ✅ Works | Uses GPTK4/D3DMetal 4 for best performance |
| **DXMT** | ✅ Works | Independent of D3DMetal payload, GPTK4 optional |
| **DXVK** | ⚠️ Partial | Heavy shader compilation, EFMI injection fails |
| **DirectX 12** | ❌ Broken | `vkd3d` can't compile DXIL shaders |

## Build and Deployment Process

### Prerequisites

```bash

# Required tools

brew install bison mingw-w64 meson pkg-config

# Rosetta 2 must be active

softwareupdate --install-rosetta --agree-to-license

# CrossOver 26.3 (required for Wine 11.0 ABI compatibility)

```bash

### Build Steps

```bash

# 1. Clone repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build patched Wine

./scripts/build-wine.sh all  # ~20-60 minutes

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create bottle and install game

./scripts/create-bottle.sh

# 5. Install Gryphline launcher

# (via CrossOver GUI or command line)

```bash

### Verification

After deployment, verify the patches are active:

```bash

# Check that patched modules are loaded

$CX/bin/wine --bottle "Arknights Endfield" --debugmsg +module Endfield.exe

# Expected output includes:

# lib/wine/x86_64-unix/ntdll.so (with Rosetta fixes)

# lib/wine/x86_64-windows/kernel32.dll (with int3 spoof)

# lib/wine/x86_64-windows/ntoskrnl.exe (with em-backports)

```bash

## Advanced Configuration

### Graphics Backend Selection

```bash

# Set backend in bottle configuration

# Options: d3dmetal, dxmt, dxvk

cxbottle.conf:
CX_GRAPHICS_BACKEND=dxmt
WINEMSYNC=1
```bash

### Launch Options

```bash

# Launch with DirectX 11 (recommended)

$CX/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  -force-d3d11

# Direct game launch (unsupported but available)

$CX/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Debug Logging

```bash

# Enable comprehensive debug logging

$CX/bin/wine --bottle "Arknights Endfield" \
  --debugmsg err+all,+ntoskrnl,+module,+loaddll \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Troubleshooting

### Common Issues and Solutions

#### Issue: "Driver error 13"

**Cause**: ACE driver initialization failure  
**Solution**: Ensure all three patched modules are loaded correctly

#### Issue: White screen after game update

**Cause**: Game reset to DirectX 12 renderer  
**Solution**: Launch with `-force-d3d11` or select "Launch with DirectX 11" in launcher

#### Issue: Black window with mod loader

**Cause**: Module name collision (`d3d11.dll` resolution)  
**Solution**: Apply `d3d11=n,b` override or use `[System] proxy_d3d11` chain

#### Issue: Performance degradation

**Cause**: Incompatible graphics backend  
**Solution**: Use DXMT with `-force-d3d11` for best performance

### Diagnostic Commands

```bash

# Check loaded modules

$CX/bin/wine --bottle "Arknights Endfield" --debugmsg +module Endfield.exe

# Check for unimplemented functions

$CX/bin/wine --bottle "Arknights Endfield" --debugmsg +ntoskrnl Endfield.exe

# Check graphics backend

$CX/bin/wine --bottle "Arknights Endfield" --debugmsg +process Endfield.exe
```bash

## Integration with Other Tools

### CXPatcher Compatibility

The patches can be combined with CXPatcher/Procyon for graphics upgrades:

```bash

# Apply both ACE patches and GPTK4 graphics

./scripts/swap-into-crossover.sh    # ACE patches
GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh  # GPTK4
```bash

### NotProton Integration

For Steam Play compatibility:

```bash

# Register FineWine in NotProton

./scripts/notproton-register.sh

# Launch via Steam with compatibility tool

# Select "CrossOver 26.3 - Endfield FineWine - Rosetta"

# Add launch option: -force-d3d11

```sql

## Performance Considerations

### Memory Usage

- **D3DMetal**: ~16 GB RAM (with GPTK4: ~8-12 GB)
- **DXMT**: ~8-12 GB RAM (recommended for 16 GB Macs)
- **Vulkan**: ~6-8 GB RAM (best memory efficiency)

### Frame Rate Targets

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro (24 GB+) | DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core) | Custom; D3DMetal or DXMT — cap 60 FPS | ~45-60 FPS |
| 16 GB Macs | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45-60 FPS |

## License and Attribution

### Project Licensing

- **Original tooling, scripts, documentation**: GNU GPL-3.0-or-later
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights
- **CrossOver, Wine, GPTK, game**: User-provided under their own licenses

### Credits

- **dw-proton / Dawn Winery** — Linux ACE/Endfield patches
- **CodeWeavers CrossOver** — Foundation build on Wine
- **Apple Game Porting Toolkit** — D3DMetal
- **Khronos Group MoltenVK** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — Prior art for Rosetta VMProtect problem

## Further Reading

### Related Documentation

- [installation.md](installation.md) — Complete setup guide
- [graphics-performance.md](graphics-performance.md) — Graphics backend details
- [technical.md](technical.md) — Technical architecture deep dive
- [troubleshooting.md](troubleshooting.md) — Common issues and solutions
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Performance on memory-constrained Macs

### Research Sources

- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) — ACE anti-cheat analysis
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) — dw-proton patches inventory
- [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) — CrossOver Wine architecture
- [04-building-crossover-wine.md](04-building-crossover-wine.md) — Building CrossOver Wine from source
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) — Swapping modules into CrossOver

## Conclusion

The dwproton_ace_patches page provides comprehensive documentation for implementing anti-cheat compatibility patches that enable Arknights: Endfield to run on Apple Silicon macOS. These patches solve three critical problems:

1. **Rosetta 2 signal handling bugs** that cause VMProtect/TenProtect crashes
2. **ACE kernel API requirements** that Wine doesn't implement
3. **Graphics backend compatibility** for optimal performance

The patches are surgically applied through module replacement, maintaining compatibility with CrossOver's architecture while providing the necessary functionality for ACE to operate correctly. The result is a near-native macOS gaming experience with frame rates up to 120 FPS on capable hardware.

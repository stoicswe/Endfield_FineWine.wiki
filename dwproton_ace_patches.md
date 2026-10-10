# dwproton ACE Patches — Endfield Anti-Cheat Compatibility

## Overview

The **dwproton ACE patches** are a critical component of the Endfield_FineWine project that enable Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine. These patches address the anti-cheat system that previously prevented the game from launching on macOS.

### Why These Patches Are Necessary

Endfield's anti-cheat system (ACE - Anti-Cheat Expert) requires Windows kernel APIs and environment checks that standard Wine doesn't implement. Without these patches, Endfield would fail during the anti-cheat initialization phase, typically with errors like:

- `unimplemented function ntoskrnl.exe.<function>, aborting`
- `driver error 13` (ACE driver verification failure)
- Environment detection failures

The dwproton patches were originally developed for Linux Proton compatibility and have been adapted for macOS CrossOver to solve the same fundamental problem: making ACE work under Wine.

## Patch Architecture

The dwproton ACE patches consist of three main components that work together to satisfy ACE's requirements:

### 1. ntoskrnl.exe Kernel Backports (17 functions)

**Purpose:** ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) using standard NT kernel exports. These patches implement or stub the missing functions that ACE expects.

**Key Functions Implemented:**
- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`
- Security functions: `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- Memory/thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

**Implementation Details:**
```c
/* Example from patches/stage2-dwproton/ntoskrnl.exe/ntoskrnl.c */
NTSTATUS NTAPI PsGetProcessImageFileName(
    PEPROCESS Process,
    PWCHAR Buffer,
    ULONG BufferSize)
{
    /* Implementation that satisfies ACE's kernel driver calls */
}
```python

### 2. kernel32.dll KiUser*Dispatcher Int3 Spoof

**Purpose:** ACE's TenProtect (tpshell) component hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debuggers and intercept dispatchers. This patch spoofs these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

**Technical Details:**
- **Guarded by `#ifdef __x86_64__`** - only applies to x86_64 Wine builds (Rosetta 2)
- **Process-specific**: Only activates for `Endfield.exe` or `EM-Win64-Shipping.exe`
- **Environment-controllable**: Can be enabled via `PROTON_ENABLE_INT3_HACK=1`
- **Four-byte breakpoint**: Returns `int3` (`0xCC`) to satisfy ACE's anti-debug checks

```c
/* From patches/stage2-dwproton/dlls/kernel32/module.c */

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    /* Check process name and environment variable */
    if ((wcsicmp(name, L"Endfield.exe") == 0) ||
        (wcsicmp(name, L"EM-Win64-Shipping.exe") == 0) ||
        (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", ...) == 1)
        return TRUE;
    return FALSE;
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\nint3\nint3\nint3");
}

if (needs_int3_hack() &&
    (strcmp(function, "KiUserApcDispatcher") == 0 ||
     strcmp(function, "KiUserCallbackDispatcher") == 0))
{
    return (FARPROC)&int3_stub;
}

# endif

```html

### 3. ntdll.so NtDelayExecution QPC Timing

**Purpose:** ACE performs timing checks sensitive to sleep granularity. This patch replaces relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops to avoid anti-cheat timeouts.

**Implementation:**
```c
/* From patches/stage2-dwproton/dlls/ntdll/unix/sync.c */
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10; /* QPC 100ns → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```bash

## Integration with CrossOver

### Build Process

The patches are applied to a custom-built Wine that targets CrossOver 26.3:

```bash

# Build the patched Wine

./scripts/build-wine.sh all  # deps → fetch → patch → configure → build

# Apply dwproton patches (stage2)

git apply patches/stage2-dwproton/

# Apply macOS-specific Rosetta fixes (stage1)

git apply patches/stage1-macos/
```text

### Module Swapping

Only three core modules are swapped into CrossOver:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### RPATH Dependency Management

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` for graphics backend configuration. The patched `ntdll.so` requires proper `LC_RPATH` injection:

```bash

# Add rpath for CrossOver's lib64 dependencies

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    build/wine-build64/dlls/ntdll/ntdll.so
```bash

## Technical Architecture

### Two-Stage Problem Resolution

The Endfield launch process involves two distinct stages:

1. **Stage 1: Protector Compatibility**
  - VMProtect/TenProtect ("tpshell") exception handling
  - Rosetta 2 NOP rejection (`0F 1F` multi-byte NOPs)
  - Privileged instruction misclassification (`mov cr3`)

2. **Stage 2: ACE Anti-Cheat Compatibility**
  - Kernel driver API emulation
  - Environment detection spoofing
  - Timing check bypass

### Rosetta 2 Bug Fixes (Stage 1)

Two novel Rosetta 2 signal handling fixes were discovered during this project:

#### Bug 1: Multi-byte NOP Fault

- **Problem:** VMProtect emits hundreds of thousands of `0F 1F` NOPs; Rosetta 2 raises illegal-instruction faults on some forms
- **Fix:** Decode instruction length and skip past the instruction in `segv_handler`
- **Location:** `dlls/ntdll/unix/signal_x86_64.c`

#### Bug 2: Privileged Instruction Misclassification

- **Problem:** ACE's `mov rbx, cr3` anti-VM probe generates invalid opcode fault under Rosetta 2 instead of #GP
- **Fix:** Inspect faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`
- **Location:** `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`

## Usage and Configuration

### Environment Variables

```bash

# Enable int3 hack (if needed)

export PROTON_ENABLE_INT3_HACK=1

# Set Windows version for ACE compatibility

# (via winecfg or registry: HKCU\Software\Wine)

```yaml

### Bottle Configuration

The patches work with the standard `Arknights Endfield` bottle configuration:

```ini

# cxbottle.conf

"Graphics" = "d3dmetal"  # or "dxmt", "dxvk"
"WINEMSYNC" = "1"
"D3DM_ENABLE_METALFX" = "1"
```bash

### Launch Options

```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# Or direct invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Performance Considerations

### Timing Impact

The QPC-based `NtDelayExecution` implementation has minimal performance impact:

- **Busy-wait loops** only activate for negative timeouts
- **QPC frequency** is typically 10-100MHz on modern systems
- **Fallback to `select()`** for longer delays reduces CPU usage

### Memory Usage

The patches add minimal memory overhead:
- **ntoskrnl.exe**: ~50KB (stub implementations)
- **kernel32.dll**: ~20KB (int3 stub + logic)
- **ntdll.so**: ~30KB (Rosetta fixes + QPC timing)

## Troubleshooting

### Common Issues

#### Issue: Game launches but ACE fails with "driver error 13"

**Cause:** Missing ntoskrnl.exe backports or int3 hack not active
**Solution:** Verify patches are applied and process name matches

#### Issue: Rosetta 2 NOP rejection

**Cause:** Multi-byte NOP handling not fixed
**Solution:** Ensure stage1 patches are applied

#### Issue: Graphics backend not loading

**Cause:** ntdll.so missing rpath for lib64 dependencies
**Solution:** Re-run swap script with proper rpath injection

### Debug Logging

Enable comprehensive logging for ACE-related issues:

```bash

# Full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Wine-specific debugging

WINEDEBUG=+seh,+ntoskrnl,+module ./scripts/launch-endfield.sh
```python

## Compatibility Notes

### Architecture Requirements

- **x86_64 Wine required**: The int3 hack is `#ifdef __x86_64__`
- **Rosetta 2 mandatory**: Patches rely on Rosetta 2's x86_64→arm64 translation
- **CrossOver 26.3**: Required for matching Wine ABI

### Future Considerations

- **Native arm64 CrossOver**: The int3 hack will not compile in native arm64 builds
- **macOS version updates**: Rosetta 2 may change in future macOS versions
- **ACE updates**: Game updates may require additional patches

## References

- [dw-proton (Dawn Winery)](https://dawn.wine/) — Original Linux ACE/Endfield patches
- [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) — Rosetta VMProtect problem
- [GE-Proton Issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) — Endfield anti-cheat investigation
- [Patches Stage 2](patches/stage2-dwproton/) — dwproton patch collection
- [Patches Stage 1](patches/stage1-macos/) — macOS-specific Rosetta fixes

## License and Attribution

- **Scripts and Documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **dw-proton**: Retained upstream authors' rights
- **CrossOver**: Proprietary, licensed from CodeWeavers

The dwproton ACE patches enable Endfield to run on Apple Silicon macOS by providing the necessary compatibility layer for the anti-cheat system, making it possible to bypass the "Installs, Will Not Run" barrier that previously existed.

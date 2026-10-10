# dwproton ACE Patches

The dw-proton ACE patches are the core compatibility fixes that enable Arknights: Endfield to run under Wine/CrossOver by addressing the game's anti-cheat requirements. These patches implement necessary Windows kernel functionality and work around anti-cheat detection mechanisms without modifying game logic or bypassing protections.

## Overview

Endfield's ACE (Anti-Cheat Expert) anti-cheat system requires specific Windows kernel functions and performs environment checks that stock Wine doesn't provide. The dw-proton project (Dawn Winery) developed patches to implement these missing components, allowing the game's user-mode anti-cheat components to initialize successfully.

These patches do **not** bypass or disable anti-cheat; they provide the necessary compatibility layer for ACE to function properly in the Wine environment, similar to how Valve's Proton enables anti-cheat functionality on Linux.

## Patch Families

The dw-proton ACE solution consists of two main patch families:

### 1. ntoskrnl.exe Backports (em-backports)

These patches implement or stub 18 Windows NT kernel functions that ACE's kernel driver (`ACE-BASE.sys`) expects to find in `ntoskrnl.exe`:

| Function | Implementation Status | Purpose |
|----------|----------------------|---------|
| `KeAcquireGuardedMutex` | Implement | Synchronization primitive for protected memory access |
| `KeReleaseGuardedMutex` | Implement | Synchronization primitive for protected memory access |
| `PsGetProcessSessionId` | Implement | Retrieves the session ID of a process |
| `PsGetProcessCreateTimeQuadPart` | Implement | Gets process creation time |
| `PsGetThreadProcess` | Implement | Retrieves the process associated with a thread |
| `KeRegisterBugCheckCallback` | Stub | Registers bug check (crash) callbacks |
| `KeRegisterBugCheckReasonCallback` | Stub | Registers bug check reason callbacks |
| `KeDeregisterBugCheckReasonCallback` | Stub | Deregisters bug check reason callbacks |
| `MmGetVirtualForPhysical` | Semi-stub | Converts physical to virtual memory addresses |
| `PsGetProcessImageFileName` | Implement | Gets the executable name of a process |
| `SeLocateProcessImageName` | Implement | Locates process image name in system memory |
| `PsReferencePrimaryToken` | Implement | References a process's primary access token |
| `PsGetContextThread` | Implement | Gets the context of a thread |
| `create_process_object` fix | Fix | Corrects process object creation |
| `SeLocateProcessImageName` follow-up | Fix | Additional process image name resolution |
| `KeCapturePersistentThreadState` | Stub | Captures persistent thread state |
| `MmGetPhysicalMemoryRanges` | Implement | Retrieves physical memory ranges |
| `PsGetProcessPeb` | Implement | Gets the Process Environment Block |

These functions are essential for ACE's kernel driver to interact with the Windows kernel subsystem. Without them, ACE fails during initialization with "unimplemented function" errors.

### 2. Miscellaneous Hacks (misc-dw)

These patches address specific anti-cheat detection and timing issues:

| Patch | Author | Purpose | Architecture |
|-------|--------|---------|--------------|
| `mmdevapi` allow winealsa | dw | ALSA driver under env flag | Portable |
| **int3-stub spoof** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ x86_64 only |
| **gate the int3 hack** | NelloKudo | Limit to Endfield procs + env override | ⚠️ x86_64 only |
| **`NtDelayExecution` QPC** | Etaash Mathamsetty | Timing-sensitivity fix | Portable |
| `wdfldr.sys` stub dll | dw | Windows Driver Framework loader stub | Portable |
| `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | Portable |
| `wdfldr.sys` populate `WdfDriverMiniportUnload` | dw | WDF table | Portable |
| `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | Portable |
| HACK `kernelbase` delay return | dw | Timing HACK (process-gated) | Portable |
| `ntdll` stop unwinding on access violation | dw | AV unwind fix | Portable |
| HACK `winex11` skip overlay windows | dw | Overlay | Portable (X11-only) |

#### Key Patches Explained

**int3-stub spoof of `KiUser*Dispatcher`**
This is the most Endfield-specific patch. ACE uses `GetProcAddress` to resolve `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to install hooks or probe the environment. The patch returns a naked `int3` (`0xCC`) breakpoint instruction instead of the real dispatcher addresses, satisfying ACE's checks without exposing actual dispatcher locations.

The patch is guarded by `#ifdef __x86_64__` and gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, with optional forcing via `PROTON_ENABLE_INT3_HACK=1`.

**`NtDelayExecution` via QPC**
ACE performs timing-sensitive operations that require high-resolution waits. This patch replaces standard relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops, preventing anti-cheat timeouts caused by Wine's timing differences.

**Windows Driver Framework (WDF) stubs**
ACE's kernel driver (`ACE-BASE.sys`) binds against the WDF loader. These stubs provide the minimal WDF interface expected by the driver, allowing it to initialize without requiring a real Windows kernel driver.

## How These Patches Work Together

When Endfield launches under the patched Wine:

1. **Protector bypass**: The VMProtect/TenProtect layer (`EndfieldBase.dll`) executes without triggering infinite exception loops (handled by separate Rosetta 2 fixes in this project)
2. **ACE initialization**:
  - The int3 stub satisfies ACE's dispatcher hooking/environment probing
  - The ntoskrnl.exe backports provide the kernel functions ACE's driver expects
  - The QPC timing fix prevents ACE from detecting timing anomalies
  - The WDF stubs allow ACE's kernel driver to initialize
3. **Game execution**: Once ACE is satisfied, the game proceeds to initialize Unity engine and begin rendering

## Architecture Considerations

### x86_64 Requirement

The int3 dispatcher spoof patch is guarded by `#ifdef __x86_64__`, meaning it only compiles into x86_64 Wine builds. This project uses an x86_64 CrossOver build running under Rosetta 2 on Apple Silicon, satisfying this requirement.

A native arm64 CrossOver build would not include this patch, which may be essential for ACE functionality. The project maintains compatibility with current CrossOver versions while monitoring the platform's evolution toward native arm64.

### CrossOver Integration

These patches are applied to CrossOver's Wine 11.0 source before building. The build process creates a minimal 64-bit-only Wine (avoiding the need for `win32on64` support since Endfield is 64-bit only), and only three core modules are swapped into CrossOver:
- `ntdll.so` (Rosetta 2 fixes + QPC timing)
- `kernel32.dll` (int3 dispatcher spoof)
- `ntoskrnl.exe` (17 kernel function backports)

This surgical approach preserves CrossOver's graphics stack (D3DMetal/DXMT) and other components while providing only the necessary anti-cheat compatibility fixes.

## Related Documentation

- [How It Works Overview](../README.md#how-it-works-summary) - High-level architecture diagram
- [Rosetta 2 Fixes](../project-information/12-stage1-protector-fault.md) - Details on the VMProtect/TenProtect compatibility fixes
- [Technical Architecture](../technical.md) - Deep dive into the implementation
- [Installation Guide](../installation.md) - Step-by-step setup instructions
- [Troubleshooting](../troubleshooting.md) - Common issues and solutions

## Building the Patches

The dw-proton ACE patches are applied during the Wine build process:

```bash

# After fetching Wine source

./scripts/build-wine.sh apply  # Applies all 24 patches including dw-proton ACE patches
```bash

See [Building CrossOver Wine](../project-information/04-building-crossover-wine.md) for complete build details.

## License

The dw-proton ACE patches are licensed under LGPL-2.1-or-later, consistent with Wine's licensing. They cannot be relicensed under MIT as they are direct modifications to Wine source code. See [patches/README.md](../patches/README.md) for provenance and licensing details.

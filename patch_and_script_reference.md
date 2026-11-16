# Patch & Script Reference

Complete reference for all patches, scripts, and build artifacts in the Endfield_FineWine project. This document serves as the technical index for the compatibility layer that enables **Arknights: Endfield** on Apple Silicon macOS via CrossOver Wine.

---

## Table of Contents

- [Patch Inventory](#patch-inventory)
- [Script Reference](#script-reference)
- [Build Artifacts](#build-artifacts)
- [Module Swap Architecture](#module-swap-architecture)
- [Patch Application Order](#patch-application-order)
- [Cross-Reference Index](#cross-reference-index)

---

## Patch Inventory

All patches are organized by stage and target module. Patches in `patches/x64/` target the x86_64 Wine build (CrossOver 26.3, Wine 11.0). Patches in `patches/ARM/` target the ARM64 CrossOver Preview build.

### Stage 1 — macOS/Rosetta Fixes (`patches/x64/stage1-macos/`)

These are **novel discoveries** fixing Rosetta 2 CPU exception handling bugs. Both reside in `dlls/ntdll/unix/signal_x86_64.c`.

| Patch File | Function | Description |
|------------|----------|-------------|
| `0001-ntdll-Add-0F-1F-NOP-skip-in-handle_cet_nop.patch` | `handle_cet_nop()` | Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly faults on (EXC_BAD_INSTRUCTION). VMProtect/TenProtect emits these pervasively (100k+ per launch). |
| `0002-ntdll-Deliver-PRIV_INSTRUCTION-for-mov-cr3.patch` | `segv_handler()` | When a privileged instruction (`mov reg, cr3`) faults, delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE kernel driver uses `mov rbx, cr3` as anti-VM probe; Rosetta mis-classifies the fault. |
| `0003-ntdll-Add-debug-trace-for-illegal-instruction.patch` | `segv_handler()` | Optional debug `ERR` line logging illegal instruction faults (fires 0× in production). Remove for release builds. |
| `0004-ntdll-Fix-RIP-advance-for-0F-1F-with-SIB.patch` | `handle_cet_nop()` | Correctly decodes SIB byte and displacement for `0F 1F` NOP length calculation. |
| `0005-ntdll-Handle-0F-1F-in-segv_handler-directly.patch` | `segv_handler()` | Fast-path check for `0F 1F` before falling through to CET NOP handler. |
| `0006-ntdll-Add-is_privileged_instr-check.patch` | `segv_handler()` | Uses Wine's existing `is_privileged_instr()` to detect `mov cr3` and other privileged opcodes. |
| `0007-ntdll-Fix-exception-code-for-privileged-fault.patch` | `segv_handler()` | Maps privileged instruction faults to `STATUS_PRIVILEGED_INSTRUCTION` (0xC0000096). |
| `0008-ntdll-Add-Rosetta-specific-fault-path.patch` | `segv_handler()` | Guards both fixes under `#ifdef __x86_64__` — only active on x86_64 builds (Rosetta). |
| `0009-winemac-Add-DwmEnableBlurBehindWindow-support.patch` | `macdrv_SetLayeredWindowAttributes()` | Enables per-pixel alpha for QtWebEngine launcher windows (fixes black margin). |
| `0010-winemac-Make-WineMetalView-non-opaque.patch` | `WineMetalView` | Sets `wantsLayer=YES`, `layerContentsRedrawPolicy=onSetNeedsDisplay`, clears `opaque`. |
| `0011-win32u-Reuse-client-surfaces-on-swapchain-recreation.patch` | `NtUserCreateWindowEx()` | Prevents white screen on DXMT when resolution/V-Sync changes by reusing client surfaces. |

> **Source:** [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) · [13-working-solution.md](project-information/13-working-solution.md) · [16-launcher-black-margin.md](project-information/16-launcher-black-margin.md)

---

### Stage 2 — dw-proton ACE Port (`patches/x64/stage2-dwproton/`)

Ported from **dw-proton (Dawn Winery)** release `11.0-7` (commit `b816be489`). These enable the ACE anti-cheat to initialize under Wine.

#### em-backports (`em-backports/`) — `ntoskrnl.exe` Kernel Stubs

| Patch | Function | Type | Purpose |
|-------|----------|------|---------|
| `0001` | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire for ACE driver synchronization |
| `0002` | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| `0003` | `PsGetProcessSessionId` | Implement | Process session ID query |
| `0004` | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time (high-res) |
| `0005` | `PsGetThreadProcess` | Implement | Thread → owning process |
| `0006` | `KeRegisterBugCheckCallback` | Stub | Bug check callback registration |
| `0007` | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callback |
| `0008` | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister reason callback |
| `0009` | `MmGetVirtualForPhysical` | Semi-stub | Physical → virtual address translation |
| `0010` | `PsGetProcessImageFileName` | Implement | Process image path query |
| `0011` | `SeLocateProcessImageName` | Implement | Locate process image name |
| `0012` | `PsReferencePrimaryToken` | Implement | Primary token reference |
| `0013` | `PsGetContextThread` | Implement | Thread context capture (no arch guard) |
| `0014` | `create_process_object` fix | Fix | Process object creation in `ntoskrnl.c` |
| `0015` | `SeLocateProcessImageName` follow-up | Fix | Additional fix for image name lookup |
| `0016` | `KeCapturePersistentThreadState` | Stub | Persistent thread state capture |
| `0017` | `MmGetPhysicalMemoryRanges` | Implement | Physical memory range enumeration |
| `0018` | `PsGetProcessPeb` | Implement | Process PEB pointer |

#### misc-dw (`misc/`) — Anti-Cheat Workarounds

| Patch | File | Purpose | Arch Guard |
|-------|------|---------|------------|
| `0001` | `mmdevapi` | Allow winealsa under `PROTON_USE_WINEALSA` | Portable |
| `0002` | `kernel32/module.c` | **int3-stub spoof** for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` | `#ifdef __x86_64__` |
| `0003` | `kernel32/module.c` | **Gate** the int3 hack via `needs_int3_hack()` (process name + env) | `#ifdef __x86_64__` |
| `0004` | `ntdll/unix/sync.c` | **`NtDelayExecution` via QPC** — relative waits use high-res timing loop | Portable |
| `0005` | `wdfldr.sys` | Add stub DLL | Portable |
| `0006` | `wdfldr.sys` | Semi-implement `WdfVersionBind` | Portable |
| `0007` | `wdfldr.sys` | Populate `WdfDriverMiniportUnload` table | Portable |
| `0008` | `ntoskrnl.exe` | Stub `KeGetCurrentIrql` | Portable |
| `0009` | `win32u` | Fix `NtUserEnableMouseInPointer` | Portable |
| `0010` | `kernelbase` | Delay return for `VersionService.exe` (process-gated timing hack) | Portable |
| `0011` | `ntdll` | Stop unwinding on access violation | Portable |
| `0012` | `winex11` | Skip overlay windows (X11-only, macOS-irrelevant) | Portable |

> **Source:** [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) · [13-working-solution.md](project-information/13-working-solution.md)

---

### ACE-CORE Regression Fixes (`patches/x64/stage2-dwproton/ace-core/`)

Added October 2026 to support the new `ACE-CORE*.sys` kernel driver (replaced `ACE-BASE.sys`). Ported from `mary-ext/crossover-wine-endfield`.

| Patch | Origin | Purpose |
|-------|--------|---------|
| `0001` | Local | Implement 7 new `ntoskrnl.exe` imports (`PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete`) |
| `0002` | `upstream/0006` | Update driver security cookie post-relocation |
| `0003` | `dwproton/0004` (`09a9cb034e`) | **Call `DriverInit` with kernel return-address bits (48–63) set** — defeats ACE-CORE entry check |
| `0004` | `dwproton/0005` (`593daa15ba`) | `MmCopyMemory` stub + `MM_COPY_ADDRESS` |
| `0005` | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` = bare service name |
| `0006` | `macos/0005` | Real `PsGetProcessExitStatus` (was `@ stub`) |
| `0007` | `macos/0007` | **Add `lsass.exe` stub + start from `wineboot`** — ACE-CORE scans process list for `lsass.exe` |
| `0008` | `upstream/0024` | Kernel object constructor for `Token` type |
| `0009` | `upstream/0002` | Kernel object constructor for `Directory` type |
| `0010` | `dwproton/0007` (`84407729bf`) + `upstream/0037–0042` | **MDL implementations** (`MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnlockPages`, `MmUnmapLockedPages`, `MmBuildMdlForNonPagedPool`) + section-view deferral |
| `0011` | Downstream parity | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` |
| `0012` | Downstream parity | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` |
| `0013` | Downstream parity | Align em-backports to current upstream (FASTCALL, 3-arg `PsGetContextThread`, etc.) |
| `0014` | Local | `IoThreadToProcess` (required by `ObRegisterCallbacks` dispatch) |
| `0015` | Local | Real `ObRegisterCallbacks` / `ObUnRegisterCallbacks` (in-process dispatch) |
| `0016` | Local | Cross-process `ObRegisterCallbacks` routing via wineserver (`IRP_CALL_OB`) |
| `0017` | Local | Process/thread create notify routines (real dispatch from `create_process_object`) |
| `0018` | Local | Cross-process load-image notify (`IRP_CALL_IMG` + replay) |
| `0019` | Local | User-mode load-image notify for registered drivers |

> **Source:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md) · [patches/README.md](../patches/README.md)

---

### MoltenVK Patches (`patches/x64/moltenvk/`)

Ported from `mary-ext/crossover-wine-endfield` (based on MoltenVK 1.4.2). Fixes Vulkan renderer issues.

| Patch | Issue Fixed |
|-------|-------------|
| `0001` | Swapchain recreation black screen ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)) |
| `0002` | GPU hang on teleport to Snowy Forest (macOS kills WindowServer) |
| `0003` | TAAU/FSR3 artifacts near Recycling Stations |
| `0004` | Stutter until Metal pipeline cache builds |

> **Source:** [graphics-performance.md](graphics-performance.md#the-vulkan-renderer) · [patches/README.md](../patches/README.md)

---

### ARM64 Patches (`patches/ARM/`)

For CrossOver ARM Preview (Wine 11.17 → 11.21). These patch **CrossOver ARM's binaries directly** (source not published).

| Patch | Target | Purpose |
|-------|--------|---------|
| `stage1-macos/0000` | `ntdll.dll` | Clamp `RtlIsEcCode` bitmap index (fixes logo freeze) |
| `stage1-macos/0008` | `ntdll.dll` | Add `!func` check to `RtlWalkFrameChain` (fixes world-load crash) |
| `stage1-macos/0010` | `configure` | Rebase for 11.21 configure drift |
| `stage1-macos/0011` | `ntoskrnl.exe` | Implement `KeCapturePersistentThreadState` |
| `stage1-macos/0012` | `ntoskrnl.exe` | `PsGetProcessPeb` (now identical upstream) |
| `stage1-macos/0013` | `ntoskrnl.exe` | Kernel shared page reads (emulated only on x86) |
| `stage1-macos/0014` | `nsi.dll` | Wait for cancelled `NotifyAddrChange` to complete (fixes adapter-list crash) |
| `winemac-shim/fwalpha.m` | `winemac.so` | Runtime library for launcher transparency (injected via `LC_LOAD_DYLIB`) |
| `ace-core/0003–0006` | `ntoskrnl.exe` | ACE-CORE driver support (ported from x64) |
| `ace-core/0015` | `ntoskrnl.exe` | `PsGetContextThread` thunk |
| `misc/0008–0011` | Various | Em-backports now upstream in 11.21 |
| `misc/0010` | `kernel32` | Depends on `misc/0009` |

> **Source:** [17-arm-logo-freeze.md](project-information/17-arm-logo-freeze.md) · [19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md) · [16-launcher-black-margin.md](project-information/16-launcher-black-margin.md#crossover-arm)

---

### DXMT Patches (`patches/dxmt/`)

For FineWine runtime's DXMT
# Patch and Script Reference

Complete reference for all patches, build scripts, deployment scripts, and the FineWine Patcher application in the Endfield_FineWine project.

---

## Table of Contents

- [Patch Inventory](#patch-inventory)
- [Build Scripts](#build-scripts)
- [Deployment Scripts](#deployment-scripts)
- [Bottle & Launch Scripts](#bottle--launch-scripts)
- [Diagnostic & Utility Scripts](#diagnostic--utility-scripts)
- [FineWine Patcher App](#finewine-patcher-app)
- [Patch Application Order](#patch-application-order)
- [Script Execution Flow](#script-execution-flow)
- [Environment Variables](#environment-variables)
- [Troubleshooting Scripts](#troubleshooting-scripts)

---

## Patch Inventory

All patches are organized in the `patches/` directory. Patches to Wine remain under **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project.

### Stage 1: macOS/Rosetta Fixes (`patches/x64/stage1-macos/`)

These are **novel fixes discovered by this project** for Rosetta 2 signal handling bugs.

| Patch | File | Purpose |
|-------|------|---------|
| `0001-ntdll-Add-0F-1F-NOP-skip.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly faults on (VMProtect/TenProtect emits these pervasively) |
| `0002-ntdll-Deliver-PRIV_INSTRUCTION-for-mov-cr3.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Fixes Rosetta 2 mis-classifying `mov reg, cr3` as illegal instruction instead of privileged instruction; delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior |
| `0003-ntdll-Add-CWC-ILLEGAL-INSTR-debug.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Optional debug logging for illegal instruction faults (harmless, fires 0× in practice) |
| `0004-ntdll-Fix-RtlIsEcCode-bounds-check.patch` | `dlls/ntdll/unix/signal_arm64ec.c` | ARM64EC: Adds bounds check to `RtlIsEcCode` bitmap lookup to prevent stack overflow on junk PC (CrossOver ARM) |
| `0005-ntdll-Fix-RtlWalkFrameChain-null-func.patch` | `dlls/ntdll/unix/signal_arm64ec.c` | ARM64EC: Stops frame walk when `RtlLookupFunctionEntry` returns NULL (fixes world-load crash) |
| `0006-win32u-Reuse-client-surfaces-on-swapchain-recreation.patch` | `dlls/win32u/vulkan.c` | Prevents white screen on DXMT when swapchain is recreated (resolution/V-Sync change) |
| `0007-dwmapi-Set-DwmEnableBlurBehindWindow-property.patch` | `dlls/dwmapi/dwmapi.c` | Sets `__wine_dwm_blur_behind` property for launcher transparency fix |
| `0008-winemac-Layered-window-alpha-support.patch` | `dlls/winemac/window.c` | Preserves per-pixel alpha across `SetLayeredWindowAttributes` calls |
| `0009-winemac-WineMetalView-non-opaque.patch` | `dlls/winemac/metalview.m` | Makes `WineMetalView` and its layer non-opaque with clear background |
| `0010-winemac-Skip-window-surface-behind-Metal-view.patch` | `dlls/winemac/contentview.m` | Stops drawing window surface behind Metal view for transparent corners |
| `0011-ntdll-Add-lib64-rpath-for-cxcompatdb.patch` | `dlls/ntdll/unix/loader.c` | Adds `@loader_path/../../../lib64` rpath so `cxcompatdb.so` loads D3DMetal correctly |

### Stage 2: dw-proton ACE Patches (`patches/x64/stage2-dwproton/`)

Ported from **dw-proton (Dawn Winery)** — the Linux Proton fork that solved ACE anti-cheat on Linux.

#### em-backports (`em-backports/`) — 17 ntoskrnl.exe Functions

| Patch | Function | Type |
|-------|----------|------|
| `0001-ntoskrnl-Implement-KeAcquireGuardedMutex.patch` | `KeAcquireGuardedMutex` | Implement |
| `0002-ntoskrnl-Implement-KeReleaseGuardedMutex.patch` | `KeReleaseGuardedMutex` | Implement |
| `0003-ntoskrnl-Implement-PsGetProcessSessionId.patch` | `PsGetProcessSessionId` | Implement |
| `0004-ntoskrnl-Implement-PsGetProcessCreateTimeQuadPart.patch` | `PsGetProcessCreateTimeQuadPart` | Implement |
| `0005-ntoskrnl-Implement-PsGetThreadProcess.patch` | `PsGetThreadProcess` | Implement |
| `0006-ntoskrnl-Stub-KeRegisterBugCheckCallback.patch` | `KeRegisterBugCheckCallback` | Stub |
| `0007-ntoskrnl-Stub-KeRegisterBugCheckReasonCallback.patch` | `KeRegisterBugCheckReasonCallback` | Stub |
| `0008-ntoskrnl-Stub-KeDeregisterBugCheckReasonCallback.patch` | `KeDeregisterBugCheckReasonCallback` | Stub |
| `0009-ntoskrnl-SemiStub-MmGetVirtualForPhysical.patch` | `MmGetVirtualForPhysical` | Semi-stub |
| `0010-ntoskrnl-Implement-PsGetProcessImageFileName.patch` | `PsGetProcessImageFileName` | Implement |
| `0011-ntoskrnl-Implement-SeLocateProcessImageName.patch` | `SeLocateProcessImageName` | Implement |
| `0012-ntoskrnl-Implement-PsReferencePrimaryToken.patch` | `PsReferencePrimaryToken` | Implement |
| `0013-ntoskrnl-Implement-PsGetContextThread.patch` | `PsGetContextThread` | Implement |
| `0014-ntoskrnl-Fix-create_process_object.patch` | `create_process_object` | Fix |
| `0015-ntoskrnl-Fix-SeLocateProcessImageName-followup.patch` | `SeLocateProcessImageName` | Fix |
| `0016-ntoskrnl-Stub-KeCapturePersistentThreadState.patch` | `KeCapturePersistentThreadState` | Stub |
| `0017-ntoskrnl-Implement-MmGetPhysicalMemoryRanges.patch` | `MmGetPhysicalMemoryRanges` | Implement |
| `0018-ntoskrnl-Implement-PsGetProcessPeb.patch` | `PsGetProcessPeb` | Implement |

#### misc-dw (`misc/`) — Core ACE Workarounds

| Patch | File | Purpose |
|-------|------|---------|
| `0001-mmdevapi-Allow-winealsa-under-PROTON_USE_WINE.patch` | `dlls/mmdevapi/audio.c` | ALSA driver under env flag (Linux-only, harmless on macOS) |
| `0002-kernel32-Int3-stub-spoof-KiUserDispatchers.patch` | `dlls/kernel32/module.c` | Returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat ACE/tpshell probe |
| `0003-kernel32-Gate-int3-hack-needs_int3_hack.patch` | `dlls/kernel32/module.c` | Limits int3 hack to `Endfield.exe`/`EM-Win64-Shipping.exe` or `PROTON_ENABLE_INT3_HACK=1` |
| `0004-ntdll-NtDelayExecution-QPC-timing.patch` | `dlls/ntdll/unix/sync.c` | Reimplements relative waits via `NtQueryPerformanceCounter` busy-wait for timing-sensitive ACE checks |
| `0005-wdfldr-Add-stub-dll.patch` | `dlls/wdfldr/wdfldr.c` | WDF loader stub for driver framework |
| `0006-wdfldr-Semi-implement-WdfVersionBind.patch` | `dlls/wdfldr/wdfldr.c` | WDF bind implementation |
| `0007-wdfldr-Populate-WdfDriverMiniportUnload.patch` | `dlls/wdfldr/wdfldr.c` | WDF table population |
| `0008-ntoskrnl-Stub-KeGetCurrentIrql.patch` | `dlls/ntoskrnl.exe/ntoskrnl.c` | IRQL stub |
| `0009-win32u-Fix-NtUserEnableMouseInPointer.patch` | `dlls/win32u/pointer.c` | Mouse-in-pointer fix |
| `0010-kernelbase-HACK-Delay-return-for-VersionService.patch` | `dlls/kernelbase/loader.c` | Process-gated timing hack |
| `0011-ntdll-Stop-unwinding-on-access-violation.patch` | `dlls/ntdll/unix/signal_x86_64.c` | AV unwind fix |
| `0012-winex11-Skip-some-overlay-windows.patch` | `dlls/winex11/dnd.c` | X11 overlay skip (macOS-irrelevant) |

#### ace-core (`ace-core/`) — ACE-CORE Driver Support (Oct 2026+)

| Patch | Origin | Purpose |
|-------|--------|---------|
| `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch` | FineWine | Implements 7 new imports: `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete` |
| `0002-ntoskrnl-Align-em-backports-to-upstream.patch` | mary-ext | Aligns em-backports to current upstream implementations |
| `0003-ntoskrnl-DriverInit-return-address-kernel-bits.patch` | dwproton/0004 | Sets bits 48-63 of `DriverInit` return address so ACE-CORE's kernel check passes |
| `0004-ntoskrnl-MmCopyMemory-stub.patch` | dwproton/0005 | `MmCopyMemory` export + `MM_COPY_ADDRESS` |
| `0005-ntoskrnl-DriverExtension-ServiceKeyName.patch` | dwproton/0006 | `DriverExtension->ServiceKeyName` = bare service name |
| `0006-ntoskrnl-Update-security-cookie-post-relocation.patch` | upstream/0006 | Updates driver security cookie after relocation |
| `0007-ntoskrnl-Keep-section-views-mapped-while-MDL-locked.patch` | dwproton/0007 | Defers `ZwUnmapViewOfSection` while locked MDL maps it |
| `0008-server-Add-Token-and-Directory-kernel-objects.patch` | upstream/0024/0002 | Real `Token` and `Directory` kernel object constructors for `ObRegisterCallbacks` |
| `0009-programs-Add-lsass-stub-and-start-from-wineboot.patch` | macos/0007 | Adds `lsass.exe` stub + starts it from `wineboot` (ACE-CORE scans for it) |
| `0010-ntoskrnl-PsGetContextThread-thunk.patch` | dwproton/0008 | `PsGetContextThread` as thunk around helper |
| `0011-ntoskrnl-Parity-stubs-FsRtlGetFileSize-etc.patch` | FineWine | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` |
| `0012-ntoskrnl-Parity-stubs-Inbv-PsGetProcessExitProcessCalled.patch` | FineWine | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` |
| `0013-ntoskrnl-Align-em-backports-current-upstream.patch` | mary-ext | `PsGetContextThread` 3-arg, `PsReferencePrimaryToken` via `NtOpenProcessToken`, etc. |
| `0014-ntoskrnl-MmProbeAndLockPages-MmMapLockedPagesSpecifyCache.patch` | upstream/0037+ | Real MDL implementations |
| `0015-ntoskrnl-ObRegisterCallbacks-real-dispatch.patch` | FineWine | Real `ObRegisterCallbacks`/`ObUnRegisterCallbacks` with pre/post dispatch |
| `0016-ntoskrnl-IoThreadToProcess.patch` | FineWine | `IoThreadToProcess` (PETHREAD → PEPROCESS) |
| `0017-ntoskrnl-Implement-process-thread-notify-routines.patch` | FineWine | Real `PsSetCreateProcessNotifyRoutine[Ex]`, `PsSetCreateThreadNotifyRoutine`, `PsRemoveCreateThreadNotifyRoutine` |
| `0018-server-Cross-process-Ob-callbacks.patch` | FineWine | Wineserver `IRP_CALL_OB` routing for cross-process Ob notifications |
| `0019-server-Cross-process-load-image-notify.patch` | FineWine | Wineserver `IRP_CALL_IMG` for user-mode load-image notifications |

### MoltenVK Patches (`patches/x64/moltenvk/`)

Ported from **mary-ext's fork** for CrossOver on Apple Silicon.

| Patch | Purpose |
|-------|---------|
| `0001-Fix-swapchain-recreation-black-screen.patch` | Fixes black window after FPS/V-Sync change (upstream #2722) |
| `0002-Fix-Snowy-Forest-GPU-hang.patch` | Prevents GPU hang teleporting to Snowy Forest (logs out user) |
| `0003-Fix-TAAU-FSR3-artifacts.patch` | Fixes artifacts near Recycling Stations |
| `0004-Fix-shader-compilation-stutter.patch` | Reduces stutter until Metal pipeline cache builds |

### ARM Patches (`patches/ARM/`)

For CrossOver ARM preview builds (Wine 11.17/11.21).

| Patch | Purpose |
|-------|---------|
| `stage1-macos/0000-ntdll-RtlIsEcCode-bounds-check.patch` | Clamps `RtlIsEcCode` bitmap index (logo freeze fix) |
| `stage1-macos/0008-ntdll-RtlWalkFrameChain-null-func.patch` | Stops frame walk on NULL function entry (world-load crash) |
| `stage1-macos/0010-winemac-Layered-window-alpha.patch` | Launcher transparency (runtime library injection) |
| `stage1-macos/0011-winemac-WineMetalView-non-opaque.patch` | Metal view transparency for ARM |
| `stage1-macos/0012-winemac-Skip-window-surface.patch` | Window surface skip for ARM |
| `stage1-macos/0013-winemac-OpenGL-surface-transparent.patch` | OpenGL surface transparency (patched MoltenVK path) |
| `stage1-macos/0014-nsi-CancelChangeNotification-wait.patch` | Fixes `GetAdaptersAddresses` crash (adapter-list crash) |
| `ace-core/` | Same ace-core patches as x64, rebased for ARM Wine base |
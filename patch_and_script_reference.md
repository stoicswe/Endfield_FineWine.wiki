# Patch and Script Reference

Complete reference for all patches, scripts, and the patcher application in Endfield_FineWine. This document serves as the authoritative index for the compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through CrossOver Wine.

---

## Table of Contents

- [Patch Inventory](#patch-inventory)
  - [Stage 1: macOS/Rosetta Fixes](#stage-1-macosrosetta-fixes)
  - [Stage 2: dw-proton Anti-Cheat Ports](#stage-2-dw-proton-anti-cheat-ports)
  - [ACE-CORE Regression Fixes](#ace-core-regression-fixes)
  - [MoltenVK Patches](#moltenvk-patches)
- [Script Reference](#script-reference)
  - [Build & Deployment Scripts](#build--deployment-scripts)
  - [Bottle & Launch Scripts](#bottle--launch-scripts)
  - [Diagnostic & Utility Scripts](#diagnostic--utility-scripts)
- [FineWine Patcher.app](#finewine-patcherapp)
- [Module Swap Architecture](#module-swap-architecture)
- [Patch Application Order](#patch-application-order)
- [Related Documentation](#related-documentation)

---

## Patch Inventory

All patches are stored under `patches/` and applied during the Wine build process by `scripts/build-wine.sh`. The patches modify CrossOver's Wine 11.0 source tree.

### Patch Directory Structure

```text
patches/
├── README.md                    # Patch index & licensing
├── stage1-macos/                # Rosetta 2 signal-handling fixes (2 patches)
├── stage2-dwproton/
│   ├── em-backports/            # 17 ntoskrnl.exe kernel backports
│   ├── misc/                    # int3 dispatcher spoof + QPC timing + WDF stubs
│   └── ace-core/                # 14 patches for late-2026 ACE-CORE driver
└── moltenvk/                    # Patched MoltenVK for Vulkan renderer fixes
```text

---

### Stage 1: macOS/Rosetta Fixes

**Location:** `patches/stage1-macos/`  
**Target File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Purpose:** Fix two novel Rosetta 2 CPU exception-handling bugs that block VMProtect/TenProtect and ACE.

| Patch | Function | Description |
|-------|----------|-------------|
| `0001-ntdll-Fix-Rosetta-0F-1F-NOP-fault.patch` | `handle_cet_nop()` | Rosetta 2 erroneously raises `EXCEPTION_ILLEGAL_INSTRUCTION` on multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). VMProtect emits ~100k of these. The fix decodes the instruction length (modrm + optional SIB + displacement) and advances `RIP` past it. |
| `0002-ntdll-Fix-Rosetta-privileged-instruction.patch` | `segv_handler()` | ACE's kernel driver (`ACE-BASE.sys`) probes `mov rbx, cr3` as an anti-VM check. On real x86/Linux this raises `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Rosetta 2 raises an invalid-opcode fault instead. The fix calls Wine's `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` when the faulting opcode is privileged. |

**Technical Details:** Both fixes live in the x86_64 Unix signal handler (`TRAP_x86_PRIVINFLT` case). They sit alongside CrossOver's existing `handle_cet_nop` (for `0F 1E` CET NOPs) and `emulate_xgetbv` hacks.

**Upstream Value:** These are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect/kernel-anti-cheat title. Worth reporting to CodeWeavers with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference.

---

### Stage 2: dw-proton Anti-Cheat Ports

**Location:** `patches/stage2-dwproton/`  
**Origin:** [dw-proton (Dawn Winery)](https://dawn.wine/) — the Linux Proton fork that solved Endfield's ACE anti-cheat.  
**Base Commit:** `b816be489049a10453b470c6a12dcf552ea41773` (dw-proton 11.0-7 era)

#### em-backports/ — 17 ntoskrnl.exe Kernel Routines

**Target:** `dlls/ntoskrnl.exe/` (`ntoskrnl.c`, `ntoskrnl.exe.spec`, `sync.c`, `_private.h`)  
**Purpose:** Implement/stub the NT kernel exports that ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls during initialization.

| # | Export | Type | Description |
|---|--------|------|-------------|
| 0001 | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquisition |
| 0002 | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | Implement | Process session ID query |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `PsGetThreadProcess` | Implement | Thread → process pointer |
| 0006 | `KeRegisterBugCheckCallback` | Stub | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister bug check callback |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub | Physical → virtual address translation |
| 0010 | `PsGetProcessImageFileName` | Implement | Process image path (WineHQ 59411 blocker) |
| 0011 | `SeLocateProcessImageName` | Implement | Locate process image name |
| 0012 | `PsReferencePrimaryToken` | Implement | Reference primary token |
| 0013 | `PsGetContextThread` | Implement | Get thread context (no arch guard) |
| 0014 | `create_process_object` fix | Fix | Process object creation fixup |
| 0015 | `SeLocateProcessImageName` follow-up | Fix | Additional fix |
| 0016 | `KeCapturePersistentThreadState` | Stub | Persistent thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | Implement | Process PEB pointer |

> **Note:** `create_process_object` (0014) is the only process-creation patch and most likely to conflict with CrossOver's tree.

#### misc/ — Dispatcher Spoof, Timing, WDF Stubs

**Target Files:** `dlls/kernel32/module.c`, `dlls/ntdll/unix/sync.c`, `dlls/wdfldr.sys/`, `dlls/wintrust/`, `dlls/win32u/`

| Patch | File | Purpose | Arch Guard |
|-------|------|---------|------------|
| `0002-int3-stub-KiUserDispatchers.patch` | `kernel32/module.c` | Spoof `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")` → return 4×`int3` (`0xCC`) stub. Defeats tpshell/ACE dispatcher hook probe. Original comment: `/* workaround for tpshell */` (removed in current tree). | `#ifdef __x86_64__` |
| `0003-gate-int3-hack.patch` | `kernel32/module.c` | Gate the int3 hack: matches `Endfield.exe` OR `EM-Win64-Shipping.exe`, or `PROTON_ENABLE_INT3_HACK=1`. | `#ifdef __x86_64__` |
| `0004-NtDelayExecution-QPC.patch` | `ntdll/unix/sync.c` | Replace relative waits with high-resolution QPC spin loops (`NtQueryPerformanceCounter` + `select()`). Commit msg: *"Some applications are very timing sensitive."* | Portable |
| `0005-0007-wdfldr-stubs.patch` | `wdfldr.sys/` | WDF loader stubs (`WdfVersionBind`, driver miniport unload table) — ACE driver binds against WDF. | Portable |
| `0008-KeGetCurrentIrql-stub.patch` | `ntoskrnl.exe/` | IRQL stub for ACE. | Portable |
| `0009-win32u-NtUserEnableMouseInPointer.patch` | `win32u/` | Mouse-in-pointer fix. | Portable |
| `0010-kernelbase-VersionService-timing.patch` | `kernelbase/` | Process-gated timing hack for `VersionService.exe`. | Portable |
| `0011-ntdll-stop-unwinding-on-AV.patch` | `ntdll/` | Access violation unwind fix. | Portable |
| `0012-winex11-overlay-skip.patch` | `winex11/` | Skip overlay windows (X11-only, macOS-irrelevant). | Portable |

> **Critical:** The int3 hack (`0002`/`0003`) is **x86_64-only** (`#ifdef __x86_64__`). It compiles into the Rosetta-translated x86_64 Wine build but **would vanish in a native arm64 CrossOver build**. This is the pivotal macOS portability constraint.

---

### ACE-CORE Regression Fixes

**Location:** `patches/stage2-dwproton/ace-core/` (14 patches)  
**Context:** Late-2026 Endfield update replaced `ACE-BASE.sys` with new `ACE-CORE<version>.sys` driver that bug-checks at `DriverEntry` with `KeBugCheckEx 0x65636157` ("Wace").

| Patch | Origin | Purpose |
|-------|--------|---------|
| `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch` | FineWine | Implement 7 new imports: `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete` |
| `0002-ntoskrnl-Call-DriverInit-with-kernel-return-address-bits.patch` | `dwproton/0004` (`09a9cb034e`) | **Load-bearing:** OR `0xFFFF800000000000` into `DriverInit` return address so ACE-CORE's "invoked by kernel?" check passes. Fixes `0x65636157`. |
| `0003-ntoskrnl-MmCopyMemory-stub.patch` | `dwproton/0005` | `MmCopyMemory` export + `MM_COPY_ADDRESS` in `wdm.h` |
| `0004-ntoskrnl-DriverExtension-ServiceKeyName.patch` | `dwproton/0006` | `DriverExtension->ServiceKeyName` = bare service name (not full registry path) |
| `0005-ntoskrnl-Keep-section-views-mapped-while-locked-MDL.patch` | `dwproton/0007` | Defer `ZwUnmapViewOfSection` while locked MDL maps the view |
| `0006-ntoskrnl-PsGetContextThread-thunk.patch` | `dwproton/0008` | `PsGetContextThread` as thunk — without it ACE-CORE bugchecks before login |
| `0007-lsass-Add-stub-and-start-from-wineboot.patch` | `macos/0007` | Add `programs/lsass` stub + start from `wineboot`; ACE-CORE scans process list for `lsass.exe` |
| `0008-ntoskrnl-Token-kernel-object.patch` | `upstream/0024` | Real `Token` kernel object constructor (fixes `set_object_reference failed`) |
| `0009-ntoskrnl-Directory-kernel-object.patch` | `upstream/0002` | Real `Directory` kernel object constructor |
| `0010-ntoskrnl-MDL-implementations.patch` | `upstream/0037,0039,0040,0042` + `dwproton/0007` | Full `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnlockPages`, `MmBuildMdlForNonPagedPool`, `MmUnmapLockedPages` — fixes NULL deref in ACE-CORE |
| `0011-ntoskrnl-Parity-stubs.patch` | FineWine | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` |
| `0012-ntoskrnl-Aligned-em-backports.patch` | FineWine | Align em-backports to current upstream: `FASTCALL` conventions, `PsReferencePrimaryToken` via `NtOpenProcessToken`, `MmGetPhysicalMemoryRanges` byte base address |
| `0013-ntoskrnl-ObRegisterCallbacks.patch` | FineWine | Real `ObRegisterCallbacks`/`ObUnRegisterCallbacks` dispatch from `ObReferenceObjectByHandle` |
| `0014-ntoskrnl-IoThreadToProcess.patch` | FineWine | `IoThreadToProcess` (PETHREAD → PEPROCESS) for Ob callback |
| `0015-ntoskrnl-Process-thread-notify-routines.patch` | FineWine | Real `PsSetCreateProcessNotifyRoutine[Ex]`, `PsSetCreateThreadNotifyRoutine`, dispatch from `create_process_object`/`create_thread_object` |
| `0016-ntoskrnl-Cross-process-Ob-callbacks.patch` | FineWine | Wineserver-side `IRP_CALL_OB` routing for cross-process handle notifications |
| `0017-ntoskrnl-Cross-process-load-image-notify.patch` | FineWine | Wineserver-side `IRP_CALL_IMG` + replay for user-mode image load notifications |

> **Status (2026-10-15):** Patches `0001`–`0010` + `0007` are **load-bearing and hardware-verified**. The `0x65636157` ("Wace") bugcheck is fixed. A later `0x65636154` ("Tace") watchdog remains (cosmetic — kernel component not running, but user-mode ACE keeps game playable). See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) for full analysis.

---

### MoltenVK Patches

**Location:** `patches/moltenvk/`  
**Origin:** Ported from [mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield)  
**Purpose:** Fix Vulkan renderer issues under MoltenVK.

| Issue Fixed | Description |
|-------------|-------------|
| Swapchain recreation black screen | CrossOver 26.2 bundles MoltenVK 1.2.10; changing FPS/V-Sync recreates swapchain → black window ([Khr

# Patch & Script Reference

Comprehensive reference for the Endfield_FineWine patching system: every Wine patch, every script, and how they fit together in the build → deploy → launch pipeline.

---

## Table of Contents

1. [Patch System Overview](#patch-system-overview)
2. [Patch Inventory](#patch-inventory)
3. [Script Reference](#script-reference)
4. [Build Pipeline](#build-pipeline)
5. [Module Swap & Deployment](#module-swap--deployment)
6. [Patcher App Integration](#patcher-app-integration)
7. [Patch Licensing & Provenance](#patch-licensing--provenance)

---

## Patch System Overview

The Endfield_FineWine project applies **three families of patches** to CrossOver's Wine 11.0, plus one graphics-layer patch set. Patches are applied during the build phase by `scripts/build-wine.sh` in a specific order.

```text
CrossOver 26.3 Wine Source (11.0)
    │
    ├─► stage2-dwproton/          (dw-proton ACE anti-cheat patches)
    │       ├─ misc/              (int3 spoof, NtDelayExecution QPC, WDF stubs)
    │       ├─ em-backports/      (17 ntoskrnl.exe kernel backports)
    │       └─ ace-core/          (ACE-CORE driver regression fixes)
    │
    ├─► stage1-macos/            (Rosetta 2 signal handling fixes)
    │
    └─► patches/moltenvk/        (Vulkan-on-Metal patches — separate build)
```text

### Patch application order

`scripts/build-wine.sh` applies patches in this exact sequence (see the `apply` phase):

| Order | Patch set | What it touches |
|---|---|---|
| 1 | `stage2-dwproton/misc/` | `kernel32/module.c`, `ntdll/unix/sync.c`, `wdfldr.sys`, `win32u/vulkan.c` |
| 2 | `stage2-dwproton/em-backports/` | `ntoskrnl.exe/ntoskrnl.c`, `ntoskrnl.exe.spec`, `ntoskrnl.exe/sync.c` |
| 3 | `stage2-dwproton/ace-core/` | `ntoskrnl.exe/*`, `programs/lsass/*`, `programs/wineboot/*`, `server/*` |
| 4 | `stage1-macos/` | `ntdll/unix/signal_x86_64.c` |

> **Why this order matters:** The dw-proton patches must land before the macOS signal fixes because the `NtDelayExecution` QPC patch in `sync.c` and the `signal_x86_64.c` fixes both live in `ntdll` — applying the macOS patches last avoids conflicts with any ntdll changes in the dw-proton set.

---

## Patch Inventory

### stage1-macos/ — Rosetta 2 Signal Handling Fixes

These are the **two novel discoveries** that make the protector run on Apple Silicon. Both modify `dlls/ntdll/unix/signal_x86_64.c`.

| Patch | File | What it fixes |
|---|---|---|
| `0001-0F-1F-NOP-skip.patch` | `signal_x86_64.c` | **Rosetta faults on multi-byte NOP (`0F 1F`).** VMProtect emits `0F 1F C1` (nop ecx) by the hundreds of thousands. Rosetta 2 raises `EXC_BAD_INSTRUCTION` on some forms, triggering an infinite SEH recursive fault loop. The fix decodes the NOP length (mod/rm, SIB, displacement) and advances `RIP` past it. |
| `0002-privileged-instr-except.patch` | `signal_x86_64.c` | **Rosetta mis-classifies `mov reg, cr3`.** ACE's driver reads `CR3` as an anti-VM probe. On real x86 this is `#GP` → `EXCEPTION_PRIV_INSTRUCTION`; Rosetta delivers it as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong code and aborts with "driver error 13". The fix inspects the faulting opcode with `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION`. |

**Code shape** (the `0F 1F` case in `handle_cet_nop`):

```c
case 0x1F:  /* multi-byte NOP group (0F 1F /0) — Rosetta wrongly faults */
{
    /* decode mod/rm, SIB, displacement to compute instruction length */
    BYTE modrm = ...;
    BYTE sib   = ...;
    DWORD disp = ...;
    /* advance RIP past the NOP — it has zero side effects */
    context->Rip += 1 /* 0F */ + 1 /* 1F */ + modrm_len + sib_len + disp_len;
    return TRUE;
}
```html

### stage2-dwproton/ — dw-proton ACE Patches

Ported from [dw-proton (Dawn Winery)](https://dawn.wine/), release `11.0-13`. These make ACE's anti-cheat run under Wine.

#### misc/ — The "HACKs"

| Patch | File | Purpose | Arch |
|---|---|---|---|
| `0001-mmdevapi-winealsa.patch` | `dlls/mmdevapi/` | Allow winealsa under `PROTON_USE_WINE…` env flag | portable |
| `0002-int3-stub-spoof.patch` | `dlls/kernel32/module.c` | **`KiUser*Dispatcher` int3 spoof.** Returns a naked 4×`int3` (`0xCC`) stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` instead of Wine's real addresses. Defeats ACE's tpshell dispatcher probe. | `#ifdef __x86_64__` |
| `0003-int3-gate.patch` | `dlls/kernel32/module.c` | Gates the int3 spoof to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or `PROTON_ENABLE_INT3_HACK=1` | `#ifdef __x86_64__` |
| `0004-NtDelayExecution-QPC.patch` | `dlls/ntdll/unix/sync.c` | Reimplements relative waits using `NtQueryPerformanceCounter` + busy-`select()` loop. ACE is timing-sensitive. | portable |
| `0005-wdfldr-stub-dll.patch` | `dlls/wdfldr.sys/` | WDF loader stub | portable |
| `0006-wdfldr-WdfVersionBind.patch` | `dlls/wdfldr.sys/` | Semi-implement `WdfVersionBind` | portable |
| `0007-wdfldr-table.patch` | `dlls/wdfldr.sys/` | Populate `WdfDriverMiniportUnload` table | portable |
| `0008-KeGetCurrentIrql.patch` | `dlls/ntoskrnl.exe/ntoskrnl.c` | `KeGetCurrentIrql` → returns `0` | `#ifdef __x86_64__` |
| `0009-win32u-mouseinpointer.patch` | `dlls/win32u/vulkan.c` | `NtUserEnableMouseInPointer` fix | portable |
| `0010-kernelbase-delayreturn.patch` | `dlls/kernelbase/loader.c` | Timing HACK for `VersionService.exe` (process-gated) | portable |
| `0011-ntdll-av-unwind.patch` | `dlls/ntdll/` | Stop unwinding on access violation | portable |
| `0012-winex11-overlay.patch` | `dlls/winex11/` | Skip some overlay windows (X11-only, **macOS-irrelevant**) | portable |

#### em-backports/ — ntoskrnl.exe Kernel Backports

Author: Etaash Mathamsetty. Plain portable C. These satisfy ACE's kernel driver probing of `ntoskrnl.exe` exports.

| # | Function | Status |
|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement |
| 0002 | `KeReleaseGuardedMutex` | implement |
| 0003 | `PsGetProcessSessionId` | implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `PsGetThreadProcess` | implement |
| 0006 | `KeRegisterBugCheckCallback` | stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub |
| 0009 | `MmGetVirtualForPhysical` | semi-stub |
| 0010 | `PsGetProcessImageFileName` | implement |
| 0011 | `SeLocateProcessImageName` | implement |
| 0012 | `PsReferencePrimaryToken` | implement |
| 0013 | `PsGetContextThread` | implement |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

#### ace-core/ — ACE-CORE Driver Regression Fixes

Ported from [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield). These address the late-2026 `ACE-CORE*.sys` driver regression.

| # | Ported as | What it fixes |
|---|---|---|
| 0001 | `ntoskrnl-Implement-ACE-CORE-new-imports.patch` | Implements 7 new `ntoskrnl.exe` exports: `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete` |
| 0002 | `upstream/0006` | Update driver security cookie after relocation |
| 0003 | `dwproton/0004` (`09a9cb034e`) | **`KeBugCheckEx 0x65636157` fix** — sets bits 48–63 of the `DriverInit` return address so ACE's kernel-address check passes |
| 0004 | `dwproton/0005` (`593daa15ba`) | `MmCopyMemory` export (stub) + `MM_COPY_ADDRESS` in `wdm.h` |
| 0005 | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` = bare service name only |
| 0006 | `macos/0005` | Real `PsGetProcessExitStatus` (was a `@ stub`) |
| 0007 | `macos/0007` | **`lsass.exe` stub** — ACE-CORE scans the process list for `lsass.exe`; adds `programs/lsass` + starts it from `wineboot` |
| 0008 | `upstream/0024` | Token kernel object constructor |
| 0009 | `upstream/0002` | Directory kernel object constructor |
| 0010 | `dwproton/0007` + `upstream/0037–0042` | **MDL/section-view fix** — real `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmBuildMdlForNonPagedPool`, `MmUnmapLockedPages`; `ZwUnmapViewOfSection` defers unmapping while a locked MDL uses it |
| 0011 | parity bits | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` stub |
| 0012 | parity bits | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` |
| 0013 | aligned em-backports | `PsGetContextThread` 3-arg, `PsReferencePrimaryToken`, `SeLocateProcessImageName`, `MmGetPhysicalMemoryRanges` byte-base |
| 0014 | `dwproton/0008` (`dac7007ad0`) | `PsGetContextThread` thunk |
| 0015 | Ob callbacks | Real `ObRegisterCallbacks`/`ObUnRegisterCallbacks` + dispatch from `ObReferenceObjectByHandle` |
| 0016 | `IoThreadToProcess` | `PETHREAD → PEPROCESS` for ACE's pre-op callback |
| 0017 | process/thread notify | Real `PsSetCreateProcessNotifyRoutine[Ex]`, `PsSetCreateThreadNotifyRoutine`, dispatch from `create_process_object`/`create_thread_object` |
| 0018 | cross-process Ob | Server-side `IRP_CALL_OB` routing for handle operations by other processes |
| 0019 | load-image notify | `IRP_CALL_IMG` + replay for images mapped before registration |

> **Note on `ace-core/0017–0019`:** These implement real kernel callback delivery, but hardware testing shows the `ACE-CORE` "Tace" (`0x65636154`) watchdog is **not** callback-driven. They are kept as correctness improvements, not as a fix for the watchdog.

---

## Script Reference

All scripts live in `scripts/`. Every script is idempotent where it makes sense, and most accept environment-variable overrides.

### Core Build & Deploy Scripts

#### `scripts/build-wine.sh`

The one-shot build orchestrator. Downloads CrossOver source, applies patches, configures, and builds.

```bash

# One shot: deps → fetch → apply patches → configure → build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Environment overrides:**

| Variable | Default | Meaning |
|---|---|---|
| `WINE_VERSION` | `26.3.0` | CrossOver version to fetch |
| `BUILD_JOBS` | `$(sysctl -n hw.ncpu)` | Parallel build jobs |
| `SKIP_DEPS` | `0` | Skip Homebrew dependency installation |
| `SKIP_FETCH` | `0` | Skip source download (re-use existing) |
| `SKIP_APPLY` | `0` | Skip patch application |
| `SKIP_CONFIGURE` | `0` | Skip configure step |
| `SKIP_BUILD` | `0` | Skip make |

**Module list** (what gets built and later swapped):

```bash
MODULES=(
    "dlls/ntdll/x86_64-unix/ntdll.so"
    "

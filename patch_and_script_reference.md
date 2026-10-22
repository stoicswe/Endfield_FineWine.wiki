# Patch and Script Reference

Complete reference documentation for all patches, scripts, and the FineWine Patcher application in the Endfield_FineWine project.

---

## Overview

The Endfield_FineWine project consists of three main components:

| Component | Location | Purpose |
|-----------|----------|---------|
| **Wine Patches** | `patches/` | Modifications to CrossOver's Wine (LGPL-2.1-or-later) |
| **Build/Deploy Scripts** | `scripts/` | Automation for building, deploying, and running (MIT) |
| **FineWine Patcher.app** | `patcher-app/` | GUI application for one-click patching (MIT + bundled LGPL/Apache-2.0) |

---

## Patches Reference

All patches are applied to CrossOver 26.3's Wine 11.0 source tree. Patches are organized into stages reflecting the order they must be applied and the problem they solve.

### Patch Directory Structure

```javascript
patches/
├── README.md                    # Patch inventory & licensing
├── stage1-macos/                # Novel Rosetta 2 bug fixes (this project)
├── stage2-dwproton/             # Ported from dw-proton (Dawn Winery)
│   ├── em-backports/            # ntoskrnl.exe kernel function implementations
│   ├── misc/                    # Int3 spoof, QPC timing, WDF stubs
│   └── ace-core/                # ACE-CORE driver fixes (Oct 2026)
└── moltenvk/                    # MoltenVK fixes for Vulkan renderer
```javascript

---

### Stage 1: macOS/Rosetta Fixes (`stage1-macos/`)

**Origin:** Novel discoveries by this project. Fix two Rosetta 2 CPU exception handling bugs.

| Patch | File | Purpose |
|-------|------|---------|
| `0001-ntdll-Add-0F-1F-NOP-skip.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly faults on (VMProtect/TenProtect emits these pervasively) |
| `0002-ntdll-Fix-privileged-instruction-delivery.patch` | `dlls/ntdll/unix/signal_x86_64.c` | When `mov reg, cr3` (privileged) faults under Rosetta, deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` so ACE's anti-VM check passes |

**Technical Details:**
- Both fixes reside in `segv_handler` / `TRAP_x86_PRIVINFLT` case
- Extends CrossOver's existing `handle_cet_nop` (which handles `0F 1E` CET NOPs)
- The `0F 1F` fix decodes ModR/M, optional SIB, and displacement to calculate instruction length
- The `mov cr3` fix calls Wine's `is_privileged_instr()` before defaulting to illegal instruction

**Result:** VMProtect protector runs without SEH recursion; ACE kernel driver's `mov rbx, cr3` probe passes.

---

### Stage 2: dw-proton Port (`stage2-dwproton/`)

**Origin:** [dw-proton (Dawn Winery)](https://dawn.wine/) — the Linux Proton fork that solved Endfield on Linux. Patches ported from commit `b816be489` (release 11.0-7).

#### em-backports/ — ntoskrnl.exe Kernel Functions

18 patches implementing/stubbing NT kernel exports that ACE's driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls.

| # | Patch | Function | Type |
|---|-------|----------|------|
| 0001 | `KeAcquireGuardedMutex` | Guarded mutex acquire | Implement |
| 0002 | `KeReleaseGuardedMutex` | Guarded mutex release | Implement |
| 0003 | `PsGetProcessSessionId` | Process session ID | Implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Process creation time | Implement |
| 0005 | `PsGetThreadProcess` | Thread → process | Implement |
| 0006 | `KeRegisterBugCheckCallback` | Bug check callback | Stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | Bug check reason callback | Stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Deregister bug check callback | Stub |
| 0009 | `MmGetVirtualForPhysical` | Virtual ↔ physical address | Semi-stub |
| 0010 | `PsGetProcessImageFileName` | Process image path | Implement |
| 0011 | `SeLocateProcessImageName` | Locate process image name | Implement |
| 0012 | `PsReferencePrimaryToken` | Reference primary token | Implement |
| 0013 | `PsGetContextThread` | Get thread context | Implement |
| 0014 | `create_process_object` fix | Process object creation | Fix |
| 0015 | `SeLocateProcessImageName` follow-up | — | Fix |
| 0016 | `KeCapturePersistentThreadState` | Capture thread state | Stub |
| 0017 | `MmGetPhysicalMemoryRanges` | Physical memory ranges | Implement |
| 0018 | `PsGetProcessPeb` | Process PEB | Implement |

**Files Modified:**
- `dlls/ntoskrnl.exe/ntoskrnl.c` — implementations
- `dlls/ntoskrnl.exe/sync.c` — synchronization primitives
- `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` — export definitions
- `dlls/ntoskrnl.exe/_private.h` — internal declarations

#### misc/ — Anti-Cheat Workarounds & Timing

| # | Patch | Purpose | Architecture |
|---|-------|---------|--------------|
| 0001 | `mmdevapi` ALSA under env flag | Audio driver selection | Portable |
| 0002 | **Int3 stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Defeats ACE's dispatcher probe (tpshell workaround) | **x86_64 only** |
| 0003 | **Gate int3 hack** (`needs_int3_hack()`) | Limits to `Endfield.exe` / `EM-Win64-Shipping.exe` + `PROTON_ENABLE_INT3_HACK=1` | **x86_64 only** |
| 0004 | **`NtDelayExecution` via QPC** | High-resolution relative waits for timing-sensitive ACE checks | Portable |
| 0005–0007 | `wdfldr.sys` stubs | Windows Driver Framework loader stubs | Portable |
| 0008 | `KeGetCurrentIrql` stub | IRQL query stub | Portable |
| 0009 | `NtUserEnableMouseInPointer` fix | Mouse-in-pointer | Portable |
| 0010 | `kernelbase` delay for `VersionService.exe` | Process-gated timing hack | Portable |
| 0011 | Stop unwinding on access violation | AV unwind fix | Portable |
| 0012 | `winex11` overlay skip | X11-only (macOS irrelevant) | X11 |

**Key Files:**
- `dlls/kernel32/module.c` — int3 spoof + gate
- `dlls/ntdll/unix/sync.c` — QPC-based `NtDelayExecution`
- `dlls/ntdll/unix/loader.c` — unwind fix

#### ace-core/ — ACE-CORE Driver Fixes (Oct 2026)

Added after Endfield updated to `ACE-CORE*.sys` driver (issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)).

| # | Patch | Origin | Purpose |
|---|-------|--------|---------|
| 0001 | `ntoskrnl-Implement-ACE-CORE-new-imports.patch` | This project | 7 new imports: `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete` |
| 0002 | `ntoskrnl-DriverInit-return-address-kernel-bits.patch` | `dwproton/0004` (`09a9cb034e`) | **Fixes `KeBugCheckEx 0x65636157`** — ORs `0xFFFF800000000000` into `DriverInit` return address so ACE-CORE's kernel-address check passes |
| 0003 | `ntoskrnl-MmCopyMemory-stub.patch` | `dwproton/0005` | `MmCopyMemory` export + `MM_COPY_ADDRESS` |
| 0004 | `ntoskrnl-DriverExtension-ServiceKeyName.patch` | `dwproton/0006` | `DriverExtension->ServiceKeyName` = bare service name |
| 0005 | `ntoskrnl-Keep-section-views-mapped-while-locked-MDL.patch` | `dwproton/0007` | Defers `ZwUnmapViewOfSection` while locked MDL maps it |
| 0006 | `ntoskrnl-PsGetContextThread-thunk.patch` | `dwproton/0008` | `PsGetContextThread` thunk (required for ACE-CORE) |
| 0007 | `lsass-Add-stub-and-start-from-wineboot.patch` | `macos/0007` | Adds `lsass.exe` stub + starts from `wineboot` (ACE-CORE scans for `lsass.exe`) |
| 0008 | `ntoskrnl-Token-kernel-object.patch` | `upstream/0024` | `Token` kernel object constructor for `ObReferenceObject` |
| 0009 | `ntoskrnl-Directory-kernel-object.patch` | `upstream/0002` | `Directory` kernel object constructor |
| 0010 | `ntoskrnl-MDL-implementations.patch` | `upstream/0037,0039,0040,0042` + `dwproton/0007` | Real `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnlockPages`, `MmBuildMdlForNonPagedPool`, `MmUnmapLockedPages` |
| 0011 | `ntoskrnl-Parity-stubs.patch` | Downstream | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` |
| 0012 | `ntoskrnl-Align-em-backports.patch` | Downstream | Aligns em-backports to current upstream (FASTCALL, signatures) |
| 0013 | `ntoskrnl-Implement-notify-routines.patch` | This project | Real `PsSetCreateProcessNotifyRoutine[Ex]`, `PsSetCreateThreadNotifyRoutine`, `PsRemoveCreateThreadNotifyRoutine` |
| 0014 | `ntoskrnl-ObRegisterCallbacks-real.patch` | This project | Real `ObRegisterCallbacks`/`ObUnRegisterCallbacks` with dispatch from `ObReferenceObjectByHandle` |
| 0015 | `ntoskrnl-IoThreadToProcess.patch` | This project | `IoThreadToProcess` (required by ACE's Ob pre-op callback) |
| 0016 | `ntoskrnl-Cross-process-Ob-callbacks.patch` | This project | Wineserver-side `IRP_CALL_OB` routing for cross-process handle notifications |
| 0017 | `ntoskrnl-Cross-process-load-image-notify.patch` | This project | Wineserver-side `IRP_CALL_IMG` + replay for user-mode image load notifications |
| 0018 | `ntoskrnl-ACE-CORE-parity-exports.patch` | This project | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` |

**Modules Added to Swap:**
- `ntdll.so` (stage1 + stage2 sync + ace-core)
- `kernel32.dll` (int3 spoof)
- `ntoskrnl.exe` (em-backports + ace-core)
- `wineserver` (ace-core kernel object routing)
- `lsass.exe` (new — ACE-CORE requirement)
- `wineboot.exe` (patched — starts `lsass.exe`)

---

### MoltenVK Patches (`patches/moltenvk/`)

**Origin:** Ported from [mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield).

| Patch | Purpose |
|-------|---------|
| `0001-Fix-swapchain-recreation-black-screen.patch` | Fixes [KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722) — black window after FPS/V-Sync change |
| `0002-Fix-Snowy-Forest-GPU-hang.patch` | Prevents GPU hang on teleport to Snowy Forest (macOS kills WindowServer) |
| 0003 | Fixes TAAU/FSR3 artifacts near Recycling Stations |
| 0004 | Reduces stutter until Metal pipeline cache builds |

**Applied By:** `scripts/build-moltenvk.sh` → `scripts/package.sh` → `scripts/apply-modules.sh`  
**Bundled In:** FineWine Patcher.app (since v1.1.0)

> **Important:** After updating MoltenVK, delete the game's Vulkan pipeline cache:
> ```bash
> rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
> ```

---

## Scripts Reference

All scripts are in `scripts/` and are MIT-licensed. Run from the repository root.

### Core Build & Deploy Scripts

#### `build-wine.sh` — Build Patched Wine

```bash
./scripts/build-wine.sh [stage]
```bash

| Stage | Description |
|-------|-------------|
| `deps` | Install Homebrew dependencies (bison, mingw-w64, meson, pkg-config, etc.) |
| `fetch` | Download CrossOver 26.3 Wine source (~142 MB), git-init it |
| `apply` | Apply all 24+ patches (verified clean apply) |
| `configure` | Configure 64-bit-only build under `arch -x86_64` |
| `build` | Compile with `make -j$(sysctl -n hw.ncpu)` |
| `all` | Run all stages sequentially (~20–60 min on M4) |

**Output:** `build/wine-build64/` — minimal 64-bit Wine with patched modules.

**Environment Variables:**
```bash
export WINE_SRC_URL="https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz"
export BUILD_DIR="$PWD/build"
```bash

#### `swap-into-crossover.sh` — Deploy Into CrossOver Copy

```bash
./scripts/swap-into-crossover.sh [options]
```bash

**What it does:**
1. Copies `/Applications/CrossOver.app` → staging area
2. Swaps 3 (or 5+) patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (critical for `cxcompatdb.so` → D3DMetal)
4. Option

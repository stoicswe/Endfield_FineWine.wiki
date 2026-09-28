# Patch & Script Reference

Complete reference for every patch, script, and tool in the Endfield_FineWine project. This page serves as the authoritative index for the **How It Works** section.

---

## Table of Contents

- [Patch Inventory](#patch-inventory)
  - [Stage 1: macOS-Specific Rosetta Fixes](#stage-1-macos-specific-rosetta-fixes)
  - [Stage 2: dw-proton Anti-Cheat Port](#stage-2-dwproton-anti-cheat-port)
- [Script Reference](#script-reference)
  - [Build & Deployment Scripts](#build--deployment-scripts)
  - [Runtime & Debug Scripts](#runtime--debug-scripts)
  - [Graphics & MoltenVK Scripts](#graphics--moltenvk-scripts)
- [Patcher App](#patcher-app)
- [Patch Application Order](#patch-application-order)
- [Script Execution Flow](#script-execution-flow)
- [Related Documentation](#related-documentation)

---

## Patch Inventory

All patches live under [`patches/`](../patches/) and are applied to the CrossOver Wine 11.0 source tree (`build/wine-src`). The patch set is split into two logical stages.

### Stage 1: macOS-Specific Rosetta Fixes

**Location:** `patches/stage1-macos/`  
**Target file:** `dlls/ntdll/unix/signal_x86_64.c`  
**Purpose:** Fix two Rosetta 2 bugs that break VMProtect/TenProtect and ACE on Apple Silicon.

| Patch File | Function | Description |
|------------|----------|-------------|
| `0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip.patch` | `handle_cet_nop()` | Adds a `case 0x1F` to decode and skip multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Rosetta 2 incorrectly faults on these; VMProtect emits ~23,000 per launch. Skipping is semantically exact (zero side effects). |
| `0002-ntdll-signal_x86_64-Fix-privileged-instruction.patch` | `segv_handler()` → `TRAP_x86_PRIVINFLT` | Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, calls Wine's `is_privileged_instr()` to detect `mov reg, cr3` (and other ring-0 instructions). If privileged, delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. Fixes ACE's `mov rbx, cr3` anti-VM probe that otherwise returned wrong exception code → "driver error 13". |

**Technical details:** [12-stage1-protector-fault.md](12-stage1-protector-fault.md) · [13-working-solution.md#the-two-novel-discoveries](13-working-solution.md#the-two-novel-discoveries)

---

### Stage 2: dw-proton Anti-Cheat Port

**Location:** `patches/stage2-dwproton/`  
**Origin:** [Dawn Winery / dw-proton](https://dawn.wine/) release `11.0-7` (commit `e75e5bd` in `wine-dwproton` submodule `base` branch)  
**Purpose:** Port the Linux-proven ACE compatibility patches to CrossOver's Wine tree.

#### A. `ntoskrnl.exe` Em-Backports (17 functions)

**Directory:** `patches/stage2-dwproton/em-backports/`  
**Target files:** `dlls/ntoskrnl.exe/ntoskrnl.c`, `dlls/ntoskrnl.exe/ntoskrnl.exe.spec`, `dlls/ntoskrnl.exe/_private.h`, `dlls/ntoskrnl.exe/sync.c`

| # | Patch | Function | Type | Notes |
|---|-------|----------|------|-------|
| 0001 | `0001-KeAcquireGuardedMutex.patch` | `KeAcquireGuardedMutex` | Implement | Guarded mutex primitive |
| 0002 | `0002-KeReleaseGuardedMutex.patch` | `KeReleaseGuardedMutex` | Implement | |
| 0003 | `0003-PsGetProcessSessionId.patch` | `PsGetProcessSessionId` | Implement | Session metadata |
| 0004 | `0004-PsGetProcessCreateTimeQuadPart.patch` | `PsGetProcessCreateTimeQuadPart` | Implement | |
| 0005 | `0005-PsGetThreadProcess.patch` | `PsGetThreadProcess` | Implement | Thread → process |
| 0006 | `0006-KeRegisterBugCheckCallback.patch` | `KeRegisterBugCheckCallback` | Stub | Bug check callbacks |
| 0007 | `0007-KeRegisterBugCheckReasonCallback.patch` | `KeRegisterBugCheckReasonCallback` | Stub | |
| 0008 | `0008-KeDeregisterBugCheckReasonCallback.patch` | `KeDeregisterBugCheckReasonCallback` | Stub | |
| 0009 | `0009-MmGetVirtualForPhysical.patch` | `MmGetVirtualForPhysical` | Semi-stub | Memory translation |
| 0010 | `0010-PsGetProcessImageFileName.patch` | `PsGetProcessImageFileName` | Implement | **WineHQ 59411 blocker** |
| 0011 | `0011-SeLocateProcessImageName.patch` | `SeLocateProcessImageName` | Implement | |
| 0012 | `0012-PsReferencePrimaryToken.patch` | `PsReferencePrimaryToken` | Implement | Token/security |
| 0013 | `0013-PsGetContextThread.patch` | `PsGetContextThread` | Implement | Arch-abstracted |
| 0014 | `0014-create_process_object-fix.patch` | `create_process_object` | Fix | **Only process-creation patch**; most likely to conflict with CrossOver tree |
| 0015 | `0015-SeLocateProcessImageName-followup.patch` | `SeLocateProcessImageName` | Fix | Follow-up |
| 0016 | `0016-KeCapturePersistentThreadState.patch` | `KeCapturePersistentThreadState` | Stub | |
| 0017 | `0017-MmGetPhysicalMemoryRanges.patch` | `MmGetPhysicalMemoryRanges` | Implement | Physical memory |
| 0018 | `0018-PsGetProcessPeb.patch` | `PsGetProcessPeb` | Implement | PEB access |

> **Note:** The related `Etaash-mathamsetty/wine-ntoskrnl` project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all present in dw-proton. If milestone 1 reveals a missing ntoskrnl function, pull from there. See [07-rosetta-and-windows-spoofing.md#the-wine-ntoskrnl-companion-project](07-rosetta-and-windows-spoofing.md#the-wine-ntoskrnl-companion-project).

#### B. Miscellaneous dw-proton Patches

**Directory:** `patches/stage2-dwproton/misc/`

| # | Patch | Target | Purpose | Arch Guard |
|---|-------|--------|---------|------------|
| 0001 | `0001-mmdevapi-allow-winealsa.patch` | `dlls/mmdevapi/` | ALSA driver under env flag | Portable |
| 0002 | `0002-kernel32-int3-stub-spoof.patch` | `dlls/kernel32/module.c` | **int3 stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher`** — defeats tpshell dispatcher probe. Commented `/* workaround for tpshell */` in original. | ⚠️ `#ifdef __x86_64__` |
| 0003 | `0003-kernel32-gate-int3-hack.patch` | `dlls/kernel32/module.c` | `needs_int3_hack()` gate: matches `Endfield.exe` OR `EM-Win64-Shipping.exe` + `PROTON_ENABLE_INT3_HACK=1` | ⚠️ `#ifdef __x86_64__` |
| 0004 | `0004-ntdll-NtDelayExecution-QPC.patch` | `dlls/ntdll/unix/sync.c` | Relative waits via `NtQueryPerformanceCounter` + busy-`select()`. Commit: "Some applications are very timing sensitive." | Portable |
| 0005 | `0005-wdfldr-stub-dll.patch` | `dlls/wdfldr.sys/` | WDF loader stub | Portable |
| 0006 | `0006-wdfldr-WdfVersionBind.patch` | `dlls/wdfldr.sys/` | WDF bind semi-implementation | Portable |
| 0007 | `0007-wdfldr-populate-table.patch` | `dlls/wdfldr.sys/` | WDF driver miniport unload table | Portable |
| 0008 | `0008-ntoskrnl-KeGetCurrentIrql.patch` | `dlls/ntoskrnl.exe/` | IRQL stub | Portable |
| 0009 | `0009-win32u-NtUserEnableMouseInPointer.patch` | `dlls/win32u/` | Mouse-in-pointer fix | Portable |
| 0010 | `0010-kernelbase-VersionService-delay.patch` | `dlls/kernelbase/` | Timing HACK for `VersionService.exe` (process-gated) | Portable |
| 0011 | `0011-ntdll-stop-unwinding-AV.patch` | `dlls/ntdll/` | Stop unwinding on access violation | Portable |
| 0012 | `0012-winex11-skip-overlay.patch` | `dlls/winex11.drv/` | Overlay window skip (X11-only, **macOS-irrelevant**) | Portable |

#### C. Build Fix

**Directory:** `patches/stage2-dwproton/build-fix/`

| Patch | Target | Purpose |
|-------|--------|---------|
| `0001-win32u-vulkan-SONAME-fallback.patch` | `dlls/win32u/vulkan.c` | `SONAME_LIBVULKAN` fallback so minimal build compiles |

---

### Historical: Removed Wintrust Bypass

The dw-proton tree **formerly** carried a wintrust signature-check bypass (`0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`) that forced `err = 0` when verifying `winex11.drv` / `winewayland.drv`. It was:
- The **only** detection-evasion patch dw-proton ever carried
- Renamed to `0002-misc/0008` in commit `b816be489`
- **Removed entirely** in `11.0-7` (absent from `wintrust_main.c`)
- **macOS-irrelevant** — targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv`

See [02-dwproton-ace-patches.md#the-wintrust-bypass--real-but-removed](02-dwproton-ace-patches.md#the-wintrust-bypass--real-but-removed).

---

## Script Reference

All scripts live under [`scripts/`](../scripts/) and are executable (`chmod +x`). They are designed to be run from the repository root.

### Build & Deployment Scripts

| Script | Purpose | Key Steps | Dependencies |
|--------|---------|-----------|--------------|
| [`build-wine.sh`](../scripts/build-wine.sh) | **Master build orchestrator** — builds the patched 64-bit Wine | `deps` → `fetch` → `apply` → `configure` → `build` | Homebrew: `bison`, `mingw-w64`, `meson`, `pkg-config`, `git`, `make`, `flex` |
| [`swap-into-crossover.sh`](../scripts/swap-into-crossover.sh) | Deploy patched modules into a copy of CrossOver.app | 1. Copy `/Applications/CrossOver.app` → staging<br>2. Swap 3 modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)<br>3. `install_name_tool -add_rpath "@loader_path/../../../lib64"` on `ntdll.so`<br>4. Ad-hoc re-sign bundle (`codesign --force --sign - --preserve-metadata=entitlements`)<br>5. Verify (`codesign --verify --deep --strict`)<br>6. Move to `/Applications/CrossOver_Endfield_Patch.app` | CrossOver 26.3 installed; `GPTK_DIR` optional for D3DMetal 4 |
| [`create-bottle.sh`](../scripts/create-bottle.sh) | Create/configure the "Arknights Endfield" bottle | `cxcreatebottle` → Windows 11 64-bit → set `CX_GRAPHICS_BACKEND=d3dmetal`, `D3DM_ENABLE_METALFX=1`, `WINEMSYNC=1` | CrossOver_Endfield_Patch.app |
| [`build-moltenvk.sh`](../scripts/build-moltenvk.sh) | Build patched MoltenVK from `patches/moltenvk/` | Full Xcode build; outputs to `build/moltenvk-build/` | Xcode (full), CMake, Python 3 |
| [`package.sh`](../scripts/package.sh) | Package built modules for distribution | Creates tarball of patched modules + MoltenVK | — |
| [`apply-modules.sh`](../scripts/apply-modules.sh) | Apply packaged modules to a CrossOver copy | Used by Patcher.app | — |

#### `build-wine.sh` Sub-commands

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB), git-init
./scripts/build-wine.sh apply      # Git-apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
./scripts/build-wine.sh all        # Run all of the above sequentially (~20–60 min)
```

**Build details:** [04-building-crossover-wine.md](04-building-crossover-wine.md) · [scripts/README.md](../scripts/README.md)

---

### Runtime & Debug Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| [`launch-endfield.sh`](../scripts/launch-endfield.sh) | Launch Endfield with proper environment, graphics args, and cleanup | `./scripts/launch-endfield.sh`<br>`DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only)<br>`DEBUG=1 ./scripts/launch-endfield.sh` (full CrossOver log)<br>`GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh` (experimental Vulkan) |
| [`01-capture-failure.sh`](../scripts/01-capture-failure.sh) | Capture a full failure log for bug reports | `./scripts/01-capture-failure.sh`<br>Output: `~/endfield-debug/YYYYMMDD-HHMMSS/` with `cxlog.txt`, `inventory.txt`, `macos-log.txt` |
| [`kill-wineserver.sh`](../scripts/kill-wineserver.sh) | Force-kill
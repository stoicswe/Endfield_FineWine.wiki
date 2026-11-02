# dwproton_ace_patches

## Overview

This page documents the **dw-proton (Dawn Winery) ACE anti-cheat patches** that form the foundation of Arknights: Endfield compatibility on Apple Silicon macOS via CrossOver Wine. These patches enable the game to pass ACE initialization checks that would otherwise block launch on Wine/CrossOver.

> **⚠️ Important:** The dw-proton patches span **two stages** of the Endfield fix. Stage 1 (protector/VMProtect fixes) is addressed by the Rosetta 2 signal-handling fixes in `patches/x64/stage1-macos/`. Stage 2 (ACE kernel-driver backports) is the content covered here. Both are required for a fully working setup.

See the [implementation roadmap](09-implementation-roadmap.md) for the staged approach, and [10-milestone-1-results.md](10-milestone-1-results.md) for the actual failure signature that prompted this work.

---

## Patch Inventory (Current-Tree `11.0-7`)

All patches below were verified against **dw-proton release `11.0-7`** (submodule commit `e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6` on the `base` branch). The file-based layout below is from the last snapshot that still had `patches/wine/` (`10.0-26`), but **every patch was confirmed still applied in `11.0-7`** via git diff against the live `wine-dwproton` fork.

| # | File | Function | Status |
|---|---|---|---|
| 0001 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState` | ✅ implemented |
| 0002 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `PsGetProcessImageFileName`, `SeLocateProcessImageName` | ✅ implemented |
| 0003 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `PsReferencePrimaryToken` (duplicate/alias) | ✅ implemented |
| 0004 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` | ✅ stubs |
| 0005 | `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | Export list for all above | ✅ exports |
| 0006 | `dlls/kernel32/module.c` | **int3-stub spoof** of `KiUserApcDispatcher` / `KiUserCallbackDispatcher` | ✅ compiled (`#ifdef __x86_64__`) |
| 0007 | `dlls/kernel32/module.c` | **Gate the int3 hack** — matches `Endfield.exe` / `EM-Win64-Shipping.exe` + `PROTON_ENABLE_INT3_HACK=1` | ✅ compiled |
| 0008 | `dlls/ntdll/unix/sync.c` | **`NtDelayExecution` via QPC** — relative waits using `NtQueryPerformanceCounter` + busy-`select()` | ✅ portable |
| 0009 | `dlls/wintrust/wintrust_main.c` *(historical)* | wintrust signature-check bypass (removed from `11.0-7`) | ❌ removed |
| 0010 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `create_process_object` fix — adjusts process-creation logging | ✅ fix |
| 0011 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `SeLocateProcessImageName` follow-up fix | ✅ fix |
| 0012 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `KeGetCurrentIrql` stub | ✅ stub |
| 0013 | `dlls/ntoskrnl.exe/ntoskrnl.c` | `PsGetProcessExitStatus` stub (known residual) | ⚠️ residual |
| 0014 | `dlls/ntoskrnl.exe/sync.c` | `MmCopyMemory` stub | ✅ implemented |
| 0015 | `dlls/ntoskrnl.exe/sync.c` | `MmMapLockedPagesSpecifyCache` / `MmBuildMdlForNonPagedPool` / `MmUnlockPages` / `MmMapLockedPages` | ✅ MDL implementations (ported from upstream) |
| 0016 | `dlls/ntoskrnl.exe/sync.c` | `PsGetProcessPeb` | ✅ implemented |
| 0017 | `dlls/ntoskrnl.exe/sync.c` | `KeIpiGenericCall` semi-stub (synchronous fallback) | ✅ implemented |
| 0018 | `dlls/ntoskrnl.exe/sync.c` | `KeTryToAcquireGuardedMutex` | ✅ implemented |
| 0019 | `dlls/ntoskrnl.exe/sync.c` | `ObDereferenceObjectDeferDelete` | ✅ implemented |
| 0020 | `dlls/ntoskrnl.exe/sync.c` | `KeAcquireGuardedMutexUnsafe` / `KeReleaseGuardedMutexUnsafe` | ✅ implemented |

> **File layout note:** In the current tree, these live as `patches/x64/stage2-dwproton/ace-core/0001-...` through `0020-...`, applied by `scripts/build-wine.sh` between the `misc` and `stage1-macos` patch sets. See [patches/README.md](../patches/README.md) for the full series and licensing (LGPL-2.1-or-later for Wine portions; dw-proton patches retain their upstream authors' rights).

---

## How the Patches Work Together

The dw-proton patches address **three independent ACE failure modes** that appear in sequence during Endfield initialization:

### 1. Environment Probing (`KiUser*Dispatcher` int3 spoof + gate)

- **What:** ACE's TenProtect "tpshell" (`EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to detect debugger presence and intercept dispatchers.
- **Fix:** Patch `dlls/kernel32/module.c` to return a naked `int3` (`0xCC`) stub for these two symbols when the running process is `Endfield.exe` or `EM-Win64-Shipping.exe` (or `PROTON_ENABLE_INT3_HACK=1` is set).
- **Gate:** The hack is `#ifdef __x86_64__`-guarded and gated by `needs_int3_hack()`, which checks the process image name and the environment variable. This is the **only configuration** where the int3 stub compiles — an x86_64 Wine under Rosetta 2 (the DIY FOSS build path).
- **Why it matters on macOS:** CrossOver on Apple Silicon is an x86_64 build translated by Rosetta 2, so the `#ifdef __x86_64__` is satisfied. A future native arm64 CrossOver would not include this fix.

### 2. Kernel API Surface (`ntoskrnl.exe` em-backports)

- **What:** ACE's kernel driver (`ACE-BASE.sys`) calls specific `ntoskrnl.exe` exports that stock Wine leaves unimplemented (e.g., `PsGetProcessSessionId`, `KeAcquireGuardedMutex`, `MmGetPhysicalMemoryRanges`).
- **Fix:** Implement/stub these functions in `dlls/ntoskrnl.exe/ntoskrnl.c` and export them via `ntoskrnl.exe.spec`. The full list is in the inventory table above.
- **Key detail:** `create_process_object` fix (patch 0010) adjusts how Wine logs process creation — it is the **only process-creation patch** in the set (no wineserver patch).
- **Timing:** `NtDelayExecution` QPC reimplementation (patch 0008) uses `NtQueryPerformanceCounter` + busy-`select()` because "some applications are very timing sensitive." Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync timing may diverge (risk #4 in [08](08-risks-unknowns-open-questions.md)).

### 3. Module Initialization & MDL Support

- **What:** ACE-CORE (post-Oct-2026 update) performs MDL/section-view operations (`MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`) that stock CrossOver 26.3's stub implementations return `NULL` for.
- **Fix:** Ported `upstream/0037,0039,0040,0042` (MDL implementations) + `dwproton/0007` (keep section views mapped while a locked MDL uses them) as `ace-core/0010`. These set `MDL_PAGES_LOCKED`, `MDL_SOURCE_IS_NONPAGED_POOL`, and defer `ZwUnmapViewOfSection` via a `mapped_views` list.
- **Result:** The NULL-deref and section-view write fault are both fixed. ACE-CORE now deliberately `KeBugCheckEx 0x65636154` ("Tace") — a later wall than the original `0x65636157` ("Wace") `DriverInit` check.

---

## Building with dw-proton Patches

The patches are applied automatically by the project's build system. Here's the workflow:

### 1. Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot: deps → fetch → apply → configure → build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.

### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle with an ad-hoc signature, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### 3. Create the Bottle and Install

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it via CrossOver's GUI, or use the Patcher's **Automated Setup…** which does the whole fresh install.

---

## Troubleshooting

### Common Issues & Fixes

| Symptom | Likely Cause | Fix |
|---|---|---|
| **ACE "driver error 13"** on launch | Patched `ntdll.so`/`ntoskrnl.exe` not loading; wrong CrossOver version launched | Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock. Check swap paths and module locations. |
| **Game crashes with `0x6CD268` execute-fault → stack overflow** | Stage 1 protector fault (VMProtect `0F 1F` NOP not skipped on Rosetta 2) | The Rosetta 2 NOP-skip fix in `patches/x64/stage1-macos/` is already applied via `build-wine.sh`. If still occurring, run `E1` experiment from [06](06-experiment-plan.md) to validate. |
| **White/blank screen after game update** | Game reset renderer to DirectX 12, which fails under CrossOver 26.3 (`vkd3d` can't compile DXIL shaders) | Re-select DirectX 11: use the launcher's **Launch with DirectX 11** dropdown, or launch with `-force-d3d11`. Vulkan also works through patched MoltenVK. |
| **DLSS turns scene black under DXMT** | CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter

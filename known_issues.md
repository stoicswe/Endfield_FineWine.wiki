# Known Issues

Comprehensive tracker of known issues, root causes, and workarounds for **Endfield_FineWine** — running *Arknights: Endfield* on Apple Silicon macOS via patched CrossOver Wine.

> **Last updated:** 2026-10-15
> **Status legend:** ✅ Fixed · 🔶 Workaround available · ❌ Unresolved · 🔬 Under investigation

---

## Table of Contents

1. [Installation & Setup](#installation--setup)
2. [Anti-Cheat / ACE](#anti-cheat--ace)
3. [Graphics & Rendering](#graphics--rendering)
4. [Performance & Memory](#performance--memory)
5. [Launcher & UI](#launcher--ui)
6. [Modding (EFMI / XXMI)](#modding--efmi--xxmi)
7. [Code Signing & Bundle](#code-signing--bundle)
8. [Known Issues Index (Quick Reference)](#known-issues-index-quick-reference)

---

## Installation & Setup

### 1. CrossOver version mismatch

**Status:** ❌ Unresolved (version-gated)

**Description:** The patched Wine modules must match the Wine ABI of the installed CrossOver. The build targets **CrossOver 26.3** specifically. Using a different version (e.g., 26.2, 27.0 Preview) will result in module swap failures or crashes.

**Symptoms:**
- `CrossOver.app is version X, expected 26.3` error
- Game fails to launch after module swap
- Wine crashes on startup

**Workaround:** Install the exact CrossOver version required. Check your current version:
```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```bash

**Related:** [installation.md §Requirements](installation.md#requirements) · [troubleshooting.md](troubleshooting.md)

---

### 2. Bottle created in stock CrossOver opens stock CrossOver

**Status:** 🔶 Workaround available

**Description:** CrossOver stamps every program launcher and bottle it creates with the bundle identifier of the CrossOver app that created it. Bottles or launchers made in the **stock** `CrossOver.app` will keep opening the stock app — bypassing all anti-cheat patches.

**Symptoms:**
- Clicking a bottle's program opens the stock CrossOver
- Old `Arknights Endfield.app` stubs in `~/Applications/CrossOver/` launch stock CrossOver
- Game crashes immediately (missing patched modules)

**Workaround:** Always create bottles and install the launcher **from the patched app** (`CrossOver_Endfield_Patch.app`). Remove any stock-created launchers:
```bash
rm -rf ~/Applications/CrossOver/*
```bash
Then recreate everything from the patched copy. The **FineWine Patcher.app** → **Automated Setup…** handles this automatically.

**Related:** [installation.md §4](installation.md#4-create-the-bottle-and-install-the-game) · [troubleshooting.md](troubleshooting.md#setup--deployment)

---

### 3. GPTK4 / D3DMetal 4 not bundled (must be downloaded separately)

**Status:** 🔶 Workaround available (documented)

**Description:** Apple's Game Porting Toolkit 4 (GPTK4) is **evaluation-only software** and cannot be redistributed. This repository does not bundle it. GPTK4 provides D3DMetal 4 (DirectX 12 → Metal 4, MetalFX frame generation, HDR) and significantly improves performance.

**Workaround:** Download the *"Evaluation environment for Windows games 4.x"* DMG from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/), mount it, and either:
- Use the **FineWine Patcher.app** (mount the DMG first, then the optional GPTK4 step installs it)
- Run `swap-into-crossover.sh` with `GPTK_DIR` pointing at the DMG's `redist/lib/external`

**Note:** GPTK4 requires **macOS 27 (beta)**. On macOS 26, the bundled D3DMetal 3.0 is the matched version — no action needed.

**Related:** [graphics-performance.md §Installing GPTK4](graphics-performance.md#installing-gptk4-optional) · [technical.md §5](technical.md#5-graphics-translation-pipeline)

---

## Anti-Cheat / ACE

### 4. ACE-CORE regression: `KeBugCheckEx 0x65636157` ("Wace")

**Status:** ✅ Fixed (patched)

**Description:** A late-2026 Endfield update replaced the ACE kernel driver `ACE-BASE.sys` with a new `ACE-CORE<version>.sys`. The new driver's `DriverEntry` deliberately calls `KeBugCheckEx 0x65636157` because it inspects the `DriverInit` return address and rejects it when bits 48–63 are clear (user-space = Wine/emulator).

**Root cause:** ACE-CORE validates that the driver was invoked by the kernel by checking the return address on the stack. Wine's driver entry path provides a user-space address, failing the check.

**Fix:** `patches/stage2-dwproton/ace-core/0003` (ported from `mary-ext/crossover-wine-endfield` `dwproton/0004`) ORs `0xFFFF800000000000` into the return address before jumping to `DriverInit`.

**Related:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md) · [troubleshooting.md](troubleshooting.md#setup--deployment)

---

### 5. ACE-CORE requires `lsass.exe` (not present in stock CrossOver)

**Status:** ✅ Fixed (patched)

**Description:** ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` when none exists. Stock CrossOver 26.3 / Wine 11.0 has no `lsass.exe`.

**Fix:** `patches/stage2-dwproton/ace-core/0007` (ported from `macos/0007`) adds `programs/lsass` + starts it from `wineboot`, ships `lsass.exe` + a patched `wineboot.exe`. After deploying, ensure `wineboot` re-runs so the `lsass.exe` stub is started (recreate the bottle, or run `wineboot`/restart the bottle).

**Related:** [14-ace-core-regression.md §11](project-information/14-ace-core-regression.md#11-the-downstream-fix)

---

### 6. ACE-CORE watchdog: `KeBugCheckEx 0x65636154` ("Tace") — cosmetic but unresolved

**Status:** ❌ Unresolved (cosmetic — gameplay unaffected)

**Description:** After the `0x65636157` and MDL/section-view walls are cleared, the `ACE-CORE*.sys` drivers load successfully and the game is playable — but they still raise `KeBugCheckEx 0x65636154` ("Tace") from a background thread ~1 second after init. The Service Control Manager reports both services `STOPPED` (exit 1067 = `ERROR_PROCESS_ABORTED`).

**Root cause:** ACE-CORE registers three callbacks (`PsSetCreateProcessNotifyRoutineEx`, `PsSetCreateThreadNotifyRoutine`, `PsSetLoadImageNotifyRoutineEx`) and spawns a worker thread that waits on two unsignaled auto-reset events (`BBD0`/`BC10`) with a 1-second timeout. When the timeout expires, it deliberately bug-checks. All three callbacks are dead in Wine — they never deliver the events ACE is waiting for.

**Why gameplay is unaffected:** Wine's `KeBugCheckEx` does not halt anything — it logs and `ExitProcess()`es the host. The two CORE drivers live in `winedevice.exe` service hosts. The game (`Endfield.exe`) and user-mode ACE path run in their own processes and stay connected.

**Investigation exhausted:** Every Wine-side event mechanism has been tested (process/thread create notify, Ob callbacks in-process and cross-process, device IRP, user-mode load-image notify) — none signal the watchdog. The trigger is a VMProtect-virtualized internal consistency check that cannot be satisfied by delivering kernel events.

**Related:** [14-ace-core-regression.md §13](project-information/14-ace-core-regression.md#13-the-mdlsection-view-fix) · [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md#139-runtime-tace-is-a-timed-notify-routine-handshake)

---

### 7. Old ACE-BASE driver: `KeBugCheckEx` on `PsGetProcessExitStatus` (minor)

**Status:** 🔶 Workaround available (harmless)

**Description:** On older ACE builds, an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus`. This is **not** a blocker — the game reaches login regardless.

**Workaround:** Add `PsGetProcessExitStatus` as an em-backport stub to silence the abort (trivial follow-up, not load-bearing).

**Related:** [13-working-solution.md](project-information/13-working-solution.md#follow-ups-polish-not-blockers)

---

### 8. ACE Center dialog: `(1-1812-1020)` — "An exception occurred when the game security component was running"

**Status:** ❌ Unresolved

**Description:** After the MDL/section-view fix, the game shows ACE's own dialog and exits with error `(1-1812-1020)`. The game main thread sits in the `EndfieldBase.dll` protector, loads `msimg32.dll`, then builds the error dialog. No Wine-level crash — no unhandled fault in any ACE module.

**Root cause:** ACE-CORE's driver host (`winedevice.exe`) calls `MmProbeAndLockPages` → `MmMapLockedPagesSpecifyCache` (stub in stock CrossOver, returns NULL) → `MmUnlockPages`. ACE dereferences the NULL map pointer.

**Fix:** `patches/stage2-dwproton/ace-core/0010` implements the MDL functions (`MmProbeAndLockPages`, `MmUnlockPages`, `MmBuildMdlForNonPagedPool`, `MmMapLockedPagesSpecifyCache`, `MmUnmapLockedPages`) + `dwproton/0007` (keep section views mapped while a locked MDL uses them). After deploying, the `wineserver` must be shipped for this to take effect.

**Related:** [14-ace-core-regression.md §12.3](project-information/14-ace-core-regression.md#123-the-new-wall-ace-center-1-1812-1020)

---

## Graphics & Rendering

### 9. White / blank screen after a game update (DirectX 12 reset)

**Status:** 🔶 Workaround available (very common)

**Description:** The game ships an update that resets its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` → white/blank screen).

**Workaround:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button)
- Or launch with `-force-d3d11` flag
- Or use `scripts/launch-endfield.sh` (which appends `-force-d3d11`)

**Vulkan also works** through the patched MoltenVK the Patcher bundles. Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

**Related:** [graphics-performance.md §Renderer](graphics-performance.md#renderer-directx-11-recommended-or-vulkan) · [troubleshooting.md → In-game graphics](troubleshooting.md#in-game-graphics)

---

### 10. DLSS turns scene black under stock DXMT (`NGX: missing evaluation parameter Color`)

**Status:** 🔶 Workaround available (use TAAU/FSR3)

**Description:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers. The missing conversion in `castable()` makes the lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

**Workaround:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not install this DXMT fix.

**Related:** [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds) · [troubleshooting.md → In-game graphics](troubleshooting.md#in-game-graphics)

---

### 11. `unityplayer.dll` "missing or corrupt" (error 1114)

**Status:** 🔶 Workaround available

**Description:** A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.

**Workaround:**
- Restore CrossOver's default `d3d11/d3d12/dxgi.dll`
- Launch via the Gryphline launcher (it sets up the game's working directory)
- If you overwrote the D3D DLLs with `apple_gptk` copies, restore them from a stock `CrossOver.app`

**Related:** [troubleshooting.md → In-game graphics](troubleshooting.md#in-game-graphics)

---

### 12. High Resolution Mode renders a white screen

**Status:** 🔶 Workaround available

**Description:** The bottle's Advanced Settings → High Resolution Mode (192 DPI, disables pixel doubling) causes a white screen.

**Workaround:** Leave it **off**.

**Related:** [troubleshooting.md → In-game graphics](troubleshooting.md#in-game-graphics)

---

### 13. Vulkan mode: GPU hang after teleporting to Snowy Forest

**Status:** ✅ Fixed (patched MoltenVK)

**Description:** On stock MoltenVK, teleporting to Snowy Forest can hang the GPU, causing macOS to kill WindowServer (which logs you out).

**Fix:** The patched MoltenVK bundled by the Patcher (ported from `mary-ext`'s fork) fixes this. With an older/stock MoltenVK, play that area in DirectX 11.

**Related:** [graphics-performance.md §The Vulkan renderer](graphics-performance.md#the-vulkan-renderer) · [troubleshooting.md → In-game graphics](troubleshooting.md#in-game-graphics)

---

### 14. Vulkan mode: bushes/grass render as odd, stretched polygons

**Status:** 🔶 Workaround available

**Description:** After updating the patched MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), the game's Vulkan pipeline cache is stale. `vulkan_pso_cache.bin` holds MSL/pipelines compiled under the previous module build; the game can reuse entries that no longer match and draw meshes with wrong shader/descriptor data.

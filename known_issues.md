# Known Issues

This page documents known issues with **Endfield_FineWine**, their current status, workarounds, and links to relevant documentation. Issues are categorized by component and tagged with their resolution status.

---

## Status Legend

| Tag | Meaning |
|-----|---------|
| ✅ **Fixed** | Resolved in a released version |
| 🔧 **Workaround** | Functional workaround exists |
| 🔍 **Investigating** | Root cause identified, fix in progress |
| 📝 **Documented** | Known limitation, documented behavior |
| ❓ **Open** | Under investigation, no workaround yet |

---

## Anti-Cheat / ACE Issues

### ACE-CORE Driver Bugcheck `0x65636157` ("Wace")

**Status:** ✅ **Fixed** (v1.2.0+)  
**Affects:** Endfield updates from late 2026 onward  
**Symptoms:** Game fails to launch; log shows `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0` during `ACE-CORE*.sys` driver initialization.

**Root Cause:** The new `ACE-CORE` kernel driver validates that its `DriverInit` return address has kernel-space high bits (bits 48–63 set). Wine's user-space return address fails this check.

**Fix:** Patched `ntoskrnl.exe` to set kernel bits on the return address before calling `DriverInit` (ported from `mary-ext/crossover-wine-endfield` `dwproton/0004`). Also added `lsass.exe` stub required by ACE-CORE's process scan.

**References:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md) · [Issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43)

---

### ACE-CORE Watchdog Bugcheck `0x65636154` ("Tace")

**Status:** 📝 **Documented** (cosmetic, gameplay unaffected)  
**Affects:** All versions with ACE-CORE fix applied  
**Symptoms:** ~1 second after driver load, `KeBugCheckEx 65636154` fires from a background thread. Service Control Manager reports both ACE-CORE services as `STOPPED` (exit code 1067).

**Root Cause:** ACE-CORE registers kernel callbacks (`PsSetCreateProcessNotifyRoutineEx`, `PsSetCreateThreadNotifyRoutine`, `PsSetLoadImageNotifyRoutineEx`) and spawns a watchdog thread that waits 1 second for an event. Wine's callback implementations are stubs that never fire, so the watchdog times out and bugchecks.

**Impact:** **Cosmetic only.** The user-mode ACE path (`ACE-Base64.dll`, `ACE-Service64.exe`) runs in a separate process and stays connected. Gameplay is fully functional.

**Workaround:** None needed — the game plays normally. This is a known limitation of Wine's kernel callback emulation.

**References:** [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md#139-runtime-tace-is-a-timed-notify-routine-handshake)

---

### ACE "Driver Error 13" on Launch

**Status:** ✅ **Fixed** (v1.0.0+)  
**Affects:** Initial launch attempts without patched modules  
**Symptoms:** ACE reports "driver error 13" and aborts.

**Root Cause:** Rosetta 2 mis-classifies the privileged instruction `mov rbx, cr3` (CR3 register read) as an illegal opcode instead of a General Protection Fault. Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`, causing ACE's anti-VM check to fail.

**Fix:** Added privileged-instruction detection in `signal_x86_64.c` to deliver correct exception code.

**References:** [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) · [technical.md §2](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes)

---

## Graphics & Rendering Issues

### White/Blank Screen After Game Update

**Status:** 🔧 **Workaround**  
**Affects:** Any version after a game update  
**Symptoms:** Game launches but displays a white or blank screen.

**Root Cause:** Game updates frequently reset the renderer to **Vulkan** or **DirectX 12**, neither of which work reliably under CrossOver 26.3. DX12 fails with `Cannot load DXIL conversion library`; Vulkan requires a newer MoltenVK than CrossOver bundles.

**Workaround:** Force **DirectX 11** mode:
- In the Gryphline launcher: use the dropdown next to **Start** → **Launch with DirectX 11** (passes `-force-d3d11`)
- Or launch directly: `scripts/launch-endfield.sh` (includes `-force-d3d11`)

**⚠️ Do NOT** fix this by overwriting `d3d11.dll`/`d3d12.dll`/`dxgi.dll` with `apple_gptk` copies — this breaks `unityplayer.dll` initialization (Windows error 1114).

**References:** [graphics-performance.md](graphics-performance.md) · [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### DXMT: DLSS Causes Black Screen (`NGX: missing evaluation parameter Color`)

**Status:** 🔧 **Workaround** (fixed in upstream DXMT, not in CrossOver 26.3)  
**Affects:** CrossOver 26.3 bundled DXMT 0.80  
**Symptoms:** Enabling DLSS in-game turns the scene black; log shows `NGX: missing evaluation parameter Color`.

**Root Cause:** DXMT 0.80's `nvngx.dll` cannot retrieve textures stored via `SetVoidPointer` as `ID3D11Resource*` — a parameter conversion bug in `castable()`.

**Workaround:** Use **TAAU** or **AMD FSR3** upscaling instead of DLSS on stock CrossOver 26.3.

**Fix Status:** Upstream fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). Will be resolved when CrossOver updates its bundled DXMT.

**References:** [technical.md#dlss-under-dxmt-stock-and-patched-builds](technical.md#dlss-under-dxmt-stock-and-patched-builds) · [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### Vulkan: Black Screen After Changing FPS/V-Sync

**Status:** 🔧 **Workaround**  
**Affects:** CrossOver 26.2 bundled MoltenVK 1.2.10  
**Symptoms:** After changing FPS limit or V-Sync in Vulkan mode, the window goes black. Game continues running but won't close normally.

**Root Cause:** MoltenVK 1.2.10 doesn't survive swapchain recreation ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).

**Workaround:**
- Use DirectX 11 mode instead (recommended)
- Or upgrade MoltenVK to 1.4.2+ (done automatically by `swap-into-crossover.sh`)
- To force-close:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

**References:** [graphics-performance.md#experimental-the-vulkan-renderer](graphics-performance.md#experimental-the-vulkan-renderer) · [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### Vulkan: Logged Out After Teleporting to Snowy Forest

**Status:** 🔍 **Investigating** (patched MoltenVK available)  
**Affects:** Vulkan mode with stock MoltenVK  
**Symptoms:** Teleporting to Snowy Forest area causes GPU hang → macOS kills WindowServer → user logged out.

**Workaround:** Play that area in DirectX 11 mode. The repo's patched MoltenVK (`patches/moltenvk`, from `mary-ext`'s fork) aims to fix this.

**References:** [Issue #22](https://github.com/stoicswe/Endfield_FineWine/issues/22) · [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)

---

### Vulkan: Stretched/Blocky Bushes & Grass After MoltenVK Update

**Status:** 🔧 **Workaround**  
**Affects:** Vulkan mode after updating MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`  
**Symptoms:** Vegetation renders as odd stretched polygons or blocky lines.

**Root Cause:** Stale Vulkan pipeline cache (`vulkan_pso_cache.bin`) compiled with previous MoltenVK version. The cache is reused but shader/descriptor data no longer matches.

**Workaround:** Delete the pipeline cache and let the game rebuild it:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
Next launch will be slower while pipelines recompile.

**References:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### High Resolution Mode Causes White Screen

**Status:** 📝 **Documented**  
**Affects:** Bottle setting "High Resolution Mode" (RetinaMode)  
**Symptoms:** White screen when enabled.

**Workaround:** Leave **High Resolution Mode OFF** in bottle Advanced Settings.

**References:** [Issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2) · [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### `unityplayer.dll` Error 1114 ("Missing or Corrupt")

**Status:** 🔧 **Workaround**  
**Affects:** Direct launch of `Endfield.exe` without launcher, or after swapping graphics DLLs  
**Symptoms:** `unityplayer.dll` fails to initialize with Windows error 1114.

**Root Cause:** Usually caused by:
1. Overwriting CrossOver's default `d3d11`/`d3d12`/`dxgi.dll` with `apple_gptk` copies
2. Launching `Endfield.exe` directly without the launcher's working directory setup

**Workaround:**
- Restore CrossOver's default D3D DLLs from a stock `CrossOver.app`
- Launch via the Gryphline launcher (use `Arknights Endfield.app` alias)
- Or use `scripts/launch-endfield.sh` which sets up the environment correctly

**References:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics) · [installation.md#5-run-the-game](installation.md#5-run-the-game)

---

## Launcher & Startup Issues

### Gryphline Launcher Crashes Immediately (QtWebEngine Renderer)

**Status:** ❓ **Open** (unresolved, workaround exists)  
**Affects:** Starting launcher via CrossOver GUI's **Start** button  
**Symptoms:** Launcher window appears for 1–2 seconds then closes. Log shows `QtWebEngineProcess.exe` (renderer) crashing with `0xe0000008` (Chromium OOM fatal) in `CompositorTileWorker` threads.

**Root Cause:** Chromium's compositor/shared-memory path fails under Wine. Instrumented Wine syscalls show **no failing kernel calls** — the OOM is decided inside Chromium, not triggered by Wine.

**Workaround:** Use the **direct wine path** instead of the CrossOver GUI:
- Double-click **`Arknights Endfield.app`** (created next to patched CrossOver by installer/Patcher) — opens launcher via `wine --cx-app`
- Or launch game directly: `scripts/launch-endfield.sh` (bypasses launcher entirely)

**References:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) · [troubleshooting.md#setup--deployment](troubleshooting.md#setup--deployment)

---

### Launcher Not Listed in CrossOver Bottle (Only "Uninstall GRYPHLINK")

**Status:** 🔧 **Workaround**  
**Affects:** After installing launcher from command line  
**Symptoms:** CrossOver bottle page shows only "Uninstall GRYPHLINK", no launch button.

**Root Cause:** Launcher shortcuts not registered with CrossOver's menu system.

**Workaround:** Re-register shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

**References:** [troubleshooting.md#setup--deployment](troubleshooting.md#setup--deployment)

---

### Two Copies of Game Running Simultaneously

**Status:** 📝 **Documented** (user error)  
**Affects:** Starting game via both launcher and `launch-endfield.sh`  
**Symptoms:** "The process cannot access the file…" errors in `Player.log`; conflicts over game files.

**Workaround:** Quit both instances and start only one. Use either the launcher **or** `launch-endfield.sh`, not both.

**References:** [troubleshooting.md#general](troubleshooting.md#general)

---

## Deployment & Code Signing Issues

### "CrossOver_Endfield_Patch is Damaged and Can't Be Opened" / Exit 137

**Status:** ✅ **Fixed** (re-seal procedure documented)  
**Affects:** After manual edits to patched app, or first launch of improperly signed bundle  
**Symptoms:** macOS reports app as damaged; binaries killed with exit code 137 (SIGKILL).

**Root Cause:** Bundle's code signature seal is broken. macOS enforces signature validation on first launch.

**Fix:** Re-seal the bundle properly:
```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python
**Important:** Click **Cancel** (not *Move to Trash*) on the "damaged" dialog, then re-run `./scripts/swap-into-crossover.sh` which handles re-sealing automatically.

**References:** [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) · [troubleshooting.md#setup--deployment](troubleshooting.md#setup--deployment)

---

### "CrossOver.app is Version X, Expected 26.3"

**Status:** 📝 **Documented** (version requirement)  
**Affects:** Running swap script with wrong CrossOver version  
**Symptoms:** Script aborts with version mismatch error.

**Fix:** Install **CrossOver 26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover). The patched modules must match the Wine 11.0 ABI.

**References:** [installation.md#requirements](installation.md#requirements)

---

### CrossOver GUI App Stubs Report as Damaged

**Status:** 📝 **Documented** (known limitation)  
**Affects:** Per-program app stubs in `~/Applications/CrossOver/` (also found via Spotlight/Launchpad)  
**Symptoms:** `codesign` reports "code has no resources but

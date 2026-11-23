# Known Issues

This page documents known issues with **Endfield_FineWine** (both FineWine standalone and FineWine Patcher), their current status, workarounds, and tracking references. Issues are organized by component and severity.

> **Last Updated:** 2026-11-23  
> **Applies to:** FineWine 1.2.x / FineWine Patcher 1.1.x / CrossOver 26.3 patched builds

---

## 📋 Issue Status Legend

| Badge | Meaning |
|-------|---------|
| 🟢 **Fixed** | Resolved in a released version |
| 🟡 **Workaround** | Usable workaround exists |
| 🔴 **Open** | No fix or workaround yet |
| 🟠 **Investigating** | Root cause being analyzed |
| ⚪ **Won't Fix** | By design / out of scope |

---

## 🎮 FineWine Patcher (CrossOver 26.3 Patched Build)

### Anti-Cheat / ACE Issues

| # | Issue | Status | Affected Versions | Workaround / Notes | Tracking |
|---|-------|--------|-------------------|-------------------|----------|
| 1 | **ACE-CORE driver `KeBugCheckEx 0x65636154` ("Tace")** — background watchdog times out after ~1s; SCM reports services `STOPPED` exit 1067 | 🟡 Workaround | CrossOver 26.3 + patched modules (all versions since Oct 2026) | Gameplay is **unaffected** — user-mode ACE path stays connected. Kernel component is not running but game plays normally. | [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43) · [14-ace-core-regression.md](../project-information/14-ace-core-regression.md) |
| 2 | **ACE "driver error 13" on fresh install** — patched `ntdll.so`/`ntoskrnl.exe` not loading | 🟢 Fixed | CrossOver 26.3 patched builds | Verify swap paths; ensure launching **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver. Re-run `swap-into-crossover.sh` if needed. | [troubleshooting.md#setup--deployment](../troubleshooting.md#setup--deployment) |
| 3 | **ACE-CORE `0x65636157` ("Wace") bugcheck at `DriverEntry`** — new driver introduced Oct 2026 | 🟢 Fixed | CrossOver 26.3 before `ace-core/0003` patch | Fixed by `dwproton/0004` (return-address kernel-bit fix) + `macos/0007` (`lsass.exe` stub). Requires patched modules from Oct 2026 or later. | [14-ace-core-regression.md](../project-information/14-ace-core-regression.md#-update-2026-10-15-the-fix-is-in-mary-extcrossover-wine-endfield) |

### Launcher / Gryphlink Issues

| # | Issue | Status | Affected Versions | Workaround / Notes | Tracking |
|---|-------|--------|-------------------|-------------------|----------|
| 4 | **Launcher window closes immediately** (QtWebEngine/Chromium renderer crash `0xe0000008`) | 🟡 Workaround | All versions | **Do not use CrossOver GUI "Start" button.** Launch via CLI:<br>`CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`<br>`"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` | [15-launcher-qtwebengine-crash.md](../project-information/15-launcher-qtwebengine-crash.md) · [troubleshooting.md](../troubleshooting.md#setup--deployment) |
| 5 | **Launcher not listed in bottle** (shows only "Uninstall GRYPHLINK") | 🟢 Fixed | All versions | Re-register shortcuts:<br>`/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` | [troubleshooting.md](../troubleshooting.md#setup--deployment) |
| 6 | **Black margin around launcher window** (rounded corners + shadow not composited) | 🟢 Fixed | CrossOver 26.x | Fixed by `patches/x64/stage1-macos/0009` + `0010` (x64) and `patches/ARM/winemac-shim` (ARM). Included in FineWine Patcher 1.1.0+. | [16-launcher-black-margin.md](../project-information/16-launcher-black-margin.md) |
| 7 | **CN Hypergryph launcher never shows window with D3DMetal** | 🟢 Fixed | CrossOver 26.3 + GPTK 4.0b3+ | Caused by D3DMetal 4.0b3 framework + CrossOver 3.0 DLL mismatch. Patcher shows **Repair D3DMetal**; Automated Setup repairs automatically. | [18-d3dmetal-glue-mismatch.md](../project-information/18-d3dmetal-glue-mismatch.md) |

### Graphics / Rendering Issues

| # | Issue | Status | Affected Versions | Workaround / Notes | Tracking |
|---|-------|--------|-------------------|-------------------|----------|
| 8 | **White/blank screen after game update** | 🟡 Workaround | All versions | Game update reset renderer to **DirectX 12** (unsupported). **Fix:** Use launcher's **Launch with DirectX 11** dropdown, or add `-force-d3d11` launch flag. Vulkan also works via patched MoltenVK. | [troubleshooting.md#in-game-graphics](../troubleshooting.md#in-game-graphics) · [graphics-performance.md](../graphics-performance.md) |
| 9 | **DXMT: DLSS enables → black screen** (`NGX: missing evaluation parameter Color`) | 🟡 Workaround | CrossOver 26.3 (bundled DXMT 0.80) | Use **TAAU** or **AMD FSR3** instead. Fixed DXMT build (with [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) enables DLSS via MetalFX. FineWine 1.2.3 does not replace DXMT. | [technical.md#dlss-under-dxmt-stock-and-patched-builds](../technical.md#dlss-under-dxmt-stock-and-patched-builds) · [graphics-performance.md](../graphics-performance.md) |
| 10 | **DXMT: white screen after resolution/V-Sync/focus change** | 🟡 Workaround | CrossOver 26.3 (Wine 11.0) | Use **Fullscreen Window** mode; avoid changing V-Sync. Restore V-Sync via registry if saved broken:<br>`wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f` | [troubleshooting.md#in-game-graphics](../troubleshooting.md#in-game-graphics) |
| 11 | **Vulkan: logout on teleport to Snowy Forest** (GPU hang → WindowServer killed) | 🟢 Fixed | CrossOver 26.x + stock MoltenVK 1.2.10 | Fixed by patched MoltenVK 1.4.2 (bundled in FineWine Patcher 1.1.0+). Or play that area in DirectX 11 mode. | [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22) · [graphics-performance.md#the-vulkan-renderer](../graphics-performance.md#the-vulkan-renderer) |
| 12 | **Vulkan: stretched/blocky bushes/grass after MoltenVK update** | 🟡 Workaround | All versions with MoltenVK updates | Stale pipeline cache. **Fix:** Delete `vulkan_pso_cache.bin`:<br>`rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` | [troubleshooting.md#in-game-graphics](../troubleshooting.md#in-game-graphics) |
| 13 | **`unityplayer.dll` "missing or corrupt" (error 1114)** | 🟢 Fixed | All versions | Caused by swapping graphics DLLs (`d3d11/d3d12/dxgi.dll` with `apple_gptk` copies). **Fix:** Restore CrossOver's default DLLs; launch via Gryphline launcher. | [troubleshooting.md#in-game-graphics](../troubleshooting.md#in-game-graphics) |
| 14 | **High Resolution Mode (bottle setting) → white screen** | 🟢 Fixed | All versions | **Leave High Resolution Mode OFF.** Known issue [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2). | [troubleshooting.md#in-game-graphics](../troubleshooting.md#in-game-graphics) |

### Deployment / Code-Signing Issues

| # | Issue | Status | Affected Versions | Workaround / Notes | Tracking |
|---|-------|--------|-------------------|-------------------|----------|
| 15 | **"CrossOver_Endfield_Patch is damaged and can't be opened"** / binaries killed (exit 137) | 🟢 Fixed | All versions | Bundle signature seal broken. **Fix:** Click **Cancel** (not Move to Trash), re-run `./scripts/swap-into-crossover.sh` (re-seals bundle). Manual re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` | [05-swapping-into-crossover.md](../project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) · [troubleshooting.md](../troubleshooting.md#setup--deployment) |
| 16 | **Clicking bottle program opens stock CrossOver** | 🟢 Fixed | All versions | CrossOver bakes creating app's bundle ID into launchers. **Fix:** Delete `~/Applications/CrossOver/…` stubs; recreate bottle/install launcher **from patched app**. Automated Setup does this. | [troubleshooting.md](../troubleshooting.md#setup--deployment) |
| 17 | **Program returns exit 11 with only `msync:` lines in error dialog** | 🟡 Workaround | All versions | The two `msync:` lines are normal startup output; dialog truncated real error. **Debug:** Run via CLI to see full error:<br>`CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`<br>`"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe` | [troubleshooting.md](../troubleshooting.md#setup--deployment) |

### Memory / Performance Issues

| # | Issue | Status | Affected Versions | Workaround / Notes | Tracking |
|---|-------|--------|-------------------|-------------------|----------|
| 18 | **Freeze with sound playing on 16 GB Mac** (memory-pressure freeze) | 🟡 Workaround | 16 GB Macs | Swap climbs >6 GB, free memory ~0. **Fix:** Force-quit `Endfield.exe`, free memory (quit browsers/Discord), relaunch. Lower Texture Quality, Volumetric Fog/Cloud. Use DXMT backend (uses ~half RAM of D3DMetal). | [14-performance-on-16gb-macs.md](../project-information/14-performance-on-16gb-macs.md#the-memory-pressure-freeze) |
| 19 | **MacBook Air: severe thermal throttling / unplayable** | ⚪ Won't Fix | All MacBook Air models | **No active cooling.** Sustained Rosetta 2 translation generates continuous heat. **Requirement:** Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini). | [performance.md](../performance.md#-macbook-air--off-limits) |
| 20 | **Shader compilation stutter (first encounters)** | 🟡 Workaround | All versions | Occasional stutters on new effects/areas. Diminishes as DXMT shader cache warms. Cap FPS at 60 for steadier pacing. | [performance.md](../performance.md) |

---

## 🍷 FineWine Standalone (Native ARM64 Wine + FEX)

| # | Issue | Status | Affected Versions | Workaround / Notes | Tracking |
|---|-------|--------|-------------------|-------------------|----------|
| 21 | **32-bit games untested** | 🔴 Open | FineWine 1.2.x | 32-bit installers/programs work; 32-bit games not tested. | [finewine-app/README.md](../finewine-app/README.md) |
| 22 | **Direct game launch (`launch-endfield.sh`) stops at black window** | 🟡 Workaround | FineWine 1.2.x | **Not supported.** Use Gryphline launcher instead. Direct launch kept for reference only. | [installation.md#5-run-the-game](../installation.md#5-run-the-game) |
| 23 | **ARM64 Wine: no memory below 4 GB** (blocks 32-bit code) | 🟢 Fixed | FineWine runtime (Wine 11.21+) | Fixed by runtime patches `0002` (x18/low memory), `0003` (writable+executable pages), `0004` (shared page reads). | [20-finewine-runtime-spike.md](../project-information/20-finewine-runtime-spike.md) |
| 24 | **FEX: x18 register not preserved on macOS** | 🟢 Fixed | FineWine runtime | Fixed by `patches/fex/0001` (thread-specific data slot 6 for TEB). | [20-finewine-runtime-spike.md](../project-information/20-finewine-runtime-spike.md) |
| 25 | **Code rewrite on 16K pages: old translations run** | 🟢 Fixed | FineWine runtime | Fixed by `patches/fex/0013` + `0014` (trap whole 16K host pages). Found via HoYo launcher crash (issue 128). | [33-rewritten-code-and-16k-pages.md](../project-information/33-rewritten-code-and-16k-pages.md) |
| 26 | **GPTK/D3DMetal cannot be used** (x86_64 only) | ⚪ Won't Fix | FineWine runtime | Apple's GPTK is x86_64-only; ARM64 process cannot load it. Use **DXMT** for D3D11. | [20-finewine-runtime-spike.md](../project-information/20-finewine-runtime-spike.md#direct3d-dxmt-works-gptk-cannot-be-used) |
| 27 | **Intermittent hang at window teardown (OpenGL)** | 🔴 Open | FineWine runtime | ~1 in 8 runs of 32-bit `d3d9-draw.c` hangs on `NSOpenGLContext` dealloc. Not fixed; test script uses time limit. | [25-32-bit-programs-and-installers.md](../project-information/25-3
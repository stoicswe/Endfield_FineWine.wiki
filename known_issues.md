# Known Issues

This page documents known issues with **FineWine** and **FineWine Patcher** when running **Arknights: Endfield** on Apple Silicon macOS. Issues are categorized by component and include status, workarounds, and links to detailed documentation.

> **Last Updated:** 2026-12-04  
> **FineWine Version:** 1.2.3+  
> **CrossOver Version:** 26.3 (patched)

---

## 📋 Quick Reference Table

| Category | Issue | Status | Workaround |
|----------|-------|--------|------------|
| **Launcher** | QtWebEngine renderer crashes on GUI launch | 🔴 Unresolved | Launch via `wine --cx-app` |
| **Launcher** | Black window on direct `Endfield.exe` launch | 🟡 Known | Use Gryphline launcher |
| **Graphics** | DLSS black screen on stock DXMT 0.80 | 🟡 Workaround | Use TAAU or AMD FSR3 |
| **Graphics** | White screen after resolution/V-Sync change | 🟡 Workaround | Use Fullscreen Window mode |
| **Graphics** | Vulkan: logout on Snowy Forest teleport | 🟢 Fixed (patched MoltenVK) | Use DX11 or patched MoltenVK |
| **Performance** | Memory-pressure freeze on 16 GB Macs | 🟡 Mitigated | Close background apps, lower settings |
| **Anti-Cheat** | ACE "driver error 13" | 🟢 Fixed | Use patched CrossOver |
| **Input** | Keys not working with Chinese IME | 🟢 Fixed (runtime 0061/0114) | Switch to ABC/English input |
| **Installation** | Stock CrossOver launchers open instead of patched | 🟢 Fixed | Delete `~/Applications/CrossOver/` stubs |
| **D3DMetal** | CN launcher crash on D3DMetal 4.0b3+ | 🟢 Fixed | Patcher repairs automatically |

---

## 🎮 Launcher Issues

### 1. Gryphline Launcher QtWebEngine Renderer Crash

**Status:** 🔴 **Unresolved** — Under investigation  
**Affects:** FineWine Patcher (CrossOver 26.3), FineWine Standalone  
**Symptoms:** Launcher window opens for 1–2 seconds then closes. `QtWebEngineProcess.exe` crashes with `0xe0000008` (Chromium OOM fatal).  
**Root Cause:** Chromium compositor tile workers fail shared-memory allocation under Wine. No Wine syscall fails — the OOM is decided inside Chromium.  
**Workaround:** Launch the launcher via direct `wine` command instead of CrossOver GUI:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
**Details:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) | [troubleshooting.md#setup--deployment](troubleshooting.md#setup--deployment)

---

### 2. Direct Game Launch Stops at Black Window

**Status:** 🟡 **Known Limitation** — Not a supported workflow  
**Affects:** FineWine Standalone, FineWine Patcher  
**Symptoms:** Running `Endfield.exe` directly (via `launch-endfield.sh` or `wine`) shows a black window and never reaches login.  
**Cause:** The Gryphline launcher sets up the game's working directory, session tokens, and renderer selection. Direct launch bypasses this.  
**Resolution:** Always start the game from the **Gryphline launcher** → **Launch with DirectX 11**.  
**Details:** [installation.md#5-run-the-game](installation.md#5-run-the-game) | [troubleshooting.md#general](troubleshooting.md#general)

---

### 3. Two Game Instances Running Simultaneously

**Status:** 🟡 **User Error** — Preventable  
**Symptoms:** "The process cannot access the file…" in `Player.log`; game files locked.  
**Cause:** Starting the game via both the launcher and a direct `launch-endfield.sh` command.  
**Fix:** Quit both instances, ensure only one is running.  
**Details:** [troubleshooting.md#general](troubleshooting.md#general)

---

## 🖥️ Graphics & Rendering

### 4. DLSS Black Screen on Stock DXMT 0.80 (CrossOver 26.3)

**Status:** 🟡 **Workaround Available** — Upstream fix pending  
**Affects:** FineWine Patcher (CrossOver 26.3 bundled DXMT)  
**Symptoms:** Enabling DLSS in-game turns the scene black. Log shows `NGX: missing evaluation parameter Color`.  
**Cause:** DXMT 0.80 cannot retrieve textures stored via `SetVoidPointer` as `ID3D11Resource*`.  
**Workaround:** Use **TAAU** or **AMD FSR3** upscaling instead of DLSS.  
**Fix Tracking:** Upstream PR [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) adds the resource-pointer conversion.  
**Details:** [technical.md#dlss-under-dxmt-stock-and-patched-builds](technical.md#dlss-under-dxmt-stock-and-patched-builds) | [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### 5. White Screen After Resolution / V-Sync / Display Mode Change

**Status:** 🟡 **Workaround Available** — Wine backport fixes swapchain recreation  
**Affects:** DXMT on CrossOver 26.3 (Wine 11.0)  
**Symptoms:** Changing resolution, V-Sync, or returning from focus loss turns the screen white.  
**Cause:** Wine leaves an older macOS client surface behind when Endfield recreates its swapchain.  
**Workaround:** Use **Fullscreen Window** mode and avoid changing V-Sync mid-session.  
**Registry Fix** (if V-Sync stuck off):
```bash
wine reg add "HKCU\\Software\\Hypergryph\\Endfield" \
  /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f
```bash
**Fix:** Wine backport `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch` — rebuild and reapply patched Wine modules.  
**Details:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### 6. White/Blank Screen After Game Update (Renderer Reset to DX12)

**Status:** 🟢 **Known Cause + Fix** — Common after updates  
**Affects:** All configurations  
**Symptoms:** Game launches to white screen; log shows `Cannot load DXIL conversion library`.  
**Cause:** Game update resets renderer to **DirectX 12**, which fails under CrossOver 26.3 (`vkd3d` cannot compile DXIL/SM6 shaders).  
**Fix:** Force **DirectX 11**:
- In Gryphline launcher: **Launch with DirectX 11** (dropdown next to Start button)
- Or launch with `-force-d3d11` flag
**⚠️ Do NOT** overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — breaks `unityplayer.dll` init (error 1114).  
**Details:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics) | [graphics-performance.md](graphics-performance.md)

---

### 7. Vulkan: Logout on Snowy Forest Teleport (GPU Hang)

**Status:** 🟢 **Fixed** — Patched MoltenVK 1.4.2+  
**Affects:** Vulkan renderer (MoltenVK)  
**Symptoms:** Teleporting to Snowy Forest hangs GPU → macOS kills WindowServer → user logged out.  
**Fix:** FineWine Patcher bundles patched MoltenVK 1.4.2 (from `patches/x64/moltenvk`). Re-patch if on older version.  
**Alternative:** Play Snowy Forest area in **DirectX 11** mode.  
**Details:** [graphics-performance.md#the-vulkan-renderer](graphics-performance.md#the-vulkan-renderer) | [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### 8. Vulkan: Stretched/Blocky Bushes & Grass After MoltenVK Update

**Status:** 🟡 **Known Cause + Manual Fix** — Stale pipeline cache  
**Affects:** Vulkan renderer after MoltenVK module swap  
**Symptoms:** Vegetation renders as stretched polygons or blocky lines.  
**Cause:** `vulkan_pso_cache.bin` compiled with previous MoltenVK build; descriptor/shader mismatch.  
**Fix:** Delete the cache and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
**Note:** Next launch slower while pipelines recompile. Only Vulkan affected.  
**Details:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### 9. Vulkan: Pipeline Compilation Failures (Sampler Limit)

**Status:** 🟡 **Upstream Limitation** — MoltenVK descriptor binding limit  
**Affects:** Vulkan renderer  
**Symptoms:** `VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`  
**Cause:** MoltenVK binds push-descriptor sets individually; Metal argument buffers disabled → 16-slot limit exceeded.  
**Impact:** Usually unused material permutations; visible objects may be missing/black.  
**Workaround:** Use **DirectX 11** (DXMT) instead.  
**Details:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### 10. `unityplayer.dll` "Missing or Corrupt" (Error 1114)

**Status:** 🟢 **Known Cause + Fix** — DLL swap side effect  
**Affects:** Configurations where graphics DLLs were manually replaced  
**Symptoms:** Game fails to start with Windows error 1114.  
**Cause:** Overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` (D3DMetal) copies. These only work through CrossOver's backend mechanism.  
**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from stock `CrossOver.app` and launch via Gryphline launcher.  
**Details:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics) | [13-working-solution.md#operational-notes](13-working-solution.md#operational-notes-graphics-renderer--game-updates-learned-2026-07-15)

---

### 11. High Resolution Mode (Retina) → White Screen

**Status:** 🟢 **Known Issue** — Leave disabled  
**Affects:** Bottle Advanced Settings → High Resolution Mode  
**Symptoms:** White screen when enabled.  
**Fix:** Keep **High Resolution Mode OFF**.  
**Details:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2) | [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### 12. Black Screen on Later Launches

**Status:** 🟡 **Workaround Reported** — Registry reset  
**Affects:** Some configurations  
**Symptoms:** Game launches to black screen after first successful run.  
**Workaround:** Delete game registry data and log in again:
```bash

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# Delete: HKCU\Software\Gryphline\sdk_data\...

```text
**Details:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2) | [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

### 13. CN Launcher Crash on D3DMetal 4.0b3+ (Glue Mismatch)

**Status:** 🟢 **Fixed** — Patcher installs matching DLLs  
**Affects:** Chinese Gryphline launcher (`Games.exe`) on patched CrossOver with GPTK 4.0b3+  
**Symptoms:** Launcher never shows window with D3DMetal; works with DXMT.  
**Cause:** D3DMetal 4.0b3+ framework requires its own DLLs (jump table); CrossOver 26.3's 3.0 DLLs pass garbage.  
**Fix:** FineWine Patcher **Automated Setup** repairs automatically. Manual repair via **Repair D3DMetal** button.  
**Details:** [18-d3dmetal-glue-mismatch.md](project-information/18-d3dmetal-glue-mismatch.md) | [troubleshooting.md#setup--deployment](troubleshooting.md#setup--deployment)

---

## ⚡ Performance & Memory

### 14. Memory-Pressure Freeze on 16 GB Macs

**Status:** 🟡 **Mitigated** — Manageable with settings  
**Affects:** Base M1–M4 Macs with 16 GB unified memory  
**Symptoms:** Picture freezes, sound continues, swap climbs >6 GB, free memory ~0. Never recovers.  
**Cause:** Unified memory — game's 5–6 GB GPU allocations compete with OS/apps for same 16 GB pool.  
**Mitigations:**
- **Close all background apps** (browsers, Discord, Creative Cloud, AI assistants)
- **Lower Texture Quality** to Low/Medium (main memory lever)
- **Use DXMT backend** (~50% less RAM than D3DMetal)
- **Cap FPS at 60** (reduces memory bandwidth contention)
- **Lower resolution** to 1080p-class or 70–80% render scale
- **Disable Volumetric Fog/Cloud** (expensive GPU effects)
**Early Warning:** Swap >6 GB with free memory near zero → force-quit and relaunch.  
**Details:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | [troubleshooting.md#general](troubleshooting.md#general)

---

### 15. MacBook Air — Thermal Throttling

**Status:** 🟢 **Documented Limitation** — Not recommended  
**Affects:** All MacBook Air models (no active cooling)  
**Symptoms:** Sustained play → 90°C → severe throttling → stuttering/freezes.  
**Guidance:** Use actively cooled Mac (MacBook Pro, Mac Studio, Mac mini). If on Air: lower settings, cap FPS, use cooling pad/hard surface.  
**Details:** [performance.md](performance.md) | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

### 16. Launcher CPU Usage Behind Game (GRYPHLINK)

**Status:** 🟡 **Known** — Background renderer consumes cores  
**Affects:** GRYPHLINK launcher running behind game  
**Symptoms:** `QtWebEngineProcess` uses 1.2 cores; `Games.exe` uses 0.6 cores at background priority.  
**Impact:** Takes efficiency cores, memory bandwidth, heat.  
**Workaround:** No direct fix

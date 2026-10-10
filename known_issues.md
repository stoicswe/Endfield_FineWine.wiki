# Known Issues

> **Status:** This page documents known issues with running Arknights: Endfield through the patched CrossOver build. For step-by-step troubleshooting procedures, see the [Troubleshooting Guide](troubleshooting.md). For performance-related limitations, see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md).

---

## Issue Status Legend

| Status | Meaning |
|--------|---------|
| ✅ **Fixed** | Resolved in the current patch set; no action needed |
| 🔧 **Workaround** | Not fixed upstream; a reliable workaround exists |
| 🔍 **Investigating** | Root cause known; fix in progress or planned |
| ⚠️ **Known Limitation** | Fundamental constraint; unlikely to be fixed |
| 📋 **Tracking** | Reported; awaiting reproduction or upstream fix |

---

## Setup & Deployment Issues

### 1. "CrossOver.app is version X, expected 26.3" during swap

- **Status:** 🔧 **Workaround**
- **Affects:** `scripts/swap-into-crossover.sh`
- **Cause:** The patched Wine modules are built against CrossOver 26.3's Wine 11.0 ABI. Other versions have incompatible module interfaces.
- **Resolution:** Install CrossOver 26.3 exactly from [codeweavers.com](https://www.codeweavers.com/crossover). The swap script validates the version before proceeding.
- **Ref:** [installation.md#2-deploy-into-crossover--scripted-recommended](installation.md#2-deploy-into-crossover--scripted-recommended)

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

- **Status:** ✅ **Fixed** (in `swap-into-crossover.sh` since 2026-09)
- **Affects:** First launch of the patched app bundle
- **Cause:** macOS Gatekeeper validates the bundle's code signature seal. The module swap breaks the original CodeWeavers signature. If the bundle is launched before re-sealing, macOS tags it with `com.apple.provenance` and subsequently kills all binaries inside (exit 137/SIGKILL).
- **Resolution:**
  1. Click **Cancel** (not *Move to Trash*) on the "damaged" dialog
  2. Re-run `./scripts/swap-into-crossover.sh` — it stages a fresh copy, swaps modules, and re-seals the outer bundle with `codesign --force --sign - --preserve-metadata=entitlements` before moving it into `/Applications`
  3. If you edited files manually: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`
- **Ref:** [05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

### 3. ACE "driver error 13" returns after a game update

- **Status:** 🔧 **Workaround**
- **Affects:** Game launches after Endfield client updates
- **Cause:** Game updates can replace `Endfield.exe`/`EndfieldBase.dll`, but the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) remain in the CrossOver bundle. If the update changes the protector/ACE surface, the existing patches may not cover the new code paths.
- **Resolution:** Re-run the full build+deploy pipeline:
  ```bash
  ./scripts/build-wine.sh all
  ./scripts/swap-into-crossover.sh
```python
  Then verify the game launches. If the error persists, capture a log with `DEBUG=1 ./scripts/launch-endfield.sh` and open an issue.
- **Ref:** [13-working-solution.md#operational-notes-graphics-renderer--game-updates](13-working-solution.md#operational-notes-graphics-renderer--game-updates)

### 4. GRYPHLINK launcher not listed in bottle (only "Uninstall GRYPHLINK" appears)

- **Status:** 🔧 **Workaround**
- **Affects:** CrossOver bottle UI after installing the launcher via command line
- **Cause:** The launcher's shortcuts weren't registered with CrossOver's menu system when installed via `wine` CLI instead of the GUI "Install Application" flow.
- **Resolution:** Re-register the shortcuts:
  ```bash
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
    --bottle "Arknights Endfield" --install
```bash
  Then reopen the bottle's page in CrossOver.
- **Ref:** [troubleshooting.md#setup--deployment](troubleshooting.md#setup--deployment)

### 5. Launching from Spotlight/Launchpad/~/Applications/CrossOver stubs fails with "damaged"

- **Status:** ⚠️ **Known Limitation**
- **Affects:** Per-program app stubs CrossOver creates in `~/Applications/CrossOver/`
- **Cause:** These stubs are thin launchers whose code signatures declare they have resources, but they don't. `codesign` reports: "code has no resources but signature indicates they must be present."
- **Resolution:** Always start the game from **inside the CrossOver_Endfield_Patch.app window** (select the bottle → double-click GRYPHLINK). Do not use the stubs, Spotlight, or Launchpad.
- **Ref:** [troubleshooting.md#setup--deployment](troubleshooting.md#setup--deployment)

---

## In-Game Graphics Issues

### 6. White/blank screen after game update (very common)

- **Status:** 🔧 **Workaround**
- **Affects:** Every major Endfield client update
- **Cause:** Game updates reset the renderer to **Vulkan** or **DirectX 12**. Neither works well under CrossOver 26.3:
  - DX12 → `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
  - Vulkan → needs newer MoltenVK than CrossOver ships (see Issue 10)
- **Resolution:** Force DirectX 11:
  - **Via Gryphline launcher:** Dropdown next to **Start** → **Launch with DirectX 11** (passes `-force-d3d11`)
  - **Via CLI:** `./scripts/launch-endfield.sh` (adds `-force-d3d11` automatically)
  - **Do NOT** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics), [graphics-performance.md](graphics-performance.md)

### 7. Vulkan mode: black screen after changing FPS or V-Sync

- **Status:** 🔧 **Workaround** (fixed by MoltenVK 1.4.2+)
- **Affects:** Vulkan renderer (`-force-vulkan`)
- **Cause:** CrossOver's bundled MoltenVK 1.2.10 doesn't survive swapchain recreation ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)). The game keeps running but the window stays black.
- **Resolution:**
  - Stop the stuck game:
    ```bash
    CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
    WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
    CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
  - Use **DirectX 11** instead (recommended), or install MoltenVK 1.4.2+ / the patched MoltenVK from `patches/moltenvk/` (see [graphics-performance.md#experimental-the-vulkan-renderer](graphics-performance.md#experimental-the-vulkan-renderer)).
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

### 8. Vulkan mode: logged out / WindowServer killed when teleporting to Snowy Forest

- **Status:** 🔍 **Investigating** (patched MoltenVK targets this)
- **Affects:** Vulkan renderer with stock MoltenVK
- **Cause:** GPU hang in the Snowy Forest area triggers macOS to kill WindowServer, logging the user out ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).
- **Resolution:** Play that area in **DirectX 11** mode. The patched MoltenVK (`patches/moltenvk/`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) is meant to fix this; it ships in FineWine Patcher.app ≥1.1.0.
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics), [graphics-performance.md#experimental-the-vulkan-renderer](graphics-performance.md#experimental-the-vulkan-renderer)

### 9. Vulkan mode: bushes/grass render as stretched polygons after MoltenVK update

- **Status:** 🔧 **Workaround**
- **Affects:** Vulkan renderer after swapping MoltenVK versions or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`
- **Cause:** The game's Vulkan pipeline cache (`vulkan_pso_cache.bin`) was compiled by the previous MoltenVK build. When the module changes, stale cache entries are reused with mismatched shader/descriptor data.
- **Resolution:** Delete the cache and let it rebuild:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
  Next launch will be slower while pipelines recompile. This is **not** done automatically by the project.
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

### 10. Vulkan mode: `VkShaderModule ... 'sampler' attribute parameter is out of bounds: must be between 0 and 15`

- **Status:** ⚠️ **Known Limitation** (upstream MoltenVK)
- **Affects:** Vulkan renderer with complex materials
- **Cause:** MoltenVK binds push-descriptor sets individually (Metal argument buffers disabled for them). A shader using >16 combined image samplers exceeds Metal's 16-slot limit; its pipeline fails to create. Usually affects unused material permutations, but can cause missing/black objects.
- **Resolution:** Use **DirectX 11** mode. Visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture.
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

### 11. `unityplayer.dll` "missing or corrupt" (Windows error 1114)

- **Status:** 🔧 **Workaround**
- **Affects:** Direct launches of `Endfield.exe` or after swapping graphics DLLs
- **Cause:** DLL init failure from:
  - Overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies (breaks the backend chain)
  - Launching `Endfield.exe` directly without the launcher's working directory setup
- **Resolution:**
  1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`
  2. Launch via the Gryphline launcher (sets working directory + `-force-d3d11`)
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics), [13-working-solution.md#operational-notes](13-working-solution.md#operational-notes-graphics-renderer--game-updates)

### 12. High Resolution Mode (bottle Advanced Settings) → white screen

- **Status:** ⚠️ **Known Limitation** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))
- **Affects:** Bottle setting "High Resolution Mode" (192 DPI)
- **Cause:** The game's renderer doesn't handle the DPI scaling path correctly under D3DMetal/DXMT.
- **Resolution:** Leave **High Resolution Mode OFF**.
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

### 13. Black screen on later launches (settings/login cache corruption)

- **Status:** 🔧 **Workaround** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))
- **Affects:** Subsequent launches after a successful first run
- **Cause:** Corrupted registry settings under `HKCU\Software\Gryphline\Endfield` and `...\Gryphline\sdk_data\...`
- **Resolution:** Delete the game's registry data and log in again:
  ```bash

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# Delete: HKCU\Software\Gryphline\sdk_data

```text
  This resets in-game settings (graphics, keybinds, login cache).
- **Ref:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

### 14. NVIDIA DLSS enabled → black screen under DXMT

- **Status:** ⚠️ **Known Limitation**
- **Affects:** DXMT backend (`CX_GRAPHICS_BACKEND=dxmt`) with in-game DLSS setting
- **Cause:** DLSS requires NVIDIA tensor cores. The MetalFX "spoof" D3DMetal provides is not available through the DXMT code path.
- **Resolution:** Use **TAAU** or **AMD FSR3** for upscaling in the in-game graphics settings. **Do NOT enable NVIDIA DLSS.**
- **Ref:** [graphics-performance.md#critical-nvidia-dlss-causes-black-screen](graphics-performance.md#critical-nvidia-dlss-causes-black-screen), [troubleshooting.md](troubleshooting.md)

---

## General Runtime Issues

### 15. Two copies of the game running simultaneously

- **Status:** 🔧 **Workaround**
- **Affects:** Accidental double-launch (e.g., launcher + direct script)
- **Symptom:** "The process cannot access the file…" in `Player.log`; both instances fight over game files.
- **Resolution:** Quit both instances (check Activity Monitor for `Endfield.exe`, `wineserver`, `GRYPHLINK`), then start one.
- **Ref:** [troubleshooting.md#general](troubleshooting.md#general)

### 16. Freeze with sound still playing on 16 GB Macs (memory-pressure freeze)

- **Status:** ⚠️ **Known Limitation** (hardware constraint)
- **Affects:** 16 GB unified memory Macs under sustained play
- **Cause:** Unified memory pressure — GPU VRAM (5–6 GB) + game + OS + background apps exceed 16 GB. Swap climbs past ~6 GB, free memory → 0. The Unity main thread (at ~100% CPU under Rosetta) spins waiting for memory/pages that never arrive. Sound continues because the audio thread is separate.
- **Resolution:**
  - Quit **

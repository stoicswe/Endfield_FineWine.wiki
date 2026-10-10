# Known Issues

This page documents common issues encountered when running Arknights: Endfield through the Endfield_FineWine patched CrossOver build, along with their solutions and workarounds. For deeper troubleshooting guidance, refer to the full [troubleshooting guide](troubleshooting.md).

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Problem:** `"CrossOver.app is version X, expected 26.3"`  
**Cause:** The patcher requires CrossOver 26.3 specifically to match the Wine ABI of the built modules.  
**Solution:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).

### Damaged Application Error

**Problem:** `"CrossOver_Endfield_Patch is damaged and can't be opened"` or binaries killed with exit 137  
**Cause:** The patched bundle's signature seal is missing or broken, often after manual edits or failed swap operations.  
**Solution:**  
1. Click **Cancel** (not *Move to Trash*) when the error appears  
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle  
3. If you manually edited files inside the patched app, re-seal it manually:  
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
**Reference:** [Verified recipe for sealing](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

### ACE Driver Error 13

**Problem:** ACE "driver error 13" persists after patching  
**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` modules aren't loading correctly  
**Solution:**  
1. Verify you launched the *patched* CrossOver app (`CrossOver_Endfield_Patch.app`), not the stock version  
2. Confirm the swap paths are correct in your bottle  
3. Check that the patched modules exist in:  
  - `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so`  
  - `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll`  
  - `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe`

### Incorrect Launch Method

**Problem:** Game fails to launch or crashes immediately  
**Cause:** Launching from per-program app stubs created by CrossOver in `~/Applications/CrossOver/`  
**Solution:** Always launch the game from the main CrossOver window:  
1. Open `/Applications/CrossOver_Endfield_Patch.app`  
2. Select the **Arknights Endfield** bottle  
3. Double-click **GRYPHLINK**  
4. Use the launcher to start the game  
*Note:* Those stubs have signature verification issues that cause macOS to report them as damaged.

### GRYPHLINK Not Registered

**Problem:** CrossOver shows only "Uninstall GRYPHLINK" in the bottle menu  
**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (common after CLI installation)  
**Solution:** Re-register the launcher shortcuts:  
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

## In-Game Graphics Issues

### White/Blank Screen After Game Update

**Problem:** Screen goes white or blank, especially after game updates  
**Cause:** The game reset its renderer to Vulkan or DirectX 12, which don't work well under CrossOver 26.3:  
- DX12 → `vkd3d` fails to compile DXIL/SM6 shaders (`Cannot load DXIL conversion library`)  
- Vulkan requires newer MoltenVK than CrossOver ships  
**Solution:** Force the game to use DirectX 11:  
1. In the Gryphline launcher, use the dropdown next to Start → **"Launch with DirectX 11"**  
2. Or launch with `-force-d3d11` flag manually  
**Important:** Do *not* try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` files—this breaks `unityplayer.dll` init (Windows error 1114).

### Vulkan Mode: Black Screen After FPS/V-Sync Change

**Problem:** Screen goes black after changing FPS or V-Sync settings in Vulkan mode  
**Cause:** CrossOver's MoltenVK doesn't survive the game recreating its swapchain  
**Workarounds:**  
1. **Immediate fix:** Kill the wineserver process:  
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. **Permanent fix:** Install MoltenVK 1.4.2 or the patched version from this repo  
3. **Alternative:** Play in DirectX 11 mode instead  
**Reference:** [Vulkan renderer details](graphics-performance.md#experimental-the-vulkan-renderer)

### Vulkan Mode: GPU Hang in Snowy Forest

**Problem:** Logged out with all apps closed after teleporting to Snowy Forest  
**Cause:** GPU hang that makes macOS kill WindowServer ([Issue #22](https://github.com/stoicswe/Endfield_FineWine/issues/22))  
**Solution:**  
- Use the patched MoltenVK from this repository (meant to fix this issue)  
- **Alternative:** Play that area in DirectX 11 mode  
**Reference:** [Issue #22 discussion](https://github.com/stoicswe/Endfield_FineWine/issues/22)

### Vulkan Mode: Stretched/Broken Geometry

**Problem:** Bushes/grass render as odd, stretched polygons or blocky lines after updating patched MoltenVK  
**Cause:** Stale Vulkan pipeline cache (`vulkan_pso_cache.bin`) containing shaders compiled under previous module build  
**Solution:**  
1. Quit the game completely  
2. Delete the pipeline cache:  
   ```bash
   rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
3. Restart the game—it will rebuild the cache (first launch will be slower)  
**Note:** This only affects the Vulkan renderer; DirectX 11 is unaffected.  
**Reference:** [Pipeline cache explanation](troubleshooting.md#in-game-graphics)

### Vulkan Mode: Shader Compilation Failures

**Problem:** Logs show `VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`  
**Cause:** MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers disabled), exceeding Metal's 16-slot limit for combined image samplers  
**Workaround:**  
- These are usually unused material permutations; if a visible object is missing/black, this is likely the cause  
- Use `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture to confirm  
- **Alternative:** Switch to DirectX 11 mode  
**Reference:** [Upstream MoltenVK limitation](troubleshooting.md#in-game-graphics)

### UnityPlayer.dll Missing/Corrupt (Error 1114)

**Problem:** `unityplayer.dll` reports "missing or corrupt" (error 1114)  
**Cause:** Usually from:  
- Swapping graphics DLLs (e.g., overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with Apple GPTK copies)  
- Launching `Endfield.exe` directly without the launcher's working directory  
**Solution:**  
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` files from a stock CrossOver installation  
2. Always launch via the Gryphline launcher (which sets up the correct working directory)  
3. If launching directly, use:  
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### High Resolution Mode White Screen

**Problem:** Enabling High Resolution Mode in bottle settings results in a white screen  
**Cause:** Known incompatibility ([Issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2))  
**Solution:** Leave High Resolution Mode **disabled** in bottle settings.

### Black Screen on Later Launches

**Problem:** Game launches successfully first time but shows black screen on subsequent launches  
**Cause:** Corrupted game registry data (settings/login cache)  
**Solution:**  
1. Reset the game's registry data via CrossOver → *Run Command* → `regedit`  
2. Delete these keys:  
  - `HKEY_CURRENT_USER\Software\Gryphline\Endfield`  
  - `HKEY_CURRENT_USER\Software\Gryphline\sdk_data\…`  
3. Launch the game again and log in—this resets in-game settings  
**Reference:** [Issue #2 workaround](https://github.com/stoicswe/Endfield_FineWine/issues/2)

## General Issues

### Multiple Game Instances

**Problem:** "The process cannot access the file..." errors in `Player.log`  
**Cause:** Two copies of the game running simultaneously (e.g., direct `launch-endfield.sh` start plus one from launcher)  
**Solution:**  
1. Quit **all** Endfield processes  
2. Start **only one** instance via your preferred method  
3. Check for stray processes:  
   ```bash
   pgrep -f Endfield.exe
```bash

### Memory-Pressure Freeze on 16GB Macs

**Problem:** Game freezes with sound still playing on 16GB Mac systems  
**Cause:** Memory pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)  
**Symptoms:**  
- Unity main/render thread at 99-100% CPU  
- GPU memory use collapses from ~5.4 GB to ~0.4 GB  
- No `Player.log` output after area assets finish loading  
**Solution:**  
1. Force-quit `Endfield.exe` (progress is saved server-side)  
2. Free memory by quitting background applications  
3. Relaunch the game  
**Prevention:**  
- Quit browsers, Discord, and heavy apps before launching  
- Monitor swap usage: if climbing past ~6 GB with near-zero free memory, freeze is imminent  
**Reference:** [Detailed analysis](14-performance-on-16gb-macs.md#the-memory-pressure-freeze)

## Related Documentation

- [Full Troubleshooting Guide](troubleshooting.md) - Comprehensive troubleshooting coverage
- [Installation Guide](installation.md) - Step-by-step setup instructions
- [Graphics Performance Guide](graphics-performance.md) - Backend selection and optimization
- [16GB Mac Performance](14-performance-on-16gb-macs.md) - Memory-constrained system tips
- [Technical Architecture](technical.md) - Deep dive into how the solution works

## Reporting New Issues

If you encounter an issue not documented here:
1. Capture detailed logs using [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh)
2. Check if similar issues exist in the [Issue Tracker](https://github.com/stoicswe/Endfield_FineWine/issues)
3. If not, open a new issue with:
  - Your hardware specs (Mac model, chip, RAM)
  - macOS and CrossOver versions
  - Detailed steps to reproduce
  - Relevant log snippets (especially from `Player.log` and CrossOver logs)
  - Any error messages exactly as they appear

> **Note:** When reporting issues, please specify whether you're using the stock CrossOver app or the patched `CrossOver_Endfield_Patch.app`, as this significantly affects troubleshooting.

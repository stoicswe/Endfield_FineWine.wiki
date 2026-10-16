# Known Issues

This page documents known issues encountered when running Arknights: Endfield through the patched CrossOver build, along with their causes and solutions/workarounds. For general troubleshooting steps, see [troubleshooting.md](troubleshooting.md).

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Symptom:** `"CrossOver.app is version X, expected 26.3"`  
**Cause:** The patcher requires CrossOver 26.3 specifically to match the Wine ABI.  
**Solution:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).

### Damaged Bundle Signature

**Symptom:** `"CrossOver_Endfield_Patch is damaged and can't be opened"` or binaries killed with exit 137  
**Cause:** The patched bundle's signature seal is missing or broken.  
**Solution:**
1. Click **Cancel** (not *Move to Trash*) when the warning appears
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If you manually edited files inside the patched app, re-seal it with:  
   `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### ACE "Driver Error 13"

**Symptom:** ACE reports "driver error 13"  
**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading properly  
**Solution:**
- Verify the swap paths are correct
- Ensure you launched the *patched* CrossOver app (`/Applications/CrossOver_Endfield_Patch.app`), not the stock version
- Check that the module swap completed successfully

### Launcher Chromium Renderer Crash

**Symptom:** The Gryphline launcher opens and immediately closes when started from the CrossOver app's bottle *Start* button  
**Cause:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the CrossOver GUI path  
**Solution:**
- Use the double-clickable **`Arknights Endfield.app`** created next to the patched app by the installer/Patcher
- To start the game directly (bypassing the launcher once installed), use `scripts/launch-endfield.sh`
- See [project-information/15-launcher-qtwebengine-crash.md](../project-information/15-launcher-qtwebengine-crash.md) for details

### Late-2026 Update Launch Failure

**Symptom:** Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`  
**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`  
**Solution:**
- This is fixed by the `ace-core/0001–0014` patches
- See [project-information/14-ace-core-regression.md](../project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)
- Capture a failure log with `scripts/01-capture-failure.sh` (use `WINEDEBUG=+ntoskrnl,+module,+loaddll`)

### ACE-CORE Services Stopped

**Symptom:** The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`  
**Cause:** Harmless for gameplay. `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host  
**Solution:**
- This does not affect gameplay - the user-mode ACE process stays connected
- See [project-information/14-ace-core-regression.md §13.9](../project-information/14-ace-core-regression.md) for analysis and experimental fix (`ace-core/0015`)

### Leftover Wine Processes

**Symptom:** The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind  
**Cause:** On Apple Silicon, this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal  
**Solution:**
1. Force-quit leftover Wine processes
2. Re-apply the bottle with MSync disabled and retry:  
   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
3. If the problem started after switching to DXMT, test the known-stable fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and do not run the DX11 path
4. If disabling MSync doesn't help, capture failure with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) before reopening the issue

### CrossOver App Stubs Signature Issues

**Symptom:** Start programs from the CrossOver window, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`  
**Cause:** Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged  
**Solution:** Always launch applications from the CrossOver GUI's *Start* button within the bottle, not from standalone app stubs

### GRYPHLINK Not Listed in Bottle Menu

**Symptom:** GRYPHLINK isn't listed in the bottle (CrossOver shows only "Uninstall GRYPHLINK")  
**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line)  
**Solution:**
- Re-register them, then reopen the bottle's page:  
  `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install`

## In-Game Graphics Issues

### DLSS Black Screen

**Symptom:** DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`  
**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers  
**Solution:**
- Use **TAAU** or **AMD FSR3** with that build
- A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX
- See [technical.md#dlss-under-dxmt-stock-and-patched-builds](../technical.md#dlss-under-dxmt-stock-and-patched-builds)
- FineWine 1.2.3 alone does not replace DXMT with a fixed build

### White/Blank Screen After Game Update

**Symptom:** White / blank screen (very common after a game update)  
**Cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, neither of which works well under CrossOver 26.3  
**Solution:**
- Run the game in **DirectX 11** - start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button) or launch Unity with `-force-d3d11`
- DX11 uses the mature D3DMetal/DXMT path and renders correctly
- **Do not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies - that breaks `unityplayer.dll` init (Windows error 1114)
- See [graphics-performance.md](../graphics-performance.md) for background

### Vulkan Mode FPS/V-Sync Black Screen

**Symptom:** Vulkan mode: the screen goes black after you change FPS or V-Sync  
**Cause:** CrossOver's MoltenVK doesn't survive the game recreating its swapchain  
**Solution:**
- The game keeps running but won't close normally; stop it with:  
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
- Install MoltenVK 1.4.2 or the patched one ([graphics-performance.md#experimental-the-vulkan-renderer](../graphics-performance.md#experimental-the-vulkan-renderer))
- Alternatively, play in DirectX 11

### Vulkan Mode Snowy Forest GPU Hang

**Symptom:** Vulkan mode: logged out with every app closed after teleporting to Snowy Forest  
**Cause:** A GPU hang that makes macOS kill WindowServer  
**Solution:**
- The patched MoltenVK is meant to fix this
- With stock MoltenVK, play that area in DirectX 11
- See issue [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)

### Vulkan Mode Stretched Polygons

**Symptom:** Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK  
**Cause:** The game's Vulkan pipeline cache is stale  
**Solution:**
- Quit the game, delete the cache, and let it rebuild:  
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
- The next launch is slower while pipelines recompile (same cold-cache behaviour as the shader warm-up)
- Only the Vulkan renderer is affected - DirectX 11 is not
- This project deliberately does **not** delete the cache automatically

### Vulkan Mode Pipeline Compilation Failure

**Symptom:** Vulkan mode: a few pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)  
**Cause:** MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit  
**Solution:**
- These are usually unused material permutations
- If a visible object is missing or black, this is the cause
- See [troubleshooting.md#in-game-graphics](../troubleshooting.md#in-game-graphics) for upstream MoltenVK limitation details
- Visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture

### unityplayer.dll Missing/Corrupt (Error 1114)

**Symptom:** `unityplayer.dll` "missing or corrupt" (error 1114)  
**Cause:** A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory  
**Solution:**
- Restore CrossOver's default `d3d11/d3d12/dxgi.dll`
- Launch via the Gryphline launcher
- See [troubleshooting.md](../troubleshooting.md) for details

### High Resolution Mode White Screen

**Symptom:** High Resolution Mode (the bottle's Advanced Settings) renders a white screen  
**Cause:** Incompatibility with the current setup  
**Solution:**
- Leave High Resolution Mode **off**
- See issue [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

### Black Screen on Later Launches

**Symptom:** Black screen on later launches  
**Cause:** Corrupted game registry data  
**Solution:**
- Delete the game's registry data (`HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`)
- Log in again to reset in-game settings
- See issue [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

## General Issues

### Multiple Game Instances

**Symptom:** Two copies of the game running (e.g. a direct `launch-endfield.sh` start plus one from the launcher)  
**Cause:** They fight over the same files ("The process cannot access the file…" in `Player.log`)  
**Solution:**
- Quit both instances
- Start only one instance

### Memory Pressure Freeze on 16 GB Macs

**Symptom:** Freeze with sound still playing on a 16 GB Mac  
**Cause:** Memory-pressure freeze described in [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md)  
**Solution:**
- Force-quit, free memory, relaunch
- Quit background applications (browsers, Discord, heavy apps) before launching
- See [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md) for detailed analysis

### Capturing Failure Logs

**Symptom:** Something else?  
**Solution:**
- Capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh)
- See how the capture loop was used to find the original failure in [10-milestone-1-results.md](../project-information/10-milestone-1-results.md)
- For debug logging during gameplay, use `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only) or `DEBUG=1 ./scripts/launch-endfield.sh` (full CrossOver log)

## Related Documentation

- [Troubleshooting Guide](troubleshooting.md) - General troubleshooting steps
- [Installation Guide](installation.md) - Setup and deployment instructions
- [Performance Guide](performance.md) - Hardware specs and real-world performance
- [Graphics Performance](graphics-performance.md) - Graphics backends and optimization
- [Technical Architecture](technical.md) - Deep dive into how the solution works
- [16GB Mac Performance](14-performance-on-16gb-macs.md) - Memory-constrained Mac optimization
- [Project Information](../project-information/README.md) - Full engineering write-up

## Reporting New Issues

If you encounter an issue not documented here:
1. Capture a failure log using `scripts/01-capture-failure.sh`
2

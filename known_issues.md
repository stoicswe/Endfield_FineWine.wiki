# Troubleshooting — Known Issues

This page documents common failures when running Arknights: Endfield through the patched CrossOver build, along with solutions and workarounds. For deeper engineering details, follow the links into the research documentation.

## Table of Contents

- [Setup & Deployment](#setup--deployment)
- [In-game Graphics](#in-game-graphics)
- [General Issues](#general-issues)
- [Debug Logging](#debug-logging)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.3"

**Problem:** The swap into CrossOver requires a matching Wine ABI version.

**Solution:** Install CrossOver 26.3 specifically. The patched modules must match the build's Wine 11.0 ABI.

### "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly) / binaries killed with exit 137

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals it
3. If you edited files inside the patched app by hand, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13" comes back

**Problem:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading correctly.

**Solution:** Verify the swap paths and ensure you launched the *patched* app (not the stock CrossOver).

### The Gryphline launcher opens and immediately closes when started from CrossOver's bottle *Start* button

**Problem:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes when started from the CrossOver GUI's *Start* button.

**Solution:** Use the direct wine path instead:
- Double-click the generated **`Arknights Endfield.app`** (created next to the patched app)
- Or use `scripts/launch-endfield.sh` to start the game directly once installed

See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) for details.

### Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Problem:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.

**Solution:** This is fixed by the `ace-core/0001–0014` patches. The game now launches and is playable.

See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

### The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Problem:** This is harmless for gameplay. `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 second for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host.

**Solution:** The user-mode ACE process is separate and stays connected, so the game plays normally. The kernel component is *not* actually running.

See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) §13.9 for analysis.

### The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind

**Problem:** On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Solution:**
1. Force-quit the leftover Wine processes
2. Re-apply the bottle with MSync disabled:
   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
3. If the problem started after switching to DXMT, test the fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and do not run the XXMI DirectX 11 path.

### Start programs from the CrossOver window, not from the per-program app stubs

**Problem:** Those stubs' signatures don't verify, so macOS can report them as damaged.

**Solution:** Always launch programs from within the CrossOver application interface.

### GRYPHLINK isn't listed in the bottle

**Problem:** The launcher's shortcuts weren't registered with CrossOver's menus.

**Solution:** Re-register them:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

---

## In-game Graphics

### DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Problem:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Solution:** Use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

See [technical.md#dlss-under-dxmt-stock-and-patched-builds](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### White / blank screen (very common after a game update)

**Problem:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**.

**Solution:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to Start)
- Or add `-force-d3d11` flag

Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

See [graphics-performance.md](graphics-performance.md).

### Vulkan mode: the screen goes black after you change FPS or V-Sync

**Problem:** CrossOver's MoltenVK doesn't survive the game recreating its swapchain.

**Solution:** Stop it with:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

Then install MoltenVK 1.4.2 or the patched one, or play in DirectX 11.

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Problem:** A GPU hang that makes macOS kill WindowServer.

**Solution:** The patched MoltenVK is meant to fix this. With stock MoltenVK, play that area in DirectX 11.

### Vulkan mode: bushes/grass render as odd, stretched polygons after updating the patched MoltenVK

**Problem:** The game's Vulkan pipeline cache is stale.

**Solution:** Quit the game, delete the cache, and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected.

### Vulkan mode: a few pipelines fail to compile (`VkShaderModule ... 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)

**Problem:** MoltenVK binds descriptors for push-descriptor sets individually, so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit.

**Solution:** These are usually unused material permutations. If a visible object is missing or black, this is the cause.

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Problem:** A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.

**Solution:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode renders a white screen

**Problem:** This setting causes rendering issues.

**Solution:** Leave it off.

### Black screen on later launches

**Problem:** Reported in issue #2.

**Solution:** Delete the game's registry data and log in again:
- Via CrossOver → *Run Command* → `regedit`
- Delete `HKCU\Software\Gryphline\Endfield` and related keys

---

## General Issues

### Two copies of the game running

**Problem:** They fight over the same files ("The process cannot access the file…" in `Player.log`).

**Solution:** Quit both and start one.

### Freeze with sound still playing on a 16 GB Mac

**Problem:** The memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

**Solution:** Force-quit, free memory, relaunch.

### Something else?

**Solution:** Capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue.

How the capture loop was used to find the original failure: [10-milestone-1-results.md](10-milestone-1-results.md).

---

## Debug Logging

To capture a debug log:

```bash

# Light debug (errors only - safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

If calling `bin/wine` directly, pass channels with `--debugmsg` (e.g., `--debugmsg err+all`), not `WINEDEBUG`: CrossOver's wrapper overwrites that variable.

For mod-specific debugging:
```bash
WINEDEBUG=+loaddll,+seh ./scripts/launch-endfield.sh
```bash

# Troubleshooting — Known Issues

This page documents common failures when running **Arknights: Endfield** through the patched CrossOver build, along with solutions and workarounds. For deeper engineering details, follow the links into the research documentation. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in [installation.md](installation.md).

## Setup & Deployment Issues

### "CrossOver.app is version X, expected 26.3"

The swap into CrossOver requires a matching Wine ABI. Install **CrossOver 26.3** specifically. Newer or older versions may not work correctly with the patched Wine modules.

### "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly) / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. When this error appears:

1. **Click Cancel** (do NOT choose "Move to Trash")
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle
3. If you edited files inside the patched app manually, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

For detailed information, see [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading correctly. Verify:
- The swap paths are correct
- You launched the **patched** app (not the stock CrossOver)
- The three core modules are in place:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`

### GRYPHLINK isn't listed in the bottle

The launcher's shortcuts weren't registered with CrossOver's menus (common after installing from command line). Re-register them:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

Then reopen the bottle's page in CrossOver.

### The Gryphline launcher opens and immediately closes when started from CrossOver's bottle Start button

The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes when started from the CrossOver GUI's *Start* button. This is unrelated to the ACE fixes.

**Workaround:** Use the double-clickable **`Arknights Endfield.app`** created next to the patched CrossOver app. This opens the launcher through the direct wine path, which stays up. To start the game directly (once installed), use `scripts/launch-endfield.sh`.

See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) for full details.

### Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`. This is not a missing-export crash.

**Fixed** by the `ace-core/0001–0014` patches; the game now launches and is playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

To capture a failure log:
```bash
WINEDEBUG=+ntoskrnl,+module,+loaddll scripts/01-capture-failure.sh
```bash

### The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**This is harmless for gameplay.** `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 second for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067` (`ERROR_PROCESS_ABORTED`).

The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is **not actually running**. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md).

### The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind

On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Solution:**
1. Force-quit leftover Wine processes
2. Re-apply the bottle with MSync disabled:
   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
3. If the problem started after switching to DXMT, test the fallback: set the bottle backend to D3DMetal, launch in Vulkan, and do not run the XXMI DirectX 11 path.

If disabling MSync doesn't help, capture the failure with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) before reopening the issue. Repeated `c0000005` nested exceptions ending in stack overflow point to the Wine/ACE timing path rather than graphics settings.

### Start programs from the CrossOver window, not from the per-program app stubs

CrossOver creates stubs in `~/Applications/CrossOver/` (also found by Spotlight/Launchpad). These stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS reports them as damaged.

Always launch programs from within the CrossOver application window.

## In-game Graphics Issues

### DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers. The missing conversion in `castable()` makes that lookup fail.

**Workarounds:**
- Use **TAAU** or **AMD FSR3** with that build
- Use DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) which can run DLSS upscaling through MetalFX

FineWine 1.2.3 does not ship that DXMT fix. See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### White / blank screen (very common after a game update)

The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3:
- DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- Vulkan needs a newer MoltenVK

**Fix:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to Start)
- Or add `-force-d3d11` flag

DX11 uses the mature D3DMetal/DXMT path and renders correctly.

**Do NOT** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

Background: [graphics-performance.md](graphics-performance.md).

### Vulkan mode: the screen goes black after you change FPS or V-Sync

CrossOver's MoltenVK doesn't survive the game recreating its swapchain. The game keeps running but won't close normally; stop it with:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

Then install MoltenVK 1.4.2 or the patched one ([graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)), or play in DirectX 11.

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)). The patched MoltenVK is meant to fix this; with stock MoltenVK, play that area in DirectX 11.

### Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK

The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match and draw meshes with wrong shader/descriptor data.

**Fix (manual):** Quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile (same cold-cache behaviour as shader warm-up). Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.

### Vulkan mode: a few pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)

MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit and its pipeline isn't created. These are usually unused material permutations; if a visible object is missing or black, this is the cause.

(Upstream MoltenVK limitation; visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture.)

### `unityplayer.dll` "missing or corrupt" (error 1114)

A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode renders a white screen

Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

### Black screen on later launches

Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the workaround was to delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

## General Issues

### Two copies of the game running

e.g., a direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`); quit both and start one.

### Freeze with sound still playing on a 16 GB Mac

The memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md); force-quit, free memory, relaunch.

### Something else?

Capture a failure log with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) and open an issue. How the capture loop was used to find the original failure: [10-milestone-1-results.md](10-milestone-1-results.md).

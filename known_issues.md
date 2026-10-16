# Known Issues

Comprehensive troubleshooting guide for **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine. This page catalogs known issues, their symptoms, root causes, and step-by-step solutions.

> **Need to capture logs?** See [Debug logging](installation.md#debug-logging) in the installation guide. For deeper engineering detail, follow the links into the research docs.

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [Anti-Cheat & Launching](#anti-cheat--launching)
3. [In-Game Graphics](#in-game-graphics)
4. [Performance & Memory](#performance--memory)
5. [General Issues](#general-issues)
6. [Capturing Logs for Bug Reports](#capturing-logs-for-bug-reports)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.3"

**Symptom:** The swap script or patcher reports a version mismatch.

**Cause:** The patched Wine modules must match the CrossOver Wine 11.0 ABI. Only CrossOver 26.3 is supported.

**Solution:** Install CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover). The patcher and scripts will not work with other versions.

---

### "CrossOver_Endfield_Patch is damaged and can't be opened" / Binaries killed with exit 137

**Symptom:** After swapping modules, macOS reports the patched app as damaged. Launching binaries results in exit code 137 (SIGKILL).

**Cause:** The patched bundle's code signature seal is missing or broken. macOS Gatekeeper rejects unsigned or improperly signed bundles.

**Solution:**
1. **Do not** click "Move to Trash" when prompted. Click **Cancel**.
2. Re-run the swap script to re-seal the bundle:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you manually edited files inside the patched app, re-seal it manually:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
4. Verify the signature before launching:
   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

**Details:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### ACE "driver error 13" comes back

**Symptom:** The game launches but immediately fails with ACE driver error 13.

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` modules are not loading, or the wrong CrossOver app is being launched.

**Solution:**
1. Verify you are launching the **patched** app: `/Applications/CrossOver_Endfield_Patch.app`, NOT the stock CrossOver.
2. Verify the swap paths in `scripts/swap-into-crossover.sh` and that the modules exist:
   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash
3. Re-run the swap script if modules are missing.

---

### The Gryphline launcher opens and then immediately closes

**Symptom:** Starting from the CrossOver bottle's Start button, the launcher appears briefly then crashes.

**Cause:** The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI Start path. This is unrelated to ACE fixes and no bottle setting resolves it.

**Solution:** Use the direct wine path via the generated launcher alias:
- Double-click **`Arknights Endfield.app`** (created next to the patched app by the installer/Patcher).
- Or start the game directly once installed: `scripts/launch-endfield.sh`.

**Details:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)

---

### Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Symptom:** After a game update, the game fails to launch with a kernel bug check.

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry` due to a missing `lsass.exe` and a return-address check.

**Solution:** Fixed by the `ace-core/0001–0014` patches. Ensure you have the latest FineWine release (≥1.2.3) which includes these patches.

**Capture a failure log:**
```bash
scripts/01-capture-failure.sh

# Use WINEDEBUG=+ntoskrnl,+module,+loaddll for detailed output

```bash

**Details:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)

---

### The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Symptom:** Game launches and is playable, but logs show a harmless bug check and services report stopped.

**Cause:** `65636154` decodes to `"Tace"`. ACE-CORE arms process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 second for an event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067`. The user-mode ACE process is separate and stays connected, so the game plays normally.

**Solution:** This is **harmless for gameplay**. No action required unless the game itself fails.

**Details:** [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md)

---

### The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind

**Symptom:** The launcher crashes intermittently, leaving orphaned Wine processes.

**Cause:** On Apple Silicon, the Rosetta/ACE timing path can interact with MSync, especially with D3DMetal.

**Solution:** Force-quit leftover Wine processes, then re-apply the bottle with MSync disabled:
```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
If the problem started after switching to DXMT, test the known-stable fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and avoid the XXMI DirectX 11 path.

If disabling MSync doesn't help, capture the failure with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) before reopening the issue.

---

### Start programs from the CrossOver window, not from per-program app stubs

**Symptom:** Launching from `~/Applications/CrossOver/` stubs fails or reports damage.

**Cause:** Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present").

**Solution:** Always start programs from the main CrossOver window, not the per-program stubs.

---

### GRYPHLINK isn't listed in the bottle

**Symptom:** CrossOver shows only "Uninstall GRYPHLINK" instead of the launcher.

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (common after command-line installation).

**Solution:** Re-register the shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

---

## Anti-Cheat & Launching

### DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Symptom:** DLSS upscaling causes a black screen with the error `NGX: missing evaluation parameter Color`.

**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Solution:** Use **TAAU** or **AMD FSR3** with the stock DXMT build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

**Details:** [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds)

---

### White / blank screen (very common after a game update)

**Symptom:** The game screen is white or blank after launching.

**Cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, neither of which works well under CrossOver 26.3.

**Solution:** Run the game in **DirectX 11**:
- Use the launcher's **Launch with DirectX 11** (dropdown next to Start button), or
- Launch with `-force-d3d11` flag.

**Important:** Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

**Background:** [graphics-performance.md](graphics-performance.md)

---

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptom:** Windows error 1114 when launching the game.

**Cause:** A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`.
2. Launch via the Gryphline launcher, not directly.

---

### High Resolution Mode renders a white screen

**Symptom:** Enabling High Resolution Mode in the bottle's Advanced Settings causes a white screen.

**Solution:** Leave High Resolution Mode **off** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

---

### Black screen on later launches

**Symptom:** The game shows a black screen on subsequent launches.

**Cause:** Corrupted registry data from a previous session.

**Solution:** Delete the game's registry data and log in again:
- `HKCU\Software\Gryphline\Endfield`
- `…\Gryphline\sdk_data\…`
Use CrossOver → *Run Command* → `regedit` to navigate and delete these keys. This resets in-game settings.

---

## In-Game Graphics

### Vulkan mode: black screen after changing FPS or V-Sync

**Symptom:** In Vulkan mode, the screen goes black after adjusting FPS or V-Sync settings.

**Cause:** CrossOver's MoltenVK doesn't survive the game recreating its swapchain.

**Solution:**
1. Force-quit the game and leftover Wine processes:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. Install MoltenVK 1.4.2 or the patched version from this project.
3. Or play in DirectX 11 mode.

**Details:** [graphics-performance.md → Experimental: the Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer)

---

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Symptom:** macOS logs you out with all apps closed after teleporting to Snowy Forest in Vulkan mode.

**Cause:** A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).

**Solution:** Use the patched MoltenVK from this project, or play that area in DirectX 11 mode.

---

### Vulkan mode: bushes/grass render as odd, stretched polygons

**Symptom:** After updating the patched MoltenVK, vegetation renders incorrectly.

**Cause:** The game's Vulkan pipeline cache is stale and contains MSL/pipelines from a previous module build.

**Solution:** Delete the cache file:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch will be slower while pipelines recompile. Only the Vulkan renderer is affected.

---

### Vulkan mode: pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds`)

**Symptom:** Some pipelines fail to compile with sampler attribute errors.

**Cause:** MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers disabled), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit.

**Solution:** These are usually unused material permutations. If a visible object is missing or black, this is the cause. This is an upstream MoltenVK limitation.

---

## Performance & Memory

### Freeze with sound still playing on a 16 GB Mac

**Symptom:** The game freezes while sound continues playing.

**Cause:** Memory-pressure freeze on 16 GB Macs.

**Solution:** Force-quit the game, free memory by closing background applications, and relaunch.

**Details:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

### MacBook Air performance

**Symptom:** Severe thermal throttling, stuttering, and freezes on MacBook Air.

**Cause:** MacBook Air has no active cooling. Sustained CPU translation under Rosetta generates intense heat.

**Solution:** MacBook Air is **OFF-LIMITS** for this workload. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## General Issues

### Two copies of the game running

**Symptom:** Two instances of the game run simultaneously.

**Cause:** Running both a direct `launch-endfield.sh` start and a launcher start.

**Solution:** They fight over the same files. Quit both and start only one.

---

### "Device Load: Hardware overloaded" warning

**Symptom:** In-game warning about hardware overload.

**Cause:** The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread.

**Solution:** This warning can be ignored — it's a false positive.

---

## Capturing Logs for Bug Reports

When something goes wrong, capture a failure log before opening an issue:

```bash

# Use the capture script (recommended)

scripts/01-capture-failure.sh

# Or manually with specific debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg

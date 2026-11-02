# Troubleshooting — Endfield_FineWine

> **Status:** ✅ Working as of 2026-09-23. Verified on Apple M4 Pro (24 GB), macOS 27.0, CrossOver 26.3.0; also tested on M3 / macOS 26.5 and base M4 with 16 GB.
>
> **Scope:** This page covers common failures when running *Arknights: Endfield* through the patched CrossOver build, and what to do about them. For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging).

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [In-Game Graphics](#in-game-graphics)
3. [General Issues](#general-issues)
4. [Performance & Thermal](#performance--thermal)
5. [Quick Reference: Common Error Messages](#quick-reference-common-error-messages)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.3"

**Cause:** The swap script requires a matching Wine ABI. CrossOver 26.3 is specifically required because the swapped modules must match the build's Wine 11.0 ABI.

**Fix:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).

### "CrossOver_Endfield_Patch is damaged and can't be opened" (over and over) / binaries killed with exit 137

**Cause:** The patched bundle's signature seal is missing or broken. This happens when you edited files inside the patched app by hand, or if the bundle was launched before it verified.

**Fix:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```

Details: [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### ACE "driver error 13" comes back

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. This happens if you launched the stock CrossOver instead of the patched app.

**Fix:** Verify the swap paths and that you launched the *patched* app (`/Applications/CrossOver_Endfield_Patch.app`), not the stock `CrossOver.app`.

### Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the *stock* CrossOver

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created before patching stays bound to the stock app.

**Fix:** Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically).

### A Windows program in the *patched* CrossOver returns `11`, with only the two `msync:` lines

**Cause:** Those two lines are normal wineserver startup output (they appear on successful runs too), so the dialog has truncated the useful part. Status `11` is what macOS reports for a process killed by `SIGSEGV` — this is a Wine-side crash rather than an installer error.

**Fix:** Run the same program through the patched app's wine from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```

Include your macOS version and the exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in a report — CrossOver point builds that all say `26.3` can ship different Wine modules.

### The Gryphline launcher opens and then immediately closes

**Cause:** The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI path. It is unrelated to the ACE fixes, and **no bottle setting fixes it** (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash).

**Fix:** Start the launcher through the direct `wine --cx-app` path instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```

Starting the game directly with `scripts/launch-endfield.sh`, bypassing the launcher, is not supported and can stop at a black window on recent game builds. Details: [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

### Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry` (not a missing-export crash).

**Fix:** This is fixed by the `ace-core/0001–0014` patches. The game now launches and is playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43). Capture a failure log with `scripts/01-capture-failure.sh` (use `WINEDEBUG=+ntoskrnl,+module,+loaddll`).

### The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Cause:** Harmless for gameplay. `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067` (`ERROR_PROCESS_ABORTED`). The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is *not* actually running.

**Fix:** None required for gameplay. Analysis and an experimental fix (`ace-core/0015`) are documented in [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md).

### The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind

**Cause:** On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Fix:** Force-quit the leftover Wine processes, then re-apply the bottle with MSync disabled and retry:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```

If the problem started after switching to DXMT, also test the known-stable fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and do not run the XXMI DirectX 11 path. If disabling MSync does not help, capture the failure with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) before reopening the issue; repeated `c0000005` nested exceptions ending in a stack overflow point to the Wine/ACE timing path rather than graphics settings.

### Start programs from the CrossOver window, not from the per-program app stubs

**Cause:** Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged.

**Fix:** Always start programs from the CrossOver window itself, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/` (also what Spotlight/Launchpad find).

### GRYPHLINK isn't listed in the bottle

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line).

**Fix:** Re-register them, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```

---

## In-Game Graphics

### DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Fix:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not replace DXMT with a fixed build. See [technical.md → DLSS under DXMT: stock and patched builds](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### White / blank screen (very common after a game update)

**Cause:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Fix:** Run the game in DirectX 11 — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`. DirectX 11 uses the mature D3DMetal/DXMT path. **Vulkan also works** through the patched MoltenVK the Patcher bundles. Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**); those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism. Background: [graphics-performance.md → The Vulkan renderer](graphics-performance.md#the-vulkan-renderer).

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Cause:** A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)). The patched MoltenVK bundled by the Patcher fixes this; with an older/stock MoltenVK, play that area in DirectX 11.

### Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK

**Cause:** The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match and draw meshes with wrong shader/descriptor data.

**Fix (manual):** Quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```

The next launch is slower while pipelines recompile (same cold-cache behaviour as the shader warm-up). Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.

### Vulkan mode: a few pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)

**Cause:** MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit and its pipeline isn't created. These are usually unused material permutations; if a visible object is missing or black, this is the cause. (Upstream MoltenVK limitation; visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture.)

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** A DLL-init failure, usually from swapping graphics DLLs (see above) or launching `Endfield.exe` directly without the launcher's working directory.

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode renders a white screen

**Cause:** The bottle's Advanced Settings High Resolution Mode renders a white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

**Fix:** Leave it off.

### Black screen on later launches

**Cause:** Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter's workaround was to delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

---

## General

### Black window when starting `Endfield.exe` directly

**Cause:** Direct launches (including `scripts/launch-endfield.sh`) are not a supported way to use FineWine, and on recent game builds they can stop here.

**Fix:** Start the game from the Gryphline launcher instead.

### Two copies of the game running

**Cause:** e.g. an unsupported direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`).
# Known Issues

Comprehensive documentation of known issues, limitations, and workarounds for **Endfield_FineWine** — running *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine.

> **Last updated:** October 2026
>
> This page documents issues that are **understood** — i.e. we know they exist, often know the cause, and usually have a workaround. For step-by-step fixes to specific failures, see [troubleshooting.md](troubleshooting.md). For the full engineering detail behind each issue, follow the links into the research docs.

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [Anti-Cheat & ACE](#anti-cheat--ace)
3. [Graphics & Rendering](#graphics--rendering)
4. [The Gryphline Launcher](#the-gryphline-launcher)
5. [Performance & Memory](#performance--memory)
6. [Mod Injection (EFMI/XXMI)](#mod-injection-efmixxmi)
7. [NotProton / Steam Integration](#notproton--steam-integration)
8. [Known Unresolved Issues](#known-unresolved-issues)
9. [Where to Get Help](#where-to-get-help)

---

## Setup & Deployment

### 1. CrossOver Version Mismatch

**Symptom:** The swap script reports `"CrossOver.app is version X, expected 26.3"`.

**Cause:** The patched Wine modules must match the Wine ABI of the CrossOver build they're swapped into. FineWine targets **CrossOver 26.3** specifically.

**Fix:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).

---

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptom:** The patched app bundle fails to launch, macOS shows a repeated "damaged" dialog, or binaries are killed with exit code **137** (`SIGKILL`).

**Cause:** The patched bundle's code-signing seal is missing or broken. This commonly happens when:
- The bundle was launched before verification completed
- Files inside the app were edited by hand
- The bundle carries a `com.apple.provenance` xattr from a Gatekeeper-checked download

**Fix:** Click **Cancel** (not *Move to Trash*) on the dialog, then re-run the swap script:

```bash
./scripts/swap-into-crossover.sh
```bash

This re-seals the bundle. If you edited files inside the patched app by hand, re-seal it manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Details:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 3. ACE "Driver Error 13"

**Symptom:** The game fails to start with an ACE driver error code 13.

**Cause:** The patched `ntdll.so` / `ntoskrnl.exe` modules aren't loading — typically because:
- You launched the **stock** CrossOver instead of the patched app
- The swap paths were incorrect
- The bundle seal was broken (see issue #2 above)

**Fix:** Verify you are launching from `/Applications/CrossOver_Endfield_Patch.app`, not the stock CrossOver. Re-run `./scripts/swap-into-crossover.sh` if unsure.

---

### 4. Bottle or Launcher Opens the Stock CrossOver

**Symptom:** Clicking a bottle's program (or an old `Arknights Endfield.app` stub) opens the **stock** CrossOver instead of the patched one.

**Cause:** CrossOver bakes the **creating app's bundle identifier** into every program stub it generates. Anything created before patching stays bound to the stock app.

**Fix:**
1. Quit both the stock and patched CrossOver apps
2. Delete the stock app's launchers from `~/Applications/CrossOver/…`
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**

The Patcher's **Automated Setup…** does this automatically. See [installation.md §4](installation.md#4-create-the-bottle-and-install-the-game).

---

### 5. A Program in the Patched CrossOver Returns Exit Code 11

**Symptom:** A Windows program returns `11` with only two `msync:` lines in the CrossOver error dialog.

**Cause:** Those two `msync:` lines are **normal** wineserver startup output (they appear on successful runs too). The dialog has truncated the useful part. Status `11` is what macOS reports for a process killed by `SIGSEGV` — this is a Wine-side crash, not an installer error.

**Fix:** Run the same program through the patched app's wine from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash

Include your macOS version and the exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in a report — CrossOver point builds that all say `26.3` can ship different Wine modules.

---

### 6. GRYPHLINK Not Listed in the Bottle

**Symptom:** CrossOver shows only "Uninstall GRYPHLINK" — the launcher's shortcuts weren't registered with CrossOver's menus (common after installing the launcher from the command line).

**Fix:** Re-register the shortcuts, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

---

## Anti-Cheat & ACE

### 7. Game Stopped Launching After a Late-2026 Update

**Symptom:** The log ends with `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`.

**Cause:** The game replaced `ACE-BASE.sys` with a new **`ACE-CORE*.sys`** driver that aborts during `DriverEntry`. **Fixed** by the `ace-core/0001–0014` patches.

**Fix:** Ensure you're running a FineWine release that includes the `ace-core` patch series (1.2.3+). The game now launches and is playable.

**Details:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

---

### 8. ACE-CORE Services Report STOPPED (Exit 1067)

**Symptom:** The game runs and is playable, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED` with exit code `1067`.

**Status:** **Harmless for gameplay.** `65636154` decodes to `"Tace"` — ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 second for an event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067`. The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is **not actually running**.

**Workaround:** None needed for gameplay. This is a known cosmetic issue.

**Details:** [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md#139-runtime-tace-is-a-timed-notify-routine-handshake)

---

## Graphics & Rendering

### 9. DXMT: Enabling DLSS Turns the Scene Black

**Symptom:** Enabling DLSS in-game produces a black screen with `NGX: missing evaluation parameter Color`.

**Cause:** CrossOver 26.3's bundled **DXMT 0.80** cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers. The missing conversion in `castable()` makes that lookup fail.

**Fix:** Use **TAAU** or **AMD FSR3** with the stock DXMT build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

**Note:** FineWine 1.2.3 does not ship that DXMT fix. See [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

### 10. White / Blank Screen (Very Common After a Game Update)

**Symptom:** The game launches but renders a white or blank screen.

**Cause:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Fix:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button), **or**
- Launch with `-force-d3d11`

DirectX 11 uses the mature D3DMetal/DXMT path. **Vulkan also works** through the patched MoltenVK the Patcher bundles.

**⚠️ Important:** Do **not** fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

**Details:** [graphics-performance.md](graphics-performance.md)

---

### 11. `unityplayer.dll` "Missing or Corrupt" (Error 1114)

**Symptom:** Windows error 1114 — "missing or corrupt" when launching the game.

**Cause:** A DLL-init failure, usually from:
- Swapping graphics DLLs (see issue #10 above)
- Launching `Endfield.exe` directly without the launcher's working directory

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

---

### 12. High Resolution Mode Renders a White Screen

**Symptom:** Enabling High Resolution Mode in the bottle's Advanced Settings produces a white screen.

**Cause:** Known incompatibility with the current graphics stack.

**Fix:** Leave High Resolution Mode **off** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

---

### 13. Black Screen on Later Launches

**Symptom:** The game runs fine on first launch, then shows a black screen on subsequent launches.

**Cause:** Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2). The reporter's workaround was to delete the game's registry data:

- `HKCU\Software\Gryphline\Endfield`
- `…\Gphline\sdk_data\…`

(settings and login cache). Access via CrossOver → *Run Command* → `regedit`. This resets the in-game settings.

---

### 14. Vulkan Mode: GPU Hang After Teleporting to Snowy Forest

**Symptom:** In Vulkan mode, teleporting to Snowy Forest causes a GPU hang that makes macOS kill WindowServer, logging you out ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).

**Cause:** A GPU hang in the MoltenVK rendering path.

**Fix:** The patched MoltenVK bundled by the Patcher fixes this. With an older/stock MoltenVK, play that area in DirectX 11.

---

### 15. Vulkan Mode: Bushes/Grass Render as Stretched Polygons

**Symptom:** After updating the patched MoltenVK, bushes/grass render as odd, stretched polygons or blocky lines.

**Cause:** The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds MSL/pipelines MoltenVK compiled under the **previous** module build. Once modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match.

**Fix:** Quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.

---

### 16. Vulkan Mode: Pipeline Compilation Failures

**Symptom:** A few pipelines fail to compile with:
```python
VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15
```python

**Cause:** MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit and its pipeline isn't created. These are usually unused material permutations.

**Fix:** If a visible object is missing or black, this is the cause. Upstream MoltenVK limitation. Visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture.

---

## The Gryphline Launcher

### 17. The Gryphline Launcher Opens and Then Immediately Closes

**Symptom:** The launcher window appears for 1–2 seconds then closes when started from the CrossOver bottle's *Start* button.

**Cause:** The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on that GUI path. It's unrelated to the ACE fixes, and **no bottle setting fixes it** (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash).

**Fix:** Start the launcher through the **direct wine path** instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

To start the game **directly** (bypassing the launcher, once installed), use `scripts/launch-endfield.sh`.

**Details:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)

---

## Performance & Memory

### 18. Memory-Pressure Freeze on 16 GB Macs

**Symptom:** The game freezes with sound still playing. Swap climbs to several GB with free memory near zero.

**Cause:** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else. On a 16 GB Mac this leads to a memory-pressure freeze.

**Fix:** Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch.

**Mitigation:**
- Close all background applications before playing
- Lower Texture Quality (the main memory lever)
- Lower resolution / render scale
- Use DXMT backend (uses roughly half the RAM of D3DMetal)

**Details:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

### 19. MacBook Air — OFF LIMITS

**Symptom:** Severe thermal throttling, heavy stuttering, freezes, and stalls.

**Cause:** MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat.

**Fix:** An **actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

---

## Mod Injection (EFMI/XXMI)

### 20. EFMI/XXMI Mod Loading — Known Limitations

**Status:** Mod

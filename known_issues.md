# Known Issues

Comprehensive catalog of known issues, root causes, and workarounds for **Arknights: Endfield** running on Apple Silicon macOS through the patched CrossOver Wine build. This page consolidates issues from across the project documentation.

> **Last updated:** Based on FineWine 1.2.3 / CrossOver 26.3
> **Status:** Game launches and is playable. Several known limitations remain (documented below).

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [Anti-Cheat & Launch](#anti-cheat--launch)
3. [In-Game Graphics](#in-game-graphics)
4. [Performance & Hardware](#performance--hardware)
5. [The Gryphline Launcher](#the-gryphline-launcher)
6. [General Issues](#general-issues)
7. [Known Unresolved Issues](#known-unresolved-issues)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.3"

The module swap requires a matching Wine ABI. **Install CrossOver 26.3 specifically** — the patched modules are built against Wine 11.0 (CrossOver 26.3's bundled Wine). Other versions will not work.

**Fix:** Download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).

---

### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. This commonly occurs after:

- Manually editing files inside the patched app
- Launching the app before verification completes
- The bundle carrying a `com.apple.provenance` xattr (from apps that were Gatekeeper-checked after download)

**Fix:** Click **Cancel** (not *Move to Trash*) on the dialog, then re-run the swap script:

```bash
./scripts/swap-into-crossover.sh
```

This re-seals the bundle. If you edited files by hand, re-seal manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```

**Details:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### ACE "driver error 13" comes back

The patched `ntdll.so` / `ntoskrnl.exe` aren't loading. Verify:

1. You launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock `CrossOver.app`
2. The swap paths are correct (see `scripts/swap-into-crossover.sh`)
3. The bottle's `CX_GRAPHICS_BACKEND` is set correctly

**Fix:** Re-run `./scripts/swap-into-crossover.sh` and verify the modules were copied:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```

---

### GRYPHLINK isn't listed in the bottle

After installing the launcher from the command line, CrossOver may only show "Uninstall GRYPHLINK" instead of the full launcher entry.

**Fix:** Re-register the launcher's shortcuts:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```

Then reopen the bottle's page in CrossOver.

---

## Anti-Cheat & Launch

### Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`. This was a **known regression** that has since been **fixed** by the `ace-core/0001–0014` patches.

**Status:** ✅ Fixed. The game now launches and is playable.

**Details:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and [issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

---

### The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**This is harmless for gameplay.** The `65636154` code decodes to `"Tace"` — ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits ~1 second for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067` (`ERROR_PROCESS_ABORTED`).

The user-mode ACE process is separate and stays connected, so **the game plays normally** — but the kernel component is not actually running.

**Status:** Known cosmetic issue. Gameplay is unaffected.

**Details:** [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md)

---

### The launcher opens inconsistently, then crashes and leaves `winedevice` / `.exe` processes behind

On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Fix:** Force-quit the leftover Wine processes, then re-apply the bottle with MSync disabled:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```

If the problem started after switching to DXMT, test the known-stable fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and do not run the XXMI DirectX 11 path.

If disabling MSync doesn't help, capture the failure with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) before reopening the issue. Repeated `c0000005` nested exceptions ending in a stack overflow point to the Wine/ACE timing path rather than graphics settings.

---

## In-Game Graphics

### DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Fix:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

**Details:** [DLSS compatibility under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds)

---

### White / blank screen (very common after a game update)

The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3:

- **DX12** → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Vulkan** needs a newer MoltenVK (see below)

**Fix: Run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button), or launch Unity with `-force-d3d11`.

DX11 uses the mature D3DMetal/DXMT path and renders correctly.

⚠️ **Do NOT try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies** — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

**Background:** [graphics-performance.md](graphics-performance.md)

---

### Vulkan mode: the screen goes black after you change FPS or V-Sync

CrossOver's MoltenVK doesn't survive the game recreating its swapchain. The game keeps running but won't close normally.

**Fix:** Stop it with:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```

Then install MoltenVK 1.4.2 or the patched one ([graphics-performance.md → Experimental: the Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer)), or play in DirectX 11.

---

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)). The patched MoltenVK is meant to fix this; with stock MoltenVK, play that area in DirectX 11.

---

### Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK

The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match.

**Fix (manual):** quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```

The next launch is slower while pipelines recompile (same cold-cache behaviour as the shader warm-up). Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.

---

### Vulkan mode: a few pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)

MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit and its pipeline isn't created. These are usually unused material permutations; if a visible object is missing or black, this is the cause.

(Upstream MoltenVK limitation; visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture.)

---

### `unityplayer.dll` "missing or corrupt" (error 1114)

A DLL-init failure, usually from:

- Swapping graphics DLLs (see white screen section above)
- Launching `Endfield.exe` directly without the launcher's working directory

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

---

### High Resolution Mode (the bottle's Advanced Settings) renders a white screen

Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

---

### Black screen on later launches

Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter's workaround was to delete the game's registry data:

- `HKCU\Software\Gryphline\Endfield`
- `…\Gryphline\sdk_data\…`

…settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`. That resets the in-game settings.

---

## Performance & Hardware

### MacBook Air is OFF-LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

---

### Freeze with sound still playing on a 16 GB Mac

The memory-pressure freeze described in [14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md). Force-quit, free memory, relaunch.

**Early warning while playing:** swap climbing past ~6 GB with free memory near zero.

---

### "Device Load: Hardware overloaded" warning

This can be ignored: the game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread. It does not indicate a real problem.

---

## The Gryphline Launcher

### The Gryphline launcher opens and then immediately closes when started from the CrossOver app's bottle *Start* button

The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on that GUI path. It's unrelated to the ACE fixes, and **no bottle setting fixes it** (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash).

**It *does* stay up via the direct `wine --cx-app` path:** double-click the generated **`Arknights Endfield.app`** (created next to the patched app by the installer/Patcher — see [15](project-information/15-launcher-qtwebengine-crash.md)), which opens the launcher that way.

To start the game *directly* (bypassing the launcher, once installed), use `scripts/launch-endfield.sh`.

**Details:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)

---

## General Issues

### Two copies of the game running

E.g. a direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`); quit both and start one.

---

### Start programs from the CrossOver window, not from the per-program app stubs

CrossOver creates per-program app stubs in `~/Applications/CrossOver/` (also what Spotlight/Launchpad finds). Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged.

---

### Something else? Capture a failure log

Capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue. How the capture loop was used to find the original failure: [10-milestone-1-results.md](project-information/10-milestone-1-results.md).

---

## Known Unresolved Issues

### 1. The Gryphline Launcher QtWebEngine crash — UNRESOLVED

**Status:** UNRESOLVED (Oct 2026). The Gryphline launcher's Chromium renderer (`QtWebEngineProcess.exe`) crashes under Wine with `0xe0000008` (Chromium's "out of memory" fatal). Instrumented Wine syscalls show **no failing Wine kernel-side call** — the "OOM" is decided inside Chromium, not triggered by a failing Wine syscall. Not a single missing export or object-namespace bug.

**Workaround:** Use `scripts/launch-endfield.sh` to start the game directly (bypassing the launcher), or use the double-clickable `Arknights Endfield.app` alias that launches via the direct wine path.

**Details:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)

---

### 2. ACE-CORE "Tace" kernel watchdog — COSMETIC

The `ACE-CORE*.sys` drivers still raise `KeBugCheckEx 0x65636154` ("Tace") from a background watchdog thread ~1 second after init, and the Service Control Manager reports both services `STOPPED` (exit 1067). **Gameplay is unaffected** because the user-mode ACE path runs in its own process.

**Status:** Known cosmetic issue. The kernel component is not actually running, but the game plays normally.

**Details:** [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md)

---

### 3. Vulkan renderer — EXPERIMENTAL

The Vulkan renderer works only with MoltenVK 1.4.2+ (not CrossOver's bundled 1.2.10). Even with 1.4.2, known issues remain:

- Teleporting to Snowy Forest can hang the GPU (macOS then kills WindowServer)
- TAAU/FSR3 artifacts near Recycling Stations
- Stutter until Metal's pipeline cache is built
- Pipeline cache staleness after MoltenVK updates (b
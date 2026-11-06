# Troubleshooting Guide — Endfield_FineWine

**Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine**

This guide covers common failures, diagnostic procedures, and fixes. For background on how the patches work, see [technical.md](technical.md). For step-by-step setup, see [installation.md](installation.md).

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [Anti-Cheat & Launch Failures](#anti-cheat--launch-failures)
3. [Graphics & Rendering](#graphics--rendering)
4. [Performance & Memory](#performance--memory)
5. [Launcher & UI Issues](#launcher--ui-issues)
6. [Mod Injection (EFMI/XXMI)](#mod-injection-efmixxmi)
7. [NotProton / Steam Integration](#notproton--steam-integration)
8. [Debugging & Log Analysis](#debugging--log-analysis)
9. [System Requirements](#system-requirements)
10. [Escalation & Support](#escalation--support)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.3"

**Problem:** The module swap requires a matching Wine ABI.

**Solution:** Install CrossOver 26.3 specifically from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) must match the build's Wine 11.0 ABI.

---

### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

**Problem:** The patched bundle's signature seal is missing or broken. macOS flags the app as damaged and kills every binary inside it.

**Solution:**
1. Click **Cancel** (not *Move to Trash*) on the dialog.
2. Re-run the swap script — it moves an old copy macOS won't let it delete to the Trash and rebuilds:
   ```bash
   ./scripts/swap-into-crossover.sh
```javascript
3. If you edited files inside the patched app by hand, re-seal it directly:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
4. **Verify before first launch:**
   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash
   Details: [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

**Root cause:** A fresh copy carrying a `com.apple.provenance` xattr has its signature checked at first exec. Once macOS tags the bundle with `com.apple.macl`, it blocks further edits inside it. Don't launch a bundle that hasn't verified.

---

### ACE "driver error 13" comes back after working

**Problem:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Solution:**
1. Verify the swap paths are correct — the three patched modules must be at:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`
2. Confirm you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock `CrossOver.app`.
3. Verify the `LC_RPATH` on `ntdll.so` includes `@loader_path/../../../lib64` (needed for `cxcompatdb.so` → D3DMetal):
   ```bash
   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash

---

### Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the *stock* CrossOver

**Problem:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created before patching stays bound to the stock app.

**Solution:**
1. Quit both apps.
2. Delete the stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically).

---

### A Windows program in the *patched* CrossOver returns `11`, with only two `msync:` lines in the error dialog

**Problem:** The dialog has truncated the useful error part. The two `msync:` lines are normal wineserver startup output (they appear on successful runs too).

**Solution:** Run the same program through the patched app's wine from Terminal to see the real error:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash
Status `11` = macOS reports a process killed by `SIGSEGV` — a Wine-side crash, not an installer error. Include your macOS version and exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in a report.

---

### The Gryphline launcher opens and then immediately closes when started from the CrossOver app's bottle *Start* button

**Problem:** The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI path. This is unrelated to the ACE fixes, and **no bottle setting fixes it** (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash).

**Solution:** Start the launcher through the direct `wine --cx-app` path instead:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
Details: [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

---

### Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Problem:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.

**Solution:** **Fixed** by the `ace-core/0001–0014` patches; the game now launches and is playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

To capture a failure log:
```bash
scripts/01-capture-failure.sh  # with WINEDEBUG=+ntoskrnl,+module,+loaddll
```bash

---

### The log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Problem:** `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host.

**Solution:** **Harmless for gameplay.** The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is *not* actually running. Analysis and an experimental fix (`ace-core/0015`): [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md).

---

### The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind

**Problem:** On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Solution:** Force-quit the leftover Wine processes, then re-apply the bottle with MSync disabled and retry:
```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
If the problem started after switching to DXMT, also test the known-stable fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and do not run the XXMI DirectX 11 path.

If disabling MSync does not help, capture the failure with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) before reopening the issue. Repeated `c0000005` nested exceptions ending in a stack overflow point to the Wine/ACE timing path rather than graphics settings.

---

### GRYPHLINK isn't listed in the bottle (CrossOver shows only "Uninstall GRYPHLINK")

**Problem:** The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line).

**Solution:** Re-register them, then reopen the bottle's page:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

---

## Anti-Cheat & Launch Failures

### White / blank screen (very common after a game update)

**Problem:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Solution:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or
- Launch Unity with `-force-d3d11`.

DirectX 11 uses the mature D3DMetal/DXMT path. **Vulkan also works** through the patched MoltenVK the Patcher bundles ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)).

**Do NOT** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**); those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

---

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Problem:** A DLL-init failure, usually from swapping graphics DLLs (see above) or launching `Endfield.exe` directly without the launcher's working directory.

**Solution:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

---

### Black screen on later launches

**Problem:** Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter's workaround was to delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

---

### Black window when starting `Endfield.exe` directly

**Problem:** Direct launches (including `scripts/launch-endfield.sh`) are not a supported way to use FineWine, and on recent game builds they can stop here.

**Solution:** Start the game from the Gryphline launcher instead.

---

### Two copies of the game running

**Problem:** E.g. an unsupported direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`).

**Solution:** Quit both and start one.

---

### High Resolution Mode (the bottle's Advanced Settings) renders a white screen

**Solution:** Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

---

## Graphics & Rendering

### DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Problem:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Solution:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not replace DXMT with a fixed build.

---

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Problem:** A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).

**Solution:** The patched MoltenVK bundled by the Patcher fixes this. With an older/stock MoltenVK, play that area in DirectX 11.

---

### Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK

**Problem:** The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build.

**Solution:** Quit the game, delete the cache, and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.

---

### Vulkan mode: a few pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)

**Problem:** MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit.

**Solution:** Upstream MoltenVK limitation. Visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture. These are usually unused material permutations.

---

### Backend selection guidance

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

Enable **MSync**. For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). With CrossOver 26.3's stock DXMT 0.

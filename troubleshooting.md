# Troubleshooting Guide for Endfield_FineWine

This guide covers common failures when running **Arknights: Endfield** on Apple Silicon macOS with the patched CrossOver Wine, and what to do about them. It is organised by symptom, with diagnostic steps, tools, and solutions.

For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](#debug-logging-and-log-capture).

---

## 1. Setup & deployment

### 1.1 "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

**Symptoms:** Double-clicking the patched app shows a macOS dialog; `wineserver --version` exits 137; every binary inside is SIGKILLed.

**Cause:** The patched bundle's signature seal is missing or broken. macOS flags the bundle as damaged on first launch and then refuses to execute anything inside it.

**Solution:** Re-run the swap script, which re-seals the bundle.

```bash
./scripts/swap-into-crossover.sh
```

If you edited files inside the patched app by hand, re-seal it manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```

Click **Cancel** (not *Move to Trash*) when macOS asks you to move the damaged app to the Trash.

**Details:** [05-swapping-into-crossover.md → Verified recipe](docs/project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

---

### 1.2 "CrossOver.app is version X, expected 26.3"

**Symptoms:** The swap script refuses to proceed because the installed CrossOver does not match the expected Wine ABI.

**Solution:** Install **CrossOver 26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI.

---

### 1.3 ACE "driver error 13" comes back

**Symptoms:** The game fails to launch with an ACE error; the patched `ntdll.so`/`ntoskrnl.exe` are not loading.

**Cause:** The module swap did not take effect, or you launched the game from the stock CrossOver instead of the patched one.

**Solution:**
- Verify the swap paths in `scripts/swap-into-crossover.sh`.
- Ensure you are launching the game from **`CrossOver_Endfield_Patch.app`**, not the stock CrossOver.
- Check that the bottle was created **after** patching (see §1.5).

---

### 1.4 Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the *stock* CrossOver

**Symptoms:** The game launcher or bottle programs open the unpatched CrossOver, bypassing the anti-cheat fixes.

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created before patching stays bound to the stock app.

**Solution:**
1. Quit both the stock and patched CrossOver apps.
2. Delete the stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically).

---

### 1.5 Fresh install: order matters

> [!IMPORTANT]
> **Patch CrossOver first, then create the bottle and install the Gryphline launcher from the patched app.**

If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

---

### 1.6 The Gryphline launcher opens and then immediately closes when started from the CrossOver app's bottle *Start* button

**Symptoms:** The launcher window appears for 1-2 seconds then disappears. The game can be started directly.

**Cause:** The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI path. This is unrelated to the ACE fixes.

**Solution:** Start the launcher through the `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```

**Details:** [15-launcher-qtwebengine-crash.md](docs/project-information/15-launcher-qtwebengine-crash.md).

---

### 1.7 GRYPHLINK isn't listed in the bottle (CrossOver shows only "Uninstall GRYPHLINK")

**Symptoms:** The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line).

**Solution:** Re-register them:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```

---

## 2. In-game graphics

### 2.1 White / blank screen (very common after a game update)

**Symptoms:** The game launches but shows a white or blank screen.

**Cause:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Solution:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), **or**
- Launch with `-force-d3d11`.

**Vulkan also works** through the patched MoltenVK the Patcher bundles. See [graphics-performance.md → The Vulkan renderer](docs/graphics-performance.md#the-vulkan-renderer).

> ⚠️ Do **not** "fix" the white screen by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

---

### 2.2 DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Symptoms:** With `CX_GRAPHICS_BACKEND=dxmt` and DLSS enabled, the screen goes black.

**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Solution:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not replace DXMT with a fixed build.

**Details:** [technical.md → DLSS under DXMT](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

### 2.3 Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Symptoms:** In Vulkan mode, teleporting to Snowy Forest causes a GPU hang that makes macOS kill WindowServer, logging you out.

**Cause:** A GPU hang with an older/stock MoltenVK.

**Solution:** The patched MoltenVK bundled by the Patcher fixes this. With an older/stock MoltenVK, play that area in DirectX 11.

**Details:** [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22).

---

### 2.4 Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK

**Symptoms:** After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), vegetation renders incorrectly.

**Cause:** The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change, the game can reuse entries that no longer match.

**Solution:** Quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not.

---

### 2.5 `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptoms:** Windows error 1114, "missing or corrupt", usually after swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.

**Cause:** A DLL-init failure, usually from swapping graphics DLLs (see §2.1) or launching `Endfield.exe` directly without the launcher's working directory.

**Solution:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

---

### 2.6 High Resolution Mode renders a white screen

**Symptoms:** Enabling High Resolution Mode in the bottle's Advanced Settings renders a white screen.

**Solution:** Leave it off. ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

---

### 2.7 Black screen on later launches

**Symptoms:** After a successful launch, subsequent launches show a black screen.

**Cause:** The game's registry data may be corrupted.

**Solution:** Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

**Details:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

---

### 2.8 Black window when starting `Endfield.exe` directly

**Symptoms:** Direct launches (including `scripts/launch-endfield.sh`) show a black window.

**Cause:** Direct launches are not a supported way to use FineWine, and on recent game builds they can stop here.

**Solution:** Start the game from the Gryphline launcher instead.

---

## 3. ACE & anti-cheat errors

### 3.1 Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Symptoms:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.

**Solution:** Fixed by the `ace-core/0001–0014` patches; the game now launches and is playable. See [14-ace-core-regression.md](docs/project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

Capture a failure log with `scripts/01-capture-failure.sh` (use `WINEDEBUG=+ntoskrnl,+module,+loaddll`).

---

### 3.2 The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Symptoms:** The game is playable, but the kernel component is not actually running.

**Cause:** `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (**all stubs in Wine**) and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067` (`ERROR_PROCESS_ABORTED`). The user-mode ACE process is separate and stays connected, so the game plays normally.

**Solution:** This is **harmless for gameplay**. The kernel component is not running, but the user-mode ACE path works.

**Details:** [14-ace-core-regression.md §13.9](docs/project-information/14-ace-core-regression.md).

---

### 3.3 ACE Center dialog: `(1-1812-1020)`

**Symptoms:** After the ACE-CORE fixes, the game shows:
> **ACE Center** — *"An exception occurred when the game security component was running, please close unnecessary software or other games, or restart the machine and try again."* `(1-1812-1020)`

**Cause:** The ACE-CORE driver's MDL/section-view handling needed the `dwproton/0007` patch (keep section views mapped while a locked MDL uses them). The fix is in `patches/stage2-dwproton/ace-core/0010`.

**Solution:** Ensure the MDL/section-view fix is deployed. See [14-ace-core-regression.md §13](docs/project-information/
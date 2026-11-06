# Known Issues

Comprehensive list of known issues, workarounds, and resolutions for **Endfield_FineWine**. This page is maintained as the single source of truth for reported problems. For the general troubleshooting guide, see [troubleshooting.md](troubleshooting.md).

> **How to report:** If you encounter an issue not listed here, capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue on [GitHub](https://github.com/stoicswe/Endfield_FineWine/issues). Include your macOS version, CrossOver build, and the relevant log excerpt.

---

## Contents

1. [Installation & Deployment](#1-installment-deployment)
2. [Anti-Cheat & Launching](#2-anti-cheat--launching)
3. [Graphics & Rendering](#3-graphics--rendering)
4. [Performance & Memory](#4-performance--memory)
5. [Modding (EFMI/XXMI)](#5-modding-efmixxmi)
6. [Launcher & UI](#6-launcher--ui)
7. [General](#7-general)

---

## 1. Installation & Deployment

### 1.1 "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptoms:** Repeatedly clicking the patched app shows a macOS dialog *"CrossOver_Endfield_Patch is damaged and can't be opened"*. Processes inside the bundle are killed with exit code 137 (SIGKILL).

**Cause:** The patched bundle's code-signing seal is missing or broken. This typically happens when:
- The bundle was launched before being properly sealed.
- The bundle carries a `com.apple.provenance` xattr (from being created by a Gatekeeper-checked app).
- Files inside the bundle were modified by hand without re-signing.

**Fix:** Re-run the swap script, which re-seals the bundle:

```bash
./scripts/swap-into-crossover.sh
```

The script stages the patched app in a temporary location, seals it, and moves it into place. If you edited files inside the patched app manually, re-seal it directly:

```bash
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```

**Details:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 1.2 "CrossOver.app is version X, expected 26.3"

**Symptoms:** The swap script or patcher refuses to proceed because the installed CrossOver version does not match the required 26.3.

**Cause:** The patched Wine modules are built against the Wine 11.0 ABI that CrossOver 26.3 ships. Other versions are incompatible.

**Fix:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). The patcher and scripts check the version and will not proceed on mismatched builds.

---

### 1.3 Clicking a bottle's program opens the *stock* CrossOver

**Symptoms:** Clicking a program launcher (or an old `Arknights Endfield.app` stub) in the bottle opens the stock `CrossOver.app` instead of the patched one.

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Launchers created before patching remain bound to the stock app.

**Fix:**
1. Quit both CrossOver apps.
2. Delete the stock app's launchers from `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**.

The patcher's **Automated Setup…** does this automatically. If you used the GUI, ensure you create the bottle from the patched app.

---

### 1.4 ACE "driver error 13" comes back after a rebuild

**Symptoms:** After rebuilding the patched modules, the game fails with the ACE anti-cheat "driver error 13" message.

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` are not loading, or the swap did not replace the correct files.

**Fix:** Verify the swap paths and ensure you launched the *patched* app. Check that these three modules are present in the patched bundle:

```bash
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```

If any are missing or have the wrong size, re-run `./scripts/swap-into-crossover.sh`.

---

### 1.5 A Windows program in the *patched* CrossOver returns `11` with only `msync:` lines

**Symptoms:** Running a Windows program from the patched CrossOver shows exit code `11` and the error dialog contains only two `msync:` lines.

**Cause:** The dialog has truncated the useful part. The two `msync:` lines are normal wineserver startup output (they appear on successful runs too).

**Fix:** Run the same program through the patched app's wine from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```

Status `11` is what macOS reports for a process killed by `SIGSEGV`, indicating a Wine-side crash rather than an installer error.

---

### 1.6 The Gryphline launcher opens and then immediately closes

**Symptoms:** Starting the launcher from the CrossOver bottle's *Start* button opens the window for 1-2 seconds, then it closes.

**Cause:** The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI path. This is unrelated to the ACE fixes and no bottle setting fixes it. See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

**Workaround:** Start the launcher through the direct `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```

Use this to install, update, and play the game.

---

## 2. Anti-Cheat & Launching

### 2.1 Game stopped launching after a late-2026 update — log ends in `KeBugCheckEx 65636157`

**Symptoms:** After a game update, the game fails to launch. The log ends with `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`.

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`. This is fixed by the `ace-core/0001–0014` patches.

**Fix:** Ensure you are using the latest FineWine release or rebuild with the `ace-core` patch series applied. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md).

**Capture a failure log:**

```bash
./scripts/01-capture-failure.sh   # uses WINEDEBUG=+ntoskrnl,+module,+loaddll
```

---

### 2.2 The log shows `KeBugCheckEx 65636154` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Symptoms:** The game runs and is playable, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and the ACE-CORE services report `STOPPED` with exit code `1067`.

**Cause:** **Harmless for gameplay.** `65636154` decodes to `"Tace"`. ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 second for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067`. The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is *not* actually running.

**Status:** Known cosmetic issue. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md#139).

---

### 2.3 The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind

**Symptoms:** The launcher opens sometimes, then crashes, leaving leftover Wine processes.

**Cause:** On Apple Silicon, this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Fix:** Force-quit the leftover Wine processes, then re-apply the bottle with MSync disabled:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```

If the problem started after switching to DXMT, also test the known-stable fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and do not run the XXMI DirectX 11 path.

If disabling MSync does not help, capture the failure with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) before reopening the issue. Repeated `c0000005` nested exceptions ending in a stack overflow point to the Wine/ACE timing path rather than graphics settings.

---

### 2.4 GRYPHLINK isn't listed in the bottle

**Symptoms:** CrossOver shows only "Uninstall GRYPHLINK" instead of the launcher in the bottle's program list.

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line).

**Fix:** Re-register them:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```

Then reopen the bottle's page.

---

## 3. Graphics & Rendering

### 3.1 DXMT: enabling DLSS turns the scene black

**Symptoms:** With DXMT backend and DLSS enabled, the game screen goes black. The log shows `NGX: missing evaluation parameter Color`.

**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers. This is a known bug in DXMT 0.80.

**Fix:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

**Details:** [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds)

---

### 3.2 White / blank screen (very common after a game update)

**Symptoms:** After a game update, the game shows a white or blank screen.

**Cause:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Fix:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or
- Launch Unity with `-force-d3d11`.

DirectX 11 uses the mature D3DMetal/DXMT path. **Vulkan also works** through the patched MoltenVK the Patcher bundles.

**Do not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

---

### 3.3 `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptoms:** The game fails with error 1114, "missing or corrupt" unityplayer.dll.

**Cause:** A DLL-init failure, usually from swapping graphics DLLs (see 3.2) or launching `Endfield.exe` directly without the launcher's working directory.

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

---

### 3.4 High Resolution Mode renders a white screen

**Symptoms:** Enabling High Resolution Mode in the bottle's Advanced Settings renders a white screen.

**Cause:** Known issue with the setting.

**Fix:** Leave High Resolution Mode off.

---

### 3.5 Black screen on later launches

**Symptoms:** After a successful launch, subsequent launches show a black window.

**Cause:** Reported in [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2). The reporter's workaround was to delete the game's registry data.

**Fix:** Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) — settings and login cache. Reset via CrossOver → *Run Command* → `regedit`, then log in again. That resets the in-game settings.

---

### 3.6 Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Symptoms:** In Vulkan mode, after teleporting to Snowy Forest, macOS logs you out with all apps closed.

**Cause:** A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).

**Fix:** The patched MoltenVK bundled by the Patcher fixes this. With an older/stock MoltenVK, play that area in DirectX 11.

---

### 3.7 Vulkan mode: bushes/grass render as odd, stretched polygons

**Symptoms:** In Vulkan mode, after updating the patched MoltenVK, bushes/grass render as odd, stretched polygons or blocky lines.

**Cause:** The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build. Once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match.

**Fix:** Quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not.
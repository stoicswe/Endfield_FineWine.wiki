# Endfield_FineWine Wiki — Known Issues

## Troubleshooting Section

This page documents all known issues, failures, and workarounds for running **Arknights: Endfield** through the patched CrossOver Wine build provided by the Endfield_FineWine project. Each issue is categorized by theme, with causes, solutions, and references to related documentation.

> **⚠️ Important:** This project is provided as-is. While the patches allow Endfield's anti-cheat to operate on macOS, usage carries risks associated with running unsupported configurations. Always own licensed copies of the game, CrossOver, and required tools.

---

## 📦 Setup & Deployment

### 1. "CrossOver.app is version X, expected 26.3"

**Problem:** The swap script requires a matching Wine ABI. CrossOver versions other than 26.3 may have incompatible Wine module ABIs.

**Cause:** The patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are built against CrossOver 26.3's Wine 11.0 ABI. Other versions have different internal structures.

**Solution:**
- Install **CrossOver 26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover).
- Use the automated setup: `./scripts/swap-into-crossover.sh` which verifies the version match.
- If you already have a different CrossOver version, you must downgrade or use a fresh 26.3 install.

**Reference:** [installation.md §2](installation.md#2-deploy-into-crossover-scripted-recommended)

---

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened" (repeated)

**Problem:** The patched CrossOver bundle's signature seal is missing or broken, causing macOS to flag it as damaged every launch.

**Cause:** Editing files inside the patched app breaks CodeWeavers' code signature. macOS validates the bundle seal on every execution.

**Solution:**
- **Click Cancel** (not *Move to Trash*) when the dialog appears, then re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle.
- If you edited files manually, re-seal with:
  ```bash
  codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app
```bash
- Never delete the quarantine xattr without re-sealing first — this triggers the "damaged" dialog repeatedly.

**Reference:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 3. "ACE 'driver error 13' comes back"

**Problem:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or the swap wasn't applied correctly.

**Cause:** The patched modules weren't swapped into the CrossOver copy, or the bundle seal was broken, causing macOS to kill all binaries with exit 137.

**Solution:**
- Verify the swap: ensure `/Applications/CrossOver_Endfield_Patch.app` was created by `./scripts/swap-into-crossover.sh`.
- Check that the patched modules are in place:
  ```bash
  ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```bash
- Re-run the swap script from a clean CrossOver 26.3 install if unsure.
- Ensure you launched the **patched** app, not stock CrossOver.

**Reference:** [troubleshooting.md → ACE errors](troubleshooting.md#ace-driver-error-13-comes-back)

---

### 4. "Clicking a bottle's program opens the *stock* CrossOver"

**Problem:** Programs created before patching stay bound to the stock CrossOver bundle identifier.

**Cause:** CrossOver stamps every program launcher with the creating app's bundle identifier. A bottle or launcher made in stock CrossOver keeps opening the stock app.

**Solution:**
- Quit both CrossOver apps.
- Delete stubs under `~/Applications/CrossOver/...` (stock app's launchers).
- Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this).
- If using the manual build: run `./scripts/create-bottle.sh` **after** patching.

**Reference:** [troubleshooting.md → Bottle creation](troubleshooting.md#clicking-a-bottles-program-opens-the-stock-crossover)

---

### 5. "A Windows program in the *patched* CrossOver returns `11`, with only the two `msync:` lines"

**Problem:** The CrossOver error dialog shows truncated output; `Status 11` appears.

**Cause:** `Status 11` is what macOS reports for a process killed by `SIGSEGV`. This is a Wine-side crash, not an installer error.

**Solution:**
- Run the program through the patched app's wine from Terminal to see the real error:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
    --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash
- Include your macOS version and the exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in a report.
- CrossOver point builds that all say `26.3` can ship different Wine modules — cross-check with previous FineWine releases.

**Reference:** [troubleshooting.md → Error 11](troubleshooting.md#status-11-with-only-the-two-msync-lines-in-the-crossover-error-dialog)

---

### 6. "The Gryphline launcher opens and then immediately closes when started from the CrossOver app's bottle *Start* button"

**Problem:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the GUI path.

**Cause:** Chromium under Wine has a renderer crash (0xe0000008) when starting the compositor tile workers. This is unrelated to ACE fixes.

**Solution:**
- **Workaround:** Start the launcher through the direct wine path instead:
  ```bash
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
- **Direct game launch (bypassing launcher):** Once installed, use `scripts/launch-endfield.sh` to start the game directly — the game has its own login screen.
- **Disable MSync** if the problem started after switching to DXMT:
  ```bash
  MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

**Reference:** [troubleshooting.md → Launcher crash](troubleshooting.md#the-launcher-opens-inconsistently-then-crashes-and-leaves-winedeviceexe-processes-behind)

---

### 7. "Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`"

**Problem:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.

**Cause:** A game update introduced the `ACE-CORE` driver generation, which requires additional kernel exports and `lsass.exe` stub.

**Solution:**
- Apply the `ace-core` patches from this repository (see [14-ace-core-regression.md](14-ace-core-regression.md)).
- Ensure `lsass.exe` is installed — the downstream fork ships a stub and starts it from `wineboot`.
- Recreate the bottle after applying patches: `UPDATE=1 ./scripts/create-bottle.sh`.
- Capture failure logs with `scripts/01-capture-failure.sh` using `WINEDEBUG=+ntoskrnl,+module,+loaddll`.

**Reference:** [14-ace-core-regression.md](14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)

---

### 8. "The Gryphline launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind"

**Problem:** On Apple Silicon, Rosetta/ACE timing path interacts with MSync, leaving orphaned processes.

**Cause:** MSync + D3DMetal backend interaction on Apple Silicon can cause the renderer to crash, leaving `winedevice` processes running.

**Solution:**
- Force-quit leftover Wine processes, then re-apply the bottle with MSync disabled:
  ```bash
  MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
- If the problem started after switching to DXMT, test the fallback: set bottle backend to D3DMetal, launch in Vulkan, and avoid the DX11 path.
- Capture failure with `scripts/01-capture-failure.sh` before reopening an issue.

**Reference:** [troubleshooting.md → MSync interaction](troubleshooting.md#the-launcher-opens-inconsistently-then-crashes-and-leaves-winedeviceexe-processes-behind)

---

## 🎮 In-Game Graphics

### 9. "DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`"

**Problem:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Cause:** The `castable()` function in DXMT's `nvngx.dll` misses the resource-pointer conversion.

**Solution:**
- Use **TAAU** or **AMD FSR3** with stock DXMT 0.80.
- For DLSS: use a DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).
- FineWine 1.2.3 alone does not ship this DXMT fix — you need a patched DXMT build.

**Reference:** [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds)

---

### 10. "White / blank screen (very common after a game update)"

**Problem:** Game shipped an update that reset its renderer to **DirectX 12**, which doesn't work under CrossOver 26.3.

**Cause:** `vkd3d` can't compile the game's DXIL/SM6 shaders → white screen.

**Solution:**
- **Fix:** Run the game in **DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to Start), or launch `Endfield.exe` with `-force-d3d11`.
- **Vulkan also works** through the patched MoltenVK the Patcher bundles.
- **Do NOT** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (error 1114).

**Reference:** [troubleshooting.md → In-game graphics](troubleshooting.md#white-blank-screen-very-common-after-a-game-update)

---

### 11. "Vulkan mode: logged out with every app closed after teleporting to Snowy Forest"

**Problem:** GPU hang that makes macOS kill WindowServer.

**Cause:** Older/stock MoltenVK has a swapchain recreation bug.

**Solution:**
- Use the **patched MoltenVK** bundled by the Patcher (upgraded to 1.4.2 by default via `swap-into-crossover.sh`).
- If using an older MoltenVK, play that area in **DirectX 11** mode.
- After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the pipeline cache:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights

# Known Issues

Curated list of known bugs, limitations, and workarounds for **Endfield_FineWine** — running Arknights: Endfield on Apple Silicon macOS through the patched CrossOver build and the FineWine standalone app.

This page complements [troubleshooting.md](../troubleshooting.md) (step-by-step fixes for common failures) and [installation.md](../installation.md) (setup instructions). Use this page to check whether a problem you are seeing is already documented, what its status is, and which workaround applies.

> [!TIP]
> **Status key:** `Open` — no fix yet; `Workaround` — mitigations exist; `Fixed` — resolved in a released patch or app version; `Investigating` — root cause under review.

---

## How to use this page

1. Find the symptom that matches what you are experiencing.
2. Check the **Status** and **Affected versions** columns.
3. Apply the **Workaround** if one is listed, or follow the linked documentation for a full procedure.
4. If your issue is not listed, see [Reporting a new issue](#reporting-a-new-issue) at the bottom of this page.

---

## Installation & deployment

| # | Issue | Status | Affected | Workaround |
|---|-------|--------|----------|------------|
| 1 | **"CrossOver.app is version X, expected 26.3"** — the module swap requires a matching Wine ABI. | Open | All patcher installs | Install **CrossOver 26.3** specifically. The swapped modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) must match the installed build's Wine 11.0 ABI. |
| 2 | **"CrossOver_Endfield_Patch is damaged and can't be opened"** — repeats on every attempt; binaries killed with exit 137. | Fixed (script) | Patcher installs on macOS 27 | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle ad-hoc. If you edited files inside the patched app by hand, re-seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. See [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4). |
| 3 | **Old bottle launchers open the stock CrossOver** — CrossOver stamps every program stub with the bundle ID of the app that created it, so anything made before patching stays bound to the stock app. | Workaround | All patcher installs | Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**. The Patcher's **Automated Setup…** does this automatically. |
| 4 | **Windows program returns exit code 11** with only two `msync:` lines in the CrossOver error dialog. | Workaround | All patcher installs | Those two lines are normal wineserver startup output. Run the program through Terminal to see the real error (exit 11 = `SIGSEGV`, a Wine-side crash):<br><br>`CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`<br>`"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe`<br><br>Include your macOS version and exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in any report. |

---

## Game launch & anti-cheat (ACE)

| # | Issue | Status | Affected | Workaround |
|---|-------|--------|----------|------------|
| 5 | **ACE "driver error 13"** — the patched `ntdll.so`/`ntoskrnl.exe` are not loading, or you launched the stock app. | Fixed | Early patcher builds | Verify the swap paths and that you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock `CrossOver.app`. |
| 6 | **Game stopped launching after a late-2026 update** — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`. | Fixed | CrossOver 26.3 + patched Wine | The new `ACE-CORE*.sys` driver aborts during `DriverEntry`. Fixed by the `ace-core/0001–0014` patches. Capture a failure log with `scripts/01-capture-failure.sh` (`WINEDEBUG=+ntoskrnl,+module,+loaddll`) and see [14-ace-core-regression.md](project-information/14-ace-core-regression.md). |
| 7 | **ACE-CORE services report `STOPPED`, exit code 1067** — log shows `KeBugCheckEx 65636154 0 0 0 0`. | Workaround (harmless) | All patcher installs | `65636154` decodes to `"Tace"` — a timed notify-routine handshake timeout in the driver's watchdog thread. The user-mode ACE process stays connected, so **gameplay is unaffected**. The kernel component is not actually running. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md). |
| 8 | **Exit code 11 / `SIGSEGV` during installer or launcher startup** — Wine-side crash, not an installer error. | Investigating | All patcher installs | Run through Terminal with `--debugmsg err+all` to capture the real error. Include macOS version and exact CrossOver build in reports. CrossOver point builds that all say `26.3` can ship different Wine modules. |
| 9 | **Game won't launch after a game update** — white/blank screen. | Workaround | All patcher installs | The update likely reset the renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` cannot compile DXIL/SM6 shaders). Run the game in **DirectX 11** via the launcher's **Launch with DirectX 11** dropdown, or launch with `-force-d3d11`. Vulkan also works through the patched MoltenVK. |

---

## Graphics & rendering

| # | Issue | Status | Affected | Workaround |
|---|-------|--------|----------|------------|
| 10 | **DXMT: enabling DLSS turns the scene black** with `NGX: missing evaluation parameter Color`. | Workaround | CrossOver 26.3 stock DXMT 0.80 | Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not replace DXMT with a fixed build. |
| 11 | **DXMT turns white after changing resolution, display mode, V-Sync, or returning from focus loss**. | Workaround | CrossOver 26.3 Wine 11.0 | Use **Fullscreen Window** and avoid changing V-Sync. The Wine backport in `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch` fixes this; rebuild and reapply the patched Wine modules. If the setting was saved in the broken state, restore V-Sync with:<br>`wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f` |
| 12 | **Vulkan mode: logged out with every app closed after teleporting to Snowy Forest**. | Fixed (patched MoltenVK) | Stock/older MoltenVK | A GPU hang makes macOS kill WindowServer. The patched MoltenVK 1.4.2 bundled by the Patcher fixes this. With an older/stock MoltenVK, play that area in DirectX 11. |
| 13 | **Vulkan mode: bushes/grass render as odd, stretched polygons after updating patched MoltenVK**. | Workaround | Patched MoltenVK 1.4.2+ | The game's Vulkan pipeline cache is stale. Quit the game and delete:<br>`rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"`<br>Let the game rebuild it on next launch. Only the Vulkan renderer is affected. |
| 14 | **Vulkan mode: a few pipelines fail to compile** (`'sampler' attribute parameter is out of bounds: must be between 0 and 15`). | Open | MoltenVK | MoltenVK binds descriptors for push-descriptor sets individually; Metal's 16-slot limit is exceeded. Usually unused material permutations. If a visible object is missing or black, this is the cause. Enable `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture to confirm. |
| 15 | **`unityplayer.dll` "missing or corrupt" (error 1114)**. | Workaround | All patcher installs | Usually caused by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies, or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default DLLs and launch via the Gryphline launcher. |
| 16 | **High Resolution Mode** renders a white screen. | Workaround | All patcher installs | Leave High Resolution Mode **off** in the bottle's Advanced Settings. |
| 17 | **Black screen on later launches**. | Workaround | All patcher installs | Delete the game's registry data (`HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. This resets in-game settings. |

---

## Launcher issues

| # | Issue | Status | Affected | Workaround |
|---|-------|--------|----------|------------|
| 18 | **Gryphline launcher opens and immediately closes** when started from the CrossOver app's bottle *Start* button. | **UNRESOLVED** | All patcher installs | The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on that GUI path. It is unrelated to ACE fixes, and no bottle setting fixes it. **It does stay up via the direct `wine --cx-app` path**: run `Launcher.exe` through `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead. See [15-launcher-qtwebengine-cr
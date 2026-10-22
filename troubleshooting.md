# Endfield_FineWine Troubleshooting Documentation

## Table of Contents

- [Common Error Messages and Solutions](#common-error-messages-and-solutions)
- [Installation and Setup Issues](#installation-and-setup-issues)
- [Diagnostic Steps and Tools](#diagnostic-steps-and-tools)
- [Runtime and Performance Problems](#runtime-and-performance-problems)
- [Configuration and Environment Issues](#configuration-and-environment-issues)
- [Debugging Procedures](#debugging-procedures)
- [Log Analysis Guidance](#log-analysis-guidance)
- [System Requirements Troubleshooting](#system-requirements-troubleshooting)
- [Integration and Compatibility Issues](#integration-and-compatibility-issues)
- [Escalation and Support Contact Information](#escalation-and-support-contact-information)

---

## Common Error Messages and Solutions

### Setup & Deployment Issues

| Error | Cause | Solution |
|-------|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Swap script requires matching Wine ABI | Install CrossOver 26.3 specifically. The patched modules and build scripts are designed for CrossOver 26.3's Wine 11.0 ABI. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Patched bundle's signature seal is missing or broken | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"ACE 'driver error 13' comes back"** | Patched `ntdll.so`/`ntoskrnl.exe` aren't loading | Verify the swap paths and that you launched the *patched* app, not stock CrossOver. |
| **"Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the *stock* CrossOver"** | CrossOver bakes the creating app's bundle identifier into every program stub it generates | Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this). |
| **"A Windows program in the *patched* CrossOver returns `11`, with only the two `msync:` lines in the CrossOver error dialog"** | Those two lines are normal wineserver startup output; dialog has truncated the useful part | Run the same program through the patched app's wine from Terminal to see the real error:```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```Status `11` is what macOS reports for a process killed by `SIGSEGV`, so this is a Wine-side crash rather than an installer error. Include your macOS version and the exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in a report.|
| **"The Gryphline launcher opens and then immediately closes when started from the CrossOver app's bottle *Start* button"** | Launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on that GUI path | **Workaround:** start it through the *direct* wine path instead:```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \\\n  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```The launcher stays up via this path. To start the game *directly* (bypassing the launcher, once installed), use `scripts/launch-endfield.sh`.|
| **"Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`"** | Game replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver that aborts during `DriverEntry` | **Fixed** by the `ace-core/0001–0014` patches; the game now launches and is playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43). Capture a failure log with `scripts/01-capture-failure.sh` (use `WINEDEBUG=+ntoskrnl,+module,+loaddll`).|
| **"The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`"** | Harmless for gameplay — `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067` (`ERROR_PROCESS_ABORTED`). The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is *not* actually running. | Analysis and an experimental fix (`ace-core/0015`): [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md).|
| **"Vulkan mode: logged out with every app closed after teleporting to Snowy Forest"** | GPU hang that makes macOS kill WindowServer | The patched MoltenVK bundled by the Patcher fixes this; with an older/stock MoltenVK, play that area in DirectX 11.|
| **"Vulkan mode: bushes/grass render as odd, stretched polygons after updating the patched MoltenVK"** | Game's Vulkan pipeline cache is stale | **Fix (manual):** quit the game, delete the cache, and let it rebuild:\n```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```The next launch is slower while pipelines recompile (same cold-cache behaviour as the shader warm-up). Only the Vulkan renderer is affected — DirectX 11 is not.|
| **"Vulkan mode: a few pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)** | MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit | Upstream MoltenVK limitation; visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture.|
| **"`unityplayer.dll` 'missing or corrupt' (error 1114)"** | DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.|
| **"High Resolution Mode renders a white screen"** | Known issue — white screen, performance would quadruple pixel count | Leave it off.|
| **"Black screen on later launches"** | Reported in issue #2; reporter's workaround was to delete the game's registry data (`HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.|
| **"Two copies of the game running"** — e.g. a direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`); quit both and start one.|
| **"Freeze with sound still playing on a 16 GB Mac"** — the memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md); force-quit, free memory, relaunch.|
| **"DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`"** | CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers. Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not ship that DXMT fix.| Use TAAU or FSR3 with CrossOver 26.3's stock DXMT 0.80. DLSS works through MetalFX only with the NGX fix.|
| **"White / blank screen (very common after a game update)"** | Game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`) | **Fix:** run the game in DirectX 11 — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch `Endfield.exe` with `-force-d3d11`. DirectX 11 uses the mature D3DMetal/DXMT path. **Vulkan also works** through the patched MoltenVK the Patcher bundles. Do **not

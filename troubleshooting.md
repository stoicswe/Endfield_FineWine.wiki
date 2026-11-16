# Endfield_FineWine Troubleshooting Guide

**Arknights: Endfield** on Apple Silicon macOS via a custom‑patched CrossOver Wine.

---

## Table of Contents

1. [Before You Start](#before-you-start)
2. [System Requirements Checklist](#system-requirements-checklist)
3. [Common Error Messages and Solutions](#common-error-messages-and-solutions)
4. [Diagnostic Steps and Tools](#diagnostic-steps-and-tools)
5. [Installation and Setup Issues](#installation-and-setup-issues)
6. [Runtime and Performance Problems](#runtime-and-performance-problems)
7. [Configuration and Environment Issues](#configuration-and-environment-issues)
8. [Debugging Procedures](#debugging-procedures)
9. [Log Analysis Guidance](#log-analysis-guidance)
10. [Integration and Compatibility Issues](#integration-and-compatibility-issues)
11. [Escalation and Support](#escalation-and-support)

---

## 1. Before You Start

This guide assumes you have a **licensed copy of CrossOver 26.3**, a **licensed copy of Arknights: Endfield**, and an **Apple Silicon Mac** (M‑series). All steps are designed for macOS 15 (Sequoia) or newer; the reference build was tested on macOS 27.0 and 26.5.

> **If you are new to the project**, read the [Quick Start](../README.md) first. The troubleshooting guide goes beyond the happy path and helps you diagnose failures.

---

## 2. System Requirements Checklist

| Requirement | Check |
|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4/M5 …). Intel Macs are **not** supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on 27.0 and 26.5. |
| **Rosetta 2** | Installed and active. `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build’s Wine 11.0 ABI). Licensed from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10‑core M4, longer on fewer cores. |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher into a CrossOver bottle. |
| **GPTK4** *(optional)* | Apple’s Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM). You must download it yourself from Apple; it is never bundled. |

### MacBook Air warning

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

---

## 3. Common Error Messages and Solutions

### 3.1 “CrossOver_Endfield_Patch is damaged and can’t be opened”

**Cause:** The patched bundle’s signature seal is missing or broken.

**Fix:**
- Click **Cancel** (not *Move to Trash*).
- Re‑run `./scripts/swap-into-crossover.sh`, which re‑seals it (it moves an old copy macOS won’t let it delete to the Trash).
- If you edited files inside the patched app by hand, re‑seal it manually:
  ```bash
  codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript
- **Never launch the bundle before it verifies** – a failed first launch leaves it tagged as damaged and every binary inside is killed.

### 3.2 “ACE driver error 13” / “driver error 13‑131104‑257”

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren’t loading, or the ACE kernel driver check fails.

**Fix:**
- Verify you launched the **patched** app, not the stock CrossOver.
- Verify the swap paths: the three patched modules must be present in `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, `lib/wine/x86_64-windows/ntoskrnl.exe`.
- Re‑run `./scripts/swap-into-crossover.sh` and ensure the `LC_RPATH` is added to `ntdll.so`.

### 3.3 White / blank screen (very common after a game update)

**Cause:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can’t compile the game’s DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Fix:**
- Run the game in **DirectX 11** – start it with the launcher’s **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`.
- **Vulkan also works** through the patched MoltenVK the Patcher bundles ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)).
- Do **not** try to fix this by overwriting CrossOver’s `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies – that breaks `unityplayer.dll` init (Windows error **1114**).

### 3.4 `unityplayer.dll` “missing or corrupt” (error 1114)

**Cause:** A DLL‑init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher’s working directory.

**Fix:**
- Restore CrossOver’s default `d3d11/d3d12/dxgi.dll`.
- Launch via the Gryphline launcher, not directly.

### 3.5 DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Cause:** CrossOver 26.3’s bundled DXMT 0.80 cannot retrieve textures stored through NGX’s `SetVoidPointer` as D3D resource pointers.

**Fix:**
- Use **TAAU** or **AMD FSR3** with that build.
- A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not replace DXMT with a fixed build.

### 3.6 `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry` (the `DriverInit` return‑address kernel‑bits check).

**Fix:** Already addressed by the `ace-core/0001–0014` patches. The game now launches and is playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md).

### 3.7 `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` (and ACE‑CORE services report `STOPPED`, exit code `1067`)

**Status:** **Harmless for gameplay.** `65636154` decodes to `"Tace"`; ACE‑CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 s for the event, then bug‑checks `ExitProcess()`‑ing its `winedevice` host. The user‑mode ACE process is separate and stays connected, so the game plays normally – but the kernel component is **not** actually running.

### 3.8 The Gryphline launcher opens and then immediately closes

**Cause:** The launcher’s **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI path. It’s unrelated to the ACE fixes, and **no bottle setting fixes it**.

**Workaround:** Start `Launcher.exe` through the direct `wine` command:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
Details: [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

### 3.9 Black screen on later launches

**Cause:** Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter’s workaround was to delete the game’s registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` – settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in‑game settings.

### 3.10 DXMT turns white after changing resolution, display mode, V‑Sync, or returning from focus loss

**Cause:** CrossOver 26.3’s Wine 11.0 can leave an older macOS client surface behind when Endfield recreates its Vulkan/DXGI swapchain.

**Fix:** The Wine backport in `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch` keeps and reuses that surface; rebuild and reapply the patched Wine modules to get the fix. Until then, use **Fullscreen Window** and avoid changing V‑Sync. If the setting was saved in the broken state, restore V‑Sync with:
```bash
wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f
```bash

### 3.11 Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Cause:** A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).

**Fix:** The patched MoltenVK bundled by the Patcher fixes this; with an older/stock MoltenVK, play that area in DirectX 11.

### 3.12 Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK

**Cause:** The game’s Vulkan pipeline cache is stale.

**Fix:** Quit the game, delete the cache, and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected – DirectX 11 is not.

### 3.13 `unityplayer.dll` “missing or corrupt” (error 1114)

**Cause:** A DLL‑init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher’s working directory.

**Fix:** Restore CrossOver’s default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### 3.14 The launcher never shows a window with D3DMetal, but works with DXMT

**Cause:** The patched app mixes D3DMetal 4.0b3’s framework with CrossOver’s D3DMetal 3.0 DLLs, so every DirectX 11 program crashes as `d3d11.dll` loads and then hangs.

**Fix:** The FineWine Patcher shows **Repair D3DMetal** for such a copy (Automated Setup repairs it on its own); otherwise re‑patch with the GPTK DMG mounted, or without the GPTK step. Details: [18-d3dmetal-glue-mismatch.md](project-information/18-d3dmetal-glue-mismatch.md).

### 3.15 “CrossOver.app is version X, expected 26.3”

**Cause:** The swap needs a matching Wine ABI.

**Fix:** Install CrossOver 26.3.

### 3.16 Clicking a bottle’s program (or an old `Arknights Endfield.app`) opens the *stock* CrossOver

**Cause:** CrossOver bakes the creating app’s bundle identifier into every program stub it generates, so anything created before patching stays bound to the stock app.

**Fix:** Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher’s **Automated Setup…** does this).

### 3.17 A Windows program in the *patched* CrossOver returns `11`, with only the two `msync:` lines in the error dialog

**Cause:** Those two lines are normal wineserver startup output (they appear on successful runs too), so the dialog has truncated the useful part.

**Fix:** Run the same program through the patched app’s wine from Terminal to see the real error:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash
Status `11` is what macOS reports for a process killed by `SIGSEGV`, so this is a Wine‑side crash rather than an installer error.

### 3.18 The game stopped launching after a late‑2026 update – log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.

**Fix:** Already addressed by the `ace-core/0001–0014` patches. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#4

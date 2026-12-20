# Known Issues

FineWine — Gaming Compatibility on Apple Silicon (ARM)

> [!NOTE]
> This page catalogs **known issues** for both FineWine paths: the **FineWine Patcher** (patched CrossOver for Arknights: Endfield) and the **FineWine** standalone app. It is part of the [Troubleshooting](../troubleshooting.md) section. For step-by-step setup, see [installation.md](../installation.md). For graphics tuning, see [graphics-performance.md](../graphics-performance.md).

---

## Contents

- [How to read this page](#how-to-read-this-page)
- [Status legend](#status-legend)
- [Open issues](#open-issues)
  - [Setup & deployment](#setup--deployment)
  - [Launcher & start-up](#launcher--start-up)
  - [Anti-cheat (ACE)](#anti-cheat-ace)
  - [In-game graphics](#in-game-graphics)
  - [Performance & memory](#performance--memory)
  - [FineWine standalone](#finewine-standalone)
  - [CrossOver ARM (experimental)](#crossover-arm-experimental)
- [Resolved & archived issues](#resolved--archived-issues)
- [How to report a new issue](#how-to-report-a-new-issue)
- [Related documentation](#related-documentation)

---

## How to read this page

Each entry describes a symptom that one or more users have reproduced, its current status, any available workaround, and where it is tracked. Issues are grouped by area. If you hit something not listed here, capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue.

> [!TIP]
> Before reporting, check whether the issue already exists in the [FineWine issue tracker](https://github.com/stoicswe/Endfield_FineWine/issues). Include your macOS version, Apple Silicon chip, FineWine/Patcher version, and whether you are using the standalone app or the patched CrossOver.

---

## Status legend

| Status | Meaning |
|--------|---------|
| 🔴 **Open** | Confirmed, no fix or workaround yet. |
| 🟡 **Workaround** | Confirmed; a workaround exists but no root fix. |
| 🟢 **Fixed** | Fixed in a released build; kept here for reference. |
| 🟣 **Investigating** | Under active investigation; no ETA. |
| ⚪ **By design** | Expected behavior, not a bug. |

---

## Open issues

### Setup & deployment

#### "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly), or binaries killed with exit 137

| | |
|---|---|
| **Status** | 🟡 Workaround |
| **Symptom** | macOS refuses to launch the patched app, or binaries inside it are killed immediately after launch. |
| **Cause** | The patched bundle's code-signing seal is missing or broken. This happens after editing files inside the app by hand, or if the copy carries a `com.apple.provenance` extended attribute. |
| **Workaround** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. If you edited files by hand, re-seal manually: <br> <br> ```bash <br> codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app <br> ``` <br> <br> Then verify: `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`. |
| **Details** | [troubleshooting.md → Setup & deployment](../troubleshooting.md#setup--deployment) · [05-swapping-into-crossover.md → Verified recipe](../project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2630--macos-270--m4) |

#### Program stubs reported as damaged

| | |
|---|---|
| **Status** | 🟡 Workaround |
| **Symptom** | Per-program app stubs CrossOver creates in `~/Applications/CrossOver/` (and what Spotlight/Launchpad find) are reported as damaged by macOS. |
| **Cause** | Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"). |
| **Workaround** | Start programs from the CrossOver window's **Start** button, not from the stubs. |
| **Details** | [troubleshooting.md → Program stubs reported as damaged](../troubleshooting.md#program-stubs-reported-as-damaged) |

#### GRYPHLINK isn't listed in the bottle

| | |
|---|---|
| **Status** | 🟡 Workaround |
| **Symptom** | CrossOver shows only "Uninstall GRYPHLINK" instead of the launcher entry. |
| **Cause** | The launcher's shortcuts weren't registered with CrossOver's menus (common after command-line installation). |
| **Workaround** | Re-register the menu entries: <br> <br> ```bash <br> /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install <br> ``` <br> Then reopen the bottle's page. |
| **Details** | [troubleshooting.md → GRYPHLINK isn't listed in the bottle](../troubleshooting.md#gryphlink-isnt-listed-in-the-bottle) |

---

### Launcher & start-up

#### The Gryphline launcher opens and immediately closes

| | |
|---|---|
| **Status** | 🔴 Open |
| **Symptom** | The launcher window appears for a second or two, then disappears when started with the bottle's **Start** button. |
| **Cause** | The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on CrossOver's GUI start path. This is unrelated to the ACE fixes. |
| **Workaround** | Start the launcher through `wine --cx-app` instead of the GUI **Start** button: <br> <br> ```bash <br> CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver" <br> "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \\ <br>   --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" <br> ``` |
| **Details** | [troubleshooting.md → The Gryphline launcher opens and immediately closes](../troubleshooting.md#the-gryphline-launcher-opens-and-immediately-closes) · [15-launcher-qtwebengine-crash.md](../project-information/15-launcher-qtwebengine-crash.md) |

#### The launcher opens inconsistently, then crashes and leaves Wine processes behind

| | |
|---|---|
| **Status** | 🟡 Workaround |
| **Symptom** | The launcher starts sometimes, crashes other times, and leaves `winedevice` / `.exe` processes running. |
| **Cause** | Rosetta/ACE timing path interacting with MSync, especially with D3DMetal. |
| **Workaround** | 1. Force-quit leftover Wine processes.<br>2. Re-apply the bottle with MSync off: <br> <br> ```bash <br> MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh <br> ``` <br>3. If it started after switching to DXMT, try the known-stable fallback: bottle backend D3DMetal, the game in Vulkan, and no XXMI DirectX 11 path. |
| **Details** | [troubleshooting.md → The launcher opens inconsistently](../troubleshooting.md#the-launcher-opens-inconsistently-then-crashes-and-leaves-winedevice--exe-processes-behind) |

#### The launcher never shows a window with D3DMetal, but works with DXMT (CN launcher)

| | |
|---|---|
| **Status** | 🟢 Fixed |
| **Symptom** | With D3DMetal the CN Gryphline launcher never shows a window; with DXMT it works. |
| **Cause** | The patched app mixed D3DMetal 4.0b3's framework with CrossOver's D3DMetal 3.0 DLLs, so every DirectX 11 program crashed as `d3d11.dll` loaded. |
| **Fix** | The FineWine Patcher now shows a **Repair D3DMetal** button, and Automated Setup repairs it on its own. The patcher installs matching DLLs and refuses a 4.0b3+ framework without them. |
| **Details** | [troubleshooting.md → The launcher never shows a window with D3DMetal](../troubleshooting.md#the-launcher-never-shows-a-window-with-d3dmetal-but-works-with-dxmt) · [18-d3dmetal-glue-mismatch.md](../project-information/18-d3dmetal-glue-mismatch.md) |

---

### Anti-cheat (ACE)

#### ACE "driver error 13" comes back

| | |
|---|---|
| **Status** | 🟡 Workaround |
| **Symptom** | ACE aborts with "driver error 13" after previously working. |
| **Cause** | The patched `ntdll.so` / `ntoskrnl.exe` aren't loading, or the game was launched from the stock CrossOver instead of the patched copy. |
| **Workaround** | Check the swap paths and confirm you launched `CrossOver_Endfield_Patch.app`. |
| **Details** | [troubleshooting.md → ACE "driver error 13" comes back](../troubleshooting.md#ace-driver-error-13-comes-back) |

#### Game stopped launching after a late-2026 update; log ends in `KeBugCheckEx 65636157`

| | |
|---|---|
| **Status** | 🟢 Fixed |
| **Symptom** | The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`. |
| **Fix** | The `ace-core` patches (`patches/x64/stage2-dwproton/ace-core/`) implement the missing `ntoskrnl` exports, an `lsass.exe` stub started by `wineboot`, and a `wineserver` that allows token and directory kernel objects. |
| **Details** | [troubleshooting.md → Game stopped launching after a late-2026 update](../troubleshooting.md#game-stopped-launching-after-a-late-2026-update) · [14-ace-core-regression.md](../project-information/14-ace-core-regression.md) · Issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43) |

#### Game runs, but ACE-CORE services report `STOPPED`, exit code `1067`

| | |
|---|---|
| **Status** | ⚪ By design (cosmetic) |
| **Symptom** | Log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` ("Tace") and both ACE-CORE services report `STOPPED`. |
| **Cause** | ACE-CORE arms its callbacks, a background watchdog waits 1 s, then bug-checks and exits its `winedevice` host. The user-mode ACE process stays connected, so gameplay is unaffected. |
| **Workaround** | None needed; the game plays normally. The kernel component is not actually running, but this is harmless for gameplay. |
| **Details** | [troubleshooting.md → The game runs, but the log shows KeBugCheckEx 65636154](../troubleshooting.md#the-game-runs-but-the-log-shows-err-ntoskrnl-kebugcheckex-65636154) · [14-ace-core-regression.md §13.9](../project-information/14-ace-core-regression.md#139-runtime-tace-is-a-timed-notify-routine-handshake-new-2026-10-15) |

---

### In-game graphics

#### White or blank screen (very common after a game update)

| | |
|---|---|
| **Status** | 🟡 Workaround |
| **Symptom** | The game shows a white or blank screen, often after an update. |
| **Cause** | The update reset the renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders). |
| **Workaround** | Run the game in **DirectX 11**: use the launcher's **Launch with DirectX 11** dropdown, or launch with `-force-d3d11`. Vulkan also works through the patched MoltenVK. |
| **Warning** | Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error 1114). |
| **Details** | [troubleshooting.md → White or blank screen](../troubleshooting.md#white-or-blank-screen-very-common-after-a-game-update) · [graphics-performance.md → Renderer: DirectX 11 (recommended) or Vulkan](../graphics-performance.md#renderer-directx-11-recommended-or-vulkan) |

#### DXMT turns white after changing resolution, display mode, or V-Sync

| | |
|---|---|
| **Status**
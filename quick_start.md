# Quick Start

This page gets **Arknights: Endfield** running on your Apple Silicon Mac through a custom-patched CrossOver Wine. The patches let the game's **ACE (Anti-Cheat Expert)** services run uninterrupted under macOS — this project does **not** bypass anti-cheat, it adjusts the CrossOver environment so the anti-cheat can initialize as it does on Windows.

You have two paths:

- **Option A — Patcher.app** (recommended): a GUI that does everything for you.
- **Option B — Manual build**: build the patched Wine from source and deploy it yourself.

Both end at the same place: a patched CrossOver, a game bottle, and Endfield launching in DirectX 11 mode.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. If you already installed the launcher before patching, delete the launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Before You Begin

### Requirements

| | |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (the patched Wine is x86_64): `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match this build's Wine ABI. |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) (manual build only) |
| **The game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher. |
| **Disk / time** | ~5 GB for the build tree; the build takes ~10 min on a 10-core M4, longer on fewer cores. |

> [!WARNING]
> **MacBook Air is off-limits.** Airs have no active cooling, and sustained Rosetta translation under this workload causes severe thermal throttling, stuttering, and freezes very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required. Expect ~90 °C under sustained play — this is normal for the workload.

### What you need to bring yourself

This project provides **patches, scripts, and documentation** — it does **not** bundle or redistribute CrossOver, Apple's Game Porting Toolkit, Wine, or the game. You supply your own licensed copies of each.

---

## Option A — Using the Patcher.app (Recommended)

Download the latest available release patcher from the **[releases page](https://github.com/stoicswe/Endfield_FineWine/releases)** and open it.

The patcher offers two workflows:

### Automated Setup… (whole fresh install)

This does the entire setup from the CrossOver you select on the main page:

1. **Creates the patched copy** of CrossOver.
2. **Optionally installs Apple's GPTK4 / D3DMetal 4** — it shows a link to Apple's download page (GPTK is never bundled) and detects a mounted DMG.
3. **Asks you to download the Gryphline installer.**
4. **Lets you review the bottle settings** before creating it. Defaults: Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync.
5. **Creates the bottle in the patched app** and starts the installer.

### Create Patched Copy…

If you prefer to do the bottle and game installation yourself, this produces just the patched CrossOver app (with a progress window). You then create the bottle and install the launcher manually (see [Manual Build and Installation](#option-b--manual-build-and-installation-advanced) steps 3–4).

> [!TIP]
> **GPTK4 is optional for the recommended DXMT path.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only upgrades the separate D3DMetal backend. If you want it, mount Apple's *"Evaluation environment for Windows games …"* DMG first — the patcher reads the D3DMetal payload from the copy you supply and never redistributes it.

---

## Option B — Manual Build and Installation (Advanced)

This is the auditable, script-driven path. It builds a minimal 64-bit-only Wine, swaps **only three patched modules** into a copy of CrossOver, creates the bottle, and installs the game.

### Step 1 — Clone and build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

Or run it step by step (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # apply the patch series
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> [!NOTE]
> The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine — only 3 core modules are swapped into CrossOver, which already provides everything else. The build scripts render a live terminal dashboard; set `NO_UI=1` to force plain log output. Full logs always land in `build/<step>.log`.

### Step 2 — Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

The three swapped modules are:

| Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the ACE kernel backports |

### Step 3 — Create the bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```python

> [!IMPORTANT]
> Create the bottle **with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle created in the stock CrossOver keeps opening the stock app. If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

### Step 4 — Install the Gryphline launcher

Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com), then:

- Open `CrossOver_Endfield_Patch.app` → select the **Arknights Endfield** bottle → **Install Application into Bottle**, or
- Run it directly:

```bash
"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

Keep the default install location, log in, and let the launcher download the game.

---

## Launching the Game

Once the game is installed, start it **from the Gryphline launcher** and choose **Launch with DirectX 11** from the dropdown next to the **Start** button.

```text
Open CrossOver_Endfield_Patch.app → Arknights Endfield bottle → Start
  → in the launcher, pick "Launch with DirectX 11" from the dropdown next to Start
```bash

**Why DirectX 11?** The game defaults to Vulkan/DX12. DirectX 12 does not initialize under CrossOver (`vkd3d` can't compile the game's DXIL shaders → white screen). DirectX 11 uses the mature D3DMetal/DXMT path and is the most-tested renderer. Vulkan also works through the patched MoltenVK the patcher bundles.

> [!CAUTION]
> **Do not launch `Endfield.exe` directly** (including with `scripts/launch-endfield.sh`). Direct launches are **not supported** and can stop at a black window on recent game builds. Always start through the Gryphline launcher.

### If the launcher window closes immediately

The launcher's Chromium/QtWebEngine renderer can crash on the CrossOver GUI **Start** path (this is not an ACE problem). Start the launcher through the `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Choosing a Graphics Backend

The default bottle uses **D3DMetal**, but the best-performing path for Endfield is **DXMT**. To switch, open CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Notes |
|---|---|---|
| **DXMT** | `-force-d3d11` | ⭐ **Recommended.** ~8–12 GB RAM, up to 120 FPS on an M4 Pro. Use **TAAU** or **AMD FSR3** for upscaling (DLSS is broken on CrossOver 26.3's stock DXMT 0.80). |
| **D3DMetal** | `-force-metal` | Works, but ~16 GB RAM and lower FPS than DXMT. |
| **DXVK** | `-force-d3d11` | Fallback only — shader stutter, no mod support. |

Enable **MSync**. For the full backend comparison, upscaling guidance, and the optional GPTK4 upgrade, see [Graphics & performance](graphics-performance.md).

> [!NOTE]
> **DLSS on DXMT** requires the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). CrossOver 26.3's bundled DXMT 0.80 has a bug that causes a black screen with DLSS — use **TAAU** or **AMD FSR3** on that build.

---

## Quick Performance Tips

- **Close background apps** (browsers, Discord, heavy tools) before launching — the game is **CPU and RAM bound**, not GPU bound.
- **Cap the frame rate** (60 FPS in-game) for steadier pacing on base and 8-core chips.
- **Lower Texture Quality first** if large areas hitch — textures are the main memory lever on unified memory.
- On a **16 GB Mac**, the game fits but memory is the limit; see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md).

For per-chip FPS targets, thermal behavior, and measured numbers, see [Hardware Specs & Real-World Performance](performance.md).

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged"** / binaries killed (exit 137) | The bundle's signature seal is broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh` to re-seal it. |
| **Clicking a program opens the *stock* CrossOver** | The bottle/launcher was created before patching. Delete the stubs under `~/Applications/CrossOver/…` and re-create the bottle from `CrossOver_Endfield_Patch.app`. |
| **White / blank screen** | The game reset to DirectX 12 (common after an update). Relaunch with **Launch with DirectX 11**. |
| **Launcher opens then closes immediately** | The QtWebEngine renderer crashed on the GUI path — start the launcher via the `wine --cx-app` command above. |
| **ACE "driver error 13" returns** | The patched modules aren't loading — verify the swap and that you launched the *patched* app. |

For the full list of failures and fixes, see [Troubleshooting](troubleshooting.md).

---

## Where

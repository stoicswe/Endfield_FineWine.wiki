# Quick Start

Get **Arknights: Endfield** running on your Apple Silicon Mac through a custom-patched CrossOver Wine. This page is the fastest path from zero to gameplay — for the full engineering background, see [Technical Architecture](technical.md), and for every option and edge case, see [Installation & Setup](installation.md).

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While they allow Endfield's anti-cheat to operate on macOS the way it does on Windows, **you choose to use this tool and take on the associated risks**. Running the game in an unsupported configuration may violate its Terms of Service — that risk is yours (see [LICENSE](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE)).

---

## What You're Building

Endfield was rated *"Installs, Will Not Run"* by CodeWeavers and widely considered impossible on macOS. This project makes it work by combining:

- **Two novel Rosetta 2 signal-handling fixes** (VMProtect NOP handling + privileged-instruction classification)
- **A port of the Linux `dw-proton` anti-cheat patches** (ACE kernel backports, dispatcher spoofing, QPC timing)
- **Surgical module replacement** into a copy of CrossOver — only 3–5 Wine modules are swapped
- **A graphics path** through DXMT or D3DMetal to Apple's Metal

The result: **~120 FPS on Max settings** on an M4 Pro, with ~8–12 GB RAM usage.

---

## Before You Begin

### Hardware & Software Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on 26.5 and 27.0. |
| **Rosetta 2** | Required — the patched Wine is x86_64. Install with:<br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match this build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher. |
| **Disk / time** | ~5 GB for the build tree; build takes ~10 min on a 10-core M4, longer on fewer cores. |

> [!WARNING]
> **MacBook Air is off-limits.** No active cooling means sustained Rosetta translation causes severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

### Recommended (Optional) Upgrades

- **Apple GPTK4 / D3DMetal 4** — optional but improves the separate D3DMetal backend. **Not required for DXMT.** See [Graphics & Performance](graphics-performance.md#installing-gptk4-optional).
- **16 GB+ RAM** — the game fits on 16 GB but is memory-limited. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md).

---

## Path A: The Patcher App (Recommended)

The **FineWine Patcher.app** is the fastest route. It handles the patched CrossOver copy, optional GPTK4 installation, bottle creation, and launcher setup — all from a GUI.

### Step 1: Download the Patcher

Get the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Step 2: Run Automated Setup

Open the patcher and click **Automated Setup…**. This single flow:

1. **Creates the patched CrossOver copy** from the CrossOver you select on the main page.
2. **Optionally installs Apple's GPTK4 / D3DMetal 4** — with a link to Apple's download page. It is **never bundled**; the patcher only reads a DMG you supply.
3. **Asks you to download the Gryphline installer** from [endfield.gryphline.com](https://endfield.gryphline.com).
4. **Lets you review bottle settings** — Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default.
5. **Creates the bottle in the patched app** and starts the installer.

> [!IMPORTANT]
> **Order matters on fresh installs.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it — a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Step 3: Install the Game

Follow the Gryphline installer's prompts. Keep the default install location. Log in and let the launcher download the game.

### Step 4: Launch

From the Gryphline launcher, choose **Launch with DirectX 11** from the dropdown next to the Start button.

> [!TIP]
> The plain **Start** button uses the game's default renderer (DirectX 12), which does **not** work under CrossOver 26.3 — you'll get a white screen. Always use **Launch with DirectX 11**.

---

## Path B: Manual Build & Installation

If you prefer to build from source (or want to audit every step), follow this path.

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```python

### Step 2: Build the Patched Wine

```bash
./scripts/build-wine.sh all
```python

This runs the full pipeline: **deps → fetch → patch → configure → build**. It takes ~10 minutes on a 10-core M4, longer on fewer cores.

Or run each stage individually:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```python

> [!NOTE]
> The build scripts render a live dashboard in the terminal (step checklist, progress bars, scrolling log tail). Full logs land in `build/*.log`. Piped output / CI gets the plain log — set `NO_UI=1` to force it.

### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

If you have GPTK4 mounted, point the script at it:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the **"Arknights Endfield"** bottle: Windows 11 64-bit, D3DMetal + DLSS + MSync.

### Step 5: Install the Gryphline Launcher

Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com), then install it into the bottle:

- **GUI:** Open `CrossOver_Endfield_Patch.app` → **Arknights Endfield** → *Install Application into Bottle*.
- **CLI:**

  ```bash
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle "Arknights Endfield" --wait-children \
    ~/Downloads/GRYPHLINK_<version>.exe
```python

Keep the default install location, log in, and let the launcher download the game.

### Step 6: Launch the Game

Open the patched CrossOver app, go to the **Arknights Endfield** bottle, click **Start**, and choose **Launch with DirectX 11** from the dropdown.

> [!IMPORTANT]
> **Do not launch `Endfield.exe` directly.** Starting the game without the Gryphline launcher is not a supported way to use FineWine — on recent game builds it can stop at a black window. `scripts/launch-endfield.sh` remains available for reference only.

---

## Verifying Your Setup

After launching, confirm the game is running through the patched stack:

1. **The game reaches the login screen.** If it does, ACE passed and rendering works.
2. **Check the graphics backend.** In the CrossOver log (or with `--debugmsg +process`), you should see:
```sql
   set_graphics_backend using d3dmetal as the graphics backend
```sql
   or `using dxmt` if you selected DXMT.
3. **Confirm the patched modules are in place.** The patched app should contain:
  - `lib/wine/x86_64-unix/ntdll.so` — Rosetta fixes + QPC timing
  - `lib/wine/x86_64-windows/kernel32.dll` — dispatcher spoof
  - `lib/wine/x86_64-windows/ntoskrnl.exe` — ACE kernel backports
  - `lib/wine/x86_64-windows/lsass.exe` — required by ACE-CORE
  - `bin/wineserver` — kernel object support

---

## Quick Troubleshooting

| Symptom | Fix |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 — the swap needs a matching Wine ABI. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`. The bundle's signature seal is broken. |
| **White / blank screen after a game update** | The game reset its renderer to DirectX 12. Relaunch with **Launch with DirectX 11**. |
| **Clicking a bottle's program opens the *stock* CrossOver** | The launcher was created before patching. Delete stubs under `~/Applications/CrossOver/…` and re-create the bottle from `CrossOver_Endfield_Patch.app`. |
| **ACE "driver error 13"** | The patched `ntdll.so` / `ntoskrnl.exe` aren't loading. Verify the swap paths and that you launched the *patched* app. |
| **Launcher opens then immediately closes** | The launcher's Chromium renderer crashes on the GUI path. Start it via `wine --cx-app` instead — see [Troubleshooting](troubleshooting.md#setup--deployment). |
| **DXMT: enabling DLSS turns the scene black** | CrossOver 26.3's bundled DXMT 0.80 has an NGX bug. Use **TAAU** or **AMD FSR3** instead. See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds). |
| **Freeze with sound still playing (16 GB Mac)** | Memory-pressure freeze. Force-quit `Endfield.exe`, free memory, relaunch. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md#the-memory-pressure-freeze). |

For the full list, see [Troubleshooting](troubleshooting.md).

---

## Performance at a Glance

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | ~60 FPS |
| M3 (base, 8-core) | Custom, cap 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ Not recommended | — |

> [!TIP]
> **Close background apps before launching.** Unified memory means the game's 5–6 GB GPU allocations compete with everything else. Browsers, Discord, and Creative Cloud are the biggest offenders.

For the full breakdown — per-chip targets, thermal behaviour, swap pressure, and optimisation tips — see [Performance](performance.md).

---

## What's Next

Now that the game runs, explore these guides:

- **[Installation & Setup](installation.md)** — full requirements, manual deployment, bottle/Gryphline setup, launch options, debug logging.
- **[Graphics & Performance](graphics-performance.md)** — backend selection (D3DMetal / DXMT / DXVK), the optional GPTK4 upgrade, Vulkan renderer notes.
- **[Performance](performance.md)** — per-chip FPS targets, thermal behaviour, bottleneck analysis.
- **[Troubleshooting](troubleshooting.md)** — every common failure and its fix.
- **[Technical Architecture](technical.md)** — the two Rosetta fixes, the ACE port, the module swap, and the graphics pipeline.
- **[NotProton Integration](notproton.md)** — run Endfield through Steam using NotProton.
- **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** — measured behaviour and settings for memory-constrained machines.

---

## Credits & License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE).
- **Patches (`patches/`):** modifications to Wine, so they remain **LGPL-2.1-or-later**. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**).

**Credits:** [dw-proton / Dawn Winery](https://dawn.wine/) · [CodeWeavers CrossOver](https://www.codeweavers.com/crossover) · [Wine](https://www.winehq.org/) · [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/) · [Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK) · WineHQ Bug 45083 reporters.

Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

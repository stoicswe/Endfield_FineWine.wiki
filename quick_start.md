# Quick Start

Get **Arknights: Endfield** running on your Apple Silicon Mac with the FineWine-patched CrossOver Wine. This guide covers both the automated (recommended) and manual setup methods.

---

## Overview

Endfield_FineWine provides patches to CrossOver's Wine that allow Arknights: Endfield to run on macOS. The project uses a custom-patched CrossOver Wine with compatibility edits to handle the game's ACE anti-cheat and rendering requirements.

> **What you need:** A licensed copy of CrossOver, a licensed copy of Arknights: Endfield, and an Apple Silicon Mac (M-series).

---

## Method 1: Using the Patcher App (Recommended)

The easiest way to get started is with the FineWine Patcher application.

### Step 1: Download the Patcher

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Step 2: Run Automated Setup

Open the Patcher.app and select **Automated Setup…**. This will:

1. Create a patched copy of CrossOver from your installed version
2. Optionally install Apple's GPTK4 / D3DMetal 4 (with a link to Apple's download page)
3. Let you download the Gryphline installer
4. Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
5. Create the bottle in the patched app
6. Start the installer

### Step 3: Install the Game

Once the bottle is created:
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
- Keep the default install location
- Log in and let the launcher download the game

### Step 4: Run the Game

Start the game from the Gryphline launcher with **Launch with DirectX 11**.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Method 2: Manual Build and Installation

For users who prefer full control over the process.

### Prerequisites

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Step 1: Clone and Build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build: deps -> fetch source -> patch -> configure -> build

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source, git-init it
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Step 3: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the "Arknights Endfield" bottle with Windows 11 64-bit, D3DMetal + DLSS + MSync settings.

### Step 4: Install the Game

Then install the Gryphline launcher into the bottle via CrossOver's GUI.

### Step 5: Run the Game

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

Set bottle backend to DXMT (`CX_GRAPHICS_BACKEND=dxmt`) in the launcher: dropdown next to Start → "Launch with DirectX 11" or add `-force-d3d11` flag.

---

## Launch Options Summary

| Setting | Value | Notes |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended for best performance |
| **Launch Flag** | `-force-d3d11` | Required for DX11 rendering |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) | Highly recommended for performance |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix | See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds) |

---

## Troubleshooting Quick Reference

| Issue | Solution |
|---|---|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| **ACE "driver error 13"** | Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading; launch the *patched* app |
| **Launcher opens stock CrossOver** | Delete `~/Applications/CrossOver/…` launchers and re-create from patched app |
| **White/blank screen after update** | Game reset to DirectX 12; run with **Launch with DirectX 11** or `-force-d3d11` |
| **DXMT: DLSS turns scene black** | Use **TAAU** or **AMD FSR3** with CrossOver 26.3's bundled DXMT 0.80 |
| **Gryphline launcher closes immediately** | Start via `wine` command instead of GUI Start button |

See [docs/troubleshooting.md](docs/troubleshooting.md) for the full troubleshooting guide.

---

## Next Steps

- **[Installation & setup](docs/installation.md)** — Full requirements, detailed build steps, and deployment guide
- **[Graphics & performance](docs/graphics-performance.md)** — Backend selection, GPTK4 upgrade, and optimization tips
- **[Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md)** — Memory-constrained setups
- **[Technical Architecture](docs/technical.md)** — Deep dive into how the patches work
- **[Troubleshooting](docs/troubleshooting.md)** — Common failures and fixes

---

> **⚠️ These patches for Crossover are provided as-is.** While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on windows, it is your choice to use this tool and you therefore take on the risks associated with that.

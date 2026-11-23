# Endfield_FineWine — Installation Documentation

This guide covers installing and setting up **Endfield_FineWine**, the project that runs **Arknights: Endfield** on Apple Silicon Macs via a custom-patched CrossOver Wine build.

> The repository currently ships **two projects** that share this goal:
> - **FineWine (standalone)** — a menu bar app with its own Wine runtime. No CrossOver or Rosetta 2 required.
> - **FineWine Patcher** — an app that patches a copy of your licensed CrossOver so the game's protection and ACE anti-cheat run on macOS.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher App (Recommended)](#method-1-finewine-patcher-app-recommended)
  - [Method 2: Build from Source and Deploy Manually](#method-2-build-from-source-and-deploy-manually)
  - [Method 3: FineWine Standalone App](#method-3-finewine-standalone-app)
4. [Step-by-Step: Patched CrossOver Installation](#step-by-step-patched-crossover-installation)
5. [Dependency Installation](#dependency-installation)
6. [Verification Steps](#verification-steps)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## Overview

**Endfield_FineWine** runs **Arknights: Endfield** and other Windows games on an Apple Silicon Mac by building a custom Wine runtime, swapping selected modules into a copy of **CrossOver**, and configuring the game's Wine prefix.

The installation happens in four stages:

1. **Build the patched Wine** — compile a custom Wine 64-bit build with the compatibility patches.
2. **Deploy into CrossOver** — swap the patched modules into a copy of CrossOver and re-seal the bundle.
3. **Create the bottle and install the game** — create a `Arknights Endfield` Wine prefix and install the Gryphline launcher into it.
4. **Run the game** — launch via the Gryphline launcher with the DirectX 11 graphics path.

---

## System Requirements

### Minimum / Recommended Requirements

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Apple Silicon (M-series) |
| **macOS** | 26 or newer | 15 or newer |
| **Rosetta 2** | No (x64 runs through FEX) | Yes (for the x64 variant) |
| **CrossOver** | Not needed | **26.3** (or the ARM preview), licensed |
| **Wine build** | Built from this repository | Built from this repository |
| **State** | Beta | The established way to play Endfield |
| **Disk space** | — | ~5 GB for the build tree |
| **Build time** | — | ~20–60 min |

### Full Requirements for the Patched CrossOver Route (Method 1 & 2)

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. | M1/M2/M3/M4 tested; 16 GB RAM minimum for comfortable play |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and macOS 26.5 | |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | The swapped modules must match the build's Wine 11.0 ABI. Licensed install from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Required | `xcode-select --install` |
| **Homebrew** | Required | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher into a CrossOver bottle |
| **Disk / time** | ~5 GB for the build tree; build takes ~20–60 min | |
| **GPTK4** | Highly recommended | Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM) |

### Hardware Performance Notes

- **Tested on:** Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** with **DXMT + `-force-d3d11`**, about 8–12 GB of RAM.
- **Base M1–M4 with 16 GB** reaches about 45–60 FPS on Medium/Low.
- **MacBook Air is not recommended** (no active cooling).

---

## Installation Methods

### Method 1: FineWine Patcher App (Recommended)

The **FineWine Patcher** is a GUI app that automates the entire process of turning a copy of CrossOver 26.3 into a patched build.

#### Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself, asks for the Gryphline installer, creates the bottle in the patched app and starts the installer. **Create Patched Copy…** does only the first of these.
4. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**.

#### Steps

1. **Install CrossOver 26.3** (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. **Download the FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. **Run Automated Setup…** — it will:
  - Create the patched copy (`/Applications/CrossOver_Endfield_Patch.app`)
  - Optionally install Apple's GPTK4 / D3DMetal 4 from a DMG you supply
  - Ask for the Gryphline installer
  - Create the bottle in the patched app and start the installer
4. **Launch the game** from the Gryphline launcher in the patched app with **Launch with DirectX 11**.

---

### Method 2: Build from Source and Deploy Manually

Use this method if you prefer to build and deploy from the shell, without the GUI app.

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```bash

#### Build Steps

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

#### Deploy Steps

```bash
./scripts/swap-into-crossover.sh
```bash

#### Create Bottle and Install Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it:
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*, or:
  ```bash
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

#### Run the Game

Start the game from the Gryphline launcher, which also installs and updates it. Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11**.

---

### Method 3: FineWine Standalone App

The standalone FineWine app manages Wine prefixes, runs programs installed in them, and makes a Mac app for each one.

- Its Wine runtime is built from this repository: native ARM64 Wine, FEX for x64 and 32-bit programs, DXMT for Direct3D 10/11 on Metal, and MoltenVK for Vulkan and Direct3D 12.

Quick start:

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip it and move `FineWine.app` to `/Applications`.
2. Open it. FineWine lives in the menu bar; its manager window opens from there.
3. Choose **New Prefix**, pick a profile (Standard, or Arknights: Endfield) and give it a name.
4. Right-click the prefix, choose **Run Installer…** and select the game's Windows installer.
5. Start a program from the list or from the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad and the Dock.

Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a copy of it.

---

## Step-by-Step: Patched CrossOver Installation

This is the primary, fully-documented installation path.

### 1. Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

./scripts/build-wine.sh all
```bash

Notes:

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** —

# Endfield_FineWine Installation Guide

**Arknights: Endfield on Apple Silicon macOS via a custom‑patched CrossOver Wine**

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)
3. [Dependency Installation](#dependency-installation)
4. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (GUI, Recommended)](#method-1-fine-wine-patcherapp-gui-recommended)
  - [Method 2: Scripted Manual Build & Deploy](#method-2-scripted-manual-build--deploy)
  - [Method 3: Step‑by‑Step Build from Source (Advanced)](#method-3-step-by-step-build-from-source-advanced)
5. [Verification Steps](#verification-steps)
6. [Troubleshooting Common Issues](#troubleshooting-common-issues)
7. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides the **patches, scripts and tooling** needed to run *Arknights: Endfield* on an Apple Silicon Mac through a **custom‑patched CrossOver Wine**.  
It does **not** bundle CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself – you must supply your own licensed copies.

> **What you are installing:** a set of Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) that fix Rosetta 2 signal handling, port the dw‑proton anti‑cheat work, and adjust graphics initialisation. These are swapped into a copy of **CrossOver 26.3**.

---

## System Requirements & Prerequisites

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series). **Intel Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree; build time ~10 min on a 10‑core M4, longer on fewer cores. |
| **The game** | A licensed copy of *Arknights: Endfield*, installed via the Gryphline launcher into a CrossOver bottle. |
| **GPTK4** *(optional)* | Apple’s Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM) – see [graphics‑performance.md](docs/graphics-performance.md). |

---

## Dependency Installation

Before building or running the patcher, ensure the following system dependencies are in place.

### 1. Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Homebrew (if not already installed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 4. Homebrew packages needed for the build

```bash

# Update Homebrew first

brew update

# Core build tools

brew install bison mingw-w64 meson pkg-config flex

# The build script also needs these (installed automatically by build-wine.sh if missing)

# brew install molten-vk

```html

> **Note:** `bison` must be version ≥3.0 and ahead of macOS’s system bison (2.3). Verify with `which bison` – it must **not** be `/usr/bin/bison`.

### 5. CrossOver 26.3

Download and install the licensed version from <https://www.codeweavers.com/crossover>.  
The patched modules must match the Wine 11.0 ABI shipped with CrossOver 26.3.

---

## Installation Methods

> **Important:** Endfield_FineWine is **not** a Python package. There are **no pip/conda installers**.  
> The project is delivered as source code (patches + shell scripts) and pre‑built binary artifacts (the patcher app). Choose the method that fits your workflow.

---

### Method 1: FineWine Patcher.app (GUI, Recommended)

The easiest path for most users. The patcher automates the entire build, swap, and bottle creation process.

1. **Download the latest release**  
   Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and download the latest `FineWine_Patcher.app.zip` (or a nightly).

2. **(Optional) Prepare GPTK4**  
   If you want to use Apple’s Game Porting Toolkit 4 for better performance:
  - Download the *“Evaluation environment for Windows games 4.x”* DMG from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/).
  - Mount the DMG.
  - The patcher will automatically read the D3DMetal libraries from the mounted volume when you enable the optional GPTK4 step.

3. **Run the patcher**  
   ```bash

# If downloaded from GitHub, the app may be quarantined. Allow it in System Preferences.

   open FineWine_Patcher.app
```bash
   The patcher will:
  - Detect your installed CrossOver 26.3.
  - Build the patched Wine modules (or use pre‑built ones).
  - Swap the three patched modules into a copy of CrossOver, creating `/Applications/CrossOver_Endfield_Patch.app`.
  - Optionally install GPTK4’s D3DMetal.
  - Create a double‑clickable `Arknights Endfield.app` launcher.
  - Create the `Arknights Endfield` bottle with the recommended graphics settings (DXMT, MSync, etc.).

4. **Install the game**  
  - Double‑click `Arknights Endfield.app` to open the Gryphline launcher.
  - Log in and let the launcher download/install the game.

5. **Launch**  
   Use the same `Arknights Endfield.app` to start the game, or use `scripts/launch-endfield.sh` for a direct launch with `-force-d3d11`.

> **What the release also contains:**  
> `Arknights.Endfield.app.zip` – a double‑clickable launcher alias you can drop next to the patched app.

---

### Method 2: Scripted Manual Build & Deploy

If you prefer shell scripts and want to see every step, use the provided automation scripts.

#### 2.1 Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```python

#### 2.2 Build the patched Wine

```bash
./scripts/build-wine.sh all
```python
This single command runs the full pipeline: installs dependencies, fetches the CrossOver 26.3 Wine source, applies all 24 patches, configures a 64‑bit‑only build, and compiles it.

> **Or run step‑by‑step:**
> ```bash
> ./scripts/build-wine.sh deps       # Homebrew packages
> ./scripts/build-wine.sh fetch      # download Wine source
> ./scripts/build-wine.sh apply      # git apply all patches
> ./scripts/build-wine.sh configure  # configure 64-bit-only build
> ./scripts/build-wine.sh build      # make -j
> ```

#### 2.3 Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
- Copies `/Applications/CrossOver.app` to a staging folder.
- Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
- Adds the required `LC_RPATH` to `ntdll.so` so D3DMetal loads correctly.
- Optionally replaces D3DMetal with GPTK4 if `GPTK_DIR` points at the GPTK DMG’s `redist/lib/external`.
- Re‑seals the bundle with an ad‑hoc signature and verifies it.
- Moves the patched app to `/Applications/CrossOver_Endfield_Patch.app`.
- Creates the `Arknights Endfield.app` launcher.

#### 2.4 Create the game bottle

```bash
./scripts/create-bottle.sh
```bash
This creates a Windows 11 64‑bit bottle named `Arknights Endfield` with the recommended settings:
- Graphics backend: `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`)
- DLSS (MetalFX) enabled (`DXMT_ENABLE_NVEXT=1`)
- MSync enabled (`WINEMSYNC=1`)

#### 2.5 Install the game

Use the patched CrossOver GUI:
- Open `/Applications/CrossOver_Endfield_Patch.app`.
- Select the `Arknights Endfield` bottle.
- Choose **Install Application into Bottle**.
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com) and run it.
- Log in and let the launcher download the game.

#### 2.6 Run the game

```bash

# Double-click the generated launcher

open /Applications/CrossOver_Endfield_Patch.app/Contents/Resources/Arknights Endfield.app

# Or start directly (once installed) with the launch script

./scripts/launch-endfield.sh
```text

---

### Method 3: Step‑by‑Step Build from Source (Advanced)

For developers who want to inspect or modify the patches.

#### 3.1 Clone and enter the repo

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 3.2 Install dependencies

```bash
./scripts/build-wine.sh deps
```bash

#### 3.3 Fetch the Wine source

```bash
./scripts/build-wine.sh fetch
```bash
This downloads the CrossOver 26.3 Wine source (~142 MB) and initialises a git repository in `build/wine-src`.

#### 3.4 Apply the patches

```bash
./scripts/build-wine.sh apply
```bash
Applies all 24 patches from `patches/`:
- `stage1-macos/` – the two Rosetta 2 signal fixes.
- `stage2-dwproton/` – the dw‑proton anti‑cheat ports (int3 spoof, ntoskrnl backports, QPC timing).
- `stage2-dwproton/ace-core/` – the ACE‑CORE driver fixes.

#### 3.5 Configure the build

```bash
./scripts/build-wine.sh configure
```bash
Configures a **64‑bit‑only** Wine under `arch -x86_64` (Rosetta host). No `win32on64` or custom clang is needed because Endfield is 64‑bit only.

#### 3.6 Build

```bash
./scripts/build-wine.sh build
```bash
Compiles the Wine modules. On a 10‑core M4 this takes ~10 minutes; on the CI runner it can take 1.5–2.5 hours.

#### 3.7 Swap into CrossOver (manual)

Follow the manual steps in `docs/installation.md §3` or simply run:
```bash
./scripts/swap-into-crossover.sh
```bash

#### 3.8 Create bottle and install game

Same as Method 2, steps 2.4 and 2.5.

---

## Verification Steps

After installation, verify that the patched CrossOver works correctly.

### 1. Check the patched app exists

```bash
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine
```bash

### 2. Verify Wine version

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash
Should output something like `wine-11.0`.

### 3. Check that the patched modules are in place

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
file "$CXR/lib/wine/x86_64-unix/ntdll.so"
file "$CXR/lib/wine/x86_64-windows/kernel32.dll"
file "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash
All should be `Mach-O 64-bit x86_64` (for `ntdll.so`) or `PE32+ executable` (for the DLLs).

###

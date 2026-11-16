# Endfield_FineWine — Installation Documentation

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched **CrossOver Wine**. It provides compatibility patches for the game's VMProtect/TenProtect protector and ACE anti-cheat, plus scripts and documentation to build and deploy them.

> ⚠️ **Important:** This project provides patches and scripts only. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit (GPTK), or the game itself. You must bring your own licensed copies of CrossOver and Arknights: Endfield.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)
3. [Installation Methods](#installation-methods)
4. [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
5. [Method 2: Manual Build & Scripts (Advanced)](#method-2-manual-build--scripts-advanced)
6. [Method 3: NotProton + Steam Integration (Optional)](#method-3-notproton--steam-integration-optional)
7. [Dependency Installation Details](#dependency-installation-details)
8. [Verification Steps](#verification-steps)
9. [Platform-Specific Notes](#platform-specific-notes)
10. [Troubleshooting](#troubleshooting)
11. [Related Documentation & Links](#related-documentation--links)
12. [License & Ethics](#license--ethics)

---

## Overview

Endfield_FineWine is a set of **patches to CrossOver's Wine** (LGPL) plus **scripts and documentation** to build and deploy them. It allows Arknights: Endfield — previously rated *"Installs, Will Not Run"* by CodeWeavers — to run on Apple Silicon macOS.

### What this is

- Patches to CrossOver's Wine to fix Rosetta 2 signal handling, port dw-proton anti-cheat compatibility, and enable D3DMetal/DXMT graphics translation.
- Scripts to build patched Wine, swap modules into CrossOver, create game bottles, and launch the game.
- A GUI **FineWine Patcher.app** for non-developer installation.

### What this is NOT

- Not a pip, conda, or npm package.
- Not a standalone game installer.
- Not compatible with Intel Macs.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## System Requirements & Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | M1, M2, M3, M4, etc. **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required | Install via `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover). Must match the patched Wine ABI. |
| **Xcode Command Line Tools** | Installed | Run `xcode-select --install`. |
| **Homebrew** | Installed | From [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`). |
| **Disk space** | ~5 GB | For the build tree. |
| **Build time** | ~10–60 min | ~10 min on a 10-core M4; longer on fewer cores. |
| **The game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher into a CrossOver bottle. |
| **GPTK4** | Optional, highly recommended | Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM). Download from Apple yourself; it is never bundled. |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Installation Methods

| Method | Best For | Difficulty |
|--------|----------|------------|
| **FineWine Patcher.app** | Most users; GUI-driven setup | Easy |
| **Manual Build & Scripts** | Developers, auditors, custom paths | Advanced |
| **NotProton + Steam** | Steam library integration | Intermediate |

Choose one method. You do not need to perform all three.

---

## Method 1: FineWine Patcher.app (Recommended)

The **FineWine Patcher.app** provides a graphical interface for creating a patched CrossOver copy and setting up the game bottle.

### Step 1: Download the Patcher

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the latest available release patcher (`FineWine Patcher.app`).
3. Move it to `/Applications` or your preferred location.

### Step 2: Install Prerequisites

If you haven't already, install the required system dependencies:

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```javascript

### Step 3: Create the Patched CrossOver Copy

1. Open **FineWine Patcher.app**.
2. Select your installed **CrossOver.app** (must be version 26.3).
3. Click **Create Patched Copy…** to produce `/Applications/CrossOver_Endfield_Patch.app`.
  - This shows a progress window while the patcher builds and deploys the patched Wine modules.
4. (Optional) Mount Apple's *"Evaluation environment for Windows games …"* DMG (GPTK4) and let the patcher install D3DMetal 4 into the patched copy. The patcher reads the DMG you supply; it never bundles or redistributes GPTK.

### Step 4: Automated Setup (Fresh Install)

1. In the Patcher app, click **Automated Setup…**.
2. The patcher will:
  - Create the patched CrossOver copy (if not already done).
  - Optionally install Apple's GPTK4 / D3DMetal 4 (requires mounted DMG).
  - Ask you to download the **Gryphline installer** from [endfield.gryphline.com](https://endfield.gryphline.com).
  - Let you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default).
  - Create the **"Arknights Endfield"** bottle in the patched app and start the installer.

### Step 5: Run the Game

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver app).
2. Open the **Gryphline launcher** from the bottle page (**Start**).
3. From the dropdown next to Start, choose **Launch with DirectX 11**.
  - This passes `-force-d3d11` to the game.
4. The game should launch to the login screen.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the stock CrossOver. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Method 2: Manual Build & Scripts (Advanced)

Use this method if you prefer the command line, need to audit the build, or want to customize the deployment.

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Install Build Dependencies

```bash

# Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Xcode CLT

xcode-select --install

# Homebrew packages

brew install bison mingw-w64 meson pkg-config
```bash

### Step 3: Build the Patched Wine

```bash

# One-shot build: deps -> fetch -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine under arch -x86_64
./scripts/build-wine.sh build      # Compile with make -j
```bash

Build logs are written to `build/<step>.log`. A live terminal dashboard is shown unless `NO_UI=1` is set.

### Step 4: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` to a staging folder.
- Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
- Optionally installs GPTK4 D3DMetal if `GPTK_DIR` points to a mounted DMG's `redist/lib/external`.
- Re-seals the bundle with an ad-hoc signature and verifies it.
- Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

To install GPTK4 during deployment:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Step 5: Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh
```bash

This creates the **"Arknights Endfield"** bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*, or:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
3. Log in to the launcher and let it download the game.

### Step 6: Run the Game

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

Then from the Gryphline launcher, choose **Launch with DirectX 11**.

#### Direct Launch (Unsupported Reference Only)

```bash
./scripts/launch-endfield.sh
```bash

> **Not supported:** Starting `Endfield.exe` directly without the Gryphline launcher is not supported and can stop at a black window on recent game builds.

---

## Method 3: NotProton + Steam Integration (Optional)

If you own Arknights: Endfield on Steam and use [NotProton](https://github.com/NotProtonNot/NotProton), you can register FineWine as a Steam compatibility tool.

### Prerequisites

- Patched CrossOver built via Method 1 or 2.
- Steam for macOS installed.
- NotProton installed.

### Register FineWine in NotProton

```bash
./scripts/notproton-register.sh
```bash

The script will:
1. Locate your patched CrossOver app.
2. Verify anti-cheat modules are present.
3. Stage the runner into NotProton's directory.
4. Create the Steam compatibility tool entry.
5. Configure optimal defaults for Endfield.

Custom options:

```bash

# Point to a specific patched CrossOver app

./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app

# Custom Steam display name

./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"

# View all options

./scripts/notproton-register.sh --help
```yaml

### Configure Steam

1. Quit Steam completely (`⌘Q`) and relaunch.
2. In your Steam Library, right-click **Arknights: Endfield** → **Properties…** → **Compatibility**.
3. Check **"Force the use of a specific Steam Play compatibility tool"**.
4. Select **CrossOver 26.3 - Endfield FineWine - Rosetta**.
5. Under **Launch Options**, enter:
```bash
   -force-d3d11
```bash
6. Click **Play**.

To remove the integration later:

```bash
./scripts/notproton-register.sh --unregister
```bash

---

## Dependency Installation Details

### Rosetta 2

Required because the patched Wine is x86_64 and runs under Rosetta 2 translation on Apple Silicon.

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify installation:

```bash
pgrep oahd  # Rosetta daemon should be running
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```bash

### CrossOver 26.3

1. Purchase and download CrossOver from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Install

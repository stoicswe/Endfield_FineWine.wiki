# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine is a set of compatibility patches that enable **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary Wine modifications to bypass the game's anti-cheat (ACE) and rendering barriers.

> **Important:** This project does **NOT** bundle CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself. You must provide your own licensed copies of each.

---

## Table of Contents

- [System Requirements](#system-requirements)
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
  - [Method 1: Using the FineWine Patcher.app (Recommended)](#method-1-using-the-finewine-patcherapp-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
- [Dependency Installation](#dependency-installation)
- [Platform-Specific Instructions](#platform-specific-instructions)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## System Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, M4 Pro, M4 Max, etc.). **Intel Macs are not supported** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5 |
| **CrossOver** | **26.3** specifically (licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover)) |
| **Rosetta 2** | Required (comes pre-installed on Apple Silicon Macs; verify with `softwareupdate --install-rosetta --agree-to-license`) |
| **Xcode Command Line Tools** | Required for building from source |
| **Homebrew** | Required for build dependencies |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~20-60 minutes on a 10-core M4; longer on fewer cores |
| **Game** | Licensed copy of Arknights: Endfield from [Gryphline](https://endfield.gryphline.com) |

> ⚠️ **MacBook Air is NOT recommended** — it lacks active cooling and will thermal-throttle severely under the sustained CPU load of Rosetta 2 translation.

---

## Prerequisites

### 1. Install Rosetta 2 (if not already present)

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Install Homebrew

Follow the instructions at [brew.sh](https://brew.sh):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 4. Verify CrossOver Version

Ensure you have CrossOver 26.3 installed:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

---

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The easiest way to get started is using the pre-built patcher application.

#### Step 1: Download the Patcher

Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and download the latest release of **FineWine Patcher.app**.

#### Step 2: Optional - Mount GPTK4 DMG (Recommended for best performance)

1. Download Apple's Game Porting Toolkit 4 from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the "Evaluation environment for Windows games …" DMG
3. The patcher will automatically detect and install GPTK4/D3DMetal if the DMG is mounted

#### Step 3: Run the Patcher

1. Open **FineWine Patcher.app**
2. Follow the on-screen instructions to:
  - Create a patched copy of CrossOver
  - Install the necessary Wine modules
  - Optionally install GPTK4
3. The patcher will create:
  - `/Applications/CrossOver_Endfield_Patch.app` — the patched CrossOver
  - `/Applications/Arknights Endfield.app` — a double-clickable launcher alias

#### Step 4: Create the Game Bottle

1. Open the patched CrossOver app
2. Create a new **Windows 11 64-bit** bottle named `Arknights Endfield`
3. Set Graphics to **D3DMetal** or **DXMT**
4. Enable **DLSS (MetalFX)** and **MSync**

#### Step 5: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver, right-click the bottle → **Install Application**
3. Install the launcher and log in
4. Let the launcher download the game files

#### Step 6: Run the Game

Double-click **`Arknights Endfield.app`** to launch the game through the Gryphline launcher.

> **Note:** The launcher's Chromium renderer crashes when started via CrossOver's GUI Start button, but works fine through the direct wine path used by the alias.

---

### Method 2: Manual Build and Installation

For developers and users who prefer full control over the build process.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2: Build Dependencies

Install required Homebrew packages:

```bash
./scripts/build-wine.sh deps
```bash

This installs: `bison`, `mingw-w64`, `meson`, `pkg-config`, and other build tools.

#### Step 3: Build the Patched Wine

Build the complete patched Wine (fetch → apply patches → configure → build):

```bash
./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure the build
./scripts/build-wine.sh build      # Compile
```bash

#### Step 4: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in the patched Wine modules
3. Re-seals the bundle with ad-hoc signature
4. Moves it to `/Applications/CrossOver_Endfield_Patch.app`
5. Creates the `Arknights Endfield.app` launcher

#### Step 5: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS enabled
- MSync enabled

#### Step 6: Install the Game

1. Open the patched CrossOver app
2. Install the Gryphline launcher into the bottle
3. Log in and download the game

#### Step 7: Run the Game

```bash
./scripts/launch-endfield.sh
```bash

Or manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## Dependency Installation

### Build Dependencies

| Package | Purpose |
|---|---|
| `bison` (≥3.0) | Parser generator required by Wine build |
| `mingw-w64` | Cross-compilation tools for Windows PE binaries |
| `meson` | Build system (for MoltenVK, DXMT) |
| `pkg-config` | Library detection |
| `flex` | Lexer generator |
| `git` | Version control |

### Runtime Dependencies

| Component | Provided By |
|---|---|
| Wine 11.0 | CrossOver 26.3 (bundled) |
| D3DMetal / GPTK4 | Apple's Game Porting Toolkit (optional, manual) |
| MoltenVK | CrossOver 26.3 (bundled) or patched version from this repo |
| DXMT | CrossOver 26.3 (bundled) |
| Fonts, TLS, Audio | CrossOver 26.3 (bundled) |

---

## Platform-Specific Instructions

### macOS (All Apple Silicon Macs)

The instructions above apply to all Apple Silicon Macs. See [performance.md](docs/performance.md) for chip-specific performance expectations.

#### macOS 27 (Beta)

GPTK4 is available and recommended. Follow the [GPTK4 installation guide](docs/graphics-performance.md#installing-gptk4-optional).

#### macOS 26

CrossOver's bundled D3DMetal 3.0 is the matched version. GPTK4 may not be compatible.

#### 16 GB RAM Macs

See [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) for memory-constrained configurations.

### Linux / Windows

This project is **macOS-only**. For Linux, use [dw-proton](https://dawn.wine/) or [Proton](https://proton.me/). For Windows, the game runs natively.

---

## Verification Steps

After installation, verify each component works:

### 1. Verify the Patched CrossOver

```bash

# Check the patched app exists

ls /Applications/CrossOver_Endfield_Patch.app

# Verify it's not damaged

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### 2. Verify the Bottle

```bash

# Check bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

Expected entries:
```bash
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
```bash

### 3. Verify the Game Installs

```bash

# Check game files exist

ls "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

### 4. Verify Game Launches

```bash

# Run the launcher script

./scripts/launch-endfield.sh

# Check for successful launch indicators in logs

# No "KeBugCheckEx" errors

# No "unimplemented function" aborts

# Game reaches login screen

```javascript

### 5. Verify Graphics Backend

In the game's debug log, confirm:

```text
using d3dmetal as the graphics backend
```text

or

```bash
using dxmt as the graphics backend
```bash

### 6. Verify Performance

Use the [performance verification commands](docs/performance.md#checking-your-own-machine):

```bash

# Check swap pressure

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Check game process CPU

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Troubleshooting

### Setup & Deployment Issues

| Problem | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 specifically |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| **Binaries killed with exit 137** | The bundle's signature seal is broken. Click **Cancel** (not Move to Trash), then re-run the swap script |
| **ACE "driver error 13"** | Verify you launched the *patched* app, not the stock CrossOver |

### Launcher Issues

| Problem | Solution |
|---|---|
| **Launcher opens and immediately closes** | This is a known QtWebEngine crash. Use the `Arknights Endfield.app` alias or `scripts/launch-endfield.sh` instead |
| **GRYPHLINK not listed in bottle** | Re-register menus: `cxmenu --bottle "Arknights Endfield" --install` |

### Graphics Issues

| Problem | Solution |
|---|---|
| **White/blank screen** | The game reset its renderer to Vulkan/DX12. Run in **DirectX 11** mode (launcher dropdown or `-force-d3d11`) |
| **DLSS turns scene black** | Use **TAAU** or **AMD FSR3** with stock DXMT 0.80 (DLSS needs a specific DXMT fix) |
| **Vulkan mode: black screen after FPS change** | Upgrade MoltenVK to 1.4.2+ or use DirectX 11 |
| **Error 1114 (unityplayer.dll missing/corrupt)** | Restore CrossOver's default D3D DLLs; don't overwrite them with GPTK copies |

### ACE / Anti-Cheat Issues

| Problem | Solution |
|---|---|
| **Game stopped launching, log ends in `KeBugCheckEx 65636157`** | Fixed by the `ace-core/` patches. Ensure you have the latest FineWine release |
| **`KeBugCheckEx 65636154` and services report STOPPED** | This is **harmless for gameplay**. The user-mode ACE process stays connected. See [14-ace-core-regression.md](docs/project-information/14-ace-core-regression.md) |
| **Game runs but log shows `65636154`** | ACE-CORE arms callbacks that Wine doesn't deliver. The game plays normally despite this |

### General Issues

| Problem | Solution |
|---|---|
| **Two copies of the game running** | Quit both and start only one — they fight over the same files |
| **Freeze with sound on 16 GB Mac** | Memory-pressure freeze. Force-quit, free memory, relaunch |
| **Start programs from CrossOver window** | Don't use per-program app stubs in `~/Applications/CrossOver/` — their signatures don't verify |

### Debug Logging

To capture logs for bug reports:

```bash

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Capture failure

./scripts/01-capture-failure.sh
```text

---

## Related Documentation

| Document | Description |
|---|---|
| [installation.md](docs/installation.md) | Full installation and setup guide |
| [graphics-performance.md](docs/graphics-performance.md) | Graphics backends, GPTK4, and performance tuning |
| [troubleshooting.md](docs/troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) | Memory-constrained Mac measurements |
| [13-working-solution.md](docs/project-information/13-working-solution.md) | The engineering solution and how it was found |
| [14-ace-core-regression.md](docs/project-information/14-ace-core-regression.md) | ACE-CORE anti-cheat regression analysis |
| [15-launcher-qtwebengine-crash.md](docs/project-information/15-launcher-qtwebengine-crash.md) | Gryphline launcher crash investigation |
| [technical.md](docs/technical.md) | Deep technical architecture overview |
| [mod-injection/README.md](docs/mod-injection/README.md) | Mod injection research (XXMI/EFMI) |
| [scripts/README.md](scripts/README.md) | Script reference |
| [patches/README.md](patches/README.md) | Patch inventory and licensing |

---

## License

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches (modifications to Wine):** [LGPL-2.1-or-later](https://www.winehq.org/) — Wine's license

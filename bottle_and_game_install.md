# Endfield_FineWine Installation Guide

## Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This document provides comprehensive installation instructions for all supported platforms.

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Quick Start](#quick-start)
3. [Installation Methods](#installation-methods)
  - [Using the Patcher.app (Recommended)](#using-the-patcherapp-recommended)
  - [Manual Build and Installation](#manual-build-and-installation)
4. [Platform-Specific Instructions](#platform-specific-instructions)
5. [Dependency Installation](#dependency-installation)
6. [Verification Steps](#verification-steps)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~10 min on 10-core M4, 1.5-2.5 h on fewer cores |

### Recommended Specifications

- **Mac Model**: MacBook Pro (M4 Pro or better)
- **RAM**: 24 GB or higher
- **Cooling**: Actively cooled (MacBook Air is OFF-LIMITS)

---

## Quick Start

### Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Manual Build and Installation

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh

# Run the game

open /Applications/CrossOver_Endfield_Patch.app
```text

---

## Installation Methods

### Using the Patcher.app (Recommended)

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open `FineWine Patcher.app`
3. Follow the on-screen instructions to:
  - Select your CrossOver installation
  - Build and deploy the patched Wine
  - Create the game bottle
4. Launch the game through the patched CrossOver

### Manual Build and Installation

#### Step 1: Build the Patched Wine

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app`

#### Step 3: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

#### Step 4: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver's GUI to install the launcher into the bottle:
  - Open `CrossOver_Endfield_Patch.app`
  - Select the "Arknights Endfield" bottle
  - Click "Install Application" and select the downloaded launcher

#### Step 5: Run the Game

```bash

# Launch the patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app
```bash

In the launcher, use the dropdown next to the Start button → "Launch with DirectX 11"

---

## Platform-Specific Instructions

### macOS (Apple Silicon Only)

#### Prerequisites Installation

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

#### Build Process

```bash

# Clone and navigate

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build (requires CrossOver 26.3)

./scripts/build-wine.sh all

# Deploy

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh
```bash

### Linux

> **Note**: Linux support is experimental. The primary focus is macOS.

```bash

# Install dependencies (Ubuntu/Debian example)

sudo apt update
sudo apt install -y build-essential git cmake meson ninja-build \
    clang llvm mingw-w64 flex bison pkg-config

# Clone and build

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all
```html

### Windows

> **Note**: Windows is not a supported platform for this project. CrossOver for Windows does not exist.

---

## Dependency Installation

### macOS Dependencies

```bash

# Install Homebrew packages

brew install bison flex mingw-w64 pkg-config meson

# Optional: Install additional dependencies

brew install freetype gnutls sdl2
```yaml

### CrossOver Requirements

1. **Purchase and Install CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Ensure you have a valid license

### Game Requirements

- Licensed copy of **Arknights: Endfield**
- Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)

---

## Verification Steps

### Verify CrossOver Installation

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check macOS version

sw_vers

# Check for Rosetta

/usr/bin/pgrep oahd || echo "Rosetta not installed"
```bash

### Verify Build Completion

```bash

# Check if build directory exists

ls -la build/wine-build64/dlls/ntdll/ntdll.so

# Verify patched modules

ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```bash

### Verify Deployment

```bash

# Check if patched CrossOver exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Verify Bottle Creation

```bash

# Check if bottle exists

ls -la "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/"
```bash

---

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

**Solution**: Install CrossOver 26.3 specifically. The swap needs a matching Wine ABI.

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**:
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`
3. If you edited files manually, re-seal:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### "ACE driver error 13 comes back"

**Solution**: Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading correctly. Ensure you launched the *patched* app.

#### Start programs from CrossOver window, not from program stubs

**Solution**: CrossOver creates stubs in `~/Applications/CrossOver/` that macOS may flag as damaged. Use the main CrossOver interface instead.

#### GRYPHLINK isn't listed in the bottle

**Solution**: Re-register shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

#### White/Blank Screen

**Solution**: The game defaults to Vulkan/DX12 which don't work well. Launch with DirectX 11:
- Use the dropdown next to Start → "Launch with DirectX 11"
- Or launch with `-force-d3d11` flag

#### High Resolution Mode renders white screen

**Solution**: Leave High Resolution Mode off in bottle settings.

#### Black screen on later launches

**Solution**: Delete game registry data:
```bash

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# Delete: HKCU\Software\Gryphline\sdk_data

```text

### Memory Issues on 16GB Macs

**Symptoms**: Freeze with sound still playing

**Solution**:
1. Force-quit the game
2. Free memory (quit other apps)
3. Relaunch
4. See [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) for optimization tips

### Build Failures

#### "bison version is too old"

**Solution**: Ensure Homebrew's bison is first on PATH:
```bash
export PATH="/opt/homebrew/bin:$PATH"
which bison  # Should NOT be /usr/bin/bison
```bash

#### Missing dependencies

**Solution**: Install all required dependencies:
```bash
brew install bison flex mingw-w64 pkg-config meson freetype gnutls sdl2
```bash

---

## Related Documentation

- [Installation & Setup](docs/installation.md) - Full requirements and step-by-step guide
- [Graphics Performance](docs/graphics-performance.md) - D3DMetal, DX11, and GPTK4 optimization
- [Troubleshooting](docs/troubleshooting.md) - Common failures and fixes
- [Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](docs/technical.md) - Deep dive into the solution
- [Patches Documentation](patches/README.md) - Wine patch inventory and licensing
- [Scripts Documentation](scripts/README.md) - Build and deployment scripts

### Additional Resources

- [CrossOver Documentation](https://www.codeweavers.com/support)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases)

---

## License

- **Scripts and documentation**: [MIT](LICENSE)
- **Patches**: [LGPL-2.1-or-later](patches/README.md)
- **Patcher App**: See [patcher-app/README.md](patcher-app/README.md)

> **Note**: This project does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must provide licensed copies of each.

# Endfield_FineWine Installation Guide

This document provides comprehensive instructions for installing and running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine solution.

## Overview

Endfield_FineWine enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine build. The solution addresses VMProtect/TenProtect protection, ACE anti-cheat compatibility, and graphics translation to provide a near-native gaming experience.

> **Important**: This project provides patches and scripts only. You must bring your own licensed copies of CrossOver, Apple's Game Porting Toolkit (optional), and Arknights: Endfield.

## System Requirements

### Hardware

- **Apple Silicon Mac (M-series)** - **Required**
  - Tested on M4 Pro (12-core, 24GB RAM) achieving ~120 FPS on Max settings
  - Base M1/M2/M3/M4 (16GB RAM) playable at Medium/Low settings (~45-60 FPS)
  - **MacBook Air is NOT supported** (no active cooling leads to thermal throttling)

### Software

- **macOS**: 15 (Sequoia) or newer (tested on 27.0 / 26.5)
- **CrossOver**: **26.3** (licensed version from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Rosetta 2**: Required (x86_64 Wine runs under Rosetta 2 translation)
- **Development Tools**:
  - Xcode Command Line Tools (`xcode-select --install`)
  - Homebrew ([brew.sh](https://brew.sh))
- **Disk Space**: ~5 GB for build tree
- **Build Time**: ~10-60 minutes depending on hardware

### Optional but Recommended

- **Apple Game Porting Toolkit 4 (GPTK4)**: For best performance (120 FPS, ~50% less RAM usage)
  - Download from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
  - Not bundled due to licensing restrictions

## Installation Methods

### Method 1: Using the Patcher Application (Recommended for Most Users)

1. **Download the latest release**:
  - Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `Endfield_FineWine-*.zip` or `FineWine Patcher.app.zip`

2. **Extract and run**:
   ```bash

# Extract the downloaded archive

   unzip Endfield_FineWine-*.zip
   cd Endfield_FineWine-*
   
# Or if you downloaded the Patcher app directly:

# Open FineWine Patcher.app from your Downloads folder

```text

3. **Follow the Patcher application prompts**:
  - The Patcher will guide you through building Wine, patching CrossOver, and setting up the game
  - You'll need to provide:
    - Your licensed CrossOver 26.3 application
    - Optional: GPTK4 DMG for enhanced performance
    - Optional: Arknights: Endfield launcher executable

### Method 2: Manual Source Installation (For Advanced Users)

#### Step 1: Install Prerequisites

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config
```bash

#### Step 2: Enable Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 3: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 4: Build the Patched Wine

```bash

# One-command build (recommended)

./scripts/build-wine.sh all

# Alternative: Step-by-step build

./scripts/build-wine.sh deps    # Install Homebrew dependencies
./scripts/build-wine.sh fetch   # Download CrossOver Wine source
./scripts/build-wine.sh apply   # Apply all patches
./scripts/build-wine.sh configure # Configure the build
./scripts/build-wine.sh build   # Compile Wine
```bash

#### Step 5: Deploy into CrossOver

```bash

# Basic deployment (without GPTK4)

./scripts/swap-into-crossover.sh

# With GPTK4 (if you have the GPTK4 DMG mounted)

GPTK_DIR="/Volumes/<GPTK Volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Step 6: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

#### Step 7: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Install it into the bottle using one of these methods:
  - **CrossOver GUI**:
    - Open `/Applications/CrossOver_Endfield_Patch.app`
    - Select the "Arknights Endfield" bottle
    - Choose "Install Application into Bottle"
    - Point to the downloaded launcher executable
  - **Command Line**:
     ```bash
     CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
     "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

#### Step 8: Launch the Game

```bash

# Option 1: Use the launcher (recommended for first-time setup)

open "/Applications/Arknights Endfield.app"

# Option 2: Launch game directly (after installation)

./scripts/launch-endfield.sh
```bash

## Verification Steps

After installation, verify your setup is working correctly:

1. **Check that the patched CrossOver is being used**:
   ```bash

# Should show your patched version

   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

2. **Verify the bottle was created correctly**:
   ```bash
   ls ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"

# Should contain drive_c, dosdevices, cxbottle.conf, etc.

```javascript

3. **Test game launch**:
  - Double-click `Arknights Endfield.app` in `/Applications`
  - The Gryphline launcher should open and remain stable
  - Log in and let the launcher download/install the game
  - Click "Play" to start the game

4. **Check performance indicators** (optional):
  - Press `F3` in-game to show FPS counter
  - Expected performance:
    - M4 Pro (24GB): ~120 FPS on Max settings with DXMT + `-force-d3d11`
    - M4/M3 Pro (16GB): ~45-60 FPS on Medium/Low settings

## Platform-Specific Instructions

### macOS Only

This solution is **exclusively for Apple Silicon Macs** running macOS. Intel Macs are not supported due to the Rosetta 2 dependency and specific patches applied.

### No Windows/Linux Support

The patches and scripts are designed specifically for the macOS/CrossOver/Wine-on-Apple-Silicon environment. This solution does not work on Windows or Linux platforms.

## Dependency Installation Details

### Homebrew Packages

The build process requires these Homebrew packages:
```bash
brew install bison mingw-w64 meson pkg-config
```bash

### Xcode Command Line Tools

Install via:
```bash
xcode-select --install
```bash
Or download from [Apple Developer Downloads](https://developer.apple.com/download/all/)

### Rosetta 2

Required for running x86_64 Wine on Apple Silicon:
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### CrossOver 26.3

1. Purchase/download from [CodeWeavers](https://www.codeweavers.com/crossover)
2. Install to `/Applications/CrossOver.app`
3. **Must be version 26.3** - other versions will not work with the patches

### Optional: Game Porting Toolkit 4 (GPTK4)

For enhanced performance:
1. Download from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG when prompted during installation
3. The patcher will automatically use it if `GPTK_DIR` is set

## Troubleshooting

### Common Installation Issues

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause**: Broken code signature after patching
**Solution**:
```bash

# Re-run the swap script to re-seal the bundle

./scripts/swap-into-crossover.sh

# If you manually modified the app:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### "Driver error 13" from ACE

**Cause**: Patched ntoskrnl.exe not loading properly
**Solution**:
1. Verify you're launching the patched CrossOver:
   ```bash

# Check which wine binary is being used

   which wine

# Should point to /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine

```bash
2. Re-run the swap script:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

#### Gryphline launcher crashes immediately

**Cause**: Known issue with Chromium/QtWebEngine renderer in CrossOver
**Solution**: Use the direct launcher instead:
```bash
open "/Applications/Arknights Endfield.app"

# Or

./scripts/launch-endfield.sh
```bash

#### Black screen after game update

**Cause**: Game reset renderer to Vulkan/DX12
**Solution**: Force DirectX 11:
1. In Gryphline launcher: Click the dropdown next to "Start" → "Launch with DirectX 11"
2. Or add `-force-d3d11` to launch arguments:
   ```bash
   ./scripts/launch-endfield.sh --gfxargs "-force-d3d11"
```bash

#### Performance issues on 16GB Macs

**Cause**: Memory pressure from unified memory architecture
**Solutions**:
1. Quit background applications before launching
2. Use `-force-d3d11` launch flag
3. Set in-game resolution to 1080p or use 70-80% render scale
4. Enable MSync in CrossOver bottle settings
5. Lower Texture Quality setting first if experiencing freezes

#### "Failed to create device and context (80004005)"

**Cause**: Missing rpath in ntdll.so preventing cxcompatdb.so from loading
**Solution**: Re-run the swap script which fixes the rpath:
```bash
./scripts/swap-into-crossover.sh
```bash

### Debug Logging

To capture logs for troubleshooting:

```bash

# Light logging (Wine errors only - safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy - use only for debugging)

DEBUG=1 ./scripts/launch-endfield.sh

# Manual wine invocation with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

Logs are saved to:
- `~/endfield-debug/<timestamp>/cxlog.txt` (full CrossOver log)
- `~/endfield-debug/<timestamp>/wine.log` (Wine-specific log)

## Related Documentation

- [Performance Details](docs/performance.md) - Hardware specs, FPS targets, thermal behavior
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison, GPTK4 details, DLSS warnings
- [Technical Architecture](docs/technical.md) - Deep dive into how

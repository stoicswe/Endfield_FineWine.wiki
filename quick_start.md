# Quick Start Guide

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project provides the necessary compatibility patches to bypass the game's anti-cheat system and optimize graphics performance for macOS.

## What This Project Does

- Patches CrossOver's Wine to support Endfield's VMProtect/TenProtect anti-tamper protection
- Implements ACE (Anti-Cheat Expert) anti-cheat compatibility
- Optimizes DirectX 11 rendering through Apple's D3DMetal
- Provides a working solution where CodeWeavers officially lists Endfield as "Installs, Will Not Run"

## Prerequisites

### Hardware & System Requirements

- **Mac**: Apple Silicon (M-series) - Intel not supported
- **macOS**: 15 (Sequoia) or newer - tested on 27.0 / 26.5
- **Rosetta 2**: Required - install with `softwareupdate --install-rosetta --agree-to-license`
- **CrossOver**: Version 26.2 (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew**: [brew.sh](https://brew.sh)
- **Disk Space**: ~5 GB for build tree
- **Build Time**: ~20-60 minutes

### Required Software

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison gnutls sdl2 pkg-config mingw-w64 meson
```bash

## Quick Installation Steps

### Step 1: Clone the Repository

```bash
git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

```bash

# Build everything in one go (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

**Alternative**: Build step by step for troubleshooting
```bash

# Install dependencies

./scripts/build-wine.sh deps

# Download CrossOver Wine source

./scripts/build-wine.sh fetch

# Apply patches

./scripts/build-wine.sh apply

# Configure build

./scripts/build-wine.sh configure

# Build Wine

./scripts/build-wine.sh build
```bash

### Step 3: Deploy to CrossOver

```bash

# This creates a patched version of CrossOver with the custom Wine

./scripts/swap-into-crossover.sh
```bash

### Step 4: Create the Game Bottle

```bash

# Creates "Arknights Endfield" bottle with Windows 11 64-bit settings

./scripts/create-bottle.sh
```bash

### Step 5: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open the patched CrossOver app: `/Applications/CrossOver_Endfield_Patch.app`
3. Select the "Arknights Endfield" bottle
4. Install the launcher into the bottle using CrossOver's GUI or command line:
   ```bash

# Using CrossOver GUI

# File → Install Application into Bottle...
   
# Using command line

   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

### Step 6: Run the Game

**Recommended: Launch through Gryphline launcher**
1. Open `CrossOver_Endfield_Patch.app` (NOT the stock CrossOver)
2. Select "Arknights Endfield" bottle
3. Double-click **GRYPHLINK**
4. Use the dropdown next to **Start** → **"Launch with DirectX 11"**

**Alternative: Direct launch**
```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# Or direct wine command

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

## Important Notes

### Graphics Settings

- **Endfield must run in DirectX 11 mode** for proper rendering
- The plain Start button uses Vulkan (white screen), use "Launch with DirectX 11" instead
- Game updates may reset renderer to Vulkan/DX12 - re-select DirectX 11 after updates

### Common Issues & Solutions

#### "CrossOver.app is version X, expected 26.2"

- Ensure you have CrossOver 26.2 installed before running the swap script

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

- Click **Cancel** (not *Move to Trash*)
- Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
- If manually edited, re-seal with: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

#### ACE "driver error 13"

- Ensure you're launching the **patched** CrossOver app, not stock CrossOver
- Verify the swap paths are correct

#### GRYPHLINK not listed in bottle

- Re-register launcher: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install`

## Debug Logging

To capture debug logs:
```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavier)

DEBUG=1 ./scripts/launch-endfield.sh
```text

## Performance Tips

### For 16 GB Macs

- Quit other apps before playing (browsers, chat apps, creative cloud)
- Set graphics quality to **Very Low** initially
- Key settings for 16 GB: Medium textures, low shadows/details, DLSS enabled
- Monitor memory usage: `sysctl vm.swapusage` and `memory_pressure`

### Graphics Optimization

- Keep **High Resolution Mode** OFF (causes white screen)
- Use **DLSS** for better performance vs quality
- Set **FPS limit to 120** with V-Sync OFF for smoother gameplay

## Additional Resources

- [Installation Guide](docs/installation.md) - Detailed setup instructions
- [Graphics Performance](docs/graphics-performance.md) - Graphics backend optimization
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) - Memory optimization

## Support

For issues and support:
1. Check the [Troubleshooting Guide](docs/troubleshooting.md)
2. Capture logs using `scripts/01-capture-failure.sh`
3. Review the [Working Solution](docs/13-working-solution.md) for known fixes

## License & Credits

- **Scripts & Documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (modifications to Wine)
- **Credits**: dw-proton/Dawn Winery, CodeWeavers, Apple GPTK, WineHQ Bug 45083 reporters

---

**Note**: This project requires a licensed copy of CrossOver and the game. It's compatibility work similar to Valve's Proton on Linux - no game modifications or DRM circumvention is included.

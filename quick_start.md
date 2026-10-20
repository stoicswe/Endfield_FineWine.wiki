# Endfield_FineWine — Quick Start Guide

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project solves the compatibility issues that previously prevented the game from launching, allowing users to play Endfield on macOS with near-native performance.

> **Note:** This documentation assumes you have a basic understanding of macOS and CrossOver. If you're new to CrossOver, we recommend starting with the official CrossOver documentation.

## System Requirements

### Minimum Requirements

- **Mac:** Apple Silicon (M-series) Mac
- **macOS:** macOS 15 (Sequoia) or newer (tested on macOS 27.0)
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver:** Licensed version 26.3 (from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Xcode Command Line Tools:** `xcode-select --install`
- **Homebrew:** [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`)
- **Disk Space:** ~5 GB for the build tree
- **Build Time:** ~10-60 minutes depending on system specs

### Recommended Hardware

- **Apple Silicon:** M4 Pro or newer (M3 Pro also works)
- **Memory:** 24 GB unified memory (16 GB may work but with limitations)
- **Storage:** SSD with sufficient free space

## Quick Start Methods

### Method 1: Using the Patcher.app (Recommended)

The easiest way to get started is with the FineWine Patcher.app, which automates the entire setup process.

#### Prerequisites

1. Download the latest release from [Endfield_FineWine releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Mount Apple's GPTK4 DMG (optional, for best performance)
3. Have your licensed copy of CrossOver and Arknights: Endfield

#### Step-by-Step Installation

1. **Download the Patcher**
   ```bash

# Download the latest release

   curl -L https://github.com/stoicswe/Endfield_FineWine/releases/latest/download/FineWine_Patcher.app.zip -o FineWine_Patcher.app.zip
   unzip FineWine_Patcher.app.zip
```text

2. **Run the Patcher**
  - Open `FineWine_Patcher.app`
  - Follow the on-screen instructions to:
    - Mount GPTK4 DMG (optional)
    - Create the patched CrossOver copy
    - Set up the bottle
    - Install the game

3. **Launch the Game**
  - Double-click the generated `Arknights Endfield.app` launcher
  - Or use `scripts/launch-endfield.sh` for direct game launch

### Method 2: Manual Build and Installation

For advanced users who want full control over the build process.

#### Step 1: Clone and Build the Patched Wine

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (this takes 10-60 minutes)

./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver

```bash

# Deploy the patched modules into CrossOver

./scripts/swap-into-crossover.sh
```bash

This script:
- Creates a copy of CrossOver
- Swaps in the patched Wine modules
- Applies necessary rpath fixes
- Re-signs the bundle
- Creates the launcher app

#### Step 3: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle with:
- D3DMetal backend (with DLSS support)
- MSync enabled
- Graphics optimizations

#### Step 4: Install the Game

1. **Install CrossOver**
  - Open `/Applications/CrossOver_Endfield_Patch.app`
  - Use CrossOver's GUI to install the Gryphline launcher into the bottle

2. **Launch the Launcher**
  - Double-click `Arknights Endfield.app` (created by the installer)
  - Or use `scripts/launch-endfield.sh` for direct game launch

## Game Launch Options

### Using the Launcher (Recommended)

The generated `Arknights Endfield.app` opens the Gryphline launcher, which allows you to:
- Install/update the game
- Launch the game with different graphics settings
- Access game settings and updates

### Direct Game Launch

For experienced users who want to skip the launcher:

```bash

# Using the script (handles wineserver cleanup)

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Graphics Backend Selection

### Recommended Configuration

For optimal performance on Apple Silicon:

1. **Backend:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`)
2. **Launch Flag:** `-force-d3d11`
3. **Upscaling:** TAAU or AMD FSR3 (DLSS requires DXMT NGX fix)

### Backend Comparison

| Backend | Performance | Memory Usage | Mod Support | Notes |
|---------|-------------|--------------|-------------|-------|
| **DXMT** | ⭐ Best | ~8-12 GB | ✅ Full | Recommended for 16GB Macs |
| **D3DMetal** | 🔶 Good | ~16 GB | ⚠️ Unknown | Works but slower |
| **DXVK** | ❌ Poor | Higher | ❌ Fails | Heavy shader compilation |

### Installing GPTK4 (Optional but Recommended)

GPTK4 provides significant performance improvements:

1. **Download GPTK4 DMG**
  - From [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Requires Apple ID (free developer account)

2. **Apply GPTK4**
   ```bash

# Point swap script at GPTK4 DMG

   GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Performance Tips

### For 16 GB Macs

- **Lower texture quality** (Medium or Low)
- **Reduce shadow quality** (Very Low)
- **Disable volumetric effects** (Fog, Clouds)
- **Use TAAU or FSR3** instead of DLSS (unless DXMT NGX fix is present)
- **Close background apps** before playing

### For Better Performance

- **Use DXMT backend** with `-force-d3d11`
- **Enable MSync** in bottle settings
- **Cap frame rate** at 60 FPS if 120 FPS causes issues
- **Use default display resolution** (1512×982) instead of "More Space" (1800×1169)

## Troubleshooting Common Issues

### Issue 1: White Screen on Launch

**Cause:** Game defaults to Vulkan/DX12, which don't work well under CrossOver 26.3.
**Solution:** Use `-force-d3d11` flag or select "Launch with DirectX 11" in the launcher.

### Issue 2: Damaged Bundle Error

**Cause:** CrossOver bundle signature is missing or broken.
**Solution:** Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle.

### Issue 3: Launcher Crash

**Cause:** QtWebEngine renderer crashes under Wine.
**Solution:** Use the direct wine path via `Arknights Endfield.app` launcher.

### Issue 4: Memory Pressure Freeze

**Cause:** Game uses too much unified memory on 16 GB Macs.
**Solution:** Close background apps, lower graphics settings, use DXMT backend.

## Debug Logging

To capture debug logs for troubleshooting:

```bash

# Lightweight logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (comprehensive)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with specific channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+seh,+module,+loaddll" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Additional Resources

### Documentation

- [Installation Guide](installation.md) - Detailed setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - How the patches work under the hood

### Scripts Reference

- [Scripts README](scripts/README.md) - All available scripts and their usage
- [Mod Injection](mod-injection/README.md) - Information about modding support

### Community

- [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases)

## Support

If you encounter issues:
1. Check the [Troubleshooting](troubleshooting.md) guide
2. Capture debug logs using the commands above
3. Search existing issues in the GitHub repository
4. For new issues, include:
  - macOS version and CrossOver version
  - Debug logs
  - Steps to reproduce
  - Error messages

## License and Credits

- **Scripts and Documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (Wine patches)
- **Credits:** dw-proton, CodeWeavers, Apple GPTK, MoltenVK contributors

---

**Last Updated:** October 2026  
**Tested on:** Apple M4 Pro (24 GB), macOS 27.0, CrossOver 26.3

This documentation is continuously updated based on user feedback and new discoveries. For the latest information, check the official repository.

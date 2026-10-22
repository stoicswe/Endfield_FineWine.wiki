# Quick Start Guide - Endfield_FineWine

## Overview

Welcome to the Endfield_FineWine project! This guide will help you get **Arknights: Endfield** running on Apple Silicon macOS through a custom-patched CrossOver Wine. This project solves the compatibility issues that previously prevented the game from launching on macOS.

> **⚠️ Important Note:** This project is for compatibility purposes only. It does not bypass anti-cheat but adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

## Prerequisites

Before you begin, ensure you have:

### Hardware Requirements

- **Apple Silicon Mac** (M-series chips)
- **Actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) - MacBook Air is **OFF-LIMITS**
- **24 GB+ RAM recommended** (16 GB works but with limitations)

### Software Requirements

- **macOS 15 (Sequoia) or newer** (tested on 27.0 and 26.5)
- **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- **Licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode Command Line Tools** (`xcode-select --install`)
- **Homebrew** (optional but recommended)
- **The Endfield game** (licensed copy)

### Estimated Resources

- **Disk space:** ~5 GB for the build tree
- **Build time:** ~10-60 minutes depending on system
- **Runtime:** ~8-12 GB RAM usage during gameplay

## Quick Start Options

You have two main paths to get started:

1. **Patcher.app** - GUI-based automated setup (recommended for beginners)
2. **Manual Build** - Command-line based (more control, requires technical knowledge)

---

## Option 1: Using the Patcher.app (Recommended)

The Patcher.app provides a user-friendly interface to set up everything automatically.

### Step 1: Download the Patcher

1. Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest release (look for `Endfield_FineWine_Patcher.app` or similar)
3. Move it to your Applications folder

### Step 2: Run the Patcher

1. Open the Patcher.app
2. You'll see two main options:
  - **Create Patched Copy…** - Creates the patched CrossOver
  - **Automated Setup…** - Does the complete fresh install

### Step 3: Choose Your Setup Path

#### For Fresh Install (Recommended)

1. Click **Automated Setup…**
2. Select your licensed CrossOver 26.3 installation
3. Optionally install **Apple's GPTK4 / D3DMetal 4** (highly recommended for performance)
4. Download the Gryphline installer when prompted
5. Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
6. The patcher creates the bottle and starts the installer

#### For Existing CrossOver

1. Click **Create Patched Copy…**
2. Wait for the patched CrossOver to be created
3. Open the patched app and proceed with installation

### Step 4: Install the Game

Once the patcher completes:
1. Open the patched CrossOver (`CrossOver_Endfield_Patch.app`)
2. Install the Gryphline launcher into the bottle
3. Launch the launcher and log in
4. Download and install Endfield

### Step 5: Launch the Game

**Using the launcher:**
1. Open the patched CrossOver
2. Select the bottle and click **Start**
3. Choose "Launch with DirectX 11" from the dropdown

**Direct launch (bypass launcher):**
```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash

---

## Option 2: Manual Build and Installation

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Install Dependencies

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required packages

brew install bison mingw-w64 meson pkg-config

# Install Rosetta 2 if not present

softwareupdate --install-rosetta --agree-to-license
```bash

### Step 3: Build the Patched Wine

```bash

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step (useful for debugging)

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Build Wine
```bash

### Step 4: Deploy into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

### Step 5: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

### Step 6: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Install it into the bottle:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

### Step 7: Run the Game

```bash

# Using the launcher script

./scripts/launch-endfield.sh

# Or directly

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Key Configuration Options

### Graphics Backend Selection

The game supports multiple graphics backends. For best performance, use **DXMT with DirectX 11**:

1. **Open the patched CrossOver**
2. **Select the bottle** → **Advanced Settings** → **Graphics**
3. **Set Graphics Backend** to `dxmt`
4. **Enable MSync** (recommended)
5. **Enable DLSS** (if using D3DMetal backend)

### Launch Options

The game requires **DirectX 11** to work properly. You can set this in two ways:

#### Through the Launcher

1. In the Gryphline launcher, click **Start**
2. Select **"Launch with DirectX 11"** from the dropdown next to Start

#### Command Line

```bash

# Force DirectX 11

./scripts/launch-endfield.sh

# Or with wine directly

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Performance Tips

### For Better Performance

- **Close background applications** before playing (browsers, chat apps, etc.)
- **Use DXMT backend** with `-force-d3d11` flag (recommended)
- **Install GPTK4** for best performance (optional, requires Apple's DMG)
- **Set appropriate graphics settings** based on your Mac's capabilities

### For 16 GB Macs

- **Lower texture quality** first (main memory bottleneck)
- **Use 1080p resolution** or lower render scale
- **Close other applications** to free up memory
- **Watch for memory-pressure freeze** (swap usage >6 GB with near-zero free memory)

---

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3 specifically. The patched modules must match the Wine ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If you edited files manually, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### Issue 3: White/blank screen

**Solution:** This usually means the game is trying to run DirectX 12. Force DirectX 11:
- Use the launcher's "Launch with DirectX 11" option
- Or add `-force-d3d11` to your launch command

### Issue 4: Launcher crashes immediately

**Solution:** Start the launcher through the direct wine path:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 5: Game stops launching after update

**Solution:** The game may have reset its renderer to DirectX 12. Force DirectX 11 or use Vulkan:
- Use "Launch with DirectX 11" in the launcher
- Or launch with `-force-d3d11`
- Vulkan also works through the patched MoltenVK

---

## Debug Logging

To capture debug information:

### Light Debug Logging

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

### Full Debug Logging

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Wine-Specific Debug

```bash

# For wine-specific errors only

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

---

## Further Resources

### Documentation

- [Installation Guide](installation.md) - Detailed setup instructions
- [Graphics Performance](graphics-performance.md) - Graphics backend options and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - How the patches work under the hood

### Scripts Reference

- [Scripts README](scripts/README.md) - All available scripts and their purposes
- [Mod Injection](mod-injection/README.md) - For modding the game

### Performance Documentation

- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Optimized settings for memory-constrained systems

---

## Quick Reference Commands

### Most Common Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh

# Debug launch

DEBUG=light ./scripts/launch-endfield.sh
```bash

### Check System Status

```bash

# Check swap usage

sysctl vm.swapusage

# Check free memory

memory_pressure | tail -1

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %"|[0-9]+)'

# Find game processes

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Support

If you encounter issues:

1. **Check the troubleshooting guide** first
2. **Capture debug logs** using the methods above
3. **Review the technical documentation** for deeper understanding
4. **Open an issue** with your debug logs attached

This project is **not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. Use at your own risk.

---

**Happy gaming!** 🎮

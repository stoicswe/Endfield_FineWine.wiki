# Quick Start - Endfield_FineWine

## Overview

Welcome to Endfield_FineWine! This project enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The patches address compatibility issues with the game's anti-cheat system and graphics rendering, allowing for a near-native macOS gaming experience.

## What This Project Does

- ✅ Patches CrossOver's Wine to support Endfield's anti-cheat system
- ✅ Enables graphics rendering through Apple's D3DMetal
- ✅ Provides compatibility edits for near-native performance
- ✅ Does NOT bypass anti-cheat - adjusts the environment to allow it to run

## Prerequisites

### Hardware Requirements

- **Apple Silicon Mac** (M-series) - Intel not supported
- **Active cooling** (MacBook Pro, Mac Studio, Mac mini) - MacBook Air is OFF-LIMITS
- **24 GB RAM** recommended (16 GB may work with limitations)

### Software Requirements

- **macOS 15 (Sequoia)** or newer - tested on 27.0 / 26.5
- **Rosetta 2** - required for x86_64 Wine
- **CrossOver 26.3** - licensed from codeweavers.com
- **Xcode Command Line Tools** - `xcode-select --install`
- **Homebrew** - for dependency management

### Installation Steps

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash

# Build all dependencies, fetch source, apply patches, configure, and build

./scripts/build-wine.sh all
```bash

**Alternative step-by-step build:**
```bash

# Install dependencies

./scripts/build-wine.sh deps

# Download CrossOver Wine source

./scripts/build-wine.sh fetch

# Apply all patches

./scripts/build-wine.sh apply

# Configure for 64-bit only

./scripts/build-wine.sh configure

# Build the Wine modules

./scripts/build-wine.sh build
```bash

#### Step 3: Deploy into CrossOver

```bash

# This creates a patched copy of CrossOver with the necessary modules

./scripts/swap-into-crossover.sh
```bash

#### Step 4: Create the Bottle

```bash

# Creates the "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh
```bash

#### Step 5: Install the Game

1. Download the Gryphline launcher from `https://endfield.gryphline.com`
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or run via command line:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children -- ~/Downloads/GRYPHLINK_*.exe
```bash

## Running the Game

### Method 1: Using the Launcher Script

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh
```bash

### Method 2: Direct Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Method 3: Using the Launcher GUI

1. Open the patched CrossOver: `/Applications/CrossOver_Endfield_Patch.app`
2. Navigate to the **Arknights Endfield** bottle
3. Click **Start** to launch the Gryphline launcher
4. Install the game if not already installed

## Key Configuration Notes

### Graphics Backend Selection

- **Recommended:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`) with `-force-d3d11`
- **Alternative:** D3DMetal (requires GPTK4 for best performance)
- **Fallback:** DXVK (slower, no DLSS)

### Performance Tips

- **For best performance:** Use DXMT + `-force-d3d11` + GPTK4
- **For 16 GB Macs:** Lower texture quality, disable volumetric effects
- **For thermals:** Close background apps before launching
- **Frame rate cap:** Set in-game FPS to 60 for steadier performance

### GPTK4 Installation (Optional but Recommended)

```bash

# Mount Apple's GPTK4 DMG first

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Troubleshooting Common Issues

### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The patched modules must match the build's Wine 11.0 ABI.

### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If manually edited, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### Issue: Launcher crashes immediately

**Solution:** Use the direct wine path instead of the GUI Start button:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue: White screen after game update

**Solution:** The game may have reset to DirectX 12. Force DirectX 11:
- Use launcher\'s **Launch with DirectX 11** option
- Or launch with `-force-d3d11` flag

## Debug Logging

### Light Debug Mode

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

### Full Debug Mode

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Direct Wine Debugging

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Performance Monitoring

Monitor system resources during gameplay:
```bash

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check game process

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

## Additional Resources

### Documentation

- [Installation Guide](docs/installation.md) - Detailed setup instructions
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Technical Architecture](docs/technical.md) - Under-the-hood details

### Scripts Reference

- [Scripts README](scripts/README.md) - All available scripts and their purposes

### Performance on 16 GB Macs

- [14 - Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) - Optimization for memory-constrained systems

## Important Notes

1. **Order matters for fresh installs:** Patch CrossOver first, then create the bottle and install the Gryphline launcher from the patched app.

2. **GPTK4 is optional:** DXMT works without GPTK4, but GPTK4 significantly improves D3DMetal performance.

3. **Two copies of the game:** Having both direct launch and launcher-installed copies can cause conflicts. Use only one method.

4. **MacBook Air limitations:** Due to thermal constraints, MacBook Air is not recommended for this workload.

5. **Game updates:** Endfield updates can reset the renderer to DirectX 12, causing white screens. Always use DirectX 11 mode.

## Getting Help

If you encounter issues:
1. Check the [Troubleshooting](docs/troubleshooting.md) guide
2. Capture debug logs with `DEBUG=1 ./scripts/launch-endfield.sh`
3. Verify you're using the correct CrossOver version (26.3)
4. Ensure you're launching from the **patched** CrossOver (`CrossOver_Endfield_Patch.app`), not the stock one

---

**Enjoy playing Arknights: Endfield on your Apple Silicon Mac!** 🎮

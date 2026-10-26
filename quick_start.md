# Quick Start

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, building on the **dw-proton** project's anti-cheat patches.

> **⚠️ Important:** These patches are provided as-is. While they allow Endfield's anti-cheat to operate on macOS, you take on the risks associated with using this tool.

## System Requirements

### Minimum Hardware

- **Apple Silicon Mac** (M1/M2/M3/M4 series)
- **Active cooling** (MacBook Pro, Mac Studio, or Mac mini required)
- **24 GB+ RAM** recommended for optimal performance

### Software Requirements

- **macOS 15 (Sequoia)** or newer (tested on 27.0 and 26.5)
- **Rosetta 2** installed and active
- **CrossOver 26.3** (licensed from codeweavers.com)
- **Xcode Command Line Tools** (`xcode-select --install`)
- **Homebrew** (optional, for dependencies)

## Installation Steps

### 1. Clone the Repository

```bash
git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2. Build the Patched Wine

```bash

# Build all dependencies and the patched Wine (takes ~20-60 minutes)

./scripts/build-wine.sh all

# Or build step by step

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure Wine
./scripts/build-wine.sh build      # Build Wine
```bash

### 3. Deploy into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Optional: Install GPTK4 for better performance

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### 4. Create the Bottle

```bash

# Create the "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh
```bash

### 5. Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In the patched CrossOver app, go to **Arknights Endfield** → **Install Application into Bottle**
3. Or run:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

## Running the Game

### Method 1: Using the Launcher Script

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# With debug logging (lightweight - only Wine errors)

DEBUG=light ./scripts/launch-endfield.sh

# With full debug logging (heavy - full CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Method 2: Direct Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Method 3: Through the Launcher GUI

1. Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`)
2. Navigate to the **Arknights Endfield** bottle
3. Click **Start** to launch the Gryphline launcher
4. If the launcher crashes immediately, use the direct wine path instead (see Method 2)

## Graphics Configuration

### Recommended Settings

| Setting | Recommended Value | Notes |
|---------|------------------|-------|
| **Graphics Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance and compatibility |
| **Launch Flag** | `-force-d3d11` | Required for DX11 path |
| **Upscaler** | TAAU or AMD FSR3 | DLSS requires DXMT NGX fix |
| **MSync** | Enabled | Improves performance |
| **Resolution** | 1080p or 70-80% render scale | Balances performance and quality |

### Backend Selection

1. **DXMT (Recommended)**: DirectX 11 → Metal translation
  - Best performance on Apple Silicon
  - Requires `-force-d3d11` launch flag
  - Compatible with mods

2. **D3DMetal**: DirectX 11/12 → Metal
  - Works but slower than DXMT
  - GPTK4 upgrade available

3. **DXVK**: DirectX → Vulkan → MoltenVK
  - Heavy shader compilation
  - Not recommended for modding

## Performance Tips

### For Better Performance

1. **Close background applications** before launching
2. **Use `-force-d3d11`** launch flag
3. **Set in-game resolution** to 1080p or use 70-80% render scale
4. **Enable MSync** in bottle settings
5. **Quit browsers, Discord, and other heavy apps**

### For 16 GB Macs

1. **Lower texture quality** first
2. **Set resolution to 1080p** or use render scale
3. **Turn off volumetric fog/cloud**
4. **Use TAAU or FSR3** instead of DLSS (DXMT 0.80 limitation)

## Troubleshooting

### Common Issues

#### 1. "CrossOver.app is version X, expected 26.3"

- **Solution:** Install CrossOver 26.3 specifically
- **Reason:** Swapped modules must match Wine 11.0 ABI

#### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

- **Solution:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`
- **Reason:** The patched bundle's signature seal is missing or broken

#### 3. Game crashes with white screen

- **Solution:** Ensure `-force-d3d11` is in launch options
- **Reason:** DirectX 12 fails under CrossOver 26.3

#### 4. Launcher crashes immediately

- **Solution:** Use direct wine path instead of GUI Start button
- **Reason:** QtWebEngine renderer crashes under Rosetta

#### 5. ACE "driver error 13" returns

- **Solution:** Verify you're using the patched CrossOver app
- **Reason:** Stock CrossOver doesn't have anti-cheat fixes

### Debug Logging

```bash

# Lightweight debug (only Wine errors - cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy - full CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with specific channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+seh,+loaddll" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Related Documentation

- **[Installation Guide](docs/installation.md)** - Detailed step-by-step installation process
- **[Graphics Performance](docs/graphics-performance.md)** - Graphics backend optimization
- **[Troubleshooting](docs/troubleshooting.md)** - Common issues and solutions
- **[Technical Architecture](docs/technical.md)** - Under-the-hood technical details
- **[Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md)** - Optimization for memory-constrained systems
- **[NotProton Integration](docs/notproton.md)** - Running through Steam with NotProton

## Quick Reference Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh

# Direct launch with debug

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Support

For issues and support, refer to the troubleshooting documentation and check the project's GitHub issues for known problems and solutions.

# Requirements - Getting Started

## Overview

This page outlines all the hardware, software, and system requirements needed to run **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine compatibility solution. These requirements are based on extensive testing and real-world deployment experiences.

## System Requirements

### Hardware

| Component | Minimum Requirement | Recommended |
|-----------|-------------------|-------------|
| **Processor** | Apple Silicon (M-series) | M4 Pro or higher |
| **Memory** | 16 GB Unified Memory | 24 GB or more |
| **Storage** | 5 GB free space for build | 10 GB+ for optimal performance |
| **Graphics** | Apple Silicon GPU with Metal support | Integrated GPU (M4 Pro has 38-core GPU) |
| **Cooling** | Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) | **MacBook Air is OFF-LIMITS** |

> **⚠️ Critical Warning**: MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling. An actively cooled Mac is required for this workload.

## Operating System

- **macOS**: 15 (Sequoia) or newer
- **Tested on**: macOS 27.0, macOS 26.5, macOS 26.2
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)

## Software Requirements

### CrossOver

| Requirement | Details |
|-------------|---------|
| **Version** | **CrossOver 26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI) |
| **Source** | Licensed CrossOver from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Note** | Stock CrossOver 26.3 is required - other versions will not work |

### Development Tools

| Tool | Command | Purpose |
|------|---------|---------|
| **Xcode Command Line Tools** | `xcode-select --install` | Required for building Wine |
| **Homebrew** | `brew.sh` | Package manager for dependencies |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Required for x86_64 Wine |

### Build Dependencies

```bash

# Required Homebrew packages

brew install bison gnutls mingw-w64 meson pkg-config

# Note: bison must be ahead of system bison on PATH

# Check: which bison (should NOT be /usr/bin/bison)

```text

## Game Requirements

### The Game

- **Arknights: Endfield** (licensed copy)
- Must be installed via the Gryphline launcher into a CrossOver bottle
- The launcher is only needed for installation and updates

## Build & Development Requirements

### Build Environment

| Requirement | Details |
|-------------|---------|
| **Git** | For cloning the repository |
| **CMake/Meson** | Build system dependencies |
| **Compiler** | Xcode CLT (clang) or Homebrew LLVM |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10-60 minutes depending on hardware |

### Build Scripts

The project provides comprehensive build scripts:

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (all steps in one)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure Wine
./scripts/build-wine.sh build      # Build Wine
```yaml

## Optional Requirements

### GPTK4 (Highly Recommended)

> **Apple\'s GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it.

**Why GPTK4?**
- 120 FPS on Max settings (vs ~60 FPS without)
- ~50% less RAM usage
- Better shader translation and Metal 4 support

**Installation Steps:**

1. **Download from Apple**
  - Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Search for "Game Porting Toolkit"
  - Download **"Evaluation environment for Windows games 4.x"** DMG

2. **Mount and Apply**
   ```bash

# Mount the DMG

   hdiutil mount /path/to/GPTK4.dmg
   
# Apply to patched CrossOver copy

   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

3. **Alternative: Use the Patcher**
  - The FineWine Patcher.app can automatically install GPTK4
  - Mount the DMG and use the "GPTK4 / D3DMetal" option

### Additional Graphics Options

| Option | When to Use | Notes |
|--------|-------------|-------|
| **DXMT** | Best performance, lower RAM | Requires `-force-d3d11` flag |
| **D3DMetal** | Compatibility, older macOS | Built into CrossOver 26.3 |
| **DXVK** | Fallback option | Slower, no DLSS support |

## Environment Variables

Set these environment variables before running build scripts:

```bash

# Build script options

export MOD_CHAIN=1                    # Enable mod chain support
export MOD_BOTTLE="Arknights Endfield" # Bottle name
export MOD_CHAIN_MODE="path"          # "path" or "copy" mode

# Wine debug logging

export CX_LOG=1                      # Enable CrossOver logging
export WINEDEBUG="+ntoskrnl,+module,+seh"  # Wine debug channels
```text

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

**Problem**: The swap needs a matching Wine ABI.  
**Solution**: Install CrossOver 26.3 specifically.

### "CrossOver_Endfield_Patch is damaged and can\'t be opened"

**Problem**: The patched bundle's signature seal is missing or broken.  
**Solution**:
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal it
3. If manually edited files, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### "GRYPHLINK isn\'t listed in the bottle"

**Problem**: Launcher shortcuts weren\'t registered with CrossOver\'s menus.  
**Solution**: Re-register them: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install`

### "The launcher opens and then immediately closes"

**Problem**: The launcher\'s Chromium/QtWebEngine renderer crashes on the GUI path.  
**Solution**: Start it through the direct wine path instead:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Performance Recommendations

### For 16 GB Macs

Endfield fits but is memory-constrained. Use these settings:

```bash

# Recommended bottle settings for 16 GB Macs

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

**Performance Tips:**
- Close background applications before playing
- Use `-force-d3d11` launch flag
- Set in-game resolution to 1080p or use 70-80% render scale
- Lower texture quality first
- Turn off Volumetric Fog and Volumetric Cloud

### For Optimal Performance

1. **Close all background apps** (browsers, Discord, Creative Cloud, AI assistants)
2. **Use DXMT backend** with `-force-d3d11` for best performance
3. **Enable MSync** in bottle settings
4. **Install GPTK4** for maximum performance
5. **Use TAAU or AMD FSR3** for upscaling (DLSS has issues on stock DXMT)

## Quick Start Checklist

```bash

# 1. Install requirements

softwareupdate --install-rosetta --agree-to-license
xcode-select --install
brew install bison gnutls mingw-w64 meson pkg-config

# 2. Clone and build

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create bottle

./scripts/create-bottle.sh

# 5. Install game (using GUI or manual)

# - Download Gryphline launcher

# - Install into bottle via CrossOver GUI or wine command

# 6. Run game

./scripts/launch-endfield.sh
```bash

## Additional Resources

- [Installation Guide](installation.md) - Detailed step-by-step instructions
- [Graphics Performance](graphics-performance.md) - Backend selection and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep dive into how it works

## Support

For issues and troubleshooting, refer to the [Troubleshooting Guide](troubleshooting.md) and check the [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) for known problems and solutions.

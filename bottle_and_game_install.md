# Endfield_FineWine Installation Guide

## Overview

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This guide provides comprehensive installation instructions for various platforms and methods.

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation Methods](#installation-methods)
  - [Using the Patcher.app (Recommended)](#using-the-patcherapp-recommended)
  - [Manual Build and Installation](#manual-build-and-installation)
3. [Platform-Specific Instructions](#platform-specific-instructions)
4. [Dependency Installation](#dependency-installation)
5. [Verification Steps](#verification-steps)
6. [Troubleshooting](#troubleshooting)
7. [Additional Resources](#additional-resources)

---

## System Requirements

### Hardware

- **Mac**: Apple Silicon (M-series); Intel not supported
- **RAM**: Minimum 16 GB recommended (24 GB+ for optimal performance)
- **Cooling**: MacBook Air is OFF-LIMITS (no active cooling)

### Software

- **macOS**: 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew**: [brew.sh](https://brew.sh)

### Disk Space

- ~5 GB for build tree
- Build time: ~10 min on 10-core M4, longer on fewer cores

---

## Installation Methods

### Using the Patcher.app (Recommended)

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run the patcher to:
  - Build and deploy the patched Wine into CrossOver
  - Create a double-clickable `Arknights Endfield.app` launcher
  - Optionally install Apple's GPTK4 if mounted

```bash

# Download and run the patcher

# It handles all steps automatically

```bash

The patcher also creates `Arknights.Endfield.app.zip` — a double-clickable launcher alias you can drop next to the patched app.

### Manual Build and Installation

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step-by-step:

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile (~10-60 min)
```bash

#### Step 3: Deploy into CrossOver

```bash

# Automated deployment

./scripts/swap-into-crossover.sh

# This creates:

# - /Applications/CrossOver_Endfield_Patch.app

# - Double-clickable "Arknights Endfield.app" launcher

```bash

#### Step 4: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle with proper settings

./scripts/create-bottle.sh

# Or manually:

# 1. Create Windows 11 64-bit bottle named "Arknights Endfield"

# 2. Set Graphics -> D3DMetal, DLSS -> on, MSync -> on

```bash

#### Step 5: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver's GUI to install the launcher into the bottle:
  - CrossOver -> Arknights Endfield -> Install Application into Bottle
  - Or use command line:
   
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```javascript

3. Log in and let the launcher download the game

#### Step 6: Launch the Game

```bash

# Double-click the created launcher app

open /Applications/CrossOver_Endfield_Patch.app

# Or launch directly with DX11:

./scripts/launch-endfield.sh

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Platform-Specific Instructions

### macOS (Apple Silicon)

1. **Install Rosetta 2**:
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

2. **Install Xcode Command Line Tools**:
```bash
xcode-select --install
```bash

3. **Install Homebrew** (if not already installed):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

4. **Install dependencies**:
```bash
brew install bison mingw-w64 meson pkg-config
```bash

5. **Follow the manual build steps above**

### Linux

While the primary focus is macOS, the build process can be adapted:

```bash

# Install dependencies (Ubuntu/Debian example)

sudo apt update
sudo apt install build-essential git mingw-w64 bison flex pkg-config

# Clone and build

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all
```yaml

Note: Linux support is experimental and may require additional configuration.

### Windows

Windows support is not officially provided. The project is specifically designed for macOS with Apple Silicon.

---

## Dependency Installation

### Homebrew Dependencies (macOS)

```bash

# Core build tools

brew install bison mingw-w64 meson pkg-config

# Additional dependencies

brew install freetype gnutls molten-vk sdl2
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### CrossOver Installation

1. Purchase and download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Install it normally on your system

### Optional: Apple GPTK4

For best performance, install Apple's Game Porting Toolkit 4:

1. Download from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG and point the patcher to it:
```bash
GPTK_DIR="/Volumes/Apple Game Porting Toolkit 4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

---

## Verification Steps

### 1. Verify CrossOver Installation

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should output: wine-11.0 (or similar)

```bash

### 2. Verify Patched Application

```bash

# Check if the patched app exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### 3. Verify Bottle Creation

```bash

# Check if bottle exists

ls -la ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/
```bash

### 4. Test Game Launch

```bash

# Run with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Check for successful launch

# Look for: "using d3dmetal as the graphics backend"

```html

### 5. Verify Graphics Backend

In the CrossOver bottle settings:
- Graphics -> D3DMetal or DXMT
- DLSS -> on (for D3DMetal)
- MSync -> on

---

## Troubleshooting

### Common Issues

#### 1. "CrossOver.app is version X, expected 26.3"

**Solution**: Install CrossOver 26.3 specifically. The swap needs a matching Wine ABI.

```bash

# Download CrossOver 26.3 from codeweavers.com

# Uninstall current version and install 26.3

```bash

#### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**: The patched bundle's signature seal is missing or broken.

```bash

# Click Cancel (not Move to Trash)

# Re-run the swap script

./scripts/swap-into-crossover.sh

# Or manually re-seal:

codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
```bash

#### 3. ACE "driver error 13" comes back

**Solution**: Verify the patched modules are loading correctly.

```bash

# Check if patched modules exist

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Should see:

# - x86_64-unix/ntdll.so (with Rosetta fixes)

# - x86_64-windows/kernel32.dll (with int3 spoof)

# - x86_64-windows/ntoskrnl.exe (with em-backports)

```bash

#### 4. Gryphline launcher opens and closes immediately

**Solution**: Use the direct wine path instead of the CrossOver GUI's Start button.

```bash

# Double-click the created "Arknights Endfield.app" launcher

# Or use the script:

./scripts/launch-endfield.sh
```bash

#### 5. Game stopped launching after update

**Solution**: Check for new ACE-CORE driver requirements.

```bash

# Capture failure log

./scripts/01-capture-failure.sh

# Look for: err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0

# This indicates ACE-CORE regression - see docs/14-ace-core-regression.md

```bash

#### 6. Black screen with DX11

**Solution**: Ensure you're using DirectX 11 mode.

```bash

# In Gryphline launcher:

# Dropdown next to Start -> "Launch with DirectX 11"

# Or add -force-d3d11 flag:

./scripts/launch-endfield.sh
```python

#### 7. Vulkan mode issues

**Solution**: Vulkan is experimental. Use DX11 for best results.

```bash

# Delete Vulkan pipeline cache if corrupted

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

#### 8. High memory usage on 16GB Macs

**Solution**: See performance documentation.

```bash

# Monitor memory usage

memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem

# Reduce in-game settings:

# - Texture Quality: Medium or Low

# - Resolution: 1080p or lower

# - Use TAAU or FSR3 instead of DLSS (with stock DXMT)

```bash

### Debug Logging

To capture detailed logs for troubleshooting:

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug log

DEBUG=1 ./scripts/launch-endfield.sh

# Specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/launch-endfield.sh
```text

---

## Additional Resources

### Documentation

- [Installation Guide](docs/installation.md) - Detailed installation steps
- [Performance Guide](docs/performance.md) - Hardware specs and optimization tips
- [Troubleshooting Guide](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](docs/technical.md) - Under-the-hood explanations
- [Graphics Performance](docs/graphics-performance.md) - D3DMetal, DXMT, GPTK4

### Scripts Reference

All scripts are located in the `scripts/` directory:

- `build-wine.sh` - Build the patched Wine
- `swap-into-crossover.sh` - Deploy to CrossOver
- `create-bottle.sh` - Create game bottle
- `launch-endfield.sh` - Launch the game
- `01-capture-failure.sh` - Capture debug logs

### Community and Support

- [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) - Report bugs
- [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions) - Community support
- [YouTube Tutorial](https://www.youtube.com/watch?v=baokvOArBKc) - Video guide

### Related Projects

- [dw-proton](https://dawn.wine/) - Linux ACE patches
- [CXPatcher](https://github.com/italomandara/CXPatcher) - Graphics backend upgrades
- [Procyon](https://github.com/italomandara/Procyon) - GPTK4 integration tool

---

## License

- **Scripts and documentation**: [MIT](LICENSE)
- **Patches**: [LGPL-2.1-or-later](patches/README.md)
- **Built artifacts**: See [patcher-app/README.md](patcher-app/README.md) for licensing details

For questions or support, please open an issue on the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine).

# Endfield_FineWine Installation Guide

This document provides comprehensive instructions for installing and running **Arknights: Endfield** on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine solution.

## Overview

Endfield_FineWine provides patches to CrossOver's Wine implementation to enable Arknights: Endfield to run on Apple Silicon macOS. The solution addresses:
- VMProtect/TenProtect protector issues via Rosetta 2 signal handling fixes
- ACE anti-cheat compatibility through ntoskrnl.exe backports and dispatcher spoofing
- Graphics translation optimization via D3DMetal/DXMT pathways

> **Important**: This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must bring your own licensed copies of each.

## System Requirements

### Hardware

- **Apple Silicon Mac** (M-series chip required)
- **Intel Macs are NOT supported**
- **Actively cooled Mac required** (MacBook Pro, Mac Studio, Mac mini, iMac)
- **MacBook Air is NOT supported** (no active cooling leads to thermal throttling)

### Software

- **macOS 15 (Sequoia) or newer** (tested on 26.5 and 27.0)
- **Rosetta 2** (required for x86_64 translation)
- **CrossOver 26.3** (licensed version from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Xcode Command Line Tools** (`xcode-select --install`)
- **Homebrew** ([brew.sh](https://brew.sh))
- **Licensed Arknights: Endfield** (to be installed via Gryphline launcher)

### Disk Space & Time

- ~5 GB for build tree
- Build time: ~10-60 minutes depending on hardware (faster on M4 Pro/M3 Pro)

## Installation Methods

### Method 1: Using FineWine Patcher.app (Recommended for Most Users)

The FineWine Patcher.app provides a graphical interface to automate the entire process.

#### Steps:

1. **Download the latest release**
  - Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `FineWine Patcher.app.zip`
  - Extract and move `FineWine Patcher.app` to your `/Applications` folder

2. **Prepare prerequisites**
   ```bash

# Install Rosetta 2 (if not already installed)

   softwareupdate --install-rosetta --agree-to-license
   
# Install Xcode CLI tools

   xcode-select --install
   
# Install Homebrew (if not already installed)

   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

3. **Run the Patcher**
  - Launch `FineWine Patcher.app` from `/Applications`
  - The app will guide you through:
    - Checking system requirements
    - Building patched Wine (if needed)
    - Creating patched CrossOver bundle
    - Setting up the game bottle
    - Creating launchers

4. **Install the game**
  - Use the created `Arknights Endfield.app` launcher to open the Gryphline launcher
  - Install Arknights: Endfield through the Gryphline launcher into the bottle
  - Log in and let the launcher download the game

5. **Play**
  - Use `Arknights Endfield.app` to launch the Gryphline launcher
  - Click "Start" in the launcher to begin playing
  - **OR** use `scripts/launch-endfield.sh` to launch the game directly (bypassing launcher)

### Method 2: Manual Build and Installation (For Advanced Users)

For users who prefer full control or want to audit the process.

#### Prerequisites Installation

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode CLI tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config
```bash

#### Build and Install Process

```bash

# 1. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Build the patched Wine

# Option A: One-command build (recommended)

./scripts/build-wine.sh all

# Option B: Step-by-step build (for debugging)

./scripts/build-wine.sh deps    # Install dependencies
./scripts/build-wine.sh fetch   # Download Wine source
./scripts/build-wine.sh apply   # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build   # Compile Wine

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# This creates /Applications/CrossOver_Endfield_Patch.app and Arknights Endfield.app

# 4. Create the game bottle

./scripts/create-bottle.sh

# Creates "Arknights Endfield" bottle with proper settings

# 5. Install the game

# Open the Gryphline launcher using the created alias:

open /Applications/CrossOver_Endfield_Patch.app

# Then use the launcher to install Arknights: Endfield into the bottle

# Or launch directly:

./scripts/launch-endfield.sh
```yaml

## Post-Installation Configuration

### Graphics Settings

For optimal performance:
1. Launch the game via the Gryphline launcher
2. In the launcher dropdown next to "Start", select **"Launch with DirectX 11"**
  - **OR** add `-force-d3d11` to launch arguments
3. **Do NOT enable NVIDIA DLSS** - it causes black screens under DXMT
4. Use **TAAU** or **AMD FSR3** for upscaling instead

### Bottle Configuration

The `create-bottle.sh` script configures:
- Windows 11 64-bit bottle
- D3DMetal backend with DLSS and MSync enabled
- These settings can be modified in CrossOver → Bottle → Advanced Settings

## Verification Steps

After installation, verify your setup is working correctly:

1. **Check the patched CrossOver launches**
   ```bash

# Should launch without "damaged" errors

   open /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Verify module replacement**
   ```bash

# Check that patched modules are in place

   ls -l "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
   ls -l "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"
   ls -l "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
```text

3. **Test game launch**
  - Use `Arknights Endfield.app` to launch the Gryphline launcher
  - Click "Start" to launch the game
  - You should reach the login screen without crashes

4. **Check logs for errors**
  - Successful launch should not show:
    - `err:ntoskrnl:KeBugCheckEx 65636157` (ACE-CORE issue)
    - `err:virtual:virtual_setup_exception stack overflow` (protector issue)
    - `err:module:import_dll` errors for ntoskrnl functions

## Troubleshooting

### Common Issues and Solutions

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause**: Broken code signature seal  
**Solution**:
```bash

# Re-seal the bundle

./scripts/swap-into-crossover.sh

# Or manually:

codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
```bash

#### ACE "driver error 13"

**Cause**: Patched ntoskrnl.exe not loading  
**Solution**:
1. Verify you're launching the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`)
2. Check that the swap completed successfully:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. Ensure Rosetta 2 is installed:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

#### Launcher crashes immediately (QtWebEngine issue)

**Cause**: Known issue with Gryphline launcher's Chromium renderer under Wine  
**Solution**: Use the direct launch method:
```bash

# Launch game directly (bypasses launcher)

./scripts/launch-endfield.sh

# Or double-click the "Arknights Endfield.app" alias

```sql

#### White/blank screen after game update

**Cause**: Game reset renderer to Vulkan/DX12  
**Solution**:
1. In Gryphline launcher, click dropdown next to "Start"
2. Select **"Launch with DirectX 11"**
3. **OR** add `-force-d3d11` to launch arguments
4. **Do NOT** enable NVIDIA DLSS - use TAAU or FSR3 instead

#### "Cannot load DXIL conversion library"

**Cause**: Attempting to run in DirectX 12 mode  
**Solution**: Force DirectX 11 as described above

#### Performance issues on 16GB Macs

**Cause**: Memory pressure from unified architecture  
**Solution**:
1. Quit background applications (browsers, Discord, etc.)
2. Lower in-game settings:
  - Texture Quality: Medium or Low
  - Shadow Quality: Very Low
  - Scene/Ambient Details: Low
  - Vegetation Density: Low
3. Consider using `-force-d3d11` and TAAU/FSR3
4. See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) for detailed guidance

#### Game freezes with sound still playing

**Cause**: Memory pressure freeze on limited RAM systems  
**Solution**:
1. Force-quit the game
2. Free up memory (quit background apps)
3. Relaunch
4. Lower texture quality settings first

## Advanced Options

### Enabling GPTK4 (Game Porting Toolkit 4)

For improved performance (optional but recommended):

1. Download GPTK4 from Apple:
  - Visit [developer.apple.com/games/game-porting-toolkit/](https://developer.apple.com/games/game-porting-toolkit/)
  - Download "Evaluation environment for Windows games 4.x" DMG
  - Mount the DMG

2. Apply to your patched CrossOver:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
   Replace `<mounted GPTK volume>` with the actual volume name (check with `ls /Volumes/`)

### Custom Launch Arguments

Modify launch behavior using environment variables:

```bash

# Launch with custom graphics arguments

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh

# Enable debug logging

DEBUG=1 ./scripts/launch-endfield.sh  # Full CrossOver log
DEBUG=light ./scripts/launch-endfield.sh  # Wine errors only

# Capture failure logs for troubleshooting

./scripts/01-capture-failure.sh
```bash

### Mod Support (EFMI/XXMI)

To enable 3DMigoto mods:

```bash

# Enable mod chain support during build

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh

# Or use the Patcher app's "Mod chain (EFMI)" option

```sql

See [mod-injection/08-patcher-integration-plan.md](docs/mod-injection/08-patcher-integration-plan.md) for details.

## Related Documentation

- [Full Installation Guide](docs/installation.md) - Detailed build/deploy process
- [Graphics Performance Guide](docs/graphics-performance.md) - Backend selection and optimization
- [Troubleshooting Guide](docs/troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](docs/technical.md) - Deep dive into how it works
- [Scripts Reference](docs/scripts/README.md) - All available helper scripts
- [Patcher App Guide](docs/patcher-app/README.md) - Using the FineWine Patcher.app

## License and Ethics

- **Scripts and documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **Important**: This project provides compatibility patches only. It does:
  - Not bypass anti-cheat
  - Not modify game logic
  - Not provide in-game advantages
  - Not circumvent DRM
- Running in unsupported configurations may violate the game's Terms of Service - use at your own risk
- See [LICENSE](LICENSE) for full details

## Getting Help

If you encounter issues not covered in this guide:

1. Check the [Troubleshooting Guide](docs/troubleshooting.md)
2. Search existing [Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
3. Capture logs for bug reports:
   ```bash
   ./scripts/01-capture-failure.sh
```bash
4. Open a new issue with:
  - Your Mac model and macOS version
  - CrossOver version
  - Detailed steps to reproduce
  - Relevant log snippets from `~/endfield-debug/`

---

**Last updated**: Refer to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) for the latest version information.  
**Happy gaming!** 🍷

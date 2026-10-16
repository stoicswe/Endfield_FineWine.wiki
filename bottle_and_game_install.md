# Endfield_FineWine Installation Guide

This document provides comprehensive instructions for installing and running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine solution.

## Table of Contents

- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Method 1: Using the Patcher.app (Recommended)](#method-1-using-the-patcherapp-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
- [Dependency Installation](#dependency-installation)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series chip); Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically (licensed version from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Development Tools** | Xcode Command Line Tools (`xcode-select --install`) and [Homebrew](https://brew.sh) |
| **Disk Space** | ~5 GB for the build tree |
| **Time** | Build process takes approximately 20-60 minutes depending on hardware |
| **Game** | A licensed copy of Arknights: Endfield (to be installed via Gryphline launcher) |
| **GPTK4** *(Highly Recommended)* | Apple's Game Porting Toolkit 4 for optimal performance (120 FPS, ~50% less RAM usage) |

> **⚠️ Important Notes**
> - MacBook Air models are **OFF-LIMITS** due to lack of active cooling
> - Expect ~90°C thermals under sustained load on actively cooled machines
> - Performance is CPU + RAM bound, not GPU bound
> - Do **NOT** enable NVIDIA DLSS in-game settings (causes black screen under DXMT)

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

The easiest installation method uses the pre-built Patcher.app available in the releases.

1. **Download the latest release**
  - Go to the [Endfield_FineWine releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `Endfield_FineWine.zip` asset
  - Extract the zip file

2. **Run the Patcher**
  - Launch `Endfield_FineWine.app` from the extracted folder
  - The patcher will:
    - Build the patched Wine components
    - Create a patched CrossOver copy (`CrossOver_Endfield_Patch.app`)
    - Generate a double-clickable `Arknights Endfield.app` launcher
    - Optionally install GPTK4 if you provide the GPTK4 DMG

3. **Install the Game**
  - Double-click the generated `Arknights Endfield.app` launcher
  - This opens the Gryphline launcher through the direct wine path
  - Install Arknights: Endfield via the Gryphline launcher (download from [endfield.gryphline.com](https://endfield.gryphline.com))
  - Log in and let the launcher download the game

4. **Play the Game**
  - Use the `Arknights Endfield.app` launcher to start the game
  - For direct game launch (bypassing the launcher): use `./scripts/launch-endfield.sh`

### Method 2: Manual Build and Installation

For users who prefer to build from source or need customization.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config
```bash

#### Step 3: Build the Patched Wine

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile Wine
```bash

#### Step 4: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
- Creates a copy of CrossOver as `CrossOver_Endfield_Patch.app`
- Swaps in the patched Wine modules
- Adds required rpath for D3DMetal compatibility
- Re-signs the bundle for macOS Gatekeeper
- Creates the `Arknights Endfield.app` launcher

#### Step 5: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash
This creates a Windows 11 64-bit bottle named "Arknights Endfield" with:
- D3DMetal backend
- DLSS enabled
- MSync enabled

#### Step 6: Install the Game

1. Launch the patched CrossOver: `open /Applications/CrossOver_Endfield_Patch.app`
2. Install the Gryphline launcher:
  - Download from [endfield.gryphline.com](https://endfield.gryphline.com)
  - Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or run: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
3. Log in to the launcher and let it download the game

#### Step 7: Launch the Game

- **Recommended**: Double-click the `Arknights Endfield.app` launcher (created next to the patched CrossOver)
- **Direct game launch** (once installed): `./scripts/launch-endfield.sh`
- **Alternative**: Launch via CrossOver GUI → Arknights Endfield bottle → Start button (note: launcher Chromium may crash; use the direct path instead)

## Dependency Installation

### macOS Specific Dependencies

#### Rosetta 2 Installation

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

#### Xcode Command Line Tools

```bash
xcode-select --install
```bash

#### Homebrew Installation

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

#### Required Build Dependencies

```bash
brew install bison mingw-w64 meson pkg-config
```bash

#### Optional: GPTK4 for Enhanced Performance

1. Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG
3. During patching, specify the GPTK directory:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
   Or copy the contents to `~/Downloads/GPTK_4/redist/lib/external` for automatic detection

## Verification Steps

After installation, verify your setup with these checks:

1. **Verify Patched CrossOver Launches**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash
   Should open without "damaged" or "unidentified developer" errors

2. **Verify Bottle Creation**
  - Check for `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/`
  - Verify `cxbottle.conf` contains:
```text
     "CX_GRAPHICS_BACKEND" = "d3dmetal"
     "WINEMSYNC" = "1"
```text

3. **Verify Game Files Exist**
  - Check for `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe`

4. **Test Launch**
  - Double-click `Arknights Endfield.app`
  - Should launch Gryphline launcher without crashing
  - Log in and start a game session

5. **Check Performance Indicators** (while playing)
  - Press `F3` in-game to show FPS counter
  - Target: ~120 FPS on M4 Pro with Max settings using DXMT + `-force-d3d11`
  - RAM usage: ~8-12 GB (vs ~16 GB without GPTK4/DXMT optimization)

## Troubleshooting

### Common Installation Issues

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause**: Broken code signature seal on the patched application
**Solution**:
```bash

# Re-seal the application

./scripts/swap-into-crossover.sh

# Or manually:

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```text

#### Issue: Game shows white/blank screen

**Cause**: Game defaulting to Vulkan/DX12 instead of DirectX 11
**Solution**:
1. Launch via `Arknights Endfield.app` launcher (uses direct wine path)
2. In Gryphline launcher: Click dropdown next to Start → "Launch with DirectX 11"
3. Or add `-force-d3d11` launch argument
4. **Never** enable NVIDIA DLSS in-game settings (causes black screen under DXMT)

#### Issue: ACE "driver error 13" or similar anti-cheat errors

**Cause**: Patched Wine modules not loading correctly
**Solution**:
1. Verify you're launching the *patched* CrossOver (`CrossOver_Endfield_Patch.app`)
2. Check that the swap script completed successfully
3. Verify the patched modules exist:
   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

#### Issue: Launcher crashes immediately when started from CrossOver GUI

**Cause**: Chromium/QtWebEngine renderer incompatibility in CrossOver's Start path
**Solution**: **Always** use the `Arknights Endfield.app` launcher (direct wine path) instead of the CrossOver GUI Start button

#### Issue: Poor performance or frequent stuttering

**Cause**: Memory pressure or incorrect graphics settings
**Solutions**:
1. Quit background applications (browsers, Discord, etc.)
2. Use DXMT backend with `-force-d3d11`:
  - In Gryphline launcher: Dropdown next to Start → "Launch with DirectX 11"
  - Or use `./scripts/launch-endfield.sh`
3. Set in-game resolution to 1080p or use 70-80% render scale
4. Enable MSync in bottle settings (enabled by default via `create-bottle.sh`)
5. **Do NOT** enable NVIDIA DLSS - use TAAU or AMD FSR3 instead

#### Issue: Build fails during dependency step

**Cause**: Missing or outdated build tools
**Solutions**:
1. Update Homebrew: `brew update && brew upgrade`
2. Reinstall dependencies: `brew reinstall bison mingw-w64 meson pkg-config`
3. Ensure bison is version ≥3.0 and ahead of system bison in PATH:
   ```bash
   brew install bison
   echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   which bison  # Should show /opt/homebrew/opt/bison/bin/bison
```bash

### Performance-Specific Troubleshooting

#### Memory Pressure Freeze (16GB Macs)

**Symptoms**: Game freezes with sound continuing, high swap usage
**Solutions**:
1. Quit all non-essential applications before launching
2. Lower Texture Quality to Medium or Low in-game settings
3. Avoid large open areas until settings are adjusted
4. Monitor swap usage: `sysctl vm.swapusage`

#### Thermal Throttling

**Symptoms**: Performance drops over time, fans at maximum
**Solutions**:
1. Ensure adequate ventilation
2. Use on hard surface (not soft surfaces like beds/couches)
3. Consider external cooling solution for extended sessions
4. Take breaks to allow cooling

## Related Documentation

- [Quick Start Guide](../README.md#quick-start) - Overview of installation methods
- [Graphics Performance Guide](graphics-performance.md) - Backend selection and optimization
- [Troubleshooting Guide](troubleshooting.md) - Detailed solutions for common issues
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Optimizations for memory-constrained systems
- [Technical Architecture](technical.md) - Deep dive into how the solution works
- [Scripts Reference](../scripts/README.md) - Documentation for all helper scripts
- [Patcher App Guide](../patcher-app/README.md) - Information about the GUI installer

## Support

If you encounter issues not covered in this guide:
1. Check the [Troubleshooting Guide](troubleshooting.md)
2. Search existing [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
3. Create a new issue with:
  - Your Mac model and macOS version
  - CrossOver version
  - Detailed steps to reproduce
  - Relevant log files (use `./scripts/01-capture-failure.sh` for debugging)
  - Any error messages encountered

> **⚠️ Legal and Ethical Notice**: This tool provides compatibility patches only. You must own licensed copies of CrossOver and Arknights: Endfield. Using this tool may violate the game's Terms of Service; proceed at your own risk. See [LICENSE](LICENSE) for details.

---
*Last updated: September 2026*  
*For the most current information, always refer to the [official repository](https://github.com/stoicswe/Endfield_FineWine)*

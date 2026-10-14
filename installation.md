# Endfield_FineWine Installation Guide

This document provides comprehensive instructions for installing and configuring Endfield_FineWine to run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine build.

## Overview

Endfield_FineWine provides patches to CrossOver Wine that enable Arknights: Endfield to run on Apple Silicon macOS by addressing:
- VMProtect/TenProtect protector issues via Rosetta 2 signal handling fixes
- ACE (Anti-Cheat Expert) anti-cheat compatibility through kernel function backports
- Graphics translation optimization for Apple Silicon

> **Important**: This project only provides patches and scripts. You must supply your own licensed copies of:
> - CrossOver 26.3 (from [codeweavers.com](https://www.codeweavers.com/crossover))
> - Arknights: Endfield (via the Gryphline launcher)
> - Apple's Game Porting Toolkit 4 (optional, for enhanced performance)

## System Requirements

| Component | Requirement | Details |
|-----------|-------------|---------|
| **Hardware** | Apple Silicon (M-series) | Intel Macs are **not supported** |
| **Operating System** | macOS 15 (Sequoia) or newer | Tested on 26.5 and 27.0 |
| **Rosetta 2** | Required | Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | Must match the Wine ABI version used in the build |
| **Development Tools** | Xcode Command Line Tools | Install via: `xcode-select --install` |
| **Package Manager** | Homebrew | [Installation instructions](https://brew.sh) |
| **Disk Space** | ~5 GB | For build tree and dependencies |
| **Build Time** | ~10-60 minutes | Depending on your Mac's specifications |

> **Warning**: MacBook Air models are **not recommended** due to lack of active cooling. Sustained gameplay may cause thermal throttling and performance issues.

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

The easiest installation method uses the pre-built Patcher.app available in the releases.

1. **Download the Patcher**
  - Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `Endfield_FineWine.dmg` or `FineWine Patcher.app.zip`

2. **Install the Patcher**
  - Open the downloaded DMG or extract the ZIP
  - Drag `FineWine Patcher.app` to your `/Applications` folder

3. **Run the Patcher**
  - Launch `FineWine Patcher.app` from your Applications folder
  - Follow the on-screen instructions:
    - The patcher will automatically detect your CrossOver installation
    - Optionally provide a GPTK4 DMG for enhanced graphics performance
    - The patcher will build and deploy the patched Wine modules
    - Create the Arknights Endfield bottle
    - Guide you through installing the Gryphline launcher

4. **Launch the Game**
  - Open `/Applications/CrossOver_Endfield_Patch.app` (not the standard CrossOver app)
  - Select the "Arknights Endfield" bottle
  - Launch GRYPHLINK and use the dropdown next to Start → "Launch with DirectX 11"

### Method 2: Manual Build and Installation

For users who prefer to build from source or need customization.

#### Step 1: Install Prerequisites

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config
```bash

#### Step 2: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 3: Build the Patched Wine

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or build step-by-step for debugging:

./scripts/build-wine.sh deps    # Install dependencies
./scripts/build-wine.sh fetch   # Download Wine source
./scripts/build-wine.sh apply   # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build   # Compile Wine
```bash

#### Step 4: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Creates a copy of your CrossOver installation
2. Swaps in the 3 patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. Adds the required rpath for D3DMetal compatibility
4. Re-signs the bundle for macOS security
5. Places the result at `/Applications/CrossOver_Endfield_Patch.app`

#### Step 5: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle named "Arknights Endfield" with:
- D3DMetal graphics backend
- DLSS and MSync enabled
- Proper configuration for the Gryphline launcher

#### Step 6: Install the Game

1. Launch `/Applications/CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Choose "Install Application into Bottle" from the CrossOver menu
4. Install the Gryphline launcher (download from [endfield.gryphline.com](https://endfield.gryphline.com))
5. Launch the launcher and let it download the game

#### Step 7: Launch the Game

**Recommended method (via launcher):**
1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Double-click GRYPHLINK
4. Use the dropdown next to Start → "Launch with DirectX 11"

**Alternative method (direct launch):**
```bash
./scripts/launch-endfield.sh
```bash
Or manually:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Platform-Specific Instructions

### macOS (Apple Silicon Only)

This project **only supports Apple Silicon Macs** (M1, M2, M3, M4 series). Intel Macs are not supported due to the Rosetta 2-specific patches.

#### Initial Setup

```bash

# Enable Rosetta 2 (one-time setup)

softwareupdate --install-rosetta --agree-to-license

# Verify Rosetta 2 is installed

pgrep oahd  # Should return a process ID if Rosetta 2 is available
```text

#### CrossOver Installation

1. Purchase and download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Install CrossOver by dragging it to your Applications folder
3. **Do not launch CrossOver yet** - wait until after patching

#### Optional: Install GPTK4 for Enhanced Performance

For best performance (120 FPS on M4 Pro), install Apple's Game Porting Toolkit 4:

1. Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG (it will appear in `/Volumes/`)
3. During patching (either via Patcher.app or manual build), specify the GPTK location:
   ```bash

# Using Patcher.app: Click "Choose GPTK4 DMG" and select the mounted volume

# Using manual build:

   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Dependency Installation Details

### Homebrew Packages

| Package | Purpose | Installation Command |
|---------|---------|----------------------|
| bison | Parser generator (version ≥3.0 required) | `brew install bison` |
| mingw-w64 | Minimalist GNU for Windows (cross-compiler) | `brew install mingw-w64` |
| meson | Build system | `brew install meson` |
| pkg-config | Helper tool for compiling applications | `brew install pkg-config` |

> **Note**: Ensure your Homebrew bison takes precedence over the system version:
> ```bash
> echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
> source ~/.zshrc
> ```

### Verifying Dependencies

```bash

# Check bison version (must be ≥3.0)

bison --version

# Verify all dependencies are in PATH

which bison mingw-w64 meson pkg-config
```bash

## Verification Steps

After installation, verify your setup is working correctly:

### 1. Verify Patched CrossOver Launches

```bash

# Should open the patched CrossOver interface

open /Applications/CrossOver_Endfield_Patch.app
```bash

### 2. Verify Bottle Creation

```bash

# Should show your Arknights Endfield bottle

ls ~/Library/Application\ Support/CrossOver/Bottles/
```bash

### 3. Verify Module Replacement

```bash

# Check that patched modules are in place

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 4. Verify Game Launch

1. Launch the game using one of the methods above
2. You should see:
  - The Gryphline launcher window
  - Ability to log in to your account
  - Game loading screen progressing past the protector checks
  - Main menu or gameplay screen

### 5. Check for Anti-Cheat Errors

If the ACE anti-cheat is working correctly, you should **not** see:
- "Driver error 13" messages
- Immediate crashes after launching
- ACE service failures in logs

## Troubleshooting

### Common Installation Issues

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause**: The bundle's code signature was broken during the patching process.

**Solution**:
```bash

# Re-seal the application bundle

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app" && echo "Verified successfully"
```bash

#### Issue: ACE "driver error 13" appears

**Cause**: The patched ntoskrnl.exe or ntdll.so modules aren't loading properly.

**Solution**:
1. Verify you launched the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), not the standard one
2. Re-run the swap script:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. Ensure CrossOver 26.3 is installed (check via `CrossOver.app/Contents/Info.plist`)

#### Issue: White/blank screen after game update

**Cause**: The game reset its renderer to Vulkan or DirectX 12.

**Solution**:
1. Launch via the Gryphline launcher
2. Use the dropdown next to Start → "Launch with DirectX 11"
3. Or add `-force-d3d11` to the launch parameters

#### Issue: Vulkan mode black screen after changing FPS/V-Sync

**Cause**: MoltenVK swapchain recreation issue.

**Solution**:
1. Stop the game:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. Either:
  - Upgrade to MoltenVK 1.4.2+: `brew install molten-vk`
  - Or switch to DirectX 11 mode as described above

#### Issue: Performance issues on 16GB Macs

**Cause**: Memory pressure from unified memory architecture.

**Solution**:
1. Quit all background applications before launching
2. In-game settings:
  - Texture Quality: Medium or Low
  - Resolution: 1080p or lower render scale (70-80%)
  - Disable Volumetric Fog and Clouds
  - Set Shadow Quality to Very Low
3. Use TAAU or FSR3 for upscaling (avoid DLSS in DXMT mode)

## Related Documentation

- [Performance Guide](docs/performance.md) - Hardware specs, FPS targets, and optimization tips
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison and configuration details
- [Troubleshooting Guide](docs/troubleshooting.md) - Comprehensive list of common issues and solutions
- [16GB Mac Performance](docs/14-performance-on-16gb-macs.md) - Specific guidance for memory-constrained systems
- [Technical Architecture](docs/technical.md) - Deep dive into how the patches work under the hood
- [Modding Support](mod-injection/README.md) - Information about using XXMI Launcher/EFMI mods

## License and Legal

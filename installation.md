# Endfield_FineWine - Comprehensive Installation Documentation

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine build. This project solves the "Installs, Will Not Run" issue by providing anti-cheat compatibility patches and graphics translation layers.

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The easiest installation method is using the dedicated FineWine Patcher application.

#### Prerequisites

- Licensed CrossOver 26.3 installed from [codeweavers.com](https://www.codeweavers.com/crossover)
- Apple Silicon Mac with macOS 15+ (Sequoia) or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)

#### Installation Steps

1. **Download the Patcher**
   ```bash

# Download the latest FineWine Patcher from releases

# https://github.com/stoicswe/Endfield_FineWine/releases

```bash

2. **Launch the Patcher**
   ```bash
   open /path/to/FineWine_Patcher.app
```bash

3. **Choose Installation Method**
  - **Automated Setup**: Complete fresh install with GPTK4 option
  - **Create Patched Copy**: Only creates the patched CrossOver

4. **Follow the GUI Instructions**
  - Mount Apple's GPTK DMG if using GPTK4
  - Download and install the Gryphline launcher
  - Configure bottle settings (Windows 11 64-bit, D3DMetal, MetalFX, MSync)
  - Create the bottle and start the game installer

### Method 2: Manual Build and Installation (Advanced)

For users who prefer full control or need to audit the build process.

#### System Requirements Check

```bash

# Check macOS version

sw_vers -productVersion

# Verify Apple Silicon

uname -m

# Check Rosetta 2

sysctl hw.optional.rosetta
```bash

#### Step 1: Clone and Build the Project

```bash

# Clone the repository

git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# This builds:

# - Dependencies (Homebrew packages)

# - Patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)

# - CrossOver integration scripts

```bash

#### Step 2: Deploy into CrossOver

```bash

# Deploy patched modules into CrossOver

./scripts/swap-into-crossover.sh

# This creates:

# /Applications/CrossOver_Endfield_Patch.app

# With patched Wine modules and re-signed bundle

```bash

#### Step 3: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# Configure:

# - Windows 11 64-bit

# - D3DMetal backend

# - DLSS (MetalFX) enabled

# - MSync enabled

```bash

#### Step 4: Install the Game

```bash

# Download the Gryphline launcher

# Install into the bottle using CrossOver GUI

# OR via command line:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "~/Downloads/GRYPHLINK_<version>.exe"
```bash

### Method 3: Docker (Not Recommended)

While Docker is possible, it's not recommended due to:
- Rosetta 2 limitations in Docker containers
- Graphics translation challenges
- Anti-cheat detection differences

## Platform-Specific Instructions

### macOS Instructions (Primary Platform)

#### macOS Setup Checklist

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

brew.sh

# 4. Verify build environment

which clang
which make
which git
which brew
```text

#### macOS-Specific Considerations

- **Metal Framework**: macOS provides D3DMetal through Apple's Game Porting Toolkit
- **Graphics Backend**: DXMT is the primary backend, D3DMetal is secondary
- **Anti-Cheat**: Requires Rosetta 2 for x86_64 Wine builds
- **Code Signing**: All patched binaries require ad-hoc signatures

### Windows Considerations (for CrossOver Bottles)

```bash

# Note: These commands are run within the Wine bottle context

# Typical bottle settings for Endfield:

wine cfg set HKCU Software Gryphline Endfield video_quality 100
wine cfg set HKCU Software Hypergryph Endfield renderer 1
```bash

## Dependency Installation

### Required Homebrew Packages

```bash

# Build toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# CrossOver dependencies

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install cmake wget unzip
```bash

### Rosetta 2 Installation

```bash

# Install Rosetta 2 if not already installed

softwareupdate --install-rosetta --agree-to-license

# Verify installation

sysctl hw.optional.rosetta
```bash

### CrossOver Installation

```bash

# Download CrossOver 26.3 from CodeWeavers

# Install using DMG installer

# Verify installation

/CrossOver.app/Contents/MacOS/CrossOver --version
```bash

## Verification Steps

### Step 1: Verify Patched CrossOver

```bash

# Check if patched CrossOver exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Petch.app

# Check for patched modules

find /Applications/CrossOver_Endfield_Patch.app -name "*.so" -o -name "*.dll" -o -name "*.exe" | grep -E "(ntdll|kernel32|ntoskrnl)"
```bash

### Step 2: Verify Bottle Creation

```bash

# Check if bottle exists

ls -la ~/Library/Application\ Support/CrossOver/Bottles/

# Verify bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### Step 3: Test Game Launch

```bash

# Method A: Through patched CrossOver GUI

open /Applications/CrossOver_Endfield_Patch.app

# Select "Arknights Endfield" bottle

# Click "Start" → "Launch with DirectX 11"

# Method B: Direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```javascript

### Step 4: Verify Anti-Cheat Functionality

```bash

# Check if ACE modules are loaded

ps aux | grep -E "(ACE-Service64|ACE-Setup64|ACE-Base64)"

# Check for kernel driver (if accessible)

ls /Library/Extensions/ | grep ACE
```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The patched modules require exact version matching.

```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```bash

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run the swap script to re-seal the bundle.

```bash
./scripts/swap-into-crossover.sh
```bash

### Issue 3: White Screen / DirectX 12 Issues

**Solution:** Force DirectX 11 renderer.

```bash

# In launcher: Select "Launch with DirectX 11"

# Or via wine command:

"$CXR/bin/wine" --bottle "Arknights Endfield" -force-d3d11
```bash

### Issue 4: ACE "driver error 13" Returns

**Solution:** Verify patched modules are loaded and properly signed.

```bash

# Check ntdll.so has rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/.../ntdll.so | grep rpath

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 5: Launcher Window Closes Immediately

**Solution:** Use direct wine command instead of GUI launcher.

```bash

# Direct launcher path

"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Advanced Configuration

### Setting Graphics Backend

```bash

# Set DXMT backend (recommended)

UPDATE=1 CX_GRAPHICS_BACKEND=dxmt ./scripts/create-bottle.sh

# Set D3DMetal backend

UPDATE=1 BACKEND=d3dmetal ./scripts/create-bottle.sh
```bash

### Enabling MSync

```bash

# Enable MSync

UPDATE=1 MSYNC=1 ./scripts/create-bottle.sh
```bash

### Custom Bottle Settings

```bash

# Create bottle with custom settings

CXR_GRAPHICS_BACKEND=dxmt \
WINEMSYNC=1 \
METAL_HUD=1 \
UPDATE=1 \
./scripts/create-bottle.sh
```bash

## Verification Script

```bash

# !/bin/bash

# verify-installation.sh - Comprehensive verification script

set -euo pipefail

echo "=== Endfield_FineWine Installation Verification ==="

# Check patched CrossOver

if [[ ! -d "/Applications/CrossOver_Endfield_Patch.app" ]]; then
    echo "❌ ERROR: Patched CrossOver not found"
    exit 1
fi

echo "✅ Patched CrossOver exists"

# Check bottle

if [[ ! -d "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" ]]; then
    echo "❌ ERROR: Bottle not found"
    exit 1
fi

echo "✅ Bottle exists"

# Test game launch

echo "Testing Endfield launch..."
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  --debugmsg "err+all" 2>&1 | grep -q "Launcher.exe" && echo "✅ Launcher started successfully"

echo "=== Verification Complete ==="
echo "If all checks passed, your installation is ready to use."
```html

## Additional Resources

### Documentation

- [Technical Architecture](docs/technical.md) - Deep dive into how it works
- [Installation Guide](docs/installation.md) - Step-by-step setup
- [Graphics Performance](docs/graphics-performance.md) - Backend comparisons
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions

### Support

- [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- [Project Website](https://endfield-finewine.web.app)
- [YouTube Video](https://www.youtube.com/watch?v=baokvOArBKc)

## Final Notes

This installation process requires careful adherence to the specific versions and configurations. The patched CrossOver Wine is specifically built for CrossOver 26.3 and may not be compatible with other versions.

For the best experience:
1. Use the exact versions specified
2. Follow the installation order (patch first, then create bottle)
3. Test with the patched CrossOver application, not the stock one
4. Keep backup copies of important configuration files

The project provides multiple installation methods to accommodate different user preferences and technical comfort levels, from the user-friendly Patcher.app to the more technical manual build process.

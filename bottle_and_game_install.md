# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary patches to bypass the game's anti-cheat and graphics compatibility issues.

## Quick Start

### Prerequisites Check

```bash

# Check macOS version

sw_vers -productVersion

# Check if running on Apple Silicon

uname -m

# Install required tools

xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew update
brew install bison git make pkg-config mingw-w64 meson
```bash

### Installation Methods

#### Method 1: Using the FineWine Patcher (Recommended)

1. **Download the Patcher**
   ```bash

# Download from releases page

   curl -L https://github.com/stoicswe/Endfield_FineWine/releases/latest/download/Endfield_FineWine_Patcher.app.zip -o Endfield_FineWine_Patcher.app.zip
   unzip Endfield_FineWine_Patcher.app.zip
```bash

2. **Run the Patcher**
   ```bash
   open Endfield_FineWine_Patcher.app
```bash

3. **Follow the GUI instructions** to:
  - Mount GPTK4 DMG (optional but recommended)
  - Install the patched CrossOver
  - Create the game bottle
  - Install the Gryphline launcher

#### Method 2: Manual Build and Installation

**Step 1: Clone and Build the Patched Wine**

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (this takes 20-60 minutes)

./scripts/build-wine.sh all
```bash

**Step 2: Deploy into CrossOver**

```bash

# Deploy the patched modules into CrossOver

./scripts/swap-into-crossover.sh
```bash

**Step 3: Create the Bottle**

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

**Step 4: Install the Game**

1. Download the Gryphline launcher from https://endfield.gryphline.com
2. Use CrossOver GUI to install it into the bottle, or run:
   ```bash
   ./Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

#### Method 3: Using Homebrew (Advanced)

```bash

# Install dependencies

brew tap gcenx/wine
brew install crossover-wine

# Clone and build

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Apply patches and build

./scripts/build-wine.sh all
```text

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **macOS** | 15 (Sequoia) or newer |
| **Architecture** | Apple Silicon (M-series) only |
| **CrossOver** | 26.3 (licensed) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | 20-60 minutes (10-core M4), 1.5-2.5 hours (cold on 3-vCPU) |

### Recommended Hardware

- **Apple Silicon**: M4 Pro/Max, M3 Pro/Max (24 GB+ unified memory)
- **Storage**: SSD with at least 10 GB free space
- **Network**: Stable internet connection for downloads

### Software Dependencies

#### macOS Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (recommended)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required Homebrew packages

brew install bison git make pkg-config mingw-w64 meson
```bash

#### CrossOver Requirements

- **Version**: CrossOver 26.3 (exact version required)
- **License**: Valid CrossOver license from CodeWeavers
- **Installation**: `/Applications/CrossOver.app`

#### Game Requirements

- Licensed copy of **Arknights: Endfield**
- Gryphline launcher account (for game installation)

## Detailed Installation Steps

### Step 1: Prepare Your System

```bash

# Set up environment variables

export PATH="/usr/local/bin:$PATH"
export BISON="$(brew --prefix bison)/bin/bison"
export CC="$(brew --prefix)/bin/clang"
export CXX="${CC}++"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Verify installations

which git make brew clang
bison --version
```bash

### Step 2: Clone the Repository

```bash

# Clone with shallow depth for faster initial build

git clone --depth 1 https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify the clone

ls -la
git log --oneline -5
```bash

### Step 3: Build the Patched Wine

```bash

# Build everything (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or build step by step if you need to troubleshoot

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```yaml

**Build Notes:**
- The build process downloads CrossOver 26.3 Wine source (~142 MB)
- Applies 24 patches to the Wine source
- Builds a 64-bit-only Wine with standard toolchain
- Takes 20-60 minutes on a 10-core M4, longer on fewer cores

### Step 4: Deploy into CrossOver

```bash

# Deploy the patched Wine modules into CrossOver

./scripts/swap-into-crossover.sh

# Verify the deployment

ls -la /Applications/CrossOver_Endfield_Patch.app/
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Step 5: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# Verify bottle creation

ls -la ~/Library/Application\ Support/CrossOver/Bottles/
```sql

### Step 6: Install the Game

**Option A: Using CrossOver GUI**
1. Open `CrossOver_Endfield_Patch.app`
2. Select "Arknights Endfield" bottle
3. Use "Install Application into Bottle" menu
4. Point to the downloaded GRYPHLINK launcher
5. Follow the on-screen instructions to log in and download the game

**Option B: Using Command Line**
```bash

# Install launcher into bottle

./Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe

# Launch the launcher to install the game

./Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Step 7: Verify Installation

```bash

# Check if the game is installed

ls -la ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/drive_c/users/crossover/AppData/LocalLow/Gryphline/

# Test launching the game

./scripts/launch-endfield.sh
```bash

## Optional: Install GPTK4 (Performance Upgrade)

> **Note**: GPTK4 is optional evaluation software from Apple. Download it yourself and mount the DMG.

```bash

# Download GPTK4 from Apple Developer website

# Mount the DMG when prompted by the patcher

# Or manually apply GPTK4:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Verification Steps

### 1. Check Installation Integrity

```bash

# Verify the patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check for required modules

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### 2. Test Game Launch

```bash

# Launch with debug logging to capture any errors

DEBUG=light ./scripts/launch-endfield.sh

# Or with full debug logging (heavier)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### 3. Verify ACE Anti-Cheat Status

```bash

# Check if ACE services are running

ps aux | grep -i ace
ps aux | grep -i endfield
```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution**: Ensure you're using CrossOver 26.3. The patched Wine modules are built specifically for this version.

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/MacOS/CrossOver --version

# If wrong version, download CrossOver 26.3 from codeweavers.com

```bash

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**: Re-run the swap script to re-seal the bundle.

```bash

# Re-run the deployment script

./scripts/swap-into-crossover.sh
```bash

### Issue 3: ACE "driver error 13"

**Solution**: Verify you're launching the patched app, not the stock CrossOver.

```bash

# Check which CrossOver you're using

ls -la /Applications/CrossOver*.app

# Launch the patched version

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 4: White Screen / Graphics Issues

**Solution**: Ensure the game runs in DirectX 11 mode.

```bash

# Launch with DirectX 11 flag

./scripts/launch-endfield.sh -force-d3d11

# Or use the launcher\'s "Launch with DirectX 11" option

```bash

### Issue 5: Memory Issues on 16GB Macs

**Solution**: Close background applications and use lower graphics settings.

```bash

# Close unnecessary apps before launching

./scripts/launch-endfield.sh

# Check system memory usage

top -l 1 -o mem -n 10 -stats command,mem
```bash

## Advanced Configuration

### Custom Bottle Settings

```bash

# Modify bottle settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Available backends: d3dmetal, dxmt, dxvk

# Available options: MSYNC (0/1), BACKEND (d3dmetal/dxmt/dxvk), UPDATE (0/1)

```bash

### Graphics Backend Selection

```bash

# Set graphics backend in bottle configuration

# Edit ~/Library/Application\ Support/CrossOver/Bottles/"Arknights\ Endfield"/cxbottle.conf

# Example: Set to DXMT

echo 'CX_GRAPHICS_BACKEND=dxmt' >> ~/Library/Application\ Support/CrossOver/Bottles/"Arknights\ Endfield"/cxbottle.conf
```bash

### Debug Logging

```bash

# Enable debug logging for troubleshooting

export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S).log"
./scripts/launch-endfield.sh

# Or specific debug channels

./Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "err+all,module,+loaddll" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Uninstallation

```bash

# Remove the patched CrossOver app

rm -rf /Applications/CrossOver_Endfield_Patch.app

# Remove the bottle

rm -rf ~/Library/Application\ Support/CrossOver/Bottles/"Arknights\ Endfield"

# Remove build artifacts (optional)

cd Endfield_FineWine
rm -rf build
```text

## Related Documentation

- **[Installation Guide](docs/installation.md)** - Detailed step-by-step installation instructions
- **[Technical Architecture](docs/technical.md)** - Deep dive into how the compatibility layer works
- **[Graphics Performance](docs/graphics-performance.md)** - Graphics backend optimization and GPTK4 usage
- **[Troubleshooting](docs/troubleshooting.md)** - Common issues and their solutions
- **[Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md)** - Optimization for memory-constrained systems

## Support

For issues and support, please refer to the project's issue tracker and documentation. The installation process is complex due to the nature of compatibility layers, but following these steps should get you to a working state.

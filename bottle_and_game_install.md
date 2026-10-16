# Endfield_FineWine - Installation Documentation

**Arknights: Endfield on Apple Silicon via Custom-Patched CrossOver Wine**

> ⚠️ **Important**: This project modifies CrossOver Wine to run Endfield on Apple Silicon. It requires a licensed copy of CrossOver and the game. This is compatibility work (like Valve's Proton on Linux), not game modification or DRM circumvention.

---

## Quick Start

### Option 1: Using the FineWine Patcher (Recommended)

1. Download the latest FineWine Patcher from the releases page
2. Mount Apple's GPTK4 DMG (optional, for best performance)
3. Run the patcher and follow the guided setup
4. Launch the generated `Arknights Endfield.app` to start the game

### Option 2: Manual Build and Installation

```bash

# Clone the repository

git clone <your-repo-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh

# Launch the game

./scripts/launch-endfield.sh
```text

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon (M-series) Mac. Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3 (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree, ~10-20 GB runtime |

### Recommended Hardware

- **Apple Silicon**: M4 Pro or newer (M3/M4 Max with 24+ GB RAM)
- **Active Cooling**: MacBook Pro, Mac Studio, or Mac mini (MacBook Air is OFF-LIMITS)
- **Memory**: 24 GB+ recommended for optimal performance
- **Storage**: SSD with sufficient free space

### Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (if not installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license
```bash

---

## Installation Methods

### Method 1: Using the FineWine Patcher (Easiest)

The FineWine Patcher is a GUI application that automates the entire setup process.

#### Prerequisites

1. **Download the Patcher**
  - Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest FineWine Patcher.app

2. **Mount GPTK4 DMG (Optional but Recommended)**
   ```bash

# Download Apple's Game Porting Toolkit 4 from developer.apple.com

# Mount the DMG and note its mount point

```bash

3. **Run the Patcher**
   ```bash

# Double-click FineWine Patcher.app

# Follow the GUI instructions:

# 1. Select your CrossOver installation

# 2. Mount GPTK4 DMG (if desired)

# 3. Choose installation options

# 4. Wait for the process to complete

```text

#### What the Patcher Does

- Builds the custom Wine with anti-cheat patches
- Swaps the patched modules into CrossOver
- Creates the `Arknights Endfield` bottle
- Generates the `Arknights Endfield.app` launcher
- Applies graphics backend optimizations

---

### Method 2: Manual Build and Installation (Advanced)

#### Step 1: Clone and Setup

```bash

# Clone the repository

git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine

# Make scripts executable

chmod +x scripts/*.sh
```bash

#### Step 2: Install Dependencies

```bash

# Install Homebrew packages

/opt/homebrew/bin/brew install bison mingw-w64 meson pkg-config

# Ensure bison is first in PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# Install Xcode Command Line Tools

xcode-select --install

# Verify Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 3: Build the Patched Wine

```bash

# Build everything (deps -> fetch -> patches -> configure -> build)

./scripts/build-wine.sh all

# Or build step by step

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

**Note**: This process takes 20-60 minutes depending on hardware.

#### Step 4: Deploy into CrossOver

```bash

# Deploy the patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# If you have GPTK4 mounted, point to it:

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Step 5: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# If you need to update an existing bottle

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

#### Step 6: Install the Game

1. **Download the Gryphline Launcher**
  - Visit [endfield.gryphline.com](https://endfield.gryphline.com)
  - Download the Windows launcher

2. **Install into the Bottle**
   ```bash

# Using CrossOver GUI:

# 1. Open CrossOver_Endfield_Patch.app

# 2. Select "Arknights Endfield" bottle

# 3. Choose "Install Application into Bottle"

# 4. Point to the downloaded launcher
   
# Or using command line:

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

3. **Login and Install the Game**
  - Launch the installer via CrossOver
  - Login with your Arknights account
  - Let the launcher download and install the game

---

## Dependency Installation Details

### Homebrew Packages

```bash

# Core build tools

/opt/homebrew/bin/brew install bison mingw-w64 meson pkg-config git make

# Graphics and multimedia

/opt/homebrew/bin/brew install freetype gnutls molten-vk sdl2

# Additional dependencies (as needed)

/opt/homebrew/bin/brew install cmake ninja
```bash

### Xcode Command Line Tools

```bash

# Install or update

xcode-select --install

# Verify installation

clang --version
make --version
```bash

### Rosetta 2 Installation

```bash

# Install Rosetta 2 if not already present

softwareupdate --install-rosetta --agree-to-license

# Verify installation

arch -x86_64 uname -m  # Should show x86_64
```bash

---

## Verification Steps

### Step 1: Verify the Patched CrossOver

```bash

# Check if the patched app exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify it's signed

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check for the launcher app

ls -la /Applications/Arknights\ Endfield.app
```bash

### Step 2: Verify the Bottle

```bash

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Verify graphics backend

grep CX_GRAPHICS_BACKEND ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

### Step 3: Test Game Launch

```bash

# Method 1: Using the launcher app

open /Applications/Arknights\ Endfield.app

# Method 2: Direct launch (after game is installed)

./scripts/launch-endfield.sh

# Method 3: Command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Step 4: Check for Anti-Cheat Success

```bash

# Look for ACE-related logs

grep -i "ACE\|anti-cheat\|tpshell" ~/Library/Logs/CrossOver/*.log 2>/dev/null | head -20

# Check if the game launches past the login screen

# (You should see the Gryphline launcher or game login screen)

```text

---

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Problem**: The swap script requires CrossOver 26.3 specifically.

**Solution**:
```bash

# Uninstall current CrossOver

sudo rm -rf /Applications/CrossOver.app

# Install CrossOver 26.3

# Download from codeweavers.com and follow their installation instructions

```bash

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem**: The patched bundle's signature seal is missing or broken.

**Solution**:
```bash

# Cancel the "Move to Trash" dialog

# Re-run the swap script to re-seal

./scripts/swap-into-crossover.sh

# Or manually re-seal:

APP="/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### Issue 3: "The game stopped launching after an update"

**Problem**: Game update resets renderer to Vulkan/DX12, causing white screen.

**Solution**:
```bash

# Force DirectX 11 mode

./scripts/launch-endfield.sh

# Or use the launcher with DX11 option

# In the Gryphline launcher, use "Launch with DirectX 11"

```bash

### Issue 4: "ACE 'driver error 13' comes back"

**Problem**: The patched ntdll/ntoskrnl modules aren't loading.

**Solution**:
```bash

# Verify the swap paths

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Check if modules are present

find /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/ -name "*.so" -o -name "*.dll" -o -name "*.exe"
```bash

### Issue 5: "The launcher opens and then immediately closes"

**Problem**: The Chromium renderer crashes when started from the CrossOver GUI.

**Solution**:
```bash

# Use the direct wine path instead

open /Applications/Arknights\ Endfield.app

# Or launch directly

./scripts/launch-endfield.sh
```bash

### Issue 6: "High Resolution Mode renders a white screen"

**Problem**: The bottle's High Resolution Mode setting causes issues.

**Solution**:
```bash

# Disable High Resolution Mode in the bottle settings

# Or modify the bottle configuration

sed -i '' 's/.*High Resolution Mode.*/High Resolution Mode = 0/' \
  ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

### Issue 7: "Game freeze with sound still playing on 16 GB Mac"

**Problem**: Memory pressure freeze on memory-constrained Macs.

**Solution**:
```bash

# Close background applications

# Force quit the game

# Relaunch with more free memory

./scripts/launch-endfield.sh
```bash

---

## Advanced Configuration

### Setting Graphics Backend

```bash

# Set backend to DXMT (recommended for performance)

MSYNC=0 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Set backend to D3DMetal

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Set backend to DXVK

MSYNC=0 BACKEND=dxvk UPDATE=1 ./scripts/create-bottle.sh
```bash

### Enabling/Disabling MSync

```bash

# Disable MSync (sometimes fixes crashes)

MSYNC=0 ./scripts/create-bottle.sh

# Enable MSync (better performance)

MSYNC=1 ./scripts/create-bottle.sh
```bash

### Installing GPTK4 (Optional)

```bash

# Mount GPTK4 DMG

hdiutil mount /path/to/GPTK4.dmg

# Apply GPTK4 to the patched CrossOver

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manually replace D3DMetal libraries

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "/Volumes/GPTK4/redist/lib/external/" .
```bash

---

## Performance Optimization

### For Best Performance

1. **Use DXMT with `-force-d3d11`**
   ```bash

# This is the recommended configuration

   ./scripts/launch-endfield.sh
```bash

2. **Close background applications** before launching
3. **Use TAAU or AMD FSR3** for upscaling (DLSS has known issues)
4. **Set appropriate graphics settings** in the game

### Performance Monitoring

```bash

# Monitor system resources during gameplay

top -l 1 -o cpu -n 10 -stats command,mem

# Check GPU memory usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check swap usage

sysctl vm.swapusage
memory_pressure | tail -1
```text

---

## Additional Resources

### Documentation

- [Installation Guide](docs/installation.md) - Detailed step-by-step instructions
- [Graphics Performance](docs/graphics-performance.md) - Graphics backend optimization
- [Technical Architecture](docs/technical.md) - Under-the-hood technical details
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions

### Scripts Reference

- [Scripts README](scripts/README.md) - All available scripts and their purposes
- [Build Scripts](scripts/build-wine.sh) - Wine build automation
- [Deployment Scripts](scripts/swap-into-crossover.sh) - CrossOver deployment
- [Launcher Script](scripts/launch-endfield.sh) - Game launch automation

### Project Information

- [Working Solution](project-information/13-working-solution.md) - What actually works
- [ACE Anti-Cheat](project-information/01-ace-anticheat-and-endfield.md) - Anti-cheat specifics
- [Rosetta Spoofing](project-information/07-rosetta-and-windows-spoofing.md) - Rosetta 2 fixes
- [Mod Injection](mod-injection/README.md) - XXMI/EFMI modding support

---

## Support

For issues and support, please:

1. **Check the Troubleshooting Guide** first
2. **Capture debug logs** using `DEBUG=1 ./scripts/launch-endfield.sh`
3. **Review the error messages** in the logs
4. **Search existing issues** in the repository
5. **Open a new issue** with detailed logs if needed

---

**Note**: This project requires a licensed copy of CrossOver and the Arknights: Endfield game. It is provided as compatibility work and should be used according to the project's license and ethical guidelines.

# Endfield_FineWine - Installation Documentation

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine build. This project provides compatibility patches for the game's VMProtect/TenProtect armor, ACE anti-cheat, and graphics translation pipeline.

## Installation Methods

### 1. Quick Start (Patcher App) - Recommended

#### Prerequisites

- Licensed CrossOver 26.3 (from codeweavers.com)
- Apple Silicon Mac (M-series)
- macOS 15 (Sequoia) or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)

#### Installation Steps

1. **Download the Patcher** from the releases page: https://github.com/stoicswe/Endfield_FineWine/releases
2. **Run the Patcher.app** and select one of these options:
  - **Create Patched Copy…** - Creates the patched CrossOver independently
  - **Automated Setup…** - Performs complete fresh install from selected CrossOver

#### Automated Setup Features

- Creates patched CrossOver copy
- Optional GPTK4/D3DMetal 4 installation (requires mounting Apple's DMG)
- Downloads Gryphline installer
- Configures bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
- Creates "Arknights Endfield" bottle and starts installer

### 2. Manual Build and Installation

#### System Requirements

```bash

# macOS

macOS 15 (Sequoia) or newer recommended
Apple Silicon (M-series) - Intel not supported

# Required tools

softwareupdate --install-rosetta --agree-to-license
xcode-select --install
brew install bison mingw-w64 meson pkg-config git make flex

# CrossOver

CrossOver 26.3 (licensed) from https://www.codeweavers.com/crossover
```bash

#### Step 1: Clone and Build Patched Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Alternative: step-by-step build

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine
./scripts/build-wine.sh build      # Build Wine
```bash

#### Step 2: Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign the bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 3: Create Bottle and Install Game

```bash

# Create the bottle

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Install Gryphline launcher into the bottle

# Method 1: Using CrossOver GUI

# - Open CrossOver_Endfield_Patch.app

# - Go to "Arknights Endfield" bottle

# - Select "Install Application into Bottle"

# - Choose GRYPHLINK installer

# Method 2: Command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "~/Downloads/GRYPHLINK_<version>.exe"
```bash

### 3. Docker Installation (Alternative)

#### Dockerfile Example

```dockerfile
FROM --platform=linux/amd64 ubuntu:22.04

# Install dependencies

RUN apt-get update && apt-get install -y \
    software-properties-common \
    wget \
    ca-certificates \
    git \
    build-essential \
    cmake \
    pkg-config \
    libssl-dev \
    libffi-dev \
    python3 \
    python3-pip \
    python3-venv

# Install Wine (using WineHQ repository)

RUN wget -qO- https://dl.winehq.org/wine-builds/winehq-key.asc | apt-key add -
RUN echo "deb http://dl.winehq.org/wine-builds/ubuntu/22.04/ winehq-6.0-amd64" >> /etc/apt/sources.list.d/winehq.list
RUN apt-get update && apt-get install -y wine-stable

# Clone Endfield_FineWine

RUN git clone <your-repo> /workspace/endfield-finewine
WORKDIR /workspace/endfield-finewine

# Install Python dependencies

RUN pip3 install -r requirements.txt

# Build and install

RUN ./scripts/build-wine.sh all
RUN ./scripts/swap-into-crossover.sh

EXPOSE 8080
CMD ["/workspace/endfield-finewine/scripts/launch-endfield.sh"]
```text

## System Requirements

### Minimum Requirements

- **macOS**: 15 (Sequoia) or newer
- **Hardware**: Apple Silicon (M-series)
- **Memory**: 16 GB RAM (24 GB+ recommended for optimal performance)
- **Storage**: ~5 GB for build tree + game installation
- **Rosetta 2**: Required for x86_64 Wine under macOS

### Recommended Hardware

- **Apple M4 Pro** (tested): 24 GB unified memory, 120 FPS on Max settings
- **Apple M3 Pro**: Good performance with 16 GB RAM
- **Apple M2 Pro**: Slower but playable with reduced settings

### Software Dependencies

```bash

# macOS dependencies

softwareupdate --install-rosetta --agree-to-license
xcode-select --install
brew install bison mingw-w64 meson pkg-config git make flex

# Python dependencies (for patcher)

pip3 install pyobjc
```python

## Platform-Specific Instructions

### macOS Installation

#### macOS Specific Notes

- **Rosetta 2 Required**: The patched Wine is x86_64 and requires Rosetta 2
- **Code Signing**: The patched app requires ad-hoc code signing
- **SIP (System Integrity Protection**: Does not protect user-installed apps like CrossOver
- **Quarantine**: Must be removed for unsigned binaries

#### macOS Troubleshooting

```bash

# If codesign fails, try:

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app

# If Gatekeeper blocks:

spctl --remove --tag "com.codeweavers.CrossOvEF"
spctl --add --tag "com.codeweavers.CrossOvEF" --allowed
```bash

### Linux Installation (Alternative)

#### Ubuntu/Debian

```bash

# Install dependencies

sudo apt-get update
sudo apt-get install -y software-properties-common wget ca-certificates git build-essential cmake pkg-config libssl-dev libffi-dev python3 python3-pip python3-venv

# Install WineHQ repository

wget -qO- https://dl.winehq.org/wine-builds/winehq-key.asc | sudo apt-key add -
echo "deb http://dl.winehq.org/wine-builds/ubuntu/22.04/ winehq-6.0-amd64" | sudo tee /etc/apt/sources.list.d/winehq.list
sudo apt-get update
sudo apt-get install -y wine-stable

# Clone and build

git clone <your-repo> endfield-finewine
cd endfield-finewine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
```bash

### Windows Subsystem for Linux (WSL2)

#### WSL2 Installation

```bash

# Install WSL2

wsl2 --install

# Inside WSL2

sudo apt-get update
sudo apt-get install -y wine64 wine32
git clone <your-repo> endfield-finewine
cd endfield-finewine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
```bash

## Dependency Installation

### Homebrew Dependencies (macOS)

```bash

# Core build tools

brew install bison gnutar make cmake pkg-config git flex

# Wine build dependencies

brew install mingw-w64 meson

# Python dependencies

brew install python3
pip3 install pyobjc

# Optional: For GPTK4 installation

brew install --cask osxfuse  # Required for mounting DMG files
```python

### Conda Dependencies

```bash

# Create conda environment

conda create -n endfield-finewine python=3.11
conda activate endfield-finewine

# Install dependencies

conda install -c conda-forge \
    python=3.11 \
    pip \
    cmake \
    make \
    gcc \
    gxx \
    pkg-config \
    freetype \
    gnutls \
    sdl2

# Python dependencies

pip install pyobjc
```python

### Verification Script

```bash

# !/bin/bash

# verify_installation.sh

echo "=== Endfield_FineWine Installation Verification ==="

# Check CrossOver installation

if [ -d "/Applications/CrossOver_Endfield_Patch.app" ]; then
    echo "✅ Patched CrossOver found"
else
    echo "❌ Patched CrossOver not found"
    exit 1
fi

# Check Wine modules

if [ -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" ]; then
    echo "✅ Patched ntdll.so found"
else
    echo "❌ Patched ntdll.so not found"
    exit 1
fi

# Check bottle

if [ -d "$HOME/Library/Application Support/CrossOver/Bottles/Arknights\ Endfield" ]; then
    echo "✅ Arknights Endfield bottle found"
else
    echo "❌ Arknights Endfield bottle not found"
    exit 1
fi

# Check game files

if [ -f "$HOME/Library/Application Support/CrossOver/Bottles/Arknights\ Endfield/drive_c/users/crossover/GRYPHLINK/games/Arknights\ Endfield/Endfield.exe" ]; then
    echo "✅ Endfield.exe found"
else
    echo "❌ Endfield.exe not found"
    exit 1
fi

echo "=== All checks passed! ==="
```bash

## Verification Steps

### Basic Verification

```bash

# Test the patched CrossOver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --version

# Test bottle creation

./scripts/create-bottle.sh

# Test game launch (with debug)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+seh,+loaddll,+process" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Performance Verification

```bash

# Check system resources during game launch

./scripts/01-capture-failure.sh

# Monitor GPU usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check memory usage

top -l 1 -o mem -n 10 -stats command,mem | head -20
```bash

### Graphics Backend Verification

```bash

# Verify graphics backend selection

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Check for backend messages like:

# "using d3dmetal as the graphics backend"

# "using dxmt as the graphics backend"

```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:**
```bash

# Ensure you're using CrossOver 26.3

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Should output: 26.3.0

# If not, download CrossOver 26.3 from:

# https://www.codeweavers.com/crossover/download

```bash

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
```bash

# Re-seal the patched app

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 3: "ACE 'driver error 13' comes back"

**Solution:**
```bash

# Verify patched modules are loaded

strings "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" | grep -i "rosetta"
strings "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" | grep -i "NtDelayExecution"

# Check if the patched app is being used

ps aux | grep "CrossOver_Endfield_Patch"
```bash

### Issue 4: White screen after game update

**Solution:**
```bash

# Force DirectX 11 renderer

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  -force-d3d11

# Or set in bottle configuration

wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v renderer /t REG_DWORD /d 1 /f
```bash

### Issue 5: GPTK4 installation problems

**Solution:**
```bash

# Mount Apple's GPTK DMG

hdiutil mount /path/to/GamePortingToolkit4.dmg

# Install GPTK4 using the patcher or manual steps

GPTK_DIR="/Volumes/GamePortingToolkit4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Advanced Installation Options

### Custom Bottle Configuration

```bash

# Create bottle with custom settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Or with specific graphics settings

CX_GRAPHICS_BACKEND=dxmt DXMT_ENABLE_NVEXT=1 MSYNC=1 UPDATE=1 ./scripts/create-bottle.sh
```bash

### Development Build

```bash

# Build with debug symbols

./scripts/build-wine.sh all --debug

# Deploy with development modules

./scripts/swap-into-crossover.sh --dev

# Create development bottle

./scripts/create-bottle.sh --dev
```bash

### Clean Reinstall

```bash

# Remove existing installation

rm -rf "/Applications/CrossOver_Endfield_Patch.app"
rm -rf "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

# Reinstall from scratch

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```bash

## Post-Installation Setup

### 1. Launch Game Options

```bash

# Using the launcher (recommended)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Direct game launch (unsupported but available)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### 2. Graphics Settings

```bash

# Set preferred graphics backend in bottle

wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v graphics_backend /t REG_SZ /d "dxmt" /f

# For DXMT, ensure DLSS is enabled

wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v enable_dlss /t REG_DWORD /d 1 /f
```bash

### 3. Performance Optimization

```bash

# Enable MSync for better performance

wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v winsync /t REG_DWORD /d 1

# Endfield_FineWine - Installation Documentation

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat support and graphics optimization.

## System Requirements

### Minimum Hardware

- **Apple Silicon Mac** (M1, M2, M3, or M4 series)
- **16 GB RAM** (32 GB recommended for optimal performance)
- **Active cooling** (MacBook Air is not supported due to thermal limitations)

### Software Requirements

- **macOS**: 15 (Sequoia) or newer (tested on 26.5 and 27.0)
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: 26.3 (licensed version from codeweavers.com)
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew**: For dependency management (`brew.sh`)

### Disk Space

- **~5 GB** for the build tree
- **~10 GB** for runtime (game + Wine modules)

## Quick Start

### Method 1: Using the Patcher.app (Recommended)

1. **Download the latest patcher** from the releases page:
```sql
   https://github.com/stoicswe/Endfield_FineWine/releases
```sql

2. **Run the patcher** and select one of these options:
  - **Create Patched Copy…**: Creates the patched CrossOver independently
  - **Automated Setup…**: Performs complete fresh install from selected CrossOver

3. **Follow the patcher prompts**:
  - Choose whether to install Apple's GPTK4/D3DMetal 4 (optional)
  - Download the Gryphline installer
  - Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Create the bottle in the patched app and start the installer

4. **Launch the game** from the Gryphline launcher with **Launch with DirectX 11**

### Method 2: Manual Build and Installation

#### Prerequisites

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls sdl2 molten-vk
```bash

#### Step-by-Step Installation

1. **Clone the repository**
```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

2. **Build the patched Wine**
```bash

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine
./scripts/build-wine.sh build      # Build Wine
```bash

3. **Deploy into CrossOver**
```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Or manual deployment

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

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

4. **Create the bottle and install the game**
```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh    # Windows 11 64-bit, D3DMetal + DLSS + MSync

# Install the Gryphline launcher into the bottle

# Option A: Using CrossOver GUI

# - Open CrossOver_Endfield_Patch.app

# - Select "Arknights Endfield" bottle

# - Choose "Install Application into Bottle"

# - Run the downloaded GRYPHLINK installer

# Option B: Command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "~/Downloads/GRYPHLINK_<version>.exe"
```bash

5. **Run the game**
```bash

# Using the launcher (recommended)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Or launch directly (unsupported, for reference only)

./scripts/launch-endfield.sh
```text

## Installation Methods

### 1. GUI Patcher Method (Easiest)

**Requirements:**
- macOS 15+ with Rosetta 2 installed
- CrossOver 26.3 installed
- Apple Silicon Mac (M1+)

**Steps:**
1. Download the FineWine Patcher from releases
2. Open the patcher and select your CrossOver installation
3. Choose "Automated Setup…" for complete installation
4. Follow the guided setup through:
  - Patched CrossOver creation
  - Optional GPTK4/D3DMetal installation
  - Bottle configuration
  - Game installation

**Advantages:**
- No developer tools required
- GUI-based configuration
- Handles code signing automatically

### 2. Shell Script Method (Advanced)

**Requirements:**
- Homebrew installed
- Xcode Command Line Tools
- CrossOver 26.3 installed at `/Applications/CrossOver.app`

**Steps:**
```bash

# 1. Clone and build

git clone <repo-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Build patched Wine

./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create bottle and install game

./scripts/create-bottle.sh

# Then install launcher via CrossOver GUI or command line

```bash

**Advantages:**
- Full control over build process
- Auditable deployment
- Custom configurations possible

### 3. Minimal Installation (For Already-Built Systems)

If you already have the patched Wine modules and CrossOver setup:

```bash

# Assuming you have the patched modules in build/wine-build64

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
B="$HOME/Endfield_FineWine/build/wine-build64"

# Quick swap of modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
  cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
  cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
done

# Add rpath and re-sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

## Dependency Installation

### Homebrew Dependencies

```bash

# Core build tools

brew install bison mingw-w64 meson pkg-config

# Runtime libraries

brew install freetype gnutls sdl2 molten-vk

# Optional: For GPTK4 support

# (Download Apple's GPTK DMG manually from developer.apple.com)

```bash

### System Dependencies

```bash

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Git (if not already installed)

which git || brew install git
```bash

## Verification Steps

### 1. Verify Patched CrossOver Installation

```bash

# Check if patched app exists

if [ -d "/Applications/CrossOver_Endfield_Patch.app" ]; then
    echo "✅ Patched CrossOver found"
else
    echo "❌ Patched CrossOver not found"
    echo "Run ./scripts/swap-into-crossover.sh first"
fi
```bash

### 2. Verify Wine Modules

```bash

# Check if patched modules are in place

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

if [ -f "$CXR/lib/wine/x86_64-unix/ntdll.so" ] && \
   [ -f "$CXR/lib/wine/x86_64-windows/kernel32.dll" ] && \
   [ -f "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe" ]; then
    echo "✅ All patched modules present"
else
    echo "❌ Missing patched modules"
fi
```bash

### 3. Verify Bottle Creation

```bash

# Check if bottle exists

BOTTLE_PATH="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

if [ -d "$BOTTLE_PATH" ]; then
    echo "✅ Bottle 'Arknights Endfield' found"
    
# Check key files

    if [ -f "$BOTTLE_PATH/cxbottle.conf" ]; then
        echo "✅ Bottle configuration exists"
    fi
    
    if [ -d "$BOTTLE_PATH/drive_c" ]; then
        echo "✅ Windows filesystem exists"
    fi
else
    echo "❌ Bottle not found"
    echo "Run ./scripts/create-bottle.sh"
fi
```bash

### 4. Verify Game Installation

```bash

# Check if game files exist

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

GAME_PATH="$BOTTLE/drive_c/users/crossover/GRYPHLINK/games/Arknights Endfield"

if [ -f "$GAME_PATH/Endfield.exe" ]; then
    echo "✅ Endfield.exe found"
    
# Check for game data

    if [ -d "$GAME_PATH/Endfield_Data" ]; then
        echo "✅ Game data directory exists"
    fi
else
    echo "❌ Endfield.exe not found"
fi
```bash

### 5. Test Game Launch

```bash

# Test with debug logging

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Check if launcher started (look for output in last 50 lines)

tail -50 "$HOME/endfield-debug/$(date +%Y%m%d-$HHmmss)/cxlog.txt" 2>/dev/null || echo "Check logs manually"
```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Missing or broken code signature seal

**Solution:**
```bash

# Re-seal the patched app

APP="/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

### Issue 2: White Screen / DirectX 12 Error

**Cause:** Game defaults to DirectX 12 which doesn't work under CrossOver 26.3

**Solution:**
```bash

# Force DirectX 11 via launcher

# In the Gryphline launcher, select "Launch with DirectX 11"

# Or use command line:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

### Issue 3: Missing Patched Modules

**Cause:** Modules not properly swapped into CrossOver

**Solution:**
```bash

# Re-run the swap script

./scripts/swap-into-crossover.sh

# Or manually verify modules

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Issue 4: Launcher Window Closes Immediately

**Cause:** Chromium/QtWebEngine renderer crash

**Solution:**
```bash

# Use direct wine command instead of GUI

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 5: ACE Anti-Cheat Errors

**Cause:** Anti-cheat initialization failures

**Solution:**
```bash

# Ensure patched modules are present

if [ ! -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" ]; then
    echo "❌ Missing ntdll.so - run ./scripts/swap-into-crossover.sh"
    exit 1
fi

# Check for kernel32.dll and ntoskrnl.exe

if [ ! -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll" ] || \
   [ ! -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe" ]; then
    echo "❌ Missing anti-cheat patches - run ./scripts/swap-into-crossover.sh"
    exit 1
fi

echo "✅ Anti-cheat patches present"
```bash

## Advanced Configuration

### Custom Bottle Settings

```bash

# Update existing bottle with custom settings

export BACKEND=d3dmetal
export MSYNC=0
export UPDATE=1
./scripts/create-bottle.sh

# Or set environment variables

CX_GRAPHICS_BACKEND=d3dmetal
WINEMSYNC=1
./scripts/create-bottle.sh
```bash

### Enable Metal Performance HUD

```bash

# Enable Metal Performance HUD for debugging

export METAL_HUD=1
./scripts/create-bottle.sh
```bash

### Switch Graphics Backend

```bash

# Switch to DXMT backend

export CX_GRAPHICS_BACKEND=dxmt
export DXMT_ENABLE_NVEXT=1
./scripts/create-bottle.sh

# Switch to DXVK backend

export CX_GRAPHICS_BACKEND=dxvk
./scripts/create-bottle.sh
```bash

## Docker Installation (Alternative)

If you prefer Docker for isolation:

```bash

# Dockerfile example

FROM ubuntu:22.04

# Install dependencies

RUN apt-get update && apt-get install -y \
    software-properties-common \
    wget \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Install CrossOver (requires manual download)

RUN wget https://downloads.codeweavers.com/crossover/crossover-26.3.tar.gz \
    && tar -xzf crossover-26.3.tar.gz -C /opt \
    && rm crossover-26.3.tar.gz

# Clone and build FineWine

RUN git clone <repo-url> /workspace/endfield-finewine
WORKDIR /workspace/endfield-finewine
RUN ./scripts/build-wine.sh all

# Set up environment

ENV CROSSOVER_ROOT=/opt/crossover-26.3
ENV PATH="$CROSSOVER_ROOT/bin:$PATH"

# Build script (simplified)

RUN ./scripts/swap-into-crossover.sh

CMD

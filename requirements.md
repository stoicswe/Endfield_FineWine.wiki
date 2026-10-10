# Requirements - Getting Started with Endfield_FineWine

## Overview

This document outlines the system requirements, dependencies, and setup instructions needed to run **Arknights: Endfield** on Apple Silicon macOS using the custom-patched CrossOver Wine compatibility layer. This project enables near-native macOS gaming performance for this previously unsupported title.

## System Requirements

### Minimum Hardware Specifications

| Component | Requirement | Recommended |
|-----------|-------------|-------------|
| **CPU** | Apple Silicon (M-series) | M4 Pro or higher |
| **Memory** | 16 GB Unified Memory | 24 GB or more |
| **Storage** | 5 GB free space for build | 10 GB+ for optimal performance |
| **Graphics** | Apple Silicon GPU | Integrated GPU with Metal support |

> **⚠️ Important:** MacBook Air models are **OFF-LIMITS** due to thermal constraints. Use MacBook Pro, Mac Studio, or Mac mini for sustained gameplay.

### Operating System Requirements

- **macOS:** 15 (Sequoia) or newer
- **Rosetta 2:** Required for x86_64 Wine execution
- **CrossOver:** 26.3 (licensed version from codeweavers.com)

### Software Dependencies

#### Required Applications

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

#### Build Dependencies

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Homebrew** | Package manager | `brew.sh` |
| **bison** | Build tool (≥3.0) | `brew install bison` |
| **mingw-w64** | Cross-compilation | `brew install mingw-w64` |
| **meson** | Build system | `brew install meson` |
| **pkg-config** | Dependency management | `brew install pkg-config` |
| **flex** | Lexer generator | `brew install flex` |

## Quick Start Guide

### Prerequisites Checklist

1. **Hardware:** Apple Silicon Mac (M4 Pro recommended)
2. **OS:** macOS 15+ with Rosetta 2 installed
3. **CrossOver:** Licensed 26.3 from CodeWeavers
4. **Game:** Licensed Arknights: Endfield
5. **GPTK4:** Optional but highly recommended (Apple Game Porting Toolkit v4)

### Quick Setup Commands

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (this takes ~20-60 minutes)

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh

# Run the game

open /Applications/CrossOver_Endfield_Patch.app
```bash

## Detailed Build Instructions

### Step 1: Prepare Your Environment

```bash

# Set up environment variables

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Step 2: Build the Patched Wine

The build process involves multiple stages:

```bash

# Build dependencies first

./scripts/build-wine.sh deps

# Download CrossOver Wine source

./scripts/build-wine.sh fetch

# Apply patches to the source

./scripts/build-wine.sh apply

# Configure for 64-bit only (requires Rosetta)

arch -x86_64 ./scripts/build-wine.sh configure

# Build the Wine modules

arch -x86_64 ./scripts/build-wine.sh build
```yaml

**Build Time Estimates:**
- **M4 Pro (10-core):** ~20-60 minutes
- **M3 Pro:** ~30-90 minutes  
- **M4 Max (24-core):** ~15-45 minutes
- **Cold CI runner (3-vCPU):** 1.5-2.5 hours

### Step 3: Deploy into CrossOver

The deployment script performs several critical operations:

```bash

# Deploy the patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# This will:

# 1. Copy CrossOver.app to a staging area

# 2. Swap in the 3 patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)

# 3. Re-sign the bundle with ad-hoc signature

# 4. Move to /Applications/CrossOver_Endfield_Patch.app

```bash

**Key Operations:**
- **Module swapping:** Replaces 3 core Wine modules with patched versions
- **RPATH injection:** Adds `@loader_path/../../../lib64` to ntdll.so for proper D3DMetal loading
- **Code signing:** Re-seals the bundle to bypass SIP (System Integrity Protection)

### Step 4: Create and Configure the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# This configures:

# - Windows 11 64-bit

# - D3DMetal + DLSS + MSync enabled

# - Graphics backend set appropriately

```bash

### Step 5: Install the Game

1. **Download the Gryphline launcher** from `endfield.gryphline.com`
2. **Install into the bottle** using CrossOver GUI or command line:
   ```bash

# Using CrossOver GUI:

# 1. Open CrossOver_Endfield_Patch.app

# 2. Select "Arknights Endfield" bottle

# 3. Choose "Install Application into Bottle"

# 4. Select the downloaded GRYPHLINK launcher
   
# Or using command line:

   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

3. **Log in** and let the launcher download the game

## Performance Optimization

### Recommended Graphics Configuration

| Setting | Recommended Value | Notes |
|---------|-------------------|-------|
| **Graphics Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance |
| **Launch Flag** | `-force-d3d11` | Required for DX11 path |
| **GPTK4** | **Highly Recommended** | 120 FPS, ~50% RAM reduction |
| **Upscaling** | TAAU or AMD FSR3 | Avoid NVIDIA DLSS (causes black screen) |
| **MSync** | Enabled | Better synchronization |

### Performance Tips

```bash

# Set graphics backend to DXMT

export CX_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11 flag

./scripts/launch-endfield.sh -force-d3d11

# Or use the launcher dropdown:

# In Gryphline launcher → "Launch with DirectX 11"

```bash

### Memory Management

- **Close background applications** before launching
- **Monitor memory usage** with:
  ```bash

# Check swap usage

  sysctl vm.swapusage
  
# Check memory pressure

  memory_pressure | tail -1
  
# Check game memory usage

  top -l 1 -o mem -n 10 -stats command,mem
```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you have CrossOver 26.3 installed. The patched modules must match the Wine ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`
3. If manually edited files, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### Issue 3: ACE "driver error 13" returns

**Solution:**
- Verify the swap paths are correct
- Ensure you're launching the **patched** app (`CrossOver_Endfield_Patch.app`, not stock `CrossOver`)
- Check that the patched `ntdll.so`/`ntoskrnl.exe` are properly loaded

### Issue 4: White/blank screen after game update

**Solution:**
- Run the game in **DirectX 11 mode** (use launcher dropdown or `-force-d3d11`)
- Do NOT try to fix by overwriting CrossOver's D3D DLLs with apple_gptk copies
- The game may have reset its renderer to Vulkan/DX12 after an update

## Advanced Configuration

### Manual Module Swap (For Auditing)

```bash

# Backup original modules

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

# Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### GPTK4 Installation (Optional)

```bash

# Download GPTK4 from Apple Developer

# Mount the "Evaluation environment for Windows games ..." DMG

# Apply GPTK4 to the patched CrossOver copy

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh
```sql

## Related Documentation

- **[Installation Guide](installation.md)** - Detailed step-by-step setup
- **[Technical Architecture](technical.md)** - Deep dive into how the compatibility layer works
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Performance on 16GB Macs](14-performance-on-16gb-macs.md)** - Optimization for memory-constrained systems

## License and Credits

- **Scripts and Documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (Wine's license)
- **CrossOver:** Proprietary (licensed from CodeWeavers)
- **Apple GPTK:** Evaluation-only software from Apple
- **Game:** Licensed from Gryphline/Hypergryph

## Support

For issues and troubleshooting, refer to the [Troubleshooting Guide](troubleshooting.md) and check the [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) for known problems and solutions.

# Building CrossOver Wine for Endfield_FineWine

## Overview

This document provides comprehensive guidance for building and deploying a custom-patched CrossOver Wine distribution specifically optimized for running **Arknights: Endfield** on Apple Silicon macOS systems. The build process involves creating a minimal Wine distribution, applying anti-cheat compatibility patches, and integrating it with CrossOver's graphics and synchronization systems.

## Prerequisites

### Hardware Requirements

- **Apple Silicon Mac** (M-series, M1/M2/M3/M4)
- **24 GB+ Unified Memory** recommended for optimal performance
- **Active cooling** (MacBook Pro, Mac Studio, or Mac mini required - MacBook Air is not supported)

### Software Requirements

- **macOS 15 (Sequoia)** or newer (tested on 27.0)
- **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver 26.3** (licensed version from codeweavers.com)
- **Xcode Command Line Tools** (`xcode-select --install`)
- **Homebrew** (`brew.sh`)
- **The Endfield game** installed via Gryphline launcher

### Build Dependencies

```bash

# Core build tools

brew install bison git make pkg-config

# CrossOver-specific dependencies

brew install mingw-w64 meson

# Graphics and runtime libraries

brew install freetype gnutls sdl2

# Additional dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```yaml

## Build Process Overview

The build process consists of several stages:

1. **Dependencies Installation** - Set up build environment
2. **Source Fetching** - Download CrossOver Wine source code
3. **Patch Application** - Apply anti-cheat compatibility patches
4. **Configuration** - Configure Wine build options
5. **Compilation** - Build the patched Wine binaries
6. **Deployment** - Swap modules into CrossOver
7. **Verification** - Test the patched build

## Step-by-Step Build Instructions

### Step 1: Clone the Repository

```bash

# Clone the Endfield_FineWine repository

git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine

# Verify repository structure

ls -la
```bash

### Step 2: Install Dependencies

```bash

# Install required Homebrew packages

./scripts/build-wine.sh deps

# Verify installations

which bison git make pkg-config clang++
```bash

### Step 3: Fetch CrossOver Wine Source

```bash

# Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# Verify source directory exists

ls -la build/wine-src/
```bash

### Step 4: Apply Patches

```bash

# Apply all patches to the Wine source

./scripts/build-wine.sh apply

# Verify patches applied cleanly

git status
```bash

### Step 5: Configure Wine Build

```bash

# Configure Wine for 64-bit only, under Rosetta

./scripts/build-wine.sh configure

# Check configuration

cd build/wine-build64
./configure --help | grep -E "(win32on64|enable-win64)"
```bash

### Step 6: Build Wine

```bash

# Build Wine with all optimizations

./scripts/build-wine.sh build

# Monitor build progress

# Build typically takes 20-60 minutes on M4 Pro

# Use -j flag for parallel builds

make -j$(sysctl -n hw.ncpu)
```bash

## Advanced Build Options

### Building with Specific Features

```bash

# Build with specific Wine features

./scripts/build-wine.sh configure --enable-win32on64 --with-vulkan --disable-tests

# Build with minimal dependencies

./scripts/build-wine.sh configure \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

# Build with specific optimization flags

CFLAGS="-O2 -march=native -mtune=native" \
CXXFLAGS="-O2 -march=native -mtune=native" \
./scripts/build-wine.sh build
```bash

### Building for Specific Architectures

```bash

# Build for x86_64 under Rosetta 2

arch -x86_64 ./scripts/build-wine.sh build

# Verify architecture

file build/wine-build64/wine
```bash

## Module Swapping and Deployment

### Step 7: Deploy into CrossOver

```bash

# Deploy patched Wine modules into CrossOver

./scripts/swap-into-crossover.sh

# Verify deployment

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```bash

### Step 8: Create Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# Verify bottle creation

ls -la ~/Library/Application\ Support/CrossOver/Bottles/
```text

## Technical Details

### Patch Architecture

The build applies three main categories of patches:

1. **Rosetta 2 Signal Handling Fixes** (`stage1-macos/`):
  - Multi-byte NOP (`0F 1F`) exception handling
  - Privileged instruction classification fixes

2. **Anti-Cheat Patches** (`stage2-dwproton/`):
  - `ntoskrnl.exe` kernel backports (17 functions)
  - `kernel32.dll` dispatcher spoofing
  - `ntdll.so` timing adjustments

3. **Graphics Integration**:
  - D3DMetal/GPTK4 integration
  - MSync synchronization
  - Backend selection configuration

### Build Configuration

The build uses a minimal Wine configuration:

```bash

# Key build options

--enable-win32on64    # 32-bit Windows code on macOS
--with-vulkan         # Vulkan support
--disable-tests       # Skip Wine tests
--without-*           # Exclude unnecessary dependencies
```bash

### Performance Considerations

```bash

# Environment variables for optimization

export WINE_ARCH=x86_64
export WINE_ROSETTA=1
export CX_GRAPHICS_BACKEND=d3dmetal
export WINEMSYNC=1
```bash

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: Build Fails Due to Missing Dependencies

```bash

# Reinstall missing dependencies

brew install missing-package

# Clean and rebuild

make clean
./scripts/build-wine.sh build
```bash

#### Issue 2: Module Swap Fails

```bash

# Check CrossOver version compatibility

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Ensure you're using CrossOver 26.3

if [ $(defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion) != "26.3" ]; then
    echo "Error: CrossOver 26.3 required"
    exit 1
fi
```bash

#### Issue 3: Bottle Creation Fails

```bash

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Recreate bottle if needed

./scripts/create-bottle.sh
```bash

### Debug Logging

```bash

# Enable comprehensive debug logging

export WINEDEBUG=+all
export CX_LOG=1

# Run with debug logging

./scripts/launch-endfield.sh

# Check logs

tail -f ~/Library/Logs/CrossOver/*.log
```bash

## Verification and Testing

### Step 9: Test the Build

```bash

# Launch the game through the patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app

# Test with direct launch (unsupported but useful for debugging)

./scripts/launch-endfield.sh
```bash

### Performance Monitoring

```bash

# Monitor system resources during gameplay

top -l 60 -s 1 | grep -E "Endfield|wine"

# Check GPU usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization"

# Monitor memory usage

vm_stat
```bash

## Advanced Configuration

### Custom Build Options

```bash

# Set custom build options

export WINE_CONFIGURE_FLAGS="--enable-win32on64 --with-vulkan"

# Build with custom optimization

export CFLAGS="-O3 -march=native"
export CXXFLAGS="-O3 -march=native"

./scripts/build-wine.sh build
```bash

### Environment Variables

```bash

# Key environment variables for the build

export WINE_ARCH=x86_64              # Architecture
export WINE_ROSETTA=1                # Rosetta 2 usage
export CX_GRAPHICS_BACKEND=d3dmetal   # Graphics backend
export WINEMSYNC=1                   # Synchronization
export PROTON_ENABLE_INT3_HACK=1      # Anti-cheat compatibility
```sql

## Related Documentation

### Key Documentation Pages

- **[Installation Guide](installation.md)** - Complete setup instructions
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Technical Architecture](technical.md)** - Deep dive into the build process
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Performance on 16GB Macs](14-performance-on-16gb-macs.md)** - Memory-constrained system optimization

### Script Documentation

- **[Build Scripts](scripts/README.md)** - Detailed script documentation
- **[Module Swapping](05-swapping-into-crossover.md)** - Advanced deployment techniques
- **[Graphics Configuration](06-graphics-and-gptk.md)** - Graphics backend setup

## Maintenance and Updates

### Updating the Build

```bash

# Update to latest source

git pull origin main

# Reapply patches

./scripts/build-wine.sh apply

# Rebuild

./scripts/build-wine.sh build

# Redploy to CrossOver

./scripts/swap-into-crossover.sh
```bash

### Backup and Recovery

```bash

# Backup the patched CrossOver

ditto /Applications/CrossOver_Endfield_Patch.app ~/Backup/CrossOver_Endfield_Patch.app

# Backup the bottle

cp -r ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield ~/Backup/bottle-Arknights_Endfield

# Restore if needed

cp -r ~/Backup/bottle-Arknights_Endfield ~/Library/Application\ Support/CrossOver/Bottles/
```text

## Conclusion

This build process creates a custom CrossOver Wine distribution specifically optimized for running Arknights: Endfield on Apple Silicon macOS. The patched build includes:

- Anti-cheat compatibility patches
- Rosetta 2 signal handling fixes
- Graphics backend integration
- Performance optimizations
- Comprehensive debugging support

The resulting setup provides a near-native macOS gaming experience for Endfield, with performance approaching 120 FPS on Max settings on supported hardware.

## References

- [CrossOver Documentation](https://www.codeweavers.com/support/)
- [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) - Rosetta VMProtect problem
- [dw-proton Project](https://dawn.wine/) - ACE anti-cheat patches
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/) - D3DMetal integration

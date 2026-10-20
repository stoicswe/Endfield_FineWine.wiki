# Building CrossOver Wine

## Overview

This document provides comprehensive instructions for building CrossOver Wine from source for the Endfield_FineWine project. It covers the entire build process from dependencies to deployment, including troubleshooting and optimization.

## Prerequisites

### System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| macOS | 15 (Sequoia) or newer | 27.0 (tested) |
| Hardware | Apple Silicon (M-series) | M4 Pro (24 GB) |
| Rosetta 2 | Required | Installed |
| CrossOver | 26.3 | 26.3 (matching Wine ABI) |

### Dependencies

#### Homebrew Dependencies

```bash

# Core toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

#### Xcode Command Line Tools

```bash
xcode-select --install
```bash

#### Disk Space

- **Build tree**: ~5 GB
- **Build time**: ~10-60 minutes (10-core M4), longer on fewer cores

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build Dependencies

The build script handles all dependencies automatically. For manual dependency management:

```bash

# Check for required tools

which bison || echo "Install bison: brew install bison"
which clang || echo "Install clang: brew install gcenx/wine/cx-llvm"
which meson || echo "Install meson: brew install meson"
which pkg-config || echo "Install pkg-config: brew install pkg-config"
```bash

### Step 3: Build the Patched Wine

The main build script handles everything:

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile
```bash

### Step 4: Deploy into CrossOver

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# Or manual deployment

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the three patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

## Build Configuration

### Environment Variables

Set these before building:

```bash

# Build directory

export BUILDROOT="$PWD/build"

# Installation directory

export INSTALLROOT="$PWD/install"

# Compiler settings

export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"

# macOS deployment target

export MACOSX_DEPLOYMENT_TARGET=10.14

# Cross-compilation flags

export CROSSCFLAGS="-g -O2"
export CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format"
export LDFLAGS="-Wl,-headerpad_max_install_names"
```javascript

### Configure Options

The build script uses these configure options:

```bash

# 64-bit Wine build

--enable-win64 \
--with-vulkan \
--disable-tests \
--without-alsa --without-capi --without-dbus \
--without-inotify --without-oss --without-pulse \
--without-udev --without-usb --without-v4l2 --without-gsm \
--without-quicktime --without-x
```bash

### Build Commands

```bash

# Build 64-bit Wine

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# Build 32-bit on 64-bit Wine

mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"
CC=clang CXX=clang++ ../configure --enable-win32on64 \
  --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer \
  --without-gphoto --without-krb5 --without-sane \
  --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

## Post-Build Verification

### Verify Build Artifacts

```bash

# Check if build succeeded

ls -la "$BUILDROOT/wine64/bin/wine"
ls -la "$BUILDROOT/wine32on64/bin/wine32on64"

# Verify Wine

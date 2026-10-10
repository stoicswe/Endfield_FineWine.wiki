# Building CrossOver Wine

## Overview

This document provides comprehensive instructions for building CrossOver's Wine from source on Apple Silicon macOS. This is a critical step in the Endfield_FineWine project, as it enables the custom patches needed to run Arknights: Endfield through CrossOver on Apple Silicon Macs.

## Prerequisites

### System Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series) - Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |

### Dependencies

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

**⚠️ Critical Note:** `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure will fail after a multi-hour build.

## Environment Setup

```bash

# Set up environment variables

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14        # avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

## Building the Patched Wine

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Build Dependencies

```bash
./scripts/build-wine.sh deps
```bash

This script will:
- Install Homebrew dependencies
- Download CrossOver 26.3 Wine source (~142 MB)
- Initialize git repository
- Apply all patches
- Configure for 64-bit-only build
- Compile the patched Wine

### Step 3: Alternative Step-by-Step Build

If you prefer more control, you can build step by step:

```bash

# 1. Build dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver Wine source

./scripts/build-wine.sh fetch

# 3. Apply patches

./scripts/build-wine.sh apply

# 4. Configure build

./scripts/build-wine.sh configure

# 5. Build Wine

./scripts/build-wine.sh build
```bash

## Build Configuration Details

### Key Build Flags

The build uses these critical configuration options:

```bash

# 64-bit-only configuration (Endfield is 64-bit only)

--enable-win64

# Vulkan support

--with-vulkan

# Disable unnecessary components

--without-alsa --without-capi --without-dbus --without-inotify
--without-oss --without-pulse --without-udev --without-usb
--without-v4l2 --without-gsm --without-quicktime --without-x

# Minimal build (no bundled fonts/TLS/graphics libs)

```python

### Architecture Considerations

**Important:** This build produces **x86_64 Wine binaries** that run under **Rosetta 2** on Apple Silicon. This is intentional because:

- The dw-proton int3 hack (needed for ACE) is `#ifdef __x86_64__`
- Endfield is 64-bit only
- Native arm64 CrossOver is a future direction but not yet supported by community recipes

## Build Output

After successful build, you should have:

```bash

# Build directory structure

build/
├── wine-build64/
│   ├── bin/
│   │   ├── wine
│   │   └── wineserver
│   ├── lib/
│   │   └── wine/
│   │       ├── x86_64-unix/
│   │       │   ├── ntdll.so
│   │       │   └── ...
│   │       └── x86_64-windows/
│   │           ├── kernel32.dll
│   │           ├── ntoskrnl.exe
│   │           └── ...
```bash

## Verification

### Check Build Success

```bash

# Verify Wine was built

file build/wine-build64/bin/wine

# Should show: Mach-O 64-bit executable x86_64

# Check for key modules

ls -la build/wine-build64/bin/
ls -la build/wine-build64/lib/wine/x86_64-unix/
ls -la build/wine-build64/lib/wine/x86_64-windows/
```bash

### De-quarantine Built Files

```bash

# Remove quarantine attributes

sudo xattr -r -d com.apple.quarantine build/
sudo xattr -rd com.apple.FinderInfo build/
```bash

## Common Issues and Solutions

### Issue 1: Bison Version Too Old

**Symptom:** Configure fails with "Your bison version is too old"

**Solution:**
```bash

# Check current bison version

which bison
bison --version

# Install newer version

brew install bison

# Ensure it's first on PATH

export PATH="/opt/homebrew/bin:$PATH"  # or /usr/local/bin depending on Homebrew prefix
```bash

### Issue 2: Missing Dependencies

**Symptom:** Configure fails with "checking for <missing library>... no"

**Solution:** Run the deps script again or install missing packages:
```bash
brew install <missing-package>
```bash

### Issue 3: Build Takes Too Long

**Symptom:** Build stalls or takes excessive time

**Solution:**
- Ensure you have adequate disk space (~5 GB)
- Use `make -j$(sysctl -n hw.ncpu)` for parallel builds
- Monitor with `top -l 1 -o cpu -n 10 -stats command,mem`

## Advanced Build Options

### Building for Different CrossOver Versions

If you need to build for a different CrossOver version, modify the source fetch step:

```bash

# Example: Build for CrossOver 27 (if source available)

# Update the source URL in the build script

```bash

### Custom Build Configuration

```bash

# Custom configure options

CC=clang CXX=clang++ \
CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
./configure --enable-win64 --with-vulkan \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x
```bash

## Integration with Swap Script

After building, the patched Wine modules are used by the swap script:

```bash

# The swap script expects these specific module locations:

# - build/wine-build64/dlls/ntdll/ntdll.so

# - build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll

# - build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

```text

## Troubleshooting

### Build Fails with "segment DLL" Error

**Solution:** Ensure `MACOSX_DEPLOYMENT_TARGET=10.14` is set in your environment.

### Build Fails with "Your bison version is too old"

**Solution:** Install newer bison and ensure it's first on PATH.

### Build Takes Hours Then Fails

**Solution:** Check system resources and ensure all dependencies are installed before starting.

## Next Steps

After successfully building CrossOver Wine:

1. **Deploy into CrossOver:** Use `./scripts/swap-into-crossover.sh` to integrate the patched Wine into CrossOver
2. **Create Bottle:** Use `./scripts/create-bottle.sh` to set up the game bottle
3. **Install Game:** Use CrossOver GUI or command line to install the Gryphline launcher
4. **Launch Game:** Use `./scripts/launch-endfield.sh` or the launcher with `-force-d3d11`

## Related Documentation

- [Swapping Modules into CrossOver](05-swapping-into-crossover.md) - Deploy built Wine into CrossOver
- [Creating the Game Bottle](create-bottle.md) - Set up the Arknights Endfield bottle
- [Technical Architecture](technical.md) - Deep dive into how the patches work
- [Installation Guide](installation.md) - Complete setup walkthrough

## References

- [CodeWeavers CrossOver](https://www.codeweavers.com/crossover)
- [WineHQ](https://www.winehq.org/)
- [Apple Silicon Development](https://developer.apple.com/documentation/apple_silicon)
- [Rosetta 2 Documentation](https://developer.apple.com/documentation/apple_silicon/about_the_rosetta_translation_environment)

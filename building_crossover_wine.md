# Endfield_FineWine - Building CrossOver Wine

## Overview

Endfield_FineWine is a project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

### Key Components

- **Patched Wine**: Custom-built Wine with anti-cheat compatibility patches
- **Scripts**: Automated build and deployment tools
- **Documentation**: Comprehensive engineering write-up and user guides

### Why This Project Exists

- CodeWeavers rated Endfield as "Installs, Will Not Run"
- Community consensus was that CrossOver + Endfield was impossible
- This repository provides the first known working setup with full engineering documentation

## Requirements

### System Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series) - Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required - `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.2 (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |

### Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required Homebrew packages

brew install bison gnutls mingw-w64 meson pkg-config freetype sdl2 molten-vk
```bash

### Disk Space & Time Requirements

- **Build Tree**: ~5 GB
- **Build Time**: ~10 minutes on a 10-core M4, 1.5–2.5 hours cold on a 3-vCPU CI runner

## Step-by-Step Build Instructions

### 1. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### 2. Install Dependencies

```bash

# Install required Homebrew packages

brew install bison gnutls mingw-w64 meson pkg-config freetype sdl2 molten-vk

# Ensure bison is in PATH (Homebrew version must be ≥3.0)

export PATH="/opt/homebrew/bin:$PATH"  # On Apple Silicon
which bison  # Should NOT be /usr/bin/bison
```bash

### 3. Build the Patched Wine

The build process is automated through scripts. Choose one of the following approaches:

#### Option A: One-shot Build (Recommended)

```bash
./scripts/build-wine.sh all
```bash

#### Option B: Step-by-step Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Download and initialize CrossOver Wine source

./scripts/build-wine.sh fetch

# 3. Apply all patches

./scripts/build-wine.sh apply

# 4. Configure the build

./scripts/build-wine.sh configure

# 5. Build Wine

./scripts/build-wine.sh build
```bash

### 4. Apply Patches

The build script automatically applies all necessary patches. If you need to apply patches manually:

```bash

# Navigate to the Wine source directory

cd build/wine-src

# Apply all patches

git apply ../patches/*.patch

# Verify patches applied cleanly

git status
```bash

### 5. Configure the Build

The build script configures Wine with the following settings:

```bash

# Configure 64-bit only, under Rosetta (x86_64)

arch -x86_64 ./configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x
```bash

### 6. Build Wine

```bash

# Build with all available cores

make -j$(sysctl -n hw.ncpu)
```bash

## Patch Application Details

### Patch Categories

#### Stage 1: macOS-Specific Fixes

- **File**: `dlls/ntdll/unix/signal_x86_64.c`
- **Purpose**: Rosetta 2 signal handling fixes
- **Fixes**:
  - NOP handling (`0F 1F` instructions)
  - Privileged instruction detection (`mov rbx, cr3`)

#### Stage 2: dw-proton ACE Patches

- **Source**: dw-proton (Dawn Winery) project
- **Purpose**: ACE anti-cheat compatibility
- **Includes**:
  - int3-stub `KiUser*Dispatcher` spoof
  - `NtDelayExecution` via QPC timing
  - 17 `ntoskrnl.exe` em-backports

### Patch Application Script

The build script automates patch application:

```bash

# !/bin/bash

# scripts/build-wine.sh

# Apply stage 1 patches (macOS-specific)

for patch in patches/stage1-macos/*.patch; do
    git apply "$patch"
done

# Apply stage 2 patches (dw-proton)

for patch in patches/stage2-dwproton/*.patch; do
    git apply "$patch"
done

echo "All patches applied successfully"
```bash

## Deployment into CrossOver

### Automated Deployment

```bash

# Deploy into CrossOver (recommended)

./scripts/swap-into-crossover.sh
```bash

### Manual Deployment

If you prefer manual deployment:

```bash

# 1. Create a copy of CrossOver

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Backup original modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 3. Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 4. Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5. Code sign and verify

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle with:
- D3DMetal graphics backend
- DLSS enabled
- MSync enabled

## Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or use command line:
   ```bash
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

## Run the Game

### Using the Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. In the launcher, use the dropdown next to Start → **"Launch with DirectX 11"**

### Direct Launch

```bash

# Using the provided script

./scripts/launch-endfield.sh

# Or directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Troubleshooting

### Common Issues

#### Issue: "CrossOver.app is version X, expected 26.2"

**Solution**: Ensure you're using CrossOver 26.2. The swap requires matching Wine ABI.

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**:
1. Click Cancel (not Move to Trash)
2. Re-run `./scripts/swap-into-crossover.sh`
3. If manually edited, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

#### Issue: ACE "driver error 13"

**Solution**: Verify swap paths and that you're launching the patched app.

#### Issue: White/blank screen

**Solution**: Run the game in DirectX 11 mode:
- Use launcher's "Launch with DirectX 11"
- Or add `-force-d3d11` to launch command

### Debug Logging

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine command with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Additional Resources

### Related Documentation

- **[Installation Guide](docs/installation.md)**: Complete setup instructions
- **[Graphics Performance](docs/graphics-performance.md)**: Graphics backend options and GPTK4
- **[Troubleshooting](docs/troubleshooting.md)**: Common issues and solutions
- **[Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md)**: Memory-constrained Mac optimization
- **[Working Solution](docs/13-working-solution.md)**: The complete working setup
- **[Building CrossOver Wine](docs/04-building-crossover-wine.md)**: Detailed build instructions

### Scripts Reference

- **[Scripts README](scripts/README.md)**: All available scripts and their usage
- **[Build Script](scripts/build-wine.sh)**: Wine build automation
- **[Swap Script](scripts/swap-into-crossover.sh)**: Deployment into CrossOver
- **[Bottle Script](scripts/create-bottle.sh)**: Bottle creation
- **[Launch Script](scripts/launch-endfield.sh)**: Game launch with debugging

### Engineering Reference

- **[ACE Anti-Cheat](docs/01-ace-anticheat-and-endfield.md)**: ACE compatibility details
- **[dw-proton Patches](docs/02-dwproton-ace-patches.md)**: Patch-level inventory
- **[Rosetta Spoofing](docs/07-rosetta-and-windows-spoofing.md)**: Environment detection and spoofing
- **[Graphics Architecture](docs/06-graphics-and-gptk.md)**: Graphics backend details

## License

- **Scripts and Documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights

## Support

For issues and support, refer to the project's issue tracker and documentation. The project is actively maintained with regular updates and improvements.

---

This documentation provides a comprehensive guide to building and deploying Endfield_FineWine for running Arknights: Endfield on Apple Silicon Macs. The project represents a significant achievement in macOS gaming compatibility, solving what was previously considered an impossible configuration.

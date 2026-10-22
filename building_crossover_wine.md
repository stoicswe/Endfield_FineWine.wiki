# Building CrossOver Wine for Arknights: Endfield

## Overview

This document provides comprehensive instructions for building, deploying, and configuring a custom CrossOver Wine installation specifically tailored for running Arknights: Endfield on Apple Silicon Macs. The build includes anti-cheat patches, graphics optimizations, and Rosetta 2 compatibility fixes.

## Prerequisites

### System Requirements

| Requirement | Minimum | Recommended |
|-------------|----------|-------------|
| **macOS** | 15 (Sequoia) or newer | 27.0 (tested) |
| **Hardware** | Apple Silicon (M-series) | M4 Pro (24 GB) |
| **Storage** | 5 GB for build tree | 10 GB+ for full setup |
| **Memory** | 8 GB | 24 GB+ |
| **Rosetta 2** | Required | Pre-installed |

### Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Essential build tools

brew install bison git make pkg-config mingw-w64 meson

# CrossOver Wine build dependencies

brew install freetype gnutls sdl2

# Optional: GPTK4 for enhanced graphics

# Download from Apple Game Porting Toolkit

```bash

### CrossOver Installation

1. **Download and install licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Verify installation:
   ```bash
   /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

## Building Patched Wine

### Step 1: Clone Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build Dependencies

```bash

# Install required dependencies

./scripts/build-wine.sh deps
```bash

**Note:** This script handles Homebrew installations and dependency management.

### Step 3: Fetch Wine Source

```bash
./scripts/build-wine.sh fetch
```bash

This downloads CrossOver 26.3 Wine source (~142 MB) and initializes the git repository.

### Step 4: Apply Patches

```bash
./scripts/build-wine.sh apply
```bash

Applies all 24 patches verified to apply cleanly to CrossOver 26.3's Wine 11.0.

### Step 5: Configure Build

```bash

# Ensure Rosetta 2 is active

softwareupdate --install-rosetta --agree-to-license

# Configure 64-bit-only build for macOS

arch -x86_64 ./configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa \
  --without-capi \
  --without-dbus \
  --without-inotify \
  --without-oss \
  --without-pulse \
  --without-udev \
  --without-usb \
  --without-v4l2 \
  --without-gsm \
  --without-quicktime \
  --without-x
```bash

### Step 6: Build Wine

```bash

# Build with all available cores

make -j$(sysctl -n hw.ncpu)
```bash

**Build Time:** ~20-60 minutes depending on hardware

## Deploying into CrossOver

### Method 1: Scripted Deployment (Recommended)

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh
```bash

This script:
1. Creates a backup of the original CrossOver
2. Copies patched modules into the CrossOver bundle
3. Applies necessary rpath fixes for D3DMetal
4. Re-signs the bundle with ad-hoc signature
5. Verifies the installation

### Method 2: Manual Deployment

```bash

# Create backup

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Paths

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Creating the Bottle

### Step 1: Create Bottle Configuration

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle with:
- D3DMetal backend with DLSS
- MSync enabled
- Graphics optimizations

### Step 2: Install Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Install into the bottle:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash

## Running the Game

### Method 1: Using Launch Script

```bash

# Easy launcher script with wineserver cleanup

./scripts/launch-endfield.sh
```bash

### Method 2: Direct Wine Invocation

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

### Method 3: Using Launcher

1. Open CrossOver → "Arknights Endfield" bottle
2. Click the GRYPHLINK launcher
3. **Important:** If the launcher crashes immediately, use the direct wine path instead

## Graphics Backend Selection

### Recommended Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| **Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance, memory efficient |
| **Launch Flag** | `-force-d3d11` | Required for DX11 rendering |
| **Upscaling** | TAAU or AMD FSR3 | DLSS requires DXMT NGX fix |
| **MSync** | Enabled | Improves frame pacing |

### Backend Comparison

| Backend | Performance | Memory Usage | Mod Support | Notes |
|---------|-------------|--------------|-------------|-------|
| **DXMT** | ⭐ Best | ~8-12 GB | ✅ Full | Recommended |
| **D3DMetal** | 🔶 Good | ~16 GB | ⚠️ Unknown | Works but slower |
| **DXVK** | ❌ Poor | Higher | ❌ Fails | Heavy shader compilation |

### Installing GPTK4 (Optional)

> **Note:** GPTK4 is evaluation-only software from Apple. Download it yourself.

```bash

# Mount Apple's GPTK DMG

# Then apply to patched CrossOver

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Debug Logging

### Enable Debug Logging

```bash

# Lightweight: Wine errors only

DEBUG=light ./scripts/launch-endfield.sh

# Full: Complete CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Or direct wine with specific channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+loaddll,+seh" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The swapped modules must match the build's Wine 11.0 ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Click Cancel (not Move to Trash), then re-run `./scripts/swap-into-crossover.sh`. This rebuilds and re-seals the bundle.

### Issue 3: ACE "driver error 13"

**Solution:** Verify you're launching from the patched app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver.

### Issue 4: Launcher crashes immediately

**Solution:** Launch the launcher through the direct wine path:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 5: White/blank screen after game update

**Solution:** The game may have reset to DirectX 12. Force DirectX 11:
- Use launcher's "Launch with DirectX 11" option
- Or launch with `-force-d3d11` flag

## Performance Optimization

### Memory Management

```bash

# Monitor system resources during gameplay

sysctl vm.swapusage
memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### Settings for 16 GB Macs

| Setting | Recommended Value | Reason |
|---------|-------------------|--------|
| **Texture Quality** | Medium | Main memory lever |
| **Graphics Quality** | Very Low → Custom | Reduces draw calls |
| **Resolution** | 1800×1169 (or 70-80% render scale) | Balances quality/performance |
| **DLSS** | DLAA (native-resolution AA) | Sharpest image |
| **Frame Cap** | 60 (or 120 if stable) | Smoother pacing |

## Advanced Configuration

### Environment Variables

```bash

# Set backend before launching

export CX_GRAPHICS_BACKEND=dxmt
export WINEMSYNC=1

# Launch with custom graphics args

export GFXARGS="-force-d3d11"
./scripts/launch-endfield.sh
```yaml

### Bottle Configuration

Edit the bottle's `cxbottle.conf`:
```ini
"DXMT_ENABLE_NVEXT" = "1"
"CX_GRAPHICS_BACKEND" = "dxmt"
"CX_ACTIVE_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
```text

## Verification Checklist

- [ ] CrossOver 26.3 installed
- [ ] Rosetta 2 active
- [ ] Patched Wine built successfully
- [ ] Patched CrossOver app verified
- [ ] Bottle created with correct settings
- [ ] Gryphline launcher installed
- [ ] Game launches past login screen
- [ ] Graphics rendering correctly
- [ ] ACE anti-cheat passes

## Additional Resources

- [Technical Architecture](docs/technical.md) - Deep dive into how the compatibility layer works
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained system optimization

## Support

For issues and support, refer to the project's GitHub repository and documentation. The development community actively maintains this compatibility layer for Arknights: Endfield on macOS.

# Endfield_FineWine - Installation Documentation

**⚠️ Important Note:** Endfield_FineWine is **not a Python package** and does not have pip/conda installation methods. It's a collection of scripts, patches, and documentation for running Arknights: Endfield on Apple Silicon macOS through CrossOver Wine. This documentation covers the actual installation methods for this project.

## Project Overview

Endfield_FineWine provides compatibility patches to run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine. It includes:

- Novel Rosetta 2 bug fixes for VMProtect/TenProtect anti-cheat
- dw-proton anti-cheat patches ported to CrossOver
- Surgical module replacement into CrossOver
- Graphics translation optimizations (GPTK4/D3DMetal, DXMT)
- Comprehensive installation and troubleshooting documentation

## System Requirements

### Minimum Requirements

- **macOS:** 15 (Sequoia) or newer (tested on 27.0, 26.5)
- **Hardware:** Apple Silicon (M-series) - Intel not supported
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver:** Licensed version 26.3 (specific version required for Wine ABI compatibility)
- **Disk Space:** ~5 GB for build tree, ~10-20 GB runtime
- **Time:** ~10-60 minutes for build, ~20-60 minutes for compilation

### Recommended Setup

- Apple Silicon Mac with active cooling (MacBook Pro, Mac Studio, Mac mini)
- 24 GB+ unified memory for optimal performance
- macOS 27.0 or latest stable release
- Licensed CrossOver from [codeweavers.com](https://www.codeweavers.com/crossover)

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The easiest method for most users is the provided GUI patcher:

1. **Download the Patcher:**
   ```bash

# Download from releases page

   curl -L https://github.com/stoicswe/Endfield_FineWine/releases/latest/download/Endfield_FineWine_Patcher.app.zip -o Endfield_FineWine_Patcher.app.zip
   unzip Endfield_FineWine_Patcher.app.zip
   mv Endfield_FineWine_Patcher.app /Applications/
```bash

2. **Run the Patcher:**
   ```bash
   open /Applications/Endfield_FineWine_Patcher.app
```bash

3. **Choose Setup Option:**
  - **Create Patched Copy…**: Creates patched CrossOver only
  - **Automated Setup…**: Full fresh install (recommended for new users)

4. **Follow GUI Instructions:**
  - Select your licensed CrossOver 26.3 installation
  - Optionally install GPTK4/D3DMetal 4 (requires mounting Apple's DMG)
  - Download Gryphline installer when prompted
  - Review bottle settings (Windows 11 64-bit, D3DMetal, DLSS, MSync by default)

### Method 2: Manual Build and Installation (Advanced)

#### Step 1: Clone and Prepare Repository

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify the repository structure

ls -la
```bash

#### Step 2: Install Dependencies

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required packages

brew install bison git make wget pkg-config mingw-w64 meson

# Set up environment variables

export PATH="/opt/homebrew/bin:$PATH"
export BISON="$(brew --prefix bison)/bin/bison"
export CC="$(brew --prefix llvm)/bin/clang"
export CXX="$(brew --prefix llvm)/bin/clang++"
export MACOSX_DEPLOYMENT_TARGET=15.0
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

#### Step 3: Build Patched Wine

```bash

# Build the patched Wine (this takes 20-60 minutes)

./scripts/build-wine.sh all

# Or build step by step

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply     # Apply all patches
./scripts/build-wine.sh configure # Configure 64-bit-only Wine
./scripts/build-wine.sh build     # Compile Wine
```bash

#### Step 4: Deploy into CrossOver

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# Or manual deployment (advanced)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup original modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 5: Create Bottle and Install Game

```bash

# Create the game bottle

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Install the Gryphline launcher into the bottle

# Method A: Using CrossOver GUI

# - Open CrossOver_Endfield_Patch.app

# - Select "Arknights Endfield" bottle

# - Choose "Install Application into Bottle"

# - Run GRYPHLINK_*.exe from Downloads

# Method B: Using wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

#### Step 6: Run the Game

```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# Or using wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Graphics Backend Selection

### Recommended Configuration

```bash

# For best performance and compatibility

CX_GRAPHICS_BACKEND=dxmt

# Add -force-d3d11 flag when launching

```javascript

### Available Backends

- **D3DMetal**: DirectX 11/12 → Metal (requires GPTK4 for best performance)
- **DXMT**: DirectX 11 → Metal (recommended, better performance)
- **DXVK**: DirectX 10/11 → Vulkan → MoltenVK (fallback)
- **Auto**: Let CrossOver choose

### Set Bottle Backend

```bash

# Update existing bottle settings

MSYNC=1 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Or manually edit cxbottle.conf

cat >> ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf << EOF
"CX_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
EOF
```bash

## GPTK4 Installation (Optional but Recommended)

GPTK4 provides significant performance improvements (120 FPS, 50% less RAM):

```bash

# 1. Download from Apple

# Visit: https://developer.apple.com/games/game-porting-toolkit/

# Download "Evaluation environment for Windows games 4.x" DMG

# 2. Mount and apply to patched CrossOver

GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"

# Replace D3DMetal libraries

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Re-seal

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "GPTK4 installed"
```bash

## Verification Steps

### Basic Verification

```bash

# 1. Check if patched CrossOver exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# 2. Verify bottle was created

ls -la ~/Library/Application\ Support/CrossOver/Bottles/

# 3. Test game launch (should reach login screen)

./scripts/launch-endfield.sh
```bash

### Debug Logging

```bash

# Light debugging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debugging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+loaddll,+seh" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The patched Wine modules must match the CrossOver build's Wine ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run the swap script:
```bash
./scripts/swap-into-crossover.sh
```bash

### Issue 3: Launcher crashes immediately

**Solution:** Use direct wine path instead of GUI:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 4: White screen / DX12 failure

**Solution:** Force DirectX 11:
```bash

# Using launcher

# In Gryphline launcher: select "Launch with DirectX 11"

# Or using command line:

./scripts/launch-endfield.sh  # includes -force-d3d11
```bash

### Issue 5: Missing d3dx.ini (mod loading)

**Solution:** Ensure XXMI/EFMI is installed properly:
```bash

# Check if EFMI folder exists

ls -la ~/Library/Application\ Support/XXMI\ Launcher/EFMI/

# Verify d3dx.ini exists

ls -la ~/Library/Application\ Support/XXMI\ Launcher/EFMI/d3dx.ini
```sql

## Additional Resources

### Documentation

- [Installation Guide](docs/installation.md) - Detailed step-by-step instructions
- [Graphics Performance](docs/graphics-performance.md) - Backend selection and optimization
- [Technical Architecture](docs/technical.md) - Under-the-hood explanation
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions

### Scripts Reference

- [Scripts README](scripts/README.md) - All available scripts and their purposes
- [Build Scripts](scripts/build-wine.sh) - Wine compilation scripts
- [Launch Script](scripts/launch-endfield.sh) - Game launch helper

### Performance Documentation

- [Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained machine optimization
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison and settings

## License and Credits

- **Scripts and Documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **CrossOver:** Proprietary (licensed from CodeWeavers)
- **Apple GPTK:** Evaluation-only software (download from Apple)

## Support

For issues and questions:
1. Check the [troubleshooting guide](docs/troubleshooting.md)
2. Review the [technical documentation](docs/technical.md)
3. Check the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine) for updates
4. Search for existing issues before reporting new ones

---

**Note:** This project requires a licensed copy of CrossOver and Arknights: Endfield. It is compatibility work (similar to Valve's Proton on Linux) and does not modify game logic or circumvent DRM.

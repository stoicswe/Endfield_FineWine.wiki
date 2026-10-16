# Endfield_FineWine — Comprehensive Installation Documentation

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the ACE anti-cheat, rendering through Apple's D3DMetal, into the login screen and gameplay.

---

## 📋 Overview

This project provides compatibility patches for CrossOver Wine to run **Arknights: Endfield** on Apple Silicon Macs. It includes:

- Two novel Rosetta 2 signal handling fixes
- A port of dw-proton anti-cheat patches
- Surgical module replacement into CrossOver
- Graphics translation pipeline optimization

**Note:** This is compatibility work (like Valve's Proton on Linux) — no in-game advantages, no modified game logic, no DRM circumvention.

---

## ⚡ Quick Start

### Using the Patcher.app (Recommended)

1. Download the latest release patcher from: https://github.com/stoicswe/Endfield_FineWine/releases
2. Run the patcher and follow the GUI instructions
3. The patcher will:
  - Create a patched CrossOver copy
  - Install GPTK4 if you mount Apple's Game Porting Toolkit DMG
  - Create a double-clickable `Arknights Endfield.app` launcher

### Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh

# Run the game

open /Applications/CrossOver_Endfield_Patch.app
```text

---

## 📊 System Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Required | `xcode-select --install` |
| **Homebrew** | Required | [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB for build tree | Build takes ~10-60 min |
| **GPTK4** | Optional (recommended) | Apple's Game Porting Toolkit 4 |

---

## 🛠️ Dependencies Installation

### Homebrew Dependencies

```bash

# Core toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional for DXMT

brew install meson glslang
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Rosetta 2 Installation

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

---

## 📦 Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

1. **Download the Patcher**
  - Visit the releases page: https://github.com/stoicswe/Endfield_FineWine/releases
  - Download the latest release patcher

2. **Run the Patcher**
   ```bash

# Double-click the patcher or run from terminal

   open Endfield_FineWine_Patcher.app
```bash

3. **Optional: Install GPTK4**
  - Mount Apple's "Evaluation environment for Windows games..." DMG
  - The patcher will automatically detect and install GPTK4 if available

4. **Launch the Patched CrossOver**
  - The patcher creates `/Applications/CrossOver_Endfield_Patch.app`
  - This is the app you should launch, NOT the stock CrossOver

### Method 2: Manual Build and Installation

#### Step 1: Clone and Build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build everything (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver

```bash

# This creates the patched CrossOver app

./scripts/swap-into-crossover.sh
```bash

#### Step 3: Create the Bottle

```bash

# Creates "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```bash

#### Step 4: Install the Game

1. Download the Gryphline launcher from: https://endfield.gryphline.com
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or run:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

---

## ✅ Verification Steps

### Verify the Patched CrossOver

```bash

# Check that the patched app exists and is signed

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Verify the patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### Verify the Bottle

```bash

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Verify backend is set

grep CX_GRAPHICS_BACKEND ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

### Test Game Launch

```bash

# Using the launcher app

open /Applications/Crossfield_Endfield_Patch.app

# Or using the script

./scripts/launch-endfield.sh
```bash

### Check Debug Logs

```bash

# For lightweight debugging

./scripts/launch-endfield.sh DEBUG=light

# For full debugging

./scripts/launch-endfield.sh DEBUG=1
```text

---

## 🐧 Platform-Specific Instructions

### macOS (Apple Silicon)

#### Rosetta 2 Setup

```bash

# Install Rosetta 2 if not already installed

softwareupdate --install-rosetta --agree-to-license

# Verify Rosetta is active

sysctl -n sysctl.proc_translated
```bash

#### File Permissions

```bash

# Ensure scripts are executable

chmod +x scripts/*.sh
chmod +x scripts/*.command
```bash

### Linux (For reference)

```bash

# Install dependencies

sudo apt-get update
sudo apt-get install -y git build-essential wget

# Clone and build

git clone <repo-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

### Windows (WSL/Subsystem)

```bash

# Install WSL if not already installed

wsl --install

# In WSL

sudo apt-get update
sudo apt-get install -y git build-essential wget
```bash

---

## 📦 Dependency Management

### Homebrew (macOS)

```bash

# Install all required dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
  freetype gnutls molten-vk sdl2 meson glslang

# Verify installations

brew list --versions bison git make clang mingw-w64 pkg-config
```python

### Conda (Alternative)

```bash

# Create conda environment

conda create -n endfield-fine-wine python=3.9
conda activate endfield-fine-wine

# Install Python dependencies (if any)

pip install -r requirements.txt
```python

### Manual Installation

```bash

# For dependencies without Homebrew support

# Follow upstream documentation for each component

# Example for Mingw-w64

wget https://sourceforge.net/projects/mingw-w64/files/latest/mingw-w64-x86_64-8.1.0.tar.gz
tar -xzf mingw-w64-x86_64-8.1.0.tar.gz
cd mingw-w64-x86_64-8.1.0
./configure --prefix=/opt/mingw-w64 --enable-static --disable-shared
make -j$(sysctl -n hw.ncpu)
sudo make install
```bash

---

## 🔧 Advanced Configuration

### Setting Graphics Backend

```bash

# Modify bottle configuration

cat >> ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf << EOF
"Graphics" = {
    "CX_GRAPHICS_BACKEND" = "dxmt"
    "DXMT_ENABLE_NVEXT" = "1"
    "WINEMSYNC" = "1"
}
EOF

# Reapply settings to existing bottle

MSYNC=1 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh
```bash

### Custom Launch Options

```bash

# Launch with specific graphics arguments

./scripts/launch-endfield.sh -force-d3d11

# Or use wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## ⚠️ Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you have CrossOver 26.3 installed. The patched modules must match the build's Wine 11.0 ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
```bash

# Cancel the damage dialog (don't move to Trash)

# Re-run the swap script

./scripts/swap-into-crossover.sh
```bash

### Issue 3: ACE "driver error 13"

**Solution:**
```bash

# Verify you're launching the patched app

open /Applications/CrossOver_Endfield_Patch.app

# NOT the stock CrossOver.app

open /Applications/CrossOver.app
```bash

### Issue 4: White/Blank Screen

**Solution:**
```bash

# Force DirectX 11 renderer

./scripts/launch-endfield.sh -force-d3d11

# Or use the launcher's "Launch with DirectX 11" option

```python

### Issue 5: Game stopped launching after update

**Solution:**
```bash

# Clear the pipeline cache

rm ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin
```python

### Issue 6: High Resolution Mode renders white screen

**Solution:** Leave High Resolution Mode off (see docs/13 for details).

---

## 📚 Technical Notes

### Build Process Overview

1. **Dependencies**: Homebrew packages, Xcode CLT
2. **Source Fetch**: Download CrossOver 26.3 Wine source (~142 MB)
3. **Patch Application**: Apply 24 patches (verified to apply cleanly)
4. **Configuration**: 64-bit-only, under `arch -x86_64` (Rosetta host)
5. **Build**: `make -j` (multi-hour process)

### Module Swap Architecture

Only three core modules are swapped:
- `ntdll.so` (Rosetta 2 signal handling fixes + QPC timing)
- `kernel32.dll` (KiUser*Dispatcher int3 spoof)
- `ntoskrnl.exe` (17 backported NT kernel functions)

### Graphics Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen |

---

## 🚀 Performance Optimization

### For 16 GB Macs

- Close browsers, Discord, and other heavy background apps
- Use `-force-d3d11` launch flag
- Set in-game resolution to 1080p or use 70-80% render scale
- Enable MSync in bottle settings
- Use TAAU or AMD FSR3 with stock DXMT

### For Better Performance

```bash

# Optimal DX11 setup

CX_GRAPHICS_BACKEND=dxmt -force-d3d11

# With GPTK4 (recommended)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

---

## 📖 Related Documentation

- **[Installation Guide](docs/installation.md)** - Detailed setup instructions
- **[Technical Architecture](docs/technical.md)** - Under the hood explanation
- **[Graphics Performance](docs/graphics-performance.md)** - Backend optimization
- **[Troubleshooting](docs/troubleshooting.md)** - Common issues and solutions
- **[Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md)** - Memory-constrained optimization

---

## 🔄 Updating and Maintenance

### Updating the Build

```bash

# Pull latest changes

git pull origin main

# Rebuild with new patches

./scripts/build-wine.sh all

# Update the patched CrossOver

./scripts/swap-into-crossover.sh

# Update bottle settings

./scripts/create-bottle.sh
```bash

### Reverting Changes

```bash

# Revert to stock CrossOver

./scripts/swap-into-crossover.sh --revert

# Restore original bottle

./scripts/create-bottle.sh --revert
```text

---

## 📞 Support and Community

- **GitHub Issues**: https://github.com/stoicswe/Endfield_FineWine/issues
- **Discussions**: Feature requests and questions
- **Bug Reports**: Include debug logs using `DEBUG=1 ./scripts/launch-endfield.sh`

---

## 📝 License and Credits

- **Scripts and Documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **Credits**: dw-proton, CodeWeavers, Apple GPTK, MoltenVK contributors

---

## ✅ Final Checklist

Before running the game, ensure:
- [ ] CrossOver 26.3 is installed
- [ ] Rosetta 2 is active
- [ ] Xcode CLT is installed
- [ ] Homebrew dependencies are installed
- [ ] The patched CrossOver app exists
- [ ] The bottle is created and configured
- [ ] The game is installed in the bottle
- [ ] Graphics backend is set to DXMT with `-force-d3d11`

You should now be able to launch Arknights: Endfield and reach the login screen! 🎮

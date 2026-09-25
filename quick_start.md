# Endfield_FineWine - Quick Start Guide

## Overview

**Endfield_FineWine** is a project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, using patches from the `dw-proton` project as the foundation.

> **Note:** This project does NOT bypass anti-cheat, but rather adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

## Quick Start Options

You have two main options to get started:

1. **Simple:** Use the pre-built patcher app (recommended for most users)
2. **Advanced:** Build and install everything manually (for developers and power users)

---

## Option 1: Using the Patcher App (Recommended)

### Prerequisites

- **Apple Silicon Mac** (M-series, Intel not supported)
- **macOS 15 (Sequoia)** or newer (tested on 27.0 / 26.5)
- **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- **Licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover)
- **The game** - Arknights: Endfield (licensed copy)

### Step-by-Step

1. **Download the Patcher App**
  - Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest release patcher app

2. **Install CrossOver**
  - Download and install licensed CrossOver 26.3
  - **Important:** Use version 26.3 specifically - the patched modules must match this version's Wine ABI

3. **Run the Patcher**
  - Open the downloaded patcher app
  - Follow the on-screen instructions to deploy the patched Wine into CrossOver

4. **Create the Bottle**
  - Open the patched CrossOver app
  - Create a new bottle named "Arknights Endfield"
  - Select **Windows 11 64-bit** with these settings:
    - **Graphics:** D3DMetal
    - **DLSS:** On
    - **MSync:** On

5. **Install the Game**
  - Use CrossOver's GUI to install the Gryphline launcher into the bottle
  - Alternatively, use command line:
     ```bash
     /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
       --bottle "Arknights Endfield" \
       --wait-children \
       ~/Downloads/GRYPHLINK_<version>.exe
```python

6. **Launch the Game**
  - Open the patched CrossOver app (NOT the stock CrossOver)
  - Select the "Arknights Endfield" bottle
  - Launch the Gryphline launcher
  - **Important:** Use **"Launch with DirectX 11"** (dropdown next to Start button)
  - The plain Start button uses Vulkan renderer which shows white screen under CrossOver 26.3

---

## Option 2: Manual Build and Installation (Advanced)

### System Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Command line tools |
| **Homebrew** | [brew.sh](https://brew.sh) | For dependencies |
| **Disk Space** | ~5 GB for build tree | Build takes ~10-60 min |

### Step-by-Step Manual Build

#### 1. Clone and Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Install dependencies

brew install bison gnutls mingw-w64 meson pkg-config sdl2

# Ensure bison is first in PATH (Homebrew version ≥3.0)

export PATH="/opt/homebrew/bin:$PATH"  # On Apple Silicon
```bash

#### 2. Build the Patched Wine

```bash

# Build everything (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or build step by step

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply     # Apply all patches
./scripts/build-wine.sh configure # Configure 64-bit Wine
./scripts/build-wine.sh build     # Build Wine
```bash

**Notes:**
- The build runs under `arch -x86_64` (Rosetta host)
- Build time: ~20-60 minutes on M4, longer on fewer cores
- The build is intentionally minimal (no graphics libs bundled)

#### 3. Deploy into CrossOver

```bash

# Deploy patched Wine into CrossOver (recommended)

./scripts/swap-into-crossover.sh

# Or manual deployment (advanced)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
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

# Set rpath for cxcompatdb loading

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

#### 4. Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# Or manually create bottle with these settings:

# - Windows version: Windows 11 64-bit

# - Graphics: D3DMetal

# - DLSS: On

# - MSync: On

```bash

#### 5. Install the Game

```bash

# Install Gryphline launcher into the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe

# Keep default install location

# Log in and let launcher download the game

```javascript

#### 6. Run the Game

**Using the Launcher (Recommended):**
```bash

# Open the patched CrossOver app

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher:

# 1. Select "Arknights Endfield" bottle

# 2. Double-click GRYPHLINK

# 3. Use dropdown next to Start → "Launch with DirectX 11"

```bash

**Direct Launch (Alternative):**
```bash

# Using the provided script

./scripts/launch-endfield.sh

# Or manually

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

---

## Important Notes & Tips

### Graphics Settings

**⚠️ CRITICAL:** Endfield must run in DirectX 11 mode
- The game defaults to Vulkan/DX12, which fail under CrossOver 26.3
- Use **"Launch with DirectX 11"** in the launcher or `-force-d3d11` flag
- A game update can reset the renderer back to Vulkan/DX12 - re-select DirectX 11

### Performance Tips

- **Quit background apps** before playing (browsers, Discord, etc.)
- **Use DirectX 11 mode** for better performance
- **Enable MSync** in bottle settings (already configured by `create-bottle.sh`)
- **Leave High Resolution Mode OFF** (causes white screen)
- **Use DLSS** if NVIDIA GPU is available

### Common Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 specifically |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` |
| **White/blank screen** | Use DirectX 11 mode (`-force-d3d11`) |
| **ACE "driver error 13"** | Verify you're using the patched app, not stock CrossOver |
| **GRYPHLINK not listed** | Re-register: `cxmenu --bottle "Arknights Endfield" --install` |

---

## Debug Logging

To capture debug logs:

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Or direct wine call with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## Further Resources

- **[Installation Guide](docs/installation.md)** - Complete setup instructions
- **[Graphics Performance](docs/graphics-performance.md)** - Graphics backend details
- **[Troubleshooting](docs/troubleshooting.md)** - Common issues and fixes
- **[Technical Architecture](docs/technical.md)** - How it works under the hood
- **[Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md)** - For memory-constrained systems

---

## System Requirements Summary

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon Mac (M-series) |
| **macOS** | 15 (Sequoia) or newer |
| **Rosetta** | Required (x86_64 Wine build) |
| **CrossOver** | 26.3 (licensed) |
| **Game** | Licensed Arknights: Endfield |
| **Time** | ~5 GB build space, 20-60 min build time |
| **Memory** | 24 GB+ recommended, 16 GB playable with settings |

---

## Getting Help

- Check the **[Troubleshooting Guide](docs/troubleshooting.md)** for common issues
- Review the **[Technical Documentation](docs/technical.md)** for deeper understanding
- Use the **debug logging** options to capture detailed error information
- Refer to the **[Performance Guide](docs/14-performance-on-16gb-macs.md)** for optimization tips

---

**Enjoy running Arknights: Endfield on your Apple Silicon Mac!** 🎮

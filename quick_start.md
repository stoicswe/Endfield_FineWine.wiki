# Endfield_FineWine — Quick Start Guide

## Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine installation. This project solves the "Installs, Will Not Run" issue that CodeWeavers reported for this game on macOS.

### What This Project Does

- ✅ Patches CrossOver's Wine to support Endfield's anti-cheat system
- ✅ Provides compatibility edits for near-native macOS gaming experience  
- ✅ Optimizes graphics translation from DX11/Vulkan to Apple's D3DMetal
- ✅ Includes two novel Rosetta 2 bug fixes for signal handling
- ✅ Ports dw-proton anti-cheat patches for kernel compatibility

> **⚠️ Important**: This project requires a licensed copy of:
> - **Arknights: Endfield** (game)
> - **CrossOver** (licensed from codeweavers.com)
> - **Rosetta 2** (pre-installed on Apple Silicon)

---

## Prerequisites

### Hardware Requirements

- **Apple Silicon Mac** (M-series, not Intel)
- **Active cooling** (MacBook Pro, Mac Studio, Mac mini recommended)
- **24 GB+ RAM** (16 GB works but with limitations)
- **macOS 15 (Sequoia) or newer** (tested on 27.0)

### Software Requirements

```bash

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (optional but recommended)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Required Software

- **CrossOver 26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Arknights: Endfield** (installed via Gryphline launcher)
- **Apple Silicon** (M-series Mac)

---

## Quick Start Options

### Option 1: Using the Patcher.app (Recommended)

The easiest way to get started is with the FineWine Patcher.app:

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Mount Apple's GPTK4 DMG** (optional but recommended for best performance)
3. **Run the Patcher.app** and follow the guided setup

#### Patcher Features

- Automatically builds the patched Wine
- Swaps modules into CrossOver
- Creates the "Arknights Endfield" bottle
- Installs GPTK4 if DMG is mounted
- Generates the double-clickable launcher

### Option 2: Manual Build and Installation

For advanced users who want full control:

```bash

# 1. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Build the patched Wine (takes 20-60 minutes)

./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the bottle

./scripts/create-bottle.sh

# 5. Install the game

# Open CrossOver_Endfield_Patch.app and install via bottle

```bash

---

## Step-by-Step Setup (Manual Method)

### Step 1: Clone and Build

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (this may take 20-60 minutes)

./scripts/build-wine.sh all
```yaml

**Build Notes:**
- Requires Homebrew dependencies (bison, mingw-w64, meson, pkg-config)
- Builds x86_64-only Wine under Rosetta 2
- Applies 24 patches to CrossOver's Wine 11.0
- ~5 GB disk space required

### Step 2: Deploy into CrossOver

```bash

# Deploy the patched Wine into CrossOver

./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies CrossOver.app to a staging area
2. Swaps in the three patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. Re-signs the bundle
4. Creates a double-clickable "Arknights Endfield.app" launcher

### Step 3: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

This creates:
- Windows 11 64-bit bottle
- D3DMetal + DLSS + MSync enabled
- Ready for game installation

### Step 4: Install the Game

1. **Open** `/Applications/CrossOver_Endfield_Patch.app`
2. **Navigate** to the "Arknights Endfield" bottle
3. **Install Application** → select the Gryphline launcher
4. **Log in** and let the launcher download the game

---

## Running the Game

### Method 1: Using the Launcher (Recommended)

**Double-click** the generated `Arknights Endfield.app` next to the patched CrossOver. This opens the Gryphline launcher through the direct wine path.

### Method 2: Direct Game Launch

Once the game is installed, you can launch it directly:

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Graphics Configuration

### Recommended Settings

| Setting | Recommended Value | Notes |
|---------|------------------|-------|
| **Graphics Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance |
| **Launch Flag** | `-force-d3d11` | Required for Endfield |
| **Upscaling** | TAAU or AMD FSR3 | DLSS needs NGX fix |
| **MSync** | Enabled | Improves performance |

### Backend Comparison

| Backend | Performance | Mod Support | Notes |
|---------|-------------|-------------|-------|
| **DXMT** | ⭐⭐⭐⭐⭐ | ✅ Full | Recommended for best experience |
| **D3DMetal** | ⭐⭐⭐ | ✅ Full | Works but slower |
| **DXVK** | ⭐⭐ | ❌ Limited | Heavy shader compilation |

### Setting Graphics in CrossOver

1. Open `CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Go to **Advanced Settings → Graphics**
4. Choose **DXMT** backend
5. Enable **MSync**
6. Launch via the launcher with **Launch with DirectX 11**

---

## Performance Tips

### For Better FPS

- **Close background apps** (browsers, Discord, etc.)
- **Use TAAU upscaling** (recommended for stock DXMT)
- **Set resolution to 1080p** or use 70-80% render scale
- **Enable MSync** in bottle settings
- **Use GPTK4** if available (optional upgrade)

### For 16 GB Macs

- **Lower texture quality** first (memory is the bottleneck)
- **Reduce shadow quality**
- **Disable volumetric fog/clouds**
- **Use DLSS/DLAA** instead of TAAU
- **Close other apps** before launching

---

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you have CrossOver 26.3 installed. The patched modules must match the Wine ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`
3. If you edited files manually: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### Issue 3: White/Blank Screen

**Solution:**
- Ensure you're using **DirectX 11** (`-force-d3d11`)
- Do NOT overwrite CrossOver's default `d3d11/d3d12/dxgi.dll`
- Launch via the **Gryphline launcher**, not directly

### Issue 4: ACE "driver error 13"

**Solution:**
- Verify you're launching the **patched** CrossOver app
- Check that the patched modules are in place
- Ensure you're using the correct bottle

### Issue 5: Launcher Opens and Immediately Closes

**Solution:** Use the double-clickable `Arknights Endfield.app` launcher instead of the CrossOver GUI Start button. The launcher has a Chromium renderer crash on the GUI path.

---

## Advanced Configuration

### Custom Launch Options

```bash

# Launch with specific graphics arguments

./scripts/launch-endfield.sh -force-d3d11

# Set environment variables

export CX_GRAPHICS_BACKEND=dxmt
export WINEDEBUG=light
./scripts/launch-endfield.sh
```bash

### Modifying the Bottle

```bash

# Update bottle settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Change graphics backend

# Edit ~/Library/Application Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Set: "CX_GRAPHICS_BACKEND" = "dxmt"

```bash

---

## Debug Logging

To capture debug logs:

```bash

# Lightweight logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy but comprehensive)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg err+all
```bash

---

## Frequently Asked Questions

### Q: Do I need GPTK4?

**A:** GPTK4 is **highly recommended** for best performance (120 FPS, ~50% less RAM), but not required. CrossOver 26.3 already includes D3DMetal 3.0 which works well.

### Q: Can I use Vulkan?

**A:** Yes, but it's experimental. Use `GFXARGS=-force-vulkan scripts/launch-endfield.sh`. Vulkan requires a newer MoltenVK than CrossOver ships.

### Q: Will this bypass anti-cheat?

**A:** No. This project **does not** bypass anti-cheat. It adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted, similar to how Valve's Proton works on Linux.

### Q: Can I use mods?

**A:** Yes! The project supports XXMI/EFMI modding. The mod chain integration is included in the patching tools.

---

## Getting Help

### Community Resources

- **GitHub Issues:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Documentation:** This wiki and the [docs/](docs/) directory
- **Performance Guide:** [graphics-performance.md](graphics-performance.md)
- **Troubleshooting:** [troubleshooting.md](troubleshooting.md)

### Common Search Terms

- "Endfield FineWine quick start"
- "Arknights Endfield on macOS CrossOver"
- "Endfield FineWine installation guide"
- "Endfield FineWine performance"

---

## License and Credits

- **Scripts & Documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **Credits:** dw-proton, CodeWeavers, Apple GPTK, MoltenVK

---

## Quick Reference Commands

```bash

# Build everything

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Launch the game

./scripts/launch-endfield.sh

# Debug

DEBUG=1 ./scripts/launch-endfield.sh
```text

---

**🎮 Happy gaming!** Endfield_FineWine brings Arknights: Endfield to Apple Silicon with near-native performance. If you encounter issues, check the troubleshooting guide or open an issue on GitHub with your debug logs.

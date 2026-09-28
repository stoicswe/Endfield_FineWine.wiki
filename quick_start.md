# Endfield_FineWine — Quick Start Guide

## Overview

This guide will help you get **Arknights: Endfield** running on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

> **Note:** This is a compatibility project (similar to Valve's Proton on Linux) — no in-game advantages, no modified game logic, no DRM circumvention.

---

## Prerequisites

Before starting, ensure you have:

- ✅ **Apple Silicon Mac** (M-series, Intel not supported)
- ✅ **macOS 15 (Sequoia) or newer** (tested on 27.0 / 26.5)
- ✅ **Rosetta 2 installed** (`softwareupdate --install-rosetta --agree-to-license`)
- ✅ **Licensed CrossOver 26.3** (from [codeweavers.com](https://www.codeweavers.com/crossover))
- ✅ **Xcode Command Line Tools** (`xcode-select --install`)
- ✅ **Homebrew** (from [brew.sh](https://brew.sh))
- ✅ **Licensed copy of Arknights: Endfield**
- ✅ **~5 GB disk space** for the build tree
- ✅ **~10-60 minutes** build time (varies by CPU cores)

---

## Quick Start Options

### Option 1: Use the FineWine Patcher.app (Recommended)

If you prefer a GUI-based approach, use the latest release patcher:

1. Download the latest **FineWine Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open the patcher and follow the on-screen instructions
3. Run the game through `CrossOver_Endfield_Patch.app` (not the stock CrossOver)

### Option 2: Manual Build and Installation (Full Control)

For those who want complete control or need to audit the build process.

---

## Manual Build and Installation

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

The build process installs dependencies, fetches CrossOver's Wine source, applies patches, configures, and compiles everything.

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step for troubleshooting

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure for 64-bit build
./scripts/build-wine.sh build      # Compile Wine
```bash

**Build Notes:**
- This builds an **x86_64 Wine** that runs under Rosetta 2
- The build targets **CrossOver 26.3** specifically (Wine 11.0 ABI)
- Build time: ~20-60 minutes on a 10-core M4, longer on fewer cores

### Step 3: Deploy into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

This script:
1. Creates a copy of `/Applications/CrossOver.app`
2. Swaps in the 3 patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. Applies necessary rpath fixes for D3DMetal
4. Re-signs the bundle ad-hoc
5. Places it at `/Applications/CrossOver_Endfield_Patch.app`

### Step 4: Create the Game Bottle

```bash

# Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```bash

This creates a CrossOver bottle configured for optimal Endfield performance.

### Step 5: Install the Game

1. **Download the Gryphline launcher** from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open `CrossOver_Endfield_Patch.app`
3. Select the **"Arknights Endfield"** bottle
4. Choose **"Install Application into Bottle"**
5. Point to the downloaded launcher executable (`GRYPHLINK_<version>.exe`)
6. Keep the default installation location
7. Log in and let the launcher download the game

### Step 6: Run the Game

**Recommended method (through launcher):**
1. Open `CrossOver_Endfield_Patch.app`
2. Select the **"Arknights Endfield"** bottle
3. Double-click **GRYPHLINK**
4. In the launcher, use the dropdown next to **Start** → **"Launch with DirectX 11"**

**Alternative method (direct launch):**
```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

---

## Important Notes

### Graphics Backend Selection

**⚠️ Critical:** Endfield must run in **DirectX 11 mode** for best results:

- **Recommended:** Use **"Launch with DirectX 11"** from the Gryphline launcher
- **Alternative:** Pass `-force-d3d11` when launching
- **Avoid:** Default Vulkan/DX12 mode (causes white/blank screen)

**Why DX11?**
- DX12 fails due to `vkd3d` not compiling the game's DXIL/SM6 shaders
- Vulkan is experimental and requires newer MoltenVK than CrossOver ships
- DX11 uses the mature D3DMetal/DXMT path and renders correctly

### Graphics Performance Tips

- **For 16 GB Macs:** Expect memory to be the bottleneck, not GPU
- **Quit background apps** before playing (browsers, chat apps, etc.)
- **Enable MSync** in bottle settings (already configured by `create-bottle.sh`)
- **Use DLSS** (NVIDIA spoofing) for better performance

### Troubleshooting Common Issues

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The swap needs matching Wine ABI.

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`. This re-seals the bundle.

#### Issue: White/blank screen after game update

**Solution:** The game may have reset its renderer to Vulkan/DX12. Re-select **DirectX 11** in the launcher or use `-force-d3d11`.

#### Issue: ACE "driver error 13"

**Solution:** Ensure you're launching through the **patched** `CrossOver_Endfield_Patch.app`, not stock CrossOver.

---

## Debug Logging

To capture debug logs for troubleshooting:

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavier)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine command with specific channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Performance Considerations

### System Requirements

- **Active cooling required:** MacBook Air is **OFF-LIMITS** due to thermal constraints
- **Expect high CPU usage:** Rosetta 2 translation + Unity rendering pegs at least one core at ~100%
- **Expect high thermals:** ~90°C under sustained play (normal for Apple Silicon)
- **Memory pressure:** Game is CPU + RAM bound, not GPU bound

### Performance Tips

1. **Close background applications** before launching
2. **Use DirectX 11 mode** (`-force-d3d11`)
3. **Set appropriate in-game graphics settings** (see [performance.md](performance.md) for 16 GB Mac recommendations)
4. **Enable MSync** in bottle settings
5. **Use DLSS** if available (spoofed NVIDIA adapter)

---

## Related Documentation

For deeper understanding and troubleshooting:

- **[Installation Guide](installation.md)** - Complete setup details
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and fixes
- **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** - Memory-constrained system optimization
- **[Technical Architecture](technical.md)** - How the compatibility layer works

---

## License and Credits

- **Scripts & Documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **CrossOver:** Proprietary (licensed separately)
- **Game:** Licensed from Gryphline/Tencent

**Credits:**
- dw-proton / Dawn Winery — Linux ACE/Endfield patches
- CodeWeavers CrossOver — Foundation
- Apple Game Porting Toolkit — D3DMetal
- Khronos Group MoltenVK — Vulkan-on-Metal layer

---

## Getting Help

1. **Check the troubleshooting guide** first
2. **Capture failure logs** using `scripts/01-capture-failure.sh`
3. **Open an issue** with your debug logs
4. **Join the community** for support

---

## Quick Reference Commands

```bash

# Build everything

git clone <repo> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Run the game

./scripts/launch-endfield.sh

# Debug logging

DEBUG=light ./scripts/launch-endfield.sh
```text

This comprehensive guide should get you from a fresh macOS installation to running Arknights: Endfield. The project has been tested and works on various Apple Silicon Macs, though performance may vary based on system resources.

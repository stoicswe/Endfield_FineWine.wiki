# Quick Start - Endfield_FineWine

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project solves compatibility issues that previously prevented the game from launching, including VMProtect/TenProtect anti-tamper detection, ACE anti-cheat requirements, and graphics translation challenges.

> **Note:** This documentation assumes you're using an Apple Silicon Mac (M-series) with macOS 15+ and have CrossOver 26.3 installed.

## System Requirements

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, M4 series)
- **16 GB+ RAM recommended** (16 GB minimum for basic functionality)
- **Actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini - MacBook Air is not supported)

### Software

- **macOS 15 (Sequoia)** or newer
- **CrossOver 26.3** (licensed version from CodeWeavers)
- **Rosetta 2** (required for x86_64 Wine)
- **Xcode Command Line Tools** (`xcode-select --install`)
- **Homebrew** (optional, for dependencies)

### The Game

- Licensed copy of **Arknights: Endfield**
- Will be installed through the Gryphline launcher within CrossOver

## Quick Installation Steps

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

```bash

# Build all dependencies and the patched Wine

./scripts/build-wine.sh all

# Or build step-by-step if needed

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

**Note:** This build takes ~20-60 minutes depending on your Mac's specifications.

### Step 3: Deploy into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` - **this is the CrossOver you must use**.

### Step 4: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh
```bash

This sets up:
- Windows 11 64-bit
- D3DMetal backend with DLSS
- MSync enabled
- GPTK4 integration (optional)

### Step 5: Install the Game

1. **Download the Gryphline launcher** from `https://endfield.gryphline.com`
2. In `CrossOver_Endfield_Patch.app`, go to **Arknights Endfield** bottle
3. Select **Install Application into Bottle**
4. Choose the downloaded launcher and follow installation prompts
5. Log in and let the launcher download the game

## Running the Game

### Method 1: Through Gryphline Launcher (Recommended)

1. Open `CrossOver_Endfield_Patch.app`
2. Navigate to the **Arknights Endfield** bottle
3. Click the **Start** button
4. In the dropdown next to Start, select **"Launch with DirectX 11"**
5. The game should launch and take you to the login screen

### Method 2: Direct Launch (Unsupported but Available)

```bash

# For reference only - may stop at black window on recent builds

./scripts/launch-endfield.sh
```bash

### Method 3: Wine Command Line

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Graphics Backend Selection

### Recommended Configuration (October 2026)

| Setting | Recommended Value | Notes |
|---------|------------------|-------|
| **Graphics Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance, memory efficiency |
| **Launch Flag** | `-force-d3d11` | Required for DX11 rendering |
| **GPTK4** | **Highly recommended** | 120 FPS, ~50% RAM reduction |
| **Upscaling** | **TAAU** or **AMD FSR3** | DLSS needs NGX fix |

### Backend Comparison

| Backend | Performance | Memory Usage | Mod Support | Recommendation |
|---------|-------------|--------------|-------------|----------------|
| **DXMT** | ⭐ Best | ~8-12 GB | ✅ Full | **Recommended** |
| **D3DMetal** | 🔶 Good | ~16 GB | ✅ Full | Works but slower |
| **DXVK** | ❌ Poor | ~16 GB | ❌ Fails | Not recommended |
| **DirectX 12** | ❌ Broken | N/A | ❌ Fails | White screen |

## Performance Tips

### For Better Performance

1. **Quit background apps** before playing (browsers, Discord, etc.)
2. **Use `-force-d3d11`** launch flag (or select "Launch with DirectX 11")
3. **Set in-game resolution** to 1080p or use 70-80% render scale
4. **Enable MSync** in bottle settings (already configured)
5. **Monitor system resources** during gameplay

### Memory-Constrained Macs (16 GB)

If you have 16 GB RAM:
- Use **DXMT backend** (uses ~50% less RAM)
- Lower **Texture Quality** to Medium or Low
- Turn off **Volumetric Fog** and **Volumetric Cloud**
- Consider **60 FPS cap** for steadier performance

## Troubleshooting Common Issues

### Issue 1: White/Blank Screen

**Cause:** Game reset to DirectX 12 (not supported under CrossOver 26.3)

**Solution:**
1. Launch through Gryphline launcher
2. Select **"Launch with DirectX 11"** from dropdown
3. If still failing, try **Vulkan renderer** (launch with `GFXARGS=-force-vulkan scripts/launch-endfield.sh`)

### Issue 2: ACE "Driver Error 13"

**Cause:** Anti-cheat initialization failure

**Solution:** Ensure you're using `CrossOver_Endfield_Patch.app` (not stock CrossOver)

### Issue 3: Launcher Immediately Closes

**Cause:** Chromium/QtWebEngine renderer crash

**Solution:** Use direct wine command line instead of GUI Start button

### Issue 4: Black Window on Recent Builds

**Cause:** Direct launches not fully supported

**Solution:** Always use the Gryphline launcher with "Launch with DirectX 11"

## Advanced Configuration

### Setting Graphics Backend

1. Open `CrossOver_Endfield_Patch.app`
2. Select **Arknights Endfield** bottle
3. **Advanced Settings → Graphics**
4. Choose your preferred backend:
  - **D3DMetal** - DirectX 11/12 → Metal
  - **DXMT** - DirectX 11 → Metal (recommended)
  - **DXVK** - DirectX 10/11 → Vulkan → MoltenVK

### Installing GPTK4 (Optional but Recommended)

1. Download **Apple's GPTK4 DMG** from developer.apple.com
2. Mount the DMG and run:
```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Related Documentation

### Essential Reading

- **[Installation Guide](docs/installation.md)** - Complete step-by-step setup
- **[Graphics & Performance](docs/graphics-performance.md)** - Backend selection and optimization
- **[Troubleshooting](docs/troubleshooting.md)** - Common issues and solutions
- **[Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md)** - Memory-constrained optimization

### Technical Architecture

- **[Technical Overview](docs/technical.md)** - How the patches work under the hood
- **[Building CrossOver Wine](docs/04-building-crossover-wine.md)** - Advanced build process
- **[Module Swapping](docs/05-swapping-into-crossover.md)** - Technical deployment details

### Anti-Cheat Information

- **[ACE Anti-Cheat Analysis](docs/01-ace-anticheat-and-endfield.md)** - Technical ACE details
- **[dw-proton Patches](docs/02-dwproton-ace-patches.md)** - Patch inventory and porting guide

## Quick Reference Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game (recommended)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

## Getting Help

1. **Check the logs** - Look for `Player.log` in the bottle
2. **Visit the Discord** - Community support and troubleshooting
3. **Review the issues** - GitHub issues for known problems
4. **Follow the research docs** - Technical documentation for deeper understanding

---

**Remember:** This setup requires a licensed copy of CrossOver and Arknights: Endfield. The patches are compatibility work, not game modifications, and follow the same category as Valve's Proton on Linux.

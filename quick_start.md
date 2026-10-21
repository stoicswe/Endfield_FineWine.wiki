# Quick Start - Endfield_FineWine

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat support and graphics optimization.

> **⚠️ Important:** These patches are provided as-is. While they allow Endfield's anti-cheat to operate on macOS, you take on the risks associated with using this tool.

## What This Project Does

- Patches CrossOver's Wine to support Endfield's anti-cheat system
- Provides compatibility edits for near-native macOS gaming
- Optimizes graphics translation from DX11/Vulkan to Apple's D3DMetal
- Based on the `dw-proton` project's anti-cheat patches
- Does **NOT** bypass anti-cheat, but adjusts the environment to allow it to run uninterrupted

## Key Features

- ✅ VMProtect/TenProtect protector armor
- ✅ ACE anti-cheat support (17 ntoskrnl.exe kernel backports)
- ✅ Graphics translation mechanics (DXMT + D3DMetal)
- ✅ Rosetta 2 CPU bug fixes
- ✅ Surgical module swap architecture
- ✅ Tested on M4 Pro with 120 FPS on Max settings

---

## System Requirements

### Minimum Hardware

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) - **Intel not supported** |
| **Memory** | 16 GB RAM (24 GB+ recommended for optimal performance) |
| **Storage** | ~5 GB for build tree |
| **MacBook Air** | ❌ **Not recommended** (no active cooling) |

### Software Requirements

| Component | Version |
|-----------|---------|
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3**, licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 |

---

## Quick Start Guide

### Step 1: Prepare Your System

#### Install Rosetta 2 (Required)

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

#### Install Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required Homebrew packages

brew install bison mingw-w64 meson pkg-config
```python

> **⚠️ Important:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH

### Step 2: Clone and Build the Project

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (one-shot: deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

#### Alternative: Step-by-Step Build

```bash

# Step 1: Dependencies

./scripts/build-wine.sh deps

# Step 2: Fetch source

./scripts/build-wine.sh fetch

# Step 3: Apply patches

./scripts/build-wine.sh apply

# Step 4: Configure

./scripts/build-wine.sh configure

# Step 5: Build

./scripts/build-wine.sh build
```bash

> **Note:** Building takes ~20-60 minutes depending on your Mac's core count

### Step 3: Deploy into CrossOver

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` with the patched modules.

### Step 4: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle with D3DMetal + DLSS + MSync by default.

### Step 5: Install the Game

1. **Download the Gryphline launcher** from [endfield.gryphline.com](https://endfield.gryphline.com)
2. **Install into the bottle** using CrossOver GUI or:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```javascript

3. **Log in** and let the launcher download the game

### Step 6: Run the Game

#### Using the Launcher Script (Recommended)

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh
```bash

#### Direct Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Graphics Backend Options

### Recommended Configuration (October 2026)

| Backend | Launch Flag | Performance | Notes |
|---------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ⭐ Best | **Recommended** - smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | 🔶 Slower | Works but noticeably lower FPS |
| **D3DMetal** | `-force-d3d11` | 🔶 OK | Functional but DXMT outperforms it |

### Backend Selection in CrossOver

1. Open CrossOver → select **"Arknights Endfield"** bottle
2. Go to **Advanced Settings → Graphics**
3. Choose your backend:
  - **D3DMetal** - DirectX 11/12 → Metal, with DLSS upscaling
  - **DXMT** - DirectX 11 → Metal; supports DLSS with NGX fix
  - **DXVK** - DirectX 10/11 → Vulkan → MoltenVK (fallback)

### Graphics Settings Tips

- **Enable MSync** (already configured by `create-bottle.sh`)
- **For DLSS:** Enable "DLSS (MetalFX)" with D3DMetal or DXMT with NGX fix
- **For stock DXMT (CrossOver 26.3):** Use **TAAU** or **AMD FSR3** (DLSS has a parameter-conversion bug)
- **High Resolution Mode:** Leave off (white screen issue)

---

## Optional: Install GPTK4 (Highly Recommended)

GPTK4 (Game Porting Toolkit 4) provides significant performance improvements (120 FPS, ~50% less RAM).

### Using the Patcher.app

The FineWine Patcher.app can automate this:

1. Open the Patcher.app
2. Use **"Automated Setup…"** to create the patched copy and install GPTK4
3. Or mount the *"Evaluation environment for Windows games …"* DMG and use the optional GPTK4 step

### Manual Installation

```bash

# Download GPTK4 from Apple

# Mount the DMG and point swap script at it

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

---

## Modding Support (XXMI/EFMI)

### Prerequisites

- Install XXMI Launcher portable inside the bottle
- Install EFMI from XXMI Launcher
- **Important:** The launcher\'s Chromium/QtWebEngine renderer crashes on the GUI path

### Workaround: Use Direct Wine Path

```bash

# Install or update the game via direct wine path

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Mod Chain Configuration

For 3DMigoto/EFMI mods to work with CrossOver\'s backend:
1. Set backend in bottle (`d3dmetal`, `dxmt`, or `dxvk`)
2. Uncomment/replace `proxy_d3d11` in EFMI\'s `d3dx.ini` with the backend target
3. Launch via XXMI with `-force-d3d11`

---

## Debug Logging

### Basic Debug Logging

```bash

# Light logging (errors only - cheap)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Wine-Specific Debug

```bash

# When calling wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+loaddll,+seh" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **⚠️ Important:** Use `--debugmsg` not `WINEDEBUG` - CrossOver overwrites `WINEDEBUG`

---

## Troubleshooting Common Issues

### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:** Install CrossOver 26.3 specifically. The swapped modules must match the build\'s Wine 11.0 ABI.

### Issue: "CrossOver_Endfield_Patch is damaged and can\'t be opened"

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If manually edited, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### Issue: Launcher Opens and Immediately Closes

**Solution:** Use the direct wine path instead of the GUI Start button:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue: Game Stopped Launching After Update

**Solution:** The game may have reset its renderer to DirectX 12. Run in DirectX 11 mode:
- Use launcher\'s **"Launch with DirectX 11"** option
- Or launch with `-force-d3d11` flag

### Issue: White/Blank Screen

**Solution:**
- If using D3DMetal: Ensure game is set to DirectX 11 (not DX12)
- If using DXMT: Use TAAU or AMD FSR3 (DLSS has bugs in CrossOver 26.3)

---

## Performance Optimization

### For 16 GB Macs

- Close background apps before launching
- Use `-force-d3d11` launch flag
- Set in-game resolution to 1080p or use 70-80% render scale
- Lower texture quality first
- Turn off Volumetric Fog and Volumetric Cloud

### Performance Tips

- **Cap frame rate:** Set in-game 60 FPS or use `D3DM_MAX_FPS=60`
- **Close background apps:** Browsers, Discord, Creative Cloud, AI assistants
- **Prefer DXMT backend:** Uses ~50% less RAM than D3DMetal
- **Watch for memory-pressure freeze:** If swap climbs past ~6 GB with free memory near zero, force-quit and relaunch

---

## Additional Resources

### Documentation

- [Installation Guide](installation.md) - Full setup details
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and fixes
- [Technical Architecture](technical.md) - Under the hood details

### Scripts

- [Scripts README](scripts/README.md) - All available scripts
- [Launch Script](scripts/launch-endfield.sh) - Easy game launching
- [Failure Capture](scripts/01-capture-failure.sh) - Capture debug logs

### Community

- [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- [YouTube Channel](https://www.youtube.com/watch?v=baokvOArBKc) - Video tutorials

---

## License

- **Scripts and documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **CrossOver, GPTK, game:** Bring your own licensed copies

---

## Support

For issues and questions:
1. Check the [troubleshooting guide](troubleshooting.md)
2. Capture debug logs using `DEBUG=light ./scripts/launch-endfield.sh`
3. Open an issue on the GitHub repository with:
  - macOS version and CrossOver build number
  - Debug logs
  - Steps to reproduce

---

**Happy gaming!** 🎮

*Last updated: October 2026*

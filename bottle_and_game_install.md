# FineWine Installation Documentation

## Overview

FineWine is a compatibility layer for running Windows games on Apple Silicon Macs. This documentation covers the installation and setup of both the FineWine standalone app and the FineWine Patcher for CrossOver.

**⚠️ Important:** FineWine is not installed via pip/conda. It is built from source and deployed into CrossOver. See the "Building from Source" section below.

---

## System Requirements

### Hardware

- Apple Silicon Mac (M1, M2, M3, or M4 series)
- macOS 15 (Sequoia) or newer recommended
- 16 GB RAM minimum (24 GB+ recommended for optimal performance)

### Software

- Xcode Command Line Tools: `xcode-select --install`
- Homebrew: [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`)
- CrossOver 26.3 (licensed) for the Patcher path, or macOS 26+ for standalone
- Rosetta 2 (required for CrossOver x64 path): `softwareupdate --install-rosetta --agree-to-license`

### For the Game

- Licensed Arknights: Endfield
- Gryphline launcher Windows installer

---

## Installation Methods

### Method 1: Using the FineWine Patcher (Recommended for Endfield)

The FineWine Patcher app provides a graphical interface for patching CrossOver and setting up the game.

#### Step 1: Download and Install

1. Download the latest FineWine Patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open the `.dmg` and move `FineWine Patcher.app` to `/Applications`

#### Step 2: Run Automated Setup

1. Open FineWine Patcher
2. Click **Automated Setup…**
3. The script will:
  - Create a patched CrossOver copy at `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally install Apple's GPTK4/D3DMetal 4
  - Create the bottle and start the Gryphline installer

#### Step 3: Launch the Game

1. Open the patched CrossOver app
2. Navigate to the **Arknights Endfield** bottle
3. Click **Start** and select **Launch with DirectX 11**
4. Follow the in-game setup

### Method 2: Manual Build and Deploy

For advanced users who want full control over the build process.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash

# One-shot build

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 source
./scripts/build-wine.sh apply      # Apply 53 patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine
./scripts/build-wine.sh build      # Build the Wine modules
```bash

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This will create `/Applications/CrossOver_Endfield_Patch.app` with the patched Wine modules deployed.

#### Step 4: Create the Bottle and Install

```bash

# Create the bottle

./scripts/create-bottle.sh

# Install the Gryphline launcher

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe

# Launch the game

open /Applications/CrossOver_Endfield_Patch.app
```text

### Method 3: FineWine Standalone (No CrossOver Required)

For running many Windows games (not just Endfield) without needing CrossOver.

#### Step 1: Download

1. Download the latest FineWine from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Unzip and move `FineWine.app` to `/Applications`

#### Step 2: Initial Setup

1. Open FineWine from the menu bar
2. Click **Add New** (+) → **New Prefix**
3. Name your prefix and select a graphics backend (DXMT recommended for Endfield)
4. Click **Add New** → **Run Installer…** and select the game's Windows installer

#### Step 3: Run Programs

- Programs appear in the prefix's list
- Right-click → **Make Shortcut App** to create a macOS app in `~/Applications/FineWine`

---

## Dependency Installation

### Homebrew Packages

```bash

# Core dependencies

brew install bison flex gcc pkg-config ccache

# Graphics dependencies (for building)

brew install molten-vk sdl2 freetype gnutls

# Optional: for GPTK4/D3DMetal 4

# Download from developer.apple.com/games/game-porting-toolkit

```text

### CrossOver Specific

If using the Patcher path, ensure you have a licensed copy of CrossOver 26.3 installed from [codeweavers.com](https://www.codeweavers.com/crossover).

---

## Verification Steps

### After Patcher Automated Setup

1. Open FineWine Patcher → **Tools → Bottle Settings…**
2. Verify graphics backend is set to `dxmt` or `d3dmetal`
3. Check **MSync** is enabled (recommended)
4. Verify **DLSS** settings if desired

### Manual Build Verification

```bash

# Check the patched app verifies correctly

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "Verified"

# Check Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify module swaps

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleVersion
```text

### Game Launch Verification

1. Launch from the Gryphline launcher with **DirectX 11**
2. Check `Player.log` for initialization errors
3. Verify ACE anti-cheat is running (no "driver error 13")
4. Monitor temperatures and performance

---

## Troubleshooting

### Common Issues

**"CrossOver_Endfield_Patch is damaged and can't be opened"**
1. Click **Cancel** (not Move to Trash)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal
3. If manually edited, re-seal with:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**"ACE "driver error 13" comes back"**
1. Check the swap paths are correct
2. Ensure you launched the *patched* app, not stock CrossOver
3. Delete old launchers from `~/Applications/CrossOver/` and recreate from the patched app

**"Program stubs reported as damaged"**
- Start programs from the CrossOver window, not from per-program app stubs in `~/Applications/CrossOver/`

**"Black screen on launch"**
1. Ensure `-force-d3d11` is in launch options
2. Verify you're launching from the patched app's bottle
3. Delete the game's registry data if needed:
   ```bash
   regedit  # Then delete HKCU\Software\Gryphline\Endfield
```bash

**"White or blank screen after game update"**
- Game update reset renderer to DirectX 12
- **Fix:** Run with **Launch with DirectX 11** from the launcher dropdown
- Or launch with `-force-d3d11` flag

**"DLSS turns scene black"**
- CrossOver 26.3's bundled DXMT 0.80 has an NGX bug
- **Fix:** Use TAAU or AMD FSR3 instead, or use a fixed DXMT build

### Logs and Diagnostics

- Capture failure logs: `scripts/01-capture-failure.sh`
- Check `~/Library/Application Support/FineWine/Logs/` for prefix logs
- Use `WINEDEBUG=+ntoskrnl,+module,+loaddll` for detailed output
- For hangs: `scripts/capture-hang.sh`

---

## Related Documentation

- [FineWine Patcher README](patcher-app/README.md) - Detailed app features and settings
- [Installation Guide](installation.md) - Full setup steps and bottle configuration
- [Graphics Performance](graphics-performance.md) - Backend selection and GPTK4
- [Troubleshooting](troubleshooting.md) - Common failures and fixes
- [Technical Architecture](technical.md) - How the patched CrossOver works
- [Performance Documentation](performance.md) - FPS targets and Mac tier expectations
- [16 GB Mac Performance](14-performance-on-16gb-macs.md) - Memory-constrained Mac guidance

---

## Quick Start Summary

### For Endfield via Patcher (Easiest):

```bash

# 1. Install CrossOver 26.3 + Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Download and open FineWine Patcher

# 3. Click "Automated Setup…"

# 4. Follow prompts: patch CrossOver, create bottle, install launcher

# 5. Launch from patched app with "Launch with DirectX 11"

```bash

### For Other Games via FineWine Standalone:

```bash

# 1. Download FineWine.app from releases

# 2. Move to /Applications

# 3. Open from menu bar → Add New → New Prefix

# 4. Choose backend (DXMT recommended)

# 5. Run installer and start games

```text

---

*Documentation generated from the FineWine project repository. Last updated: 2026-12-13.*

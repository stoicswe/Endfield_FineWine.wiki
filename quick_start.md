# Quick Start - Endfield_FineWine

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project solves compatibility issues that previously prevented the game from launching, including:

- VMProtect/TenProtect anti-tamper protection
- ACE (Anti-Cheat Expert) anti-cheat system
- Graphics translation for macOS

> **Note:** This project is for compatibility research purposes only. It does not bypass anti-cheat but adjusts the CrossOver environment to allow Endfield's anti-cheat services to run properly.

## System Requirements

### Minimum Hardware

- **Apple Silicon Mac** (M-series chips)
- **24 GB Unified Memory** (recommended)
- **Active cooling** (MacBook Pro, Mac Studio, or Mac mini)

### Software Requirements

- **macOS 15 (Sequoia)** or newer (tested on 27.0)
- **CrossOver 26.3** (licensed from codeweavers.com)
- **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- **Xcode Command Line Tools** (`xcode-select --install`)
- **Homebrew** (optional, for building Wine from source)

### Game Requirements

- Licensed copy of **Arknights: Endfield**
- Installed via the Gryphline launcher within a CrossOver bottle

## Quick Start Guide

### Step 1: Prepare Your Environment

#### Option A: Using the FineWine Patcher (Recommended)

1. **Download the FineWine Patcher**
  - Visit the releases page: https://github.com/stoicswe/Endfield_FineWine/releases
  - Download the latest release patcher app

2. **Run the Patcher**
   ```bash

# Open the patcher and follow the GUI instructions

# Choose "Automated Setup…" for a fresh install

```yaml

3. **Follow the Patcher's Guided Process**
  - Creates a patched CrossOver copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4
  - Downloads and installs the Gryphline launcher
  - Configures bottle settings (Windows 11 64-bit, D3DMetal, DLSS, MSync)

#### Option B: Manual Build and Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```bash

2. **Build the Patched Wine**
   ```bash

# Build dependencies, fetch source, apply patches, configure, and build

   ./scripts/build-wine.sh all
```bash

3. **Deploy into CrossOver**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

4. **Create the Bottle**
   ```bash
   ./scripts/create-bottle.sh
```javascript

5. **Install the Game**
  - Download the Gryphline launcher from endfield.gryphline.com
  - Install it into the "Arknights Endfield" bottle using CrossOver's GUI
  - Log in and let the launcher download the game

### Step 2: Install the Game

#### Using the Patcher's Automated Setup

1. **Launch the FineWine Patcher**
2. Select "Automated Setup…"
3. Choose your CrossOver installation
4. Follow the prompts to:
  - Create the patched CrossOver copy
  - Install GPTK4 (optional)
  - Download the Gryphline installer
  - Configure bottle settings
  - Install the game

#### Manual Installation

1. **Download the Gryphline Launcher**
   ```bash

# Download from endfield.gryphline.com

# Save to your Downloads folder

```bash

2. **Install into the Bottle**
   ```bash

# Using CrossOver GUI:

# 1. Open CrossOver_Endfield_Patch.app

# 2. Select "Arknights Endfield" bottle

# 3. Choose "Install Application into Bottle"

# 4. Point to the downloaded GRYPHLINK launcher

```javascript

3. **Launch the Launcher**
  - Log in with your Gryphline credentials
  - Let it download and install Endfield

### Step 3: Run the Game

#### Using the Provided Script

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh
```bash

#### Direct Wine Command

```bash

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Step 4: Configure Graphics Settings

#### Recommended Graphics Backend

**For Best Performance:**
- **Backend:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch Flag:** `-force-d3d11`
- **Upscaler:** TAAU (recommended for stock DXMT)
- **MSync:** Enabled

**Alternative (D3DMetal):**
- **Backend:** D3DMetal
- **Launch Flag:** `-force-d3d11`
- **Upscaler:** DLSS (requires GPTK4)

#### Bottle Configuration

1. **Open CrossOver_Endfield_Patch.app**
2. **Select "Arknights Endfield" bottle**
3. **Go to Advanced Settings → Graphics**
4. **Set Graphics Backend:** DXMT
5. **Enable:** DLSS (MetalFX) and MSync
6. **Set:** Windows 11 64-bit

## Advanced Configuration

### Setting Environment Variables

#### For Direct Wine Commands

```bash

# Set graphics backend and MSync

export CX_GRAPHICS_BACKEND=dxmt
export WINEMSYNC=1

# Launch with environment variables

$CXR/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

#### For Bottle Configuration

Edit the bottle's `cxbottle.conf`:
```ini
"Graphics" = "d3dmetal"
"DLSS" = "1"
"MSync" = "1"
"WINEMSYNC" = "1"
```html

### Installing GPTK4 (Optional)

> **Note:** GPTK4 is optional but recommended for best performance.

1. **Download from Apple**
  - Visit: https://developer.apple.com/games/game-porting-toolkit/
  - Download "Evaluation environment for Windows games 4.x" DMG

2. **Mount and Install**
   ```bash

# Mount the DMG

   hdiutil mount /path/to/GPTK4.dmg
   
# Run the swap script with GPTK_DIR pointing to the mounted volume

   GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The patched Wine modules must match the build's Wine 11.0 ABI.

#### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`
3. This re-seals the bundle with a new ad-hoc signature

#### Issue 3: Launcher Opens and Immediately Closes

**Solution:** Launch the launcher through the direct wine path:
```bash
$CXR/bin/wine --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

#### Issue 4: Game Stopped Launching After Update

**Solution:** The game may have reset its renderer to DirectX 12. Force it to use DirectX 11:
- Start with the Gryphline launcher's "Launch with DirectX 11" option
- Or launch with `-force-d3d11` flag

### Debug Logging

#### Basic Debug Logging

```bash

# Light debug logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

#### Wine-Specific Debug Channels

```bash

# For direct wine calls

$CXR/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 \
  --debugmsg err+all
```bash

## Performance Tips

### For Better Performance

1. **Close background applications** before launching
2. **Use DXMT backend** with `-force-d3d11` (recommended)
3. **Enable MSync** in bottle settings
4. **Set appropriate graphics quality** based on your Mac's capabilities
5. **Use TAAU upscaler** if using stock DXMT

### For 16 GB Macs

1. **Lower texture quality** first
2. **Reduce resolution** or use render scale
3. **Turn off volumetric effects** (Fog, Cloud)
4. **Close other applications** to free memory
5. **Consider DXMT** (uses ~50% less RAM than D3DMetal)

## Additional Resources

### Documentation

- **[Installation Guide](installation.md)** - Detailed setup instructions
- **[Graphics Performance](graphics-performance.md)** - Backend comparison and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Technical Architecture](technical.md)** - Under-the-hood explanation

### Scripts

- **[launch-endfield.sh](scripts/launch-endfield.sh)** - Game launcher script
- **[build-wine.sh](scripts/build-wine.sh)** - Wine build script
- **[swap-into-crossover.sh](scripts/swap-into-crossover.sh)** - Module swap script
- **[create-bottle.sh](scripts/create-bottle.sh)** - Bottle creation script

### Community

- **Project Website:** https://endfield-finewine.web.app
- **GitHub Repository:** https://github.com/stoicswe/Endfield_FineWine
- **Discord:** Join for community support

## Frequently Asked Questions

### Q: Do I need GPTK4?

**A:** GPTK4 is optional but recommended for best performance (120 FPS, ~50% less RAM). Without GPTK4, you can still run the game using DXMT.

### Q: Can I use Vulkan?

**A:** Yes, Vulkan is supported through the patched MoltenVK. Launch with `-force-vulkan scripts/launch-endfield.sh`.

### Q: What if the launcher crashes?

**A:** Use the direct wine path to launch the launcher instead of using the CrossOver GUI's Start button.

### Q: Is this legal?

**A:** This project provides compatibility edits similar to Valve's Proton on Linux. It does not modify game logic or bypass DRM. Running the game in an unsupported configuration may violate its Terms of Service.

## Support

If you encounter issues:

1. **Check the Troubleshooting Guide** first
2. **Capture debug logs** using `DEBUG=1 ./scripts/launch-endfield.sh`
3. **Review the logs** for specific error messages
4. **Consult the community** on Discord for assistance

---

**Happy gaming!** 🎮

*This documentation is continuously updated. Check the repository for the latest information and improvements.*

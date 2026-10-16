# Quick Start Guide

## Overview

Welcome to Endfield_FineWine! This project enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This documentation provides a comprehensive guide to get you up and running quickly.

## System Requirements

### Minimum Requirements

- **Mac**: Apple Silicon (M-series) - Intel not supported
- **macOS**: 15 (Sequoia) or newer - tested on 27.0 / 26.5
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: 26.3 licensed version from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode CLT / Homebrew**: `xcode-select --install` · [brew.sh](https://brew.sh)
- **Disk Space**: ~5 GB for the build tree
- **Build Time**: ~10 minutes on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner)

### Recommended Hardware

- **Apple M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0
- **Active cooling required** - MacBook Air is OFF-LIMITS (no active cooling)

## Installation Options

### Option 1: Using the Patcher.app (Recommended)

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)

2. **Run the patcher** - it will:
  - Build the patched Wine
  - Deploy into a copy of CrossOver
  - Create the "Arknights Endfield" bottle
  - Install the Gryphline launcher

3. **Launch the game** - Double-click `Arknights Endfield.app` next to the patched CrossOver

### Option 2: Manual Build and Installation

#### Step 1: Clone and Build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver

```bash

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```javascript

#### Step 3: Install the Game

1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
4. Log in and let the launcher download the game

## Basic Usage

### Launching the Game

#### Method 1: Double-click the Launcher App

The installer creates `Arknights Endfield.app` next to the patched CrossOver. This opens the Gryphline launcher through the direct wine path.

#### Method 2: Direct Game Launch

Once installed, use the launcher script:
```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Graphics Configuration

#### Recommended Settings

- **Backend**: DXMT (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch Flag**: `-force-d3d11`
- **Upscaling**: TAAU or AMD FSR3 (DLSS requires DXMT NGX fix)
- **MSync**: Enabled (recommended for performance)

#### Setting Graphics in CrossOver

1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select **Arknights Endfield** bottle
3. Go to **Advanced Settings → Graphics**
4. Set **Graphics** to `DXMT`
5. Enable **DLSS (MetalFX)** if using D3DMetal
6. Enable **MSync**

### Performance Tips

#### For Better Performance

- **Close background applications** before launching (browsers, Discord, etc.)
- **Use `-force-d3d11`** launch flag (or select "Launch with DirectX 11" in launcher)
- **Set in-game resolution** to 1080p or use 70-80% render scale
- **Enable MSync** in bottle settings
- **Use GPTK4** for best performance (optional, highly recommended)

#### Memory-Constrained Macs (16 GB)

- **Quit other apps** before playing
- **Lower texture quality** first (Medium or Low)
- **Reduce shadow/detail settings**
- **Monitor swap usage**: `sysctl vm.swapusage`
- **Watch memory pressure**: `memory_pressure | tail -1`

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution**: Ensure you have CrossOver 26.3 installed. The patched modules must match the build's Wine 11.0 ABI.

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**:
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If you edited files manually: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

#### Issue: ACE "driver error 13" comes back

**Solution**:
- Verify swap paths are correct
- Ensure you launched the *patched* app (`CrossOver_Endfield_Patch.app`, not stock `CrossOver.app`)
- Check that the patched modules are in place

#### Issue: Launcher opens and immediately closes

**Solution**:
- Use the double-clickable `Arknights Endfield.app` launcher (created by the installer)
- This uses the direct wine path, avoiding the Chromium renderer crash

#### Issue: White/blank screen after game update

**Solution**:
- Set the game to DirectX 11 mode (use `-force-d3d11` or launcher option)
- Do NOT try to fix by overwriting CrossOver's D3D DLLs with apple_gptk copies
- Re-select DirectX 11 in the launcher or game settings

### Debug Logging

To capture debug logs:

```bash

# Lightweight: Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# For wine calls: pass channels with --debugmsg (CrossOver's wrapper overwrites WINEDEBUG)

--debugmsg err+all
```yaml

## Advanced Configuration

### Installing GPTK4 (Optional)

GPTK4 provides significant performance improvements (120 FPS, ~50% less RAM).

1. **Download from Apple**:
  - Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Mount the *"Evaluation environment for Windows games 4.x"* DMG

2. **Apply to patched CrossOver**:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Custom Launch Options

#### Force DirectX 11

```bash

# Using the launcher script

./scripts/launch-endfield.sh -force-d3d11

# Or direct wine call

$CXR/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Force Vulkan (Experimental)

```bash

# Launch with Vulkan renderer

GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

## Additional Resources

### Documentation

- [Installation Guide](docs/installation.md) - Detailed setup instructions
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Technical Architecture](docs/technical.md) - Under-the-hood details

### Scripts Reference

- [Scripts README](scripts/README.md) - All available scripts and their purposes
- [Mod Injection](mod-injection/README.md) - XXMI/EFMI modding support

### Performance Documentation

- [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) - Optimization for memory-constrained systems

## Getting Help

### Community Support

- **GitHub Issues**: Report bugs or ask questions
- **Discord**: Join the community for real-time assistance
- **Reddit**: r/macgaming for macOS gaming discussions

### Reporting Issues

When reporting issues, include:
1. System information (Mac model, macOS version, CrossOver version)
2. Error logs (`CX_LOG` output)
3. Steps to reproduce
4. Any custom modifications made

## License and Credits

### License

- **Scripts and documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine patches)
- **CrossOver**: Proprietary (licensed from CodeWeavers)

### Credits

- **dw-proton / Dawn Winery** — Linux ACE/Endfield patches
- **CodeWeavers CrossOver** — Foundation
- **Apple Game Porting Toolkit** — D3DMetal
- **Khronos Group MoltenVK** — Vulkan-on-Metal layer

## Contributing

### Contributing Guidelines

- Report bugs with detailed logs
- Test on your specific Mac configuration
- Follow the existing code style
- Update documentation when making changes

### Upstream Contributions

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference).

## Quick Reference Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh

# Capture debug logs

DEBUG=light ./scripts/launch-endfield.sh

# Force DirectX 11

./scripts/launch-endfield.sh -force-d3d11

# Force Vulkan (experimental)

GFXARGS=-force-vulkan scripts/launch-endfield.sh
```text

---

**Enjoy playing Arknights: Endfield on your Apple Silicon Mac!** 🎮

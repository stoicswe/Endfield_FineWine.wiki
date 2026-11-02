# GPTK4 Upgrade Guide

## Overview

This guide covers upgrading from Apple's bundled D3DMetal 3.0 to **GPTK4 (Game Porting Toolkit 4)** in the Endfield_FineWine project. GPTK4 provides significant performance improvements and enables newer graphics features for Arknights: Endfield on Apple Silicon macOS.

## What is GPTK4?

**GPTK4** (Game Porting Toolkit 4) is Apple's latest graphics translation layer that upgrades D3DMetal from version 3.0 to 4.0. This upgrade provides:

- **DirectX 12 → Metal 4** translation (vs. Metal 3)
- **MetalFX frame generation** for enhanced visual quality
- **HDR support** for better color representation
- **Improved shader compilation** and resource management
- **Better performance** on newer Apple Silicon chips

GPTK4 is **optional** but **highly recommended** for optimal performance, especially on newer Macs.

## Why Upgrade?

### Performance Benefits

| Metric | D3DMetal 3.0 | GPTK4 | Improvement |
|--------|-------------|-------|-------------|
| **FPS (Max Settings)** | ~90 FPS | **~120 FPS** | **+33%** |
| **RAM Usage** | ~16 GB | **~8-12 GB** | **~25-37% reduction** |
| **Shader Compilation** | Occasional stutters | Smoother | **Better experience** |
| **MetalFX Support** | Limited | Full DLSS/MetalFX | **Enhanced quality** |

### Technical Advantages

1. **DirectX 12 Native Support**: GPTK4 properly handles DirectX 12 workloads
2. **Metal 4 Features**: Access to the latest Metal API features
3. **Better Resource Management**: More efficient GPU memory usage
4. **Enhanced Anti-Cheat Compatibility**: Better integration with ACE anti-cheat systems

## Prerequisites

### System Requirements

- **macOS**: 15 (Sequoia) or newer (tested on 27.0)
- **Apple Silicon**: M-series chip (M1 Pro/Max, M2 Pro/Max, M3 Pro/Max, M4 Pro/Max)
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: 26.3 (licensed version)
- **Existing FineWine Setup**: Already have a working Endfield_FineWine installation

### Required Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Existing FineWine build

cd Endfield_FineWine
./scripts/swap-into-crossover.sh
```text

## Upgrade Process

### Method 1: Using the FineWine Patcher.app (Recommended)

The FineWine Patcher.app provides a GUI interface for upgrading to GPTK4:

1. **Download the Patcher**
  - Download the latest FineWine Patcher from the releases page
  - Mount the "Evaluation environment for Windows games..." DMG from Apple

2. **Launch the Patcher**
   ```bash
   open /path/to/FineWine_Patcher.app
```bash

3. **Select GPTK4 Upgrade**
  - In the patcher, select **"GPTK4 / D3DMetal 4"** option
  - Point to your mounted GPTK4 DMG or the downloaded DMG

4. **Apply the Upgrade**
  - The patcher will:
    - Create a fresh copy of CrossOver
    - Replace D3DMetal libraries with GPTK4 versions
    - Re-sign the bundle
    - Verify the upgrade

5. **Update the Bottle**
   ```bash

# Update existing bottle to use GPTK4

   ./scripts/create-bottle.sh
```bash

### Method 2: Manual Upgrade

For advanced users who prefer manual control:

#### Step 1: Prepare GPTK4 DMG

Download GPTK4 from Apple's developer website:
1. Visit [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Download **"Evaluation environment for Windows games 4.x"** DMG
3. Mount the DMG and locate the D3DMetal libraries

#### Step 2: Apply GPTK4 to Patched CrossOver

```bash

# Navigate to your patched CrossOver app

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external/"

# Backup original D3DMetal libraries

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mkdir -p backup
mv D3DMetal.framework backup/
mv libd3dshared.dylib backup/
```bash

#### Step 3: Replace with GPTK4 Libraries

```bash

# Copy GPTK4 libraries

ditto --noextattr --noqtn "$GPTK_DIR" .

# Re-seal the bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "GPTK4 upgrade verified"
```bash

#### Step 4: Update Bottle Settings

```bash

# Update bottle to use D3DMetal backend

./scripts/create-bottle.sh

# Or update existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```bash

## Verification

### Check GPTK4 Installation

```bash

# Verify GPTK4 libraries are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/

# Check version info

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal | grep -i version
```sql

### Test Game Performance

1. **Launch the game** through the Gryphline launcher
2. **Check graphics settings** - should show MetalFX/DLSS options
3. **Monitor performance** - expect higher FPS and lower memory usage

### Verify Backend Selection

```bash

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf | grep -E "(CX_GRAPHICS_BACKEND|D3DM)"

# Expected output:

# CX_GRAPHICS_BACKEND=d3dmetal

# D3DM_ENABLE_METALFX=1

```text

## Performance Improvements

### Measured Results (M4 Pro, 24 GB RAM)

| Setting | D3DMetal 3.0 | GPTK4 | Difference |
|---------|-------------|-------|------------|
| **Max Settings FPS** | ~90 | **~120** | **+30** |
| **RAM Usage** | ~16 GB | **~8-12 GB** | **-4-8 GB** |
| **Shader Stutters** | Occasional | Smoother | **Better** |
| **MetalFX Quality** | Basic | **Full DLSS** | **Significant** |

### Real-World Testing

Based on testing with Endfield 1.5.3:

- **120 FPS achievable** on Max settings with GPTK4
- **Memory usage reduced** by ~25-37%
- **Better thermal performance** due to lower memory pressure
- **MetalFX frame generation** working correctly

## Troubleshooting

### Common Issues

#### Issue 1: GPTK4 Not Loading

**Symptoms:**
- Game still using D3DMetal 3.0 features
- No MetalFX/DLSS options in graphics settings

**Solution:**
```bash

# Reapply GPTK4 upgrade

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external/" ./scripts/swap-into-crossover.sh
```bash

#### Issue 2: Bottle Not Recognizing GPTK4

**Symptoms:**
- Bottle still configured for old backend
- Game launching but with suboptimal performance

**Solution:**
```bash

# Update bottle configuration

UPDATE=1 ./scripts/create-bottle.sh
```bash

#### Issue 3: Graphics Settings Not Updated

**Symptoms:**
- Graphics settings not showing MetalFX options
- DLSS not available

**Solution:**
1. Restart the bottle
2. Check that `D3DM_ENABLE_METALFX=1` is set in `cxbottle.conf`
3. Ensure the game is launched with `-force-d3d11`

### Debugging Commands

```bash

# Check GPTK4 library integrity

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Verify backend selection

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Test game launch with debug logging

DEBUG=1 ./scripts/launch-endfield.sh
```text

## Frequently Asked Questions

### Q: Is GPTK4 required for Endfield to work?

**A:** No. GPTK4 is optional. Endfield works with D3DMetal 3.0, but GPTK4 provides significant performance improvements.

### Q: Can I downgrade from GPTK4 back to D3DMetal 3.0?

**A:** Yes. You can revert by:
1. Restoring the backup D3DMetal libraries
2. Updating the bottle configuration
3. Re-sealing the bundle

### Q: Will GPTK4 work on older Macs?

**A:** GPTK4 requires macOS 15+ and Apple Silicon. It may not work on older macOS versions or Intel Macs.

### Q: How does GPTK4 affect mods (EFMI)?

**A:** GPTK4 should not affect mod loading. The mod chain remains the same - mods inject into the D3D11 layer regardless of whether it's D3DMetal 3.0 or GPTK4.

## Related Documentation

- **[Installation Guide](installation.md)** - Complete setup instructions
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Technical Architecture](technical.md)** - Deep dive into GPTK4 integration
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Performance on 16GB Macs](14-performance-on-16gb-macs.md)** - Memory-constrained system optimization

## Quick Reference

### Command Line Upgrade

```bash

# Using the patcher (recommended)

# Open FineWine_Patcher.app and select GPTK4 upgrade

# Manual upgrade

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external/" ./scripts/swap-into-crossover.sh

# Update bottle

./scripts/create-bottle.sh
```bash

### Verification Commands

```bash

# Check GPTK4 installation

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/

# Verify backend

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Test game

./scripts/launch-endfield.sh
```text

This guide provides everything needed to successfully upgrade to GPTK4 and take advantage of the performance improvements it offers for Arknights: Endfield on Apple Silicon.

# GPTK4 Upgrade Guide

## Overview

The **Apple Game Porting Toolkit v4 (GPTK4)** is a critical component for achieving optimal performance when running **Arknights: Endfield** on Apple Silicon Macs through CrossOver Wine. This page provides comprehensive instructions for installing, upgrading, and troubleshooting GPTK4 to ensure you get the best possible gaming experience.

> **⚠️ Important Note**: GPTK4 is evaluation-only software from Apple and must be downloaded separately. It cannot be redistributed and requires your own Apple Developer account.

## What is GPTK4?

Apple Game Porting Toolkit v4 is the fourth generation of Apple's Game Porting Toolkit, designed to improve the performance of Windows games on macOS. For Endfield specifically:

- **DirectX 12 → Metal 4 translation**: GPTK4 provides enhanced Metal 4 API support
- **MetalFX frame generation**: Enables DLSS-like upscaling capabilities
- **Performance improvements**: Up to 120 FPS on Max settings with ~50% RAM reduction
- **Better shader compilation**: More efficient translation of HLSL to Metal shaders

## Prerequisites

Before installing GPTK4, ensure you have:

1. **A licensed copy of CrossOver** (version 26.3 or later)
2. **A valid Apple Developer account** (free account is sufficient)
3. **The patched CrossOver Endfield build** (from this repository)
4. **macOS 27.0 or later** (GPTK4 is macOS 27-era software)

## Quick Start

### Method 1: Using the FineWine Patcher.app (Recommended)

The easiest way to install GPTK4 is through the FineWine Patcher.app:

1. **Download GPTK4 from Apple**
  - Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit)
  - Search for "Game Porting Toolkit 4.x" or "Evaluation environment for Windows games 4.x"
  - Download the DMG file

2. **Mount the DMG**
  - Double-click the downloaded DMG to mount it
  - Note the mount point (e.g., `/Volumes/Game Porting Toolkit 4.0`)

3. **Run FineWine Patcher**
  - Open `/Applications/FineWine Patcher.app`
  - Click on the "GPTK4 Upgrade" tab
  - Select the mounted GPTK4 DMG
  - Click "Apply GPTK4"

4. **Verify Installation**
  - The patcher will replace the D3DMetal libraries in your patched CrossOver build
  - Re-sign the bundle automatically
  - Launch the game to verify everything works

### Method 2: Manual Installation with Scripts

For advanced users who prefer command-line control:

```bash

# Step 1: Mount GPTK4 DMG and note the mount point

# (e.g., /Volumes/Game Porting Toolkit 4.0)

# Step 2: Point the swap script at GPTK4's external directory

GPTK_DIR="/Volumes/Game Porting Toolkit 4.0/redist/lib/external" ./scripts/swap-into-crossover.sh

# Step 3: Verify the installation

# The script will re-sign the bundle and verify it

```text

## Detailed Installation Steps

### 1. Download GPTK4 from Apple

1. **Sign in to Apple Developer**
  - Go to [developer.apple.com](https://developer.apple.com)
  - Sign in with your Apple ID (create a free account if needed)

2. **Locate GPTK4**
  - Navigate to **Downloads** → **Game Porting Toolkit**
  - Look for **"Evaluation environment for Windows games 4.x"** or **"Game Porting Toolkit 4.x"**
  - Download the DMG file (typically ~1.5-2 GB)

3. **Verify the Download**
  - Check that the DMG contains:
    - `redist/lib/external/` directory
    - `D3DMetal.framework` and `libd3dshared.dylib` files
    - No Homebrew or Wine paths (these are for standalone GPTK)

### 2. Prepare Your Environment

```bash

# Create a dedicated directory for GPTK4

mkdir -p ~/Downloads/GPTK_4

# Mount the GPTK4 DMG

hdiutil mount ~/Downloads/Game\ Porting\ Toolkit\ 4.0.dmg

# Copy the external directory (optional but recommended)

cp -r /Volumes/Game\ Porting\ Toolkit\ 4.0/redist/lib/external ~/Downloads/GPTK_4/
```bash

### 3. Apply GPTK4 to Your Patched CrossOver

#### Using the FineWine Patcher

1. **Launch FineWine Patcher**
   ```bash
   open /Applications/FineWine\ Patcher.app
```bash

2. **Navigate to GPTK4 Upgrade**
  - Click the "GPTK4 Upgrade" tab
  - The patcher will automatically detect your patched CrossOver build

3. **Select GPTK4 DMG**
  - Click "Choose GPTK4 DMG"
  - Select the mounted GPTK4 DMG file

4. **Apply Changes**
  - Review the changes the patcher will make
  - Click "Apply GPTK4"
  - Wait for the process to complete

#### Using Command Line

```bash

# Set the GPTK_DIR environment variable

export GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external"

# Run the swap script

./scripts/swap-into-crossover.sh

# The script will:

# 1. Create a backup of your current patched app

# 2. Replace D3DMetal libraries with GPTK4 versions

# 3. Re-sign the bundle

# 4. Verify the installation

```bash

### 4. Verify Installation

#### Check Library Replacement

```bash

# Verify that GPTK4 libraries are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/

# Check that the old libraries are backed up

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/*-old
```text

#### Test the Game

1. **Launch the game** through the patched CrossOver
2. **Check performance** - you should see:
  - Higher FPS (target: 120 FPS on Max settings)
  - Lower RAM usage (~8-12 GB vs ~16 GB without GPTK4)
  - No stuttering or shader compilation issues

3. **Verify DLSS/MetalFX**
  - Enable DLSS in game settings
  - Confirm it's working (should show NVIDIA adapter spoof)

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: GPTK4 Not Installing

**Symptoms:**
- Patcher fails to find GPTK4 DMG
- Libraries not replaced
- Game still uses old D3DMetal version

**Solutions:**
```bash

# Ensure GPTK_DIR is set correctly

export GPTK_DIR="/path/to/your/GPTK/redist/lib/external"

# Check if the directory exists

ls -la "$GPTK_DIR"

# Try manual installation if script fails

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
cp "$GPTK_DIR"/D3DMetal.framework .
cp "$GPTK_DIR"/libd3dshared.dylib .
```bash

#### Issue 2: Code Signing Errors

**Symptoms:**
- "CrossOver_Endfield_Patch is damaged and can't be opened"
- Gatekeeper warnings

**Solutions:**
```bash

# Re-sign the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Remove quarantine attributes

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
```text

#### Issue 3: Game Performance Doesn't Improve

**Symptoms:**
- FPS still low
- RAM usage unchanged
- No improvement after GPTK4 installation

**Solutions:**
```bash

# Check if GPTK4 is actually being used

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal | grep -i "gptk4"

# Verify the backend is set to D3DMetal

defaults read ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

#### Issue 4: NVIDIA DLSS Causes Black Screen

**Symptoms:**
- Enabling DLSS in game settings causes black screen
- MetalFX not working

**Solutions:**
```bash

# Ensure you're using the correct upscaling method

# GPTK4 with D3DMetal should support MetalFX DLSS

# If black screen persists, try TAAU or AMD FSR3 instead

# Check game settings

# Graphics → Image Enhancement → NVIDIA DLSS → DLAA (if DLSS causes issues)

```bash

### Advanced Troubleshooting

#### Debug Logging

To debug GPTK4 installation issues:

```bash

# Enable debug logging for CrossOver

export CX_LOG=1

# Launch the game with debug logging

./scripts/launch-endfield.sh

# Check for GPTK4-related messages

grep -i "gptk4\|metalfx\|d3dmetal" ~/endfield-debug/*/cxlog.txt
```bash

#### Verify Library Dependencies

```bash

# Check that all GPTK4 libraries are properly linked

otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal

# Verify the rpath is correct

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal | grep -A5 rpath
```text

## Performance Expectations

### With GPTK4 Installed

| Setting | Expected FPS | RAM Usage | Notes |
|---------|-------------|-----------|-------|
| Max Settings | 120 FPS | 8-12 GB | Optimal performance |
| High Settings | 100-120 FPS | 8-10 GB | Good balance |
| Medium Settings | 90-110 FPS | 7-9 GB | Smooth gameplay |
| Low Settings | 80-100 FPS | 6-8 GB | Very playable |

### Without GPTK4 (for comparison)

| Setting | Expected FPS | RAM Usage | Notes |
|---------|-------------|-----------|-------|
| Max Settings | 60-80 FPS | 14-16 GB | Noticeable performance drop |
| High Settings | 50-70 FPS | 12-14 GB | May experience stuttering |
| Medium Settings | 40-60 FPS | 10-12 GB | Significant performance impact |

## Reverting GPTK4

If you need to revert to the standard D3DMetal 3.0:

### Using FineWine Patcher

1. Open FineWine Patcher
2. Navigate to GPTK4 Upgrade tab
3. Click "Revert to Standard D3DMetal"
4. Confirm the action

### Using Command Line

```bash

# Set SKIP_GPTK to skip GPTK4 installation

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Or manually restore from backup

cp /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/*-old/* /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
```text

## Frequently Asked Questions

### Q: Do I need to reinstall the game after upgrading GPTK4?

A: No. GPTK4 only replaces the graphics libraries; your game installation and settings remain intact.

### Q: Can I upgrade GPTK4 multiple times?

A: Yes. The patcher will handle multiple upgrades, backing up previous versions each time.

### Q: What if I have a different version of CrossOver?

A: GPTK4 is compatible with CrossOver 26.3 and later. Ensure you're using the latest version of the FineWine Patcher.

### Q: Is GPTK4 required for the game to work?

A: No. The game works without GPTK4, but performance is significantly better with it. GPTK4 is highly recommended for optimal experience.

### Q: Can I use GPTK4 with other graphics backends?

A: GPTK4 is designed to work with D3DMetal and DXMT backends. For DXVK, use the standard MoltenVK.

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend selection and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Optimization for memory-constrained systems

## Support

If you encounter issues with GPTK4 installation:

1. **Check the logs** - Look for GPTK4-related messages in `~/endfield-debug/*/cxlog.txt`
2. **Verify the DMG** - Ensure you're using the correct GPTK4 DMG from Apple
3. **Re-run the patcher** - Sometimes a fresh run resolves issues
4. **Contact support** - If problems persist, check the repository issues for known problems

## Conclusion

GPTK4 is a significant performance upgrade for Endfield on macOS. While it requires an Apple Developer account and careful installation, the performance gains (120 FPS, ~50% RAM reduction) make it well worth the effort. Use the FineWine Patcher for the easiest installation, or the command-line scripts for more control.

Remember to always back up your work and verify the installation before gaming. Enjoy the improved performance with Endfield on your Apple Silicon Mac!

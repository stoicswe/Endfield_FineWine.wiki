# GPTK4 Upgrade Guide

> **Note:** This guide covers upgrading to Apple's **Game Porting Toolkit 4 (GPTK4)** for Endfield on macOS. GPTK4 is newer than the D3DMetal 3.0 bundled in CrossOver 26.3 and provides DirectX 12 → Metal 4 translation with enhanced features like MetalFX frame generation.

## Overview

GPTK4 (released June 2026) upgrades Apple's Game Porting Toolkit from version 3.0 to 4.0, providing:
- **DirectX 12 → Metal 4** translation (vs DX11 → Metal 3 in GPTK3)
- **MetalFX frame generation** for DLSS-like performance
- **Enhanced graphics pipeline** for modern games
- **Better integration** with newer macOS versions

While CrossOver 26.3 ships with D3DMetal 3.0, GPTK4 offers significant performance improvements for Endfield, especially when running in DirectX 12 mode.

## Prerequisites

### System Requirements

- **macOS:** 15 (Sequoia) or newer (GPTK4 requires macOS 27+ for full compatibility)
- **CrossOver:** 26.3 or newer (the patched Wine build from this project)
- **Apple Silicon:** M1/M2/M3/M4 series (Intel not supported)
- **Disk Space:** ~2 GB additional space for GPTK4 payload
- **The Game:** Licensed Arknights: Endfield installed in a CrossOver bottle

### Current State

Before upgrading, verify your current setup:
```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check current graphics backend

defaults read ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf CX_GRAPHICS_BACKEND
```text

## Step 1: Download GPTK4

### Method A: Official Apple Developer Download (Recommended)

1. **Access Apple Developer Resources**
  - Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Sign in with your Apple ID (free developer account is sufficient)

2. **Locate GPTK4**
  - Look for **"Evaluation environment for Windows games 4.x"** in the downloads list
  - Download the DMG file (approximately 1.2 GB)

3. **Mount and Extract**
   ```bash

# Mount the DMG

   hdiutil attach ~/Downloads/GPTK_4.dmg
   
# The volume will appear as /Volumes/GPTK_4

   GPTK_VOLUME="/Volumes/$(ls /Volumes/ | grep -i gptk)"
```bash

### Method B: Alternative Source (If Official Download Fails)

If the official download encounters issues, you can try:
- Community mirrors (verify integrity first)
- Previous releases if needed (but note version compatibility)

## Step 2: Backup Current Setup

Before making any changes, create a backup:

```bash

# Backup the current CrossOver app

cp -a /Applications/CrossOver.app /Applications/CrossOver.app.backup.$(date +%Y%m%d)

# Backup your bottle

cp -a ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield" ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield".backup.$(date +%Y%m%d)
```bash

## Step 3: Apply GPTK4 Upgrade

### Option A: Scripted Upgrade (Recommended)

Use the project's upgrade script to apply GPTK4 to your patched CrossOver:

```bash

# Set the GPTK directory path

GPTK_DIR="/Volumes/$(ls /Volumes/ | grep -i gptk)/redist/lib/external"

# Run the upgrade script

./scripts/swap-into-crossover.sh
```bash

**What this script does:**
- Creates a fresh copy of your CrossOver app
- Replaces the D3DMetal framework with GPTK4's version
- Updates the bundle signature
- Preserves your anti-cheat patches
- Verifies the installation

### Option B: Manual Upgrade

If you prefer manual control:

```bash

# Paths

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/$(ls /Volumes/ | grep -i gptk)"

# Navigate to the D3DMetal framework directory

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Backup current D3DMetal

mkdir -p backup
mv D3DMetal.framework backup/D3DMetal.framework.old
mv libd3dshared.dylib backup/libd3dshared.dylib.old

# Copy GPTK4 files

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Return to app root

cd - >/dev/null

# Remove quarantine attributes

xattr -rd com.apple.FinderInfo "$APP"
xattr -drs com.apple.quarantine "$APP"

# Re-sign the bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify

codesign --verify --deep --strict "$APP" && echo "GPTK4 upgrade verified"
```bash

## Step 4: Configure the Bottle for GPTK4

### Method A: Using the Bottle Configuration Script

```bash

# Update the bottle to use GPTK4 settings

./scripts/create-bottle.sh UPDATE=1
```bash

This script will:
- Set graphics backend to D3DMetal
- Enable DLSS (MetalFX)
- Enable MSync
- Configure other optimal settings

### Method B: Manual Bottle Configuration

Edit the bottle configuration file:

```bash

# Open the bottle config

nano ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

Add or modify these settings:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
WINEMSYNC=1
```yaml

### Method C: GUI Configuration (CrossOver Advanced Settings)

1. Open `CrossOver_Endfield_Patch.app`
2. Select the **"Arknights Endfield"** bottle
3. Right-click → **Advanced Settings**
4. Navigate to **Graphics** tab
5. Set **Graphics Backend** to **D3DMetal**
6. Enable **DLSS (MetalFX)**
7. Enable **MSync**
8. Click **Apply**

## Step 5: Test the Upgrade

### Basic Functionality Test

```bash

# Launch the game with DirectX 12 (GPTK4's strength)

./scripts/launch-endfield.sh -force-d3d12

# Or use the launcher

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher: select "Launch with DirectX 12" from the dropdown

```bash

### Performance Test

```bash

# Run a performance benchmark

./scripts/benchmark-endfield.sh

# Check system resources during gameplay

top -l 60 -pid $(pgrep -f "Endfield.exe") | head -20
```bash

### Verification Checklist

✅ **Game launches** without white screen  
✅ **Graphics render correctly** (no missing textures/shaders)  
✅ **DLSS/MetalFX works** (check for NVIDIA adapter spoofing)  
✅ **FPS stable** (target 60 FPS on M4 Pro/Max)  
✅ **No crashes** during initial gameplay  

## Step 6: Optimize for GPTK4

### Graphics Settings Optimization

GPTK4 enables better graphics, so you can adjust settings:

```bash

# In-game graphics settings to try:

- Graphics Quality: High/Medium
- Resolution: Native (or 1080p if needed)
- DLSS/MetalFX: On (GPTK4's MetalFX)
- MSync: On (already enabled)
- V-Sync: Off (for best performance)
```bash

### Performance Monitoring

Monitor system resources during extended play:

```bash

# Real-time monitoring script

./scripts/monitor-performance.sh
```bash

### Common GPTK4 Issues and Solutions

#### Issue 1: "Adapter not found" or "No compatible GPU"

**Solution:** Ensure your macOS version supports GPTK4 (macOS 27+ recommended)

#### Issue 2: "Metal framework not found"

**Solution:** Re-run the upgrade script or manually verify D3DMetal.framework exists

#### Issue 3: Performance degradation

**Solution:**
- Lower in-game texture quality
- Disable high-resolution mode
- Close background applications before launching

## Step 7: Verify Anti-Cheat Still Works

GPTK4 upgrade should not affect the anti-cheat patches:

```bash

# Test that ACE still loads

./scripts/test-ace.sh

# Check for ACE processes

pgrep -f "ACE-"
```bash

## Step 8: Create a Restore Point

Before finalizing, create a backup of your GPTK4 setup:

```bash

# Create a GPTK4-specific backup

cp -a /Applications/CrossOver_Endfield_Patch.app /Applications/CrossOver_Endfield_Patch_GPTK4.app
cp -a ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield" ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"_GPTK4
```text

## Troubleshooting

### GPTK4 Installation Issues

#### Problem: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. If upgrading from an older version, reinstall CrossOver first.

#### Problem: "Signature verification failed"

**Solution:** Re-run the upgrade script or manually re-sign the bundle:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Problem: "D3DMetal framework not found"

**Solution:** Verify GPTK4 files were copied correctly:
```bash
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
```bash

### GPTK4 Performance Issues

#### Problem: Low FPS or stuttering

**Solution:**
```bash

# Check system resources

./scripts/check-system-resources.sh

# Try lower settings

# In game: Graphics Quality → Low, Texture Quality → Medium

```bash

#### Problem: White screen or graphics corruption

**Solution:**
```bash

# Reset to D3DMetal 3.0 temporarily

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Test to isolate issue

# Then reapply GPTK4 with debugging

```bash

### Compatibility Issues

#### Problem: Game update resets renderer to Vulkan

**Solution:** Force DirectX 12 mode:
```bash
./scripts/launch-endfield.sh -force-d3d12
```javascript

#### Problem: "Adapter is NVIDIA" warning

**Solution:** This is expected - GPTK4 spoofs NVIDIA adapter for DLSS. It's normal and functional.

## Advanced Configuration

### Custom Environment Variables

Add custom settings to your bottle:

```bash

# Set custom graphics settings

defaults write ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf \
    'CX_GRAPHICS_BACKEND' -string 'd3dmetal' \
    'D3DM_ENABLE_METALFX' -string '1' \
    'WINEMSYNC' -string '1'
```bash

### Command Line Launch Options

```bash

# Launch with specific graphics settings

./scripts/launch-endfield.sh -force-d3d12 -graphics-quality high -resolution native

# Or use wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    -force-d3d12
```bash

## Uninstalling GPTK4 (If Needed)

If you need to revert to the bundled D3DMetal 3.0:

```bash

# Restore from backup

cp -a /Applications/CrossOver.app.backup_*/Contents/SharedSupport/CrossOver \
     /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver

# Or use the skip-GPTK option

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Re-sign and verify

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

## Frequently Asked Questions

### Q: Does GPTK4 work on all macOS versions?

**A:** GPTK4 requires macOS 27+ for full compatibility. On macOS 26, it works but may have limitations.

### Q: Can I use GPTK4 with the stock CrossOver?

**A:** No. GPTK4 must be applied to the **patched** CrossOver (`CrossOver_Endfield_Patch.app`) that contains the anti-cheat fixes.

### Q: Will GPTK4 break my existing bottle?

**A:** No. The upgrade process preserves your bottle settings and anti-cheat patches.

### Q: How much performance improvement should I expect?

**A:** GPTK4 typically provides 10-20% better performance in DirectX 12 titles, with more significant improvements in complex scenes with DLSS/MetalFX enabled.

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Performance optimization tips
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [13 Working Solution](13-working-solution.md) - How the anti-cheat patches work
- [04 Building CrossOver Wine](04-building-crossover-wine.md) - Building the patched Wine

## Support

If you encounter issues with GPTK4 upgrade:

1. **Check the logs:** Look in `~/Library/Logs/CrossOver/` for error messages
2. **Re-run the upgrade:** Sometimes files get corrupted during installation
3. **Verify signatures:** Ensure the app is properly signed before launching
4. **Test with D3DMetal 3.0:** Temporarily revert to confirm the issue is GPTK4-specific

The GPTK4 upgrade should now be complete! You should experience improved graphics performance and DirectX 12 support for Endfield on your Apple Silicon Mac.

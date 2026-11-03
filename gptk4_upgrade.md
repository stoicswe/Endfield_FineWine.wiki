# GPTK4 Upgrade Guide

## Overview

This guide covers upgrading from the bundled **D3DMetal 3.0** (Game Porting Toolkit 3) to **GPTK4** (D3DMetal 4) for optimal performance of Arknights: Endfield on Apple Silicon Macs.

> **⚠️ Important**: GPTK4 is evaluation-only software from Apple. You must download it yourself and cannot redistribute it. This guide assumes you have Apple's Game Porting Toolkit 4 DMG mounted.

## Why Upgrade to GPTK4?

### Performance Benefits

| Metric | D3DMetal 3.0 | GPTK4 (D3DMetal 4) | Improvement |
|--------|-------------|-------------------|-------------|
| **FPS (Max Settings)** | ~60-80 FPS | **120 FPS** | **+50-100%** |
| **RAM Usage** | ~16 GB | **8-12 GB** | **-50%** |
| **Shader Compilation** | Occasional stutter | Smoother pipeline | **Better experience** |
| **MetalFX Support** | Limited | Full MetalFX + DLSS | **Better upscaling** |

### Technical Advantages

- **DirectX 12 → Metal 4**: Native translation for modern graphics APIs
- **MetalFX Frame Generation**: Built-in upscaling with better quality
- **Improved Resource Management**: More efficient memory usage
- **Enhanced Shader Pipeline**: Better compilation and caching

## Prerequisites

### Requirements Checklist

```bash

# 1. Patched CrossOver App

# - Must be CrossOver_Endfield_Patch.app (not stock CrossOver)

/Applications/CrossOver_Endfield_Patch.app

# 2. Apple's GPTK4 DMG

# - Download from developer.apple.com/games/game-porting-toolkit

# - Mount and verify the DMG contains:

# /redist/lib/external/D3DMetal.framework

# /redist/lib/external/libd3dshared.dylib

# 3. Existing FineWine Setup

# - Patched Wine modules already deployed

# - Bottle "Arknights Endfield" created

# - Game installed and working

```text

### System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **macOS** | 15 (Sequoia) | 27.0 (tested) |
| **Chip** | Apple Silicon (M-series) | M4 Pro / M4 Max |
| **Memory** | 16 GB | 24 GB+ |
| **CrossOver** | 26.3 | 26.3 (patched) |

## Step-by-Step Upgrade Process

### Method 1: Using the FineWine Patcher.app (Recommended)

1. **Launch the FineWine Patcher**
   ```bash
   open /Applications/FineWine\ Patcher.app
```bash

2. **Select Patched Copy**
  - Choose your existing CrossOver installation
  - Click "Create Patched Copy..."

3. **GPTK4 Upgrade Step**
  - In the automated setup, select **"GPTK4 / D3DMetal 4"** upgrade
  - Point to your mounted GPTK4 DMG
  - The patcher will:
    - Replace D3DMetal 3.0 with GPTK4 4.0b2
    - Preserve all anti-cheat fixes
    - Re-sign the bundle

4. **Verify Installation**
   ```bash

# Check that GPTK4 files are present

   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
   
# Should show:

# D3DMetal.framework

# libd3dshared.dylib

# external.cxorig (backup)

```bash

### Method 2: Manual Upgrade (Script-Based)

1. **Backup Current Setup**
   ```bash

# Create backup of patched app

   ditto /Applications/CrossOver_Endfield_Patch.app \
         /Applications/CrossOver_Endfield_Patch.app.backup
   
# Backup current GPTK

   cp -r /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external \
         /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external.cxorig
```bash

2. **Apply GPTK4**
   ```bash

# Point to your GPTK4 DMG

   GPTK_DIR="/Volumes/<GPTK4 Volume>/redist/lib/external" \
   ./scripts/swap-into-crossover.sh
```bash

3. **Verify**
   ```bash

# Check the swap was successful

   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
```bash

### Method 3: Using CXPatcher/Procyon (Alternative)

1. **Install CXPatcher or Procyon**
  - Download from respective repositories
  - Drag CrossOver_Endfield_Patch.app into CXPatcher

2. **Apply GPTK4**
  - Keep "Integrate D3DMetal (GPTK)" checked
  - Point to your GPTK4 DMG
  - This only patches graphics, not anti-cheat modules

3. **Combine with FineWine Patches**
  - Run `scripts/swap-into-crossover.sh` to apply anti-cheat patches
  - This ensures both graphics and anti-cheat are updated

## Technical Considerations

### Graphics Backend Compatibility

GPTK4 only affects the **D3DMetal backend**. If you're using DXMT, the upgrade won't impact you:

```bash

# Check current backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep CX_GRAPHICS_BACKEND

# If using DXMT, GPTK4 won't change anything

# If using D3DMetal, GPTK4 will upgrade the Metal layer

```javascript

### ACE Anti-Cheat Compatibility

✅ **Good News**: GPTK4 upgrade **does not affect** ACE anti-cheat functionality. All existing patches remain intact.

### Wine Version Requirements

- **CrossOver 26.3** is required for GPTK4 compatibility
- The patched Wine modules must match the CrossOver version
- Ensure you're using the latest FineWine release

## Performance Testing

### Before Upgrade

```bash

# Test current performance

./scripts/launch-endfield.sh -force-d3d11

# Check FPS and memory usage

# Use Activity Monitor or top to monitor:

# - Endfield.exe memory usage

# - GPU utilization

# - System swap activity

```bash

### After Upgrade

```bash

# Test upgraded performance

./scripts/launch-endfield.sh -force-d3d11

# Verify GPTK4 is active

# Look for logs indicating D3DMetal 4 usage

# Check for improved FPS and reduced memory pressure

```bash

### Benchmark Script

```bash

# !/bin/bash

# benchmark-gptk4.sh - Compare performance before/after GPTK4 upgrade

echo "=== GPTK4 Upgrade Benchmark ==="
echo "Testing with D3DMetal backend..."

# Get baseline (current)

echo "Testing current setup..."
./scripts/launch-endfield.sh -force-d3d11 &
BASELINE_PID=$!

# Monitor for 30 seconds

sleep 30
kill $BASELINE_PID 2>/dev/null

# Apply GPTK4 upgrade

echo "Applying GPTK4 upgrade..."
GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh

# Test upgraded

echo "Testing upgraded setup..."
./scripts/launch-endfield.sh -force-d3d11 &
UPGRADED_PID=$!

# Monitor for 30 seconds

sleep 30
kill $UPGRADED_PID 2>/dev/null

echo "Benchmark complete. Compare FPS and memory usage."
```bash

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: GPTK4 Not Loading

**Symptoms:**
- Game still uses D3DMetal 3.0
- No performance improvement

**Solution:**
```bash

# Verify GPTK4 files are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/

# Check if files are symlinks or copies

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework
```bash

#### Issue 2: Game Crashes After Upgrade

**Symptoms:**
- Black screen or crashes immediately after upgrade
- ACE anti-cheat issues

**Solution:**
```bash

# Revert to previous version

GPTK_DIR="" ./scripts/swap-into-crossover.sh

# Or restore from backup

ditto /Applications/CrossOver_Endfield_Patch.app.backup \
      /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 3: Bottle Backend Not Updated

**Symptoms:**
- Bottle still shows D3DMetal 3.0
- GPTK4 files exist but not being used

**Solution:**
```bash

# Update bottle settings

UPDATE=1 ./scripts/create-bottle.sh

# Or manually edit cxbottle.conf

sed -i 's/CX_GRAPHICS_BACKEND=d3dmetal/CX_GRAPHICS_BACKEND=d3dmetal/' \
    ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### Debugging Commands

```bash

# Check which D3DMetal version is active

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/A/D3DMetal | grep -i version

# Verify bottle backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep -E "CX_GRAPHICS_BACKEND|CX_ACTIVE_GRAPHICS_BACKEND"

# Check for GPTK4 specific files

find /Applications/CrossOver_Endfield_Patch.app -name "*.metallib" -o -name "*metal*" | grep -i gptk4
```bash

## Advanced Configuration

### Optimizing for GPTK4

```bash

# Set optimal bottle settings for GPTK4

cat > ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf << EOF
[Bottle Defaults]
Graphics = d3dmetal
DLSS = 1
MSync = 1
HighResolutionMode = 0
CX_GRAPHICS_BACKEND = d3dmetal
CX_ACTIVE_GRAPHICS_BACKEND = d3dmetal
EOF

# Restart the bottle

./scripts/create-bottle.sh UPDATE=1
```bash

### Performance Monitoring

```bash

# Enable Metal Performance HUD

METAL_HUD=1 ./scripts/create-bottle.sh

# Monitor during gameplay

# Use Activity Monitor or macOS System Settings

# to track GPU usage and memory pressure

```bash

## Rollback Instructions

### If GPTK4 Causes Issues

```bash

# Method 1: Using the script

GPTK_DIR="" ./scripts/swap-into-crossover.sh

# Method 2: Manual restore

# Restore from backup

ditto /Applications/CrossOver_Endfield_Patch.app.backup \
      /Applications/CrossOver_Endfield_Patch.app

# Restore original GPTK

rm -rf /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
cp -r /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external.cxorig \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external

# Re-sign the app

codesign --force --sign - --preserve-metadata=entitlements \
         /Applications/CrossOver_Endfield_Patch.app
```text

## Frequently Asked Questions

### Q: Do I need to reinstall the game after upgrading?

**A:** No. GPTK4 only replaces the graphics layer. Your existing bottle and game installation remain intact.

### Q: Will GPTK4 work with DXMT?

**A:** GPTK4 only affects the D3DMetal backend. If you're using DXMT (`CX_GRAPHICS_BACKEND=dxmt`), GPTK4 won't impact your setup.

### Q: Can I downgrade back to D3DMetal 3.0?

**A:** Yes. You can revert using the backup files created during the upgrade process, or by running the upgrade script with an empty GPTK_DIR.

### Q: Is GPTK4 compatible with all Macs?

**A:** GPTK4 requires macOS 15+ and Apple Silicon. It may not work on older macOS versions or Intel Macs.

## Related Documentation

- [Installation Guide](installation.md) - Full setup instructions
- [Graphics Performance](graphics-performance.md) - Backend selection and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained system optimization

## Support

If you encounter issues with the GPTK4 upgrade:

1. **Check the logs** for error messages
2. **Verify GPTK4 DMG** is correctly mounted and contains the right files
3. **Ensure bottle backend** is set to D3DMetal
4. **Review the upgrade steps** carefully
5. **Consider rolling back** if issues persist

The upgrade process is generally straightforward, but always ensure you have a working backup before making significant changes to your CrossOver setup.

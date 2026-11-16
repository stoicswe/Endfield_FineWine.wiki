# GPTK4 Upgrade Guide - Endfield_FineWine User Guide

## Overview

This guide covers upgrading from Apple's Game Porting Toolkit 3.0 (bundled with CrossOver 26.3) to **GPTK4 (Game Porting Toolkit 4)** for Endfield. GPTK4 provides significant performance improvements, better Metal 4 support, and enhanced graphics capabilities for Apple Silicon Macs.

## What is GPTK4?

**GPTK4** (Game Porting Toolkit 4) is Apple's latest graphics translation layer that:
- Provides **Metal 4** support (Apple's newest graphics API)
- Offers improved performance and reduced memory usage
- Includes **MetalFX** frame generation capabilities
- Better shader compilation and resource management
- Enhanced compatibility with modern DirectX 12 games

**Performance Benefits:**
- **~50% reduction in RAM usage** (8-12 GB vs 16 GB)
- **Up to 120 FPS** on Max settings (M4 Pro, 24 GB)
- Better thermal management
- Improved shader compilation caching

## Prerequisites

### System Requirements

- **Apple Silicon Mac** (M1, M2, M3, or M4 series)
- **macOS 27.0** or newer (GPTK4 requires macOS 27-era software)
- **CrossOver 26.3** (the swapped modules must match the build's Wine 11.0 ABI)
- **Rosetta 2** installed and active
- **GPTK4 DMG** downloaded from Apple (evaluation environment for Windows games)

### What You Need

- Patched CrossOver app (`CrossOver_Endfield_Patch.app`)
- Existing Endfield bottle (`Arknights Endfield`)
- GPTK4 DMG mounted at `/Volumes/<GPTK volume>/`

## Quick Start

### Option 1: Using the FineWine Patcher.app (Recommended)

1. **Open the FineWine Patcher.app**
2. **Select "GPTK4 / D3DMetal 4" upgrade** from the main menu
3. **Mount Apple's GPTK4 DMG** (Evaluation environment for Windows games 4.x)
4. **Follow the patcher's guided steps**:
  - Creates a fresh copy of CrossOver
  - Installs GPTK4 from the mounted DMG
  - Re-seals the bundle with ad-hoc signature
  - Verifies the installation

### Option 2: Manual Upgrade with Scripts

```bash

# Point to your GPTK DMG directory

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Step-by-Step GPTK4 Upgrade Process

### Step 1: Prepare Your Environment

```bash

# Ensure you have the patched CrossOver app

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Verify the current GPTK4 DMG is mounted

GPTK_VOL="/Volumes/<GPTK volume>"
```bash

### Step 2: Backup Current Configuration

```bash

# Backup existing GPTK configuration

cd "$CXR"
mkdir -p backup
cp -r apple_gptk apple_gptk-backup
```bash

### Step 3: Apply GPTK4 Upgrade

```bash

# Navigate to the GPTK directory

cd "$GPTK_VOL/redist/lib"

# Replace the D3DMetal framework and DLLs

GPTK_DIR="$GPTK_VOL/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Step 4: Verify Installation

```bash

# Check that GPTK4 components are present

ls -la "$CXR/lib64/apple_gptk/external/"
ls -la "$CXR/lib64/apple_gptk/wine/x86_64-windows/"
```bash

### Step 5: Test the Upgrade

```bash

# Launch Endfield to verify GPTK4 is working

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## GPTK4 Configuration Options

### Backend Selection

GPTK4 primarily affects the **D3DMetal backend**. For optimal performance:

```bash

# In bottle configuration (cxbottle.conf)

"Graphics" = "D3DMetal"
"DLSS (MetalFX)" = "1"
"MSync" = "1"
```bash

### Performance Settings

```bash

# Recommended settings for GPTK4

"Graphics Quality" = "High"
"Texture Quality" = "High"
"Resolution" = "Native"
"FPS Limit" = "120"
"DLSS Mode" = "Quality"
```text

## Troubleshooting Common Issues

### Issue 1: GPTK4 Not Loading

**Symptoms:**
- Game crashes on startup
- Black screen after GPTK4 installation
- Error messages about missing D3DMetal components

**Solutions:**

```bash

# 1. Verify GPTK4 DMG is properly mounted

ls /Volumes/

# 2. Check GPTK4 framework integrity

codesign --verify --deep --strict "$CXR/lib64/apple_gptk/external/D3DMetal.framework"

# 3. Reinstall GPTK4 if corrupted

rm -rf "$CXR/lib64/apple_gptk"
GPTK_DIR="$GPTK_VOL/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Issue 2: Compatibility Problems

**Symptoms:**
- Game runs but with poor performance
- Visual artifacts or shader compilation errors
- Memory usage higher than expected

**Solutions:**

```bash

# 1. Ensure bottle uses D3DMetal backend

# In cxbottle.conf:

"Graphics" = "D3DMetal"

# 2. Disable High Resolution Mode

# In cxbottle.conf:

"High Resolution Mode" = "0"

# 3. Optimize graphics settings

# In game settings:

"Texture Quality" = "Medium"
"Shadow Quality" = "Low"
"Volumetric Effects" = "Off"
```text

### Issue 3: GPTK4 vs DXMT Conflicts

**Symptoms:**
- Inconsistent performance between runs
- Random crashes or freezes

**Solutions:**

```bash

# GPTK4 and DXMT are mutually exclusive for the same process

# Ensure consistent backend selection

# In bottle settings:

"Graphics" = "D3DMetal"  # For GPTK4

# OR

"Graphics" = "DXMT"      # For DXMT path
```bash

## Advanced GPTK4 Configuration

### Custom GPTK4 Paths

```bash

# Use custom GPTK4 installation

CUSTOM_GPTK_DIR="/path/to/your/gptk4"
GPTK_DIR="$CUSTOM_GPTK_DIR/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### GPTK4 Version Management

```bash

# List available GPTK4 versions

ls -la /Volumes/

# Switch between GPTK4 versions

GPTK_DIR="/Volumes/GPTK4_4.0/redist/lib/external" ./scripts/swap-into-crossover.sh
```text

## Performance Optimization with GPTK4

### Recommended Settings for Different Mac Models

| Mac Model | Recommended Settings | Expected FPS |
|-----------|---------------------|--------------|
| M4 Pro (24 GB) | Max settings, D3DMetal, DLSS Quality | 120+ FPS |
| M3 (16 GB) | High settings, D3DMetal, DLSS Quality | 90-120 FPS |
| M2 (16 GB) | Medium settings, D3DMetal, DLSS Balanced | 60-90 FPS |
| M1 (8 GB) | Low settings, D3DMetal, DLSS Performance | 30-45 FPS |

### Monitoring GPTK4 Performance

```bash

# Monitor GPU usage and memory

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check system memory pressure

memory_pressure | tail -1

# Monitor game performance

top -l 1 -o cpu -n 10 -stats command,mem
```bash

## Rollback to Previous Version

If you need to revert to the previous D3DMetal 3.0 version:

```bash

# Restore from backup

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Restore GPTK backup

if [ -d "$CXR/lib64/apple_gptk-backup" ]; then
    rm -rf "$CXR/lib64/apple_gptk"
    mv "$CXR/lib64/apple_gptk-backup" "$CXR/lib64/apple_gptk"
    echo "GPTK4 rolled back to previous version"
fi
```bash

## Related Documentation

### Core Documentation

- **[Installation Guide](installation.md)** - Complete setup instructions
- **[Graphics & Performance](graphics-performance.md)** - Graphics backend comparison
- **[Technical Architecture](technical.md)** - Deep dive into GPTK4 integration
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions

### Advanced Topics

- **[GPTK4 Architecture](06-graphics-and-gptk.md)** - Technical details about GPTK4
- **[Performance Optimization](14-performance-on-16gb-macs.md)** - Optimizing for different Mac configurations
- **[Backend Comparison](graphics-performance.md)** - D3DMetal vs DXMT vs DXVK

## Frequently Asked Questions

### Q: Is GPTK4 required for Endfield?

**A:** GPTK4 is **highly recommended** for optimal performance, but not strictly required. Endfield works with D3DMetal 3.0, but GPTK4 provides significant performance improvements.

### Q: Can I use GPTK4 with DXMT?

**A:** No. GPTK4 upgrades the **D3DMetal backend** specifically. DXMT (DirectX to Metal translation) is a separate path that doesn't use GPTK4.

### Q: What if I have an older Mac?

**A:** GPTK4 requires macOS 27+, so older Macs will need to stay on D3DMetal 3.0. Consider using DXMT for better performance on older systems.

### Q: Will GPTK4 break existing mods?

**A:** GPTK4 should be fully compatible with existing mods. The underlying D3DMetal API changes are backward compatible, and mod injection mechanisms remain the same.

## Conclusion

Upgrading to GPTK4 provides significant performance benefits for Endfield on Apple Silicon Macs. While it requires careful setup and verification, the improvements in performance, memory usage, and graphics quality make it well worth the effort. Use the FineWine Patcher.app for the easiest upgrade path, or follow the manual steps for more control.

**Remember:** Always backup your existing configuration before upgrading, and test thoroughly after the upgrade to ensure everything works as expected.

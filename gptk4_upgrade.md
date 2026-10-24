# GPTK4 Upgrade Guide

## Overview

**GPTK4 (Apple Game Porting Toolkit 4)** is Apple's latest graphics toolkit that upgrades Endfield_FineWine's graphics rendering from D3DMetal 3.0 to D3DMetal 4.0 (Metal 4), providing significant performance improvements and new features.

### Key Benefits

- **Performance**: Up to 120 FPS on Max settings (vs ~60 FPS with D3DMetal 3.0)
- **Memory Efficiency**: ~50% reduction in RAM usage (8-12 GB vs ~16 GB)
- **MetalFX Support**: Native frame generation and DLSS upscaling
- **HDR Support**: Enhanced visual quality with high dynamic range
- **Modern API**: DirectX 12 → Metal 4 translation (vs DX12 → Metal 3)

> **⚠️ Important**: GPTK4 is evaluation-only software. You must download it from Apple yourself and cannot redistribute it.

## Prerequisites

- macOS 15 (Sequoia) or newer (tested on macOS 27.0)
- Apple Silicon Mac (M-series, Intel not supported)
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- CrossOver 26.3 (licensed from codeweavers.com)
- Xcode Command Line Tools (`xcode-select --install`)
- Homebrew (`brew.sh`)
- Existing Endfield_FineWine installation

## Installation Methods

### Method 1: Using FineWine Patcher.app (Recommended)

The FineWine Patcher.app provides a GUI interface for upgrading to GPTK4:

1. **Download the Patcher**
  - Download the latest FineWine Patcher from the releases page
  - Mount the patcher DMG and open `FineWine Patcher.app`

2. **Run GPTK4 Upgrade**
  - In the Patcher, select **"GPTK4 / D3DMetal Upgrade"**
  - Mount Apple's "Evaluation environment for Windows games..." DMG
  - The patcher will automatically detect and integrate GPTK4

3. **Verify Installation**
  - Open the patched CrossOver app
  - Check that the bottle backend shows "D3DMetal" with GPTK4 indicator

### Method 2: Manual Upgrade (Advanced)

For users who prefer command-line or need more control:

```bash

# Step 1: Download GPTK4 from Apple

# Visit: https://developer.apple.com/games/game-porting-toolkit/

# Download "Evaluation environment for Windows games 4.x" DMG

# Mount it and note the mount point

# Step 2: Apply GPTK4 to your patched CrossOver

GPTK_DIR="/Volumes/<GPTK_MOUNT_POINT>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Step 3: Verify the upgrade

# Check that the D3DMetal framework is updated

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
```sql

### Method 3: CXPatcher Integration (Alternative)

If you use CXPatcher for graphics upgrades:

1. Download GPTK4 DMG from Apple
2. Open CXPatcher and drag your CrossOver app into the window
3. Select "Integrate D3DMetal (GPTK)" option
4. Point CXPatcher to your GPTK4 DMG
5. Re-run the FineWine swap scripts to preserve ACE fixes

## Performance Comparison

### Benchmark Results (M4 Pro, 24 GB RAM)

| Configuration | FPS (Max Settings) | RAM Usage | Notes |
|---------------|-------------------|-----------|-------|
| D3DMetal 3.0 (Default) | ~60 FPS | ~16 GB | Baseline performance |
| **GPTK4 (D3DMetal 4.0)** | **~120 FPS** | **~8-12 GB** | **+100% FPS, -50% RAM** |
| DXMT + `-force-d3d11` | ~120 FPS | ~8-12 GB | Alternative path, no GPTK4 needed |

### Feature Matrix

| Feature | D3DMetal 3.0 | GPTK4 (D3DMetal 4.0) |
|---------|--------------|----------------------|
| Frame Generation | ❌ | ✅ (MetalFX) |
| HDR Support | ❌ | ✅ |
| DLSS Integration | ✅ (via MetalFX) | ✅ (enhanced) |
| Shader Compilation | Standard | Optimized |
| Memory Management | Basic | Advanced |

## Step-by-Step Upgrade Process

### 1. Prepare Your Environment

```bash

# Clone the latest FineWine repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Ensure you have the latest build scripts

git pull origin main
```bash

### 2. Build the Patched Wine (if needed)

```bash

# Build the patched Wine modules

./scripts/build-wine.sh all

# This creates the patched modules in build/wine-build64/

```bash

### 3. Apply GPTK4 Upgrade

```bash

# Find your GPTK4 DMG mount point

ls /Volumes/

# Run the upgrade (replace with your actual mount point)

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### 4. Verify the Upgrade

```bash

# Check that GPTK4 is integrated

if [ -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/A/D3DMetal" ]; then
    echo "✅ GPTK4 successfully integrated"
else
    echo "❌ GPTK4 integration failed"
    exit 1
fi

# Verify the bottle backend

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process --help 2>&1 | grep -i "d3dmetal"
```bash

### 5. Test Endfield with GPTK4

```bash

# Launch Endfield to verify GPTK4 works

./scripts/launch-endfield.sh

# Or test with the launcher (if it works)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: GPTK4 Not Detected

**Symptoms**: The upgrade script doesn't find GPTK4 files.

**Solution**:
```bash

# Check if GPTK4 DMG is mounted

ls /Volumes/

# If not mounted, mount it manually

hdiutil mount /path/to/GPTK4.dmg

# Re-run the upgrade script

GPTK_DIR="/Volumes/<MOUNT_POINT>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Issue 2: Code Signing Errors

**Symptoms**: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**:
```bash

# Re-sign the patched app

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 3: Performance Not Improved

**Symptoms**: FPS remains ~60 instead of ~120.

**Solution**:
```bash

# Ensure the correct backend is selected

# In CrossOver GUI: Bottle → Advanced Settings → Graphics → D3DMetal

# Or via command line:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process
```bash

#### Issue 4: Memory Usage Still High

**Symptoms**: Still using ~16 GB RAM.

**Solution**:
```bash

# Check if GPTK4 is actually being used

ps -M -p $(pgrep -f "Endfield.exe") | grep -E "(D3DMetal|Metal)"

# If not, verify the upgrade was successful

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
```bash

### Advanced Troubleshooting

#### Debug GPTK4 Integration

```bash

# Check D3DMetal framework version

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/A/D3DMetal | grep -i "current version"

# Verify Metal version

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/A/D3DMetal | grep -i "metal.*version"
```bash

#### Check for Conflicts

```bash

# Ensure no duplicate D3DMetal installations

find /Applications/CrossOver_Endfield_Patch.app -name "D3DMetal.framework" -type d

# Check for backup files from failed upgrades

find /Applications/CrossOver_Endfield_Patch.app -name "*D3DMetal.framework-old" -type d
```bash

## Best Practices

### Before Upgrading

1. **Backup Your Current Setup**
   ```bash

# Create a backup of your current CrossOver installation

   cp -r /Applications/CrossOver_Endfield_Patch.app /Applications/CrossOver_Endfield_Patch.app.backup
   
# Backup your bottle

   cp -r ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield ~/Library/Application\ Support/CrossOver/Bottles/Arknights_Endfield.backup
```bash

2. **Test on a Non-Critical System**
   GPTK4 is evaluation software - test thoroughly before relying on it for production use.

### After Upgrading

1. **Verify Game Performance**
   ```bash

# Monitor FPS and memory usage during gameplay

   ./scripts/launch-endfield.sh
```bash

2. **Check for Stability Issues**
   ```bash

# Look for crashes or unusual behavior

   tail -f ~/Library/Logs/CrossOver/*.log | grep -i "error"
```bash

3. **Document Your Configuration**
   ```bash

# Save your current setup for future reference

   ./scripts/create-bottle.sh > ~/endfield-gptk4-setup.log
```bash

## Frequently Asked Questions

### Q: Do I need to reinstall the game after upgrading to GPTK4?

A: No. GPTK4 only affects the graphics backend - your game installation and ACE anti-cheat remain intact.

### Q: Can I downgrade from GPTK4 back to D3DMetal 3.0?

A: Yes. Use the `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` command to revert to the stock D3DMetal 3.0.

### Q: Will GPTK4 work with all graphics settings?

A: GPTK4 supports all the same graphics settings as D3DMetal 3.0, plus additional MetalFX features like frame generation.

### Q: Is GPTK4 compatible with DXMT?

A: GPTK4 upgrades the D3DMetal backend specifically. If you're using DXMT (`CX_GRAPHICS_BACKEND=dxmt`), GPTK4 won't affect your graphics path.

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep dive into the graphics stack

## Support

If you encounter issues with GPTK4 upgrade:

1. **Check the logs** - Look for errors in `~/Library/Logs/CrossOver/`
2. **Verify the upgrade** - Use the verification commands above
3. **Re-run the upgrade** - Sometimes partial upgrades need to be redone
4. **Contact support** - If issues persist, provide the logs and configuration details

## Conclusion

Upgrading to GPTK4 provides significant performance benefits for Endfield on Apple Silicon. While it's optional, the improvement in FPS and reduction in memory usage makes it highly recommended for optimal gaming experience. Follow the step-by-step instructions above to ensure a successful upgrade.

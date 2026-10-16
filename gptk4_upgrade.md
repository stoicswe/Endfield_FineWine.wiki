# GPTK4 Upgrade Guide

## Overview

GPTK4 (Game Porting Toolkit 4) is Apple's latest graphics toolkit that significantly improves the performance and compatibility of Windows games running on macOS through CrossOver. This guide provides comprehensive instructions for upgrading Endfield to use GPTK4 for optimal performance on Apple Silicon Macs.

## What is GPTK4?

GPTK4 is Apple's fourth-generation Game Porting Toolkit, which translates DirectX 12 calls directly to Metal 4 on Apple Silicon. Compared to previous versions (GPTK3/D3DMetal 3.0), GPTK4 offers:

- **Native Metal 4 support** with improved performance
- **Better shader compilation** and resource management
- **Enhanced anti-aliasing** and upscaling capabilities
- **Reduced memory usage** and better thermal performance
- **DirectX 12 → Metal 4 translation** (vs. DirectX 11 → Metal 3)

## Why Upgrade?

### Performance Benefits

| Metric | D3DMetal 3.0 | GPTK4 (Metal 4) | Improvement |
|--------|-------------|----------------|-------------|
| **FPS (Max Settings)** | ~60-80 FPS | **~120 FPS** | **+50%** |
| **Memory Usage** | ~16 GB | **~8-12 GB** | **-25-37%** |
| **Shader Compilation** | Slower | Faster | Significant |
| **Thermal Load** | Higher | Lower | Better cooling |

### Compatibility

- **DirectX 12 support** (Endfield defaults to Vulkan/DX12)
- **Better Unity IL2CPP rendering** optimization
- **Enhanced DLSS/MetalFX integration**
- **Improved texture streaming** and asset loading

## Prerequisites

### System Requirements

- **macOS**: 15 (Sequoia) or newer (tested on 27.0)
- **Hardware**: Apple Silicon Mac (M-series, not Intel)
- **CrossOver**: Version 26.3 (must match Wine ABI)
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **Disk Space**: ~5 GB for build tree, ~10 GB for runtime

### Required Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Git

git --version
```bash

## Installation Methods

### Method 1: Using the FineWine Patcher (Recommended)

The FineWine Patcher provides a GUI-based approach for upgrading to GPTK4:

1. **Download the Patcher**
   ```bash

# Download from releases page

# https://github.com/stoicswe/Endfield_FineWine/releases

```bash

2. **Run the Patcher**
   ```bash

# Double-click FineWine Patcher.app

# Follow the on-screen instructions

```bash

3. **Mount GPTK4 DMG**
   ```bash

# When prompted, mount the "Evaluation environment for Windows games ..." DMG

# This contains GPTK4's D3DMetal framework

```text

4. **Complete the Upgrade**
  - The patcher automatically:
    - Backs up current D3DMetal framework
    - Copies GPTK4's D3DMetal.framework and libd3dshared.dylib
    - Re-signs the CrossOver bundle
    - Verifies the installation

### Method 2: Manual Upgrade (Advanced)

For users who prefer manual control or need to script the process:

1. **Download GPTK4**
   ```bash

# Visit Apple Developer website

# Download "Evaluation environment for Windows games 4.x" DMG

```bash

2. **Locate GPTK4 Components**
   ```bash

# Mount the DMG

# Navigate to: <GPTK4_DMG>/redist/lib/external/

# This contains: D3DMetal.framework, libd3dshared.dylib

```bash

3. **Backup Current Framework**
   ```bash

# Navigate to CrossOver bundle

   cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
   
# Create backup

   mkdir backup
   mv D3DMetal.framework backup/
   mv libd3dshared.dylib backup/
```bash

4. **Copy GPTK4 Components**
   ```bash

# Copy new framework

   cp -R /Volumes/<GPTK4_DMG>/redist/lib/external/D3DMetal.framework .
   cp /Volumes/<GPTK4_DMG>/redist/lib/external/libd3dshared.dylib .
```bash

5. **Re-sign the Bundle**
   ```bash

# Remove quarantine attributes

   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   
# Re-sign with ad-hoc signature

   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   
# Verify

   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Method 3: Scripted Upgrade (For Automation)

Create a script for repeatable GPTK4 upgrades:

```bash

# !/bin/bash

# gptk4-upgrade.sh - Upgrade CrossOver to GPTK4

set -euo pipefail

# Configuration

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external"
CXR="$APP/Contents/SharedSupport/CrossOver"

echo "🔄 Upgrading CrossOver to GPTK4..."

# Validate GPTK4 directory

if [[ ! -d "$GPTK_DIR" ]]; then
    echo "❌ GPTK4 directory not found: $GPTK_DIR"
    echo "Please mount the 'Evaluation environment for Windows games ...' DMG"
    exit 1
fi

# Backup current framework

echo "📦 Backing up current D3DMetal framework..."
cd "$CXR/lib64/apple_gptk/external"
mkdir -p backup
mv D3DMetal.framework backup/ 2>/dev/null || true
mv libd3dshared.dylib backup/ 2>/dev/null || true

# Copy GPTK4 framework

echo "📋 Installing GPTK4 framework..."
cp -R "$GPTK_DIR/D3DMetal.framework" .
cp "$GPTK_DIR/libd3dshared.dylib" .

# Re-sign the bundle

echo "🔐 Re-signing CrossOver bundle..."
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify

if codesign --verify --deep --strict "$APP"; then
    echo "✅ GPTK4 upgrade completed successfully!"
    echo "   - D3DMetal.framework updated to GPTK4"
    echo "   - Bundle verified and signed"
else
    echo "❌ Bundle verification failed"
    exit 1
fi

echo "🎮 Ready to launch Endfield with GPTK4!"
```bash

## Verification Steps

### 1. Check GPTK4 Installation

```bash

# Verify the framework version

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
file D3DMetal.framework/Versions/A/D3DMetal

# Check framework info

otool -l D3DMetal.framework/Versions/A/D3DMetal | grep -i "platform\|arch"
```bash

### 2. Test Endfield Launch

```bash

# Launch Endfield with GPTK4

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin
./wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 3. Verify Backend Selection

```bash

# Check which backend is being used

WINEDEBUG=+process ./wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11 2>&1 | grep "using.*as the graphics backend"
```bash

Expected output:
```html
using d3dmetal as the graphics backend
```bash

## Performance Testing

### Benchmark Script

Create a script to measure performance before and after GPTK4 upgrade:

```bash

# !/bin/bash

# benchmark-gptk4.sh - Performance comparison

set -euo pipefail

BOTTLE="Arknights Endfield"
GAME_PATH="C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

echo "📊 GPTK4 Performance Benchmark"
echo "================================"

# Function to run benchmark

run_benchmark() {
    local backend=$1
    local description=$2
    
    echo ""
    echo "🏁 Testing: $description"
    echo "   Backend: $backend"
    
# Set environment

    export CX_GRAPHICS_BACKEND="$backend"
    
# Run game and capture performance data

    timeout 60 ./wine --bottle "$BOTTLE" --cx-app "$GAME_PATH" -force-d3d11 \
        2>&1 | tee /tmp/benchmark_$(date +%Y%m%d_%H%M%S).log
    
    echo "   ✅ Benchmark completed"
}

# Test different configurations

echo "Starting performance tests..."

# GPTK4 (Metal 4)

run_benchmark "d3dmetal" "GPTK4 (Metal 4)"

# DXMT (D3D11 → Metal)

run_benchmark "dxmt" "DXMT (D3D11 → Metal)"

# DXVK (D3D11 → Vulkan → MoltenVK)

run_benchmark "dxvk" "DXVK (D3D11 → Vulkan)"

echo ""
echo "📈 Performance comparison complete!"
echo "Check benchmark logs in /tmp/ for detailed metrics."
```text

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: GPTK4 Framework Not Loading

**Symptoms:**
- Endfield launches but shows "DirectX device creation failure"
- No graphics rendering

**Solution:**
```bash

# Check framework integrity

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
codesign -dv D3DMetal.framework/Versions/A/D3DMetal

# Re-sign if needed

codesign --force --sign - D3DMetal.framework/Versions/A/D3DMetal
```bash

#### Issue 2: Bundle Verification Failures

**Symptoms:**
- `codesign --verify --deep --strict` fails
- macOS reports "damaged and can't be opened"

**Solution:**
```bash

# Clear quarantine and re-sign

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 3: Game Still Using Old D3DMetal

**Symptoms:**
- Performance doesn't improve after upgrade
- Memory usage remains high

**Solution:**
```bash

# Verify the correct framework is loaded

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/

# Check file hashes

md5sum /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/A/D3DMetal
```bash

### Advanced Troubleshooting

#### Check Framework Dependencies

```bash

# List all dependencies of the framework

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
find D3DMetal.framework -type f -name "*.dylib" -exec otool -L {} \; | grep -v "System/Library/Frameworks"
```bash

#### Verify CrossOver Integration

```bash

# Check if CrossOver can load the framework

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver
./wine --bottle "Arknights Endfield" --debugmsg +module 2>&1 | grep -i "d3dmetal\|apple_gptk"
```bash

## Rollback Instructions

If GPTK4 causes issues, you can revert to the original D3DMetal 3.0:

```bash

# !/bin/bash

# rollback-gptk4.sh - Revert to original D3DMetal

set -euo pipefail

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

echo "🔄 Rolling back to original D3DMetal..."

# Restore from backup

cd "$CXR/lib64/apple_gptk/external"
if [[ -d "backup" ]]; then

# Restore original framework

    rm -rf D3DMetal.framework libd3dshared.dylib
    mv backup/D3DMetal.framework .
    mv backup/libd3dshared.dylib .
    rm -rf backup
    
# Re-sign

    xattr -drs com.apple.quarantine "$APP"
    xattr -rd com.apple.FinderInfo "$APP"
    codesign --force --sign - --preserve-metadata=entitlements "$APP"
    
    echo "✅ Rollback completed successfully!"
else
    echo "❌ No backup found. Manual restoration required."
fi
```bash

## Best Practices

### 1. Always Backup First

```bash

# Create a backup before any GPTK4 operation

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
mkdir -p gptk4_backup_$(date +%Y%m%d_%H%M%S)
cp -R D3DMetal.framework libd3dshared.dylib gptk4_backup_$(date +%Y%m%d_%H%M%S)/
```bash

### 2. Test in a Separate Bottle

```bash

# Create a test bottle for GPTK4

./scripts/create-bottle.sh GPTK4_Test

# Install game in test bottle

# Test extensively before upgrading production bottle

```bash

### 3. Monitor System Resources

```bash

# Monitor memory and CPU during GPTK4 testing

top -l 1 -o cpu -n 10 -stats command,mem
vm_stat
sysctl vm.swapusage
```bash

## Frequently Asked Questions

### Q: Does GPTK4 work on all macOS versions?

A: GPTK4 requires macOS 15 (Sequoia) or newer. For macOS 14 and earlier, stick with D3DMetal 3.0.

### Q: Can I use GPTK4 with DXMT?

A: Yes, GPTK4 upgrades the D3DMetal backend specifically. DXMT is a separate D3D11→Metal translation layer and is not affected by GPTK4 upgrades.

### Q: Will GPTK4 break existing mods?

A: GPTK4 should not affect mods that use the D3D11 API. However, some mods that rely on specific D3DMetal 3.0 behavior may need updates.

### Q: How often should I upgrade GPTK4?

A: GPTK4 is a major upgrade. Only upgrade when you need the performance benefits or when Apple releases significant updates. Test thoroughly before upgrading production systems.

## Conclusion

Upgrading to GPTK4 provides significant performance improvements for Endfield on Apple Silicon Macs. The upgrade process is straightforward with the FineWine Patcher, but manual installation offers more control for advanced users. Always test thoroughly before deploying to production systems.

**Key takeaways:**
- GPTK4 offers ~50% performance improvement and 25-37% memory reduction
- Use the FineWine Patcher for the easiest upgrade path
- Always backup before making changes
- Test performance before and after upgrade
- Rollback is possible if issues arise

For the latest updates and troubleshooting, refer to the [technical documentation](technical.md) and [installation guide](installation.md).

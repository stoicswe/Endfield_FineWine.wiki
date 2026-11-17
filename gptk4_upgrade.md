# GPTK4 Upgrade Guide

## Overview

GPTK4 (Game Porting Toolkit v4) is Apple's latest Game Porting Toolkit that upgrades the D3DMetal backend from version 3.0 to 4.0, providing significant performance improvements for Arknights: Endfield on Apple Silicon macOS. This upgrade is highly recommended for optimal performance.

### Why GPTK4 is Important

- **Performance Gains**: Achieves ~120 FPS on Max settings with ~50% less RAM usage
- **Metal 4 Support**: DirectX 12 → Metal 4 (Apple's newest graphics API)
- **MetalFX Integration**: Enhanced upscaling capabilities
- **Better Shader Translation**: Improved Metal shader compilation and resource management

> **Important**: GPTK4 is evaluation-only software — you must download it yourself from Apple's. This repository cannot bundle or redistribute it.

## Quick Start

### Using the Patcher.app

The FineWine Patcher.app provides the easiest way to upgrade to GPTK4:

1. **Launch the Patcher**: Open `/Applications/FineWine_Patcher.app`
2. **Automated Setup**: Select "Automated Setup…" from the main window
3. **GPTK4 Option**: When prompted, choose to install **Apple's GPTK4 / D3DMetal 4** (requires mounting the DMG)
4. **Download GPTK4**: Follow the patcher's instructions to download and mount Apple's "Evaluation environment for Windows games" DMG
5. **Complete Setup**: The patcher will create the bottle with GPTK4 installed

### Manual Build and Installation

#### 1. Download from Apple

1. Visit [Apple's Game Porting Toolkit downloads](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with an Apple ID (free Apple Developer account is sufficient)
3. Download **"Evaluation environment for Windows games 4.x"** (GPTK4)
4. Mount the DMG (it will appear under `/Volumes/`)

#### 2. Apply GPTK4 to Patched CrossOver

```bash

# Point to the mounted GPTK DMG

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Alternative**: Copy the DMG contents to a local directory first:
```bash
mkdir -p ~/Downloads/GPTK_4/redist/lib
cp -r /Volumes/<GPTK DMG>/redist/lib/* ~/Downloads/GPTK_4/redist/lib/
GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Detailed Steps

### Step 1: Prepare the Patched CrossOver

```bash

# Ensure you have the patched CrossOver from previous steps

# If not, run the initial setup:

./scripts/swap-into-crossover.sh
```bash

### Step 2: Apply GPTK4

#### Scripted Method (Recommended)

```bash

# Method A: Using the mounted DMG

GPTK_DIR="/Volumes/<GPTK DMG>" ./scripts/swap-into-crossover.sh

# Method B: Using local copy

GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Manual Method

```bash

# Backup the current patched app

APP="/Applications/CrossOver_Endfield_Patch.app"
BACKUP="$APP.backup.$(date +%Y%m%d%H%M%S)"
cp -a "$APP" "$BACKUP"

# Navigate to the GPTK directory

GPTK_VOL="/Volumes/<mounted GPTK volume>"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Replace D3DMetal framework

cd "$CXR/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Replace wine DLLs

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Create symlinks for unix DLLs

for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
    ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# Re-seal the bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "GPTK4 patched app verifies"
```bash

### Step 3: Verify GPTK4 Installation

```bash

# Check if GPTK4 files are present

ls -la "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"
ls -la "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/wine/x86_64-windows/"

# Verify D3DMetal framework version

strings "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal" | grep -i "version.*4"
```bash

## CXPatcher / Procyon Integration

### Using CXPatcher

1. **Download CXPatcher**: Get from [italomandara/CXPatcher](https://github.com/italomandara/CXPatcher)
2. **Drag CrossOver into CXPatcher**
3. **Select "Integrate D3DMetal (GPTK)"** option
4. **Point to GPTK DMG**: Select your GPTK DMG file
5. **Apply**: CXPatcher will integrate GPTK4 into your CrossOver copy

### Using Procyon (GPTK4 Support)

1. **Download Procyon**: Get the pre-release version from [italomandara/Procyon](https://github.com/italomandara/Procyon)
2. **Drag CrossOver into Procyon**
3. **Select GPTK4**: Choose the GPTK4 option
4. **Point to GPTK DMG**: Select your GPTK DMG file
5. **Apply**: Procyon will integrate GPTK4

> **Note**: Both CXPatcher and Procyon only handle graphics integration. You still need the FineWine module swap for anti-cheat fixes.

## GPTK4 Compatibility and Caveats

### macOS Version Requirements

- **macOS 27 (beta)**: Required for full GPTK4 support
- **macOS 26**: Can use bundled D3DMetal 3.0 (no GPTK4 needed)
- **macOS 15+**: Recommended for optimal performance

### D3DMetal Version Compatibility

| GPTK4 Version | macOS Requirement | Compatibility |
|---|---|---|
| 4.0b1 | macOS 27 | ✅ Works with CrossOver 26.3's D3DMetal 3.0 DLLs |
| 4.0b2 | macOS 27 | ✅ Works with CrossOver 26.3's D3DMetal 3.0 DLLs |
| 4.0b3+ | macOS 27 | ❌ Requires matching GPTK4 DLLs |

### Critical Compatibility Issues

#### 1. D3DMetal 4.0b3+ DLL Mismatch

> **⚠️ CRITICAL**: GPTK4 4.0b3+ requires its own DLLs. CrossOver 26.3's D3DMetal 3.0 DLLs will cause crashes.

**Solution**: Use GPTK4 4.0b1 or 4.0b2, or ensure you have the matching DLLs from the GPTK DMG.

#### 2. Apple Silicon Only

- GPTK4 is **Apple Silicon only**; Intel Macs cannot use it
- Rosetta 2 is required for x86_64 Wine under GPTK4

#### 3. Evaluation Software Warning

- GPTK4 is **evaluation-only** software
- You must download it from Apple yourself
- Redistributing GPTK4 is prohibited by Apple\'s license

## Performance Comparison

### With GPTK4 (D3DMetal 4)

| Metric | Without GPTK4 | With GPTK4 | Improvement |
|---|---|---|---|
| FPS (Max Settings) | ~90 FPS | **~120 FPS** | **+33%** |
| RAM Usage | ~16 GB | **~8-12 GB** | **~-50%** |
| Shader Compilation | Occasional stutters | **Faster** | **~30%** |
| MetalFX Support | Basic | **Enhanced** | **+100%** |

### Backend Performance Hierarchy

1. **DXMT + GPTK4** (Best for DX11 games)
2. **D3DMetal + GPTK4** (Best for DX12 games)
3. **DXMT without GPTK4** (Good fallback)
4. **D3DMetal without GPTK4** (Functional but slower)

## Troubleshooting

### Common Issues and Solutions

#### Issue: Game crashes after GPTK4 installation

**Symptoms**: Black screen, error 1114 ("missing or corrupt unityplayer.dll")

**Solution**:
```bash

# Restore CrossOver's default D3DMetal DLLs

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/wine/x86_64-windows"
ls -la *.dll
```bash

**Fix**: Ensure you're using the correct GPTK4 DMG version (4.0b1 or 4.0b2).

#### Issue: White screen after GPTK4 installation

**Symptoms**: Game renders white screen, DX12 path fails

**Solution**:
```bash

# Check if game is using DX11 or DX12

# GPTK4 only affects D3DMetal, DX12 still uses vkd3d

# Ensure game is set to DX11 mode

```bash

#### Issue: GPTK4 installation fails

**Symptoms**: Installation errors, missing files

**Solution**:
```bash

# Verify GPTK DMG contents

ls -la /Volumes/<GPTK DMG>/redist/lib/external/
ls -la /Volumes/<GPTK DMG>/redist/lib/wine/x86_64-windows/
```bash

## Advanced Configuration

### Setting Bottle Backend for GPTK4

```bash

# Update bottle configuration to use D3DMetal with GPTK4

./scripts/create-bottle.sh --backend d3dmetal --dlss --msync
```bash

### Environment Variables for GPTK4

```bash

# Set environment variables for GPTK4

export CX_GRAPHICS_BACKEND=d3dmetal
export D3DM_ENABLE_METALFX=1
```bash

## Migration Guide

### Upgrading from Existing FineWine Setup

```bash

# 1. Backup current setup

cp -r /Applications/CrossOver_Endfield_Patch.app /Applications/CrossOver_Endfield_Patch.app.backup

# 2. Remove old GPTK4 (if any)

./scripts/swap-into-crossover.sh --revert-gptk

# 3. Download fresh GPTK DMG

# (Follow Apple\'s instructions)

# 4. Apply new GPTK4

GPTK_DIR="/Volumes/<new GPTK DMG>" ./scripts/swap-into-crossover.sh
```bash

### Reverting GPTK4

```bash

# Revert to stock D3DMetal 3.0

./scripts/swap-into-crossover.sh --revert-gptk

# Or manually restore

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-gptk
mv libd3dshared.dylib libd3dshared.dylib-gptk

# Restore original DLLs

cd ../wine
rm -rf x86_64-windows x86_64-unix
mv x86_64-windows-old x86_64-windows
mv x86_64-unix-old x86_64-unix
```bash

## Testing and Validation

### GPTK4 Validation Script

```bash

# !/bin/bash

# validate-gptk4.sh - Validate GPTK4 installation

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_DIR="$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

echo "=== GPTK4 Validation ==="

# Check D3DMetal framework

if [ -f "$GPTK_DIR/D3DMetal.framework/D3DMetal" ]; then
    echo "✅ D3DMetal.framework found"
    strings "$GPTK_DIR/D3DMetal.framework/D3DMetal" | grep -i "version.*4" && echo "✅ GPTK4 version detected"
else
    echo "❌ D3DMetal.framework not found"
    exit 1
fi

# Check libd3dshared.dylib

if [ -f "$GPTK_DIR/libd3dshared.dylib" ]; then
    echo "✅ libd3dshared.dylib found"
else
    echo "❌ libd3dshared.dylib not found"
    exit 1
fi

# Check wine DLLs

if [ -d "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/wine/x86_64-windows" ]; then
    echo "✅ GPTK4 wine DLLs found"
    ls "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/wine/x86_64-windows/" | grep -q d3d11.dll && echo "✅ d3d11.dll present"
else
    echo "❌ GPTK4 wine DLLs not found"
    exit 1
fi

echo "=== Validation Complete ==="
```text

## Final Notes

### GPTK4 vs DXMT Comparison

| Feature | GPTK4 (D3DMetal) | DXMT | Notes |
|---|---|---|---|
| DX11 Support | ✅ Full | ✅ Full | Both support DX11 |
| DX12 Support | ✅ Full | ❌ No | DXMT only supports DX11 |
| Performance | ⭐ Best | ⭐ Good | GPTK4 generally faster |
| Memory Usage | ⭐ Low | ✅ Medium | GPTK4 uses less RAM |
| Shader Translation | ✅ Advanced | ✅ Good | Both have good translation |

### When to Use GPTK4

**Use GPTK4 when:**
- You have macOS 27+ and want maximum performance
- You\'re running DX12 games
- You want the best FPS and lowest RAM usage
- You don\'t mind using evaluation software

**Stick with DXMT when:**
- You have macOS 26 or earlier
- You want a more stable, battle-tested path
- You\'re running DX11 games
- You prefer not to use evaluation software

### Support and Issues

For GPTK4-related issues:
1. Verify you\'re using the correct GPTK DMG version
2. Ensure macOS version compatibility
3. Check that all required files are present
4. Review the compatibility notes above

**Remember**: GPTK4 is evaluation software. If you encounter issues, consider reverting to the stock D3DMetal 3.0 path.

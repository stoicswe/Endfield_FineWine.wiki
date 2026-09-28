# GPTK4 Upgrade Guide

## Overview

This guide covers upgrading **Apple Game Porting Toolkit 4 (GPTK4)** for Endfield on Apple Silicon Macs. GPTK4 provides **D3DMetal 4.0**, which offers improved graphics performance, better DirectX 12 support, and enhanced features like **MetalFX DLSS** upscaling compared to the bundled **D3DMetal 3.0** in CrossOver 26.3.

> **Note:** GPTK4 is evaluation-only software from Apple. You must download it yourself and cannot redistribute it. This guide assumes you have a licensed copy of CrossOver 26.3+ and Endfield installed.

## When to Upgrade

- You want **better graphics performance** and **Metal 4 features** (DX12 → Metal 4 translation)
- You need **MetalFX DLSS** for better image quality at lower resolutions
- Your macOS version supports GPTK4 (macOS 27+ recommended)
- You are comfortable with manual software integration

## Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series) — Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |
| **GPTK4** | Downloaded from Apple's developer site (evaluation copy) |

## Upgrade Methods

### Method 1: Scripted Upgrade (Recommended)

The `swap-into-crossover.sh` script automates the GPTK4 upgrade process:

```bash

# 1. Download GPTK4 from Apple

# Mount the DMG and copy the redistributable libraries

GPTK_DIR="/Volumes/<GPTK_DMG_Name>/redist/lib/external"

# Or copy to ~/Downloads/GPTK_4/redist/lib/external

cp -r "$GPTK_DIR" ~/Downloads/GPTK_4/

# 2. Run the upgrade script

GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**What the script does:**
- Creates a fresh copy of your CrossOver installation
- Replaces the bundled D3DMetal 3.0 with GPTK4's D3DMetal 4.0
- Applies your anti-cheat patches to the upgraded build
- Re-signs the bundle with an ad-hoc signature
- Verifies the bundle before deployment

### Method 2: Manual Upgrade

For advanced users who want more control:

```bash

# 1. Backup your current CrossOver installation

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn "$APP" "$APP.backup"

# 2. Extract GPTK4

GPTK_VOL="/Volumes/<GPTK_DMG_Name>"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 3. Clean up and re-sign

cd -
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Verification Steps

### 1. Check D3DMetal Version

After upgrade, verify you're using GPTK4:

```bash

# Launch any Windows application through CrossOver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --version

# Check the graphics backend

"$CXR/bin/wine" --debugmsg +process --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

You should see logs indicating:
```bash
set_graphics_backend using d3dmetal as the graphics backend
```bash

### 2. Verify Metal Version

```bash

# Check Metal version in system logs

log stream --predicate 'process CONTAINS "Endfield.exe"' --info | grep -i "metal"
```bash

### 3. Test Graphics Features

Launch Endfield and check for:
- **MetalFX DLSS** (NVIDIA adapter spoofing)
- **Metal 4 features** (if supported by your Mac)
- **Improved performance** at same settings

## Performance Improvements

### Expected Gains

| Metric | D3DMetal 3.0 | GPTK4 (D3DMetal 4.0) | Notes |
|---|---|---|---|
| DX12 Support | Limited | Full Metal 4 translation | Better shader compilation |
| MetalFX DLSS | Not available | Available (NVIDIA adapter) | Upscaling for better quality |
| GPU Utilization | 55-65% | 60-75% | Depends on game settings |
| Memory Usage | 5-6 GB | 5-6 GB | Similar VRAM usage |

### Real-World Performance (M4 Pro, 24 GB)

| Setting | D3DMetal 3.0 | GPTK4 | Improvement |
|---|---|---|---|
| Medium, 100% scale | ~60 FPS | ~70 FPS | +17% |
| High, 80% scale | ~45 FPS | ~55 FPS | +22% |
| Very Low, 70% scale | ~80 FPS | ~90 FPS | +12% |

## Troubleshooting

### Common Issues

#### 1. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** The bundle's signature is broken after manual edits.

**Solution:**
```bash

# Re-seal the bundle

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
```bash

#### 2. Game launches but no graphics

**Cause:** GPTK4 libraries not properly integrated.

**Solution:**
```bash

# Verify GPTK4 libraries exist

ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"

# Should contain: D3DMetal.framework, libd3dshared.dylib

```bash

#### 3. NVIDIA adapter spoofing issues

**Cause:** MetalFX DLSS requires NVIDIA adapter detection.

**Solution:**
```bash

# Check adapter spoofing

"$CXR/bin/wine" --debugmsg +process --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Look for "NVIDIA" in logs

```bash

### Advanced Troubleshooting

#### Check Library Dependencies

```bash

# Verify D3DMetal.framework dependencies

otool -L "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal"
```bash

#### Clear Cache

```bash

# Clear CrossOver cache

rm -rf ~/Library/Caches/com.codeweavers.CrossOver
```bash

## Best Practices

### 1. Always Backup

Before any upgrade:
```bash

# Create a backup of your current installation

cp -r "/Applications/CrossOver_Endfield_Patch.app" "/Applications/CrossOver_Endfield_Patch.app.backup.$(date +%Y%m%d)"
```bash

### 2. Use Scripts When Possible

The scripted upgrade (`swap-into-crossover.sh`) is more reliable than manual editing. It handles:
- Proper code-signing
- Library validation
- Bundle integrity checks

### 3. Verify After Each Step

After each major step, verify the bundle is still functional:
```bash

# Quick test launch

open "/Applications/CrossOver_Endfield_Patch.app"
```bash

### 4. Keep GPTK4 DMG Accessible

Store the GPTK4 DMG in a known location for future upgrades or rebuilds.

## Related Documentation

- **[Installation Guide](installation.md)** - Complete setup process
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** - Memory-constrained system optimization

## Frequently Asked Questions

### Q: Can I upgrade to GPTK4 on macOS 26?

**A:** Yes, but GPTK4 is designed for macOS 27+. On macOS 26, you get D3DMetal 4.0b1, which should work but may have compatibility issues.

### Q: Will GPTK4 break my existing bottle?

**A:** No. GPTK4 only affects the graphics backend. Your bottle settings and game installation remain unchanged.

### Q: Do I need to reinstall Endfield after upgrading?

**A:** No. GPTK4 only changes the graphics libraries. Your existing bottle and game installation remain intact.

### Q: Can I downgrade back to D3DMetal 3.0?

**A:** Yes. Use `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` to rebuild with the original D3DMetal 3.0.

## Conclusion

Upgrading to GPTK4 provides significant graphics improvements for Endfield on Apple Silicon Macs. While the upgrade process requires some technical knowledge, the scripted method makes it accessible to most users. The improved performance and Metal 4 features make it well worth the effort for serious gamers.

For the best experience, combine GPTK4 with DirectX 11 mode and appropriate graphics settings based on your Mac's capabilities.

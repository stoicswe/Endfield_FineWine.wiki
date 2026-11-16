# GPTK4 Upgrade Guide — Endfield_FineWine User Guide

## Overview

This guide covers upgrading your Endfield FineWine setup to **GPTK4 (Game Porting Toolkit v4)** for enhanced graphics performance and Metal 4 support. GPTK4 provides significant performance improvements, including up to 120 FPS on Max settings and ~50% RAM reduction compared to D3DMetal 3.0.

> **⚠️ Important:** GPTK4 is evaluation-only software from Apple. You must download it yourself and mount the DMG. This project does not redistribute GPTK4.

---

## Quick Start (Automated Setup)

### Prerequisites

- Patched CrossOver app (`CrossOver_Endfield_Patch.app`)
- Apple "Evaluation environment for Windows games" DMG (download from Apple Developer)
- Existing Endfield FineWine installation

### Automated Upgrade via FineWine Patcher

1. **Open FineWine Patcher.app**
  - Launch the patched CrossOver app from `/Applications/CrossOver_Endfield_Patch.app`

2. **Run Automated Setup**
  - Click **Automated Setup…** in the main window
  - Select your patched CrossOver copy when prompted

3. **GPTK4 Installation Step**
  - When prompted, mount the GPTK DMG and select it
  - The patcher will automatically integrate GPTK4 into your patched CrossOver

4. **Verify Installation**
  - Launch the game through the Gryphline launcher
  - Check that you're using D3DMetal with MetalFX enabled

---

## Manual GPTK4 Upgrade

### Step 1: Prepare Your Environment

```bash

# Mount Apple's GPTK DMG

hdiutil mount /path/to/Evaluation_environment_for_Windows_games_4.x.dmg

# Identify mount point

ls /Volumes/
```bash

### Step 2: Apply GPTK4 to Patched CrossOver

```bash

# Navigate to your patched CrossOver app

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<mounted GPTK volume>"

# Backup current D3DMetal framework

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old

# Copy new GPTK4 framework

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Copy D3DMetal DLLs

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Link D3DMetal DLLs

for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# Re-seal the bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "GPTK4 upgrade successful"
```bash

### Step 3: Update Bottle Configuration

```bash

# Update your bottle to use D3DMetal

# Open cxbottle.conf in your bottle directory

# Set these values:

# "CX_GRAPHICS_BACKEND" = "d3dmetal"

# "CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"

# "D3DM_ENABLE_METALFX" = "1"

```text

---

## GPTK4 Benefits and Performance

### Performance Improvements

| Metric | D3DMetal 3.0 | GPTK4 (D3DMetal 4) | Improvement |
|---|---|---|---|
| **Max Settings FPS** | ~60 FPS | **~120 FPS** | **+100%** |
| **RAM Usage** | ~16 GB | **~8-12 GB** | **~50% reduction** |
| **Shader Compilation** | Occasional stutter | Smoother compilation | **Better** |
| **MetalFX Support** | Basic | Full MetalFX + DLSS | **Enhanced** |

### Graphics Features

GPTK4 enables:
- **Metal 4** - Latest Apple graphics API
- **MetalFX Temporal** - Frame generation upscaling
- **DLSS through MetalFX** - NVIDIA-style upscaling on Apple Silicon
- **HDR Support** - Better color and contrast
- **Enhanced Shaders** - More complex visual effects

---

## Troubleshooting Common Issues

### Issue 1: GPTK4 Not Detected

```bash

# Check if GPTK4 framework is present

ls "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework"
```bash

**Solution:** Ensure you mounted the correct DMG and the patcher had write access.

### Issue 2: Game Won't Launch After Upgrade

```bash

# Check for conflicts

codesign --verify --deep --strict "$APP"
```bash

**Solution:** If verification fails, restore from backup:
```bash

# Restore old D3DMetal

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
rm D3DMetal.framework
mv D3DMetal.framework-old D3DMetal.framework
rm libd3dshared.dylib
mv libd3dshared.dylib-old libd3dshared.dylib
```bash

### Issue 3: Graphics Settings Not Updated

**Solution:** Restart the bottle and ensure:
```bash

# Verify bottle settings

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

---

## Advanced Configuration

### Enabling DLSS with GPTK4

```bash

# Set up DLSS in your bottle

wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f

# Ensure DLSS is enabled in bottle

# In cxbottle.conf, set:

# "D3DM_ENABLE_METALFX" = "1"

# "DXMT_ENABLE_NVEXT" = "1"

```text

### Performance Optimization Tips

1. **Enable MSync:** Improves graphics synchronization
2. **Use TAAU:** Alternative to DLSS on older DXMT builds
3. **Monitor GPU:** Use Metal Performance HUD for optimization

---

## Verification Checklist

After GPTK4 upgrade, verify:

- [ ] D3DMetal framework is version 4.x
- [ ] `libd3dshared.dylib` is linked correctly
- [ ] Bottle uses D3DMetal backend
- [ ] MetalFX/DLSS is enabled
- [ ] Game launches and renders correctly
- [ ] Performance metrics show improvement

---

## Frequently Asked Questions

### Q: Is GPTK4 required for Endfield to work?

**A:** No. GPTK4 is optional but highly recommended. Endfield works with D3DMetal 3.0, but GPTK4 provides significant performance improvements.

### Q: Can I downgrade from GPTK4 back to D3DMetal 3.0?

**A:** Yes. Simply restore the backup files created during the upgrade process, or follow the manual downgrade steps above.

### Q: What macOS versions support GPTK4?

**A:** GPTK4 requires macOS 27 (beta) for full functionality. On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version.

### Q: Will GPTK4 work with my existing bottle?

**A:** Yes, GPTK4 upgrades the CrossOver app itself, not individual bottles. All existing bottles will automatically benefit from the upgraded D3DMetal.

---

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep dive into GPTK4 integration

---

## Support

If you encounter issues during GPTK4 upgrade:

1. Verify you've mounted the correct DMG
2. Check that all verification steps pass
3. Review the upgrade logs for specific error messages
4. Refer to the troubleshooting guide for common issues

**Note:** GPTK4 is evaluation software from Apple. Always use the official DMG from Apple's developer website.

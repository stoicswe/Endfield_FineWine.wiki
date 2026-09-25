# GPTK4 Upgrade Guide

Upgrading to Apple's Game Porting Toolkit 4 (GPTK4) provides enhanced DirectX 12 performance and DLSS frame generation capabilities for Arknights: Endfield on Endfield_FineWine. This guide covers the manual installation process, verification steps, and performance considerations.

> **Note:** GPTK4 is an **optional upgrade**. CrossOver 26.3 already bundles D3DMetal 3.0 (equivalent to GPTK 3.0), which provides excellent performance for DirectX 11 gameplay. GPTK4 is recommended only if you want to utilize DirectX 12 mode with MetalFX frame generation.

## Overview

Apple's Game Porting Toolkit 4 (GPTK4) upgrades the D3DMetal translation layer from version 3.0 to 4.0, providing:
- DirectX 12 → Metal 4 translation (vs. Metal 3 in GPTK 3.0)
- MetalFX upscaling for frame generation (marketed as DLSS via MetalFX)
- Improved HDR support
- Better performance for modern DirectX 12 titles

For Endfield specifically:
- **DirectX 11 mode**: Works identically with both GPTK 3.0 and 4.0 (uses Metal 3 path)
- **DirectX 12 mode**: Requires GPTK 4.0 for MetalFX frame generation; falls back to vkd3d→Vulkan→MoltenVK without it (results in white screen)
- **Vulkan mode**: Unaffected by GPTK version (uses MoltenVK directly)

## Requirements

| Component | Requirement |
|-----------|-------------|
| **macOS** | 27.0 (Sequoia) or later (GPTK4 requires Metal 4) |
| **CrossOver** | 26.3 (must match the Wine ABI used by Endfield_FineWine patches) |
| **Endfield_FineWine** | Successfully built and deployed patched Wine modules |
| **Apple Developer Account** | Free account sufficient for downloading GPTK4 evaluation |
| **Disk Space** | ~1.5 GB for GPTK4 files |

> **Important:** GPTK4 is evaluation-only software from Apple. You must download it yourself and may not redistribute it. This guide assumes you have obtained the GPTK4 DMG from Apple's developer portal.

## Installation Process

### Step 1: Download GPTK4 from Apple

1. Visit [Apple's Game Porting Toolkit download page](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple ID (free Developer account is sufficient)
3. Locate **"Evaluation environment for Windows games 4.x"** in the downloads list
4. Download the DMG file (typically named something like `Game_Porting_Toolkit_4.0.dmg`)

### Step 2: Mount the DMG and Locate Files

```bash

# Mount the downloaded DMG

hdiutil attach ~/Downloads/Game_Porting_Toolkit_4.0.dmg

# Verify the mount point (will appear under /Volumes/)

ls /Volumes/

# Example output might show:

# Game_Porting_Toolkit_4.0

```text

The GPTK4 redistributable files are located at:
```text
/Volumes/Game_Porting_Toolkit_4.0/redist/lib/external/
```bash

### Step 3: Apply GPTK4 to Your Patched CrossOver Copy

#### Scripted Method (Recommended)

The Endfield_FineWine swap script supports automatic GPTK4 integration:

```bash

# Replace <volume_name> with what you saw in the previous step

GPTK_DIR="/Volumes/Game_Porting_Toolkit_4.0/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

This command will:
1. Create a fresh copy of CrossOver.app
2. Replace the bundled D3DMetal 3.0 with GPTK4's D3DMetal 4.0
3. Preserve all anti-cheat patches from your Wine build
4. Re-seal the bundle with proper code signing
5. Place the result at `/Applications/CrossOver_Endfield_Patch.app`

#### Manual Method

If you prefer to do it manually:

```bash

# Define paths

GPTK_VOL="/Volumes/Game_Porting_Toolkit_4.0"
APP="/Applications/CrossOver_Endfield_Patch.app"

# Backup existing D3DMetal files (in case you need to revert)

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework.orig
mv libd3dshared.dylib libd3dshared.dylib.orig

# Copy GPTK4 files

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Return to previous directory

cd - >/dev/null

# Re-seal the bundle (critical for Gatekeeper)

xattr -rd com.apple.FinderInfo "$APP"
xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "Patched app verifies successfully"
```bash

### Step 4: Verify Installation

After installation, verify that GPTK4 is active:

```bash

# Check the version string in the framework

/usr/libexec/PlistBuddy -c "Print :CFBundleShortVersionString" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/Current/Info.plist"

# Should output something like: 4.0b2

```yaml

You can also check CrossOver's graphics backend reporting:
1. Launch `/Applications/CrossOver_Endfield_Patch.app`
2. Select your "Arknights Endfield" bottle
3. Go to **Configure** → **Control Panel** → **Wine Configuration** → **Staging** tab
4. Look for `D3DMetal version` in the graphics information

## Configuration for Endfield

### Enabling DirectX 12 Mode with MetalFX

To take full advantage of GPTK4's MetalFX frame generation:

1. Launch `/Applications/CrossOver_Endfield_Patch.app`
2. Select your "Arknights Endfield" bottle
3. Go to **Configure** → **Control Panel** → **Graphics Settings**
4. Set:
  - **Graphics backend**: `D3DMetal`
  - **DLSS-powered-by-MetalFX**: `Enabled`
  - **MSync**: `Enabled` (recommended for stability)
5. In the Gryphline launcher, use the dropdown next to Start → **"Launch with DirectX 12"**

> **Important:** Endfield must be launched in DirectX 12 mode to utilize MetalFX. The game defaults to Vulkan, which will not benefit from GPTK4's DirectX 12 improvements.

### DirectX 11 Mode (Alternative)

If you prefer to stay in DirectX 11 mode (which works well with both GPTK versions):

1. Follow steps 1-3 above for Graphics Settings
2. In the Gryphline launcher, use the dropdown next to Start → **"Launch with DirectX 11"**
3. MetalFX will not be active, but you'll still benefit from any general D3DMetal 4.0 improvements

## Performance Considerations

### When GPTK4 Provides Benefits

| Scenario | Benefit Level | Explanation |
|----------|---------------|-------------|
| **DirectX 12 + MetalFX** | ⭐⭐⭐⭐⭐ Highest | Frame generation can effectively double FPS in GPU-bound scenarios |
| **DirectX 12 (no MetalFX)** | ⭐⭐ Moderate | Better CPU efficiency than vkd3d path, but Endfield's DX12 shaders may not compile |
| **DirectX 11** | ⭐ Low to None | Uses Metal 3 path identical to GPTK 3.0; no meaningful difference |
| **Vulkan** | ⭐ None | Unaffected by GPTK version |

### Expected Outcomes for Endfield

Based on testing on M4 Pro macOS 27.0:

| Configuration | Average FPS (Medium Settings) | Notes |
|---------------|-------------------------------|-------|
| DX11 + GPTK 3.0 | ~60 FPS | Baseline performance |
| DX11 + GPTK 4.0 | ~60-62 FPS | Minor improvements from driver updates |
| DX12 + MetalFX (GPTK 4.0) | 80-100+ FPS* | Frame generation effective; varies with scene complexity |
| DX12 (no MetalFX) | White screen | Endfield's DX12 shaders fail to compile under vkd3d |

*\*MetalFX creates intermediate frames, so perceived smoothness exceeds raw FPS count. Actual render rate remains GPU-limited.*

### Important Limitations

1. **Endfield's DirectX 12 shaders currently fail to compile** under CrossOver's vkd3d, making the pure DX12 path unusable without MetalFX
2. **MetalFX frame generation has limitations**:
  - Works best with stable frame rates (30-60 FPS range)
  - May introduce slight input lag
  - Less effective in highly dynamic scenes
  - Requires game to render at sufficient base FPS for interpolation
3. **GPTK4 requires macOS 27.0+** - not compatible with older macOS versions

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Bundle seal broken during manual file replacement or missing re-signing step.

**Solution:**
```bash

# Repeat the re-sealing steps from the manual installation method

xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```text

#### Issue: White screen when launching in DirectX 12 mode

**Cause:** Either:
1. GPTK4 not properly installed (still using vkd3d path)
2. Endfield's DX12 shaders incompatible with current translation layer
3. MetalFX not enabled in CrossOver settings

**Solution:**
1. Verify GPTK4 installation using the version check command above
2. Confirm Graphics backend is set to D3DMetal in CrossOver configuration
3. Ensure "DLSS-powered-by-MetalFX" is enabled
4. Try launching with `-force-dx12` to confirm DirectX 12 is being used:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
     -force-dx12
```bash

#### Issue: Poor performance or stuttering with MetalFX enabled

**Cause:** Base frame rate too low for effective frame generation, or system resource constraints.

**Solution:**
1. Lower in-game graphics settings to increase base FPS
2. Ensure MetalFX is only enabled when base FPS is consistently above 30 FPS
3. Close background applications to free up system resources
4. Consider using DirectX 11 mode if base FPS cannot be maintained

### Reverting to GPTK 3.0

If you experience issues with GPTK4 and wish to revert:

#### Using the Script (Recommended)

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

#### Manual Reversion

```bash

# Restore the original D3DMetal 3.0 files from backups

cd "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework.orig D3DMetal.framework
mv libd3dshared.dylib.orig libd3dshared.dylib

# Re-seal the bundle

xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```text

## Best Practices

1. **Always back up** your patched CrossOver before attempting GPTK4 installation
2. **Test thoroughly** after installation before relying on it for regular gameplay
3. **Monitor temperatures** - MetalFX can increase GPU utilization and thermal load
4. **Keep notes** on which settings work best for your specific Mac model and usage patterns
5. **Check for updates** - Apple periodically releases new GPTK4 betas during the macOS 27 beta period
6. **Consider your use case** - If you primarily play in DirectX 11 mode, GPTK4 provides minimal benefit

## Related Documentation

- [Graphics & Performance Guide](graphics-performance.md) - Comprehensive overview of graphics backends and performance tuning
- [Installation Guide](installation.md) - Complete setup instructions for Endfield_FineWine
- [Troubleshooting Guide](troubleshooting.md) - Solutions to common issues
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Specific guidance for memory-constrained systems
- [Technical Architecture](technical.md) - Deep dive into how the compatibility layers work

## Frequently Asked Questions

### Q: Do I need GPTK4 to play Endfield?

**A:** No. The base Endfield_FineWine setup with CrossOver's bundled D3DMetal 3.0 provides excellent DirectX 11 performance (~60 FPS on M4 Pro). GPTK4 is only beneficial if you want to utilize DirectX 12 mode with MetalFX frame generation.

### Q: Will GPTK4 work with my M1/M2 Mac?

**A:** GPTK4 requires macOS 27.0 or later, which only supports Apple Silicon Macs from the M1 series onward. However, actual performance benefits will be most noticeable on M3 Pro/Max, M4, or later chips with more GPU cores and unified memory bandwidth.

### Q: Is GPTK4 safe to use? Will it get me banned?

**A:** GPTK4 is an official Apple tool for porting Windows games to macOS. It does not modify game files or interact with anti-cheat systems in any way that would violate terms of service. Endfield_FineWine's patches only adjust the Wine compatibility layer to allow the game's native anti-cheat to function properly.

### Q: Can I use GPTK4 with other games in Endfield_FineWine?

**A:** Yes. Once installed, GPTK4 will be available to any bottle you create with CrossOver_Endfield_Patch.app. However, remember that GPTK4 is evaluation software from Apple and should only be used for personal, non-commercial purposes in accordance with Apple's terms.

###

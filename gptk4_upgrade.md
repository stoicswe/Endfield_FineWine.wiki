# GPTK4 Upgrade Guide

Upgrade your Endfield_FineWine setup to use Apple's Game Porting Toolkit 4 (GPTK4) for enhanced graphics performance, including DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support.

> **Note:** GPTK4 is an **optional upgrade**. CrossOver 26.2 already bundles D3DMetal 3.0 (equivalent to GPTK 3.0), which provides excellent performance for Endfield in DirectX 11 mode. GPTK4 is recommended for users seeking the absolute best performance on macOS 27+ systems.

## What is GPTK4?

Apple's Game Porting Toolkit 4 (GPTK4) is the latest version of Apple's graphics translation technology that enables:
- **DirectX 12 → Metal 4** translation (vs. Metal 3 in GPTK 3.0)
- **MetalFX** upscaling and frame generation
- **HDR** support
- Improved CPU efficiency for modern DirectX 12 titles

While Endfield primarily benefits from running in DirectX 11 mode (via DXMT or D3DMetal), GPTK4 provides the foundation for potential future DirectX 12 optimizations and offers MetalFX capabilities that can enhance image quality.

## Requirements

| Component | Requirement |
|-----------|-------------|
| **macOS** | 27.0 (Sequoia) or newer (GPTK4 requires Metal 4) |
| **CrossOver** | 26.2 (the version this project is built against) |
| **Endfield_FineWine** | Successfully installed and working (follow [installation.md](installation.md) first) |
| **Apple Developer Account** | Free account sufficient for downloading GPTK4 evaluation |
| **Disk Space** | ~2 GB for GPTK4 DMG file |

> **Important:** GPTK4 is evaluation-only software from Apple. You must download it yourself and agree to Apple's terms. This project cannot redistribute GPTK4.

## Upgrade Process Overview

Upgrading to GPTK4 involves:
1. Downloading GPTK4 from Apple's developer portal
2. Applying the GPTK4 D3DMetal libraries to your patched CrossOver copy
3. Re-sealing the application bundle to maintain code signing integrity
4. Configuring Endfield to use the D3DMetal backend

The upgrade preserves all anti-cheat patches while enhancing the graphics subsystem.

## Step-by-Step Upgrade Instructions

### Method 1: Scripted Upgrade (Recommended)

This method uses the provided swap script to automate the upgrade process.

#### Step 1: Download GPTK4 from Apple

1. Visit [Apple's Game Porting Toolkit download page](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple ID (free Developer account works)
3. Download **"Evaluation environment for Windows games 4.x"** (the DMG file)
4. Mount the DMG by double-clicking it

#### Step 2: Identify the GPTK4 Volume

After mounting, identify the volume name:
```bash
ls /Volumes/
```bash
Look for a volume named something like "Game Porting Toolkit 4.0b2" or similar.

#### Step 3: Run the Upgrade Script

Execute the swap script with the GPTK4 directory path:
```bash
GPTK_DIR="/Volumes/Game Porting Toolkit 4.0b2/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script will:
1. Create a fresh copy of CrossOver_Endfield_Patch.app
2. Replace the D3DMetal.framework and libd3dshared.dylib with GPTK4 versions
3. Preserve your existing anti-cheat patches
4. Re-seal the bundle with proper code signing
5. Verify the bundle integrity

#### Step 4: Launch the Game

Start the game as usual:
```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash
Then launch Endfield through the Gryphline launcher with **"Launch with DirectX 11"** selected.

### Method 2: Manual Upgrade

For users who prefer manual control or need to troubleshoot.

#### Step 1: Download and Mount GPTK4

Follow Steps 1-2 from the scripted method above.

#### Step 2: Prepare Your Patched CrossOver

```bash

# Define paths

GPTK_VOL="/Volumes/Game Porting Toolkit 4.0b2"  # Update with your volume name
APP="/Applications/CrossOver_Endfield_Patch.app"

# Navigate to the D3DMetal libraries directory

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
```bash

#### Step 3: Backup Existing Libraries

```bash

# Create backups of the current D3DMetal libraries

mv D3DMetal.framework D3DMetal.framework.orig
mv libd3dshared.dylib libd3dshared.dylib.orig
```bash

#### Step 4: Copy GPTK4 Libraries

```bash

# Copy the GPTK4 libraries into place

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
```bash

#### Step 5: Re-seal the Bundle

```bash

# Return to previous directory

cd - >/dev/null

# Remove quarantine attributes and Finder info

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-sign the bundle while preserving entitlements

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the bundle

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 6: Launch the Game

Start the game as usual:
```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash
Then launch Endfield through the Gryphline launcher with **"Launch with DirectX 11"** selected.

## Verifying Your GPTK4 Upgrade

After upgrading, verify that GPTK4 is active:

### Method 1: Check CrossOver Logs

1. Enable debug logging: `DEBUG=light ./scripts/launch-endfield.sh`
2. Look for these lines in the log:
```yaml
   set_graphics_backend using d3dmetal as the graphics backend
   Using D3DMetal version 4.x
```yaml

### Method 2: Check Bottle Configuration

1. Open CrossOver_Endfield_Patch.app
2. Select your "Arknights Endfield" bottle
3. Go to **Bottle → Edit Bottle → Advanced Settings → Graphics**
4. Verify the backend is set to **D3DMetal**
5. Check that **DLSS-powered-by-MetalFX** is available as an option

### Method 3: In-Game Verification

While running Endfield in DirectX 11 mode:
1. Open the in-game settings
2. Graphics settings should show improved performance or quality options
3. If using DLSS, you should see MetalFX options available

## Performance Considerations

### When GPTK4 Provides Benefits

| Scenario | Benefit |
|----------|---------|
| **DirectX 12 gameplay** | Significantly improved performance via Metal 4 translation (not currently used by Endfield) |
| **MetalFX Upscaling** | Higher effective resolution with lower performance cost |
| **MetalFX Frame Generation** | Increased perceived frame rate (requires game support) |
| **HDR Support** | Enhanced color and contrast on compatible displays |
| **Reduced CPU Overhead** | More efficient translation pipeline |

### Current Endfield Limitations

Endfield primarily benefits from:
- Running in **DirectX 11 mode** (required for proper rendering)
- Using **D3DMetal backend** (provides Metal 3 translation)
- **DLSS via MetalFX** (available with GPTK4 when forcing DirectX 12)

Since Endfield defaults to Vulkan/DirectX 12 and requires DirectX 11 for proper rendering under CrossOver 26.2, the immediate benefits of GPTK4 for Endfield are:
1. Access to MetalFX upscaling when forcing DirectX 12 (not recommended for Endfield)
2. Future-proofing for potential DirectX 12 optimizations
3. HDR support on compatible displays

### Recommended Configuration for Endfield

For optimal Endfield performance with GPTK4:
1. **Graphics Backend**: D3DMetal
2. **In-Game Renderer**: DirectX 11 (required)
3. **DLSS**: Disabled (MetalFX DLSS requires DirectX 12)
4. **HDR**: Enable if you have an HDR-capable display
5. **Resolution**: Native or scaled as preferred

> **Note:** Forcing DirectX 12 in Endfield will result in a white screen under CrossOver 26.2 due to DXIL shader compilation issues. Stick with DirectX 11 for gameplay.

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Bundle seal broken during upgrade process

**Solution:**
1. Delete the damaged app: `rm -rf "/Applications/CrossOver_Endfield_Patch.app"`
2. Re-run the upgrade script carefully
3. Ensure you don't launch the app before verification completes

#### Issue: White/blank screen after upgrade

**Cause:** Game still attempting to use Vulkan/DirectX 12

**Solution:**
1. Launch via Gryphline launcher
2. Select **"Launch with DirectX 11"** from the dropdown
3. Verify in-game settings show DirectX 11 as renderer
4. If using launch-endfield.sh, ensure `-force-d3d11` is being passed

#### Issue: Poor performance or stuttering

**Cause:** System not meeting GPTK4 requirements or conflicting settings

**Solution:**
1. Verify you're running macOS 27.0+
2. Close memory-intensive applications (Chrome, Slack, etc.)
3. Ensure Endfield is set to DirectX 11 mode
4. Try lowering in-game graphics settings incrementally
5. Check memory usage with `memory_pressure | tail -1`

#### Issue: GPTK4 libraries not loading

**Cause:** Incorrect path or permissions

**Solution:**
1. Verify the GPTK_DIR path in the script points to the correct `redist/lib/external` directory
2. Check that the libraries were copied correctly:
   ```bash
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"
```bash
   Should show `D3DMetal.framework` and `libd3dshared.dylib`
3. Re-run the upgrade process ensuring the DMG is properly mounted

## Reverting to GPTK 3.0 (Stock CrossOver)

If you need to revert to the bundled D3DMetal 3.0:

### Using the Script

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

### Manual Reversion

1. Restore the backed-up libraries:
   ```bash
   APP="/Applications/CrossOver_Endfield_Patch.app"
   cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"
   mv D3DMetal.framework.orig D3DMetal.framework
   mv libd3dshared.dylib.orig libd3dshared.dylib
```bash
2. Re-seal the bundle:
   ```bash
   xattr -drs com.apple.quarantine "$APP"
   xattr -rd com.apple.FinderInfo "$APP"
   codesign --force --sign - --preserve-metadata=entitlements "$APP"
   codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics & Performance](graphics-performance.md) - Detailed graphics backend information
- [Troubleshooting Guide](troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization tips
- [06 - Graphics and GPTK](06-graphics-and-gptk.md) - Technical deep dive on graphics systems

## Frequently Asked Questions

### Q: Do I need GPTK4 to run Endfield?

**A:** No. The stock D3DMetal 3.0 bundled with CrossOver 26.2 provides excellent performance for Endfield in DirectX 11 mode. GPTK4 is an optional upgrade for users seeking additional features.

### Q: Will GPTK4 improve my Endfield frame rates?

**A:** Potentially, but only if you're able to use DirectX 12 with MetalFX features. Since Endfield requires DirectX 11 for proper rendering under CrossOver 26.2, the direct frame rate impact may be limited. The main benefits are MetalFX upscaling (when forcing DX12, not recommended) and HDR support.

### Q: Is GPTK4 safe to use with my anti-cheat patches?

**A:** Yes. The GPTK4 upgrade only replaces the graphics libraries (D3DMetal.framework and libd3dshared.dylib). All anti-cheat patches in the Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe) remain intact.

### Q: Can I use GPTK4 on macOS 26?

**A:** No. GPTK4 requires macOS 27.0 or newer due to its dependence on Metal 4. On macOS 26, you should continue using the bundled D3DMetal 3.0.

### Q: How much disk space does

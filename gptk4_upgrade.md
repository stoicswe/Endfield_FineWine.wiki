# GPTK4 Upgrade Guide

## Overview

The **GPTK4 (Game Porting Toolkit 4)** upgrade provides the latest Apple Game Porting Toolkit for enhanced graphics performance and compatibility with Arknights: Endfield on Apple Silicon Macs. This upgrade is optional but recommended for optimal performance, especially on newer macOS versions.

> **Note:** GPTK4 is evaluation-only software provided by Apple. You must download it yourself from Apple's developer website and cannot redistribute it.

## When to Upgrade

- You're using macOS 27.0 or newer
- You want the latest DirectX 12 → Metal 4 translation capabilities
- You need MetalFX frame generation for DLSS
- Your current D3DMetal 3.0 performance is suboptimal
- You're experiencing graphics issues that GPTK4 might resolve

## Prerequisites

### System Requirements

- Apple Silicon Mac (M-series)
- macOS 27.0 or newer (GPTK4 requires macOS 27-era software)
- CrossOver 26.3 or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- Xcode Command Line Tools (`xcode-select --install`)

### Required Software

- **CrossOver 26.3** (licensed from codeweavers.com)
- **GPTK4 DMG** (downloaded from Apple Developer website)
- **Endfield_FineWine repository** (cloned locally)

## Installation Methods

### Method 1: Using FineWine Patcher.app (Recommended)

The FineWine Patcher.app provides a GUI interface for installing GPTK4:

1. **Download GPTK4 DMG**
  - Visit [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Sign in with your Apple ID
  - Download "Evaluation environment for Windows games 4.x" DMG

2. **Mount the DMG**
   ```bash

# Mount the DMG to get its volume name

   hdiutil mount ~/Downloads/GPTK4.dmg
```bash

3. **Run FineWine Patcher.app**
   ```bash
   open /path/to/Endfield_FineWine/patcher-app/FineWine\ Patcher.app
```bash

4. **Install GPTK4**
  - In the Patcher, select the GPTK4/D3DMetal upgrade option
  - Point to the mounted GPTK4 DMG volume
  - The patcher will automatically replace D3DMetal.framework and libd3dshared.dylib

5. **Verify Installation**
  - The patcher will re-seal the CrossOver bundle
  - Check that the app verifies with `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`

### Method 2: Manual Installation (Advanced)

#### Step 1: Download GPTK4 from Apple

1. **Access Apple Developer Resources**
  - Visit [Game Porting Toolkit Downloads](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
  - Sign in with Apple ID (free developer account is sufficient)

2. **Download GPTK4**
  - Look for "Evaluation environment for Windows games 4.x"
  - Download the DMG file (~2-3 GB)

#### Step 2: Prepare the GPTK4 Directory

```bash

# Mount the DMG

GPTK_DMG_PATH=$(hdiutil mount ~/Downloads/GPTK4.dmg | tail -1)

# Navigate to the D3DMetal payload

GPTK_EXTERNAL_PATH="${GPTK_DMG_PATH}/redist/lib/external"
ls -la "$GPTK_EXTERNAL_PATH"
```bash

The GPTK4 payload should contain:
```bash
redist/lib/external/
├── D3DMetal.framework/
│   ├── D3DMetal (executable)
│   └── Resources/
└── libd3dshared.dylib
```bash

#### Step 3: Apply GPTK4 to CrossOver

1. **Locate Your Patched CrossOver App**
   ```bash

# If you haven't created it yet, run the FineWine build scripts

   cd /path/to/Endfield_FineWine
   ./scripts/swap-into-crossover.sh  # Creates CrossOver_Endfield_Patch.app
```bash

2. **Backup Current D3DMetal**
   ```bash
   APP="/Applications/CrossOver_Endfield_Patch.app"
   CXR="$APP/Contents/SharedSupport/CrossOver"
   
# Create backups

   mkdir -p "$CXR/lib64/apple_gptk/external/backup"
   cp -r "$CXR/lib64/apple_gptk/external/D3DMetal.framework" "$CXR/lib64/apple_gptk/external/backup/"
   cp -r "$CXR/lib64/apple_gptk/external/libd3dshared.dylib" "$CXR/lib64/apple_gptk/external/backup/"
```bash

3. **Install GPTK4**
   ```bash

# Replace the D3DMetal files

   rm -rf "$CXR/lib64/apple_gptk/external/D3DMetal.framework"
   rm -f "$CXR/lib64/apple_gptk/external/libd3dshared.dylib"
   
# Copy new GPTK4 files

   cp -r "$GPTK_EXTERNAL_PATH/D3DMetal.framework" "$CXR/lib64/apple_gptk/external/"
   cp "$GPTK_EXTERNAL_PATH/libd3dshared.dylib" "$CXR/lib64/apple_gptk/external/"
```bash

4. **Re-sign the Application**
   ```bash

# Remove quarantine attributes

   xattr -drs com.apple.quarantine "$APP"
   xattr -rd com.apple.FinderInfo "$APP"
   
# Re-sign the app

   codesign --force --sign - --preserve-metadata=entitlements "$APP"
   
# Verify

   codesign --verify --deep --strict "$APP" && echo "GPTK4 installation verified"
```bash

#### Step 3: Update Bottle Configuration

1. **Open the Bottle Configuration**
   ```bash
   BOTTLE_PATH="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
```bash

2. **Update cxbottle.conf**
   ```bash
   cat >> "$BOTTLE_PATH/cxbottle.conf" << 'EOF'

# GPTK4 Configuration

"GPTK4_ENABLED" = "1"
"GPTK4_VERSION" = "4.0b2"
EOF
```bash

3. **Restart CrossOver**
   ```bash

# Kill wineserver to force reload

   "$APP/Contents/SharedSupport/CrossOver/bin/wineserver" -k
```bash

## Performance Improvements

### Expected Performance Gains

| Metric | D3DMetal 3.0 | GPTK4 (D3DMetal 4.0) | Improvement |
|--------|--------------|---------------------|-------------|
| Shader Compilation | 2-3 seconds | 1-2 seconds | ~30% faster |
| Frame Generation | Native | MetalFX + DLSS | Up to 2x FPS |
| API Support | DX11/DX12 → Metal 3 | DX11/DX12 → Metal 4 | Full DX12 support |
| Memory Usage | 5-6 GB | 4-5 GB | ~20% reduction |

### Testing Performance

1. **Baseline Test**
   ```bash

# Run Endfield with current D3DMetal 3.0

   DEBUG=1 ./scripts/launch-endfield.sh
```bash

2. **GPTK4 Test**
   ```bash

# Run Endfield with GPTK4

   ./scripts/launch-endfield.sh
```bash

3. **Performance Comparison**
   ```bash

# Capture performance metrics

   ./scripts/capture-performance.sh --before --after
```bash

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: GPTK4 Installation Fails

**Symptoms:**
- `codesign` fails with "invalid signature"
- Application cannot be opened
- "damaged and can't be opened" error

**Solution:**
```bash

# Clean reinstall

APP="/Applications/CrossOver_Endfield_Patch.app"
rm -rf "$APP"
./scripts/swap-into-crossover.sh  # Fresh install with GPTK4
```bash

#### Issue 2: Game Won't Launch After GPTK4

**Symptoms:**
- White screen or black screen
- "DirectX device creation failure" error
- Game crashes immediately

**Solution:**
```bash

# Check if GPTK4 files are properly installed

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Verify D3DMetal files exist

ls -la "$CXR/lib64/apple_gptk/external/D3DMetal.framework"
ls -la "$CXR/lib64/apple_gptk/external/libd3dshared.dylib"

# Re-sign if needed

codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

#### Issue 3: Performance Doesn't Improve

**Symptoms:**
- FPS remains the same
- No improvement in graphics quality
- Memory usage unchanged

**Solution:**
```bash

# Check if GPTK4 is actually being used

DEBUG=1 ./scripts/launch-endfield.sh | grep -i "gptk\|d3dmetal\|metal4"

# Verify bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

### Advanced Troubleshooting

#### Check GPTK4 Version

```bash

# Verify GPTK4 version in the app

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Check D3DMetal framework version

"$CXR/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal" --version

# Check libd3dshared.dylib version

otool -L "$CXR/lib64/apple_gptk/external/libd3dshared.dylib" | grep "GPTK4\|4.0"
```bash

#### Reset to D3DMetal 3.0

```bash

# If GPTK4 causes issues, revert to stock D3DMetal 3.0

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Restore backups if available

if [ -d "$CXR/lib64/apple_gptk/external/backup" ]; then
    rm -rf "$CXR/lib64/apple_gptk/external/D3DMetal.framework"
    rm -f "$CXR/lib64/apple_gptk/external/libd3dshared.dylib"
    
    cp -r "$CXR/lib64/apple_gptk/external/backup/D3DMetal.framework" "$CXR/lib64/apple_gptk/external/"
    cp "$CXR/lib64/apple_gptk/external/backup/libd3dshared.dylib" "$CXR/lib64/apple_gptk/external/"
    
# Re-sign

    codesign --force --sign - --preserve-metadata=entitlements "$APP"
    echo "Reverted to D3DMetal 3.0"
else
    echo "No backup found. GPTK4 files may be corrupted."
fi
```bash

## Verification Checklist

### Pre-Installation Checklist

- [ ] GPTK4 DMG downloaded from Apple Developer
- [ ] CrossOver 26.3 installed and licensed
- [ ] Rosetta 2 installed and working
- [ ] Xcode Command Line Tools installed
- [ ] FineWine Patcher.app or manual installation method chosen

### Post-Installation Checklist

- [ ] D3DMetal.framework exists in `CrossOver_Endfield_Patch.app`
- [ ] libd3dshared.dylib exists in `CrossOver_Endfield_Patch.app`
- [ ] Application verifies with `codesign --verify --deep --strict`
- [ ] Game launches successfully with GPTK4
- [ ] Performance metrics show improvement
- [ ] No white/black screen issues
- [ ] DLSS/MetalFX working (if applicable)

## Advanced Configuration

### Force GPTK4 Usage

```bash

# Set environment variable to force GPTK4

export CX_GRAPHICS_BACKEND=d3dmetal
export D3DM_ENABLE_METALFX=1

# Launch Endfield

./scripts/launch-endfield.sh
```bash

### Disable GPTK4

```bash

# Force D3DMetal 3.0

export CX_GRAPHICS_BACKEND=d3dmetal
export D3DM_ENABLE_METALFX=0

# Or use the skip option

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```text

## Frequently Asked Questions

### Q: Do I need to reinstall the game after GPTK4 upgrade?

A: No. GPTK4 only affects the graphics backend. Your existing bottle and game installation remain intact.

### Q: Can I downgrade from GPTK4 to D3DMetal 3.0?

A: Yes. Use the backup files created during installation, or run the swap script with `SKIP_GPTK=1`.

### Q: Will GPTK4 work on older macOS versions?

A: GPTK4 requires macOS 27.0 or newer. If you're on macOS 26.x, stay with D3DMetal 3.0.

### Q: Is GPTK4 compatible with all Endfield graphics settings?

A: GPTK4 provides full DX12 → Metal 4 support. Some experimental Vulkan settings may not work optimally.

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep dive into the implementation

## Support

If you encounter issues with GPTK4 installation:

1. **Check the logs:** `DEBUG=1 ./scripts/launch-endfield.sh`
2. **Verify installation:** `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`
3. **Reinstall:** Remove the app and run the swap script again
4. **Check Apple Developer status:** Ensure your Apple ID has access to GPTK4 downloads

For additional support, refer to the [Endfield_FineWine repository](https://github.com/stoicswe/Endfield_FineWine) and its documentation.

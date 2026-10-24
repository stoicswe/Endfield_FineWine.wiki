# Swapping Into CrossOver — Engineering Reference

## Overview

This document provides comprehensive guidance for swapping custom Wine modules into CrossOver to enable Arknights: Endfield to run on Apple Silicon macOS. This process is a critical component of the Endfield_FineWine project, allowing the game's anti-cheat system and graphics rendering to function properly under CrossOver.

## Key Concepts

### Why Swapping is Necessary

CrossOver's Wine implementation requires specific modifications to support:
- **ACE anti-cheat** functionality (kernel driver emulation)
- **VMProtect/TenProtect** compatibility (Rosetta 2 bug fixes)
- **Graphics translation** (D3DMetal/DXMT/DXVK backends)

The swapping process replaces three core Wine modules with custom-built versions that address these compatibility issues.

### What Gets Swapped

The following Wine modules are surgically replaced:

| Module | Location in CrossOver | Purpose |
|--------|---------------------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ntoskrnl.exe kernel backports |

All other CrossOver components (graphics, audio, window management) remain stock.

## Prerequisites

### System Requirements

```bash

# Required tools

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# For building GPTK4 (optional)

# Download from Apple Game Porting Toolkit website

```bash

### CrossOver Version Compatibility

**Critical:** CrossOver must be version 26.3 exactly. The swapped modules must match the Wine 11.0 ABI.

```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Should output: 26.3

```bash

### Build Environment Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Set up build environment

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

## Building the Patched Wine

### Step 1: Build Dependencies

The build script handles all dependencies automatically:

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply     # Apply all patches
./scripts/build-wine.sh configure # Configure 64-bit-only build
./scripts/build-wine.sh build     # Compile Wine
```bash

### Step 2: Verify Build Output

```bash

# Check that the patched modules were built

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```bash

## Swapping Into CrossOver

### Method 1: Scripted Swap (Recommended)

The `swap-into-crossover.sh` script automates the entire process:

```bash

# Basic swap

./scripts/swap-into-crossover.sh

# With GPTK4 (optional)

GPTK_DIR="/Volumes/<GPTK DMG>/redist/lib/external" ./scripts/swap-into-crossover.sh

# With mod chain support (EFMI)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

### Method 2: Manual Swap (For Debugging)

```bash

# Create backup copy of CrossOver

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the three patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign the modules

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Code Signing and Verification

### Why Re-signing is Required

CrossOver bundles have nested signatures that must be preserved. Simply replacing files breaks the bundle integrity, causing macOS to flag the app as "damaged."

### Re-signing Process

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app

# Re-sign with ad-hoc signature

codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Verification Commands

```bash

# Check signature details

codesign -dv /Applications/CrossOver_Endfield_Patch.app

# Check entitlements

codesign -d --entitlements :- /Applications/CrossOver_Endfield_Patch.app

# Verify nested signatures

spctl -a -vv /Applications/CrossOver_Endfield_Patch.app
```bash

## Creating the Bottle

### Step 1: Create the Bottle

```bash

# Create "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh

# Or with custom settings

BACKEND=d3dmetal MSYNC=1 UPDATE=1 ./scripts/create-bottle.sh
```bash

### Step 2: Install the Game

1. **Download the Gryphline launcher** from `https://endfield.gryphline.com`
2. **Install into the bottle** using CrossOver GUI or command line:
   ```bash

# Using CrossOver GUI

   Open /Applications/CrossOver_Endfield_Patch.app
   Select "Arknights Endfield" bottle
   Choose "Install Application into Bottle"
   
# Using command line

   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
     -- ~/Downloads/GRYPHLINK_*.exe
```bash

3. **Log in and install the game** through the launcher

## Testing the Setup

### Basic Launch Test

```bash

# Test direct game launch

./scripts/launch-endfield.sh

# Or with Wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

```bash

# Light debugging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debugging (complete CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh

# With specific Wine channels

WINEDEBUG=+ntoskrnl,+module,+seh ./scripts/launch-endfield.sh
```bash

### Troubleshooting Common Issues

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** The bundle seal is broken. Re-run the swap script or manually re-sign:

```bash

# Re-run the swap script (recommended)

./scripts/swap-into-crossover.sh

# Or manually re-sign

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: ACE "driver error 13"

**Solution:** Verify you're launching the patched app, not stock CrossOver:

```bash

# Check which CrossOver you're using

ps aux | grep crossover

# Launch from patched app

open /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: White screen / DX12 failure

**Solution:** Force DirectX 11 renderer:

```bash

# Using launcher

# In the Gryphline launcher, select "Launch with DirectX 11"

# Or command line

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Advanced Configuration

### Mod Chain Support (EFMI)

For modding support with XXMI/EFMI:

```bash

# Enable mod chain during swap

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh

# Or for existing bottle

MOD_BOTTLE="Arknights Endfield" MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

### GPTK4 Integration

```bash

# Mount GPTK DMG and swap

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Verify GPTK4 is active

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gpt/wine/x86_64-windows/d3d11.dll | grep "D3DMetal"
```bash

## Verification Checklist

### Pre-Launch Verification

```bash

# 1. Verify CrossOver version

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleVersion

# 2. Verify patched modules exist

test -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
test -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"
test [ -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe" ]

# 3. Verify signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 4. Verify bottle exists

test -d "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
```bash

### Post-Launch Verification

```bash

# Check for expected modules in process

ps aux | grep Endfield.exe | grep -E "(ntdll|kernel32|ntoskrnl)"

# Verify graphics backend

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Common Pitfalls and Solutions

### Pitfall 1: Wrong CrossOver Version

**Problem:** Using CrossOver 26.2 or 27 instead of 26.3  
**Solution:** Always use CrossOver 26.3 exactly

### Pitfall 2: Missing rpath in ntdll.so

**Problem:** `cxcompatdb.so` fails to load, graphics backend not applied  
**Solution:** Ensure `install_name_tool` command is run during swap

### Pitfall 3: Not Re-signing After Modification

**Problem:** App flagged as damaged, binaries killed  
**Solution:** Always re-sign the outer bundle after modifications

### Pitfall 4: Wrong Bottle Backend

**Problem:** Game launches but graphics don't work  
**Solution:** Verify `CX_GRAPHICS_BACKEND` in bottle config

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Technical Architecture](technical.md) - Deep dive into how it works
- [Graphics Performance](graphics-performance.md) - Backend selection and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Building CrossOver Wine](04-building-crossover-wine.md) - Detailed build instructions

## Next Steps

1. **Build the patched Wine** using `./scripts/build-wine.sh all`
2. **Swap into CrossOver** using `./scripts/swap-into-crossover.sh`
3. **Create the bottle** with `./scripts/create-bottle.sh`
4. **Install the game** through the Gryphline launcher
5. **Test launch** with `./scripts/launch-endfield.sh`

The swapping process is complete when you can successfully launch Endfield past the ACE anti-cheat and into the login screen using the patched CrossOver app.

# Endfield_FineWine Installation Guide

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project solves compatibility issues by:

- **Fixing Rosetta 2 signal handling** for VMProtect/TenProtect anti-cheat
- **Porting dw-proton ACE patches** to CrossOver
- **Swapping Wine modules** (ntdll.so, kernel32.dll, ntoskrnl.exe) into CrossOver
- **Optimizing graphics translation** via DXMT or D3DMetal

> **⚠️ Important**: This is **compatibility research**, not game modification. No in-game advantages, no DRM circumvention. Running in unsupported configurations may violate ToS.

---

## Quick Start (Recommended)

### Method 1: Using FineWine Patcher (Easiest)

1. **Download the Patcher** from releases: https://github.com/stoicswe/Endfield_FineWine/releases
2. **Run Automated Setup** → Creates patched CrossOver + bottle + installs game
3. **Launch from patched CrossOver** → NOT the stock `/Applications/CrossOver.app`

### Method 2: Manual Build (For Development/Research)

```bash

# 1. Clone repository

git clone <your-repo-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build patched Wine

./scripts/build-wine.sh all  # ~20-60 minutes

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create bottle and install

./scripts/create-bottle.sh

# 5. Install Gryphline launcher

# (Use CrossOver GUI or wine command)

```bash

---

## System Requirements

### Minimum Hardware

- **Apple Silicon Mac** (M1/M2/M3/M4 series)
- **24 GB+ Unified Memory** (16 GB may work with lower settings)
- **Active cooling** (MacBook Air OFF-LIMITS)

### Software Requirements

```bash

# macOS

macOS 15 (Sequoia) or newer — tested on 27.0 / 26.5

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# CrossOver

CrossOver 26.3 (licensed from codeweavers.com)

# Development tools (for manual build)

xcode-select --install
brew install bison mingw-w64 meson pkg-config
```yaml

### Disk Space

- **~5 GB** for build tree
- **~10 GB** runtime (game + Wine modules)

---

## Installation Methods

### Method 1: FineWine Patcher (Recommended)

#### Step 1: Download and Run Patcher

1. Download the latest FineWine Patcher from releases
2. Open the Patcher.app
3. Choose **"Automated Setup…"** for fresh install

#### Step 2: Automated Setup Options

- **Create Patched Copy…**: Creates patched CrossOver only
- **Automated Setup…**: Full fresh install (recommended)
  - Creates patched CrossOver
  - Optional GPTK4/D3DMetal installation (requires Apple DMG)
  - Creates "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)
  - Downloads Gryphline launcher
  - Launches installer

#### Step 3: Mount GPTK4 DMG (Optional)

For best performance (120 FPS, ~50% RAM reduction):
```bash

# Download from Apple Game Porting Toolkit

# Mount the DMG and point patcher to it during setup

```bash

### Method 2: Manual Build (For Research/Development)

#### Step 1: Clone and Build Dependencies

```bash
git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine

# Build everything (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual (for understanding)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

#### Step 3: Create Bottle

```bash

# Creates "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh
```bash

#### Step 4: Install Game

```bash

# Option A: Using CrossOver GUI

# 1. Open CrossOver_Endfield_Patch.app

# 2. Select "Arknights Endfield" bottle

# 3. Choose "Install Application into Bottle"

# 4. Point to GRYPHLINK launcher

# Option B: Command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "~/Downloads/GRYPHLINK_<version>.exe"
```bash

---

## Graphics Backend Selection

### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance, 120 FPS |
| **Launch Flag** | `-force-d3d11` | Required for DX11 path |
| **GPTK4** | v4 (optional) | 50% RAM reduction, highly recommended |
| **Upscaling** | TAAU or AMD FSR3 | DLSS needs DXMT NGX fix |

### Backend Comparison

| Backend | Launch Flag | Performance | Mods (EFMI) | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ⭐ Best | ✅ Working | Recommended |
| **D3DMetal** | `-force-metal` | 🔶 Slower | ✅ Working | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | 🔶 OK | ✅ Working | Functional but DXMT outperforms |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | White screen |

---

## Verification Steps

### Step 1: Check Patched App

```bash

# Verify patched app exists and has correct modules

ls -la /Applications/CrossOver_Endfield_Patch.app

# Should show: ntdll.so, kernel32.dll, ntoskrnl.exe (patched)

```bash

### Step 2: Test Game Launch

```bash

# Using patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app

# Or via wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Step 3: Verify Anti-Cheat

```bash

# Check if ACE modules loaded

ps aux | grep -E "(ACE-Service64|ACE-Base64|Endfield.exe)"
```bash

### Step 4: Graphics Backend Test

```bash

# Test DXMT backend

export CX_GRAPHICS_BACKEND=dxmt
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

---

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The patched modules must match the Wine ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged"

**Solution:** Re-run `./scripts/swap-into-crossover.sh` - it re-seals the bundle with proper signature.

### Issue 3: ACE "driver error 13"

**Solution:** Verify patched modules are loading:
```bash

# Check if patched modules exist

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

### Issue 4: White screen after game update

**Solution:** Force DirectX 11 renderer:
```bash

# In launcher: select "Launch with DirectX 11"

# Or launch with flag:

-force-d3d11
```bash

### Issue 5: Launcher crashes (QtWebEngine renderer)

**Solution:** Use direct wine command instead of GUI:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 6: Black margin around launcher window

**Solution:** This is fixed in the patched build. If persists, re-patch:
```bash
./scripts/swap-into-crossover.sh
```bash

---

## Advanced Configuration

### Custom Bottle Settings

Edit the bottle configuration:
```bash

# Open bottle config

open ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Common modifications

# Graphics backend

"Graphics" = "d3dmetal"  # or "dxmt"

# MSync (recommended)

"WINEMSYNC" = "1"

# DLSS (D3DMetal) / DXMT

"D3DM_ENABLE_METALFX" = "1"     # D3DMetal
"DXMT_ENABLE_NVEXT" = "1"       # DXMT
```bash

### Environment Variables

```bash

# Set graphics backend before launching

export CX_GRAPHICS_BACKEND=dxmt

# Enable MSync

export WINEMSYNC=1

# Force DirectX 11

export GFXARGS="-force-d3d11"
```bash

### Debug Logging

```bash

# Enable debug logging

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Performance Optimization

### For 16 GB Macs

1. **Close background applications** before launching
2. **Lower graphics settings** if experiencing memory pressure
3. **Use DXMT backend** for ~50% RAM reduction
4. **Monitor swap usage**: `sysctl vm.swapusage`

### Performance Monitoring

```bash

# Check GPU memory usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check system memory

sysctl vm.swapusage
memory_pressure | tail -1

# Game process memory

ps -M -p "$(pgrep -f 'Endfield[.]exe]' | head -1)" -o %cpu,%mem,command
```bash

---

## Uninstall/Reset

### Remove FineWine Installation

```bash

# Remove patched CrossOver

rm -rf /Applications/CrossOver_Endfield_Patch.app

# Remove bottle

rm -rf ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield

# Remove any leftover processes

pkill -9 wineserver || true
pkill -9 Endfield.exe || true
```bash

### Reset to Stock CrossOver

```bash

# Restore original CrossOver

cp -a /Applications/CrossOver_Backup.app /Applications/CrossOver.app
```bash

---

## Additional Resources

### Related Documentation

- [Technical Architecture](docs/technical.md) - Deep dive into how it works
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained optimization

### Community and Support

- **GitHub Issues**: Report bugs and ask questions
- **Discussions**: Feature requests and general discussion
- **Releases**: Download latest patcher and builds

---

## Important Notes

1. **Licensing**: This project patches CrossOver (LGPL) Wine. You must own licensed copies of CrossOver, Wine, Apple's GPTK, and the game.
2. **Anti-Cheat**: This project does NOT bypass anti-cheat, but adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.
3. **macOS 27**: Tested on macOS 27.0, also works on macOS 26.5.
4. **Rosetta 2 Required**: The patched Wine is x86_64 and requires Rosetta 2.
5. **Apple Silicon Only**: Intel Macs are not supported.

---

## Quick Reference Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game (patched CrossOver)

open /Applications/CrossOver_Endfield_Patch.app

# Launch with debug

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

**Enjoy running Arknights: Endfield on Apple Silicon!** 🎮

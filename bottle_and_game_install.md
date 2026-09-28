# Endfield_FineWine Installation Documentation

## Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides the necessary compatibility patches to bring the game to a near-native macOS gaming experience.

> **Important**: This project does **NOT** bypass anti-cheat. It adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted. You must own a licensed copy of the game.

---

## System Requirements

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Mac** | Apple Silicon (M-series) | M3 Pro / M4 Pro or better |
| **CPU** | M1 (8-core) | M3/M4 Pro/Max (10+ cores) |
| **RAM** | 16 GB Unified Memory | 24 GB+ Unified Memory |
| **Storage** | 20 GB free space | 50 GB+ free space (SSD) |
| **Cooling** | Active cooling required | Active cooling required |

> ⚠️ **MacBook Air is NOT supported** — no active cooling causes severe thermal throttling.

### Software Requirements

| Software | Version | Notes |
|----------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5, 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Game** | Arknights: Endfield | Licensed copy via Gryphline launcher |

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended — Easiest)

The pre-built patcher application handles everything automatically.

#### Steps

1. **Download the latest release**
  - Go to [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download `FineWine_Patcher.app.zip` from the latest release

2. **Install CrossOver 26.3**
   ```bash

# Download and install from CodeWeavers

# https://www.codeweavers.com/crossover

```bash

3. **Run the Patcher**
   ```bash

# Unzip and launch

   unzip FineWine_Patcher.app.zip
   open FineWine_Patcher.app
```text
  - Follow the on-screen instructions
  - The patcher will:
    - Verify CrossOver 26.3 installation
    - Apply the necessary Wine patches
    - Create the patched CrossOver app: `/Applications/CrossOver_Endfield_Patch.app`
    - Set up the game bottle

4. **Install the Game**
  - Launch `CrossOver_Endfield_Patch.app`
  - Select the "Arknights Endfield" bottle
  - Install the Gryphline launcher (download from [endfield.gryphline.com](https://endfield.gryphline.com))
  - Log in and let the launcher download the game

5. **Play**
  - In the Gryphline launcher: **dropdown next to Start → "Launch with DirectX 11"**
  - Enjoy!

---

### Method 2: Manual Build & Installation (Advanced)

For users who want to build from source or audit the process.

#### Prerequisites Installation

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# 5. Ensure bison is first in PATH (critical!)

echo 'export PATH="$(brew --prefix bison)/bin:$PATH"' >> ~/.zprofile
source ~/.zprofile
which bison  # Must NOT be /usr/bin/bison
```bash

#### Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Build Patched Wine

```bash

# One-command build (takes 20-60 minutes on M4 Pro)

./scripts/build-wine.sh all

# Or step-by-step for debugging:

./scripts/build-wine.sh deps       # Install build dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build
./scripts/build-wine.sh build      # Compile (make -j)
```bash

#### Deploy into CrossOver

```bash

# Automated deployment (recommended)

./scripts/swap-into-crossover.sh

# This creates: /Applications/CrossOver_Endfield_Patch.app

```bash

#### Create Game Bottle

```bash

# Creates "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh

# For existing bottle, update settings:

UPDATE=1 ./scripts/create-bottle.sh
```bash

#### Install Game

1. Download Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Install via CrossOver:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash
3. Log in and download the game through the launcher

---

### Method 3: Manual Module Swap (For Auditing)

If you prefer to manually swap modules without scripts:

```bash

# 1. Copy CrossOver 26.3 (must be exact version)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Backup and swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix ntdll.so rpath (critical for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the bundle (REQUIRED on macOS 27+)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

---

## Verification Steps

### 1. Verify CrossOver Version

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should output: wine-11.0 (CrossOver 26.3.0)

```bash

### 2. Verify Patched App Signature

```bash
codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app
spctl -a -vv /Applications/CrossOver_Endfield_Patch.app

# Should show: accepted

```bash

### 3. Verify Bottle Configuration

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should contain:

# CX_GRAPHICS_BACKEND=d3dmetal

# D3DM_ENABLE_METALFX=1

# WINEMSYNC=1

```bash

### 4. Test Launch

```bash

# Quick test with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Should reach the login screen

```text

### 5. Verify Graphics Backend

In the game's `Player.log` (located in the bottle's `drive_c/users/.../AppData/LocalLow/Gryphline/Endfield/`), look for:
```text
Using d3dmetal as the graphics backend
```text

---

## Platform-Specific Notes

### macOS (Apple Silicon Only)

This project **only supports Apple Silicon Macs** (M1/M2/M3/M4 series). Intel Macs are not supported.

#### macOS Version Specifics

| macOS Version | Status | Notes |
|---------------|--------|-------|
| 15 (Sequoia) | ✅ Supported | Minimum version |
| 26.5 | ✅ Tested | Stable |
| 27.0 (Tahoe) | ✅ Tested | Best performance with GPTK4 |
| 28+ | ❓ Unknown | Rosetta 2 may be removed |

#### GPTK4 Integration (Optional, macOS 27+)

For best DirectX 12 performance on macOS 27:

```bash

# 1. Download GPTK4 from Apple Developer

# https://developer.apple.com/games/game-porting-toolkit/

# 2. Apply to patched CrossOver

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manually:

# Copy D3DMetal.framework and libd3dshared.dylib to:

# /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/

# Then re-seal the bundle

```bash

---

## Dependency Installation Details

### Homebrew Packages

```bash

# Core build tools

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (optional, for full Wine build)

brew install freetype gnutls molten-vk sdl2 gphoto2 gst-plugins-base krb5 sane-backends

# Verify critical tools

bison --version        # Must be 3.0+
mingw64-gcc --version  # Must be present
meson --version        # Must be present
```text

### CrossOver 26.3 Specifics

- **Must be version 26.3 exactly** — the patched modules are ABI-matched to this version
- Purchase from [CodeWeavers](https://www.codeweavers.com/crossover)
- Do not use CrossOver 27 Preview for the initial build (though it works for testing)

---

## Troubleshooting

### Common Installation Issues

#### "CrossOver.app is version X, expected 26.3"

**Cause**: CrossOver version mismatch.

**Fix**: Install CrossOver 26.3 exactly. The patched modules are ABI-specific.

```bash

# Check version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

#### "CrossOver_Endfield_Patch is damaged and can't be opened" / Exit code 137

**Cause**: Code signature seal broken or missing.

**Fix**: Re-seal the bundle (do NOT just delete the signature):

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

> ⚠️ Click **Cancel** (not "Move to Trash") on the damaged app dialog, then re-run `./scripts/swap-into-crossover.sh`.

#### ACE "Driver Error 13" Returns

**Cause**: Patched `ntdll.so`/`ntoskrnl.exe` not loading.

**Fix**: Verify swap paths and launch the **patched** app:

```bash

# Check modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# Launch the PATCHED app, not stock CrossOver

open /Applications/CrossOver_Endfield_Patch.app
```bash

#### GRYPHLINK Not Listed in Bottle

**Cause**: Launcher shortcuts not registered with CrossOver menus.

**Fix**: Re-register menus:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/cxmenu" --bottle "Arknights Endfield" --install
```bash

#### White/Blank Screen After Game Update

**Cause**: Game reset renderer to Vulkan/DirectX 12.

**Fix**: Force DirectX 11:

1. In Gryphline launcher: **dropdown next to Start → "Launch with DirectX 11"**
2. Or launch with: `-force-d3d11`
3. **Do NOT** overwrite `d3d11/d3d12/dxgi.dll` with GPTK copies — breaks `unityplayer.dll` (error 1114)

#### Vulkan Mode: Black Screen After FPS/V-Sync Change

**Cause**: CrossOver's bundled MoltenVK 1.2.10 has swapchain recreation bug.

**Fix**:
- Use DirectX 11 mode (recommended)
- Or install MoltenVK 1.4.2+ (see [graphics-performance.md](docs/graphics-performance.md#experimental-the-vulkan-renderer))

#### `unityplayer.dll` Error 1114 ("Missing or Corrupt")

**Cause**: Swapped graphics DLLs or wrong working directory.

**Fix**:
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from stock CrossOver.app
2. Launch via Gryphline launcher (sets correct working directory)

#### Two Game Instances Running

**Cause**: Direct launch + launcher launch simultaneously.

**Fix**: Quit both, start only one.

#### Freeze with Sound on 16 GB Mac

**Cause**: Memory pressure freeze (see [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)).

**Fix**: Force-quit, close other apps, relaunch.

---

### Build Issues

#### "Your bison version is too old"

**Cause**: System bison (2.3) used instead of Homebrew bison (3.0+).

**Fix**:
```bash
export PATH="$(brew --prefix bison)/bin:$PATH"
which bison  # Verify it's /opt/homebrew/bin/bison
```bash

#### Build Fails with Missing `distversion.h`

**Cause**: Wine build system quirk.

**Fix**: Create manually in build directory:
```bash
echo '#define WINE_VERSION "11.0"' > build/wine-build64/include/distversion.h
echo '#define WINE_VERSION_STRING "wine-11.0"' >> build/wine-build64/include/distversion.h
```bash

#### `cx-llvm` Not Available

**

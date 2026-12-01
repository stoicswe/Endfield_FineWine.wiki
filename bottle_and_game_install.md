# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine enables running **Arknights: Endfield** and other Windows games on Apple Silicon Macs. It provides two distinct solutions:

| Component | Description | Requirements |
|-----------|-------------|--------------|
| **FineWine (Standalone)** | Menu bar app with its own Wine runtime (ARM64 Wine + FEX + DXMT + MoltenVK). Runs many games including Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II. | macOS 26+, Apple Silicon, **no CrossOver, no Rosetta 2** |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 installation to run Arknights: Endfield with ACE anti-cheat support. | macOS 15+, Apple Silicon, **CrossOver 26.3 (licensed)**, Rosetta 2 |

> ⚠️ **Important**: Both tools are provided as-is. They do not bypass anti-cheat—they modify the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and risk. You must own the game.

---

## System Requirements

### FineWine (Standalone)

- **Mac**: Apple Silicon (M1/M2/M3/M4 series)
- **macOS**: 26 (Tahoe) or newer
- **Architecture**: ARM64 native (no Rosetta 2 required)
- **Disk Space**: ~2 GB for app + prefixes
- **RAM**: 16 GB minimum, 24 GB+ recommended for modern titles

### FineWine Patcher

- **Mac**: Apple Silicon (M1/M2/M3/M4 series)
- **macOS**: 15 (Sequoia) or newer
- **CrossOver**: **26.3 exactly** (licensed from [CodeWeavers](https://www.codeweavers.com/crossover))
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **Disk Space**: ~5 GB for build + patched CrossOver copy
- **RAM**: 16 GB minimum, 24 GB+ recommended

### Game Requirements

- **Arknights: Endfield**: Licensed copy installed via Gryphline launcher
- **Other Games**: Tested with Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II (FineWine standalone only)

---

## Installation Methods

### Method 1: Pre-built Releases (Recommended)

#### FineWine (Standalone)

1. Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine-<version>.zip`
3. Unzip and move `FineWine.app` to `/Applications`
4. Launch FineWine from Applications or Launchpad
5. FineWine appears in the menu bar—click to open the manager window

#### FineWine Patcher

1. Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine_Patcher-<version>.zip`
2. Unzip and move `FineWine Patcher.app` to `/Applications`
3. Launch the patcher app

---

### Method 2: Build from Source

#### Prerequisites

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (Apple Silicon: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex
```bash

#### Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Build FineWine (Standalone)

```bash

# Build the complete FineWine runtime and app

./scripts/build-finewine-runtime.sh all
./scripts/build-finewine.sh

# The app will be at: finewine-app/build/FineWine.app

# Copy to Applications:

cp -R finewine-app/build/FineWine.app /Applications/
```bash

#### Build FineWine Patcher

```bash

# Build the patched Wine modules

./scripts/build-wine.sh all

# Deploy into a copy of CrossOver 26.3

./scripts/swap-into-crossover.sh

# This creates: /Applications/CrossOver_Endfield_Patch.app

```bash

#### Build Patcher App (GUI)

```bash
cd patcher-app
swift build -c release

# App at: .build/release/FineWine Patcher.app

cp -R .build/release/FineWine\ Patcher.app /Applications/
```text

---

## Platform-Specific Instructions

### macOS Only (Apple Silicon)

This project **only runs on Apple Silicon Macs**. Intel Macs are not supported.

#### Rosetta 2 Installation (Patcher Only)

```bash

# Required for FineWine Patcher (x64 Wine under Rosetta)

softwareupdate --install-rosetta --agree-to-license

# Verify installation

arch -x86_64 /usr/bin/true && echo "Rosetta 2 working"
```text

#### CrossOver 26.3 Installation (Patcher Only)

1. Purchase/download CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover)
2. Install normally to `/Applications/CrossOver.app`
3. Activate your license
4. **Do not create bottles yet**—create them after patching

---

## Post-Installation Setup

### FineWine (Standalone) — First Run

1. **Launch FineWine** from `/Applications`
2. **Open Manager Window** from menu bar icon
3. **Create a Prefix**:
  - Click **New Prefix**
  - Choose profile: **Standard** or **Arknights: Endfield**
  - Name your prefix (e.g., "Endfield")
4. **Install Game**:
  - Right-click prefix → **Run Installer…**
  - Select Windows installer (`.exe`/`.msi`)
  - Follow installer prompts
5. **Launch Game**:
  - Select program from prefix list
  - Or use menu bar → prefix → program
6. **Create Shortcut** (optional):
  - Right-click program → **Make Shortcut App**
  - Appears in `~/Applications/FineWine` for Dock/Launchpad

#### Import Existing CrossOver Bottle

```bash

# In FineWine Manager:

# Right-click prefix list → Import CrossOver Bottle…

# Select a CrossOver bottle folder (copies it, original unchanged)

```python

### FineWine Patcher — Automated Setup (Recommended)

1. **Launch FineWine Patcher.app**
2. Click **Automated Setup…**
3. The wizard will:
  - Create patched CrossOver at `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally install GPTK4/D3DMetal 4 (mount Apple's DMG when prompted)
  - Create "Arknights Endfield" bottle in patched app
  - Launch Gryphline installer (download from [endfield.gryphline.com](https://endfield.gryphline.com))
4. **Install game** through Gryphline launcher in the patched CrossOver
5. **Launch game** from patched app using **Launch with DirectX 11** (dropdown next to Start)

### FineWine Patcher — Manual Setup

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh

# Creates: /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle and install game

./scripts/create-bottle.sh

# Creates "Arknights Endfield" bottle with D3DMetal + DLSS + MSync

# 4. Install Gryphline launcher

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe

# 5. Launch game from patched app

open /Applications/CrossOver_Endfield_Patch.app

# In CrossOver: select bottle → Start → "Launch with DirectX 11"

```bash

---

## Verification Steps

### Verify FineWine (Standalone)

```bash

# Check app signature

codesign -dv /Applications/FineWine.app

# Verify runtime loads

/Applications/FineWine.app/Contents/Resources/Runtime/bin/wine --version

# Test prefix creation

/Applications/FineWine.app/Contents/Resources/Runtime/bin/wineboot --init --prefix ~/test-prefix
```bash

### Verify FineWine Patcher

```bash

# Check patched app exists and is sealed

ls -la /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Verify patched modules present

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Test bottle creation

./scripts/create-bottle.sh
```bash

### Verify Game Launch

1. Open patched CrossOver (`CrossOver_Endfield_Patch.app`)
2. Select "Arknights Endfield" bottle
3. Click **Start** → choose **Launch with DirectX 11**
4. Gryphline launcher opens → log in → game downloads → play

---

## Graphics Configuration

### Recommended: DXMT + DirectX 11 (Best Performance)

```bash

# In CrossOver bottle settings (Advanced → Graphics):

# Backend: DXMT (CX_GRAPHICS_BACKEND=dxmt)

# Launch flag: -force-d3d11 (via Gryphline "Launch with DirectX 11")

# MSync: Enabled (WINEMSYNC=1)

# DLSS: Use TAAU or AMD FSR3 on stock DXMT 0.80

```bash

### Alternative: D3DMetal + DirectX 11

```bash

# Backend: D3DMetal (CX_GRAPHICS_BACKEND=d3dmetal)

# Launch flag: -force-d3d11

# DLSS: Enable D3DM_ENABLE_METALFX=1

```bash

### GPTK4 Installation (Optional, Highly Recommended)

```bash

# Download "Evaluation environment for Windows games 4.x" from Apple Developer

# Mount DMG, then:

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or use FineWine Patcher's Automated Setup (handles automatically)

```html

> **Note**: GPTK4 requires macOS 27+. On macOS 26, use bundled D3DMetal 3.0.

---

## Troubleshooting

### Common Issues

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

```bash

# Re-seal the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### Game launches stock CrossOver instead of patched version

```bash

# Delete old launchers created by stock CrossOver

rm -rf ~/Applications/CrossOver/Arknights*

# Re-create from patched app

open /Applications/CrossOver_Endfield_Patch.app

# Create bottle/install launcher from HERE

```text

#### White/black screen on launch

- **Cause**: Game defaulted to DirectX 12 (unsupported)
- **Fix**: Use **Launch with DirectX 11** in Gryphline launcher dropdown
- **Verify**: Check `CX_GRAPHICS_BACKEND=dxmt` or `d3dmetal` in bottle

#### ACE "driver error 13"

- **Cause**: Patched modules not loading
- **Fix**: Verify `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` are patched in `CrossOver_Endfield_Patch.app`
- **Check**: Launch from patched app, not stock CrossOver

#### Gryphline launcher closes immediately

```bash

# Workaround: Launch via command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

#### "CrossOver.app is version X, expected 26.3"

- Install **exactly CrossOver 26.3** (not 26.2, 26.3.1, or 27)

#### Memory pressure freeze (16 GB Macs)

- Close all background apps (browsers, Discord, etc.)
- Lower Texture Quality to Low/Medium
- Cap FPS at 60 in-game
- See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)

#### Vulkan: black screen after FPS/V-Sync change

- Update to patched MoltenVK 1.4.2 (included in FineWine 1.1.0+)
- Delete pipeline cache: `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin`

#### DLSS black screen on DXMT

- **Cause**: CrossOver 26.3's DXMT 0.80 has NGX bug
- **Fix**: Use **TAAU** or **AMD FSR3** instead of DLSS
- **Future**: Fixed in DXMT with [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)

---

## Debug Logging

### Capture Failure Logs

```bash

# Using provided script

./scripts/01-capture-failure.sh

# Manual capture (launcher)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_LOG="$HOME/endfield-debug/cxlog.txt" \
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+seh,+loaddll,+process,+module,+ntoskrnl" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Manual capture (direct game - unsupported)

DEBUG=1 ./scripts/launch-endfield.sh
```html

### Log Locations

- **FineWine**: `~/Library/Application Support/FineWine/Logs/<prefix>/`
- **CrossOver**: `~/Library/Application Support/CrossOver/Bottles/<bottle>/cxlog.txt`
- **Debug captures**: `~/endfield-debug/<timestamp>/`

---

## Performance Tuning

### 16 GB Macs

```bash

# Recommended settings for 16 GB unified memory

# In-game: Very Low preset, then customize:

# Texture Quality: Medium

# Volumetric Fog: Off

# Volumetric Cloud: Very Low

# Shadow Quality: Very Low

# DLSS: DLAA or Quality

# FPS Cap: 60

# System: Close all background apps before launch

```text

### Thermal Management (MacBook Air)

- Use cooling pad or hard flat surface
- Lower graphics settings
- Cap FPS at 60
- Expect throttling after 10-15 minutes sustained play

### Metal Performance HUD

```bash

# Enable via script

METAL_HUD=1 ./scripts/create-bottle.sh

# Or in FineWine Patcher: Tools → Metal HUD…

```bash

---

## Uninstallation

### FineWine (Standalone)

```bash

# Remove app

rm -rf /Applications/FineWine.app

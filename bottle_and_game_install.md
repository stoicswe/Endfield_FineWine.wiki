# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides patches to CrossOver's Wine, plus scripts and documentation to build and deploy them.

> **⚠️ Important Disclaimer**: These patches are provided as-is. While they allow Endfield's anti-cheat to operate on macOS, you assume all risks associated with using this tool. Running the game in an unsupported configuration may violate its Terms of Service.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation Methods](#installation-methods)
3. [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
4. [Method 2: Manual Build & Installation](#method-2-manual-build--installation)
5. [Post-Installation Setup](#post-installation-setup)
6. [Verification Steps](#verification-steps)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## System Requirements

### Hardware

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series: M1/M2/M3/M4) — **Intel not supported** |
| **RAM** | 16 GB minimum, 24 GB+ recommended |
| **Storage** | ~15 GB free space (5 GB build + game + CrossOver) |
| **Cooling** | **Active cooling required** — MacBook Air is **NOT supported** |

### Software

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 & 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Game** | Licensed copy | Arknights: Endfield via Gryphline launcher |

### Performance Expectations

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M3 (base, 8-core, 24 GB) | Custom, cap 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

> **⚠️ Thermal Warning**: Expect ~90°C thermals on sustained play. Performance is CPU + RAM bound, not GPU.

---

## Installation Methods

| Method | Difficulty | Time | Best For |
|--------|------------|------|----------|
| **FineWine Patcher.app** | Easy | 10–20 min | Most users, automated setup |
| **Manual Build** | Advanced | 30–60 min | Developers, auditing, customization |

---

## Method 1: FineWine Patcher.app (Recommended)

The FineWine Patcher provides a GUI for the entire process: patching CrossOver, optional GPTK4 installation, bottle creation, and game installation.

### Step 1: Download the Patcher

1. Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine Patcher.app` release
3. Move to `/Applications` (or run from Downloads)

### Step 2: Run the Patcher

1. Open **FineWine Patcher.app**
2. Select your CrossOver 26.3 installation (default: `/Applications/CrossOver.app`)
3. Choose an option:

#### Option A: Create Patched Copy Only

- Click **Create Patched Copy…**
- Produces `/Applications/CrossOver_Endfield_Patch.app` with progress window

#### Option B: Automated Setup (Full Fresh Install)

- Click **Automated Setup…**
- The patcher will:
  1. Create the patched CrossOver copy
  2. Optionally install **Apple's GPTK4 / D3DMetal 4** (requires mounted DMG — see [GPTK4 Installation](#optional-gptk4-installation))
  3. Prompt you to download the Gryphline installer
  4. Create the bottle with optimal settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  5. Start the Gryphline installer in the patched app

### Step 3: Install the Game

1. In the Gryphline launcher, log in and download Arknights: Endfield
2. **Important**: Start the game using **Launch with DirectX 11** (dropdown next to Start button)
3. Do **NOT** use the plain "Start" button — it defaults to DirectX 12 which doesn't work

---

## Method 2: Manual Build & Installation

For users who want full control, auditing, or customization.

### Step 1: Install Dependencies

```bash

# Install Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex
```bash

> **Note**: Ensure Homebrew's `bison` is first in PATH (system bison 2.3 is too old):
> ```bash
> echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zprofile
> source ~/.zprofile
> ```

### Step 2: Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Step 3: Build Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

# Takes ~20–60 minutes depending on CPU cores

./scripts/build-wine.sh all
```bash

#### Step-by-Step Build (for debugging)

```bash

# 1. Install build dependencies via Homebrew

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified clean apply)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only build under Rosetta

./scripts/build-wine.sh configure

# 5. Compile (uses all cores)

./scripts/build-wine.sh build
```bash

**Build Output**: Patched Wine modules in `build/wine-build64/`

### Step 4: Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` with:
- Patched `ntdll.so` (Rosetta fixes + QPC timing)
- Patched `kernel32.dll` (KiUser*Dispatcher int3 spoof)
- Patched `ntoskrnl.exe` (17 ACE kernel backports)
- Proper `LC_RPATH` for D3DMetal loading
- Ad-hoc re-signing and verification

#### Manual Deployment (for auditing)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Copy CrossOver 26.3 (keep original intact)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Backup and swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Critical: Add lib64 rpath for D3DMetal (cxcompatdb.so dependency)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle (preserves CodeWeavers entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

### Step 5: Create Bottle & Install Game

```bash

# Creates "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh
```bash

**Bottle Configuration Applied**:
- Windows 11 64-bit
- Graphics: D3DMetal
- DLSS (MetalFX): Enabled
- MSync: Enabled

Then install the Gryphline launcher:
1. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver_Endfield_Patch.app → **Arknights Endfield** bottle → **Install Application into Bottle**
3. Select the downloaded `GRYPHLINK_<version>.exe`
4. Keep default install location, log in, let launcher download the game

> **⚠️ Critical**: Create the bottle **after** patching CrossOver. CrossOver stamps launchers with the creating app's bundle ID. Bottles created in stock CrossOver will open the stock app.

---

## Optional: GPTK4 Installation

Apple's Game Porting Toolkit 4 (D3DMetal 4) provides significant performance gains (~120 FPS, ~50% less RAM). **Highly recommended** for M-series Macs on macOS 27+.

### Via FineWine Patcher (Easiest)

1. Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
2. Mount the DMG
3. In Patcher's Automated Setup, enable **GPTK4 / D3DMetal** step and point to mounted DMG

### Via Manual Script

```bash

# Mount GPTK4 DMG first, then:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Manual Installation

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# Re-seal bundle

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

> **Note**: GPTK4 requires macOS 27 (beta). On macOS 26, CrossOver's bundled D3DMetal 3.0 works well — no action needed.

---

## Post-Installation Setup

### Launch the Game

1. Open **CrossOver_Endfield_Patch.app** (NOT the stock CrossOver.app)
2. Select **Arknights Endfield** bottle
3. Click **Start** → Choose **Launch with DirectX 11** from dropdown

### If Launcher Crashes on GUI Start

The Gryphline launcher's QtWebEngine renderer crashes when started via CrossOver's GUI. Use the direct wine command:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Direct Game Launch (Unsupported)

> **⚠️ Not Supported**: Starting `Endfield.exe` directly can stop at a black window on recent builds. Kept for reference only.

```bash

# Using launch script

./scripts/launch-endfield.sh

# Or direct wine

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Verification Steps

### 1. Verify Patched App Signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "valid on disk" and "satisfies its Designated Requirement"

```bash

### 2. Verify Patched Modules Load

```bash

# Check ntdll.so has lib64 rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Should show @loader_path/../../../lib64

```bash

### 3. Verify Bottle Configuration

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should contain:

# CX_GRAPHICS_BACKEND = "d3dmetal"

# DXMT_ENABLE_NVEXT = "1"

# WINEMSYNC = "1"

```bash

### 4. Test Launch with Debug Logging

```bash

# Light debug (errors only - safe for gameplay)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy - for troubleshooting)

DEBUG=1 ./scripts/launch-endfield.sh

# Logs written to ~/endfield-debug/<timestamp>/cxlog.txt

```html

### 5. Verify Game Runs

- Game reaches login screen
- No "driver error 13" or ACE crashes
- Graphics render correctly (not white/black screen)

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |
| **Launcher opens stock CrossOver** | Bottle created before patching | Delete `~/Applications/CrossOver/` stubs, recreate bottle from patched app |

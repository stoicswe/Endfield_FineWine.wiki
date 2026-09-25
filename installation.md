# Endfield_FineWine — Installation Guide

## Table of Contents

1. [Overview](#overview)
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method 1: Using the Patcher App (Recommended)](#method-1-using-the-patcher-app-recommended)
  - [Method 2: Scripted Build and Deploy]((#method-2-scripted-build-and-deploy)
  - [Method 3: Manual Build and Installation](#method-3-manual-build-and-installation)
4. [Dependency Installation](#dependency-installation)
5. [Platform-Specific Instructions](#platform-specific-instructions)
6. [Verification Steps](#verification-steps)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides the necessary compatibility edits to bring **Arknights: Endfield** to a near-native macOS gaming experience on Apple Silicon. It uses a custom-patched CrossOver Wine with patches from the `DW-Proton` project to handle the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands.

> **Important:** This project does **NOT** bypass anticheat — it adjusts the crossover environment to allow Endfield's anticheat services to run uninterrupted. You must own a licensed copy of the game, CrossOver, and Apple's Game Porting Toolkit.

---

## System Requirements & Prerequisites

### Hardware

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, M4 Pro, M4 Max, etc.) |
| **RAM** | 16 GB minimum (24 GB+ recommended for smooth gameplay) |
| **Storage** | ~5 GB free for the build tree |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, or Mac mini) — **MacBook Air is not recommended** due to thermal throttling |

> ⚠️ **Intel Macs are not supported.** The patched Wine is x86_64 and requires Rosetta 2 translation on Apple Silicon.

### Software

| Software | Version | Notes |
|----------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Latest | Required for x86_64 translation |
| **CrossOver** | **26.3** specifically | Licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | For build tools |
| **Homebrew** | Latest | For dependency management |
| **Arknights: Endfield** | Licensed copy | From [Gryphline](https://endfield.gryphline.com) |

### Disk Space & Time

- **Build tree:** ~5 GB
- **Build time:** ~20–60 minutes on a 10-core M4; longer on fewer cores (1.5–2.5 hours cold on slower machines)

---

## Installation Methods

### Method 1: Using the Patcher App (Recommended)

The simplest way to get started — no build tools or terminal commands required.

#### Steps

1. **Download the patcher**
  - Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `FineWine Patcher.app` for your system

2. **Run the patcher**
  - Open the downloaded `.dmg` (or `.zip`)
  - Drag `FineWine Patcher.app` to your `Applications` folder
  - Open it (you may need to allow it in System Preferences → Security & Privacy if macOS blocks it)

3. **Configure the patcher**
  - Select your CrossOver installation
  - Choose whether to include GPTK4 (optional, see [graphics-performance.md](graphics-performance.md))
  - Click "Apply"

4. **Create the game bottle**
  - The patcher will guide you through creating a Windows 11 64-bit bottle named "Arknights Endfield"
  - It will automatically configure D3DMetal, DLSS, and MSync

5. **Install the game**
  - Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
  - Open CrossOver → Arknights Endfield → Install Application into Bottle
  - Run the launcher, log in, and let it download the game

6. **Launch the game**
  - Open `CrossOver_Endfield_Patch.app` (the patched version created by the patcher)
  - Select the Arknights Endfield bottle
  - Click **GRYPHLINK**
  - Use the dropdown next to **Start** → **"Launch with DirectX 11"**

> **Note:** The Patcher.app bundles the patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0). See [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer.

---

### Method 2: Scripted Build and Deploy

For users who prefer full control and auditability via shell scripts.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash

# Install Homebrew dependencies

./scripts/build-wine.sh deps

# This installs: bison, mingw-w64, meson, pkg-config, and other build tools

```bash

#### Step 3: Build the Patched Wine

```bash

# One-shot build: deps → fetch → patch → configure → build

./scripts/build-wine.sh all

# Or step by step for better control:

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build
./scripts/build-wine.sh build      # Compile with make
```bash

#### Step 4: Deploy into CrossOver

```bash

# This copies CrossOver.app, swaps in the 3 patched modules,

# re-seals the bundle, and installs it as CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh
```bash

#### Step 5: Create the Game Bottle

```bash

# Creates "Arknights Endfield" bottle with Windows 11 64-bit,

# D3DMetal + DLSS + MSync configured

./scripts/create-bottle.sh
```yaml

#### Step 6: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open `/Applications/CrossOver_Endfield_Patch.app`
3. Select the **Arknights Endfield** bottle
4. Click **Install Application into Bottle**
5. Select the downloaded `GRYPHLINK_<version>.exe`
6. Keep the default install location
7. Log in and let the launcher download the game

#### Step 7: Launch the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh
```bash

Or launch manually:

```bash

# Open the patched CrossOver app from Finder

open /Applications/CrossOver_Endfield_Patch.app

# In CrossOver: select Arknights Endfield bottle → GRYPHLINK

# Dropdown next to Start → "Launch with DirectX 11"

```sql

---

### Method 3: Manual Build and Installation

For users who want to understand or audit every step.

#### Prerequisites Check

```bash

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Verify Xcode CLT

xcode-select --install

# Verify Homebrew

which brew || /bin/bash -c "$(curl -fsSL https://brew.sh)"

# Verify CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Must be 26.3

```bash

#### Step 1: Clone and Prepare

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be >= 3.0, not the macOS system bison 2.3)

which bison

# Should NOT be /usr/bin/bison

```bash

#### Step 3: Build the Patched Wine

```bash

# Build using the script (handles Rosetta arch, toolchain, etc.)

./scripts/build-wine.sh all
```bash

#### Step 4: Manual Swap into CrossOver

```bash

# Copy CrossOver (must be 26.3) — keep the original intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath for D3DMetal to load

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Ad-hoc signature on the swapped ntdll.so

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify before first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 5: Manual Bottle Creation

```bash

# Create bottle using the script

./scripts/create-bottle.sh
```bash

Or manually via CrossOver GUI:
1. Open `CrossOver_Endfield_Patch.app`
2. Click **+** → **Windows 11 64-bit**
3. Name it **Arknights Endfield**
4. Advanced Settings → Graphics → **D3DMetal**
5. DLSS → **On**
6. MSync → **On**

#### Step 6: Install the Game

1. Download Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver: Arknights Endfield → Install Application into Bottle
3. Select the downloaded launcher exe
4. Log in and download the game

#### Step 7: Launch

```bash

# Use the launcher script

./scripts/launch-endfield.sh

# Or manually with DirectX 11

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## Dependency Installation

### Homebrew Dependencies

```bash

# Build tools

brew install bison          # Must be >= 3.0 (system bison is 2.3)
brew install flex
brew install pkg-config
brew install meson

# Cross-compilation

brew install mingw-w64      # Windows cross-compiler

# Graphics & runtime

brew install freetype
brew install gnutls
brew install molten-vk      # Vulkan → Metal translation
brew install sdl2
```bash

### Optional: GPTK4 (Game Porting Toolkit 4)

For the latest D3DMetal 4 translator (macOS 27+ only):

```bash

# Download from Apple Developer

# https://developer.apple.com/games/game-porting-toolkit/

# Mount the DMG and note the volume path

ls /Volumes/

# Point the swap script at the GPTK directory

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or copy to default location for future builds

cp -r "/Volumes/<GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external
```html

> ⚠️ GPTK is evaluation-only software — download it yourself; you may not redistribute it.

---

## Platform-Specific Instructions

### macOS (Primary Platform)

All installation methods above target macOS on Apple Silicon. The key platform-specific considerations:

| Aspect | Detail |
|--------|--------|
| **Architecture** | x86_64 Wine under Rosetta 2 (not native arm64) |
| **Graphics** | D3DMetal (DirectX → Metal) via CrossOver's bundled GPTK |
| **Sync** | MSync (Mach semaphores) |
| **Code Signing** | Ad-hoc signature required after module swap |

#### macOS Version Compatibility

| macOS Version | Recommended Setup |
|---------------|-------------------|
| **macOS 27.0+** | CrossOver 26.3 + optional GPTK4 (D3DMetal 4) |
| **macOS 26.5** | CrossOver 26.3 + bundled D3DMetal 3.0 |
| **macOS 15 (Sequoia)** | CrossOver 26.3 + bundled D3DMetal 3.0 |

### Linux

This project is designed for macOS. Linux users should use the upstream [dw-proton (Dawn Winery)](https://dawn.wine/) project directly, which provides the original patches for Proton on Linux.

### Windows

Not applicable — this is a compatibility layer for running a Windows game on macOS.

---

## Verification Steps

After installation, verify each component works:

### 1. Verify the Patched CrossOver

```bash

# Check that the patched app exists and verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
echo "Exit code: $?"  # Should be 0

# Check Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should report Wine 11.0 (matching CrossOver 26.3)

```bash

### 2. Verify the Bottle

```bash

# Check bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# Should contain:

# CX_GRAPHICS_BACKEND=d3dmetal

# D3DM_ENABLE_METALFX=1

# WINEMSYNC=1

```bash

### 3. Verify the Game Installation

```bash

# Check that the game executable exists in the bottle

ls "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

### 4. Verify the Game Launches

```bash

# Run the launcher script with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Check for successful DX11 initialization

grep "set_graphics_backend using d3dmetal" ~/Library/Logs/CrossOver/*.log

# Should show d3dmetal being used

# Check for the login screen

# The game should reach the login screen without:

# - "driver error 13" (ACE failure)

# - White/blank screen (graphics failure)

# - Stack overflow / collided unwind (protector failure)

```bash

### 5. Verify Performance (Optional)

```bash

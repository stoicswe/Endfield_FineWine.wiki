# Endfield_FineWine — Installation Guide

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This guide covers everything needed to build, deploy, and run the game.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)
3. [Installation Methods](#installation-methods)
4. [Method 1: Using the Patcher.app (Recommended)](#method-1-using-the-patcherapp-recommended)
5. [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
6. [Creating the Game Bottle](#creating-the-game-bottle)
7. [Installing the Game](#installing-the-game)
8. [Running the Game](#running-the-game)
9. [Verification Steps](#verification-steps)
10. [Troubleshooting](#troubleshooting)
11. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. Patches from the `DW-Proton` project have been used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## System Requirements & Prerequisites

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on slower hardware |
| **The Game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher |

### Optional

| Component | Purpose |
|---|---|
| **GPTK4** | Apple's Game Porting Toolkit 4 for best performance (D3DMetal 4) |
| **Xcode (full)** | Required for building the patched MoltenVK (Vulkan renderer) |

---

## Installation Methods

Endfield_FineWine provides two installation paths:

### Method 1: Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). This is a GUI tool that automates the module swap and re-signing process — no developer tools required.

**Best for:** Most users who want the quickest path to running the game.

### Method 2: Manual Build and Installation

For users who want to audit the process, customize the build, or troubleshoot issues.

**Best for:** Developers, tinkerers, and those who need diagnostic access.

---

## Method 1: Using the Patcher.app (Recommended)

### Step 1: Download the Patcher

1. Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine Patcher.app` for Apple Silicon
3. Open the downloaded `.dmg` (or `.zip`) and drag the app to your `Applications` folder

### Step 2: Install CrossOver

If you haven't already:

1. Purchase a CrossOver license at [codeweavers.com](https://www.codeweavers.com/crossover)
2. Download CrossOver **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI)
3. Install it to `/Applications/CrossOver.app`

### Step 3: Run the Patcher

1. Open `FineWine Patcher.app`
2. Follow the on-screen instructions to:
  - Locate your CrossOver installation
  - Swap in the patched Wine modules
  - Re-seal the bundle with an ad-hoc signature
  - Output to `/Applications/CrossOver_Endfield_Patch.app`

### Step 4: Create the Game Bottle

1. Open `CrossOver_Endfield_Patch.app`
2. Create a new bottle:
  - Name: `Arknights Endfield`
  - Windows version: **Windows 11 64-bit**
  - Graphics: **D3DMetal**
  - DLSS: **On**
  - MSync: **On**

### Step 5: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver, select the **Arknights Endfield** bottle
3. Click **Install Application into Bottle**
4. Run the downloaded `GRYPHLINK_<version>.exe`
5. Keep the default install location
6. Log in with your account
7. Let the launcher download the game files

### Step 6: Run the Game

1. Open `CrossOver_Endfield_Patch.app` (not the stock CrossOver app)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the dropdown next to the Start button → **"Launch with DirectX 11"**

---

## Method 2: Manual Build and Installation

### Step 1: Install Dependencies

```bash

# Toolchain

brew install bison meson pkg-config flex mingw-w64

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# For Vulkan renderer (optional, requires full Xcode)

# brew install --cask xcode

```bash

> ⚠️ **The #1 documented failure: `bison`.** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

### Step 2: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Step 3: Build the Patched Wine

```bash

# One-shot build: deps -> fetch -> patch -> configure -> build

./scripts/build-wine.sh all
```bash

Or step by step for better control:

```bash

# Install dependencies

./scripts/build-wine.sh deps

# Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# Configure (64-bit-only, under Rosetta)

./scripts/build-wine.sh configure

# Build

./scripts/build-wine.sh build
```yaml

**Build notes:**
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs)
- We swap only 3 core modules into CrossOver, which already provides everything else
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
- Build target = CrossOver 26.3 source (the release whose `CrossOver.app` is installed)

### Step 4: Deploy into CrossOver

#### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Optionally replaces D3DMetal with GPTK4's version (if `GPTK_DIR` is set)
4. Re-seals the whole bundle with an ad-hoc signature
5. Verifies the signature
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

#### Manual

If you prefer to do it by hand:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

### Step 5: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a bottle named **"Arknights Endfield"** with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS (MetalFX) enabled
- MSync enabled

To re-apply settings to an existing bottle:
```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

### Step 6: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open `CrossOver_Endfield_Patch.app`
3. Select the **Arknights Endfield** bottle
4. Click **Install Application into Bottle**
5. Run the downloaded `GRYPHLINK_<version>.exe`
6. Keep the default install location
7. Log in and let the launcher download the game

Alternatively, via command line:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

---

## Running the Game

### From the Gryphline Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch.app`** — not the stock `CrossOver` app
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the dropdown next to the Start button → **"Launch with DirectX 11"**

> The plain **Start** button uses the game's default Vulkan renderer, which is experimental and needs a newer MoltenVK than CrossOver ships.

### Direct Launch

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Debug Logging

```bash

# Wine errors only (lightweight enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```text

---

## Verification Steps

After installation, verify each stage:

### 1. Verify the Patched App

```bash

# Check the app exists and is signed

ls /Applications/CrossOver_Endfield_Patch.app
codesign -dv /Applications/CrossOver_Endfield_Patch.app

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "OK"
```bash

### 2. Verify the Bottle

```bash

# Check bottle exists

ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/

# Verify graphics settings

grep -E "CX_GRAPHICS_BACKEND|WINEMSYNC|D3DM_ENABLE_METALFX" \
  ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### 3. Verify the Game Installs

```bash

# Check game files exist

ls "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

### 4. Verify the Game Runs

```bash

# Launch and check for the login screen

./scripts/launch-endfield.sh

# Check for successful D3DMetal initialization in logs

grep "set_graphics_backend using d3dmetal" ~/Library/Logs/CrossOver/*.log
```text

### 5. Performance Verification

On the reference M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0):
- **~60 FPS on Medium** at 100% render scale in DirectX 11 mode
- See [docs/performance.md](docs/performance.md) for per-chip targets

---

## Troubleshooting

### Setup & Deployment

| Issue | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | The swap needs a matching Wine ABI. Install CrossOver 26.3. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`. If you edited files by hand: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Binaries killed with exit 137** | Same as above — re-seal the bundle. |
| **ACE "driver error 13" comes back** | The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify the swap paths and that you launched the *patched* app. |
| **Start programs from the CrossOver window** | Not from per-program app stubs in `~/Applications/CrossOver/` — those stubs' signatures don't verify. |
| **GRYPHLINK isn't listed in the bottle** | Re-register shortcuts: `/Applications/CrossOver_Endfield_P

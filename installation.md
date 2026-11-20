# Endfield_FineWine — Installation Guide

**Run Arknights: Endfield on Apple Silicon macOS**

Endfield_FineWine provides two approaches to running Arknights: Endfield on Apple Silicon Macs:

- **FineWine (standalone)** — A menu bar app with its own Wine runtime. No CrossOver or Rosetta 2 required.
- **FineWine Patcher** — Patches a licensed copy of CrossOver 26.3 so the game's protection and ACE anti-cheat run as they do on Windows.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Method 1: FineWine Standalone (Recommended for New Users)](#installation-method-1-finewine-standalone)
4. [Installation Method 2: FineWine Patcher (Recommended for Existing CrossOver Users)](#installation-method-2-finewine-patcher)
5. [Installation Method 3: From Source (Advanced)](#installation-method-3-from-source)
6. [Verification Steps](#verification-steps)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4/M5) | M3 Pro / M4 Pro or higher |
| **macOS** | 15 (Sequoia) | 26+ or newer |
| **RAM** | 16 GB | 24 GB+ |
| **Storage** | 5 GB free | 10 GB free |
| **Rosetta 2** | Required for Patcher method | Required for Patcher method |
| **CrossOver** | Not required for Standalone | 26.3 (licensed) for Patcher method |
| **The Game** | Licensed Arknights: Endfield | Licensed Arknights: Endfield |

> ⚠️ **MacBook Air is not recommended** — no active cooling leads to thermal throttling under sustained load.

---

## Prerequisites

### For FineWine Standalone

No additional prerequisites beyond a compatible Mac and the game.

### For FineWine Patcher

```bash

# 1. Install Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install CrossOver 26.3 (licensed)

# Download from: https://www.codeweavers.com/crossover

```bash

### For Building From Source

```bash

# Required build dependencies via Homebrew

brew install bison flex mingw-w64 meson pkg-config
brew install freetype gnutls molten-vk sdl2
```yaml

---

## Installation Method 1: FineWine Standalone

The standalone app is the simplest path — it includes its own Wine runtime and requires no CrossOver or Rosetta 2.

### Step 1: Download FineWine

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the newest **FineWine** zip file for your Mac
3. Unzip it and move `FineWine.app` to `/Applications`

```bash

# Or download via curl (replace VERSION with the latest tag)

curl -L -o FineWine.zip "https://github.com/stoicswe/Endfield_FineWine/releases/download/VERSION/FineWine.zip"
unzip FineWine.zip
mv FineWine.app /Applications/
```text

### Step 2: Launch FineWine

1. Open `FineWine.app` from `/Applications` or Launchpad
2. FineWine lives in the menu bar; its manager window opens from there
3. Grant any requested permissions (access to files, etc.)

### Step 3: Create a Prefix

1. In the FineWine manager window, click **New Prefix**
2. Choose a profile:
  - **Standard** — general purpose
  - **Arknights: Endfield** — pre-configured for the game
3. Give the prefix a name (e.g., "Endfield")
4. Click **Create**

### Step 4: Install the Game

1. Right-click the prefix in the list
2. Choose **Run Installer…**
3. Select the game's Windows installer (downloaded from [endfield.gryphline.com](https://endfield.gryphline.com))
4. The programs it installs appear in the prefix's list

### Step 5: Launch the Game

1. Start a program from the prefix's program list
2. Or, from the menu bar, select the prefix and choose the game
3. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock

> **Note:** FineWine cannot run 32-bit Windows programs. It installs common 32-bit installers itself and will indicate for others.

---

## Installation Method 2: FineWine Patcher

This method patches a licensed copy of CrossOver 26.3. Your original CrossOver is never modified.

### Step 1: Prepare Your System

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode CLT

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install CrossOver 26.3 (must be licensed)

# Download from https://www.codeweavers.com/crossover

```text

### Step 2: Download FineWine Patcher

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the newest **FineWine Patcher** zip
3. Unzip and move the app to `/Applications`

### Step 3: Automated Setup (Recommended)

1. Open FineWine Patcher
2. Select your licensed CrossOver installation
3. Choose **Automated Setup…**
4. The patcher will:
  - Create the patched copy (`/Applications/CrossOver_Endfield_Patch.app`)
  - Optionally install Apple's GPTK4 / D3DMetal 4 (if you have the DMG)
  - Ask for the Gryphline installer
  - Create the bottle in the patched app
  - Start the installer

> **Important:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it.

### Step 4: Alternative — Manual Setup via Shell

If you prefer command-line deployment:

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 1. Build the patched Wine (~20-60 minutes)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# 4. Install the Gryphline launcher into the bottle

# Use the patched CrossOver app to install the launcher

# 5. Run the game from the patched app

open /Applications/CrossOver_Endfield_Patch.app
```sql

### Step 5: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open `CrossOver_Endfield_Patch.app`
3. Navigate to the **Arknights Endfield** bottle
4. Click **Install Application into Bottle**
5. Select the downloaded Gryphline installer
6. Keep the default install location
7. Log in and let the launcher download the game

### Step 6: Run the Game

1. Start the game from the Gryphline launcher in the **patched** CrossOver app
2. Use **Launch with DirectX 11** from the dropdown next to Start

```bash

# If the launcher window closes immediately, use the direct wine command:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Installation Method 3: From Source (Advanced)

For developers who want to modify the patches or build from the latest source.

### Step 1: Clone and Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Install build dependencies

./scripts/build-wine.sh deps
```bash

### Step 2: Build the Patched Wine

```bash

# One-shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all

# Or step by step for better control

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure for 64-bit only
./scripts/build-wine.sh build      # Compile
```bash

### Step 3: Deploy and Test

```bash

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh

# Launch the game

./scripts/launch-endfield.sh
```text

---

## Verification Steps

After installation, verify everything is working correctly:

### Verify FineWine Standalone

```bash

# Check that FineWine.app is installed

ls /Applications/FineWine.app

# Verify the prefix was created

ls ~/Library/Application\ Support/FineWine/Prefixes/

# Launch a test program (if available)

open /Applications/FineWine.app
```bash

### Verify FineWine Patcher

```bash

# Check that the patched CrossOver exists

ls /Applications/CrossOver_Endfield_Patch.app

# Verify the patched modules are in place

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Verify the bottle exists

ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/

# Check that the patched app verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```sql

### Verify the Game Launches

1. Open the patched CrossOver (or FineWine standalone)
2. Navigate to the game bottle
3. Start the Gryphline launcher
4. Log in with your account
5. Select **Launch with DirectX 11**
6. The game should reach the login screen and render correctly

---

## Troubleshooting

### Setup & Deployment Issues

| Problem | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 specifically — the swapped modules must match the build's Wine 11.0 ABI |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle. Click **Cancel** (not *Move to Trash*) if prompted |
| **ACE "driver error 13" comes back** | Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading; ensure you launched the *patched* app |
| **Clicking a bottle's program opens the stock CrossOver** | Delete the stubs under `~/Applications/CrossOver/…` and recreate the bottle from `CrossOver_Endfield_Patch.app` |
| **A Windows program returns exit code 11** | Run through the patched app's wine from Terminal to see the real error: `"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all` |

### In-Game Graphics Issues

| Problem | Solution |
|---|---|
| **White/blank screen after a game update** | The game reset its renderer to DirectX 12. Run in **DirectX 11** via the launcher's dropdown |
| **DXMT: enabling DLSS turns the scene black** | Use **TAAU** or **AMD FSR3** with CrossOver 26.3's bundled DXMT 0.80 |
| **DXMT turns white after changing resolution** | Use **Fullscreen Window** and avoid changing V-Sync. Restore V-Sync with: `wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f` |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; launch via the Gryphline launcher |
| **High Resolution Mode renders a white screen** | Leave it off in the bottle's Advanced Settings |
| **Vulkan mode: bushes/grass render as odd polygons** | Delete the stale pipeline cache: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |

### Performance Issues

| Problem | Solution |
|---|---|
| **Low FPS on base M-series Macs** | Lower render resolution to 1080p-class, reduce Texture Quality, disable Volumetric Fog/Cloud |
| **Memory pressure freeze (sound plays, picture freezes)** | Force-quit `Endfield.exe`, free memory, relaunch. Close background apps before playing |
| **MacBook Air thermal throttling** | MacBook Air is not recommended — use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) |
| **Stuttering on base M3** | Cap frame rate to 60 FPS, prefer DXMT backend for memory headroom, close background apps |

### General Issues

| Problem | Solution |
|---|---|
| **Black window when starting `Endfield.exe` directly** | Direct launches are not supported. Start the game from the Gryphline launcher |
| **Two copies of the game running** | Quit both and start one — they fight over the same files |
| **GRYPHLINK isn't listed in the bottle** | Re-register shortcuts: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **The launcher never shows a window with D3DMetal** | The patched app may mix D3DMetal 4.0b3's framework with CrossOver's 3.0 DLLs. Use **Repair D3DMetal** in the FineWine Patcher |

### Capture Logs for Bug Reports

```bash

# Capture a debug log from the launcher

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1

# Or use the capture helper script

DEBUG=1 ./scripts/launch-endfield.sh
```html

---

## Related Documentation

| Document | Description |
|---|---|
| [installation.md](docs/installation.md) | Full requirements, building the patched Wine, deploying, creating the bottle, running, debug logging |
| [troubleshooting.md](docs/troubleshooting.md) | Common failures and fixes |
| [graphics-performance.md](docs/graphics-performance.md) | DirectX-11 rule, backend selection, GPT

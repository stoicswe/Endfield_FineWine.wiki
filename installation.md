# Endfield_FineWine Installation Documentation

## Overview

**Endfield_FineWine** is a compatibility solution that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project addresses the "Installs, Will Not Run" status that CodeWeavers assigned to this game on macOS.

### Key Features

- ✅ VMProtect/TenProtect protector support
- ✅ ACE (Anti-Cheat Expert) anti-cheat compatibility
- ✅ Graphics rendering through Apple's D3DMetal
- ✅ Two-stage solution: Stage 1 (protector fix) + Stage 2 (ACE patches)
- ✅ Near-native macOS gaming experience

---

## Quick Start

If you want to get started quickly, here are the recommended approaches:

### Option 1: Use the Patcher.app (Recommended)

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run the patcher and follow the on-screen instructions
3. Mount Apple's GPTK4 DMG if you want enhanced performance
4. Launch the generated `Arknights Endfield.app` to start the game

### Option 2: Manual Build (For Advanced Users)

1. Clone this repository
2. Build the patched Wine using `./scripts/build-wine.sh all`
3. Deploy into CrossOver using `./scripts/swap-into-crossover.sh`
4. Create the bottle and install the game

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) - Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3 licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) |
| **The Game** | Licensed Arknights: Endfield (installed via Gryphline launcher) |

### Recommended Hardware

- **Apple M4 Pro** (MacBook Pro, 12-core, 24 GB) - tested for optimal performance
- **Active cooling** - MacBook Air is OFF-LIMITS (no active cooling)
- **At least 16 GB RAM** - 24 GB+ recommended for best experience

### Disk Space Requirements

- ~5 GB for the build tree
- Build time: ~10-60 minutes depending on CPU cores

---

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

#### Prerequisites

1. Download the latest release from [GitHub releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Install Apple's GPTK4 if desired (optional but recommended for performance)
3. Have your licensed copy of Arknights: Endfield ready

#### Installation Steps

```bash

# Download the latest release

# Extract the patcher and run it

# Follow the GUI instructions to:

# 1. Mount GPTK4 DMG (optional)

# 2. Apply patches to CrossOver

# 3. Create the launcher app

```text

#### What the Patcher Does

- Creates a copy of your CrossOver installation
- Swaps in the three patched Wine modules:
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `x86_64-windows/ntoskrnl.exe` (17 kernel backports)
- Re-seals the bundle with ad-hoc signature
- Creates `Arknights Endfield.app` launcher

### Method 2: Manual Build and Installation

#### Step 1: Clone and Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Install dependencies

brew install bison mingw-w64 meson pkg-config

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 2: Build the Patched Wine

```bash

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine
./scripts/build-wine.sh build      # Build Wine
```bash

#### Step 3: Deploy into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh

# This creates:

# /Applications/CrossOver_Endfield_Patch.app

# /Applications/Arknights_Endfield.app (launcher)

```bash

#### Step 4: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# This sets up:

# - Windows 11 64-bit

# - D3DMetal + DLSS + MSync

# - Ready for game installation

```bash

#### Step 5: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or use command line:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
4. Log in and let the launcher download the game

#### Step 6: Run the Game

```bash

# Double-click the launcher app

open /Applications/Arknights_Endfield.app

# Or launch directly with DX11

./scripts/launch-endfield.sh

# Or use wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Dependencies Installation

### Homebrew Dependencies

```bash

# Required for building Wine

brew install bison mingw-w64 meson pkg-config

# Optional but recommended

brew install freetype gnutls molten-vk sdl2

# For GPTK4 integration

brew install --cask osxfuse  # Required for mounting DMG
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Rosetta 2 Installation

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### CrossOver Installation

1. Download licensed CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Install and accept the license agreement
3. Verify installation:
   ```bash
   /Applications/CrossOver.app/bin/wine --version
```bash

### Game Installation

1. Obtain a licensed copy of Arknights: Endfield
2. Install via the Gryphline launcher within CrossOver
3. Ensure the game is installed in the default location:
```text
   C:/Program Files/GRYPHLINK/games/Arknights Endfield/
```text

---

## Step-by-Step Installation Guide

### Phase 1: Environment Setup

#### 1. Prepare Your Development Environment

```bash

# Create a dedicated directory for the project

mkdir -p ~/dev/endfield_finewine
cd ~/dev/endfield_finewine

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git .
git submodule update --init --recursive
```bash

#### 2. Install System Dependencies

```bash

# On macOS with Homebrew

brew update
brew install bison=3.8 mingw-w64 meson pkg-config

# Verify bison version (critical for build)

bison --version

# Should be >= 3.0, not system /usr/bin/bison (2.3)

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify Rosetta is active

arch -x86_64 uname -m

# Should output: x86_64

```bash

#### 3. Install CrossOver

1. Download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Mount the DMG and install
3. Verify:
   ```bash
   /Applications/CrossOver.app/bin/wine --version
```bash

### Phase 2: Build the Patched Wine

#### 4. Build the Custom Wine

```bash

# Navigate to the scripts directory

cd /path/to/Endfield_FineWine

# Build everything in one go (may take 20-60 minutes)

./scripts/build-wine.sh all

# Or build step by step for debugging

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

#### 5. Verify the Build

```bash

# Check if the patched modules were created

ls -la build/wine-build64/dlls/ntdll/
ls -la build/wine-build64/dlls/kernel32/
ls -la build/wine-build64/dlls/ntoskrnl.exe/

# Verify the patches applied cleanly

git status
```bash

### Phase 3: Deploy into CrossOver

#### 6. Deploy the Patched Wine

```bash

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# This creates:

# /Applications/CrossOver_Endfield_Patch.app

# /Applications/Arknights_Endfield.app

```bash

#### 7. Verify the Deployment

```bash

# Check if the patched app was created

ls -la /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check if the launcher was created

ls -la /Applications/Arknights_Endfield.app
```bash

### Phase 4: Create and Configure the Bottle

#### 8. Create the Bottle

```bash

# Create the bottle with optimal settings

./scripts/create-bottle.sh

# This creates:

# ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/

```bash

#### 9. Install the Game

```bash

# Download the Gryphline launcher

# (Get from https://endfield.gryphline.com)

# Install into the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe

# Follow the on-screen instructions to:

# 1. Choose installation location (keep default)

# 2. Log in with your account

# 3. Let the launcher download the game

```javascript

### Phase 5: Run and Optimize

#### 10. Launch the Game

```bash

# Method A: Double-click the launcher app

open /Applications/Arknights_Endfield.app

# Method B: Use the launch script

./scripts/launch-endfield.sh

# Method C: Direct wine launch

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### 11. Optimize Graphics Settings

```bash

# For best performance, use DXMT with -force-d3d11

# The launcher will automatically use this setting

# Or set graphics backend in CrossOver GUI:

# CrossOver → Arknights Endfield → Advanced Settings → Graphics → DXMT

# Enable MSync and DLSS (MetalFX)

```bash

---

## Verification Steps

### Step 1: Verify the Installation

```bash

# Check if the patched CrossOver is running

ps aux | grep CrossOver_Endfield_Patch

# Check if the game process is running

ps aux | grep Endfield.exe

# Verify the graphics backend

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process
```bash

### Step 2: Test Game Launch

```bash

# Launch the game and check for errors

./scripts/launch-endfield.sh

# Look for these success indicators:

# - "using d3dmetal as the graphics backend" (for D3DMetal)

# - "using dxmt as the graphics backend" (for DXMT)

# - No "unimplemented function" errors

# - Game reaches the login screen

```javascript

### Step 3: Verify ACE Anti-Cheat

```bash

# Check if ACE services are running

ps aux | grep ACE

# Look for these in logs:

# - "ACE-Base64.dll" loaded

# - "ACE-Service64.exe" running

# - No "driver error 13" messages

```bash

### Step 4: Performance Test

```bash

# Run the game for a few minutes to check for stability

./scripts/launch-endfield.sh

# Monitor system resources:

# top -o cpu -n 10

# vm_stat

# iostat -d 1

```text

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

**Problem:** The swap script requires CrossOver 26.3 specifically.

**Solution:**
```bash

# Uninstall current CrossOver

sudo rm -rf /Applications/CrossOver.app

# Install CrossOver 26.3

# Download from codeweavers.com and install version 26.3

```bash

#### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:**
```bash

# Re-run the swap script to re-seal

./scripts/swap-into-crossover.sh

# Or manually re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 3: ACE "driver error 13"

**Problem:** The patched ntdll.so/ntoskrnl.exe aren't loading correctly.

**Solution:**
```bash

# Verify the swap paths

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Re-run the swap script

./scripts/swap-into-crossover.sh
```bash

#### Issue 4: Launcher Opens and Immediately Closes

**Problem:** The Gryphline launcher's Chromium renderer crashes.

**Solution:**
```bash

# Use the direct wine path launcher instead

open /Applications/Arknights_Endfield.app

# Or use the launch script

./scripts/launch-endfield.sh
```bash

#### Issue 5: White/Blank Screen

**Problem:** The game defaults to Vulkan/DX12 which don't work well under CrossOver.

**Solution:**
```bash

# Force DirectX 11 mode

./scripts/launch-endfield.sh

# Or use the launcher's "Launch with DirectX 11" option

```bash

#### Issue 6: Game Stopped Launching After Update

**Problem:** Game update replaced ACE-BASE.sys with ACE-CORE*.sys driver.

**Solution:**
```bash

# The ace-core patches should handle this

# Re-run the swap script to apply latest patches

./scripts/swap-into-crossover.sh
```bash

#### Issue 7: Graphics Performance Issues

**Problem:** Poor graphics performance or artifacts.

**Solution:**
```bash

# Try different graphics backends

# In CrossOver GUI: Settings → Graphics → Try DXMT

# Or use launch script with specific backend

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# For GPTK4 (optional, requires mounting DMG)

# Follow the GPTK4 installation instructions in docs/

```bash

### Advanced Troubleshooting

#### Debug Logging

```bash

# Enable comprehensive debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Or specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/launch-endfield.sh

# Capture failure logs

./scripts/01-capture-failure.sh
```bash

#### Check System Resources

```bash

# Check memory usage

vm_stat
top -l 1 -o mem -n 10 -stats command,mem

# Check GPU usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check swap usage

sysctl vm.swapusage
memory_pressure | tail -1

# Endfield_FineWine Installation Guide

## Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, including:

- VMProtect/TenProtect protector armor fixes
- ACE anti-cheat compatibility (without bypassing)
- Graphics translation from DX11/Vulkan to Apple's D3DMetal
- Rosetta 2 CPU bug fixes

> **Note:** This project does NOT contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself. You must provide your own licensed copies of each component.

## System Requirements

### Hardware

- **Apple Silicon (M-series) Mac** - Intel not supported
- **Actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) - MacBook Air is OFF-LIMITS
- **24 GB+ RAM recommended** for optimal performance
- **macOS 15 (Sequoia) or newer** - tested on 27.0 / 26.5

### Software Prerequisites

- **Rosetta 2** installed: `softwareupdate --install-rosetta --agree-to-license`
- **CrossOver 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew**: [brew.sh](https://brew.sh)
- **Disk space**: ~5 GB for build tree
- **Build time**: ~10-60 minutes depending on hardware

### Optional (for better performance)

- **Apple's Game Porting Toolkit 4** (GPTK4) - optional upgrade for D3DMetal 4
- **Evaluation environment for Windows games DMG** - required for GPTK4 installation

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

The easiest approach is to use the provided patcher app:

1. **Download the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Mount Apple's GPTK4 DMG** if you want to install Apple's Game Porting Toolkit 4
3. **Run the patcher** - it will:
  - Create a copy of CrossOver
  - Apply the three patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
  - Install GPTK4 if requested
  - Re-sign the bundle for macOS compatibility

### Method 2: Manual Build and Installation

#### Step 1: Prerequisites

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# Ensure bison is in PATH (Homebrew version, not system version)

export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify Xcode CLT

xcode-select --install
```bash

#### Step 2: Clone and Build

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (one-shot: deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# This will take ~20-60 minutes depending on your hardware

```bash

**Alternative: Step-by-step build**
```bash

# Step 1: Install dependencies

./scripts/build-wine.sh deps

# Step 2: Download CrossOver Wine source

./scripts/build-wine.sh fetch

# Step 3: Apply patches

./scripts/build-wine.sh apply

# Step 4: Configure (run under Rosetta)

arch -x86_64 ./scripts/build-wine.sh configure

# Step 5: Build

./scripts/build-wine.sh build
```bash

#### Step 3: Deploy into CrossOver

**Scripted deployment (recommended):**
```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# If you have GPTK4 DMG mounted at /Volumes/GPTK4

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual deployment (for auditing):**
```bash

# Copy CrossOver to staging location

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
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

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 4: Create Bottle and Install Game

```bash

# Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# Install the Gryphline launcher into the bottle

# Option A: Using CrossOver GUI

# - Open CrossOver_Endfield_Patch.app

# - Select "Arknights Endfield" bottle

# - Choose "Install Application into Bottle"

# - Point to GRYPHLINK_<version>.exe from ~/Downloads

# Option B: Using command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

## Verification

### Basic Verification

```bash

# Open the patched CrossOver app (NOT the stock one)

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher, select "Arknights Endfield" bottle

# Double-click GRYPHLINK

# Use dropdown next to Start → "Launch with DirectX 11"

```bash

### Debug Logging

```bash

# Light debug logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine call with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg err+all
```bash

### Performance Check

```bash

# Check system resources during gameplay

top -l 1 -o mem -n 10 -stats command,mem
sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

## Troubleshooting

### Common Issues and Solutions

#### 1. "CrossOver.app is version X, expected 26.3"

**Problem:** The swap needs a matching Wine ABI.  
**Solution:** Install CrossOver 26.3 specifically.

#### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.  
**Solution:**
```bash

# Click Cancel (not Move to Trash), then re-run swap-into-crossover.sh

# Or manually re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text

#### 3. ACE "driver error 13" comes back

**Problem:** The patched ntdll.so/ntoskrnl.exe aren't loading.  
**Solution:** Verify swap paths and that you launched the patched app.

#### 4. GRYPHLINK isn't listed in the bottle

**Problem:** Launcher shortcuts weren't registered.  
**Solution:** Re-register them:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/cxmenu" --bottle "Arknights Endfield" --install
```bash

#### 5. White/blank screen after game update

**Problem:** Game reset renderer to Vulkan/DX12, neither works well.  
**Solution:** Run in DirectX 11 mode:
- Use launcher's "Launch with DirectX 11" option
- Or launch with `-force-d3d11`
- Do NOT try to fix by overwriting CrossOver's d3d11/d3d12/dxgi.dll

#### 6. Vulkan mode: screen goes black after FPS/V-Sync change

**Problem:** CrossOver's MoltenVK doesn't survive swapchain recreation.  
**Solution:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

#### 7. Vulkan mode: black screen on teleporting to Snowy Forest

**Problem:** GPU hang that makes macOS kill WindowServer.  
**Solution:** Play that area in DirectX 11, or use patched MoltenVK.

#### 8. High Resolution Mode renders white screen

**Problem:** Known issue with High Resolution Mode.  
**Solution:** Leave it off (see issue #2).

#### 9. Black screen on later launches

**Problem:** Game registry data corruption.  
**Solution:** Delete registry data and log in again:
```bash

# Via CrossOver → Run Command → regedit

HKCU\Software\Gryphline\Endfield
HKCU\Software\Gryphline\sdk_data\...
```bash

### Advanced Troubleshooting

#### Memory-Pressure Freeze (16 GB Macs)

**Problem:** Game freezes while sound continues playing.  
**Solution:**
```bash

# Force-quit, free memory, relaunch

# Warning signs: swap climbing past ~6 GB with free memory near zero

```text

#### Two copies of the game running

**Problem:** Game processes fight over same files.  
**Solution:** Quit both and start one.

#### Something else?

**Solution:** Capture failure log with:
```bash
./scripts/01-capture-failure.sh
```bash

## Related Documentation

### Core Technical Documentation

- **[installation.md](docs/installation.md)** - Detailed installation & setup guide
- **[technical.md](docs/technical.md)** - Technical architecture under the hood
- **[graphics-performance.md](docs/graphics-performance.md)** - Graphics backends and GPTK4 upgrade
- **[troubleshooting.md](docs/troubleshooting.md)** - Common failures and fixes
- **[performance.md](docs/performance.md)** - Hardware specs & real-world performance

### Research & Architecture

- **[01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md)** - ACE anti-cheat specifics
- **[02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md)** - dw-proton ACE patches inventory
- **[03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md)** - CrossOver Wine architecture
- **[04-building-crossover-wine.md](project-information/04-building-crossover-wine.md)** - Building CrossOver Wine from source
- **[05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md)** - Swapping modules into CrossOver
- **[06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md)** - Graphics and GPTK overview
- **[07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md)** - Rosetta 2 detection & Windows spoofing

### Implementation & Results

- **[10-milestone-1-results.md](project-information/10-milestone-1-results.md)** - Milestone 1 diagnostic results
- **[11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md)** - Linux vs macOS execution comparison
- **[12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md)** - Stage 1 protector fault investigation
- **[13-working-solution.md](project-information/13-working-solution.md)** - The working solution (Milestone 2 & 3)
- **[14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md)** - Performance measurements on 16 GB Macs

### Mod Injection Research

- **[mod-injection/README.md](mod-injection/README.md)** - XXMI Launcher / EFMI mod loading research
- **[mod-injection/01-xxmi-efmi-mod-loading.md](mod-injection/01-xxmi-efmi-mod-loading.md)** - How XXMI Launcher / EFMI loads mods
- **[mod-injection/02-wine-dll-loading-and-mod-dlls.md](mod-injection/02-wine-dll-loading-and-mod-dlls.md)** - Wine DLL loading and mod DLLs
- **[mod-injection/03-crossover-backend-landscape.md](mod-injection/03-crossover-backend-landscape.md)** - CrossOver's D3D11 backends
- **[mod-injection/04-dwproton-and-related-patches.md](mod-injection/04-dwproton-and-related-patches.md)** - dwproton: what it has, what it doesn't, and what is reusable
- **[mod-injection/05-known-issues-and-references.md](mod-injection/05-known-issues-and-references.md)** - Known issues, reports and references
- **[mod-injection/06-experiment-plan.md](mod-injection/06-experiment-plan.md)** - Experiment plan (documentation only)
- **[mod-injection/07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md)** - Load ordering: keeping CrossOver's Metal mapping at the bottom of the chain
- **[mod-injection/08-patcher-integration-plan.md](mod-injection/08-patcher-integration-plan.md)** - Integration plan: adding mod-chain support to the patching tools
- **[mod-injection/10-milestone-1-results.md](mod-injection/10-milestone-1-results.md)** - Milestone 1 diagnostic results (mod injection)
- **[mod-injection/11-linux-vs-macos-comparison.md](mod-injection/11-linux-vs-macos-comparison.md)** - Linux vs macOS comparison (mod injection)
- **[mod-injection/12-stage1-protector-fault.md](mod-injection/12-stage1-protector-fault.md)** - Stage 1 protector fault investigation (mod injection)
- **[mod-injection/13-working-solution.md](mod-injection/13-working-solution.md)** - The working solution (mod injection)
- **[mod-injection/14-performance-on-16gb-macs.md](mod-injection/14-performance-on-16gb-macs.md)** - Performance measurements on 16 GB Macs (mod injection)

### Project Information

- **[project-information/README.md](project-information/README.md)** - Project documentation overview
- **[project-information/00-EXECUTIVE-SUMMARY.md](project-information/00-EXECUTIVE-SUMMARY.md)** - Executive summary
- **[project-information/08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md)** - Risks, unknowns, and contradictions
- **[project-information/09-implementation-roadmap.md](project-information/09-implementation-roadmap.md)** - Implementation roadmap
- **[project-information/references.md](project-information/references.md)** - Consolidated references
- **[project-information/13-working-solution.md](project-information/13-working-solution.md)** - The working solution ✅

## Quick Start Summary

```bash

# 1. Clone and build

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create

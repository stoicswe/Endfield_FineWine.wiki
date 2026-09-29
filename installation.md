# Endfield_FineWine Installation Guide

## Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This document provides comprehensive installation instructions for all supported platforms.

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation Methods](#installation-methods)
3. [Platform-Specific Instructions](#platform-specific-instructions)
4. [Dependency Installation](#dependency-installation)
5. [Verification Steps](#verification-steps)
6. [Troubleshooting](#troubleshooting)
7. [Related Documentation](#related-documentation)

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M1/M2/M3/M4 series) |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0 / 26.5) |
| **Rosetta 2** | Required for x86_64 translation |
| **CrossOver** | Version 26.3 (licensed) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | 20-60 minutes (M4 Pro) |

### Recommended Specifications

- **MacBook Pro** (actively cooled) - MacBook Air is OFF-LIMITS due to thermal constraints
- **24 GB RAM** minimum for optimal performance
- **Apple M4 Pro** or better for 60 FPS on Medium settings

---

## Installation Methods

### Method 1: Using Patcher.app (Recommended)

The easiest method uses the pre-built patcher application:

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Mount Apple's GPTK4 DMG if you want the latest D3DMetal:
  - Download from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
  - Mount the "Evaluation environment for Windows games" DMG
3. Run `FineWine Patcher.app` and follow the GUI instructions
4. The patcher will install GPTK4/D3DMetal automatically if the DMG is mounted

### Method 2: Manual Build and Installation

For advanced users who want full control:

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh

# Launch the game

open /Applications/CrossOver_Endfield_Patch.app
```text

---

## Platform-Specific Instructions

### macOS (Apple Silicon)

#### Prerequisites Installation

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

#### Building CrossOver Wine

```bash

# Install build dependencies

brew install bison flex mingw-w64 meson pkg-config

# Clone and build

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (64-bit only, under Rosetta)

./scripts/build-wine.sh all
```bash

#### Deployment

```bash

# Swap modules into CrossOver

./scripts/swap-into-crossover.sh

# Create the Arknights Endfield bottle

./scripts/create-bottle.sh
```bash

### Linux

#### Prerequisites Installation

```bash

# Ubuntu/Debian

sudo apt update
sudo apt install build-essential git wget curl

# Fedora/RHEL

sudo dnf install @development-tools git wget curl

# Arch Linux

sudo pacman -S base-devel git wget curl
```bash

#### Building

```bash

# Clone repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build (Linux uses different script)

./scripts/build-wine.sh all
```text

### Windows

Windows installation is not officially supported. The project focuses on macOS Apple Silicon compatibility.

---

## Dependency Installation

### Core Dependencies

| Dependency | Installation Command |
|------------|---------------------|
| **Git** | `brew install git` (macOS) |
| **Bison** | `brew install bison` (macOS) |
| **Flex** | `brew install flex` (macOS) |
| **MinGW-w64** | `brew install mingw-w64` (macOS) |
| **Meson** | `brew install meson` (macOS) |
| **pkg-config** | `brew install pkg-config` (macOS) |
| **Xcode CLT** | `xcode-select --install` (macOS) |

### CrossOver Installation

1. Purchase and download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Install CrossOver normally
3. Verify installation:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### Apple GPTK4 (Optional but Recommended)

1. Download from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG file
3. Point the build script to the mounted volume:

```bash
GPTK_DIR="/Volumes/Apple Game Porting Toolkit 4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

---

## Verification Steps

### Verify CrossOver Installation

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify it's x86_64 (Rosetta translated)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```bash

Expected output: `Mach-O 64-bit dynamically linked executable, x86_64`

### Verify Build Completion

```bash

# Check if build artifacts exist

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/ntoskrnl.exe
```bash

### Verify Patch Deployment

```bash

# Check if patched app exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Verify Bottle Creation

```bash

# Check if bottle was created

ls -la "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/"
```bash

---

## Troubleshooting

### Common Installation Issues

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you have exactly CrossOver 26.3 installed. The swap requires a matching Wine ABI.

```bash

# Check current version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run the swap script to re-seal the bundle:

```bash

# Remove quarantine and re-sign

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: Build fails with "bison version too old"

**Solution:** Ensure Homebrew's bison is first in PATH:

```bash

# Check bison location

which bison

# Should be /opt/homebrew/bin/bison, NOT /usr/bin/bison

# If wrong, adjust PATH:

export PATH="/opt/homebrew/bin:$PATH"
```bash

#### Issue: "Operation not permitted" when modifying CrossOver

**Solution:** CrossOver must not have been launched yet. If it has been:

```bash

# Remove quarantine first

xattr -drs com.apple.quarantine /Applications/CrossOver.app
```bash

#### Issue: ACE "driver error 13" persists

**Solution:** Verify the patched modules are correctly swapped:

```bash

# Check if patched modules exist

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```text

### Graphics Issues

#### Issue: White/Blank Screen

**Solution:** Launch with DirectX 11 mode:

1. In Gryphline launcher, use "Launch with DirectX 11" from dropdown
2. Or launch with `-force-d3d11` flag

```bash

# Launch script with DX11

./scripts/launch-endfield.sh
```python

#### Issue: Vulkan renderer problems

**Solution:** Use DirectX 11 or update MoltenVK:

```bash

# Delete Vulkan pipeline cache if corrupted

rm "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### Performance Issues

#### Issue: High CPU usage and thermal throttling

**Solution:**
- Use MacBook Pro (not Air) for active cooling
- Close background applications
- Monitor memory usage with `memory_pressure`

```bash

# Check memory pressure

memory_pressure | tail -1

# Check swap usage

sysctl vm.swapusage
```text

---

## Related Documentation

### User Guides

- [Installation & Setup](docs/installation.md) - Complete installation walkthrough
- [Graphics Performance](docs/graphics-performance.md) - D3DMetal, DX11, and Vulkan optimization
- [Troubleshooting](docs/troubleshooting.md) - Detailed problem solutions
- [Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained systems

### Technical Documentation

- [Working Solution](docs/13-working-solution.md) - How the patches work
- [ACE Anti-Cheat Analysis](docs/01-ace-anticheat-and-endfield.md) - Anti-cheat technical details
- [dw-proton Patches](docs/02-dwproton-ace-patches.md) - Patch-level inventory
- [CrossOver Architecture](docs/03-crossover-wine-architecture.md) - Wine on macOS internals
- [Building CrossOver Wine](docs/04-building-crossover-wine.md) - Source compilation guide
- [Swapping into CrossOver](docs/05-swapping-into-crossover.md) - Module deployment details
- [Graphics & GPTK](docs/06-graphics-and-gptk.md) - Graphics backend analysis
- [Rosetta & Spoofing](docs/07-rosetta-and-windows-spoofing.md) - Environment detection

### Scripts Documentation

- [Scripts README](scripts/README.md) - All available scripts and their usage

### Patcher App

- [FineWine Patcher](patcher-app/README.md) - GUI-based patcher documentation

---

## Quick Reference Commands

```bash

# Install prerequisites (macOS)

xcode-select --install
brew install bison flex mingw-w64 meson pkg-config
softwareupdate --install-rosetta --agree-to-license

# Build and deploy

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Launch game

open /Applications/CrossOver_Endfield_Patch.app

# Capture debug logs

CX_LOG=debug ./scripts/launch-endfield.sh
```text

For more detailed information, refer to the comprehensive documentation in the `docs/` directory.

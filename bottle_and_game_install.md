I'll create comprehensive installation documentation for Endfield_FineWine based on the provided project information. Let me organize this into a well-structured markdown document.

```markdown

# Endfield_FineWine Installation Guide

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

## Table of Contents

- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Using the Patcher.app (Recommended)](#using-the-patcherapp-recommended)
  - [Manual Build and Installation](#manual-build-and-installation)
- [Platform-Specific Instructions](#platform-specific-instructions)
- [Dependency Installation](#dependency-installation)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

## Overview

Endfield_FineWine provides compatibility patches for CrossOver Wine to run Arknights: Endfield on Apple Silicon Macs. This project does not bypass anti-cheat but adjusts the Crossover environment to allow Endfield's anti-cheat services to run uninterrupted.

**Important Notes:**
- These patches are provided as-is
- You must own a licensed copy of Arknights: Endfield
- The project does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game

## System Requirements

### Hardware

- **Mac**: Apple Silicon (M-series); Intel is not supported
- **MacBook Air is OFF-LIMITS** (no active cooling)

### Software

- **macOS**: 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **CrossOver**: 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Rosetta 2**: required (`softwareupdate --install-rosetta --agree-to-license`)

### Dependencies

- Xcode CLT / Homebrew
- Disk space: ~5 GB for build tree
- Build time: ~10 min on a 10-core M4, longer on fewer cores

## Installation Methods

### Using the Patcher.app (Recommended)

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run the patcher and select "Automated Setup..."
3. Follow the on-screen instructions to:
  - Create a patched copy of CrossOver
  - Optionally install Apple's GPTK4 / D3DMetal 4
  - Download the Gryphline installer
  - Create the bottle with optimal settings
  - Install the game

### Manual Build and Installation

#### Step 1: Prerequisites Installation

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

#### Step 2: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 3: Build the Patched Wine

```bash

# Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash

# Install dependencies

./scripts/build-wine.sh deps

# Download CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# Apply patches

./scripts/build-wine.sh apply

# Configure the build

./scripts/build-wine.sh configure

# Build

./scripts/build-wine.sh build
```bash

#### Step 4: Deploy into CrossOver

```bash

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

#### Step 5: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

#### Step 6: Install the Game

1. Download the Gryphline installer from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or run from terminal:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

## Platform-Specific Instructions

### macOS (Apple Silicon)

1. Ensure you're running macOS 15 (Sequoia) or newer
2. Install Rosetta 2:
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

3. Follow the manual build steps above

### Windows

Endfield_FineWine is designed for macOS with Apple Silicon. For Windows, use the standard CrossOver installation with the Gryphline launcher.

### Linux

Endfield_FineWine is not designed for Linux. Use the standard Proton or Wine installation with the Gryphline launcher.

## Dependency Installation

### Homebrew Dependencies

```bash
brew install bison mingw-w64 meson pkg-config
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### CrossOver Installation

1. Purchase and download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Install CrossOver normally
3. Ensure CrossOver is updated to version 26.3

## Verification Steps

1. **Verify CrossOver Version:**
```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```bash

2. **Verify Patched CrossOver:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

3. **Verify Bottle Creation:**
```bash
ls ~/Library/Application\ Support/CrossOver/Bottles/
```bash

4. **Verify Game Installation:**
```bash
ls "/Users/$(whoami)/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/Program Files/GRYPHLINK/games/Arknights Endfield/"
```bash

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3.

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`.

#### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

#### Clicking a bottle's program opens the stock CrossOver

CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

#### A Windows program in the patched CrossOver returns `11`

Those two lines are normal wineserver startup output. Run the same program through the patched app's wine from Terminal to see the real error:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash

#### The Gryphline launcher opens and then immediately closes

The launcher's Chromium/QtWebEngine renderer crashes on that GUI path. Start it through the direct wine path:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

#### Game stopped launching after a late-2026 update

The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver. This is fixed by the `ace-core/` patches. See [issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

#### The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154`

This is harmless for gameplay. The kernel component is not actually running, but the user-mode ACE process stays connected.

#### Vulkan mode: logged out after teleporting to Snowy Forest

A GPU hang that makes macOS kill WindowServer. Use DirectX 11 mode instead.

#### Vulkan mode: pipelines fail to compile

Delete the game's pipeline cache:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

#### High Resolution Mode renders a white screen

Leave it off. This is a known issue.

#### Black screen on later launches

Delete the game's registry data and log in again:
```bash

# Use CrossOver → Run Command → regedit

# Delete HKCU\Software\Gryphline\Endfield and related keys

```bash

## Additional Resources

- [Project Website](https://endfield-finewine.web.app)
- [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases)
- [Full Documentation](docs/)
- [Performance Guide](docs/performance.md)
- [Technical Architecture](docs/technical.md)
- [Installation Details](docs/installation.md)
- [Troubleshooting Guide](docs/troubleshooting.md)
- [Mod Injection Research](mod-injection/README.md)

## Running the Game

Once installed, start the game with:
```bash
./scripts/launch-endfield.sh
```bash

Or directly:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

For installation or updates, open the Gryphline launcher from the patched CrossOver's bottle page (**Start**).

## License

- Original project tooling, scripts, documentation, and patcher UI: [GNU GPL-3.0-or-later](LICENSE)
- Patches (`patches/`): modifications to Wine, so they remain [LGPL-2.1-or-later](LICENSE)
- This repo's source does not include Wine, CrossOver, Apple's GPTK, or the game

## Credits

- [dw-proton / Dawn Winery](https://dawn.wine/) — the Linux ACE/Endfield patches
- [CodeWeavers CrossOver](https://www.codeweavers.com/crossover) and the [Wine](https://www.winehq.org/) project
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)
```text

This installation guide provides:

1. Multiple installation methods (Patcher.app and manual build)
2. Complete system requirements and prerequisites
3. Platform-specific instructions (macOS focused, with notes for Windows/Linux)
4. Dependency installation steps
5. Verification steps
6. Comprehensive troubleshooting section covering common issues
7. Clear step-by-step instructions with code examples
8. Links to related documentation

The guide follows best practices with proper heading hierarchy, clear formatting, and comprehensive coverage of the installation process.

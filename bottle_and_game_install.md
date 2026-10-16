# Endfield_FineWine Installation Guide

This document provides comprehensive instructions for installing and configuring Endfield_FineWine to run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine build.

## Table of Contents

- [System Requirements](#system-requirements)
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
  - [Using the Patcher.app (Recommended)](#using-the-patcherapp-recommended)
  - [Manual Build and Installation](#manual-build-and-installation)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [License Information](#license-information)

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series chip); **Int Macs are not supported** |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required (for x86_64 translation) |
| **CrossOver** | **26.3** (licensed version from [CodeWeavers](https://www.codeweavers.com/crossover)) |
| **Development Tools** | Xcode Command Line Tools and Homebrew |
| **Disk Space** | ~5 GB for build tree |
| **Time** | ~10-150 minutes for build (varies by hardware) |

> [!IMPORTANT]
> **MacBook Air models are NOT supported** due to lack of active cooling. Sustained gameplay will cause thermal throttling and performance issues. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

## Prerequisites

Before installing Endfield_FineWine, ensure the following prerequisites are met:

### 1. Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash
> After installation, follow the on-screen instructions to add Homebrew to your PATH.

### 4. Install Required Homebrew Packages

```bash
brew install bison mingw-w64 meson pkg-config
```bash

### 5. Obtain Licensed CrossOver 26.3

1. Purchase a license from [CodeWeavers CrossOver](https://www.codeweavers.com/crossover)
2. Download and install CrossOver 26.3
3. Ensure it's installed in `/Applications/CrossOver.app`

## Installation Methods

### Using the Patcher.app (Recommended)

The easiest installation method is to use the pre-built Patcher.app from the releases page:

1. Go to the [Endfield_FineWine releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest release asset ending in `.zip` (e.g., `Endfield_FineWine-1.2.3.zip`)
3. Extract the ZIP file
4. Drag `FineWine Patcher.app` to your Applications folder
5. Launch the Patcher.app
6. Follow the on-screen instructions:
  - The patcher will automatically detect your CrossOver installation
  - Optionally, you can provide a GPTK4 DMG for enhanced performance
  - The patcher will build the patched Wine, deploy it into CrossOver, create the bottle, and generate a launcher
7. Once complete, double-click the generated `Arknights Endfield.app` to launch the game

> [!NOTE]
> The Patcher.app also ships with `Arknights.Endfield.app.zip` - a double-clickable launcher alias that you can place next to the patched CrossOver app for direct access.

### Manual Build and Installation

For advanced users or those who prefer to build from source:

#### 1. Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2. Build the Patched Wine

```bash

# One-step build (recommended)

./scripts/build-wine.sh all

# Or step-by-step for debugging:

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile Wine
```bash

#### 3. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
- Creates a copy of CrossOver as `CrossOver_Endfield_Patch.app`
- Swaps in the patched Wine modules
- Re-signs the bundle for macOS security
- Creates a double-clickable `Arknights Endfield.app` launcher

#### 4. Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash
This creates a Windows 11 64-bit bottle named "Arknights Endfield" with:
- D3DMetal graphics backend
- DLSS enabled (via MetalFX)
- MSync enabled

#### 5. Install the Game

1. Launch the patched CrossOver: `/Applications/CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Choose "Install Application into Bottle"
4. Install the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
5. Log in and let the launcher download the game

#### 6. Launch the Game

**Option 1: Using the Launcher (Recommended)**
- Double-click the `Arknights Endfield.app` that was created next to your patched CrossOver
- This launches the Gryphline launcher through the direct Wine path (avoids QtWebEngine crashes)

**Option 2: Direct Game Launch**
```bash
./scripts/launch-endfield.sh
```bash
This launches the game directly with `-force-d3d11` flag (bypassing the launcher once installed)

**Option 3: Manual Wine Launch**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Verification Steps

After installation, verify that everything is working correctly:

1. **Check the Patched CrossOver Launches**
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash
   Should show Wine version 11.0 (the base for CrossOver 26.3)

2. **Verify the Bottle Exists**
   ```bash
   ls ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"
```bash
   Should show the bottle directory with `drive_c`, `user.reg`, etc.

3. **Check Graphics Backend**
   In the patched CrossOver interface:
  - Select the "Arknights Endfield" bottle
  - Go to "Bottle" → "Edit Bottle" → "Graphics"
  - Verify backend is set to your preferred option (DXMT recommended)

4. **Launch Test**
  - Double-click `Arknights Endfield.app`
  - Verify the Gryphline launcher opens and stays open
  - Log in and verify the game reaches the main menu

## Troubleshooting

### Common Installation Issues

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Broken code signature after patching
**Solution:**
```bash

# Re-seal the bundle

./scripts/swap-into-crossover.sh

# Or manually:

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```bash

#### "Failed to create bottle" or Bottle Creation Errors

**Cause:** Missing dependencies or permission issues
**Solution:**
```bash

# Ensure you have write permissions to your Bottles directory

chmod -R u+rw ~/Library/Application\ Support/CrossOver/Bottles

# Try creating the bottle with explicit settings

MSYNC=1 BACKEND=dxmt ./scripts/create-bottle.sh
```bash

#### Game Launches to Black/White Screen

**Cause:** Game defaulting to Vulkan/DX12 instead of DX11
**Solution:**
1. Launch via the `Arknights Endfield.app` launcher (not the CrossOver GUI Start button)
2. In the Gryphline launcher, click the dropdown next to "Start" and select "Launch with DirectX 11"
3. Or add `-force-d3d11` to your launch command
4. Verify in-game settings show DirectX 11 is selected

#### Performance Issues or Thermal Throttling

**Cause:** Insufficient cooling or background processes
**Solution:**
1. Close all non-essential applications (browsers, chat apps, etc.)
2. Ensure your Mac is on a hard, flat surface for proper ventilation
3. Consider using a cooling pad for extended sessions
4. Lower in-game graphics settings if needed

#### "ACE driver error 13" or Similar Anti-Cheat Errors

**Cause:** Patched modules not loading correctly
**Solution:**
1. Verify you're launching the patched CrossOver, not the original
2. Check that `./scripts/swap-into-crossover.sh` completed successfully
3. Ensure the patched modules are in place:
   ```bash
   ls "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
   ls "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"
   ls "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Debug Logging

To capture logs for troubleshooting:
```bash

# Light logging (errors only - safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (verbose - may impact performance)

DEBUG=1 ./scripts/launch-endfield.sh

# Or when using wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEDEBUG=+all "$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

Logs will be saved to `~/endfield-debug/<timestamp>/cxlog.txt`

## Related Documentation

- [Usage Instructions](../README.md) - General project information and quick start
- [Graphics Performance](graphics-performance.md) - Details on graphics backends and performance optimization
- [Troubleshooting Guide](troubleshooting.md) - Solutions to common runtime issues
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Specific guidance for memory-constrained systems
- [Technical Architecture](technical.md) - Deep dive into how the compatibility layer works
- [Scripts Reference](../scripts/README.md) - Detailed information about all helper scripts

## License Information

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license) - these are modifications to Wine
- This repository does **not** include or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must provide your own licensed copies of each.

> [!WARNING]
> Running the game in an unsupported configuration may violate its Terms of Service. Use this tool at your own risk. See the [LICENSE](LICENSE) file for complete details.

## Getting Help

If you encounter issues not covered in this documentation:

1. Check the [Troubleshooting Guide](troubleshooting.md)
2. Search existing issues in the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine/issues)
3. Create a new issue with:
  - Your Mac model and macOS version
  - CrossOver version
  - Detailed steps to reproduce the issue
  - Relevant log files (from debug logging)
  - Any error messages exactly as they appear

---

*Last updated: Based on Endfield_FineWine documentation*  
*For the most current information, always refer to the official [GitHub repository](https://github.com/stoicswe/Endfield_FineWine)*

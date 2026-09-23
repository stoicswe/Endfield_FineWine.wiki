# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine enables running **Arknights: Endfield** on Apple Silicon Macs through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility patches to bring the game to a near-native macOS gaming experience by:

- Patching CrossOver's Wine to handle VMProtect/TenProtect protection mechanisms
- Enabling the ACE (Anti-Cheat Expert) anti-cheat to run without interference
- Optimizing DX11/Vulkan translation to Apple's D3DMetal backend

**Important**: This repository contains only patches, scripts, and documentation. You must provide your own licensed copies of:
- Arknights: Endfield (via Gryphline launcher)
- CrossOver 26.2 (from [codeweavers.com](https://www.codeweavers.com/crossover))
- Apple's Game Porting Toolkit (optional, for enhanced performance)

The project does **not** bypass anti-cheat or modify game logic—it adjusts the CrossOver environment to allow Endfield's native anti-cheat services to function properly.

---

## System Requirements

| Component | Requirement | Details |
|-----------|-------------|---------|
| **Mac** | Apple Silicon (M-series) | **Intel Macs are not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2** (specific version required) | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Developer Tools** | Xcode Command Line Tools | Install via: `xcode-select --install` |
| **Package Manager** | Homebrew | [Installation instructions](https://brew.sh) |
| **Disk Space** | ~5 GB | For the build tree |
| **Build Time** | ~20-60 minutes | Depending on your Mac's specifications |
| **Game** | Licensed Arknights: Endfield | Must be installed via Gryphline launcher into a CrossOver bottle |
| **Optional - GPTK4** | Apple Game Porting Toolkit 4 | For best performance (macOS 27+ recommended) |

> **Note**: The patched Wine is an **x86_64 build running under Rosetta 2**—it is **not** a native arm64 Wine build.

---

## Installation Methods

### Method 1: Using the Patcher.app (Recommended Quick Start)

This is the simplest method for most users:

1. **Download the latest Patcher.app**
  - Go to the [Endfield_FineWine releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `Endfield_FineWine_Patcher.zip` asset
  - Extract the zip file

2. **Run the Patcher**
  - Double-click the extracted `Endfield_FineWine_Patcher.app`
  - The patcher will:
    - Verify you have CrossOver 26.2 installed
    - Build the patched Wine components
    - Swap them into a copy of CrossOver
    - Create the Arknights Endfield bottle with optimal settings
    - Launch the patched CrossOver application

3. **Install and Launch the Game**
  - In the patched CrossOver app (`CrossOver_Endfield_Patch.app`):
    - Install the Gryphline launcher into the "Arknights Endfield" bottle
    - Launch GRYPHLINK from the bottle
    - Use the dropdown next to the Start button → **"Launch with DirectX 11"**
    - Log in and enjoy the game!

> **Why this method is recommended**: The Patcher.app handles all code-signing, dependency checks, and configuration automatically, reducing the chance of installation errors.

### Method 2: Manual Build and Installation

For users who want more control or wish to audit the build process:

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config

# Install additional runtime libraries (optional but recommended)

brew install freetype gnutls molten-vk sdl2
```python

> **Important**: Ensure your Homebrew `bison` (version ≥3.0) is ahead of the system bison on your PATH:
> ```bash
> which bison  # Should NOT return /usr/bin/bison
> ```

#### Step 3: Build the Patched Wine

```bash

# One-command build (recommended)

./scripts/build-wine.sh all

# Or build step-by-step for debugging:

./scripts/build-wine.sh deps    # Install dependencies
./scripts/build-wine.sh fetch   # Download Wine source
./scripts/build-wine.sh apply   # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build   # Compile Wine
```bash

#### Step 4: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
1. Creates a copy of your CrossOver 26.2 installation
2. Swaps in the 3 patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. Sets the correct rpath for D3DMetal compatibility
4. Re-seals the bundle with an ad-hoc signature
5. Places the result as `/Applications/CrossOver_Endfield_Patch.app`

#### Step 5: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash
This creates a bottle named "Arknights Endfield" configured with:
- Windows 11 64-bit
- D3DMetal backend
- DLSS enabled
- MSync enabled

#### Step 6: Install the Game

1. Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver_Endfield_Patch.app:
  - Select the "Arknights Endfield" bottle
  - Choose *Install Application into Bottle*
  - Install the GRYPHLINK_<version>.exe you downloaded
  - Accept default installation location
  - Log in and let the launcher download the game

#### Step 7: Launch the Game

**Recommended method** (via launcher):
```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash
Then in the CrossOver interface:
1. Select the "Arknights Endfield" bottle
2. Double-click GRYPHLINK
3. Use the dropdown next to Start → **"Launch with DirectX 11"**

**Alternative method** (direct launch):
```bash
./scripts/launch-endfield.sh
```bash
This script handles:
- wineserver cleanup
- Proper graphics arguments (`-force-d3d11`)
- Optional debug logging

---

## Dependency Installation Details

### Homebrew Packages

The build process requires these specific Homebrew packages:

| Package | Purpose | Installation Command |
|---------|---------|----------------------|
| **bison** | Parser generator (v≥3.0 required) | `brew install bison` |
| **mingw-w64** | Windows cross-compiler | `brew install mingw-w64` |
| **meson** | Build system | `brew install meson` |
| **pkg-config** | Library configuration tool | `brew install pkg-config` |
| **flex** | Lexical analyzer | `brew install flex` (usually pre-installed) |

> **Critical bison note**: Your Homebrew bison must be version 3.0+ and appear before `/usr/bin/bison` in your PATH. Verify with:
> ```bash
> bison --version  # Should show 3.0 or higher
> which bison      # Should NOT show /usr/bin/bison
> ```

### Optional Runtime Libraries

While not strictly required for the build, these libraries improve functionality:
```bash
brew install freetype gnutls molten-vk sdl2
```javascript

### Xcode Command Line Tools

If not already installed:
```bash
xcode-select --install
```bash

### Rosetta 2

Required for running x86_64 Wine on Apple Silicon:
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

---

## Verification Steps

After installation, verify your setup is working correctly:

### 1. Application Launch Verification

- The patched CrossOver app should launch without showing "damaged and can't be opened" errors
- The app icon should show normally in Finder/Dock (not with a prohibition symbol)

### 2. Bottle Creation Verification

- Confirm the "Arknights Endfield" bottle exists in CrossOver
- Verify bottle settings:
  - Graphics Backend: D3DMetal
  - Windows Version: Windows 11
  - DLSS: Enabled
  - MSync: Enabled

### 3. Game Launch Verification

- The Gryphline launcher should start successfully
- Using "Launch with DirectX 11" should reach the login screen (not a white/black screen)
- The game should initialize without immediate crashes

### 4. Graphics Backend Verification

To confirm D3DMetal is being used:
1. Launch the game with debug logging: `DEBUG=light ./scripts/launch-endfield.sh`
2. Check the log for: `using d3dmetal as the graphics backend`
3. Verify you don't see errors like:
  - `wined3d: failed to create device and context` (indicates fallback to wined3d)
  - `Cannot load DXIL conversion library` (indicates DX12/Vulkan fallback issues)

### 5. Anti-Cheat Verification

Successful anti-cheat initialization is indicated by:
- No "driver error 13" messages
- ACE-Service64.exe and ACE-Setup64.exe processes running
- Ability to progress past the login screen into gameplay

---

## Troubleshooting

Refer to [troubleshooting.md](troubleshooting.md) for detailed solutions. Here are common issues and quick fixes:

### Installation Issues

| Problem | Solution |
|---------|----------|
| **"bison version is too old" during configure** | Ensure Homebrew bison is v≥3.0 and first in PATH:<br>`export PATH="/opt/homebrew/bin:$PATH"` |
| **Missing Homebrew packages** | Install required packages:<br>`brew install bison mingw-w64 meson pkg-config` |
| **Xcode CLI tools not found** | Install or reset:<br>`xcode-select --install`<br>`sudo xcode-select --reset` |

### Launch Issues

| Problem | Solution |
|---------|----------|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-seal the application:<br>`./scripts/swap-into-crossover.sh`<br>(This rebuilds and re-signs the patched app) |
| **White/blank screen after launch** | Force DirectX 11 mode:<br>1. In launcher: Use dropdown → "Launch with DirectX 11"<br>2. Or launch with: `./scripts/launch-endfield.sh`<br>3. Avoid the plain "Start" button (uses default Vulkan renderer) |
| **Error 1114: "unityplayer.dll missing or corrupt"** | Launch via Gryphline launcher only:<br>- Do not run `Endfield.exe` directly<br>- The launcher sets up the correct working directory |
| **ACE "driver error 13"** | Verify you're using the patched app:<br>- Launch ONLY from `/Applications/CrossOver_Endfield_Patch.app`<br>- Do not use the stock CrossOver app<br>- Confirm ntoskrnl.exe was properly swapped |

### Performance Issues

| Problem | Solution |
|---------|----------|

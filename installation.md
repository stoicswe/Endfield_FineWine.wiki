# Endfield_FineWine Installation Guide

This document provides comprehensive instructions for installing and running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine build.

## Overview

Endfield_FineWine provides patches to CrossOver Wine that enable Arknights: Endfield to run on Apple Silicon macOS by addressing compatibility issues with the game's anti-cheat system and graphics rendering. This solution does **not** include or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself - you must provide your own licensed copies of these components.

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series chip) - **Intel Macs are not supported** |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **Version 26.3** specifically - licensed version from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Development Tools** | Xcode Command Line Tools (`xcode-select --install`) and [Homebrew](https://brew.sh) |
| **Disk Space** | ~5 GB for build tree |
| **Time** | Build time: ~10-60 minutes depending on hardware |
| **Game** | Licensed copy of Arknights: Endfield (installed via Gryphline launcher) |
| **Optional - GPTK4** | Apple's Game Porting Toolkit 4 for enhanced performance (see [graphics-performance.md](graphics-performance.md)) |

> **⚠️ Important Notes:**
> - MacBook Air models are **not recommended** due to lack of active cooling
> - Performance is CPU + RAM bound, not GPU bound
> - Expect sustained high CPU usage (~90°C temperatures on actively cooled Macs)
> - Unified memory means GPU VRAM allocations compete with system RAM

## Installation Methods

### Method 1: Using Patcher.app (Recommended for Most Users)

The Patcher.app provides a graphical interface to automate the build and installation process.

1. **Download the Patcher.app**
  - Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `Endfield_FineWine.dmg` file
  - Open the DMG and drag `Endfield_FineWine Patcher.app` to your Applications folder

2. **Prepare CrossOver**
  - Ensure you have a licensed copy of CrossOver 26.3 installed in `/Applications/CrossOver.app`
  - Do **not** run CrossOver before patching

3. **Run the Patcher**
  - Launch `Endfield_FineWine Patcher.app` from your Applications folder
  - The patcher will guide you through:
    - Building the patched Wine components
    - Deploying them into a copy of CrossOver
    - Creating the game bottle
    - Installing the Gryphline launcher
  - Optional: To use Apple's GPTK4/D3DMetal:
    - Download the "Evaluation environment for Windows games …" DMG from Apple's developer site
    - Mount the DMG before running the patcher
    - The patcher will detect and use it automatically

4. **Launch the Game**
  - Open `/Applications/CrossOver_Endfield_Patch.app` (NOT the stock CrossOver app)
  - Select the "Arknights Endfield" bottle
  - Double-click GRYPHLINK
  - Use the dropdown next to Start → **"Launch with DirectX 11"**

### Method 2: Manual Installation (For Advanced Users)

For users who prefer command-line control or need to audit the process.

#### Step 1: Install Prerequisites

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to your PATH (if using Apple Silicon)

echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config
```bash

#### Step 2: Enable Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 3: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 4: Build the Patched Wine

You can build all components at once or step-by-step:

**Option A: One-shot build (recommended)**
```bash
./scripts/build-wine.sh all

# This runs: deps → fetch → apply patches → configure → build

# Takes approximately 20-60 minutes

```bash

**Option B: Step-by-step build (for debugging)**
```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure for 64-bit-only build
./scripts/build-wine.sh build      # Compile the Wine components
```bash

#### Step 5: Deploy into CrossOver

**Option A: Scripted deployment (recommended)**
```bash
./scripts/swap-into-crossover.sh

# This will:

# 1. Copy /Applications/CrossOver.app to a staging location

# 2. Swap in the 3 patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)

# 3. Add required rpath to ntdll

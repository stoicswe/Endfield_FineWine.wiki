# Endfield_FineWine Installation Guide

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This guide covers all installation methods, from the user-friendly Patcher.app GUI to the manual source build.

> **⚠️ Important:** This project is **macOS Apple Silicon only**. Intel Macs are not supported.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method 1: Patcher.app (Recommended)](#method-1-patcherapp-recommended)
  - [Method 2: Automated Script Setup](#method-2-automated-script-setup)
  - [Method 3: Manual Build from Source](#method-3-manual-build-from-source)
4. [Post-Installation Setup](#post-installation-setup)
5. [Verification](#verification)
6. [Troubleshooting](#troubleshooting)
7. [Related Documentation](#related-documentation)

---

## System Requirements

### Hardware

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Mac** | Apple Silicon (M1/M2/M3/M4 series) | M4 Pro or better |
| **RAM** | 16 GB | 24 GB+ |
| **Storage** | 15 GB free | 20 GB+ free |
| **Cooling** | Actively cooled Mac required | MacBook Pro, Mac Studio, or Mac mini |

> **⚠️ MacBook Air is OFF-LIMITS** — no active cooling causes severe thermal throttling.

### Software

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **macOS** | 15.0 (Sequoia) | 27.0 (Tahoe) or newer |
| **CrossOver** | 26.3 (licensed) | 26.3 |
| **Rosetta 2** | Required | — |
| **Xcode Command Line Tools** | Required | — |
| **Homebrew** | Required | — |

---

## Prerequisites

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

### 4. Install CrossOver 26.3

Download from [CodeWeavers](https://www.codeweavers.com/crossover) and install. **Version 26.3 is required** — the patched modules must match the Wine 11.0 ABI.

### 5. Install Build Dependencies

```bash
brew install bison flex pkg-config git make
```bash

---

## Installation Methods

### Method 1: Patcher.app (Recommended)

The FineWine Patcher.app provides a graphical interface for the entire installation process.

#### Step 1: Download the Patcher

1. Visit the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine Patcher.app.zip`
3. Extract and move `FineWine Patcher.app` to your Applications folder

#### Step 2: Run Automated Setup

1. Open `FineWine Patcher.app`
2. Select your installed CrossOver 26.3 from the main page
3. Click **Automated Setup…**
4. Follow the prompts:
  - The patcher creates a patched copy of CrossOver
  - Optionally install Apple's GPTK4/D3DMetal (mount the DMG first)
  - Download the Gryphline installer when prompted
  - Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  - The patcher creates the bottle and starts the installer

#### Step 3: Install the Game

1. Log into the Gryphline launcher
2. Download and install Arknights: Endfield
3. Once installed, use `scripts/launch-endfield.sh` to launch the game directly

### Method 2: Automated Script Setup

For users comfortable with the terminal, the automated script performs the same steps as the Patcher.app.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash
./scripts/build-wine.sh all
```bash

This single command handles:
- Installing Homebrew dependencies
- Fetching CrossOver 26.3 Wine source
- Applying all patches
- Configuring and building the patched Wine

> **Build time:** ~10 minutes on a 10-core M4, longer on fewer cores.

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` with the patched modules.

#### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

Creates the "Arknights Endfield" bottle with optimized settings.

#### Step 5: Install the Game

1. Open `CrossOver_Endfield_Patch.app`
2. Use the bottle's **Install Application** feature
3. Download the Gryphline installer from [endfield.gryphline.com](https://endfield.gryphline.com)
4. Install and log in through the launcher

### Method 3: Manual Build from Source

For advanced users who want full control over the build process.

#### Step 1: Clone and Navigate

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash
./scripts/build-wine.sh deps
```bash

#### Step 3: Fetch Wine Source

```bash
./scripts/build-wine.sh fetch
```bash

#### Step 4: Apply Patches

```bash
./scripts/build-wine.sh apply
```bash

#### Step 5: Configure

```bash
./scripts/build-wine.sh configure
```bash

#### Step 6: Build

```bash
./scripts/build-wine.sh build
```bash

#### Step 7: Deploy Manually

```bash

# Copy CrossOver to a new location

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix rpath for D3DMetal loading

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## Post-Installation Setup

### Creating the Bottle

If you haven't already created the bottle during installation:

```bash
./scripts/create-bottle.sh
```bash

**Bottle settings:**
- Windows 11 64-bit
- Graphics backend: D3DMetal or DXMT
- DLSS: Enabled (for D3DMetal) or TAAU/FSR3 (for DXMT)
- MSync: Enabled

### Installing the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Install it into the "Arknights Endfield" bottle
3. Log in and download the game

### Optional: Install GPTK4

For optimal performance:

1. Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG
3. Run:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

---

## Verification

### Verify the Patched App

```bash

# Check the app verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "✅ Signature valid"

# Check the patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### Verify the Bottle

```bash

# Check bottle configuration

cat "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf" | grep -E "CX_GRAPHICS_BACKEND|WINEMSYNC"
```bash

### Test the Game Launch

```bash

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh
```bash

Expected output should show:
- No `KeBugCheckEx` errors
- D3DMetal or DXMT backend initialization
- Game reaching the login screen

---

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

The swap requires a matching Wine ABI. Install CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover).

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`
3. If you edited files manually, re-seal:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### "ACE driver error 13"

Verify the patched modules are loading:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +ntoskrnl,+module,+loaddll --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### White/Blank Screen

The game likely reset to DirectX 12. Fix:
1. Launch via Gryphline launcher
2. Select **"Launch with DirectX 11"** from the dropdown next to Start
3. Or add `-force-d3d11` flag

#### Game Won't Launch After Update

A game update may have reset the renderer. Re-select DirectX 11 in the launcher settings.

#### Launcher Crashes Immediately

The Gryphline launcher's Chromium renderer crashes on the GUI path. Use the direct wine path:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

#### DLSS Black Screen (DXMT)

CrossOver 26.3's bundled DXMT 0.80 has an NGX bug. Use **TAAU** or **AMD FSR3** instead.

#### Memory Pressure on 16 GB Macs

See [Performance on 16 GB Macs](docs/project-information/14-performance-on-16gb-macs.md) for detailed guidance.

### Debug Logging

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all,+ntoskrnl,+module,+loaddll --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Related Documentation

### User Guides

- [Installation & Setup](docs/installation.md) — Full step-by-step installation
- [Graphics & Performance](docs/graphics-performance.md) — Backend selection and optimization
- [Troubleshooting](docs/troubleshooting.md) — Common issues and solutions
- [Performance on 16 GB Macs](docs/project-information/14-performance-on-16gb-macs.md) — Memory-constrained optimization

### Technical Documentation

- [Technical Architecture](docs/technical.md) — Deep dive into the compatibility layer
- [Working Solution](docs/project-information/13-working-solution.md) — The complete fix explained
- [ACE-CORE Regression](docs/project-information/14-ace-core-regression.md) — Late 2026 anti-cheat update analysis
- [Stage 1 Protector Fault](docs/project-information/12-stage1-protector-fault.md) — VMProtect/TenProtect fix
- [dw-proton ACE Patches](docs/project-information/02-dwproton-ace-patches.md) — Anti-cheat patch inventory

### Development

- [Patches README](patches/README.md) — Wine patch inventory and licensing
- [Scripts README](scripts/README.md) — Build and deployment scripts
- [Patcher App README](patcher-app/README.md) — GUI patcher documentation
- [Mod Injection Research](mod-injection/README.md) — XXMI/EFMI modding support

### External Links

- [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases)
- [CodeWeavers CrossOver](https://www.codeweavers.com/crossover)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [Gryphline Launcher](https://endfield.gryphline.com)

---

## License

- **Project tooling, scripts, documentation:** [GNU GPL-3.0-or-later](LICENSE)
- **Wine patches:** [LGPL-2.1-or-later](patches/README.md) (Wine's license)
- **dw-proton patches:** Retain upstream authors' rights

This repository does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must provide your own licensed copies.

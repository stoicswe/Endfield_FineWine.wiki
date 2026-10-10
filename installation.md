# Endfield_FineWine — Installation Guide

> **Run Arknights: Endfield on Apple Silicon macOS** through a custom-patched CrossOver Wine. This guide covers all installation methods, from the one-click GUI patcher to a fully manual build-from-source workflow.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Prerequisites](#prerequisites)
4. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: Automated Script (Quick Start)](#method-2-automated-script-quick-start)
  - [Method 3: Manual Build & Deploy](#method-3-manual-build--deploy)
5. [Post-Installation Setup](#post-installation-setup)
6. [Verification](#verification)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides the compatibility patches needed to run **Arknights: Endfield** on Apple Silicon Macs. It patches CrossOver's Wine to handle:

- **VMProtect/TenProtect** protector layer (`EndfieldBase.dll`)
- **ACE Anti-Cheat** (kernel driver + user-mode components)
- **Graphics translation** (DirectX 11 → Metal via D3DMetal/DXMT)

> **⚠️ Important:** This project does **not** bypass anti-cheat. It adjusts the Wine environment so Endfield's anti-cheat services run uninterrupted, similar to Valve's Proton on Linux.

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon Mac (M1, M2, M3, M4 series) — Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Disk Space** | ~5 GB for build tree + ~10 GB for CrossOver + game |
| **Build Time** | ~20–60 minutes on Apple Silicon |

> **⚠️ MacBook Air Warning:** Not recommended due to lack of active cooling. Expect severe thermal throttling.

---

## Prerequisites

### 1. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 2. Install Homebrew (Apple Silicon)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 3. Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 4. Install CrossOver 26.3

Download from [codeweavers.com](https://www.codeweavers.com/crossover) and install. Verify the version:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### 5. Install Build Dependencies

```bash
brew install bison flex pkg-config git make
```bash

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

The easiest way to get started — a GUI application that handles everything.

#### Step 1: Download the Latest Release

Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and download the latest `FineWine_Patcher.app.zip`.

#### Step 2: Extract and Launch

```bash
cd ~/Downloads
unzip FineWine_Patcher.app.zip
open FineWine_Patcher.app
```bash

#### Step 3: Follow the GUI Wizard

1. **Select CrossOver**: The patcher will detect your installed CrossOver 26.3.
2. **Optional GPTK4**: If you have Apple's Game Porting Toolkit 4 DMG mounted, the patcher can install D3DMetal 4 automatically.
3. **Apply Patches**: Click "Patch" — the app will:
  - Copy CrossOver to `/Applications/CrossOver_Endfield_Patch.app`
  - Swap in the 3 patched Wine modules
  - Re-seal the bundle with an ad-hoc signature
  - Optionally install GPTK4

#### Step 4: Create the Bottle

After patching, the patcher can automatically create the "Arknights Endfield" bottle with the correct settings (D3DMetal + DLSS + MSync).

---

### Method 2: Automated Script (Quick Start)

For users comfortable with the terminal, this method automates the full build and deployment.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash
./scripts/build-wine.sh all
```bash

This single command will:
- Install Homebrew dependencies
- Download CrossOver 26.3 Wine source
- Apply all 24 patches
- Configure and build a 64-bit-only Wine

> **⏱️ Build time:** ~20–60 minutes depending on your Mac's specifications.

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` with the patched modules.

#### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

Creates the "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal backend
- DLSS (MetalFX) enabled
- MSync enabled

#### Step 5: Install the Game

1. Open `CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Install the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
4. Log in and download the game

#### Step 6: Launch the Game

```bash
./scripts/launch-endfield.sh
```bash

Or use the Gryphline launcher's **"Launch with DirectX 11"** option (dropdown next to Start button).

---

### Method 3: Manual Build & Deploy

For advanced users who want full control over the process.

#### Step 1: Clone and Enter Directory

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash
./scripts/build-wine.sh deps
```bash

#### Step 3: Fetch and Prepare Source

```bash
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
```bash

#### Step 4: Configure and Build

```bash
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

#### Step 5: Manual Module Swap

```bash

# Copy CrossOver to a new location

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (backup originals)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix rpath for D3DMetal loading

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 6: Create Bottle and Install Game

Follow the same steps as Method 2, Step 4–6.

---

## Post-Installation Setup

### Graphics Backend Configuration

1. Open `CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Go to **Advanced Settings → Graphics**
4. Set:
  - **Graphics Backend**: D3DMetal
  - **DLSS (MetalFX)**: On
  - **MSync**: On

### Launch Options

Always launch the game in **DirectX 11 mode**:

- **Via Gryphline Launcher**: Use the dropdown next to Start → "Launch with DirectX 11"
- **Via script**: `./scripts/launch-endfield.sh` (automatically adds `-force-d3d11`)
- **Manual**: Add `-force-d3d11` to the game's launch arguments

> **⚠️ Do NOT enable NVIDIA DLSS** in-game — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

### Optional: Install GPTK4

For best performance (120 FPS, ~50% less RAM):

1. Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/downloads/)
2. Mount the DMG
3. Run:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

---

## Verification

### 1. Verify the Patched App

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "✅ Signature valid"
```bash

### 2. Verify the Bottle

```bash
cat "~/Library/Application Support/Crossover/Bottles/Arknights Endfield/cxbottle.conf" | grep -E "CX_GRAPHICS_BACKEND|WINEMSYNC"
```bash

Expected output:
```bash
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
```text

### 3. Verify Game Launch

Launch the game and check for:
- ✅ Login screen renders correctly
- ✅ No "driver error 13" from ACE
- ✅ Smooth gameplay at 60+ FPS (M4 Pro)

### 4. Check Debug Logs

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

Look for:
```bash
set_graphics_backend using d3dmetal as the graphics backend
```text

---

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

The swap requires a matching Wine ABI. Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run:

```bash
./scripts/swap-into-crossover.sh
```bash

If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### "ACE driver error 13"

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify:
1. You launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver
2. The swap paths are correct
3. Re-run `./scripts/swap-into-crossover.sh`

#### White / Blank Screen

The game shipped an update that reset its renderer to Vulkan or DirectX 12. **Fix: run in DirectX 11 mode**:
- Use the launcher's **"Launch with DirectX 11"** (dropdown next to Start)
- Or add `-force-d3d11` to launch arguments

#### Black Screen After Enabling DLSS

Do NOT enable NVIDIA DLSS in graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

#### Vulkan Mode: Black Screen After FPS/V-Sync Change

CrossOver's MoltenVK doesn't survive swapchain recreation. Stop the game:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

Then install MoltenVK 1.4.2 or the patched version.

#### "unityplayer.dll missing or corrupt" (Error 1114)

A DLL-init failure, usually from swapping graphics DLLs. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` and launch via the Gryphline launcher.

#### Memory-Pressure Freeze on 16 GB Macs

See [14-performance-on-16gb-macs.md](docs/project-information/14-performance-on-16gb-macs.md) for detailed guidance. Key tips:
- Quit all background apps before launching
- Use `-force-d3d11`
- Set in-game resolution to 1080p or use 70-80% render scale
- Enable MSync in bottle settings

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Technical Architecture](docs/project-information/technical.md) | Deep dive into the two Rosetta 2 bug fixes, anti-cheat port, and graphics translation |
| [Performance Guide](docs/project-information/performance.md) | Hardware specs, FPS targets, thermal behavior, and optimization tips |
| [Troubleshooting Guide](docs/project-information/troubleshooting.md) | Comprehensive troubleshooting for all common issues |
| [Graphics Performance](docs/project-information/graphics-performance.md) | Backend selection, GPTK4 installation, and Vulkan renderer notes |
| [16 GB Mac Performance](docs/project-information/14-performance-on-16gb-macs.md) | Detailed performance analysis for memory-constrained Macs |
| [Mod Injection Research](docs/mod-injection/README.md) | Research on XXMI Launcher / EFMI mod loading compatibility |
| [Project References](docs/project-information/references.md) | Consolidated list of all sources and references |

---

## License

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches:** LGPL-2.1-or-later (Wine's license)
- **dw-proton patches:** Retain upstream authors' rights

This project does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you must provide your own licensed copies.

---

## Support

- **GitHub Issues**: [Report bugs](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Community**: Join the discussion on the project's Discord or community forums
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md)

# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides patches to CrossOver's Wine, plus scripts and documentation to build and deploy them.

> **⚠️ Important**: This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must bring your own licensed copies of each. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.

---

## System Requirements

### Hardware

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series) — **Intel Macs not supported** |
| **RAM** | 16 GB minimum (24 GB+ recommended for optimal performance) |
| **Storage** | ~5 GB for build tree + game installation space |
| **Cooling** | **Active cooling required** — MacBook Air is **not recommended** |

### Software

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Game** | Arknights: Endfield | Licensed copy via Gryphline launcher |

### Performance Expectations

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M3 (base, 8-core, 24 GB) | Custom, D3DMetal or DXMT, cap 60 FPS | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended — GUI)

The easiest way to get started. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

#### Steps

1. **Download** the latest `FineWine Patcher.app` from [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

2. **Launch** the patcher application

3. **Choose your installation mode**:
  - **Create Patched Copy…** — Creates the patched CrossOver app only (with progress window)
  - **Automated Setup…** — Full fresh install: creates patched copy, optionally installs GPTK4/D3DMetal 4, creates bottle, starts Gryphline installer

4. **Follow the guided workflow**:
  - Select your CrossOver 26.3 installation
  - Optionally mount Apple's "Evaluation environment for Windows games 4.x" DMG for GPTK4
  - Download the Gryphline installer from [endfield.gryphline.com](https://endfield.gryphline.com)
  - Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  - Create bottle and install the launcher

5. **Launch the game** using `scripts/launch-endfield.sh` or the direct wine command (see [Running the Game](#running-the-game))

> **Note**: GPTK4 is optional for DXMT. It upgrades the separate D3DMetal backend but does not affect DXMT rendering.

---

### Method 2: Manual Build and Installation (Advanced)

For users who want full control, auditability, or to contribute to the project.

#### Prerequisites Installation

```bash

# Install Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex
```bash

#### Clone and Build

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

# Takes ~20-60 minutes depending on hardware

./scripts/build-wine.sh all
```bash

**Or build step-by-step** (useful for debugging):

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build under Rosetta
./scripts/build-wine.sh build      # Compile (make -j)
```bash

#### Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Optional: Install GPTK4/D3DMetal 4 for better performance

# Mount Apple's "Evaluation environment for Windows games 4.x" DMG first

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` with the patched modules.

#### Manual Deployment (Audit-Friendly)

If you prefer to understand every step:

```bash

# Copy CrossOver (must be 26.3) to preserve original

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (backups created automatically)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for D3DMetal loading

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle (critical — do not just strip signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```javascript

| Patched Module | Contains |
|----------------|----------|
| `ntdll.so` | Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 backported NT kernel functions |

---

### Method 3: CXPatcher / Procyon (Alternative GUI)

For graphics-only patching (D3DMetal/GPTK integration), then apply FineWine patches:

1. Download [CXPatcher](https://github.com/italomandara/CXPatcher) or [Procyon](https://github.com/italomandara/Procyon)
2. Drag your CrossOver.app into the tool
3. Enable "Integrate D3DMetal (GPTK)" and point to your GPTK DMG
4. Run `./scripts/swap-into-crossover.sh` on the CXPatcher/Procyon output to add anti-cheat patches

---

## Post-Installation: Create Bottle & Install Game

> **⚠️ Critical**: Create the bottle **with the patched app, after patching**. CrossOver stamps every program launcher with the creating app's bundle identifier. A bottle created in stock CrossOver will keep opening stock CrossOver.

### Automated (via Patcher.app)

The Patcher's **Automated Setup…** handles this entirely.

### Manual

```bash

# Create the bottle with correct settings

./scripts/create-bottle.sh

# Creates "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

```javascript

Then install the Gryphline launcher:

1. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver_Endfield_Patch.app → **Arknights Endfield** bottle → **Install Application into Bottle**
3. Select the downloaded `GRYPHLINK_*.exe`
4. Keep default install location
5. Log in and let the launcher download the game

**To re-apply settings to existing bottle**:
```bash
UPDATE=1 ./scripts/create-bottle.sh
```javascript

**If launcher crashes with MSync enabled**:
```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

---

## Running the Game

The Gryphline launcher is only needed for installation and updates. Once installed, launch the game directly:

### Using the Launch Script (Recommended)

```bash

# Easy launcher with wineserver cleanup, graphics args, debug logging

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (lightweight)
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log (heavy)
```bash

### Direct Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### To Install/Update the Game (Launcher)

```bash

# If launcher crashes from GUI, use direct wine path:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Note**: The launcher's Chromium/QtWebEngine renderer crashes on the GUI Start button path. This is unrelated to ACE fixes. Use the direct wine command above or `scripts/launch-endfield.sh` to bypass the launcher entirely.

---

## Verification Steps

### 1. Verify Patched App Signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "valid on disk" and "satisfies its Designated Requirement"

```bash

### 2. Verify Bottle Configuration

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should show:

# "CX_GRAPHICS_BACKEND" = "d3dmetal"

# "DXMT_ENABLE_NVEXT" = "1"

# "WINEMSYNC" = "1"

```bash

### 3. Test Launch

```bash

# Quick test — should reach login screen

./scripts/launch-endfield.sh
```bash

### 4. Verify Graphics Backend

In-game, check that the renderer is **DirectX 11** (not Vulkan/DX12):
- Launcher dropdown next to Start → **Launch with DirectX 11**
- Or verify `-force-d3d11` in launch command

### 5. Check Performance

- Expected: 120 FPS on M4 Pro (Max settings, DXMT + TAAU)
- Monitor thermals: ~90°C sustained is normal
- RAM usage: 8–12 GB on DXMT, ~16 GB on D3DMetal

---

## Platform-Specific Notes

### macOS (Apple Silicon Only)

- **Intel Macs**: Not supported — the patched Wine is x86_64 and requires Rosetta 2
- **macOS 15+**: Required for AVX2 support via Rosetta 2
- **macOS 27+**: Required for GPTK4/D3DMetal 4 (optional but recommended)
- **App Management**: macOS may block modifications to launched apps. Use the scripted `swap-into-crossover.sh` which stages a fresh copy.

### Windows / Linux

**Not applicable** — This project is specifically for running the Windows version of Arknights: Endfield on **Apple Silicon macOS** via CrossOver. The patches target macOS-specific Rosetta 2 behaviors and CrossOver's macOS Wine build.

---

## Dependency Installation Details

### Homebrew Packages

```bash

# Core build tools

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (usually auto-installed as dependencies)

brew install freetype gnutls molten-vk sdl2

# Optional: For Vulkan renderer support

brew install glslang
```text

### CrossOver 26.3

- Purchase and download from [codeweavers.com](https://www.codeweavers.com/crossover)
- Install normally to `/Applications/CrossOver.app`
- **Must be version 26.3** — the patched modules must match the Wine 11.0 ABI

### Apple Game Porting Toolkit 4 (Optional)

1. Sign in at [developer.apple.com/download/all/?q=game%20porting%20toolkit](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
2. Download **"Evaluation environment for Windows games 4.x"** DMG
3. Mount the DMG
4. Point `GPTK_DIR` to `/Volumes/<volume>/redist/lib/external` during swap

---

## Troubleshooting Common Issues

### Setup & Deployment

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 specifically. The swapped modules must match the Wine 11.0 ABI. |
| **"CrossOver_Endfield_Patch is damaged"** / Exit 137 | The bundle seal is broken. Click **Cancel**, then re-run `./scripts/swap-into-crossover.sh` which re-seals it. |
| **ACE "driver error 13" returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading. Verify swap paths and that you launched the **patched** app. |
| **Bottle launcher opens stock CrossOver** | CrossOver bakes the creating app's bundle ID into launchers. Delete `~/Applications/CrossOver/…` stubs and recreate from `CrossOver_Endfield_Patch.app`. |
| **Launcher returns status 11 with only `msync:` lines** | Status 11 = SIGSEGV. Run via Terminal to see real error: `"$CXR/bin/wine" --bott

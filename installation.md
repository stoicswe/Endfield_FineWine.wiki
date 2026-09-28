# Endfield_FineWine Installation Documentation

**Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine**

---

## Table of Contents

- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Method 1: Pre-built Patcher.app (Recommended)](#method-1-pre-built-patcherapp-recommended)
  - [Method 2: Manual Build from Source](#method-2-manual-build-from-source)
  - [Method 3: FineWine Patcher.app GUI](#method-3-finewine-patcherapp-gui)
- [Post-Installation Setup](#post-installation-setup)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides the necessary compatibility patches to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This project:

- Patches CrossOver's Wine to handle VMProtect/TenProtect armor and ACE anti-cheat
- Optimizes DirectX 11/Vulkan → Apple D3DMetal translation
- Does **NOT** bypass anti-cheat — adjusts the environment to allow ACE services to run uninterrupted
- Requires you to own licensed copies of CrossOver, the game, and optionally Apple's Game Porting Toolkit

> **Important**: This is compatibility work (same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.

---

## System Requirements

### Hardware

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series) — **Intel Macs NOT supported** |
| **Cooling** | Active cooling required — **MacBook Air is OFF-LIMITS** |
| **RAM** | 16 GB minimum (24 GB+ recommended for Medium settings) |
| **Disk Space** | ~5 GB for build tree + game installation |

### Software

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | Licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon `/opt/homebrew`) |
| **Game** | Arknights: Endfield | Installed via Gryphline launcher |
| **GPTK 4** | Optional | For best performance — see [Graphics Guide](docs/graphics-performance.md) |

### Performance Expectations

| Mac Tier | Settings | Expected FPS |
|----------|----------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Medium, 100% render scale | ~60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Low / Very Low | 30–45 FPS |
| MacBook Air (any chip) | ❌ Not recommended | — |

> ⚠️ **Thermals**: Expect ~90°C on sustained loads. Performance is CPU + RAM bound, not GPU.

---

## Installation Methods

### Method 1: Pre-built Patcher.app (Recommended)

The fastest way to get started — download the pre-built patcher from GitHub Releases.

#### Steps

1. **Download the latest release**
  - Go to [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download `FineWine_Patcher.app.zip` from the latest release

2. **Extract and run**
   ```bash
   unzip FineWine_Patcher.app.zip
   open FineWine_Patcher.app
```bash

3. **Follow the GUI wizard**
  - Select your CrossOver 26.3 installation
  - Choose whether to integrate GPTK 4 (optional)
  - Click "Patch" — creates `/Applications/CrossOver_Endfield_Patch.app`

4. **Proceed to [Post-Installation Setup](#post-installation-setup)**

---

### Method 2: Manual Build from Source

For users who want to audit the build or customize patches.

#### Prerequisites Installation

```bash

# Install Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Note: bison >= 3.0 required — ensure it's first in PATH

echo 'export PATH="$(brew --prefix bison)/bin:$PATH"' >> ~/.zprofile
source ~/.zprofile
```bash

#### Clone and Build

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

# Takes ~20-60 minutes on M-series Macs

./scripts/build-wine.sh all
```bash

#### Step-by-Step Build (for debugging)

```bash

# 1. Install build dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified clean apply)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only build under Rosetta

./scripts/build-wine.sh configure

# 5. Build (parallel jobs = CPU cores)

./scripts/build-wine.sh build
```bash

#### Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Or manual deployment (see [Manual Deploy](#manual-deployment) below)

```bash

#### Manual Deployment

If you prefer to understand/audit each step:

```bash

# Copy CrossOver 26.3 (must be exact version)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (backups created as .cxorig)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for D3DMetal loading

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle (CRITICAL: don't just strip signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

| Patched Module | Contains |
|----------------|----------|
| `ntdll.so` | Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports for ACE |

---

### Method 3: FineWine Patcher.app GUI

A native SwiftUI application that performs the module swap and re-sealing without developer tools.

#### Building the Patcher App

```bash
cd patcher-app

# Requires Xcode 15+ and Swift Package Manager

swift build -c release

# Output: .build/release/FineWine_Patcher.app

```text

#### Using the Patcher App

1. Open `FineWine_Patcher.app`
2. Drag your `/Applications/CrossOver.app` into the window
3. (Optional) Point to GPTK 4 `redist/lib/external` folder
4. Click **"Create Patched CrossOver"**
5. Result: `/Applications/CrossOver_Endfield_Patch.app`

> See [patcher-app/README.md](../patcher-app/README.md) for details and source offer.

---

## Post-Installation Setup

### 1. Create the Game Bottle

```bash

# Creates "Arknights Endfield" bottle: Win11 64-bit, D3DMetal + DLSS + MSync

./scripts/create-bottle.sh
```bash

**Or manually via CrossOver GUI:**
1. Open `CrossOver_Endfield_Patch.app`
2. Create new bottle: **Windows 11 64-bit**, name: `Arknights Endfield`
3. Advanced Settings → Graphics: **D3DMetal**
4. Enable: **DLSS (MetalFX)** and **MSync**
5. Disable: **High Resolution Mode** (causes white screen)

### 2. Install Gryphline Launcher

```bash

# Download Windows launcher from https://endfield.gryphline.com

# Then install into the bottle:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

Or use CrossOver GUI: **Bottle → Install Application** → select the downloaded `.exe`

### 3. Launch the Game

**Via Gryphline Launcher (Recommended):**
1. Open `CrossOver_Endfield_Patch.app` (NOT stock CrossOver)
2. Select **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. In launcher: **Dropdown next to Start → "Launch with DirectX 11"**

**Direct Launch (with debug logging):**
```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Or direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> ⚠️ **Always use "Launch with DirectX 11"** — the plain Start button uses Vulkan (experimental, needs newer MoltenVK).

---

## Verification Steps

### 1. Verify Patched CrossOver

```bash

# Check bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "valid on disk" and "satisfies its Designated Requirement"

# Verify patched modules exist

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### 2. Verify Bottle Configuration

```bash

# Check bottle settings

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should contain:

# CX_GRAPHICS_BACKEND=d3dmetal

# D3DM_ENABLE_METALFX=1

# WINEMSYNC=1

```bash

### 3. Test Launch

```bash

# Quick test — should reach login screen

./scripts/launch-endfield.sh
```bash

**Success indicators:**
- ✅ Game window opens
- ✅ "Launch with DirectX 11" works
- ✅ Login screen renders (no white/black screen)
- ✅ No "driver error 13" from ACE

### 4. Graphics Backend Verification

In game logs (`~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/.../Player.log`):
```bash
Using d3dmetal as the graphics backend
```bash
Or run with debug:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Look for: "set_graphics_backend using d3dmetal as the graphics backend"

```bash

---

## Troubleshooting

### Setup & Deployment Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly. The swap requires matching Wine ABI. |
| **"CrossOver_Endfield_Patch is damaged" / Exit 137** | Signature seal broken. Click **Cancel** (not Move to Trash), re-run `./scripts/swap-into-crossover.sh` which re-seals. If manual: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13" returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading. Verify swap paths and that you launched the **patched** app. |
| **GRYPHLINK not listed in bottle** | Shortcuts not registered. Run: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **Launch from Spotlight/Launchpad fails** | CrossOver stubs in `~/Applications/CrossOver/` have broken signatures. **Always launch from CrossOver_Endfield_Patch.app window**. |

### In-Game Graphics Issues

| Issue | Solution |
|-------|----------|
| **White/blank screen after game update** | Game reset renderer to Vulkan/DX12. **Fix: Use "Launch with DirectX 11"** in launcher dropdown, or add `-force-d3d11`. Do NOT overwrite `d3d11/d3d12/dxgi.dll` with GPTK copies — breaks `unityplayer.dll` (error 1114). |
| **Vulkan: Black screen after FPS/V-Sync change** | CrossOver's MoltenVK 1.2.10 has swapchain bug. Install MoltenVK 1.4.2+ or use patched version. Or play in DirectX 11. |
| **Vulkan: Logged out after teleporting to Snowy Forest** | GPU hang kills WindowServer. Use patched MoltenVK or play that area in DirectX 11. |
| **`unityplayer.dll` error 1114** | DLL init failure from swapped graphics DLLs or direct launch without launcher's working directory. Restore

# Endfield_FineWine Installation Guide

Complete installation documentation for running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine.

---

## 📋 Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation Methods Overview](#installation-methods-overview)
3. [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
4. [Method 2: Manual Build & Deployment](#method-2-manual-build--deployment)
5. [Method 3: NotProton/Steam Integration](#method-3-notprotonsteam-integration)
6. [Post-Installation Setup](#post-installation-setup)
7. [Verification Steps](#verification-steps)
8. [Troubleshooting](#troubleshooting)
9. [Related Documentation](#related-documentation)

---

## 🖥️ System Requirements

### Hardware

| Requirement | Specification |
|-------------|---------------|
| **Architecture** | Apple Silicon (M-series: M1/M2/M3/M4) — **Intel not supported** |
| **Memory** | 16 GB minimum, 24 GB+ recommended |
| **Cooling** | **Active cooling required** — MacBook Air is **not supported** (thermal throttling) |
| **Storage** | ~15 GB free (5 GB build + game + bottles) |

### Software

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 & 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) — must match Wine 11.0 ABI |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon `/opt/homebrew`) |
| **Game License** | Owned copy | Arknights: Endfield via Gryphline launcher |

### Dependency Packages (Homebrew)

```bash
brew install bison mingw-w64 meson pkg-config git

# bison ≥ 3.0 required (system bison is 2.3)

export PATH="$(brew --prefix bison)/bin:$PATH"
```bash

---

## 🚀 Installation Methods Overview

| Method | Difficulty | Time | Best For |
|--------|------------|------|----------|
| **FineWine Patcher.app** | ⭐ Easy | 10–20 min | Most users; GUI-driven, automated |
| **Manual Build** | ⭐⭐⭐ Advanced | 30–90 min | Developers, auditors, custom patches |
| **NotProton/Steam** | ⭐⭐ Intermediate | 15–30 min | Steam Deck/Steam Play users |

> **⚠️ Critical:** Patch CrossOver **first**, then create the bottle. CrossOver stamps launchers with the creating app's bundle ID — a bottle created in stock CrossOver will always launch stock CrossOver.

---

## 🎯 Method 1: FineWine Patcher.app (Recommended)

The easiest way — a native macOS GUI that handles everything.

### 1. Download the Patcher

- Go to [Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- Download the latest `FineWine Patcher.app.zip`
- Unzip and move to `/Applications` (or run from anywhere)

### 2. Run Automated Setup

1. Launch **FineWine Patcher.app**
2. Select your **CrossOver 26.3.app** on the main page
3. Click **Automated Setup…**
4. The patcher will:
  - ✅ Create a patched CrossOver copy (`CrossOver_Endfield_Patch.app`)
  - ✅ Optionally install **GPTK4 / D3DMetal 4** (mount Apple's DMG first — [download here](https://developer.apple.com/download/all/?q=game%20porting%20toolkit))
  - ✅ Create the `Arknights Endfield` bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
  - ✅ Launch the Gryphline installer for you to download/install the game

### 3. Install the Game

- In the Gryphline launcher: log in, download Arknights: Endfield
- **Keep the launcher open** until the game finishes downloading

### 4. Play

- Close the Gryphline launcher
- Run the game via **FineWine Patcher → Launch Game** or:
  ```bash
  ./scripts/launch-endfield.sh
```bash

---

## 🔧 Method 2: Manual Build & Deployment

For full control, auditing, or custom patches.

### Step 1: Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Step 2: Install Build Dependencies

```bash

# Required tools

brew install bison mingw-w64 meson pkg-config git

# Ensure bison 3.0+ is first in PATH

export PATH="$(brew --prefix bison)/bin:$PATH"
which bison  # Should show /opt/homebrew/bin/bison (not /usr/bin/bison)
```bash

### Step 3: Build Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step for debugging:

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # Compile (20–60 min on M-series)
```yaml

**Build Notes:**
- Builds **64-bit-only Wine** (Endfield is 64-bit only — no `win32on64`/`cx-llvm` needed)
- Uses standard toolchain (Apple clang + mingw-w64) — no custom CrossOver clang required
- Logs: `build/*.log` (full output always saved)
- UI dashboard in terminal; set `NO_UI=1` for CI/plain logs

### Step 4: Deploy into CrossOver

```bash

# Scripted (recommended) — creates CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# With GPTK4 (mount Apple's GPTK DMG first):

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

**What this does:**
1. Copies `/Applications/CrossOver.app` → staging area
2. Swaps 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (KiUser*Dispatcher int3 spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (17 kernel backports)
3. Injects `@loader_path/../../../lib64` rpath into `ntdll.so` for D3DMetal
4. Re-seals bundle with ad-hoc signature, verifies, moves to `/Applications/CrossOver_Endfield_Patch.app`

### Step 5: Create Bottle & Install Game

```bash

# Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```bash

Then install Gryphline launcher:
```bash

# Download from https://endfield.gryphline.com

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```javascript
- Log in, let launcher download the game
- **Default install location is fine**

### Step 6: Launch the Game

```bash

# Easy launcher (handles cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or direct wine invocation:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **Important:** Always launch from the **patched** CrossOver (`CrossOver_Endfield_Patch.app`), not the stock app.

---

## 🎮 Method 3: NotProton / Steam Integration

Run Endfield through Steam using NotProton with the FineWine patches.

### Prerequisites

- Steam for macOS installed
- NotProton installed (`~/Library/Application Support/notproton`)
- FineWine-patched CrossOver already built (Method 1 or 2)

### Register FineWine with NotProton

```bash

# Auto-detect patched CrossOver and register

./scripts/notproton-register.sh

# Custom options:

./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app
./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"
./scripts/notproton-register.sh --help  # All options
```yaml

### Configure Steam

1. **Restart Steam** completely (⌘Q → relaunch)
2. In Library → Right-click **Arknights: Endfield** → **Properties** → **Compatibility**
3. Check **"Force the use of a specific Steam Play compatibility tool"**
4. Select **CrossOver 26.3 - Endfield FineWine - Rosetta**
5. **General** tab → **Launch Options**: `-force-d3d11`
6. Click **Play**

### How It Works

```bash
Steam → NotProton runner → FineWine-patched CrossOver Wine
                              ├── ntdll.so (Rosetta fixes)
                              ├── kernel32.dll (int3 spoof)
                              └── ntoskrnl.exe (ACE backports)
```bash

### Logs & Diagnostics

```bash

# Steam launch log

~/Library/Application Support/Steam/steamapps/compatdata/<AppID>/finewine-run.log

# Wine prefix location

~/Library/Application Support/Steam/steamapps/compatdata/<AppID>/pfx/
```bash

### Unregister

```bash
./scripts/notproton-register.sh --unregister
```bash

---

## 🎯 Post-Installation Setup

### Graphics Configuration (Critical)

**The game MUST run in DirectX 11 mode.** It defaults to Vulkan/DX12 which fails.

| Method | Command |
|--------|---------|
| Gryphline Launcher | Dropdown next to **Start** → **Launch with DirectX 11** |
| Launch Script | `./scripts/launch-endfield.sh` (adds `-force-d3d11` automatically) |
| Manual Wine | Add `-force-d3d11` to wine command |

### Recommended Bottle Settings

```bash

# Applied by create-bottle.sh automatically:

CX_GRAPHICS_BACKEND=dxmt      # DXMT backend (best performance)
DXMT_ENABLE_NVEXT=1           # Enable DLSS/MetalFX (if DXMT has NGX fix)
WINEMSYNC=1                   # MSync for synchronization
ROSETTA_ADVERTISE_AVX=1       # AVX2 via Rosetta 2 (auto-set by CrossOver)
```bash

### Optional: Metal Performance HUD

```bash

# Enable GPU overlay for debugging

METAL_HUD=1 ./scripts/create-bottle.sh UPDATE=1

# Or via Patcher: Tools → Metal HUD…

```bash

---

## ✅ Verification Steps

### 1. Verify Patched CrossOver Exists

```bash
ls -la /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "✅ Signature valid"
```bash

### 2. Verify Patched Modules

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Should exist and be recently modified (not .cxorig backups)

```bash

### 3. Verify Bottle Configuration

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should contain:

# CX_GRAPHICS_BACKEND = "dxmt"

# DXMT_ENABLE_NVEXT = "1"

# WINEMSYNC = "1"

```bash

### 4. Test Launch

```bash

# Quick test (light debug logging)

DEBUG=light ./scripts/launch-endfield.sh

# Should reach login screen without:

# - "driver error 13"

# - White/black screen

# - Stack overflow / collided unwind

# - ACE bugcheck (0x65636157 or 0x65636154)

```text

### 5. Performance Baseline (M4 Pro / 24 GB reference)

| Metric | Expected |
|--------|----------|
| FPS (Max settings, DXMT + `-force-d3d11`) | ~120 FPS |
| RAM Usage | 8–12 GB |
| GPU Temp | ~90°C (sustained) |
| CPU | 1 core @ 100% (Rosetta JIT) |

---

## 🛠️ Troubleshooting

### Setup & Deployment Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |
| **Launcher opens stock CrossOver** | Delete `~/Applications/CrossOver/` stubs; recreate bottle from patched app |
| **ACE "driver error 13"** | Patched modules not loading — verify swap paths & launch patched app |
| **Installer returns status 11 (only `msync:` lines)** | Run via CLI with `--debugmsg err+all` to see real error |

### In-Game Graphics Issues

| Issue | Solution |
|-------|----------|
| **White/blank screen after update** | Game reset to DX12 → Use **Launch with DirectX 11** or `-force-d3d11` |
| **DXMT: DLSS = black screen** | CrossOver 26.3 DXMT 0.80 has NGX bug → Use **TAAU** or **AMD FSR3** |
| **Vulkan: logged out in Snowy Forest** | GPU hang → Use patched MoltenVK (bundled in Patcher) or play in DX11 |
| **Vulkan: stretched bushes/grass** | Stale pipeline cache → Delete `vulkan_pso_cache.bin` (see below) |
| **`unityplayer.dll` error 1114** | Don't overwrite D3D DLLs with `apple_gptk` copies — restore stock |

**Clear Vulkan Pipeline Cache:**
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### Launcher Issues

| Issue | Solution |
|-------|----------|
| **Launcher opens then closes immediately** | QtWebEngine renderer crash — **use direct wine path**:<br>`$CXR/bin/wine --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **GRYPHLINK not listed in bottle** | Re-register: `$CXR/bin/cxmenu --bottle "Arknights Endfield" --install` |

### Memory Pressure (16 GB Macs)

```bash

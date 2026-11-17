# Endfield_FineWine Installation Documentation

> **Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine**

---

## Table of Contents

- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: Manual Build & Installation](#method-2-manual-build--installation)
  - [Method 3: NotProton/Steam Integration](#method-3-notprotonsteam-integration)
- [Post-Installation Setup](#post-installation-setup)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides patches for CrossOver's Wine to run **Arknights: Endfield** on Apple Silicon Macs. The patches enable:

- VMProtect/TenProtect protector layer compatibility
- ACE Anti-Cheat (Anti-Cheat Expert) operation
- DirectX 11/Vulkan → Metal translation via D3DMetal/DXMT

> ⚠️ **Important**: This project does **NOT** bypass anti-cheat. It adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.

---

## System Requirements

### Hardware

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series: M1/M2/M3/M4) — **Intel not supported** |
| **RAM** | 16 GB minimum (24 GB+ recommended for max settings) |
| **Cooling** | Active cooling required — **MacBook Air is OFF-LIMITS** |

### Software

| Component | Version | Notes |
|-----------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 & 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Game** | Licensed copy | Arknights: Endfield via Gryphline launcher |

### Disk Space & Time

- **Build tree**: ~5 GB
- **Build time**: ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

The easiest way — a GUI application that handles everything automatically.

#### Step 1: Download the Patcher

1. Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine Patcher.app` release

#### Step 2: Run Automated Setup

1. Open `FineWine Patcher.app`
2. Select your **CrossOver 26.3** installation
3. Click **Automated Setup…**
4. The patcher will:
  - Create a patched CrossOver copy (`CrossOver_Endfield_Patch.app`)
  - Optionally install **Apple's GPTK4 / D3DMetal 4** (mount the DMG first — [download from Apple](https://developer.apple.com/games/game-porting-toolkit/))
  - Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)
  - Launch the Gryphline installer

#### Step 3: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Install it into the bottle via the patched CrossOver
3. Log in and let the launcher download the game

#### Step 4: Launch the Game

1. Open `CrossOver_Endfield_Patch.app` (NOT the stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Click the dropdown next to **Start** → **Launch with DirectX 11**

> ⚠️ **Critical**: Always launch from the **patched** CrossOver app. Bottles/launchers created in the stock app will open the stock app.

---

### Method 2: Manual Build & Installation

For users who want full control or need to audit the process.

#### Prerequisites

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex
```bash

#### Step 1: Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Build Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step:

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build under Rosetta
./scripts/build-wine.sh build      # Compile (make -j)
```bash

> **Note**: Build runs under `arch -x86_64` (Rosetta). No `cx-llvm` or `win32on64` needed — Endfield is 64-bit only.

#### Step 3: Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# With optional GPTK4 (mount GPTK DMG first):

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

This creates `/Applications/CrossOver_Endfield_Patch.app` with:
- Patched `ntdll.so` (Rosetta signal fixes + QPC timing)
- Patched `kernel32.dll` (KiUser*Dispatcher int3 spoof)
- Patched `ntoskrnl.exe` (17 NT kernel backports)
- Proper `LC_RPATH` for D3DMetal loading
- Ad-hoc re-signed bundle

#### Step 4: Create Bottle & Install Game

```bash

# Creates "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh

# Then install Gryphline launcher:

# 1. Download from endfield.gryphline.com

# 2. In CrossOver_Endfield_Patch.app → Arknights Endfield → Install Application

# 3. Select the downloaded GRYPHLINK installer

# 4. Log in and download the game

```bash

#### Step 5: Run the Game

```bash

# Open the patched CrossOver (not stock!)

open /Applications/CrossOver_Endfield_Patch.app

# In the bottle: dropdown next to Start → "Launch with DirectX 11"

```text

---

### Method 3: NotProton/Steam Integration

Run Endfield through Steam using NotProton with the FineWine-patched CrossOver.

#### Prerequisites

- Patched CrossOver installed (via Method 1 or 2)
- Steam for macOS installed
- NotProton installed ([github.com/NotProtonNot/NotProton](https://github.com/NotProtonNot/NotProton))

#### Register FineWine with NotProton

```bash

# From the repository root

./scripts/notproton-register.sh

# Custom options:

./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app
./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"
./scripts/notproton-register.sh --help  # See all options
```yaml

#### Configure Steam

1. **Restart Steam** completely (⌘Q → reopen)
2. Right-click **Arknights: Endfield** in Library → **Properties** → **Compatibility**
3. Check **"Force the use of a specific Steam Play compatibility tool"**
4. Select **CrossOver 26.3 - Endfield FineWine - Rosetta**
5. Under **General** → **Launch Options**, add:
```sql
   -force-d3d11
```sql
6. Click **Play**

#### How It Works

```yaml
Steam Launch
    │
    ▼
~/Library/Application Support/Steam/compatibilitytools.d/notproton-finewine-rosetta/run
    │
    ├─► Sets CX_ROOT to patched CrossOver
    ├─► Configures WINEPREFIX per game
    ├─► Exports graphics settings (D3DMetal, MetalFX, MSync, Rosetta AVX)
    │
    ▼
FineWine-patched CrossOver Wine → Endfield.exe (ACE passes, renders via D3DMetal)
```bash

#### Unregister

```bash
./scripts/notproton-register.sh --unregister
```bash

---

## Post-Installation Setup

### Graphics Configuration

In `CrossOver_Endfield_Patch.app` → **Arknights Endfield** bottle → **Advanced Settings** → **Graphics**:

| Setting | Recommended Value |
|---------|-------------------|
| **Backend** | `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **DLSS (MetalFX)** | Enabled (requires DXMT with NGX fix) |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **High Resolution Mode** | **Disabled** (causes white screen) |

### Launch Flags

The game **must** run in DirectX 11 mode:
- **Via Launcher**: Dropdown next to Start → **Launch with DirectX 11**
- **Via Command Line**: `-force-d3d11`

> ⚠️ DirectX 12 fails under CrossOver 26.3 (`vkd3d` cannot compile DXIL shaders → white screen).

### Optional: Metal Performance HUD

```bash

# Enable Metal HUD for real-time FPS/frame timing

METAL_HUD=1 ./scripts/create-bottle.sh

# Or via Patcher: Tools → Metal HUD…

```bash

---

## Verification Steps

### 1. Verify Patched CrossOver Exists

```bash
ls -la /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### 2. Verify Patched Modules

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Check ntdll.so has lib64 rpath

otool -l "$CXR/lib/wine/x86_64-unix/ntdll.so" | grep -A2 LC_RPATH

# Should show: @loader_path/../../../lib64

# Verify all 3 modules exist

ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 3. Verify Bottle Configuration

```bash
BP="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
cat "$BP/cxbottle.conf" | grep -E 'CX_GRAPHICS_BACKEND|WINEMSYNC|DXMT_ENABLE_NVEXT'

# Should show:

# "CX_GRAPHICS_BACKEND" = "dxmt"

# "WINEMSYNC" = "1"

# "DXMT_ENABLE_NVEXT" = "1"

```sql

### 4. Test Launch

1. Open `CrossOver_Endfield_Patch.app`
2. Select **Arknights Endfield** bottle
3. Click **Start** → **Launch with DirectX 11**
4. Game should reach login screen without ACE errors

### 5. Check Logs (if issues)

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Or via wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |
| **Launcher opens stock CrossOver** | Delete `~/Applications/CrossOver/` stubs; recreate bottle from patched app |
| **ACE "driver error 13"** | Patched modules not loading; verify swap paths & launch patched app |
| **White/blank screen** | Game reset to DirectX 12; use **Launch with DirectX 11** |
| **DLSS black screen** | CrossOver 26.3's DXMT 0.80 has NGX bug; use **TAAU** or **AMD FSR3** |
| **Launcher closes immediately** | QtWebEngine renderer crash; launch via `wine --cx-app` (see [installation.md#5-run-the-game](docs/installation.md#5-run-the-game)) |
| **Game freezes, sound continues** | Memory-pressure freeze (16 GB Macs); force-quit, free RAM, relaunch |
| **Vulkan: black after FPS change** | Update MoltenVK to 1.4.2+ (patched version bundled in Patcher) |
| **Vulkan: stretched polygons** | Delete `vulkan_pso_cache.bin` in bottle's `LocalLow/Gryphline/Endfield/` |

### Diagnostic Commands

```bash

# System memory pressure

memory_pressure | tail -1

# Swap usage

sysctl vm.swapusage

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game process threads

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Capture failure log

./scripts/01-capture-failure.sh
```bash

### Getting Help

1. Check [troubleshooting.md](docs/troubleshooting.md) for detailed solutions
2. Capture logs with `scripts/01-capture-failure.sh`
3. Open an issue on [GitHub](https://github.com/stoicswe/Endfield_FineWine/issues)

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Installation Guide](docs/installation.md) | Full step-by-step with all options |
| [Graphics & Performance](docs/graphics-performance.md) | Backend selection, GPTK4, benchmarks |
| [Technical Architecture](docs/technical.md) | Rosetta fixes, ACE patches,

# Endfield_FineWine — Installation Guide

## Overview

Endfield_FineWine enables running **Arknights: Endfield** and other Windows games on Apple Silicon Macs. The project provides two approaches:

- **FineWine Patcher** — patches a licensed copy of CrossOver 26.3 so the game's ACE anti-cheat runs on macOS
- **FineWine (standalone)** — a menu bar app with its own Wine runtime, no CrossOver required

> **Scope & Ethics:** This is compatibility work (same category as Valve's Proton on Linux). No in-game advantage, no modified game logic, no DRM circumvention. You must own the game. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Method 1: FineWine Patcher (Recommended)](#installation-method-1-fine-wine-patcher-recommended)
4. [Installation Method 2: FineWine Standalone](#installation-method-2-fine-wine-standalone)
5. [Installation Method 3: Shell-Based Deployment](#installation-method-3-shell-based-deployment)
6. [Post-Installation Setup](#post-installation-setup)
7. [Verification Steps](#verification-steps)
8. [Troubleshooting](#troubleshooting)
9. [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | M3 Pro / M4 Pro or higher |
| **macOS** | 15 (Sequoia) | 26 or newer |
| **RAM** | 16 GB | 24 GB+ |
| **Storage** | 5 GB free | 10 GB+ free |
| **CrossOver** | 26.3 (licensed) | 26.3 (licensed) |
| **Rosetta 2** | Required for patched CrossOver | Auto-installed |
| **The Game** | Licensed Arknights: Endfield | Via Gryphline launcher |

> ⚠️ **MacBook Air is not recommended** — no active cooling leads to thermal throttling under sustained load. Expect ~90°C; performance is bound by CPU and RAM more than GPU.

---

## Prerequisites

### 1. Install Rosetta 2

The patched Wine is x86_64 and requires Rosetta 2 for translation to Apple Silicon:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Install Homebrew

Follow the instructions at [brew.sh](https://brew.sh):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 4. Install CrossOver 26.3

Download and install a licensed copy of CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover):

```bash

# CrossOver must be version 26.3 specifically

# The swapped modules must match the build's Wine 11.0 ABI

```bash

Verify the version:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```bash

### 5. Install the Game

- Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Install Arknights: Endfield through CrossOver into a bottle

---

## Installation Method 1: FineWine Patcher (Recommended)

The FineWine Patcher app patches a copy of your licensed CrossOver so the game's protection and ACE anti-cheat run on macOS as they do on Windows. Your original CrossOver is never changed.

### Step 1: Download the Patcher

Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.

### Step 2: Automated Setup

Choose **Automated Setup…** from the Patcher app. This will:

1. Create the patched copy (`/Applications/CrossOver_Endfield_Patch.app`)
2. Optionally install Apple's GPTK4 / D3DMetal 4 from a copy you download yourself
3. Ask for the Gryphline installer
4. Create the bottle in the patched app
5. Start the installer

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Step 3: Run the Game

Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**.

### Alternative: Create Patched Copy Only

If you prefer to control the setup process, choose **Create Patched Copy…** to only create the patched CrossOver copy. Then manually set up the bottle and install the game.

---

## Installation Method 2: FineWine Standalone

FineWine is a standalone menu bar app with its own Wine runtime. It needs no CrossOver and no Rosetta 2.

### Step 1: Download FineWine

Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip it, and move `FineWine.app` to `/Applications`.

### Step 2: Create a Prefix

1. Open FineWine (lives in the menu bar; its manager window opens from there)
2. Choose **New Prefix**
3. Pick a profile (Standard, or Arknights: Endfield) and give it a name

### Step 3: Install the Game

1. Right-click the prefix
2. Choose **Run Installer…**
3. Select the game's Windows installer

The programs it installs appear in the prefix's list.

### Step 4: Start the Game

Start a program from the list or from the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

### Import Existing CrossOver Bottle

Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a copy of it; the bottle itself is not changed.

> [!NOTE]
> FineWine cannot run 32-bit Windows programs. It installs the common 32-bit installers itself and says so for the rest; see the [detailed readme](finewine-app/README.md).

---

## Installation Method 3: Shell-Based Deployment

Build and deploy from the shell instead of using the app, without FineWine Patcher.

### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

```bash

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Notes:**
- No `cx-llvm` / `win32on64` needed. Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.

### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Step 4: Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it: download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com), use CrossOver → **Arknights Endfield** → *Install Application into Bottle*.

### Step 5: Run the Game

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

Start the game from the Gryphline launcher in the patched app with **Launch with DirectX 11**.

---

## Post-Installation Setup

### Configure Graphics Backend

After the game is installed, configure the graphics settings in the bottle's `cxbottle.conf`:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"      # or "d3dmetal", "dxvk"
"WINEMSYNC" = "1"                   # MSync enabled
"DXMT_ENABLE_NVEXT" = "1"           # DLSS via MetalFX (DXMT only)
"D3DM_ENABLE_METALFX" = "1"         # DLSS via MetalFX (D3DMetal only)
```yaml

### Recommended Configuration

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |

### GPTK4 Installation (Optional but Recommended)

Apple's Game Porting Toolkit 4 upgrades D3DMetal 3.0 → 4 for best performance (120 FPS, ~50% less RAM). Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) and apply:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

> **Note:** Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.

---

## Verification Steps

### 1. Verify the Patched CrossOver App

```bash

# Check the patched app exists

ls /Applications/CrossOver_Endfield_Patch.app

# Verify the patched modules are in place

ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# Verify the bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

### 2. Verify the Bottle

```bash

# Check the bottle exists

ls ~/Library/Application Support/CrossOver/Bottles/Arknights\ Endfield/

# Check the bottle configuration

cat ~/Library/Application Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### 3. Verify the Game Installation

```bash

# Check the game files are installed

ls "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### 4. Verify Graphics Backend

```bash

# Check the graphics backend is being applied

CX_LOG=/tmp/cxlog.txt \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "+process" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Look for: set_graphics_backend using <backend> as the graphics backend

grep "set_graphics_backend" /tmp/cxlog.txt
```bash

### 5. Verify Performance

```bash

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check memory usage

sysctl vm.swapusage

# Check game process CPU

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Troubleshooting

### Setup & Deployment

| Issue | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 specifically |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| **ACE "driver error 13" comes back** | Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading; launch the *patched* app |
| **Clicking a bottle's program opens the *stock* CrossOver** | Delete the stubs under `~/Applications/CrossOver/…` and create the bottle from `CrossOver_Endfield_Patch.app` |
| **The Gryphline launcher opens and then immediately closes** | The Chromium/QtWebEngine renderer crashes on the GUI path; use the direct `wine --cx-app` command instead |

### In-Game Graphics

| Issue | Solution |
|---|---|
| **White / blank screen after a game update** | The game reset its renderer to DirectX 12. Run in DirectX 11 via the launcher's **Launch with DirectX 11** |
| **DXMT: enabling DLSS turns the scene black** | Use **TAAU** or **AMD FSR3** with CrossOver 26.3's bundled DXMT 0.80 |
| **DXMT turns white after changing resolution/display mode** | Use **Fullscreen Window** and avoid changing V-Sync |
| **Vulkan mode: bushes/grass render as odd polygons** | Delete the game's Vulkan pipeline cache: `vulkan_pso_cache.bin` |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; launch via the Gryphline launcher |

### General

| Issue | Solution |
|---|---|
| **Black window when starting `Endfield.exe` directly** | Direct launches are not supported; start from the Gryphline launcher |
| **Two copies of the game running** | Quit both and start one; they fight over the same files |
| **Freeze with sound still playing on a 16 GB Mac** | The memory-pressure freeze; force-quit, free memory, relaunch |
| **Something else?** | Capture a failure log with `scripts/01-capture-failure.sh` and open an issue |

---

## Related Documentation

| Document | Topic |
|---|---|
| [installation.md](installation.md) | Full requirements, build, deploy, bottle setup, launch options |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4, performance tuning |
| [technical.md](technical.md) | How the CrossOver patches work: Rosetta fixes, anti-cheat port, graphics paths |
| [performance.md](performance.md) | FPS targets per chip, thermals, swap pressure |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Macs |
| [patches/README.md](patches/README.md) |

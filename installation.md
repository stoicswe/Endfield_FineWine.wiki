# Endfield_FineWine — Installation Guide

## Overview

Endfield_FineWine provides the necessary compatibility edits to bring **Arknights: Endfield** to a near-native macOS gaming experience on Apple Silicon. It patches CrossOver's Wine to allow the game's anti-cheat (ACE) and VMProtect/TenProtect armor to run properly on macOS.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Table of Contents

1. [System Requirements & Prerequisites](#system-requirements--prerequisites)
2. [Installation Methods](#installation-methods)
  - [Method 1: Using the FineWine Patcher.app (Recommended)](#method-1-using-the-finewine-patcherapp-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
3. [Post-Installation Setup](#post-installation-setup)
  - [Creating the Bottle](#creating-the-bottle)
  - [Installing the Game](#installing-the-game)
4. [Running the Game](#running-the-game)
5. [Verification Steps](#verification-steps)
6. [Troubleshooting](#troubleshooting)
7. [Related Documentation](#related-documentation)

---

## System Requirements & Prerequisites

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series: M1/M2/M3/M4/M4 Pro/Max). **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on slower machines |
| **The Game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |

### ⚠️ Important Notes

- **MacBook Air is OFF-LIMITS** — no active cooling; sustained CPU translation will cause severe thermal throttling.
- An **actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) is required.
- CrossOver 26.3 specifically — the swapped modules must match the build's Wine 11.0 ABI.

---

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The easiest way to get started. Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

#### What the Patcher Does

The Patcher.app provides two main workflows:

**1. Create Patched Copy…**
Produces a patched CrossOver on its own (with a progress window). This is the minimal path — it only patches CrossOver.

**2. Automated Setup…**
Does the whole fresh install from the CrossOver selected on the main page:
- Creates the patched copy
- Optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled)
- Asks you to download the Gryphline installer
- Lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
- Creates the bottle in the patched app
- Starts the installer

#### Steps

1. **Download** the latest `FineWine Patcher.app` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Open** the patcher app
3. Select your CrossOver installation (must be 26.3)
4. Choose **Automated Setup…** for a full install, or **Create Patched Copy…** for patching only
5. Follow the on-screen prompts
6. Mount the GPTK DMG if prompted (optional but recommended for best performance)
7. Download the Gryphline launcher when prompted
8. Review bottle settings and confirm
9. The patcher creates the bottle and starts the installer

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

---

### Method 2: Manual Build and Installation

For those who prefer full control and auditability.

#### Step 1: Install Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Homebrew dependencies

brew install bison mingw-w64 meson pkg-config
```bash

> ⚠️ **The #1 documented failure: `bison`.** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

#### Step 2: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 3: Build the Patched Wine

```bash

# One-shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

Or step by step (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain**.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The build scripts render a live dashboard in the terminal. Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

#### Step 4: Deploy into CrossOver (Scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies the signature
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**Optional: Install GPTK4 (highly recommended)**

```bash

# Mount the GPTK DMG first, then:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Step 5: Deploy into CrossOver (Manual)

If you prefer to do it by hand:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -rd com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

---

## Post-Installation Setup

### Creating the Bottle

> **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so anything created before patching stays bound to the stock app.

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

This creates a bottle with:
- **Name:** `Arknights Endfield`
- **Windows version:** Windows 11 64-bit
- **Graphics backend:** D3DMetal
- **DLSS (MetalFX):** Enabled
- **MSync:** Enabled

**Customization options:**

```bash

# Disable MSync (if launcher crashes under Rosetta)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Set backend to DXMT

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal Performance HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```sql

### Installing the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open `/Applications/CrossOver_Endfield_Patch.app`
3. Go to **Arknights Endfield** bottle
4. Click **Install Application into Bottle** (or use the menu)
5. Select the downloaded `GRYPHLINK_<version>.exe`
6. Keep the default install location
7. Log in and let the launcher download the game

> **Prefer the GUI?** The Patcher's **Automated Setup…** handles this automatically.

---

## Running the Game

### From the Gryphline Launcher (Recommended)

1. Open the launcher from the patched CrossOver's bottle page (**Start**)
2. Choose **Launch with DirectX 11** from the dropdown next to Start

> **Why DirectX 11?** The game defaults to Vulkan/DX12. DirectX 12 fails under CrossOver 26.3 (`vkd3d` can't compile DXIL shaders → white screen). DirectX 11 uses the mature D3DMetal/DXMT path.

### Direct Game Launch (Unsupported)

> **Not supported:** starting `Endfield.exe` directly is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Launcher Crash Workaround

If the Gryphline launcher's window closes immediately when started from the CrossOver app's bottle *Start* button, the launcher's Chromium/QtWebEngine renderer crashes on that GUI path. Start it through the `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Verification Steps

### 1. Verify the Patched App

```bash

# Check the app verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
echo "Exit code: $?"  # Should be 0

# Verify the 3 patched modules are present

APP="/Applications/CrossOver_Endfield_Patch.app"
ls -la "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
ls -la "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 2. Verify the Bottle

```bash

# Check bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

Expected entries:
```bash
"DXMT_ENABLE_NVEXT" = "1"
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
```bash

### 3. Verify the Game Launches

```bash

# Run with debug logging to verify D3DMetal backend is active

CX_LOG="$HOME/endfield-test.log" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Look for this line in the log:
```bash
set_graphics_backend using d3dmetal as the graphics backend
```bash

### 4. Verify Performance (Optional)

Enable Metal Performance HUD for real-time FPS and memory monitoring:

```bash

# Via script

METAL_HUD=1 ./scripts/create-bottle.sh

# Via the patcher app

# Tools → Metal HUD…

```text

---

## Troubleshooting

### Setup & Deployment

| Issue | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 specifically |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh`, which re

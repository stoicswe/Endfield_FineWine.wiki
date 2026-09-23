# Endfield_FineWine — Installation Guide

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the compatibility edits needed to bring Arknights: Endfield to a near-native macOS gaming experience.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, MoltenVK, or the game — you bring your own licensed copies of each.

---

## Table of Contents

- [System Requirements](#system-requirements)
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
  - [Method 1: Using the Patcher App (Recommended)](#method-1-using-the-patcher-app-recommended)
  - [Method 2: Manual Build and Deployment](#method-2-manual-build-and-deployment)
- [Dependency Installation](#dependency-installation)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, etc.). **Intel Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.2**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The Game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~20–60 minutes |

---

## Prerequisites

### 1. Install Rosetta 2

The patched Wine is an x86_64 build that runs under Rosetta 2 translation:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Install Homebrew

[https://brew.sh](https://brew.sh)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 4. Install CrossOver 26.2

Download and install a licensed copy of CrossOver 26.2 from [CodeWeavers](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI.

### 5. Install the Game

Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com) and install Arknights: Endfield into a CrossOver bottle.

---

## Installation Methods

### Method 1: Using the Patcher App (Recommended)

The simplest path — the FineWine Patcher.app handles the module swap and code-signing without any developer tools.

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest **FineWine Patcher.app**
3. Open it and follow the on-screen instructions to:
  - Locate your CrossOver 26.2 installation
  - Apply the patched Wine modules
  - Re-seal the bundle signature
4. Launch the game through the patched CrossOver app

**Prefer a GUI for the bottle too?** The Patcher can also create the "Arknights Endfield" bottle with the correct settings (Windows 11 64-bit, D3DMetal + DLSS + MSync).

### Method 2: Manual Build and Deployment

For users who prefer full control or want to audit the process.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git Endfield_FineWine
cd Endfield_FineWine
```python

#### Step 2: Build the Patched Wine

The `build-wine.sh` script handles the entire build pipeline: dependencies → fetch source → apply patches → configure → build.

```bash
./scripts/build-wine.sh all          # One-shot build (~20-60 min)
```python

Or step by step (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.2 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build under Rosetta
./scripts/build-wine.sh build      # Compile with make
```bash

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set)
- Re-seals the bundle with an ad-hoc signature
- Verifies the signature
- Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

#### Step 4: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS (MetalFX) enabled
- MSync enabled

#### Step 5: Install the Game

1. Open the patched CrossOver app: `open /Applications/CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Right-click → **Install Application into Bottle**
4. Select the GRYPHLINK launcher installer you downloaded
5. Keep the default install location
6. Log in and let the launcher download the game files

#### Step 6: Run the Game

**From the Gryphline launcher (recommended):**
1. Open **CrossOver_Endfield_Patch** (not the stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

> ⚠️ The plain **Start** button uses the game's default Vulkan renderer, which white-screens under CrossOver 26.2.

**Or launch directly via script:**

```bash
./scripts/launch-endfield.sh
```bash

**Or invoke Wine directly:**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## Dependency Installation

### Homebrew Dependencies

The build script installs these automatically via `./scripts/build-wine.sh deps`:

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config meson

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Graphics (for DXMT, optional)

brew install glslang
```bash

> ⚠️ **The #1 documented failure: `bison`.** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

### Manual Dependency Check

Verify all dependencies are installed:

```bash
which bison && bison --version | head -1
which flex
which mingw-w64-x86-64-clang || which mingw-w64-x86-64-gcc
which meson
which pkg-config
```yaml

---

## Verification Steps

After installation, verify each component works:

### 1. Verify the Patched CrossOver App

```bash

# Check the app exists and is ad-hoc signed

ls /Applications/CrossOver_Endfield_Patch.app
codesign -dv /Applications/CrossOver_Endfield_Patch.app 2>&1 | grep -i "signature"

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "✅ Patched app verifies"
```bash

### 2. Verify the Swapped Modules

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Check the patched modules are in place (not the originals)

ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Confirm backups exist (originals moved aside)

ls "$CXR/lib/wine/x86_64-unix/ntdll.so.cxorig" 2>/dev/null && echo "✅ ntdll.so backup present"
```bash

### 3. Verify the Bottle

```bash

# Check the bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep -E "(CX_GRAPHICS_BACKEND|D3DM_ENABLE|WINEMSYNC)"
```bash

Expected output should include:
```sql
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
WINEMSYNC=1
```sql

### 4. Verify the Game Launches

1. Open **CrossOver_Endfield_Patch.app**
2. Select **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Click the **Start** dropdown → **Launch with DirectX 11**
5. The game should reach the login screen

### 5. Verify Graphics Backend (from Game Logs)

```bash

# Check the game log for the graphics backend

DEBUG=light ./scripts/launch-endfield.sh

# Look for: "set_graphics_backend using d3dmetal as the graphics backend"

```text

---

## Troubleshooting

### Setup & Deployment

| Error | Cause | Solution |
|---|---|---|
| **"CrossOver.app is version X, expected 26.2"** | Wrong CrossOver version | Install CrossOver 26.2 from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken bundle signature | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh` to re-seal it |
| **Binaries killed with exit 137** | Missing or broken signature seal | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13" comes back** | Patched modules not loading | Verify you launched the *patched* app (`CrossOver_Endfield_Patch.app`), not stock CrossOver |
| **Start programs from the CrossOver window, not per-program app stubs** | Stub signatures don't verify | The stubs in `~/Applications/CrossOver/` are reported as damaged by macOS |

### In-Game Graphics

| Error | Cause | Solution |
|---|---|---|
| **White / blank screen (very common after a game update)** | Game reset renderer to Vulkan or DirectX 12 | Run in **DirectX 11** mode: use the launcher's **Launch with DirectX 11** (dropdown next to Start button), or launch with `-force-d3d11` |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | DLL-init failure, usually from swapping graphics DLLs | Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`. Do NOT overwrite them with `apple_gptk` copies. |
| **High Resolution Mode renders a white screen** | Known issue [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2) | Leave High Resolution Mode **off** in the bottle's Advanced Settings |
| **Black screen on later launches** | Game registry data corruption | Delete the game's registry data via CrossOver → *Run Command* → `regedit`: remove `HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`, then log in again |

### General

| Error | Cause | Solution |
|---|---|---|
| **Two copies of the game running** | Direct launch + launcher launch fighting over files | Quit both and start only one |
| **Freeze with sound still playing on a 16 GB Mac** | Memory-pressure freeze | Force-quit, free memory (close other apps), and relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **GRYPHLINK isn't listed in the bottle** | Launcher shortcuts not registered | Re-register them: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |

### Debug Logging

To capture a debug log for bug reports:

```bash

# Lightweight (Wine errors only — cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

If calling `bin/wine` directly, pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), **not** `WINEDEBUG`: CrossOver's wrapper overwrites that variable.

To capture a failure for a bug report:

```bash
./scripts/01-capture-failure.sh
```bash

---

## Platform Notes

### macOS (Supported — Apple Silicon only)

This is the **only supported platform**. The patched Wine is an x86_64 build that runs under Rosetta 2 on Apple Silicon Macs. Tested on:
- Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.2.0)
- Apple M3 (macOS 26.5, CrossOver 26.2.0)
- Apple M4 (16 GB, macOS 27.0, CrossOver 26.2.0)

### Linux (Not Supported)

While the dw-proton patches that this project ports originate from were developed for Linux, Endfield_FineWine specifically targets macOS. Linux users should use [dw-proton](https://dawn.wine/dawn-winery/dwproton) directly.

### Windows (Not Supported)

This project is compatibility work for running a Windows game on macOS through Wine. It does not support native Windows.

---

## Related Documentation

| Document | Description |
|---|---|
| [installation.md](installation.md) | Full requirements, build details, bottle setup, and launch options |
| [graphics-performance.md](graphics-performance.md) | DirectX 11 rule, backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behavior on 16 GB Macs |
| [13-working-solution.md](13-working-solution.md) | The two Rosetta fixes, full patch set,

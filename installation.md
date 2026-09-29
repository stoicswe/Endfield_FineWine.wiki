# Endfield_FineWine — Installation Guide

## Overview

Endfield_FineWine provides the necessary compatibility edits to run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. This project does **not** bypass anticheat — it adjusts the CrossOver environment to allow Endfield's ACE anti-cheat services to run uninterrupted.

> **Important:** This is a Wine patching project, not a traditional software package. There are **no pip/conda/Docker installations**. You supply your own licensed copies of CrossOver, Apple's Game Porting Toolkit (optional), and the game.

---

## Table of Contents

1. [System Requirements & Prerequisites](#system-requirements--prerequisites)
2. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-fine-wine-patcherapp-recommended)
  - [Method 2: Scripted Build & Deploy](#method-2-scripted-build--deploy)
  - [Method 3: Manual Build & Deploy](#method-3-manual-build--deploy)
3. [Bottle Creation & Game Installation](#bottle-creation--game-installation)
4. [Launching the Game](#launching-the-game)
5. [Verification Steps](#verification-steps)
6. [Troubleshooting](#troubleshooting)
7. [Related Documentation](#related-documentation)

---

## System Requirements & Prerequisites

### Hardware

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, M4 Pro, M4 Max, etc.) |
| **Intel Mac** | ❌ **Not supported** |
| **RAM** | 16 GB minimum; 24 GB+ recommended |
| **Storage** | ~5 GB free for the build tree |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini). MacBook Air is **OFF-LIMITS** (no active cooling → severe thermal throttling) |

### Software

| Requirement | Details |
|---|---|
| **macOS** | 15 (Sequoia) or newer; tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Required — install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The Game** | Licensed Arknights: Endfield, installed via the Gryphline launcher |
| **GPTK4** *(optional)* | Apple's Game Porting Toolkit 4 for best performance — download from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) |

### Dependency Installation (Homebrew)

```bash

# Toolchain

brew install bison flex pkgconfig meson mingw-w64

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Build dependencies

brew install meson glslang
```yaml

> ⚠️ **Critical:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

The easiest path. Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**What the patcher does:**

1. Builds the patched Wine modules (or uses pre-built binaries)
2. Copies `/Applications/CrossOver.app` into a staging folder
3. Swaps in the 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` — Rosetta signal fixes + QPC timing
  - `lib/wine/x86_64-windows/kernel32.dll` — int3 dispatcher spoof
  - `lib/wine/x86_64-windows/ntoskrnl.exe` — 17 ntoskrnl backports
4. Optionally installs Apple's GPTK4 / D3DMetal if you mount the *"Evaluation environment for Windows games …"* DMG first
5. Re-seals the bundle with an ad-hoc signature
6. Installs it as `/Applications/CrossOver_Endfield_Patch.app`

**Steps:**

1. Download the latest `FineWine Patcher.app` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open it (macOS may warn it's from an unidentified developer — allow in System Preferences)
3. Follow the patcher's on-screen prompts
4. If you want GPTK4: mount the Apple Game Porting Toolkit DMG first, then check the GPTK4 option in the patcher
5. Once complete, the patcher will verify the output bundle

**After patching:** Proceed to [Bottle Creation & Game Installation](#bottle-creation--game-installation).

---

### Method 2: Scripted Build & Deploy

For users who prefer command-line control and want to audit each step.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash

# One-shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash

# Install dependencies

./scripts/build-wine.sh deps

# Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# Configure (64-bit-only, under arch -x86_64 / Rosetta host)

./scripts/build-wine.sh configure

# Build

./scripts/build-wine.sh build
```bash

**Notes:**
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs) — we only swap 3 core modules into CrossOver, which already provides everything else
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain
- The patch set and what each patch does: [patches/README.md](patches/README.md)

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Optionally replaces D3DMetal with GPTK4's version (if `GPTK_DIR` points at it — see [graphics-performance.md](docs/graphics-performance.md))
4. Re-seals the whole bundle with an ad-hoc signature
5. Verifies it
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**Optional GPTK4 integration:** If you have the GPTK DMG mounted:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy the folder first:

```bash
cp -r /Volumes/<GPTK volume>/redist/lib/external ~/Downloads/GPTK_4/redist/lib/external

# Then run ./scripts/swap-into-crossover.sh (uses ~/Downloads/GPTK_4/redist/lib/external by default)

```bash

#### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS (MetalFX) enabled
- MSync enabled

To re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

---

### Method 3: Manual Build & Deploy

For users who want full control and to audit every step.

#### Step 1: Clone and Build

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

#### Step 2: Manual Swap into CrossOver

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

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 3: Manual Bottle Creation

Create a *Windows 11 64-bit* bottle named `Arknights Endfield` via the CrossOver GUI, then set:
- **Graphics** → D3DMetal
- **DLSS** → on
- **MSync** → on

---

## Bottle Creation & Game Installation

### Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

### Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open **CrossOver_Endfield_Patch.app** (NOT the stock CrossOver app)
3. Select the **Arknights Endfield** bottle
4. Click **Install Application into Bottle**
5. Select the downloaded `GRYPHLINK_<version>.exe`
6. Keep the default install location
7. Log in with your Gryphline account
8. Let the launcher download the game files

**Alternative (command line):**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

---

## Launching the Game

### From the Gryphline Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch.app`** — not the stock `CrossOver`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

> The plain **Start** button uses the game's default Vulkan renderer, which is experimental and needs a newer MoltenVK than CrossOver ships. See [graphics-performance.md](docs/graphics-performance.md#experimental-the-vulkan-renderer).

### Direct Launch (Command Line)

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

```bash

# Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```text

If calling `bin/wine` directly, pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), **not** `WINEDEBUG`: CrossOver's wrapper overwrites that variable.

---

## Verification Steps

After installation, verify each stage:

### 1. Verify the Patched CrossOver App

```bash

# Check the app exists and is signed

ls -la /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

Expected output: `patched app verifies`

### 2. Verify the Swapped Modules

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 3. Verify the Bottle

```bash

# Check bottle exists

ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/

# Verify graphics backend setting

grep CX_GRAPHICS_BACKEND ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```sql

Expected: `CX_GRAPHICS_BACKEND=d3dmetal`

### 4. Verify the Game Launches

1. Open `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Launch GRYPHLINK
4. Use the dropdown next to Start → **"Launch with DirectX 11"**
5. The game should reach the **login screen**

### 5. Verify Graphics Backend (Log Check)

With debug logging enabled, you should see:

```text
set_graphics_backend using d3dmetal as the graphics backend
```text

If you see `wined3d` instead, the rpath fix wasn't applied (see [Troubleshooting](#troubleshooting)).

---

## Troubleshooting

### Setup & Deployment

| Error | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | The swap needs a matching Wine ABI. Install CrossOver 26.3. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** / binaries killed with exit 137 | The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside

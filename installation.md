# Endfield_FineWine — Installation Guide

**Run Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine.**

> **Status:** ✅ Working. Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method 1: Using the FineWine Patcher.app (Recommended)](#method-1-using-the-finewine-patcherapp-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
4. [Post-Installation Setup](#post-installation-setup)
  - [Creating the Game Bottle](#creating-the-game-bottle)
  - [Installing the Game](#installing-the-game)
  - [Running the Game](#running-the-game)
5. [Verification Steps](#verification-steps)
6. [Troubleshooting](#troubleshooting)
7. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides the necessary compatibility edits to bring **Arknights: Endfield** to a near-native macOS gaming experience. The patches are based on work from the `DW-Proton` project, adapted for CrossOver on Apple Silicon.

**What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

> **⚠️ Important:** These patches for Crossover are provided as-is. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

---

## System Requirements & Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, M4 Pro, M4 Max, etc.). **Intel Macs are NOT supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required (the patched Wine is x86_64). Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The Game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher. |
| **Disk Space** | ~5 GB for the build tree. |
| **Build Time** | ~20–60 minutes on a 10-core M4; longer on fewer cores. |
| **GPTK4** *(optional, recommended)* | Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM). See [graphics-performance.md](graphics-performance.md). |

> **⚠️ MacBook Air is OFF-LIMITS** — no active cooling. Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The easiest way to get started. The patcher automates the entire process.

#### What the Patcher Does

1. Builds the patched Wine from source
2. Deploys it into a copy of CrossOver → `/Applications/CrossOver_Endfield_Patch.app`
3. Creates a double-clickable `Arknights Endfield.app` launcher
4. Optionally installs Apple's GPTK4 / D3DMetal if you mount the DMG first
5. Drops a double-clickable `Arknights.Endfield.app.zip` — the launcher alias — which you can drop next to the patched app

#### Steps

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

2. **Install CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover) if you haven't already.

3. **Mount the GPTK4 DMG** (optional, recommended for best performance):
  - Download "Evaluation environment for Windows games 4.x" from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Mount the DMG
  - The patcher's optional **GPTK4 / D3DMetal** step will read it from the mounted volume

4. **Run the FineWine Patcher.app** and follow the on-screen instructions.

5. **Create the game bottle** and install the Gryphline launcher into it via CrossOver's GUI.

6. **Run the game** by double-clicking `Arknights Endfield.app`.

> The patcher is never bundled or redistributed with GPTK4 — it reads the DMG you supply.

---

### Method 2: Manual Build and Installation

For those who prefer full control and an auditable deployment.

#### Step 1: Install Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Homebrew dependencies

brew install bison mingw-w64 meson pkg-config
```bash

> **⚠️ Critical:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old". Verify with `which bison` (must NOT be `/usr/bin/bison`).

#### Step 2: Clone and Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.

#### Step 3: Deploy into CrossOver (Scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
- Re-seals the whole bundle with an ad-hoc signature
- Verifies it
- Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
- Creates a double-clickable **`Arknights Endfield.app`** beside it

**With GPTK4 (optional, recommended):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy that folder to `~/Downloads/GPTK_4/redist/lib/external` and the script picks it up automatically.

#### Step 4: Deploy into CrossOver (Manual)

If you prefer to do it by hand (e.g. to understand or audit it):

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

# Re-seal the outer bundle ad-hoc and verify it BEFORE the first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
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

### Creating the Game Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

This creates a Windows 11 64-bit bottle named `Arknights Endfield` with:
- Graphics backend: D3DMetal
- DLSS (MetalFX): enabled
- MSync: enabled

To re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

If the launcher crashes under Rosetta with leftover Wine processes, disable MSync:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Installing the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Alternatively, use the command line:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

4. Keep the default install location
5. Log in through the Gryphline launcher
6. Let the launcher download the game

> **GUI alternative:** Create a *Windows 11 64-bit* bottle named `Arknights Endfield` and set Graphics → D3DMetal, DLSS → on, MSync → on in CrossOver's GUI.

### Running the Game

#### Option A: Via the Launcher Alias (Recommended)

Double-click **`Arknights Endfield.app`** (created next to the patched CrossOver in `/Applications`). This opens the Gryphline launcher through the *direct* wine path — that path stays up where the CrossOver GUI's *Start* button crashes the launcher's Chromium renderer.

> **Why an alias at all?** The launcher's Chromium web UI crashes when started from the CrossOver app's bottle **Start** button, but it stays up when started via the direct `wine --cx-app` path this app uses.

#### Option B: Direct Game Launch (Skip Launcher)

Once the game is installed, start it directly (the game has its own login screen):

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Graphics Settings

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |

> ⚠️ **Do NOT enable NVIDIA DLSS** in the in-game graphics settings when using DXMT — it causes a complete black screen / broken 3D rendering. Use **TAAU** or **AMD FSR3** instead.

> [!IMPORTANT]
> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

---

## Verification Steps

After installation, verify everything is working correctly:

### 1. Verify the Patched CrossOver App

```bash

# Check the patched app exists and verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "✓ Patched app verifies"

# Check the patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### 2. Verify the Game Bottle

```bash

# Check the bottle exists

ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/

# Check the graphics backend is set correctly

grep "CX_GRAPHICS_BACKEND" ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### 3. Verify the Game Launches

```bash

# Launch the game and check for the expected log line

# Look for: "set_graphics_backend using d3dmetal as the graphics backend"

# or: "set_graphics_backend using dxmt as the graphics backend"

```bash

### 4. Verify Performance (Optional)

```bash

# Check CPU usage during gameplay

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Check

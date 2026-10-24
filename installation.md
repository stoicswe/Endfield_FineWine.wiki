# Endfield_FineWine — Installation Documentation

**Arknights: Endfield on Apple Silicon macOS**  
Run Arknights: Endfield through a custom-patched CrossOver Wine build with Rosetta 2, ACE anti-cheat compatibility, and D3DMetal/DXMT graphics translation.

> ⚠️ **Important:** This project provides **patches and scripts**, not a redistributable application or Python package. There is **no `pip` or `conda` installation method**. You bring your own licensed copies of CrossOver, Apple's Game Porting Toolkit (optional), and Arknights: Endfield.

---

## Table of Contents

1. [Overview](#overview)
2. [Platform Support](#platform-support)
3. [System Requirements & Prerequisites](#system-requirements--prerequisites)
4. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (GUI — Recommended)](#method-1-finewine-patcherapp-gui---recommended)
  - [Method 2: Manual Build from Source (CLI)](#method-2-manual-build-from-source-cli)
5. [Verification Steps](#verification-steps)
6. [Platform-Specific Instructions](#platform-specific-instructions)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)
9. [License & Ethics](#license--ethics)

---

## Overview

Endfield_FineWine is a set of **patches to CrossOver's Wine** (LGPL), plus **build and deploy scripts**, that allow Arknights: Endfield to run on Apple Silicon Macs. It addresses three independent blockers:

1. **VMProtect / TenProtect protector layer** — Rosetta 2 signal-handling fixes for multi-byte NOP faults and privileged-instruction classification.
2. **ACE (Anti-Cheat Expert) anti-cheat** — Ported dw-proton patches: `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofing, and QPC timing loops.
3. **Graphics translation** — DXMT / D3DMetal backend configuration for DirectX 11 rendering on Apple Silicon.

This project does **not** bypass anti-cheat, does not modify game logic, and does not redistribute CrossOver, Wine, GPTK4, or the game.

---

## Platform Support

| Platform | Supported | Notes |
|----------|-----------|-------|
| **macOS (Apple Silicon / M-series)** | ✅ Yes | Required platform |
| macOS (Intel) | ❌ No | Rosetta 2 and the patched Wine are x86_64-only |
| Windows | ❌ No | This is a macOS compatibility tool |
| Linux | ❌ No | Use dw-proton / GE-Proton on Linux instead |

---

## System Requirements & Prerequisites

### Hardware

| Component | Requirement |
|-----------|-------------|
| **CPU** | Apple Silicon (M-series). **Intel Macs are not supported.** |
| **Memory** | 16 GB minimum; 24 GB+ recommended |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is off-limits** — no active cooling leads to severe thermal throttling. |

### Software

| Component | Requirement | Installation |
|-----------|-------------|--------------|
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 | System update |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Required | `xcode-select --install` |
| **Homebrew** | Required (Apple Silicon, `/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Arknights: Endfield** | Licensed copy | [endfield.gryphline.com](https://endfield.gryphline.com) |
| **GPTK4** *(optional, recommended)* | Apple Game Porting Toolkit 4 | Download from Apple; never bundled |

### Disk & Time

| Item | Requirement |
|------|-------------|
| Disk space | ~5 GB for the build tree |
| Build time | ~10–60 min on M4 Pro; 1.5–2.5 h on CI runners |

---

## Installation Methods

### Method 1: FineWine Patcher.app (GUI — Recommended)

The **FineWine Patcher.app** is the easiest path. It handles the module swap, code-signing, bottle creation, and optional GPTK4 integration through a graphical interface.

#### Step 1: Download the Patcher

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the latest **FineWine Patcher.app** release.
3. Move it to `/Applications` or your preferred location.

#### Step 2: Create the Patched CrossOver Copy

1. Launch **FineWine Patcher.app**.
2. Select your installed **CrossOver.app** (must be version 26.3).
3. Click **Create Patched Copy…** — this produces a patched CrossOver at `/Applications/CrossOver_Endfield_Patch.app` with a progress window.

#### Step 3: Automated Setup (Fresh Install)

For a fresh installation, use **Automated Setup…** from the Patcher's main page:

1. The Patcher creates the patched CrossOver copy.
2. Optionally installs **Apple's GPTK4 / D3DMetal 4**:
  - Mount Apple's *"Evaluation environment for Windows games …"* DMG first.
  - The Patcher reads it from your mounted copy — it is **never bundled or redistributed**.
3. Download the **Gryphline installer** from [endfield.gryphline.com](https://endfield.gryphline.com).
4. Review bottle settings:
  - Windows 11 64-bit
  - D3DMetal backend (or DXMT)
  - MetalFX / DLSS
  - MSync enabled
5. The Patcher creates the bottle in the patched app and starts the installer.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the **stock** CrossOver. Delete any launchers the stock app created under `~/Applications/CrossOver/` and re-create them from the patched copy.

#### Step 4: Launch the Game

Once installed, start the game with:

```bash
./scripts/launch-endfield.sh
```bash

Or use the direct Wine command (see [5. Run the Game](#5-run-the-game) below). The Gryphline launcher is only needed to install and update the game.

---

### Method 2: Manual Build from Source (CLI)

Use this method if you want full control over the build, need to audit the patches, or prefer the command line.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2: Install Build Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required Homebrew packages

brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system `bison` (2.3) on `PATH`. Verify with `which bison` — it must not be `/usr/bin/bison`.

#### Step 3: Enable Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 4: Build the Patched Wine

One-shot build (deps → fetch → patch → configure → build):

```bash
./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

Build logs are written to `build/<step>.log`. The terminal shows a live dashboard; set `NO_UI=1` for plain log output (useful in CI or piped output).

#### Step 5: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
3. Optionally replaces D3DMetal with GPTK4 if `GPTK_DIR` points at a mounted GPTK DMG.
4. Re-seals the bundle with an ad-hoc signature.
5. Verifies the signature.
6. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`.

**With GPTK4 (optional):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Step 6: Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh
```bash

This creates the `"Arknights Endfield"` bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync by default).

Then install the Gryphline launcher:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*, or:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe
```python

3. Keep the default install location, log in, and let the launcher download the game.

> [!IMPORTANT]
> Create the bottle **with the patched app, after patching**. CrossOver writes the creating app's bundle identifier into launchers it generates, so a bottle created in stock CrossOver keeps opening the stock app. If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

#### Step 7: Run the Game

The Gryphline launcher is only needed to install and update the game. Once installed, start the game directly:

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

To install or update the game, open the Gryphline launcher from the patched CrossOver's bottle page (**Start**). If its window closes immediately, start it through the direct wine path:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Verification Steps

### 1. Verify the Patched App Signature

After deployment, confirm the patched bundle verifies before first launch:

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

If macOS reports the app as "damaged" or binaries are killed with exit code 137, the signature seal is broken. Re-run `./scripts/swap-into-crossover.sh` to re-seal it.

### 2. Verify Bottle Creation

Confirm the bottle exists and has the correct settings:

```bash
ls ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endflower"/
grep "CX_GRAPHICS_BACKEND" ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

Expected: `CX_GRAPHICS_BACKEND = "d3dmetal"` (or `"dxmt"` if you chose DXMT).

### 3. Verify Game Launch

Launch the game and confirm it reaches the login screen:

```bash
./scripts/launch-endfield.sh
```bash

Check for:
- `using d3dmetal as the graphics backend` in logs (D3DMetal path)
- No `KeBugCheckEx` ACE errors
- Login screen renders successfully

### 4. Capture Debug Logs (if issues arise)

```bash

# Light logging (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/

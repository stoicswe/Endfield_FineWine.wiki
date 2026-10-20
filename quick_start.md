# Quick Start

Welcome to the **Endfield_FineWine** quick start guide. This page will walk you through getting **Arknights: Endfield** running on your Apple Silicon Mac using a custom-patched CrossOver Wine.

> **Status:** ✅ Working — verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## Table of Contents

1. [Requirements](#requirements)
2. [Method 1: Using the FineWine Patcher (Recommended)](#method-1-using-the-finewine-patcher-recommended)
3. [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
4. [Creating the Game Bottle](#creating-the-game-bottle)
5. [Installing the Game](#installing-the-game)
6. [Running the Game](#running-the-game)
7. [Graphics Settings & Performance](#graphics-settings--performance)
8. [Troubleshooting](#troubleshooting)

---

## Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, Pro, Max, Ultra). **Intel Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (needed to run x86_64 Wine on Apple Silicon). Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match the Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree; build takes ~10 min on a 10-core M4, longer on fewer cores |
| **The Game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling. Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

---

## Method 1: Using the FineWine Patcher (Recommended)

The easiest way to get started is with the **FineWine Patcher.app** — a GUI tool that automates the entire process.

### Step 1: Download the Patcher

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest release for your macOS version
3. Open the downloaded `.dmg` and drag **FineWine Patcher.app** to your Applications folder

### Step 2: Install Apple's GPTK4 (Optional but Recommended)

> **GPTK4 is highly recommended** for best performance (120 FPS, ~50% less RAM). It is **not bundled** — you must download it yourself.

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple ID (free Apple Developer account is sufficient)
3. Download **"Evaluation environment for Windows games 4.x"** (the DMG)
4. Mount the DMG
5. In the FineWine Patcher, check the **"Install GPTK4 / D3DMetal"** option
6. Point the patcher to the mounted DMG's `redist/lib/external` folder
7. The patcher will install GPTK4 into the patched CrossOver copy

### Step 3: Run the Patcher

1. Open **FineWine Patcher.app**
2. Select your CrossOver 26.3 installation
3. Choose your output location (default: `/Applications/CrossOver_Endfield_Patch.app`)
4. Enable **GPTK4** if you downloaded it
5. Click **Patch**

The patcher will:
- Copy CrossOver and swap in the patched Wine modules
- Install GPTK4's D3DMetal if selected
- Create a double-clickable `Arknights Endfield.app` launcher
- Re-seal the bundle with an ad-hoc signature

### Step 4: Create the Game Bottle

1. Open the patched CrossOver (`/Applications/CrossOver_Endfield_Patch.app`)
2. Click **+** → **"Create a new bottle"**
3. Settings:
  - **Name:** `Arknights Endfield`
  - **Windows Version:** Windows 11 (64-bit)
  - **Graphics:** D3DMetal (or DXMT — see [Graphics Settings](#graphics-settings--performance))
  - **DLSS:** Enable
  - **MSync:** Enable
4. Click **Create**

Or use the script:
```bash
./scripts/create-bottle.sh
```javascript

### Step 5: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In the patched CrossOver, select **Arknights Endfield** bottle
3. Click **Install Application into Bottle**
4. Select the downloaded `GRYPHLINK_<version>.exe`
5. Keep the default install location
6. Log in and let the launcher download the game files

### Step 6: Run the Game

**Double-click `Arknights Endfield.app`** in `/Applications/` — this opens the Gryphline launcher through the direct wine path (the GUI's Start button crashes the launcher's Chromium renderer).

Alternatively, start the game directly (bypassing the launcher):
```bash
./scripts/launch-endfield.sh
```bash

---

## Method 2: Manual Build and Installation

If you prefer full control or the patcher isn't available for your version, follow these steps.

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

```bash

# One-shot: deps -> fetch source -> apply patches -> configure -> build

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

### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies the signature
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
6. Creates a double-clickable `Arknights Endfield.app` launcher

**Manual swap (if you prefer):**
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

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept)

xattr -rd com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```javascript

### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher into it: download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com), use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`), keep the default install location, log in, and let the launcher download the game.

---

## Creating the Game Bottle

The bottle is the Windows "prefix" where the game lives. Here's how to set it up properly:

### Using the Script (Recommended)

```bash
./scripts/create-bottle.sh
```bash

This creates a bottle named `Arknights Endfield` with:
- **Windows 11 64-bit**
- **Graphics backend:** D3DMetal (or DXMT — see below)
- **DLSS:** Enabled
- **MSync:** Enabled

### Manual Bottle Creation

1. Open the patched CrossOver (`/Applications/CrossOver_Endfield_Patch.app`)
2. Click **+** → **"Create a new bottle"**
3. Configure:
  - **Bottle Name:** `Arknights Endfield`
  - **Windows Version:** Windows 11 (64-bit)
  - **Graphics:** D3DMetal (or DXMT)
  - **DLSS (MetalFX):** Enable
  - **MSync:** Enable
4. Click **Create**

### Bottle Configuration Options

| Setting | Key | Recommended Value | Notes |
|---|---|---|---|
| Graphics Backend | `CX_GRAPHICS_BACKEND` | `dxmt` or `d3dmetal` | See [Graphics Settings](#graphics-settings--performance) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` | For D3DMetal backend |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` | For DXMT backend (needs NGX fix for DLSS) |
| MSync | `WINEMSYNC` | `1` | Improves performance |

---

## Installing the Game

### Step 1: Download the Launcher

1. Go to [endfield.gryphline.com](https://endfield.gryphline.com)
2. Sign in with your account
3. Download the Windows launcher (`GRYPHLINK_<version>.exe`)

### Step 2: Install into the Bottle

**Option A: Via CrossOver GUI**
1. Open patched CrossOver
2. Select **Arknights Endfield** bottle
3. Click **Install Application into Bottle**
4. Select the downloaded launcher executable
5. Keep the default install location
6. Wait for installation to complete

**Option B: Via Command Line**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

### Step 3: Log In and Download

1. Double-click **`Arknights Endfield.app`** to open the launcher
2. Log in with your account
3. The launcher will download the game files
4. Once complete, you can start the game from the launcher

---

## Running the Game

### Method 1: Via the Launcher Alias (Recommended)

Double-click **`Arknights Endfield.app`** in `/Applications/`. This opens the Gryphline launcher through the direct wine path — use it to install, update, and play.

> **Why an alias at all?** The launcher's Chromium web UI crashes when started from the CrossOver app's bottle **Start** button, but it stays up when started via the direct `wine --cx-app` path this app uses.

### Method 2: Direct Game Launch

Once the game is installed, you can start it directly (bypassing the launcher):

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Launch Options

| Option | Description |
|---|---|
| `-force-d3d11` | **Required.** Forces DirectX 11 mode (game defaults to Vulkan/DX12 which don't work) |
| `GFXARGS` | Pass additional graphics args, e.g. `GFXARGS="-force-d3d11 -dx11" ./scripts/launch-endfield.sh` |
| `DEBUG=light` | Enable Wine error logging (light — cheap enough to leave on) |
| `DEBUG=1` | Enable full CrossOver debug logging (heavy) |

---

## Graphics Settings & Performance

### The DirectX 11 Rule

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, neither of which works well under CrossOver 26.3.

- Start the game with the Gryphline launcher's **"Launch with DirectX 11"** (dropdown next to Start), which passes `-force-d3d11`
- Or launch `Endfield.exe` with `-force-d3d11` yourself

### Backend Selection

| Backend | Flag | Rendering | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader compilation stutter |

**Recommended configuration:**
- **CrossOver Backend:** `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch Flag:** `-force-d3d11`
- **Upscaling:** **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix

### Performance Expectations

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro

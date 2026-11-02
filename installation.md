# Endfield_FineWine Installation Documentation

## Project Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables Arknights: Endfield to run on Apple Silicon macOS. This documentation covers the complete installation process, from system requirements through verification and troubleshooting.

> ⚠️ **Important:** These patches for CrossOver are provided as-is. While the patches allow the Endfield anti-cheat to operate on macOS, usage carries associated risks. You must own a licensed copy of Arknights: Endfield and CrossOver.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## 📋 System Requirements & Prerequisites

| Requirement | Specification |
|-------------|---------------|
| **Hardware** | Apple Silicon Mac (M1, M2, M3, or M4 series). Intel-based Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed edition from [CodeWeavers](https://www.codeweavers.com/crossover). |
| **Disk Space** | ~5 GB for the build tree; additional space for the game and bottle. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The Game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher. |
| **GPTK4** *(highly recommended)* | Apple's Game Porting Toolkit 4 for optimal performance (120 FPS, ~50% RAM reduction). |

> **Performance Note:** On the reference M4 Pro (24 GB RAM), the game achieves ~120 FPS on Max settings with DXMT + `-force-d3d11`. Memory is the primary constraint on 16 GB Macs.

---

## 🛠️ Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The Patcher.app provides a graphical interface for building and deploying the patched CrossOver.

#### Steps:

1. **Download the Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

2. **Create a Patched Copy:**
  - Open Patcher.app
  - Select **"Create Patched Copy..."** to produce a patched CrossOver with the necessary Wine modules
  - Or select **"Automated Setup..."** which performs the entire fresh install process

3. **Automated Setup Details:**
  - Creates the patched CrossOver copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (requires mounting Apple's DMG)
  - Prompts you to download the Gryphline installer
  - Creates the bottle in the patched app with optimal settings
  - Starts the Gryphline installer

4. **Launch the Game:**
  - Open `/Applications/CrossOver_Endfield_Patch.app`
  - Start the game from the Gryphline launcher
  - Select **"Launch with DirectX 11"** from the dropdown next to the Start button

#### Manual Build and Installation (Alternative Method)

For complete control or if the Patcher.app isn't suitable:

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 3. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the bottle and install the game

./scripts/create-bottle.sh

# 5. Open the patched app and launch

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Method 2: Manual Build Steps (Step-by-Step)

If you prefer to run each step individually:

```bash

# Build dependencies

./scripts/build-wine.sh deps

# Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# Apply all 24 patches

./scripts/build-wine.sh apply

# Configure (64-bit only, under Rosetta)

./scripts/build-wine.sh configure

# Build Wine

./scripts/build-wine.sh build
```bash

---

## 📦 Dependency Installation

### Homebrew Packages

```bash

# Install required dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2
```python

> ⚠️ **Critical:** Ensure `bison` version ≥ 3.0. Homebrew's system `bison` (v2.3) will cause configure to fail. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### CrossOver 26.3

1. Purchase and install CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover)
2. **Important:** The build and swap scripts require CrossOver 26.3 specifically. Earlier or later versions may have incompatible Wine ABIs.

---

## 🏗️ Build & Deployment Workflow

### Full One-Shot Build

```bash
cd Endfield_FineWine

# Build and deploy in sequence

./scripts/build-wine.sh all                    # Build patched Wine
./scripts/swap-into-crossover.sh             # Deploy to CrossOver
./scripts/create-bottle.sh                   # Create bottle + install Gryphline
open /Applications/CrossOver_Endfield_Patch.app  # Launch the game
```bash

### Step-by-Step Manual Workflow

#### 1. Build Patched Wine

```bash
./scripts/build-wine.sh all
```bash

**Notes:**
- Build time: ~20-60 minutes on a 10-core M4
- Set `NO_UI=1` to force plain log output instead of live UI
- Full output written to `build/<step>.log`

#### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

**What this does:**
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the 3 patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Optionally integrates GPTK4/D3DMetal if `GPTK_DIR` is set
- Re-seals the bundle with ad-hoc signature
- Moves it to `/Applications/CrossOver_Endfield_Patch.app`

#### 3. Create Bottle & Install Game

```bash
./scripts/create-bottle.sh
```bash

**Bottle Configuration:**
- Creates bottle named "Arknights Endfield"
- Default settings: Windows 11 64-bit, D3DMetal + DLSS + MSync
- Can set backend, upscaler, and MSync options
- `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings to existing bottle

**Then install the game:**
```bash

# Using CrossOver GUI

# Or via command line:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe
```bash

#### 4. Launch the Game

**Primary method (supported):**
```bash

# From the Gryphline launcher:

# 1. Open the launcher from the patched CrossOver's bottle page (Start)

# 2. Choose "Launch with DirectX 11" from the dropdown next to Start

```bash

**Alternative (unsupported, for reference):**
```bash
./scripts/launch-endfield.sh

# Or directly:

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## ✅ Verification Steps

After installation, verify the setup:

1. **Launch the game** from the Gryphline launcher with "Launch with DirectX 11" selected

2. **Check the graphics backend:**
  - Ensure `CX_GRAPHICS_BACKEND` is set to `dxmt` or `d3dmetal`
  - Verify in CrossOver bottle Advanced Settings

3. **Performance check:**
  - On M4 Pro: expect ~120 FPS on Max settings
  - On M3/M4 base: expect 45-60 FPS depending on settings

4. **Anti-cheat status:**
  - The game should reach the login screen
  - ACE anti-cheat should pass without "driver error 13"

5. **Registry check (optional):**
   ```bash
   defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleVersion
```bash

---

## 🐛 Troubleshooting Common Issues

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Broken code-signature seal after module swapping.

**Fix:**
```bash

# Remove quarantine and re-seal

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

### "Opens the stock CrossOver instead of patched"

**Cause:** Bottle launchers created before patching remain bound to stock CrossOver.

**Fix:**
1. Quit both CrossOver apps
2. Delete stock launchers from `~/Applications/CrossOver/...`
3. Re-create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**

### Black screen / white screen after game update

**Cause:** Game update resets renderer to DirectX 12, which doesn't work under CrossOver 26.3.

**Fix:**
- Use the launcher's **"Launch with DirectX 11"** dropdown
- Or launch with `-force-d3d11` flag
- Vulkan also works through patched MoltenVK

### DLSS turns scene black (DXMT 0.80 bug)

**Cause:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug.

**Fix:**
- Use **TAAU** or **AMD FSR3** with stock DXMT 0.80
- Or use a DXMT build with the [NGX fix](https://github.com/3Shain/dxmt/pull/235)
- Enable **MetalFX DLSS** only with patched DXMT

### Memory-pressure freeze on 16 GB Macs

**Symptoms:** Game freezes with sound still playing after teleporting to large areas.

**Fix:**
- Quit background apps (browser, Discord, etc.)
- Lower texture quality and resolution
- Cap frame rate at 60 FPS
- Watch for swap usage > 6 GB as early warning

---

## 📚 Related Documentation

- **[installation.md](installation.md)** - Full installation & setup guide
- **[graphics-performance.md](graphics-performance.md)** - Graphics backends, GPTK4 upgrade, performance tuning
- **[troubleshooting.md](troubleshooting.md)** - Common failures and fixes
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** - Memory-constrained Mac behavior
- **[technical.md](technical.md)** - Under-the-hood architecture deep dive
- **[13-working-solution.md](13-working-solution.md)** - The complete working solution summary
- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** - Graphics backend selection and GPTK4 details

## 🔗 Project Links

- **GitHub Repository:** [https://github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases:** [https://github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **FineWine Patcher:** [patcher-app/README.md](../patcher-app/README.md)
- **CodeWeavers CrossOver:** [https://www.codeweavers.com/crossover](https://www.codeweavers.com/crossover)
- **Apple Game Porting Toolkit:** [https://developer.apple.com/games/game-porting-toolkit/](https://developer.apple.com/games/game-porting-toolkit/)

---

*Documentation generated from the Endfield_FineWine project. Last updated: 2026. Keep your CrossOver and game updated for best compatibility.*

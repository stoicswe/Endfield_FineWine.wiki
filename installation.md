# Endfield_FineWine — Installation Documentation

**Endfield_FineWine** is a set of patches, scripts, and documentation that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched **CrossOver Wine**. It patches CrossOver's Wine modules (LGPL) to get past the VMProtect/TenProtect protector and the ACE anti-cheat, then configures the graphics backend for playable performance.

> ⚠️ **Important:** This project is **macOS (Apple Silicon) only**. It is not a Python package, Node module, or containerized application. There are **no `pip`, `conda`, or `docker` installation methods**. You bring your own licensed copies of CrossOver, Apple's Game Porting Toolkit (optional), and Arknights: Endfield.

---

## Table of Contents

1. [Supported Platforms](#supported-platforms)
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)
3. [Installation Methods](#installation-methods)
4. [Step-by-Step Installation](#step-by-step-installation)
5. [Dependency Installation](#dependency-installation)
6. [Verification Steps](#verification-steps)
7. [Platform-Specific Instructions](#platform-specific-instructions)
8. [Troubleshooting](#troubleshooting)
9. [Related Documentation](#related-documentation)
10. [License & Ethics](#license--ethics)

---

## Supported Platforms

| Platform | Supported | Notes |
|----------|-----------|-------|
| **macOS (Apple Silicon / M-series)** | ✅ Yes | Required. Tested on M4 Pro, M3, M4. |
| macOS (Intel) | ❌ No | Rosetta 2 and the patched Wine are x86_64-only. |
| Windows | ❌ No | This is a macOS compatibility layer for CrossOver. |
| Linux | ❌ No | Related work exists in dw-proton, but this repo targets macOS/CrossOver. |

> **MacBook Air is OFF-LIMITS.** MacBook Air models have no active cooling. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## System Requirements & Prerequisites

### Hardware

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | Apple Silicon M-series | M4 Pro / M3 Pro / M4 Max (12-core) |
| **RAM** | 16 GB unified memory | 24 GB+ unified memory |
| **Storage** | ~5 GB free (build tree) | ~10 GB+ (bottle + game assets) |
| **Cooling** | Active (fans) | Actively cooled MacBook Pro / Mac Studio / Mac mini |

### Software

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover). Modules must match Wine 11.0 ABI. |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) — Apple Silicon path `/opt/homebrew` |
| **Arknights: Endfield** | Licensed copy | Installed via the Gryphline launcher into a CrossOver bottle |
| **GPTK4 / D3DMetal 4** | Optional | Apple's Game Porting Toolkit 4 — download from Apple, never bundled |

### Build Time & Disk

- **Disk:** ~5 GB for the build tree
- **Time:** ~10–60 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner

---

## Installation Methods

There are three ways to install Endfield_FineWine:

| Method | Best For | Difficulty |
|--------|----------|------------|
| **Method 1: FineWine Patcher.app (GUI)** | First-time users, one-click setup | Easy |
| **Method 2: Manual Build & Scripts (CLI)** | Advanced users, auditable deployment, forks | Moderate |
| **Method 3: Automated Setup (via Patcher)** | Fresh installs, end-to-end bottle creation | Easy |

> `pip`, `conda`, and `docker` are **not applicable** to this project. It is a collection of shell scripts, Swift tooling, and Wine patches, not a Python package or container image.

---

## Step-by-Step Installation

### Phase 0: Prepare Your Mac

1. **Install Rosetta 2** (required — the patched Wine is x86_64):
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

2. **Install Xcode Command Line Tools**:
   ```bash
   xcode-select --install
```bash

3. **Install Homebrew** (if not already installed):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

4. **Install CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover) and activate your license.

5. **Optional: Download Apple GPTK4** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). Mount the *"Evaluation environment for Windows games …"* DMG when prompted during setup. It is never bundled or redistributed.

---

### Method 1: FineWine Patcher.app (Recommended GUI)

The **FineWine Patcher.app** performs the module swap, code-signing, and optional GPTK4 integration without requiring developer tools.

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open **FineWine Patcher.app**.
3. Select your installed **CrossOver.app** on the main page.
4. Click **Create Patched Copy…** — this produces `/Applications/CrossOver_Endfield_Patch.app` with a progress window.
5. (Optional) Click **Automated Setup…** to perform the full fresh install:
  - Creates the patched copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (from a DMG you mount)
  - Asks you to download the Gryphline installer
  - Creates the bottle (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  - Starts the installer
6. Once the game is installed, launch it with:
   ```bash
   ./scripts/launch-endfield.sh
```bash
   Or from the patched CrossOver app (not the stock app).

---

### Method 2: Manual Build & Scripts (Source / CLI)

This method gives you full control and is suitable for auditing or contributing.

#### 1. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### 2. Build the Patched Wine

One-shot build (deps → fetch → patch → configure → build):

```bash
./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.

#### 3. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- Optionally replaces D3DMetal with GPTK4 if `GPTK_DIR` is set
- Re-seals the bundle with an ad-hoc signature
- Verifies the bundle
- Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

#### 4. Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh
```bash

This creates the `"Arknights Endfield"` bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*, or:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children \
     ~/Downloads/GRYPHLINK_*.exe
```python
3. Log in and let the launcher download the game.

> **Important:** Create the bottle with the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver. CrossOver stamps every launcher with the bundle identifier of the app that created it.

#### 5. Run the Game

The Gryphline launcher is only needed to install and update the game. Once installed, start the game directly:

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

To launch the Gryphline launcher directly (if the GUI Start button crashes):

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

### Method 3: Automated Setup (via Patcher)

If you are using **FineWine Patcher.app**:

1. Select CrossOver on the main page.
2. Click **Automated Setup…**.
3. Follow the prompts:
  - Patched copy creation
  - Optional GPTK4 / D3DMetal 4 installation (mount the Apple DMG first)
  - Gryphline installer download
  - Bottle settings review (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  - Bottle creation and installer launch
4. After installation, use `scripts/launch-endfield.sh` to start the game.

---

## Dependency Installation

### Build Dependencies (Homebrew)

```bash
brew install bison mingw-w64 meson pkg-config
```bash

Additional runtime libraries may be pulled automatically:
- `freetype`, `gnutls`, `molten-vk`, `sdl2`
- `gphoto2`, `gst-plugins-base`, `krb5`, `sane-backends`

> **Critical:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS system `bison` (2.3) on `PATH`. Verify with:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> ```

### CrossOver Dependencies

| Dependency | Source | Notes |
|------------|--------|-------|
| CrossOver 26.3 | [codeweavers.com](https://www.codeweavers.com/crossover) | Licensed copy required |
| Rosetta 2 | Apple | `softwareupdate --install-rosetta --agree-to-license` |
| GPTK4 / D3DMetal 4 | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) | Optional; never bundled |

### Game Dependencies

| Dependency | Source | Notes |
|------------|--------|-------|
| Arknights: Endfield | [endfield.gryphline.com](https://endfield.gryphline.com) | Licensed copy; installed via Gryphline launcher |

---

## Verification Steps

### 1. Verify the Patched CrossOver Bundle

Before launching, confirm the bundle seal is intact:

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

### 2. Verify Patched Modules Are Loaded

Launch the game and check that D3DMetal is active:

```bash

# Look for this line in the log:

# set_graphics_backend using d3dmetal as the graphics backend

DEBUG

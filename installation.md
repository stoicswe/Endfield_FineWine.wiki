# Endfield_FineWine Installation Documentation

> **⚠️ Important:** This project provides compatibility patches and scripts to run *Arknights: Endfield* on Apple Silicon macOS via a custom-patched CrossOver Wine. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you must supply licensed copies of each. See the [LICENSE](LICENSE) and [README](../README.md) for full ethical and legal notes.

---

## Overview

Endfield_FineWine is a set of patches, scripts, and documentation that enables *Arknights: Endfield* to run on Apple Silicon macOS under CrossOver Wine. The solution combines:

- **Two Rosetta 2 signal-handling fixes** (NOP skipping + privileged instruction classification)
- **Port of dw-proton anti-cheat patches** (ACE kernel backports, int3 dispatcher spoof, QPC timing)
- **Surgical module swapping** into CrossOver (only 3 core Wine modules)
- **Graphics backend configuration** (DXMT, D3DMetal, DXVK, or Vulkan via MoltenVK)

The project is structured as a build-once, deploy-into-CrossOver workflow. The following documentation guides you through every step, from prerequisites to a working game launch.

---

## System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4) | MacBook Pro/Mac Studio/Mac Mini (actively cooled) |
| **macOS** | 15 (Sequoia) or newer | 27.0+ (tested) |
| **CrossOver** | 26.3 (licensed) | 26.3 |
| **Rosetta 2** | Required | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Disk space** | ~5 GB for build tree | ~5 GB + game size |
| **Memory** | 16 GB+ | 24 GB+ (M4 Pro tested at 120 FPS) |
| **Game** | Licensed *Arknights: Endfield* via Gryphline | Licensed *Arknights: Endfield* |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta translation will thermal-throttle quickly.

---

## Installation Methods

### 1. Using the FineWine Patcher.app (Recommended)

The GUI-driven **FineWine Patcher** automates the entire workflow: builds patched Wine, deploys into CrossOver, creates the bottle, and installs the game.

**Steps:**

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Run `Endfield_FineWine Patcher.app` (macOS may require right-click → Open on first launch).
3. Follow the on-screen steps:
  - **Create Patched Copy** — produces a patched CrossOver.app with anti-cheat modules swapped in.
  - **Automated Setup** — optionally installs Apple's GPTK4/D3DMetal 4 (requires mounting the Apple "Evaluation environment for Windows games" DMG), creates the bottle, and starts the Gryphline installer.
4. Launch the game from the Gryphline launcher, selecting **Launch with DirectX 11** from the dropdown next to **Start**.

> The patcher also handles code-signing, bundle identifier swaps, and rpath configuration automatically.

**CLI alternative (same under-the-hood steps):**
```bash

# Clone your fork

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle and install game

./scripts/create-bottle.sh

# Open the patched app

open /Applications/CrossOver_Endfield_Patch.app
```bash

### 2. Manual Build and Installation

Use this method if you prefer auditing each step or need to customize the deployment.

#### Prerequisites (install via Homebrew)

```bash

# Core build tools

brew install bison flex mingw-w64 pkg-config git make

# Runtime libraries (Apple Silicon)

brew install freetype gnutls molten-vk sdl2
```bash

#### Build Patched Wine

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine (deps → fetch → patch → configure → build)

# This takes ~20–60 min on a 10-core M4; longer on fewer cores

./scripts/build-wine.sh all

# Optional: step-by-step if you need to inspect

./scripts/build-wine.sh deps       # install build dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # configure (under `arch -x86_64`)
./scripts-build-wine.sh build      # make -j
```bash

#### Deploy into CrossOver

```bash

# Copy CrossOver and swap in patched modules

./scripts/swap-into-crossover.sh
```bash

This script:
- Copies `/Applications/CrossOver.app` into a staging folder
- Replaces 3 modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with patched versions
- Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`
- Re-signs the bundle with an ad-hoc signature
- Moves the result to `/Applications/CrossOver_Endfield_Patch.app`

#### Create Bottle and Install Game

```bash

# Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```bash

Then install the game:

```bash

# Using CrossOver GUI

# CrossOver → Arknights Endfield → Install Application into Bottle

# Download the Windows launcher from https://endfield.gryphline.com

# Log in, let the launcher download the game

# Or via CLI (keeps the bottle's registry clean)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe
```bash

#### Run the Game

**Supported methods:**

- **Via Gryphline launcher:** Open the patched CrossOver, go to the bottle page, click **Start**, then choose **Launch with DirectX 11** from the dropdown next to **Start**.
- **Direct launch (unsupported, reference only):**
  ```bash

# Via the launch script (handles wineserver cleanup, graphics args)

  ./scripts/launch-endfield.sh

# Or invoke wine directly

  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
    --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
    -force-d3d11
```html

> **⚠️ Direct `Endfield.exe` launches are not supported** and may stop at a black window on recent game builds. Always use the Gryphline launcher when possible.

---

## Dependencies

| Category | Packages / Components |
|----------|----------------------|
| **Build tools** | `bison` (≥3.0, put first on PATH), `flex`, `mingw-w64`, `pkg-config`, `git`, `make` |
| **Runtime (macOS)** | `freetype`, `gnutls`, `molten-vk`, `sdl2` (via Homebrew) |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed copy of **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Apple GPTK4 (optional)** | Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/); mount the "Evaluation environment for Windows games …" DMG. Not bundled — you supply the DMG. |
| **The game** | Licensed *Arknights: Endfield* from [endfield.gryphline.com](https://endfield.gryphline.com) |

> **No pip/conda packages exist** for this project. Installation is exclusively via the methods above (source build or Patcher.app).

---

## Verification Steps

After installation, verify the setup with these checks:

1. **Launch the game** from the Gryphline launcher (or via `scripts/launch-endfield.sh`).
2. **Check the FPS** — on an M4 Pro at Max settings with DXMT + `-force-d3d11`, expect ~120 FPS.
3. **Inspect the debug log** (if needed):
   ```bash
   CX_LOG="$HOME/endfield-cxlog.txt" \
   "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
     --bottle "Arknights Endfield" --debugmsg "+process,+module,+loaddll" \
     --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > "$HOME/endfield-wine.log" 2>&1
```bash
4. **Confirm the patched modules are loaded:**
   ```bash
   defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleIdentifier

# Should output: com.codeweavers.CrossOvEF

```bash
5. **Check the bottle backend:**
   ```bash
   grep "CX_GRAPHICS_BACKEND" ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should show: DXMT or D3DMetal

```bash

If the game launches to the login screen and renders, the installation is successful.

---

## Troubleshooting

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Bundle seal broken or quarantine xattr present | Run: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **White/blank screen on launch** | Game reset renderer to DirectX 12 | In the Gryphline launcher, select **Launch with DirectX 11** from the dropdown next to **Start**. Alternatively, launch with `-force-d3d11`. |
| **DLSS turns scene black** | DXMT 0.80 NGX resource-parameter bug | Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. For DLSS, install a DXMT build with the [NGX fix](https://github.com/3Shain/dxmt/pull/235) (not included in FineWine 1.2.3). |
| **ACE "driver error 13"** | Patched modules not loading or wrong CrossOver version | Ensure you are using **CrossOver 26.3** and have run `swap-into-crossover.sh` after building. Verify the three patched modules are in place. |
| **Launcher crashes immediately (QtWebEngine)** | Chromium renderer incompatibility under Wine | Use the **direct `wine` path** instead of the GUI's **Start** button: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`. |
| **Game freezes with sound still playing (16 GB Mac)** | Memory-pressure freeze (swap near full) | Quit all background apps before launching. Cap frame rate at 6

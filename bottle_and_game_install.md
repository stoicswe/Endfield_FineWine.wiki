# Endfield_FineWine Installation Guide

> **Run Arknights: Endfield on Apple Silicon macOS** through a custom-patched CrossOver Wine. This guide covers all installation methods, system requirements, and troubleshooting.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method 1: Using the Patcher.app (Recommended)](#method-1-using-the-patcherapp-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
4. [Platform-Specific Instructions](#platform-specific-instructions)
5. [Dependency Installation](#dependency-installation)
6. [Verification Steps](#verification-steps)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / Time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |
| **The Game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

---

## Prerequisites

Before installing, ensure you have:

1. **Apple Silicon Mac** running macOS 15+
2. **Rosetta 2** installed:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
3. **Xcode Command Line Tools**:
   ```bash
   xcode-select --install
```bash
4. **Homebrew** (Apple Silicon, `/opt/homebrew`):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash
5. **Licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover)
6. **Arknights: Endfield** game license

---

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

The easiest way to install Endfield_FineWine is using the pre-built patcher application.

#### Steps:

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)

2. **Download Apple's GPTK4** (optional but recommended):
  - Visit [Apple Developer - Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Download "Evaluation environment for Windows games 4.x"
  - Mount the DMG file

3. **Run the Patcher.app**:
  - Open the downloaded `FineWine Patcher.app`
  - If you mounted the GPTK4 DMG, the patcher will detect it and offer to install D3DMetal
  - Follow the on-screen instructions

4. **Create the bottle**:
  - The patcher will automatically create an "Arknights Endfield" bottle with optimal settings
  - Or run manually:
     ```bash
     ./scripts/create-bottle.sh
```bash

5. **Install the game**:
  - Launch `CrossOver_Endfield_Patch.app` (NOT the stock CrossOver)
  - Install the Gryphline launcher into the "Arknights Endfield" bottle
  - Download and install Arknights: Endfield through the launcher

6. **Launch the game**:
  - Use the Gryphline launcher's dropdown next to Start → "Launch with DirectX 11"
  - Or launch directly with `-force-d3d11` flag

### Method 2: Manual Build and Installation

For advanced users who want full control over the build process.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash
./scripts/build-wine.sh deps
```bash

This installs Homebrew dependencies: bison, mingw-w64, meson, pkg-config, etc.

#### Step 3: Build the Patched Wine

```bash
./scripts/build-wine.sh all
```python

This runs the complete build pipeline:
- `deps` — Install Homebrew dependencies
- `fetch` — Download CrossOver 26.3 Wine source (~142 MB)
- `apply` — Apply all 24 patches
- `configure` — Configure 64-bit-only build under `arch -x86_64`
- `build` — Compile the patched Wine

> **Note:** No `cx-llvm` / `win32on64` needed. Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.

#### Step 4: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Optionally installs GPTK4's D3DMetal if `GPTK_DIR` points at it
4. Re-seals the bundle with an ad-hoc signature
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

#### Step 5: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal + DLSS + MSync enabled

#### Step 6: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or use the command line:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children \
     ~/Downloads/GRYPHLINK_<version>.exe
```javascript
4. Keep the default install location
5. Log in and let the launcher download the game

#### Step 7: Run the Game

**From the Gryphline launcher (recommended):**
1. Open **`CrossOver_Endfield_Patch`** (NOT the stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

**Or start Endfield.exe directly:**
```bash
./scripts/launch-endfield.sh
```bash

Or invoke wine directly:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Platform-Specific Instructions

### macOS (Apple Silicon)

This project is **exclusively for Apple Silicon Macs**. Intel Macs are not supported.

**Key macOS-specific steps:**
- Install Rosetta 2 (required for the x86_64 Wine build)
- Use CrossOver 26.3 specifically (the swapped modules must match the build's Wine 11.0 ABI)
- The patched Wine is x86_64 and runs under Rosetta 2 translation

### Windows

Endfield_FineWine is **not applicable** on Windows. This project provides macOS compatibility patches for CrossOver Wine.

### Linux

Endfield_FineWine is **not applicable** on Linux. For Linux, use [dw-proton](https://dawn.wine/) directly, which this project ports patches from.

---

## Dependency Installation

### Homebrew Dependencies

The build script automatically installs these, but you can install them manually:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

---

## Verification Steps

After installation, verify everything is working correctly:

### 1. Verify the Patched App

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

### 2. Verify the Bottle Configuration

Check the bottle settings:
```bash
cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

You should see:
```bash
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "0"
```text

### 3. Verify the Game Launches

1. Open `CrossOver_Endfield_Patch.app`
2. Launch the game with DirectX 11 mode
3. The game should reach the login screen

### 4. Check Debug Logs

For troubleshooting, capture debug logs:
```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

Or for full logs:
```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

---

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3.

#### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run:
```bash
./scripts/swap-into-crossover.sh
```bash

If you edited files inside the patched app by hand, re-seal it:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

#### White / blank screen

The game shipped an update that reset its renderer to Vulkan or DirectX 12. **Fix: run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button), or launch Unity with `-force-d3d11`.

#### Black screen on later launches

Delete the game's registry data:
```bash

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield and …\Gryphline\sdk_data\…

```bash

#### High Resolution Mode renders a white screen

Leave High Resolution Mode off.

#### Two copies of the game running

Quit both and start one. They fight over the same files.

#### Freeze with sound still playing on a 16 GB Mac

See [14-performance-on-16gb-macs.md](docs/project-information/14-performance-on-16gb-macs.md) for memory-pressure handling.

### Graphics-Specific Issues

#### NVIDIA DLSS causes black screen

**Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

#### Vulkan mode black screen after changing FPS or V-Sync

CrossOver's MoltenVK doesn't survive the game recreating its swapchain. Force-close with:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python

#### Vulkan mode: bushes/grass render as odd, stretched polygons

Delete the game's pipeline cache:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

---

## Related Documentation

For more detailed information, see:

- **[installation.md](docs/project-information/installation.md)** — Full installation and setup guide
- **[graphics-performance.md](docs/project-information/graphics-performance.md)** — Graphics backends and GPTK4 upgrade
- **[troubleshooting.md](docs/project-information/troubleshooting.md)** — Common failures and fixes
- **[technical.md](docs/project-information/technical.md)** — Technical architecture deep dive
- **[14-performance-on-16gb-macs.md](docs/project-information/14-performance-on-16gb-macs.md)** — Performance on memory-constrained Macs
- **[patches/README.md](patches/README.md)** — Wine patch inventory and licensing
- **[scripts/README.md](scripts/README.md)** — Script documentation
- **[patcher-app/README.md](patcher-app/README.md)** — FineWine Patcher.app GUI documentation

### Research Documentation

- **[13-working-solution.md](docs/project-information/13-working-solution.md)** — The complete working solution
- **[10-milestone-1-results.md](docs/project-information/10-milestone-1-results.md)** — Failure signature analysis
- **[12-stage1-protector-fault.md](docs/project-information/12-stage1-protector-fault.md)** — Stage 1 protector fault investigation
- **[02-dwproton-ace-patches.md](docs/project-information/02-dwproton-ace-patches.md)** — dw-proton ACE patch inventory

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license)
- This repo's source does not include Wine, CrossOver, Apple's GPTK, or the game — you bring your own licensed copies.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to contribute.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer

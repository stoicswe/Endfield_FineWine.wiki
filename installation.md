# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat solutions and graphics optimization.

## Quick Start

> **⚠️ Important:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every program launcher it creates with its bundle identifier, so a bottle created in the stock CrossOver keeps opening the stock app.

## Installation Methods

### Method 1: Using FineWine Patcher.app (Recommended)

The easiest installation method uses the FineWine Patcher.app available on the releases page.

#### Prerequisites

- Apple Silicon Mac (M-series)
- macOS 15 (Sequoia) or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- Licensed CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
- Xcode Command Line Tools (`xcode-select --install`)

#### Installation Steps

1. **Download the Patcher**
   ```bash

# Download the latest FineWine Patcher from releases

# Open the .app file to install

```sql

2. **Create Patched Copy**
  - Launch FineWine Patcher.app
  - Select "Create Patched Copy…" to create the patched CrossOver

3. **Automated Setup**
  - Select the CrossOver you want to patch
  - Choose optional GPTK4/D3DMetal installation (requires mounting Apple's DMG)
  - Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Create the "Arknights Endfield" bottle in the patched app
  - Download and install the Gryphline launcher

4. **Run the Game**
  - Start the game from the Gryphline launcher
  - Select "Launch with DirectX 11" from the dropdown next to Start

### Method 2: Manual Build and Installation

#### System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) - Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for build tree; build ~10-60 min |

#### Step-by-Step Manual Installation

1. **Clone and Navigate to Repository**
   ```bash
   git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

2. **Build the Patched Wine**
   ```bash

# One-shot: deps -> fetch source -> apply patches -> configure -> build (~10-60 min)

   ./scripts/build-wine.sh all
```bash

   Or step by step:
   ```bash
   ./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
   ./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
   ./scripts/build-wine.sh apply      # git apply all 24 patches
   ./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
   ./scripts/build-wine.sh build      # make -j
```bash

3. **Deploy into CrossOver**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

4. **Create the Bottle**
   ```bash
   ./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

5. **Install the Game**
  - Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
  - Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Keep default install location, log in, and let the launcher download the game

6. **Run the Game**
   ```bash

# From the patched CrossOver app

   open /Applications/CrossOver_Endfield_Patch.app
   
# Or via command line

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
     --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Method 3: Using NotProton Integration (Steam)

For Steam users who want to use FineWine with NotProton:

1. **Register FineWine in NotProton**
   ```bash
   ./scripts/notproton-register.sh
```bash

2. **Configure Steam**
  - Right-click **Arknights: Endfield** in Steam Library
  - **Properties…** → **Compatibility** → check "Force the use of a specific Steam Play compatibility tool"
  - Select **CrossOver 26.3 - Endfield FineWine - Rosetta** from dropdown
  - Add launch option: `-force-d3d11`

## Dependencies Installation

### Homebrew Dependencies

```bash

# Required for building Wine

brew install bison gnutar mingw-w64 meson pkg-config

# For specific build steps

brew install git wget cmake
```bash

### System Dependencies

```bash

# macOS command line tools

xcode-select --install

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Verify installation

arch -x86_64 uname -m  # Should show x86_64
```bash

## Verification Steps

### After Installation

1. **Verify Patched CrossOver**
   ```bash

# Check if patched app exists

   ls -la /Applications/CrossOver_Endfield_Patch.app
   
# Verify signature

   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Test Bottle Creation**
   ```bash

# Check if bottle exists

   ls -la ~/Library/Application\ Support/CrossOver/Bottles/
   
# Verify bottle configuration

   cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

3. **Launch the Game**
   ```bash

# Test launcher launch

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
     --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

4. **Check Graphics Backend**
   ```bash

# Verify DX11 is being used

# Look for "using d3dmetal as the graphics backend" in logs

```text

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. Download from [codeweavers.com](https://www.codeweavers.com/crossover) and verify version.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run the swap script:
```bash
./scripts/swap-into-crossover.sh
```bash

### Issue 3: Launcher crashes immediately

**Solution:** Use the direct wine command instead:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 4: White screen after game update

**Solution:** Force DirectX 11:
1. In the Gryphline launcher, select "Launch with DirectX 11" from the dropdown
2. Or launch with `-force-d3d11` flag

### Issue 5: Missing dependencies during build

**Solution:** Install all required Homebrew packages:
```bash
brew install bison gnutar mingw-w64 meson pkg-config git wget cmake
```bash

## Advanced Configuration

### Setting Graphics Backend

```bash

# Set backend to DXMT (recommended for performance)

UPDATE=1 BACKEND=dxmt ./scripts/create-bottle.sh

# Set backend to D3DMetal

UPDATE=1 BACKEND=d3dmetal ./scripts/create-bottle.sh

# Enable Metal Performance HUD

METAL_HUD=1 ./scripts/create-bottle.sh
```bash

### Installing GPTK4 (Optional)

```bash

# Mount Apple's GPTK DMG first

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Related Documentation

- **[Installation Guide](docs/installation.md)** - Detailed step-by-step instructions
- **[Graphics & Performance](docs/graphics-performance.md)** - Graphics backends and optimization
- **[Technical Architecture](docs/technical.md)** - Under-the-hood technical details
- **[Troubleshooting](docs/troubleshooting.md)** - Common issues and solutions
- **[Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md)** - Memory-constrained machine optimization

## License and Credits

- **Original project tooling, scripts, documentation:** GNU GPL-3.0-or-later
- **Patches (`patches/`):** LGPL-2.1-or-later (modifications to Wine)
- **Not affiliated with:** Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

## Support

For issues and support, refer to the project's issue tracker and documentation. The community has actively worked on this compatibility solution since its initial discovery.

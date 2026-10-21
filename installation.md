# Endfield_FineWine — Installation Guide

> **Project:** [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine/) — Patches for CrossOver Wine to run **Arknights: Endfield** on Apple Silicon macOS.
>
> **Status:** ✅ Working (verified on M4 Pro / M3 / M4 with 16 GB RAM). See [project-information/README.md](project-information/README.md) for full engineering documentation.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [System Requirements](#system-requirements)
3. [Method 1: Using the FineWine Patcher.app](#method-1-using-the-finewine-patcherapp)
4. [Method 2: Manual Build & Installation](#method-2-manual-build--installation)
5. [Method 3: Conda / Package Manager (Experimental)](#method-3-conda--package-manager-experimental)
6. [Platform-Specific Instructions](#platform-specific-instructions)
7. [Dependency Installation](#dependency-installation)
8. [Verification Steps](#verification-steps)
9. [Trouooting Common Installation Issues](#trouooting-common-installation-issues)
10. [Related Documentation](#related-documentation)

---

## Quick Start

```bash

# Option A: Use the patcher app (recommended)

# Download from the releases page: https://github.com/stoicswe/Endfield_FineWine/releases

# Run "FineWine Patcher.app" → "Automated Setup…"

# Option B: Manual build (for auditing or custom configs)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # Build patched Wine (~20-60 min)
./scripts/swap-into-crossover.sh     # Deploy into CrossOver copy
./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app  # Launch the game
```python

> **Important:** Fresh installs require ordering — patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the stock app. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## System Requirements

| Requirement | Minimum | Recommended | Notes |
|---|---|---|---|
| **Mac hardware** | Apple Silicon (M1+) | M4 Pro / M3 Pro | Intel not supported |
| **macOS** | 15 (Sequoia) | 27.0 / 26.5 | Tested on both |
| **Rosetta 2** | Required | Required | `softwareupdate --install-rocta --agree-to-license` |
| **CrossOver** | 26.3 | 26.3 | Must match Wine 11.0 ABI |
| **Xcode CLT** | Installed | Latest | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | Latest | `brew.sh` |
| **Disk space** | ~5 GB build tree | ~10 GB total | Build ~10 min on 10-core M4 |
| **RAM** | ~8 GB free | 16+ GB recommended | MacBook Air OFF LIMITS (no cooling) |

### Hardware Performance Targets

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | ~60 FPS |
| Base M3 (8-core, 24 GB) | Custom; cap 60 FPS | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + TAAU | ~45–60 FPS |
| **MacBook Air** | ❌ Not recommended | — | No active cooling; expect ~90 °C thermal throttling |

> **GPU is NOT the bottleneck.** Performance is CPU (Rosetta 2 JIT translation) + RAM bound. Unified memory means GPU VRAM (5–6 GB) shares the same pool as system RAM.

---

## Method 1: Using the FineWine Patcher.app

This is the **recommended** method for most users.

### Step-by-Step

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases):
   ```bash

# Download the FineWine Patcher.app from the latest release assets

```bash

2. **Run the patcher:**
   ```bash
   open "FineWine Patcher.app"
```bash

3. **Automated Setup…** does the whole fresh install:
  - Creates the patched CrossOver copy
  - Optionally installs **Apple's GPTK4 / D3DMetal 4** (link to Apple's download page — never bundled)
  - Asks you to download the Gryphline installer
  - Lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Creates the bottle and starts the installer

4. **Install the game** via the Gryphline launcher:
   ```bash

# Download from https://endfield.gryphline.com

   wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

5. **Launch the game:**
   ```bash
   ./scripts/launch-endfield.sh

# Or via wine directly:

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **GPTK4 note:** If you mount the *"Evaluation environment for Windows games …"* DMG first, the patcher can install GPTK4 from it. It is never bundled or redistributed — only read from the copy you supply.

---

## Method 2: Manual Build & Installation

For users who want to audit the process or customize configurations.

### Prerequisites Checklist

Before starting, verify all prerequisites are met:

```bash

# 1. Check macOS version

sw_vers

# Expected: 15.0 (Sequoia) or newer

# 2. Check Apple Silicon

uname -m

# Expected: arm64

# 3. Check Rosetta 2

softwareupdate --list-available-catalogs | grep rosetta

# If not installed:

softwareupdate --install-rocta --agree-to-license

# 4. Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: 26.3

# 5. Check Xcode CLT

xcode-select --install

# 6. Check Homebrew (Apple Silicon)

which brew

# Expected: /opt/homebrew/bin/brew

```bash

### Step 1: Clone and Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step for debugging:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure   # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build       # make -j
```bash

**Build notes:**
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
- Build is intentionally **minimal** (no bundled fonts/TLS/graphics libs)
- Build time: ~20–60 minutes depending on core count

### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

**Manual alternative** (for auditing):

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x8664-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x8664-windows/kernel32.dll"     "$CXR/lib/wine/x8664-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x8664-windows/ntoskrnl.exe"  "$CXR/lib/wine/x8664-windows/ntoskrnl.exe"

# Add rpath for D3DMetal dependency resolution

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x8664-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Step 3: Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher:

```bash

# Download from https://endfield.gryphline.com

wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

> **Critical:** Create the bottle **after** patching CrossOver. If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

### Step 4: Run the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

To install or update the game, open the Gryphline launcher from the patched CrossOver's bottle page. If its window closes immediately, start it through the direct wine path instead:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Optional: Install GPTK4 / D3DMetal 4

```bash

# Mount Apple's "Evaluation environment for Windows games …" DMG

# Point the swap script at the DMG's redist/lib/external folder

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or manually:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> **GPTK4 caveat:** GPTK4 requires macOS 27 (beta). On macOS 26, stay on the bundled D3DMetal 3.0. GPTK4 upgrades D3DMetal 3.0 → 4.0b2.

---

## Method 3: Conda / Package Manager (Experimental)

> This project does **not** distribute pre-built binaries via conda or pip. However, if you use Conda for your development environment, you can install the build dependencies:

```bash

# Install build dependencies via conda (if using Miniconda/Anaconda)

conda install -c conda-forge bison mingw-w64 meson pkgconfig
```bash

> **Note:** The actual CrossOver source, Xcode toolchain, and Apple SDKs are required regardless of package manager. Conda cannot substitute for these native dependencies.

---

## Platform-Specific Instructions

### macOS (Primary Platform)

macOS is the **only officially supported platform**. All instructions above target macOS.

#### Key macOS-Specific Considerations

| Concern | Details |
|---|---|
| **Rosetta 2** | Required. The patched Wine is x86_64 and runs under Rosetta 2. Install via `softwareupdate --install-rocta --agree-to-license`. |
| **Apple Silicon** | Only M-series chips supported. Intel Macs are not supported. |
| **Code signing** | The patched bundle must be re-sealed after swapping modules. See [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4). |
| **Quarantine** | Remove quarantine attributes before

# Endfield_FineWine Installation Documentation

## Table of Contents

- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: Manual Build & Deployment](#method-2-manual-build--deployment)
- [Post-Installation Setup](#post-installation-setup)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

**Endfield_FineWine** provides patches and tooling to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This project does **not** include CrossOver, Wine, Apple's Game Porting Toolkit (GPTK), or the game itself — you must provide your own licensed copies.

> ⚠️ **Important**: These patches are provided as-is. While they allow Endfield's anti-cheat to operate on macOS, you assume all risks associated with running the game in an unsupported configuration.

---

## System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Hardware** | Apple Silicon (M-series) — **Intel Macs not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~20–60 min on M4 Pro; 1.5–2.5 h on 3-vCPU CI runner |
| **GPTK4** | **Highly recommended** for 120 FPS / ~50% RAM reduction |

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

The easiest way to get started. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

#### Steps

1. **Download the Patcher**
  - Go to [Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download `FineWine_Patcher.app.zip` from the latest release
  - Unzip and place in `/Applications` (or run from anywhere)

2. **Install CrossOver 26.3**
  - Purchase and download from [CodeWeavers](https://www.codeweavers.com/crossover)
  - Install to `/Applications/CrossOver.app` (default location)

3. **Optional: Prepare GPTK4 (Highly Recommended)**
  - Download "Evaluation environment for Windows games 4.x" DMG from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
  - Mount the DMG (appears under `/Volumes/`)
  - The Patcher will read `redist/lib/external/` from the mounted volume

4. **Run the Patcher**
   ```bash

# Launch from Finder or terminal

   open /Applications/FineWine_Patcher.app
```bash
  - Select your CrossOver.app
  - (Optional) Point to mounted GPTK4 DMG for D3DMetal 4 upgrade
  - Click **Patch** — creates `/Applications/CrossOver_Endfield_Patch.app`

5. **Launch the Game**
  - Open **`CrossOver_Endfield_Patch.app`** (NOT the stock CrossOver)
  - Follow [Post-Installation Setup](#post-installation-setup) below

---

### Method 2: Manual Build & Deployment

For users who want full control, auditability, or to contribute.

#### 1. Install Dependencies

```bash

# Install Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex
```bash

> **Note**: Ensure Homebrew's `bison` is first in PATH (system bison is 2.3, need ≥3.0):
> ```bash
> echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zprofile
> source ~/.zprofile
> ```

#### 2. Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 3. Build Patched Wine

**One-shot build (recommended):**
```bash
./scripts/build-wine.sh all
```bash

**Step-by-step (for debugging):**
```bash

# 1. Install Homebrew dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified clean apply)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only build under Rosetta

./scripts/build-wine.sh configure

# 5. Build (uses all cores)

./scripts/build-wine.sh build
```bash

> **Why 64-bit only?** Endfield is 64-bit only, so we avoid the unavailable `cx-llvm`/`win32on64` toolchain. See [Building CrossOver Wine](docs/04-building-crossover-wine.md).

#### 4. Deploy into CrossOver

**Scripted (recommended):**
```bash

# Optional: Set GPTK4 path for D3DMetal 4 upgrade

# GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` with:
- 3 patched modules swapped in (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- GPTK4 D3DMetal installed (if `GPTK_DIR` provided)
- Bundle re-signed with ad-hoc signature
- Code signature verified

**Manual deployment (for auditing):**
```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Copy CrossOver 26.3 (keep original intact)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Backup and swap 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for D3DMetal (critical!)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal outer bundle (preserves CodeWeavers entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

> ⚠️ **Critical**: The `install_name_tool` step adds `@loader_path/../../../lib64` rpath so `cxcompatdb.so` can load `libgnutls.30.dylib` and enable D3DMetal. Without this, graphics fall back to wined3d and fail. See [Swapping into CrossOver](docs/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

---

## Post-Installation Setup

### 1. Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a bottle named **"Arknights Endfield"** with:
- Windows 11 64-bit
- `CX_GRAPHICS_BACKEND=dxmt` (DXMT backend)
- `DXMT_ENABLE_NVEXT=1` (DLSS/MetalFX)
- `WINEMSYNC=1` (MSync)

**Or manually via GUI:**
1. Open `CrossOver_Endfield_Patch.app`
2. Create new bottle: **Windows 11 64-bit**, name: `Arknights Endfield`
3. Bottle Settings → Advanced → Graphics: **DXMT**
4. Enable **DLSS (MetalFX)** and **MSync**

### 2. Install Gryphline Launcher

1. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver_Endfield_Patch: **Arknights Endfield** → **Install Application into Bottle**
3. Select downloaded `GRYPHLINK_<version>.exe`
4. Keep default install location
5. Launch GRYPHLINK, log in, let it download the game

### 3. Configure Graphics (Critical!)

**Endfield MUST run in DirectX 11 mode.**

- In GRYPHLINK launcher: **Dropdown next to Start button → "Launch with DirectX 11"**
  - This passes `-force-d3d11` to the game
  - The plain **Start** button uses default Vulkan/DX12 (will white-screen)

> ⚠️ **Do NOT enable NVIDIA DLSS** in-game — causes black screen under DXMT. Use **TAAU** or **AMD FSR3**.

### 4. Launch the Game

**Via launcher script (handles cleanup, args, logging):**
```bash

# Normal launch

./scripts/launch-endfield.sh

# With debug logging (Wine errors only — safe for gameplay)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver debug log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

**Or direct wine invocation:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Verification Steps

### 1. Verify Patched App Signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "valid on disk" / "satisfies its Designated Requirement"

```bash

### 2. Verify Patched Modules Load

```bash

# Check ntdll.so has correct rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Should show: @loader_path/../../../lib64

```bash

### 3. Verify Bottle Configuration

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should contain:

# "CX_GRAPHICS_BACKEND" = "dxmt"

# "DXMT_ENABLE_NVEXT" = "1"

# "WINEMSYNC" = "1"

```sql

### 4. Test Launch

1. Open `CrossOver_Endfield_Patch.app`
2. Select **Arknights Endfield** bottle
3. Launch **GRYPHLINK**
4. Use **Launch with DirectX 11** dropdown
5. Game should reach login screen

### 5. Verify Graphics Backend in Log

```bash

# Run with debug to see backend selection

DEBUG=light ./scripts/launch-endfield.sh 2>&1 | grep "graphics backend"

# Should show: "using dxmt as the graphics backend"

```html

---

## Troubleshooting

### Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Version mismatch | Install CrossOver 26.3 exactly |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |
| **ACE "driver error 13"** | Patched modules not loading | Verify swap paths; ensure launching patched app |
| **White/blank screen after game update** | Renderer reset to Vulkan/DX12 | Use **Launch with DirectX 11** in GRYPHLINK |
| **Black screen with DLSS enabled** | DLSS incompatible with DXMT | Disable DLSS; use **TAAU** or **AMD FSR3** |
| **`unityplayer.dll` error 1114** | D3D DLLs overwritten incorrectly | Restore stock `d3d11/d3d12/dxgi.dll` from CrossOver |
| **GRYPHLINK not listed in bottle** | Shortcuts not registered | Run: `CXR/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **Vulkan: black after FPS/V-Sync change** | MoltenVK swapchain bug | Use DX11 mode; or upgrade MoltenVK to 1.4.2+ |
| **Freeze on 16 GB Mac** | Memory pressure | Close browsers/apps; see [16 GB Performance](docs/14-performance-on-16gb-macs.md) |

### Debug Logging

```bash

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom Wine channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all,+seh,+loaddll" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note**: Use `--debugmsg`, not `WINEDEBUG` — CrossOver's wrapper overwrites `WINEDEBUG`.

### Capture Failure Logs for Bug Reports

```bash
./scripts/01-capture-failure.sh

# Output: ~/endfield-debug/<timestamp>/cxlog.txt

```bash

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Installation Guide](docs/installation.md) | Full manual installation, bottle setup, launch options |
| [Graphics & Performance](docs/graphics-performance.md) | Backend comparison, GPTK4, upscaling, DXMT vs D3DMetal |
| [Troubleshooting](docs/troubleshooting.md) | Comprehensive failure modes and fixes |
| [16 GB Mac Performance](docs/14-performance-on-16gb-macs.md) | Memory-constrained optimization, settings, freeze diagnosis |
| [Technical Architecture](docs/technical.md) | Rosetta fixes, anti-cheat patches, module swap, graphics pipeline |
| [Building CrossOver Wine](docs/04-building-crossover-wine.md) | Build system,

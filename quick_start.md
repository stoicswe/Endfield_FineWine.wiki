# Endfield_FineWine — Quick Start Guide

## Overview

This guide provides a comprehensive quick start for running **Arknights: Endfield** on Apple Silicon macOS using the **Endfield_FineWine** project. This project provides custom-patched CrossOver Wine that enables the game to run past its anti-cheat and VMProtect protector, rendering through Apple's D3DMetal graphics backend.

> **⚠️ Important:** These patches for CrossOver are provided as-is. While they allow Endfield's anti-cheat to operate on macOS, you take on the risks associated with using this tool. Own a licensed copy of the game; this is compatibility work in the same category as Valve's Proton on Linux.

> **Scope & ethics:** Own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 📋 Prerequisites

Before beginning, ensure you have the following:

| Requirement | Details |
|---|---|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4 series). **MacBook Air is OFF-LIMITS** (no active cooling; expect ~90°C thermals). |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 / 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |
| **GPTK4** *(highly recommended)* | Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM) |

---

## 🛠️ Installation Methods

You have two main paths to get the game running:

### Option 1: Using the Patcher.app (Recommended)

The **FineWine Patcher.app** provides an automated setup that:
1. Creates a patched CrossOver copy
2. Optionally installs GPTK4/D3DMetal 4
3. Creates the bottle and starts the installer

**Steps:**
1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Run **Automated Setup…** which will:
  - Create the patched CrossOver copy
  - Optionally install GPTK4/D3DMetal 4 (mount Apple's "Evaluation environment for Windows games" DMG first)
  - Ask you to download the Gryphline installer
  - Create the bottle with Windows 11 64-bit, D3DMetal + DLSS + MSync
  - Start the Gryphline installer
3. Start the game from the Gryphline launcher with **Launch with DirectX 11** (dropdown next to Start).

### Option 2: Manual Build and Installation

For full control and auditability, follow the manual build process:

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine

./scripts/build-wine.sh all          # Builds patched Wine (deps → fetch → patch → configure → build)

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # Deploys patched Wine into /Applications/CrossOver_Endfield_Patch.app

# 4. Create the bottle

./scripts/create-bottle.sh           # Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# 5. Install the game

# - Download Gryphline launcher from endfield.gryphline.com

# - Use CrossOver → Arknights Endfield → Install Application into Bottle

# - Log in and let the launcher download the game

# 6. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# - Start from the Gryphline launcher, choose "Launch with DirectX 11"

```html

> **⚠️ Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## 📦 Dependencies

| Category | Requirements |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Dependencies** | `bison` (≥3.0), `mingw-w64`, `meson`, `pkg-config`, `flex` |

> **Note:** The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). We swap only 3 core modules into CrossOver, which already provides everything else.

---

## 🏗️ Building and Deploying

### Step 1: Build the Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **Notes:**
> - **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
> - The build is **minimal** — only 3 core modules are swapped; CrossOver provides everything else.
> - Patch set and what each patch does: [patches/README.md](../patches/README.md).

### Step 2: Deploy into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# This copies /Applications/CrossOver.app into a staging folder,

# swaps in the patched modules (plus GPTK4's D3DMetal if GPTK_DIR points at it),

# re-seals the whole bundle with an ad-hoc signature,

# verifies it, and moves it into place as /Applications/CrossOver_Endfield_Patch.app.

```bash

> **Manual deployment** (if you prefer to do it by hand):
> ```bash
> APP="/Applications/CrossOver_Endfield_Patch.app"
> ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
> CXR="$APP/Contents/SharedSupport/CrossOver"
> B="$PWD/build/wine-build64"
>
> # Swap the 3 patched modules (move the originals aside as backups)
> for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
>   mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
> done
> cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
> cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
> cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
>
> # ntdll.so needs CrossOver's lib64 rpath (cxcompatdb → gnutls → D3DMetal)
> install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
> codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
>
> # Re-seal the outer bundle ad-hoc and verify it BEFORE first launch
> xattr -drs com.apple.quarantine "$APP"
> xattr -rd com.apple.FinderInfo "$APP"
> codesign --force --sign - --preserve-metadata=entitlements "$APP"
> codesign --verify --deep --strict "$APP" && echo "patched app verifies"
> ```

> **Why re-seal instead of stripping the seal:** A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed. Don't just delete the seal.

### Step 3: Create the Bottle and Install the Game

```bash

# Create the bottle with the patched app (after patching)

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Then install the Gryphline launcher into it:

# 1. Download the Windows launcher from endfield.gryphline.com

# 2. Use CrossOver → Arknights Endfield → Install Application into Bottle

# (or /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe)

# 3. Keep the default install location

# 4. Log in and let the launcher download the game

```javascript

> **Prefer the GUI?** The Patcher's **Automated Setup…** does the whole fresh install from the CrossOver you selected on its main page: it creates the patched copy, offers an optional **GPTK4 / D3DMetal 4** replacement, then creates the bottle and starts the installer.

> **To enable Apple's Metal Performance HUD overlay:** use `METAL_HUD=1 ./scripts/create-bottle.sh` (or toggle it in the patcher app under **Tools → Metal HUD…**).

> **If the launcher crashes under Rosetta with leftover Wine processes:** use `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` to disable MSync for that bottle.

### Step 4: Run the Game

**Start the game from the Gryphline launcher**, which also installs and updates it. Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start.

> **If the launcher's window closes immediately:** start the launcher through the `wine` command instead. Its Chromium/QtWebEngine renderer crashes on the GUI path, which isn't an ACE problem (see [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)):
> ```bash
> CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
> "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
>   --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
> ```

> **Direct game launch (unsupported):** starting `Endfield.exe` directly, without the Gryphline launcher, is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

> **Debug logging:** To capture a debug log from the launcher, add `--debugmsg` to the `wine` command above (for example `--debugmsg err+all`). The script's `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only — cheap enough to leave on while playing) and `DEBUG=1 ./scripts/launch-endfield.sh` (the full CrossOver log — heavy) use the unsupported direct launch.

---

## 🖥️ Performance & Graphics Backends

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |
| **MSync** | Enabled (already configured by `create-bottle.sh`) |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outper

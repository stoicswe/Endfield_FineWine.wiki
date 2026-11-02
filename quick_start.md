# Endfield_FineWine — Quick Start

> **Getting Arknights: Endfield running on Apple Silicon macOS with patched CrossOver Wine**
>
> This guide provides the essential steps to get the game running. For detailed engineering background, see the [Full Documentation](README.md) and individual topic docs.

## 🎯 Overview

Arknights: Endfield can run on Apple Silicon Macs through a custom-patched CrossOver Wine. This quick start covers two paths:

- **Patcher.app** — GUI-based, automated setup (recommended for first-time users)
- **Manual build** — Full control, auditability, for advanced users

Both paths result in the same working configuration. Choose the one that matches your comfort level.

> **⚠️ Important:** You must own a licensed copy of Arknights: Endfield and CrossOver. This project provides compatibility patches only — it does not include, redistribute, or bypass any licensed software.

---

## 📋 Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | Licensed Arknights: Endfield |
| **Disk / time** | ~5 GB for build tree; build ~10–60 min |

---

## 🛠️ Path 1: Using the Patcher.app (Recommended)

The FineWine Patcher provides a graphical interface that automates the entire setup process.

### Step 1: Download and Launch

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open `FineWine Patcher.app` (macOS may show a warning — this is expected for unsigned apps from outside the App Store).

### Step 2: Create Patched CrossOver

The patcher can produce a patched CrossOver in two ways:

- **Create Patched Copy…** — Produces a patched CrossOver on its own (with a progress window).
- **Automated Setup…** — Does the whole fresh install:
  - Creates the patched copy
  - Optionally installs **Apple's GPTK4 / D3DMetal 4** (requires mounting Apple's *"Evaluation environment for Windows games …"* DMG — never bundled)
  - Asks you to download the Gryphline installer
  - Lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Creates the bottle in the patched app and starts the installer

### Step 3: Install the Game

1. Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or the patched app's GUI).
3. Keep the default install location, log in, and let the launcher download the game.

### Step 4: Launch the Game

1. Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`).
2. Start the game from the **Gryphline launcher** with **Launch with DirectX 11** (dropdown next to Start).
3. The game should reach the login screen and be playable.

> **⚠️ Critical:** Delete any launchers the stock CrossOver app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy. CrossOver stamps launchers with the creating app's bundle identifier, so old launchers open the stock app.

---

## 🛠️ Path 2: Manual Build and Installation

For full control and auditability, follow these steps.

### Step 1: Clone and Install Dependencies

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Install Homebrew dependencies

brew install bison gnutls mingw-w64 pkg-config flex make git

# Install Rosetta 2 (if not already)

softwareupdate --install-rosetta --agree-to-license
```bash

### Step 2: Build the Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

> **Notes:**
> - No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
> - The build is minimal (no bundled fonts/TLS/graphics libs)
> - Full patch set and descriptions: [patches/README.md](../patches/README.md)

### Step 3: Deploy into CrossOver

```bash

# Scripted (recommended) — swaps modules + re-signs

./scripts/swap-into-crossover.sh

# This creates /Applications/CrossOver_Endfield_Patch.app

```bash

> **Manual alternative:** If you prefer to do it by hand, see [05-swapping-into-crossover.md](../project-information/05-swapping-into-crossover.md) for the exact commands.

### Step 4: Create the Bottle and Install the Game

```bash

# Create the bottle with the patched app (after patching)

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Then install the Gryphline launcher into it:

# CrossOver → Arknights Endfield → Install Application into Bottle

# Or via CLI:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```html

> **⚠️ Critical:** Create the bottle **after** patching. CrossOver stamps launchers with the creating app's bundle ID, so a bottle made in the stock app keeps opening the stock app. Delete stock launchers and re-create from the patched app.

### Step 5: Run the Game

1. Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`).
2. Start the game from the Gryphline launcher.
3. In the launcher, choose **Launch with DirectX 11** from the dropdown next to Start.
4. The game should render and be playable.

> **Alternative direct launch** (unsupported, for reference only):
> ```bash
> # Launch script (handles wineserver cleanup, graphics args, debug logging):
> ./scripts/launch-endfield.sh
> ```

---

## 🔧 Configuration & Backends

### Graphics Backend Selection

After the game is installed, you can configure the graphics backend:

| Backend | Flag | Recommended For |
|---|---|---|
| **DXMT** | `-force-d3d11` + `CX_GRAPHICS_BACKEND=dxmt` | **Recommended.** Best performance, lower memory usage (~8–12 GB RAM) |
| **D3DMetal** | `-force-metal` or `-force-d3d11` | Good fallback; slightly lower FPS than DXMT |
| **DXVK** | `-force-d3d11` | Works via MoltenVK; no DLSS support |

### Upscaling Options

| Build | Recommended Upscaler |
|---|---|
| **CrossOver 26.3 stock DXMT 0.80** | **TAAU** or **AMD FSR3** (DLSS broken until NGX fix) |
| **DXMT with NGX fix** (upstream PR #235) | **DLSS via MetalFX** |
| **GPTK4 + D3DMetal 4** | **DLSS via MetalFX** (performance gains: 120 FPS, ~50% RAM reduction) |

> **⚠️ Important:** GPTK4 is optional and upgrades the separate D3DMetal backend. It is **not** loaded by DXMT.

### MSync (Mach Sync)

MSync is enabled by default and recommended. To disable:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Metal HUD Overlay

To enable the Metal Performance HUD overlay:

```bash
METAL_HUD=1 ./scripts/create-bottle.sh

# Or toggle in the patcher app under Tools → Metal HUD…

```bash

---

## 🛡️ Troubleshooting Quick Tips

| Issue | Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. If you edited files manually, re-sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Game stops at black window** | Ensure you're using **Launch with DirectX 11** from the Gryphline launcher, not direct `Endfield.exe` launch. Delete old stock launchers. |
| **DLSS turns scene black** | On stock DXMT 0.80, use **TAAU** or **AMD FSR3**. DLSS requires the NGX resource-parameter fix (upstream PR #235). |
| **White/blank screen after game update** | Game update may reset renderer to DirectX 12. Re-select **DirectX 11** via launcher dropdown, or launch with `-force-d3d11`. |
| **Launcher crashes immediately** | The launcher's Chromium/QtWebEngine renderer crashes on the GUI path. Use the direct `wine` path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Memory pressure freeze (16 GB Macs)** | Quit background apps. Lower texture quality, reduce render scale. Cap FPS at 60 via `D3DM_MAX_FPS=60` or in-game settings. |
| **ACE "driver error 13"** | Verify you launched the **patched** app, not stock CrossOver. Ensure all 3 modules were swapped (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`). |

---

## 📚 Related Documentation

| Doc | Topic |
|---|---|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle setup, debug logging |
| [graphics-performance.md](graphics-performance.md) | Backend selection, GPTK4 upgrade, DLSS/FSR3/TAAU details |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Macs, measured numbers, settings tips |
| [technical.md](technical.md) | Under-the-hood architecture, Rosetta fixes, anti-cheat port |
| [notproton.md](notproton.md) | Running via Steam/NotProton integration |
| [06-graphics-and-gptk.md](../project-information/06-graphics-and-gptk.md) | Graphics backends, D3DMetal, DXMT, DXVK deep dive |

---

## 🆘 Need More Help?

- **GitHub Issues:** Open an issue at [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discord:** Join the community server linked from the project website
- **Wiki:** Full documentation generated from these pages at the [project wiki](https://endfield-finewine.web.app)

---

*Last updated: 2026-09-23*  
*Project: Endfield_FineWine — Arknights: Endfield on Apple Silicon*

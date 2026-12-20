# FineWine Installation Guide

FineWine lets you run Windows games on Apple Silicon Macs. This guide covers installing both components of the project, meeting system requirements, installing dependencies, verifying your installation, and troubleshooting common issues.

> [!NOTE]
> FineWine is **macOS only** and requires **Apple Silicon (M-series)** Macs. Intel Macs, Windows, and Linux are not supported. There is no `pip`, `conda`, or Docker distribution; FineWine is distributed as macOS applications and source code.

---

## Project Overview

FineWine consists of two independent projects:

| Component | What it is | Games | Needs CrossOver | Needs Rosetta 2 | macOS |
|---|---|---|---|---|---|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime | Many (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox, and more) | No | No (uses FEX) | 26 or newer |
| **FineWine Patcher** | Patches a licensed copy of CrossOver | Arknights: Endfield only | Yes, 26.3 (licensed) | Yes, for x64 variant | 15 or newer |

> [!WARNING]
> Both are provided as-is. Neither bypasses anti-cheat; they change the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

Project website: **[endfield-finewine.web.app](https://endfield-finewine.web.app)**  
Releases: **[GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)**

---

## System Requirements

### FineWine (standalone)

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 26 or newer |
| **Rosetta 2** | Not required |
| **CrossOver** | Not required |
| **Disk space** | Approximately 2–5 GB for the app and runtime |
| **RAM** | 8 GB minimum; 16 GB recommended |

### FineWine Patcher

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | About 5 GB for the build tree |
| **The game** | A licensed Arknights: Endfield, installed through the Gryphline launcher |

> [!TIP]
> MacBook Air is supported, but **16 GB of RAM or more is recommended**. It has no fan, so it throttles under sustained load. Use a cooling pad or hard, flat surface for extended play.

---

## Prerequisites & Dependency Installation

### 1. Rosetta 2 (required for FineWine Patcher)

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Homebrew (Apple Silicon)

If you don't have Homebrew installed:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Then add it to your PATH (follow the post-install instructions, typically):

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```bash

### 4. CrossOver 26.3 (required for FineWine Patcher only)

1. Purchase and download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Install it and activate your license.
3. Do **not** move or rename the app after installation.

---

## Installation Methods

FineWine is not available via `pip`, `conda`, or Docker. Choose one of the following methods:

### Method 1: Download Pre-built Releases (Recommended)

Both FineWine (standalone) and FineWine Patcher are distributed as macOS app bundles through GitHub Releases.

#### FineWine (standalone)

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the newest **FineWine** zip.
3. Unzip the archive.
4. Move `FineWine.app` to `/Applications`.
5. Open FineWine. It lives in the menu bar; its main window opens from there.

#### FineWine Patcher

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the newest **FineWine Patcher** zip.
3. Unzip and move `FineWine Patcher.app` to `/Applications`.
4. Open it and use **Automated Setup…** for a guided fresh install.

---

### Method 2: FineWine Patcher — Automated Setup (GUI)

The Patcher app provides a graphical workflow that handles patching, bottle creation, and game installation.

1. Open **FineWine Patcher.app**.
2. Click **Automated Setup…**. It will:
  - Create the patched copy at `/Applications/CrossOver_Endfield_Patch.app`;
  - Optionally install Apple's GPTK4 / D3DMetal 4 (you supply the downloaded DMG);
  - Ask for the Gryphline installer, create the bottle, and start the installer.
3. Start the game from the Gryphline launcher in the **patched** app using **Launch with DirectX 11**.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the stock CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

### Method 3: Build from Source

Use this method if you want to modify FineWine, contribute to the project, or need a custom build.

#### Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Install build dependencies

```bash
brew install bison mingw-w64 pkgconf ccache
```bash

#### Build the patched Wine (FineWine Patcher path)

```bash

# One-shot build: deps -> fetch -> apply -> configure -> build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3.0 source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # 64-bit-only configure
./scripts/build-wine.sh build      # Build the modules to swap
```bash

#### Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder (original untouched).
2. Swaps in the patched Wine modules.
3. Adds the `lib64` rpath to `ntdll.so`.
4. Installs GPTK4 if `GPTK_DIR` is set.
5. Installs MoltenVK 1.4.2.
6. Changes the bundle identifier and re-seals the app.
7. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

#### Build FineWine.app (standalone path)

Refer to **[finewine-app/README.md](finewine-app/README.md)** for building the standalone menu bar app.

---

## Quick Start Guides

### FineWine (standalone) — First Launch

1. Download and install FineWine from [releases](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open FineWine from `/Applications`.
3. Click **Add New** (**+**) in the toolbar and choose **New Prefix**.
4. Give it a name and keep **FineWine Defaults** or select a profile.
5. Right-click the prefix, choose **Run Installer…**, and select the game's Windows installer.
6. Start a program from the prefix list or the menu bar.
7. Use **Make Shortcut App** to put it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

> [!NOTE]
> Already have the game in a CrossOver bottle? Choose **Add New → Import CrossOver Bottle…** to make a FineWine prefix from a copy of it; the bottle itself is not changed.

### FineWine Patcher — First Launch

1. Install CrossOver 26.3 (licensed) and Rosetta 2.
2. Download and open FineWine Patcher from [releases](https://github.com/stoicswe/Endfield_FineWine/releases).
3. Click **Automated Setup…**.
4. When prompted, provide the Gryphline installer downloaded from [endfield.gryphline.com](https://endfield.gryphline.com).
5. Start the game from the Gryphline launcher in the patched app with **Launch with DirectX 11**.

---

## Verification

After installation, verify that FineWine is working correctly.

### Verify FineWine (standalone)

1. Open FineWine from the menu bar.
2. Create a new prefix.
3. Confirm the prefix appears in the main window.
4. Run a simple Windows installer or program.
5. Check that the program launches and appears in the prefix's program list.

### Verify FineWine Patcher

1. Open `/Applications/CrossOver_Endfield_Patch.app`.
2. Confirm the bottle `Arknights Endfield` exists.
3. Launch the Gryphline launcher from the patched app.
4. Start Arknights: Endfield with **Launch with DirectX 11**.
5. Confirm the game reaches the login screen.

### Verify code signature (if you built from source)

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

Expected output: `CrossOver_Endfield_Patch.app: valid on disk` or `satisfies its designated requirement`.

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's code signature seal is missing or broken.

1. Click **Cancel** (not *Move to Trash*).
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the app.
3. If you edited files inside the patched app manually, re-seal it:

   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13"

The patched `ntdll.so` / `ntoskrnl.exe` are not loading. Verify you launched the **patched** app, not the stock CrossOver.

### Old launchers open the stock CrossOver

CrossOver bakes the creating app's bundle identifier into program stubs. Anything created before patching stays bound to the stock app.

1. Quit both apps.
2. Delete stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher from `CrossOver_Endfield_Patch.app`.

### Program stubs reported as damaged

Start programs from the CrossOver window, not from per-program app stubs in `~/Applications/CrossOver/`. Those stubs' signatures may not verify.

### Launcher opens and immediately closes

The Gryphline launcher's Chromium/QtWebEngine renderer crashes on CrossOver's GUI start path. Start it through `wine --cx-app` instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### White or blank screen

The game may have reset to DirectX 12, which does not work under CrossOver 26.3. Run the game in DirectX 11 using the launcher's **Launch with DirectX 11** option.

### Memory-pressure freeze (16 GB Macs)

If the picture freezes while sound keeps playing, force-quit `Endfield.exe`, free memory, and relaunch. Quit background apps (browsers, chat, Creative Cloud) before playing.

### Capture logs for a bug report

```bash
./scripts/01-capture-failure.sh
```bash

Then open an issue on GitHub with the captured log bundle.

---

## Related Documentation

| For | Document |
|---|---|
| FineWine standalone details | [finewine-app/README.md](finewine-app/README.md) |
| FineWine Patcher details | [patcher-app/README.md](patcher-app/README.md) |
| Installation (patched CrossOver) | [docs/installation.md](docs/installation.md) |
| Troubleshooting | [docs/troubleshooting.md](docs/troubleshooting.md) |
| Graphics & performance | [docs/graphics-performance.md](docs/graphics-performance.md) |
| Technical architecture | [docs/technical.md](docs/technical.md) |
| Performance by Mac tier | [docs/performance.md](docs/performance.md) |
| 16 GB Mac performance | [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| NotProton / Steam integration | [docs/notproton

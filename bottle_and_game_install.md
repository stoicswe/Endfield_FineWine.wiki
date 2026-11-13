# Installation Guide — Endfield_FineWine

Comprehensive installation instructions for running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.

---

## Overview

Endfield_FineWine is **not** a Python or Node package — there is no `pip`, `conda`, `npm`, or Homebrew formula. It is a set of **Wine patches**, **build/deploy scripts**, and a **GUI patcher app** that produce a patched copy of CodeWeavers CrossOver.

Accordingly, the "installation methods" below map to the three supported ways of producing that patched app:

| Method | Best for | Developer tools needed | Time |
|---|---|---|---|
| **[A — FineWine Patcher.app](#method-a--finewine-patcher-app-recommended)** | Most users | No | ~5–15 min |
| **[B — Scripted build](#method-b--scripted-build-from-source)** | Users who prefer the terminal / CI | Yes | ~10 min – 2.5 h |
| **[C — Manual build & deploy](#method-c--manual-build--deploy-auditable)** | Auditing, debugging, custom patch sets | Yes | ~10 min – 2.5 h |
| **[D — Steam via NotProton](#method-d--steam-integration-via-notproton-optional)** | Playing through Steam | No (after A/B/C) | ~2 min |

> [!IMPORTANT]
> **Order matters on a fresh install.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it — a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

> [!WARNING]
> These patches are provided **as-is**. They allow Endfield's anti-cheat to operate on macOS the way it does on Windows; using this tool is your choice and you accept the associated risks. Running the game in an unsupported configuration may violate its Terms of Service. See [LICENSE](LICENSE).

---

## 1. System Requirements

### Hardware

| Component | Requirement |
|---|---|
| **CPU** | Apple Silicon (M1 / M2 / M3 / M4 / M5 series). **Intel Macs are not supported.** |
| **RAM** | 16 GB minimum (playable, memory-limited); **24 GB+ recommended** |
| **Cooling** | **Active cooling required** — MacBook Pro, Mac Studio, or Mac mini |
| **GPU** | Integrated Apple GPU (no discrete GPU path) |

> [!CAUTION]
> **MacBook Air is off-limits.** It has no active cooling fan. Sustained Rosetta 2 translation generates continuous heat, causing severe thermal throttling, stuttering, and freezes within minutes.

### Operating System

| | |
|---|---|
| **macOS** | **15 (Sequoia) or newer** recommended |
| **Tested on** | macOS 27.0, macOS 26.5 |
| **Architecture** | arm64 host, running x86_64 Wine under Rosetta 2 |

### Software Prerequisites

| Software | Version | Notes |
|---|---|---|
| **Rosetta 2** | Required | The patched Wine is x86_64 |
| **CrossOver** | **26.3** specifically | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI |
| **Xcode Command Line Tools** | Current | `xcode-select --install` |
| **Homebrew** | Apple Silicon prefix (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Arknights: Endfield** | Licensed copy | Installed via the Gryphline launcher |
| **Apple GPTK 4** *(optional)* | 4.0b1 / 4.0b2 / 4.0b3+ | Optional upgrade to the separate D3DMetal backend. Never bundled — you supply the DMG |

### Disk & Time

| | |
|---|---|
| **Build tree** | ~5 GB |
| **Build time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner |
| **Patcher.app path** | No build tree required |

---

## 2. Prerequisite Setup

Run these once, in order.

### 2.1 Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify:

```bash
/usr/bin/pgrep -q oahd && echo "Rosetta 2 installed"
```bash

### 2.2 Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

Verify:

```bash
xcode-select -p

# /Library/Developer/CommandLineTools

```bash

### 2.3 Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Verify the Apple Silicon prefix is active:

```bash
brew --prefix

# /opt/homebrew

```bash

### 2.4 Install CrossOver 26.3

1. Download CrossOver **26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Install it to the default location: `/Applications/CrossOver.app`.
3. Launch it once and complete the licence/trial setup.

Verify the version:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# 26.3

```bash

> [!NOTE]
> CrossOver point builds that all report `26.3` can ship different Wine modules. If a build fails unexpectedly, record the exact `CFBundleVersion`:
> ```bash
> defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
> ```

### 2.5 (Optional) Download Apple's GPTK 4

GPTK4 upgrades the **separate D3DMetal backend** from 3.0 → 4. It is **not** a DXMT dependency and is never bundled or redistributed by this project.

1. Sign in at [developer.apple.com/download/all/?q=game porting toolkit](https://developer.apple.com/download/all/?q=game%20porting%20toolkit) (a free Apple Developer account has historically been sufficient).
2. Download **"Evaluation environment for Windows games 4.x"**.
3. Mount the `.dmg` and note its volume name:

```bash
ls /Volumes/
```python

> [!IMPORTANT]
> **GPTK4 is macOS 27-era software.** On macOS 26, stay on CrossOver's bundled **D3DMetal 3.0** — no action needed.
>
> **D3DMetal 4.0b3 and later must be installed with their own DLLs.** Their DLLs call the framework through a jump table; CrossOver 26.3's 3.0 DLLs pass garbage and every DirectX 11 program crashes inside `d3d11.dll`. The patcher and `swap-into-crossover.sh` handle this automatically and refuse a 4.0b3+ framework without matching DLLs.

---

## 3. Installation Methods

### Method A — FineWine Patcher.app (recommended)

The GUI patcher performs the module swap and bundle re-seal **without any developer tools**.

#### A.1 Download

Get the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and move `FineWine Patcher.app` to `/Applications`.

#### A.2 Clear the quarantine flag

```bash
xattr -dr com.apple.quarantine "/Applications/FineWine Patcher.app"
```bash

(Alternatively: right-click the app → **Open** → **Open** again.)

#### A.3 Choose a workflow

Launch the patcher. Two buttons matter:

| Button | What it does |
|---|---|
| **Create Patched Copy…** | Produces `/Applications/CrossOver_Endfield_Patch.app` from the CrossOver selected on the main page, with a progress window. Use this if you already have a bottle. |
| **Automated Setup…** | The whole fresh install: creates the patched copy, optionally installs GPTK4/D3DMetal 4, prompts for the Gryphline installer, lets you review bottle settings, creates the bottle in the patched app, and starts the installer. |

**Automated Setup** defaults for the bottle:

- Windows 11 64-bit
- D3DMetal backend
- MetalFX / DLSS enabled
- MSync enabled

All of these are editable before the bottle is created.

#### A.4 Optional: install GPTK4 through the patcher

Mount the *"Evaluation environment for Windows games …"* DMG first. The patcher's optional **GPTK4 / D3DMetal** step reads it from the mounted volume — it is never bundled or redistributed.

#### A.5 Continue to [§4 Create the bottle and install the game](#4-create-the-bottle-and-install-the-game)

---

### Method B — Scripted build from source

#### B.1 Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### B.2 One-shot build

```bash
./scripts/build-wine.sh all
```python

This runs: **deps → fetch → patch → configure → build**.

The scripts render a live terminal dashboard (step checklist, progress bars, a scrolling log tail). Full logs land in `build/<step>.log`. Piped output / CI gets the plain log instead — force it with `NO_UI=1`.

#### B.3 Or build step by step

Useful when something needs attention:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

#### B.4 Deploy into a copy of CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

With GPTK4:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### B.5 Create the bottle

```bash
./scripts/create-bottle.sh
```bash

Creates the **"Arknights Endfield"** bottle: Windows 11 64-bit, D3DMetal + DLSS + MSync.

Useful overrides:

```bash

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync (if the launcher crashes under Rosetta with leftover Wine processes)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Apple's Metal Performance HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh
```html

#### B.6 Continue to [§4](#4-create-the-bottle-and-install-the-game)

> [!NOTE]
> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain**, sidestepping the (now-unavailable) patched CrossOver clang. The build is intentionally minimal — no bundled fonts/TLS/graphics libs — because only three core modules are swapped into CrossOver, which already

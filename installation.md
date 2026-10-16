# Endfield_FineWine — Installation Guide

Run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.

> **What this is:** a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Overview](#overview)
2. [Important Warnings](#important-warnings)
3. [System Requirements & Prerequisites](#system-requirements--prerequisites)
4. [Supported Platforms](#supported-platforms)
5. [Installation Methods](#installation-methods)
6. [Step-by-Step Installation](#step-by-step-installation)
7. [Verification Steps](#verification-steps)
8. [Dependency Installation Details](#dependency-installation-details)
9. [Troubleshooting](#troubleshooting)
10. [Related Documentation](#related-documentation)
11. [License & Credits](#license--credits)

---

## Overview

Endfield_FineWine provides compatibility patches that allow **Arknights: Endfield** to run on Apple Silicon Macs through CrossOver Wine. The project:

- Patches CrossOver's Wine to fix two **Rosetta 2** signal-handling bugs that block VMProtect/TenProtect and the ACE anti-cheat.
- Ports the Linux **dw-proton** anti-cheat patches (17 `ntoskrnl.exe` backports, dispatcher spoofing, QPC timing).
- Swaps only three Wine modules into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) rather than replacing the entire application.
- Produces a double-clickable **`Arknights Endfield.app`** launcher and a patched CrossOver bundle (`CrossOver_Endfield_Patch.app`).

Tested on an Apple **M4 Pro** (macOS 27.0, CrossOver 26.2/26.3) achieving **~120 FPS on Max settings** using DXMT + `-force-d3d11`.

---

## Important Warnings

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling. Sustained CPU translation under Rosetta 2 causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

> [!WARNING]
> **These patches are provided as-is.** While they allow the Endfield anti-cheat to operate on macOS like it does on Windows, use of this tool is your choice, and you take on the risks associated with that. Running the game in an unsupported configuration may violate its Terms of Service.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!NOTE]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug** that causes a black screen with DLSS. Use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

---

## System Requirements & Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Installed | `xcode-select --install` |
| **Homebrew** | Installed | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner |
| **The game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher into a CrossOver bottle |
| **GPTK4** | Optional, recommended | Apple's Game Porting Toolkit 4 for best performance |

---

## Supported Platforms

| Platform | Supported | Notes |
|----------|-----------|-------|
| **macOS (Apple Silicon)** | ✅ Yes | M1, M2, M3, M4 series; actively cooled Macs recommended |
| **macOS (Intel)** | ❌ No | Not supported |
| **Windows** | ❌ No | This is a macOS compatibility layer |
| **Linux** | ❌ No | Use dw-proton / GE-Proton instead |

---

## Installation Methods

Endfield_FineWine is **not** a Python package, so `pip` and `conda` installation methods do not apply. The project is distributed as source code and prebuilt release artifacts.

### Method 1: Prebuilt Patcher.app (Recommended)

Download the latest **FineWine Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). The GUI performs the module swap, code-signing, and launcher creation without requiring developer tools.

Releases and nightlies also ship **`Arknights.Endfield.app.zip`** — the double-clickable launcher alias — which you can drop next to the patched app.

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Method 2: Manual Build from Source

Build the patched Wine from source, deploy it into a copy of CrossOver, create the bottle, and install the game. This is the fully auditable method and is recommended if you want to verify the patches yourself.

### Method 3: Release Artifacts / Nightlies

Releases and nightly builds ship prebuilt artifacts including the patched Wine modules and launcher alias. These are suitable for users who do not want to build from source but still want the latest fixes.

---

## Step-by-Step Installation

### Step 1: Install Rosetta 2

Rosetta 2 is required because the patched Wine is an x86_64 build translated to ARM64.

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify installation:

```bash
/usr/bin/pgrep oahd
```python

### Step 2: Install CrossOver 26.3

1. Purchase and download a licensed copy of **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Install it to `/Applications/CrossOver.app`.
3. Launch it once to complete initial setup, then quit.

> [!IMPORTANT]
> The swapped modules must match CrossOver 26.3's Wine 11.0 ABI. Do not use CrossOver 25, 27, or Preview builds unless you have verified compatibility.

### Step 3: Install Build Dependencies

Install Xcode Command Line Tools and Homebrew:

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Follow the Homebrew post-install instructions to add `/opt/homebrew/bin` to your `PATH`.

### Step 4: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 5: Build the Patched Wine

The build script handles dependency installation, source fetching, patching, configuration, and compilation.

**One-shot build (recommended):**

```bash
./scripts/build-wine.sh all
```bash

**Or step-by-step (useful for debugging):**

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

> [!NOTE]
> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.

### Step 6: Deploy into CrossOver

Deploy the patched modules into a copy of CrossOver and create the launcher app.

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
3. Optionally installs GPTK4's D3DMetal if `GPTK_DIR` points at a mounted GPTK DMG.
4. Re-seals the bundle with an ad-hoc signature and verifies it.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.
6. Creates a double-clickable **`Arknights Endfield.app`** beside it.

**With GPTK4 (optional):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Step 7: Create the Bottle

Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync):

```bash
./scripts/create-bottle.sh
```bash

To re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

To disable MSync (useful if the launcher crashes under Rosetta):

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Step 8: Install the Game

1. Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Open the patched CrossOver: `open /Applications/CrossOver_Endfield_Patch.app`
3. Use **CrossOver → Arknights Endfield → Install Application into Bottle**, or:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

4. Keep the default install location, log in, and let the launcher download the game.

### Step 9: Launch the Game

**Double-click `Arknights Endfield.app`.** The installer creates it next to the patched CrossOver (`/Applications`). You can also recreate it anytime:

```bash
./scripts/make-launcher-app.sh
```bash

This opens the Gryphline launcher through the direct wine path — use it to install, update, and start the game.

**Or start the game directly** (once installed, skips the launcher):

```bash
./scripts/launch-endfield.sh
```bash

Or invoke wine directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> [!TIP]
> **Why the alias?** The launcher's Chromium/QtWebEngine renderer crashes when started from CrossOver's bottle **Start** button. The direct `wine

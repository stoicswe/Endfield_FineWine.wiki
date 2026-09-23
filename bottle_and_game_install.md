# Endfield_FineWine — Installation Guide

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method 1: Using the Patcher.app (Recommended)](#method-1-using-the-patcher-app-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
4. [Step-by-Step Manual Build](#step-by-step-manual-build)
5. [Creating the Game Bottle](#creating-the-game-bottle)
6. [Installing the Game](#installing-the-game)
7. [Running the Game](#running-the-game)
8. [Verification Steps](#verification-steps)
9. [Troubleshooting](#troubleshooting)
10. [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~20–60 min |

---

## Prerequisites

### Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Install CrossOver 26.2

Download a licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI.

---

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

The easiest path. Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. Download the `FineWine Patcher.app` from the releases page
2. Open it and follow the on-screen instructions
3. The patcher will:
  - Copy your installed CrossOver
  - Swap in the patched Wine modules
  - Re-seal the bundle with an ad-hoc signature
  - Install it as `/Applications/CrossOver_Endfield_Patch.app`

### Method 2: Manual Build and Installation

For those who prefer full control or need to audit the process. Follow the steps below.

---

## Step-by-Step Manual Build

### 1. Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```python

### 2. Build the Patched Wine

The `build-wine.sh` script handles the entire pipeline: dependencies → fetch source → apply patches → configure → build.

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all
```bash

Or step by step (useful if something needs attention):

```bash

# Install Homebrew dependencies

./scripts/build-wine.sh deps

# Download CrossOver 26.2 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# Configure: 64-bit-only, under arch -x86_64 (Rosetta host)

./scripts/build-wine.sh configure

# Build

./scripts/build-wine.sh build
```bash

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs). This is fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](patches/README.md).

### 3. Deploy into CrossOver (Scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies it
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### 4. Deploy into CrossOver (Manual)

If you prefer to do it by hand:

```bash

# Copy CrossOver (must be 26.2) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc and verify it BEFORE the first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

---

## Creating the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS enabled
- MSync enabled

To re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

---

## Installing the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Alternatively, use the command line:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

4. Keep the default install location
5. Log in with your account
6. Let the launcher download the game files

---

## Running the Game

### From the Gryphline Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch`** — *not* the stock `CrossOver`, whose unpatched Wine fails the anti-cheat
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

> **Important:** The plain Start button uses the game's default Vulkan renderer, which shows a white screen under CrossOver 26.2. Always select "Launch with DirectX 11."

### Direct Launch (Alternative)

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Debug Logging

```bash

# Wine errors only (lightweight, can leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```text

---

## Verification Steps

After installation and first launch, verify the following:

1. **Patched app launches:** `CrossOver_Endfield_Patch.app` opens without "damaged" errors
2. **Bottle appears:** The "Arknights Endfield" bottle is listed in the patched CrossOver
3. **GRYPHLINK launcher runs:** The launcher's UI renders (Qt5/CEF stack)
4. **Game reaches login screen:** After selecting "Launch with DirectX 11," the game should display the login screen
5. **Graphics backend confirmed:** Check CrossOver's process log for `set_graphics_backend using d3dmetal as the graphics backend`

---

## Troubleshooting

### Setup & Deployment

| Issue | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.2"** | Install CrossOver 26.2 specifically |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13" comes back** | Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading; verify you launched the *patched* app |
| **Start programs from the CrossOver window** | Do not use per-program app stubs in `~/Applications/CrossOver/` — their signatures don't verify |
| **GRYPHLINK isn't listed in the bottle** | Re-register shortcuts: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |

### In-Game Graphics

| Issue | Solution |
|---|---|
| **White / blank screen** | The game shipped an update that reset its renderer to Vulkan or DirectX 12. **Fix: run the game in DirectX 11** — use the launcher's "Launch with DirectX 11" dropdown, or launch Unity with `-force-d3d11` |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | Restore CrossOver's default `d3d11/d3d12/dxgi.dll` (don't overwrite with GPTK copies), and launch via the Gryphline launcher |
| **High Resolution Mode renders a white screen** | Leave it off in the bottle's Advanced Settings |
| **Black screen on later launches** | Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) via CrossOver → *Run Command* → `regedit`, then log in again |

### General

| Issue | Solution |
|---|---|
| **Two copies of the game running** | Quit both and start one — they fight over the same files |
| **Freeze with sound still playing on a 16 GB Mac** | Force-quit, free memory, relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

### Capture Failure Logs

To capture a debug log for a bug report:

```bash
./scripts/01-capture-failure.sh
```bash

---

## Related Documentation

| Document | Description |
|---|---|
| [installation.md](installation.md) | Full requirements, build, deploy, bottle setup, launch options |
| [graphics-performance.md](graphics-performance.md) | DirectX-11 rule, backend selection, GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [13-working-solution.md](13-working-solution.md) | The complete working solution and engineering write-up |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac performance |
| [patches/README.md](patches/README.md) | Patch inventory and licensing (LGPL, dw-proton provenance) |
| [scripts/README.md](scripts/README.md) | Build/swap/bottle/launch/capture scripts |
| [patcher-app/README.md](patcher-app/README.md) | FineWine Patcher.app GUI |

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights.
- This repo **does not distribute** Wine, CrossOver, Apple's GPTK, MoltenVK, or the game.

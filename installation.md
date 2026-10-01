# Endfield_FineWine — Installation Guide

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the compatibility edits needed to bring the game to a near-native macOS gaming experience.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: Scripted Build and Deploy](#method-2-scripted-build-and-deploy)
  - [Method 3: Manual Build and Deploy](#method-3-manual-build-and-deploy)
4. [Bottle Creation and Game Installation](#bottle-creation-and-game-installation)
5. [Running the Game](#running-the-game)
6. [Verification Steps](#verification-steps)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, M4 Pro, M4 Max, etc.). **Intel Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). The patched Wine is x86_64 and runs under Rosetta 2. |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI). A licensed CrossOver install from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher into a CrossOver bottle. |
| **Disk space** | ~5 GB for the build tree. |
| **Build time** | ~20–60 min on a 10-core M4; 1.5–2.5 h cold on slower hardware. |
| **GPTK4** *(optional)* | Apple's Game Porting Toolkit 4 for best performance — see [graphics-performance.md](graphics-performance.md). |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals and a fully maxed CPU on any Mac. Performance is CPU + RAM bound, not GPU. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for details.

---

## Prerequisites

### Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Install Homebrew (if not already installed)

```bash
/bin/bash -c "$(curl -fsSL https://brew.sh)"
```bash

### Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Install CrossOver 26.3

Download and install a licensed copy of CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). This is a critical dependency — the patched Wine modules must match CrossOver 26.3's Wine 11.0 ABI.

### Verify Your Setup

```bash

# Confirm Apple Silicon

uname -m

# Should output: arm64

# Confirm CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Confirm the bundled Wine is x86_64 (runs under Rosetta 2)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Should output: ... x86_64

```text

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

**Steps:**

1. Download the latest `FineWine Patcher.app` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open the patcher.
3. Follow the on-screen prompts to:
  - Locate your CrossOver 26.3 installation.
  - Optionally mount the GPTK4 DMG for D3DMetal upgrade.
  - Apply the patched Wine modules.
  - Re-seal the bundle.
4. The patcher outputs `/Applications/CrossOver_Endfield_Patch.app`.

> See [patcher-app/README.md](patcher-app/README.md) for details on the patcher.

---

### Method 2: Scripted Build and Deploy

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash

# One-shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Notes:**

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang. See [04-building-crossover-wine.md](04-building-crossover-wine.md).
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](patches/README.md).

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it — see [graphics-performance.md](graphics-performance.md)).
3. Re-seals the whole bundle with an ad-hoc signature.
4. Verifies the bundle.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

#### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

#### Step 5: Install the Game

Install the Gryphline launcher into the bottle:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In CrossOver, select the **Arknights Endfield** bottle → **Install Application into Bottle**.
3. Point to the downloaded `GRYPHLINK_<version>.exe`.
4. Keep the default install location.
5. Log in and let the launcher download the game.

> Prefer the GUI for the bottle too? Create a *Windows 11 64-bit* bottle named `Arknights Endfield` and set Graphics → D3DMetal, DLSS → on, MSync → on. `UPDATE=1 ./scripts/create-bottle.sh` re-applies the settings to an existing bottle.

---

### Method 3: Manual Build and Deploy

If you prefer to do it by hand (e.g. to understand or audit it):

#### Clone and Build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

#### Deploy into CrossOver Manually

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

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

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept)

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

---

## Bottle Creation and Game Installation

### Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a bottle named **"Arknights Endfield"** with:
- Windows 11 64-bit
- Graphics backend: **D3DMetal**
- DLSS (MetalFX): **on**
- MSync: **on**

To re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

### Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver app).
3. Select the **Arknights Endfield** bottle.
4. Click **Install Application into Bottle** (or run via command line):
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
5. Keep the default install location.
6. Log in and let the launcher download the game.

---

## Running the Game

### From the Gryphline Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch.app`** — not the stock `CrossOver`, whose unpatched Wine fails the anti-cheat.
2. Select the **Arknights Endfield** bottle.
3. Double-click **GRYPHLINK**.
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**.

> The plain **Start** button launches the game's default Vulkan renderer, which is experimental and needs a newer MoltenVK than CrossOver ships (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)).

### Direct Launch (Alternative)

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

To capture a debug log:

```bash

# Wine errors only — cheap enough to leave on while playing

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log — heavy

DEBUG=1 ./scripts/launch-endfield.sh
```text

Calling `bin/wine` yourself? Pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), not `WINEDEBUG`: CrossOver's wrapper overwrites that variable.

---

## Verification Steps

After completing the installation, verify each of the following:

### 1. Patched App Verifies

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app \
  && echo "✅ Patched app verifies"
```bash

### 2. Game Reaches Login Screen

1. Open `CrossOver_Endfield_Patch.app`.
2. Select the **Arknights Endfield** bottle.
3. Launch GRYPHLINK → **Launch with DirectX 11**.
4. **Expected:** The game should reach the account login screen.

### 3. Graphics Backend Confirmed

In the CrossOver bottle's Advanced Settings:
- Graphics → **D3DMetal** (or verify `CX_GRAPHICS_BACKEND=d3dmetal` in `cxbottle.conf`).
- DLSS → on, MSync → on.

### 4. Performance Check

On the reference M4 Pro (24 GB, macOS 27.0): **~60 FPS on Medium** at 100% render scale.

Monitor your performance:
```bash

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Swap pressure

sysctl vm.swapusage
```bash

> See [performance.md](performance.md) for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Troubleshooting

Common failures when running Arknights: Endfield through the patched

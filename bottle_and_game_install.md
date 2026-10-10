# Endfield_FineWine — Installation Guide

**Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine**

> ⚠️ **Read before installing:** These patches are provided *as-is*. They allow the Endfield anti-cheat (ACE) to operate on macOS similarly to Windows, but you take on the risks associated with running the game in an unsupported configuration. This is compatibility work — it does **not** bypass anti-cheat, modify game logic, or redistribute the game. See [LICENSE](LICENSE) for full terms. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Installation Methods](#installation-methods)
4. [Step-by-Step: Scripted Installation (Recommended)](#step-by-step-scripted-installation-recommended)
5. [Step-by-Step: Manual Build & Deployment](#step-by-step-manual-build--deployment)
6. [Creating the Game Bottle](#creating-the-game-bottle)
7. [Installing & Launching the Game](#installing--launching-the-game)
8. [Verification](#verification)
9. [Troubleshooting](#troubleshooting)
10. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides a set of **patches** to CrossOver's Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

The project aims to provide the necessary compatibility edits to bring *Arknights: Endfield* to a near-native macOS gaming experience. Patches by the `DW-Proton` project form the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.

### What This Is

| Component | Description |
|---|---|
| **Patches** (`patches/`) | Modifications to Wine (LGPL-2.1-or-later) — two novel Rosetta 2 signal fixes + dw-proton ACE port |
| **Scripts** (`scripts/`) | Build, swap, bottle creation, and launch automation |
| **Patcher.app** (`patcher-app/`) | GUI equivalent of the module swap + re-seal |
| **Documentation** (`docs/`) | Full engineering write-up and troubleshooting |

### What This Is Not

- ❌ Not a game emulator
- ❌ Not a crack or DRM circumvention
- ❌ Does not redistribute CrossOver, Wine, GPTK, or the game
- ❌ Does not provide in-game advantage

---

## System Requirements

### Hardware

| Requirement | Details |
|---|---|
| **Mac** | **Apple Silicon (M-series)** — Intel is **not supported** |
| **Cooling** | Actively cooled machine required (MacBook Pro, Mac Studio, Mac mini) |
| **⚠️ MacBook Air** | **OFF-LIMITS** — no active cooling; severe thermal throttling |
| **RAM** | 16 GB minimum (12–16 GB typical usage); 24 GB recommended |

### Software

| Requirement | Command / Source |
|---|---|
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | Licensed *Arknights: Endfield* from [endfield.gryphline.com](https://endfield.gryphline.com) |
| **GPTK4** *(highly recommended)* | Apple's Game Porting Toolkit 4 — see [Graphics & Performance](#graphics--performance) |

### Disk & Time

- **Build tree:** ~5 GB
- **Build time:** ~20–60 min on a 10-core M4 (longer on fewer cores; 1.5–2.5 h cold on CI runners)

---

## Installation Methods

| Method | Best For | Effort |
|---|---|---|
| **[FineWine Patcher.app](#using-the-finewine-patcher-app)** | Most users — GUI, no terminal | Low |
| **Scripted (`scripts/`)** | Developers, auditable deployment | Medium |
| **Manual** | Full control, understanding each step | High |

---

## Step-by-Step: Scripted Installation (Recommended)

### Prerequisites

Run these first to ensure all dependencies are present:

```bash

# Install Rosetta 2 (required — patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew dependencies

brew install bison mingw-w64 meson pkg-config
```bash

### 1. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```python

### 2. Build the Patched Wine

```bash
./scripts/build-wine.sh all
```python

This single command runs the full pipeline: dependencies → fetch source → apply patches → configure → build.

**Optional — step by step** (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **Note:** No `cx-llvm` / `win32on64` needed. Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.

### 3. Deploy Into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**With GPTK4:**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

> ⚠️ **Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

### 4. Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the **"Arknights Endfield"** bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync).

### 5. Run the Game

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

Then:
1. Select the **Arknights Endfield** bottle
2. Double-click **GRYPHLINK**
3. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

> **Run `CrossOver_Endfield_Patch.app` — NOT the stock `CrossOver.app`.** The unpatched Wine fails the anti-cheat.

---

## Step-by-Step: Manual Build & Deployment

If you prefer to do it by hand (e.g., to understand or audit it):

### 1. Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

### 2. Deploy Into CrossOver — Manual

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

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

### 3. Re-seal Instead of Stripping the Seal

Why re-seal instead of stripping the seal: a bundle with a broken seal gets flagged as *"damaged"* and every binary in it is killed. Don't just delete the seal. See [05-swapping-into-crossover.md → Verified recipe](docs/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

---

## Creating the Game Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher into it:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or via CLI: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
3. Keep the default install location
4. Log in and let the launcher download the game

**Prefer the GUI for the bottle too?** Create a *Windows 11 64-bit* bottle named `Arknights Endfield` and set:
- Graphics → **D3DMetal**
- DLSS → **on**
- MSync → **on**

`UPDATE=1 ./scripts/create-bottle.sh` re-applies the settings to an existing bottle.

---

## Installing & Launching the Game

### From the Gryphline Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch`** — not the stock `CrossOver`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

That item starts the game with `-force-d3d11`. The plain **Start** button launches the game's default Vulkan renderer, which is experimental.

### Or Start `Endfield.exe` Directly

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

## Verification

### 1. Verify the Patched App Signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

### 2. Verify the Bottle Configuration

```bash
grep -E "CX_GRAPHICS_BACKEND|WINEMSYNC|D3DM_ENABLE_METALFX" \
  "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

Expected output:

```bash
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
"D3DM_ENABLE_METALFX" = "1"
```text

### 3. Verify the Game Reaches the Login Screen

Launch the game and confirm:
- The game reaches the **login screen** (not a white/blank screen)
- The ACE anti-cheat initializes without "driver error 13"
- The Gryphline launcher reports the game as installed

### 4. Performance Check (Optional)

On an M4 Pro with 24 GB, Max settings, DXMT + `-force-d3d11` + GPTK4:

```bash

# Check CPU/RAM pressure during gameplay

top -l 1 -o mem -n 10 -stats command,mem
sysctl vm.swapusage
```bash

Expected: ~120 FPS, ~8–12 GB RAM usage, chip temperatures up to ~90 °C under sustained play (normal for this workload).

---

## Troubleshooting

### Setup & Deployment

| Issue | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** |

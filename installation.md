# Endfield_FineWine — Installation Guide

**Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Prerequisites & Dependencies](#prerequisites--dependencies)
4. [Installation Method 1: Patcher.app (Recommended)](#installation-method-1-patcherapp-recommended)
5. [Installation Method 2: Manual Build & Installation](#installation-method-2-manual-build--installation)
6. [Verification](#verification)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine provides the necessary compatibility edits to bring **Arknights: Endfield** to a near-native macOS gaming experience on Apple Silicon. The project:

- Provides **patches** to CrossOver's (LGPL) Wine
- Provides **scripts** and **documentation** to build and deploy them
- Does **NOT** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each

Patches by the `DW-Proton` project have been used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS. This project does **NOT** bypass anti-cheat, but rather adjusts the CrossOver environment to allow for Endfield's anti-cheat services to run uninterrupted.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write-up of how it was found.

---

## System Requirements

| Requirement | Minimum | Recommended | Notes |
|---|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro / M3 Pro | **Intel NOT supported** |
| **macOS** | 15 (Sequoia) | 27.0 / 26.5 | Tested on 27.0 / 26.5 |
| **RAM** | 16 GB | 24 GB | ~8–12 GB RAM usage with GPTK4 |
| **Disk** | ~5 GB | ~10 GB | Build tree + game installation |
| **CrossOver** | 26.3 (licensed) | 26.3 | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Game** | Arknights: Endfield (licensed) | — | Installed via Gryphline launcher |

### Performance Expectations

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`** with **GPTK4 (highly recommended)**, ~8–12 GB RAM.

> [!WARNING]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

---

## Prerequisites & Dependencies

### Required Software

| Package | Installation Command | Purpose |
|---|---|---|
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Required — patched Wine is x86_64 |
| **CrossOver 26.3** | [Download from CodeWeavers](https://www.codeweavers.com/crossover) | Licensed copy required |
| **Xcode CLT** | `xcode-select --install` | Build toolchain |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) | Dependency manager |
| **The Game** | [endfield.gryphline.com](https://endfield.gryphline.com) | Licensed copy required |

### Optional but Highly Recommended

| Package | Purpose |
|---|---|
| **Apple Game Porting Toolkit v4 (GPTK4)** | Best performance (120 FPS, ~50% less RAM) |

> [!IMPORTANT]
> **Apple Game Porting Toolkit v4 (GPTK4) is highly recommended.** The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB) were achieved with the GPTK4 patch installed. Running without GPTK4 can cause severe stuttering, lower framerates, and shader translation bottlenecks.

### Build Time

- ~10 min on a 10-core M4
- Longer on fewer cores
- 1.5–2.5 h cold on the 3-vCPU CI runner

---

## Installation Method 1: Patcher.app (Recommended)

The easiest way to get started is using the **FineWine Patcher.app** GUI.

### Step 1: Download the Patcher

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Step 2: Install the Patched CrossOver

1. Open **FineWine Patcher.app**
2. Follow the on-screen instructions to create `/Applications/CrossOver_Endfield_Patch.app`
3. The patcher will:
  - Copy your CrossOver 26.3 installation
  - Swap in the 3 patched Wine modules
  - Re-seal the bundle with an ad-hoc signature
  - Verify the signature

### Step 3: Install GPTK4 (Optional)

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Step 4: Create the Bottle

1. Run **CrossOver_Endfield_Patch.app**
2. Create a new bottle named **"Arknights Endfield"** (Windows 11 64-bit)
3. Set Graphics → **D3DMetal**, DLSS → **on**, MSync → **on**

### Step 5: Install the Game

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Keep the default install location, log in, and let the launcher download the game

---

## Installation Method 2: Manual Build & Installation

For users who prefer a manual, auditable deployment.

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Install Dependencies

```bash

# Install Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew dependencies

brew install bison mingw-w64 meson pkg-config
```bash

### Step 3: Build the Patched Wine

```bash

# One-shot build: deps -> fetch -> patch -> configure -> build

./scripts/build-wine.sh all

# Or step by step (useful if something needs attention):

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> [!NOTE]
> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.

### Step 4: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

#### Manual Deployment (Auditable)

If you prefer to do it by hand:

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

### Step 5: Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```python

Then install the Gryphline launcher into it via CrossOver's GUI:
1. Open **CrossOver_Endfield_Patch.app** — **NOT** the stock CrossOver app
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

> [!IMPORTANT]
> **Set the bottle backend to DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) in the launcher: dropdown next to Start → "Launch with DirectX 11" or add `-force-d3d11` flag. **Do NOT use NVIDIA DLSS** — use TAAU or FSR3.

### Step 6: Launch the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Verification

### Verify the Patched App

```bash

# Verify the code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"

# Check the Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### Verify the Bottle

```bash

# Check bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

Expected keys:
- `CX_GRAPHICS_BACKEND = d3dmetal`
- `CX_ACTIVE_GRAPHICS_BACKEND = d3dmetal`
- `WINEMSYNC = 1`

### Verify the Game Launches

1. Open **CrossOver_Endfield_Patch.app**
2. Select the **Arknights Endfield** bottle
3. Launch GRYPHLINK with **"Launch with DirectX 11"**
4. The game should reach the login screen

> [!NOTE]
> If you see a white/blank screen, the game's renderer was reset to Vulkan or DirectX 12 by an update. Re-select **DirectX 11** in the launcher's dropdown next to the Start button.

---

## Troubleshooting

### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3 specifically.

### "CrossOver_Endfield_Patch is damaged and can't be opened" (over and over) / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it (it moves an old copy macOS won't let it delete to the Trash). If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript

Details: [05-swapping-into-crossover.md → Verified recipe](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

### Start programs from the CrossOver window, not from the

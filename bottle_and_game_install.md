# Endfield_FineWine — Installation Documentation

> **What this is:** A set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** Own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method A: FineWine Patcher.app (Recommended)](#method-a-finewine-patcherapp-recommended)
  - [Method B: Manual Build & Install](#method-b-manual-build--install)
4. [Verification](#verification)
5. [Troubleshooting](#troubleshooting)
6. [Uninstallation](#uninstallation)
7. [Docker](#docker)
8. [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI) |
| **Rosetta 2** | Required (x86_64 Wine runs under Rosetta 2 translation) |
| **Xcode CLT** | Command Line Tools for Xcode |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher into a CrossOver bottle |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals and a fully maxed CPU on any Mac; performance is CPU + RAM bound, not GPU.

---

## Prerequisites

Run these once before installing:

```bash

# 1. Install Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** CrossOver 26.3 must be purchased and installed from [codeweavers.com](https://www.codeweavers.com/crossover) before proceeding. The build does **not** bundle CrossOver.

---

## Installation Methods

### Method A: FineWine Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. Download `FineWine Patcher.app` from the latest release.
2. Mount the *"Evaluation environment for Windows games …"* DMG if you want GPTK4 / D3DMetal (optional — the patcher reads it from the copy you supply; it is never bundled).
3. Run the patcher and follow the GUI prompts. It will:
  - Build the patched Wine
  - Deploy into a copy of CrossOver → `/Applications/CrossOver_Endfield_Patch.app`
  - Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
4. Install the Gryphline launcher into the bottle via CrossOver's GUI.

> **Licensing note:** The patcher never bundles CrossOver, GPTK, or the game. Only the patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0) are bundled in the app payload.

---

### Method B: Manual Build & Install

For users who prefer an auditable, step-by-step deployment.

#### Step 1: Clone and build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **Note:** No `cx-llvm` / `win32on64` needed. Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang. See [docs/installation.md](docs/installation.md).

#### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

#### Step 3: Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher into it:
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
- Or run: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
- Keep the default install location, log in, and let the launcher download the game.

#### Step 4: Run the game

**From the Gryphline launcher (recommended):** open **`CrossOver_Endfield_Patch`** — not the stock `CrossOver`, whose unpatched Wine fails the anti-cheat — select the **Arknights Endfield** bottle, double-click **GRYPHLINK**, then use the **dropdown next to the Start button → "Launch with DirectX 11"**.

Or start `Endfield.exe` directly:

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **Important:** The plain Start button uses the game's default Vulkan renderer (experimental). Use **"Launch with DirectX 11"** for the stable D3DMetal path.

---

## Verification

After installation, verify the setup:

1. **Check the patched app exists:**
   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

2. **Check the bottle:**
   ```bash
   ls "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/"
```bash

3. **Launch the game** via `CrossOver_Endfield_Patch.app` (not stock CrossOver). You should reach the login screen.

4. **Verify the renderer** (in-game): the game should render via D3DMetal. If you see a white screen, ensure you launched with **DirectX 11** (the game may have reset to Vulkan/DX12 after an update).

---

## Troubleshooting

### Setup & deployment

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | The swap needs a matching Wine ABI. Install CrossOver 26.3. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE "driver error 13" comes back** | The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app. |
| **Start programs from the CrossOver window**, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/` (also what Spotlight/Launchpad find). Those stubs' signatures don't verify, so macOS can report them as damaged. |
| **GRYPHLINK isn't listed in the bottle** (CrossOver shows only "Uninstall GRYPHLINK") | The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line). Re-register them: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install`. |

### In-game graphics

| Issue | Solution |
|-------|----------|
| **White / blank screen (very common after a game update)** | The game shipped an update that reset its renderer to **Vulkan or DirectX 12**. **Fix:** run the game in DirectX 11 — start it with the launcher's **Launch with DirectX 11**, or launch Unity with `-force-d3d11`. Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). |
| **Vulkan mode: the screen goes black after you change FPS or V-Sync** | CrossOver's MoltenVK doesn't survive the game recreating its swapchain. Stop the game with: `CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"; WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k`. Then install MoltenVK 1.4.2 or the patched one, or play in DirectX 11. |
| **Vulkan mode: logged out with every app closed after teleporting to Snowy Forest** | A GPU hang that makes macOS kill WindowServer. The patched MoltenVK is meant to fix this; with stock MoltenVK, play that area in DirectX 11. |
| **Vulkan mode: bushes/grass render as odd, stretched polygons** | The game's Vulkan pipeline cache is stale. Delete `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` and let it rebuild. |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher. |
| **High Resolution Mode** renders a white screen | Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)). |
| **Black screen on later launches** | Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings. |

### General

- **Two copies of the game running** — e.g. a direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`); quit both and start one.
- **

# FineWine Installation Documentation

## Project Overview

FineWine is a compatibility layer that enables running Windows games on Apple Silicon Macs. This documentation covers the installation, setup, and configuration of FineWine and its associated components.

## System Requirements

### Hardware

- Apple Silicon Mac (M1, M2, M3, or M4 series)
- macOS 15 (Sequoia) or newer recommended
- 16 GB RAM minimum (24 GB+ recommended for optimal performance)

### Software

- Xcode Command Line Tools (`xcode-select --install`)
- Homebrew package manager (`/opt/homebrew` on Apple Silicon)
- Rosetta 2 (installed via `softwareupdate --install-rosetta --agree-to-license`)
- CrossOver 26.3 specifically (licensed version required for Patcher path)

### For FineWine Standalone

- macOS 26 or newer
- No CrossOver or Rosetta 2 required

### For FineWine Patcher

- macOS 15 or newer
- CrossOver 26.3 licensed install
- Rosetta 2 installed

## Installation Methods

### Method 1: FineWine Standalone (Menu Bar App)

#### Quick Start

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Unzip it and move `FineWine.app` to `/Applications`
3. Open it. FineWine lives in the menu bar; its main window opens from there
4. Click **Add New** (**+**) in the window's toolbar and choose **New Prefix**
5. Give it a name, and keep **FineWine Defaults** or pick one of your own profiles
6. Right-click the prefix, choose **Run Installer…** and select the game's Windows installer
7. Start a program from the list or from the menu bar
8. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad and the Dock

#### Building from Source

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build the runtime

./scripts/build-finewine.sh app
```bash

### Method 2: FineWine Patcher (CrossOver Patching)

#### Quick Start (Automated Setup)

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it
3. Choose **Automated Setup…**. It:
  - Creates the patched copy, `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself
  - Asks for the Gryphline installer, creates the bottle in the patched app and starts the installer

#### Manual Build and Deploy

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle and install the game

./scripts/create-bottle.sh

# 4. Run the game from the Gryphline launcher

open /Applications/CrossOver_Endfield_Patch.app
```bash

## Dependency Installation

### Homebrew Packages

```bash

# Install required packages

brew install bison mingw-w64 pkgconf ccache

# Optional packages for graphics

brew install freetype gnutls molten-vk sdl2
```text

### CrossOver Specific

- Ensure CrossOver 26.3 is installed and licensed
- The patched modules must match CrossOver's Wine ABI
- GPTK4 (optional) requires downloading from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)

## Building the Patched Wine

### Step-by-Step Build

```bash

# One-shot build

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # download the CrossOver 26.3.0 source
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure
./scripts/build-wine.sh build      # make -j, only the modules that get swapped
```yaml

### Build Notes

- No `cx-llvm` / `win32on64` needed. Endfield is 64-bit only
- The build is deliberately minimal (no bundled fonts, TLS or graphics libraries)
- Only the swapped modules are used; CrossOver already provides everything else
- Environment overrides: `CX_VER` (default `26.3.0`), `BUILD_DIR` (default `./build`), `JOBS` (default: all cores)

## Creating the Bottle and Installing the Game

### Important Notes

- **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates
- If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`

### Bottle Creation

```bash

# Script method

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS (MetalFX) + MSync

# Patcher method

# Automated Setup… does the whole fresh install

```text

### Bottle Options for `create-bottle.sh`

| Variable | Default | Effect |
|---|---|---|
| `UPDATE=1` | off | Re-apply the settings to an existing bottle |
| `BOTTLE` | `Arknights Endfield` | Bottle name |
| `BACKEND` | `d3dmetal` | `d3dmetal`, `dxmt`, `dxvk` or `wined3d` |
| `MSYNC` | `1` | `0` turns MSync off |
| `METAL_HUD` | `0` | `1` turns on Apple's Metal Performance HUD |
| `MAX_FPS` | unset | Sets `D3DM_MAX_FPS` (a D3DMetal frame cap), e.g. `60` |

### Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Install it into the bottle, either from CrossOver (**Arknights Endfield** → *Install Application into Bottle*) or from Terminal:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
3. Keep the default install location, log in, and let the launcher download the game

## Running the Game

### Supported Launch Methods

#### Through Gryphline Launcher (Recommended)

1. Open the launcher from the patched CrossOver's bottle page (**Start**)
2. Choose **Launch with DirectX 11** from the dropdown next to Start

#### Direct Game Launch (Unsupported)

> **CAUTION**: Starting `Endfield.exe` directly, without the Gryphline launcher, is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

- **Launcher (supported path)**: add `--debugmsg` to the `wine` command above, for example `--debugmsg err+all`
- **Calling `bin/wine` yourself**: pass channels with `--debugmsg`, not `WINEDEBUG`. CrossOver's wrapper overwrites that variable
- `launch-endfield.sh` (unsupported direct launch):
  ```bash
  DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
  DEBUG=1 ./scripts/launch-endfield.sh        # The full CrossOver log
```bash

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

- Install CrossOver 26.3 specifically. The swapped modules must match its Wine ABI

### "CrossOver_Endfield_Patch is damaged and can't be opened"

1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals it
3. If you edited files inside the patched app by hand, re-seal it yourself:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13" comes back

- Check the swap paths, and that you launched the *patched* app

### Clicking a bottle's program opens the *stock* CrossOver

1. Quit both apps
2. Delete the stubs under `~/Applications/CrossOver/…`
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**

### Program stubs reported as damaged

- Start programs from the CrossOver window, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`

### Program returns `11`, with only two `msync:` lines

- Those two lines are normal wineserver startup output
- Status `11` is what macOS reports for a process killed by `SIGSEGV`
- Run the same program through the patched app's `wine` from Terminal to see the real error

### GRYPHLINK isn't listed in the bottle

- Re-register them:
  ```bash
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

### Black window when starting `Endfield.exe` directly

- Direct launches are not a supported way to use FineWine
- Start the game from the Gryphline launcher

### Two copies of the game running

- Quit both and start one. They fight over the same files

### Freeze with sound still playing on a 16 GB Mac

- The memory-pressure freeze described in the documentation
- Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch

### Something else?

- Capture a failure log with `scripts/01-capture-failure.sh` and open an issue

## Graphics Backends and Configuration

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch flag** | `-force-d3d11` (the launcher's **Launch with DirectX 11**) |
| **GPTK4** | Optional; it upgrades the D3DMetal backend, not DXMT |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended**. Smooth and fast |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works, but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Works, but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader-compilation stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library`: white screen |

### DLSS Under DXMT

| DXMT build | What to use |
|---|---|
| **Stock CrossOver 26.3 / DXMT 0.80** | **TAAU** or **AMD FSR3**. The FineWine Patcher updates Wine and MoltenVK but keeps the source CrossOver's DXMT modules, so patching alone leaves this bug in place |
| **DXMT with the NGX fix** | DLSS upscaling has been tested working in Endfield's D3D11 path. Turn on the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings |

### GPTK4 Installation (Optional)

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → the Downloads list
2. Download **"Evaluation environment for Windows games 4.x"**
3. Mount the `.dmg`. It appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name
4. Apply it to your **patched** CrossOver copy:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Documentation and Resources

### Main Entry Points

| For | Read |
|---|---|
| Patched CrossOver: setup and problems | [installation.md](docs/installation.md), [troubleshooting.md](docs/troubleshooting.md), [graphics-performance.md](docs/graphics-performance.md) |
| Patched CrossOver: how it works | [technical.md](docs/technical.md) — the two Rosetta 2 fixes, the anti-cheat port, the module swap, the graphics paths, DLSS |
| Steam with NotProton | [notproton.md](docs/notproton.md) |
| FineWine standalone | [finewine-app/README.md](finewine-app/README.md) |
| Using another Wine build in FineWine | [finewine-runtime-format.md](docs/finewine-runtime-format.md) |
| Patches and scripts | [patches/README.md

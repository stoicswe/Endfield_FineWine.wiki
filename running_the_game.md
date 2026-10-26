# Running the Game

## Overview

This page provides comprehensive instructions for running **Arknights: Endfield** on Apple Silicon macOS using the custom-patched CrossOver Wine from the Endfield_FineWine project. The game requires specific compatibility patches to bypass anti-cheat and graphics translation barriers.

## Quick Start

> **Important:** Fresh installs require patching CrossOver **first**, then creating the bottle and installing the Gryphline launcher from the patched app. CrossOver stamps program launchers with the creating app's bundle identifier, so a bottle created in stock CrossOver will always open the stock app.

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
**Automated Setup…** does the whole fresh install from the CrossOver selected on its main page: it creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app and starts the installer.

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it with `scripts/launch-endfield.sh` (or the `wine` command in [docs/installation.md](docs/installation.md#5-run-the-game)); the Gryphline launcher is only needed to install and update the game.

### Manual Build and Installation

#### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

# DLSS needs the DXMT NGX fix; see the compatibility note above.

```python

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

## Running the Game

The Gryphline launcher is only needed to install and update the game. Once it is installed, start the game directly — the game has its own login screen — which skips the launcher entirely and adds `-force-d3d11`:

### Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug logging

To capture a debug log, run `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only — cheap enough to leave on while playing) or `DEBUG=1 ./scripts/launch-endfield.sh` (the full CrossOver log — heavy). Calling `bin/wine` yourself? Pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), not `WINEDEBUG`: CrossOver's wrapper overwrites that variable — with `-all`, or with `CX_LOG` set, with its own heavy default channel list.

## Running the Launcher

To install or update the game, open the Gryphline launcher from the patched CrossOver's bottle page (**Start**). If its window closes immediately, start it through the *direct* wine path instead — the launcher\'s Chromium/QtWebEngine renderer crashes on the GUI path, not an ACE problem (see [docs/15](project-information/15-launcher-qtwebengine-crash.md)):

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Graphics Backend Selection

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

- **D3DMetal** — DirectX 11/12 → Metal, with DLSS upscaling served by MetalFX. GPTK updates replace this backend\'s D3DMetal payload.
- **DXMT** — DirectX 11 → Metal; supports DLSS upscaling through MetalFX when its NGX resource-parameter fix is present (see below).
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS).

Enable **MSync**. For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). With CrossOver 26.3\'s stock DXMT 0.80, use **TAAU** or **AMD FSR3** until that fix is included; FineWine 1.2.3 preserves the source app\'s DXMT modules. [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) can set the backend and backend-specific toggle (the `cxbottle.conf` keys are listed in [06-graphics-and-gptk.md → Selecting a backend](06-graphics-and-gptk.md#selecting-a-backend-in-crossover-26)). AVX2 (from Rosetta 2 on macOS 15+, not from GPTK) needs no setting: CrossOver\'s `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`.

## Running with Different Graphics Backends

### DirectX 11 (Recommended)

```bash

# Using the easy launcher script

./scripts/launch-endfield.sh

# Or direct wine command

$CXR/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Vulkan

```bash

# Using the easy launcher script with Vulkan flag

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

### DirectX 12 (Not Recommended)

```bash

# This typically results in a white screen due to vkd3d limitations

$CXR/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

## Troubleshooting Common Issues

### Game Won't Launch

1. **Check if the patched CrossOver app is being used:**
   ```bash

# Verify you're using the patched app, not stock CrossOver

   ls -la /Applications/CrossOver*.app

# Should see CrossOver_Endfield_Patch.app

```bash

2. **Ensure the bottle is created with the patched app:**
   ```bash

# If you see "CrossOver.app is version X, expected 26.3" error

# Recreate the bottle using the patched app

   ./scripts/create-bottle.sh
```bash

3. **Check for leftover Wine processes:**
   ```bash
   pkill -9 wineserver || true
   pkill -9 Endfield.exe || true
```bash

### Graphics Issues

1. **Black screen with DX12:**
  - The game defaults to DirectX 12, which fails under CrossOver 26.3
  - Use `-force-d3d11` or select "Launch with DirectX 11" in the launcher

2. **White screen with D3DMetal:**
  - Ensure the bottle backend is set correctly
  - Try switching to DXMT backend: `CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh`

3. **Vulkan issues:**
  - Use `-force-vulkan` flag for Vulkan renderer
  - Ensure the patched MoltenVK is being used (comes with the patcher)

### Launcher Issues

1. **Launcher crashes immediately:**
   ```bash

# Use the direct wine path instead of GUI

   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
     --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

2. **Launcher won't install the game:**
   ```bash

# Ensure you're using the patched CrossOver app

   open /Applications/CrossOver_Endfield_Patch.app

# Then install the game through the bottle

```text

### Performance Issues

1. **Low FPS or stutters:**
  - Close background applications before launching
  - Use `-force-d3d11` for better performance
  - Consider using DXMT backend for lower memory usage

2. **Memory pressure freezes:**
  - Quit other applications before playing
  - Use DXMT backend (uses ~50% less RAM than D3DMetal)
  - Monitor memory usage with `top -l 1 -o mem -n 10 -stats command,mem`

## Advanced Launch Options

### Custom Launch Arguments

```bash

# Launch with specific graphics settings

$CXR/bin/wine --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 \
  --verbose

# Launch with debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Launch with specific backend

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

### Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=dxmt

# Enable debug logging

export CX_LOG=1

# Force DirectX 11

export GFXARGS="-force-d3d11"
```text

## Related Documentation

- [Installation Guide](docs/installation.md) - Detailed setup instructions
- [Graphics Performance](docs/graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Technical Architecture](docs/technical.md) - Under-the-hood details
- [NotProton Integration](docs/notproton.md) - Running through Steam with NotProton

## Support

For issues with running the game, check the troubleshooting documentation or create an issue in the repository with the appropriate logs captured using the debug logging instructions above.

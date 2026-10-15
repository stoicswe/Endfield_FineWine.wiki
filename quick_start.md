# Endfield_FineWine — Quick Start

## Project Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

### What This Project Does

- Patches CrossOver's Wine to allow Endfield's anti-cheat services to operate on macOS
- Uses dw-proton patches as the basis for VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands
- Optimizes DirectX 11/Vulkan calls to Apple's D3DMetal
- Does **NOT** bypass anti-cheat, but adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted

> **⚠️ Important:** These patches are provided as-is. While they allow the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

## Quick Start

### Using the Patcher.app

**Recommended approach:** Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

#### Basic Steps:

1. Download the latest patcher from the releases page
2. Run the patcher and follow the guided setup
3. The patcher will:
  - Build the patched Wine (if needed)
  - Deploy it into a copy of CrossOver
  - Create the "Arknights Endfield" bottle
  - Install the Gryphline launcher
  - Set up the double-clickable launcher app

#### What the Patcher Does:

- Builds a minimal 64-bit-only Wine with anti-cheat patches
- Swaps only 3 core modules into CrossOver (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Re-seals the bundle with an ad-hoc signature
- Creates a double-clickable `Arknights Endfield.app` launcher

### Manual Build and Installation

#### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

#### Step-by-Step Build Process

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine (all dependencies, fetch, patch, configure, build)

./scripts/build-wine.sh all          # ~20-60 min

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # Creates /Applications/CrossOver_Endfield_Patch.app

# 4. Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# 5. Run the game

open /Applications/CrossOver_Endfield_Patch.app   # NOT the stock CrossOver app
```bash

#### Alternative: Step-by-Step Build

```bash

# Step 1: Dependencies

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...

# Step 2: Fetch source

./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)

# Step 3: Apply patches

./scripts/build-wine.sh apply      # git apply all 24 patches

# Step 4: Configure

./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`

# Step 5: Build

./scripts/build-wine.sh build      # make -j
```yaml

## Running the Game

### Method 1: Double-Click Launcher App

The patcher creates a double-clickable **`Arknights Endfield.app`** next to the patched CrossOver. This opens the Gryphline launcher through the direct wine path.

**Why this method:**
- The launcher's Chromium web UI crashes when started from the CrossOver app's bottle Start button
- This direct path stays up where the CrossOver GUI's Start button crashes the launcher's Chromium renderer
- Use it to install, update, and play the game

### Method 2: Direct Game Launch

Once the game is installed (after using the launcher to log in and download), you can launch directly:

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Graphics Backend Options

The game requires **DirectX 11** mode to work properly:

```bash

# Force DirectX 11 via launcher (recommended)

# In the Gryphline launcher: dropdown next to Start → "Launch with DirectX 11"

# Or via command line

./scripts/launch-endfield.sh  # Includes -force-d3d11 flag
```bash

**⚠️ Critical:** Do NOT enable NVIDIA DLSS in graphics settings — it causes a black screen under DXMT. Use TAAU first (or AMD FSR3 if you prefer its image) for upscaling.

## Technical Architecture (Under the Hood)

### Key Components

1. **Two Novel Rosetta 2 CPU bug fixes:**
  - Skipping multi-byte `0F 1F` NOP exception loops
  - Fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`

2. **dw-proton anti-cheat port:**
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoofer
  - High-resolution QPC timing loops

3. **Surgical module swap:**
  - Only 3 Wine modules are swapped into CrossOver
  - Dynamic linker `LC_RPATH` corrections for D3DMetal loading

4. **Graphics translation mechanics:**
  - DXMT (`-force-d3d11`) is the primary D3D11→Metal path
  - GPTK4/D3DMetal changes are optional for DXMT
  - DirectX 11 is required for the game to work

### Recommended Configuration

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **Mods (EFMI)** | ✅ Loads and works |

## Performance Notes

### Hardware Requirements

- **Apple Silicon Mac** (M-series) with active cooling
- **macOS 15+** (tested on 27.0 / 26.5)
- **24 GB+ RAM** recommended (16 GB may work with lower settings)
- **Rosetta 2** required for x86_64 Wine

### Performance Characteristics

- **CPU-bound:** Expect CPU to be completely maxed out
- **Memory usage:** ~8-12 GB RAM with DXMT, ~16 GB with D3DMetal
- **Temperatures:** Expect ~90°C under sustained play
- **Swap pressure:** Significant on unified memory systems

### Optimization Tips

1. **Close background applications** before launching
2. **Use `-force-d3d11`** launch flag (or select "Launch with DirectX 11" in launcher)
3. **Set in-game resolution** to 1080p or use 70-80% render scale to reduce GPU memory pressure
4. **Enable MSync** in CrossOver bottle settings
5. **Use TAAU or AMD FSR3** for upscaling (avoid NVIDIA DLSS with DXMT)

## Troubleshooting Common Issues

### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:** The swap needs a matching Wine ABI. Install CrossOver 26.3.

### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.

### Issue: ACE "driver error 13" comes back

**Solution:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

### Issue: White/blank screen after game update

**Solution:** The game shipped an update that reset its renderer to Vulkan/DX12. **Fix: run the game in DirectX 11** — start it with the launcher's "Launch with DirectX 11" or launch with `-force-d3d11`.

## Additional Resources

### Documentation

- [Installation Guide](docs/installation.md) — Detailed setup instructions
- [Graphics Performance](docs/graphics-performance.md) — Backend comparison and optimization
- [Technical Architecture](docs/technical.md) — Deep dive into how it works
- [Troubleshooting](docs/troubleshooting.md) — Common issues and solutions

### Scripts

- [Scripts README](scripts/README.md) — All available scripts and their purposes
- [Launch Script](scripts/launch-endfield.sh) — Easy game launching with debug logging

### Performance Documentation

- [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) — Measured performance on memory-constrained systems
- [Graphics Backend Landscape](docs/06-graphics-and-gptk.md) — Overview of graphics backends and GPTK4

## License

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches:** Modifications to Wine (LGPL-2.1-or-later)
- **CrossOver, GPTK, and the game:** You bring your own licensed copies of each

## Credits

- **dw-proton / Dawn Winery** — The Linux ACE/Endfield patches that stage 2 ports
- **CodeWeavers CrossOver** and the **Wine** project — The foundation this builds on
- **Apple Game Porting Toolkit** — D3DMetal
- **Khronos Group MoltenVK** — The Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — The prior art that framed the Rosetta VMProtect problem

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

**Ready to get started?** Download the latest patcher from the releases page and follow the quick start instructions above!

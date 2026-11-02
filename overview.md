# Endfield_FineWine — Arknights: Endfield on Apple Silicon

![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg) ![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg) ![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)

## Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to near-native macOS gaming experience, overcoming anti-cheat protection and graphics translation challenges.

> ⚠️ **These patches for Crossover are provided as-is.** While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

### What This Project Provides

- **Patches** to CrossOver's (LGPL) Wine for anti-cheat compatibility
- **Scripts** to build, deploy, and configure the patched environment
- **Documentation** covering the full engineering implementation
- **No redistribution** of CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself

### Project Website

**[endfield-finewine.web.app](https://endfield-finewine.web.app)**

---

## Quick Start

> 📋 **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app.

### Using the Patcher.app

1. Use the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) for the latest available release patcher
2. **Create Patched Copy…** produces the patched CrossOver on its own
3. **Automated Setup…** does the whole fresh install:
  - Creates the patched copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4
  - Asks you to download the Gryphline installer
  - Reviews bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  - Creates the bottle in the patched app and starts the installer

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # Build the patched Wine

./scripts/swap-into-crossover.sh   # Deploy into CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # Create the "Arknights Endfield" bottle

open /Applications/CrossOver_Endfield_Patch.app   # Run the game
```python

Full requirements and manual deployment: **[docs/installation.md](docs/installation.md)**.

---

## Technical Architecture (Under The Hood)

For a deep dive into the compatibility architecture, Rosetta 2 bug fixes, anti-cheat porting, and graphics translation pipeline, read **[docs/technical.md](docs/technical.md)** which covers:

- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and QPC timing loops
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected
- **Graphics translation mechanics:** DXMT vs D3DMetal vs DXVK vs MoltenVK
- Complete subsystem research and milestone reports in [docs/](docs/)

---

## Hardware Specs & Real-World Performance

**Tested on:** Apple **M4 Pro** (MacBook Pro, 12-core, 24 GB unified memory), macOS 27.0, CrossOver 26.2/26.3

| Configuration | Expected FPS |
|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | **~120 FPS** on Max settings using DXMT + `-force-d3d11` + TAAU |
| M4 Pro / M3 Pro (D3DMetal fallback) | ~60 FPS on Medium, 100% render scale |
| **M3 base (8-core, 24 GB)** | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | ~45–60 FPS on Medium/Low settings |
| **MacBook Air (any chip)** | ❌ **Not recommended** — no active cooling; expect severe thermal throttling |

> ⚠️ **CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS.** Use **TAAU** or **AMD FSR3** on that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling through MetalFX.

> 💡 **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Graphics Backends

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS under DXMT: Stock and Patched Builds

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. FineWine 1.2.3 alone does not replace DXMT with a fixed build.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle and select DLSS in the game's graphics settings.

See **[graphics-performance.md](graphics-performance.md)** for complete backend details.

---

## Installation & Setup

### Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). The patched Wine is x86_64. |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI). A licensed CrossOver install from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher into a CrossOver bottle. |
| **Disk / time** | ~5 GB for the build tree; the build takes ~20–60 min. |
| **GPTK4** *(highly recommended)* | Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% RAM reduction). |

### Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### Deploy into CrossOver

**Scripted (recommended):**
```bash
./scripts/swap-into-crossover.sh
```bash

**Manual:**
```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap the 3 patched modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Patch ntdll.so rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Then install the Gryphline launcher:

# Download the Windows launcher from endfield.gryphline.com

# Use CrossOver → Arknights Endfield → Install Application into Bottle

# Or: /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe)

```bash

### Run the Game

Start the game from the Gryphline launcher, which also installs and updates it. Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start.

> 💡 **Direct game launch (unsupported):** starting `Endfield.exe` directly, without the Gryphline launcher, is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

---

## Troubleshooting

Common failures and fixes:

- **"CrossOver.app is version X, expected 26.3"** — Install CrossOver 26.3.
- **"CrossOver_Endfield_Patch is damaged and can't be opened"** — Re-run `./scripts/swap-into-crossover.sh`, which re-seals it.
- **ACE "driver error 13"** — Verify the swap paths and that you launched the *patched* app.
- **Clicking a bottle's program opens the *stock* CrossOver** — Delete stock app launchers from `~/Applications/CrossOver/` and re-create from `

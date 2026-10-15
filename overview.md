# Endfield_FineWine Wiki — Overview

## Project Summary

**Endfield_FineWine** is a compatibility layer that enables running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides the necessary patches, scripts, and documentation to bring the game to near-native macOS gaming performance.

- **Name:** Endfield_FineWine
- **Description:** Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Releases (and nightlies) also ship `Arknights.Endfield.app.zip` — the double-clickable launcher alias — which you can drop next to the patched app.
- **Primary Goal:** Allow Arknights: Endfield to run on Apple Silicon Macs through CrossOver Wine with ACE anti-cheat support and D3DMetal/DXMT graphics translation.

> ⚠️ **These patches for Crossover are provided as-is.** While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on windows, it is your choice to use this tool and you therefore take on the risks associated with that.

## Key Features

| Feature | Status |
|---------|--------|
| VMProtect/TenProtect "tpshell" protector bypass | ✅ Solved (Rosetta 2 signal fixes) |
| ACE Anti-Cheat (Anti-Cheat Expert) | ✅ Fully passes with dw-proton patches |
| DirectX 11 rendering via `-force-d3d11` | ✅ Working |
| D3DMetal / DXMT / DXVK graphics backends | ✅ Supported |
| GPTK4 / D3DMetal 4 upgrade (optional) | ✅ Available |
| Mod injection (EFMI/3DMigoto) | 📝 Research ongoing |
| Login screen rendering | ✅ Verified working |
| Gameplay past login | ✅ Verified on M4 Pro (120 FPS) |

## Hardware & System Requirements

### Minimum Requirements

- **Mac:** Apple Silicon (M-series); Intel not supported
- **macOS:** 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver:** **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Xcode CLT:** `xcode-select --install`
- **Homebrew:** [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`)
- **Disk space:** ~5 GB for the build tree
- **The game:** A licensed Arknights: Endfield

### Recommended for Optimal Performance

- **Mac:** M4 Pro / M3 Pro or better
- **Memory:** 24 GB unified memory (16 GB playable with limitations)
- **Graphics:** GPTK4/D3DMetal 4 recommended for 120 FPS performance

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling fans; sustained CPU translation generates intense heat (~90 °C), causing severe thermal throttling.

## Quick Start

### Using the Patcher.app

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. The patcher ships `Arknights.Endfield.app.zip` — the double-clickable launcher alias
3. Drop the alias next to the patched CrossOver app
4. Use it to install/update/play the game

### Manual Build and Installation

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver

# 4. Create the bottle

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle

# 5. Install the game via CrossOver GUI

# - Download Windows launcher from endfield.gryphline.com

# - Use CrossOver → Arknights Endfield → Install Application into Bottle

# 6. Run the game

open /Applications/CrossOver_Endfield_Patch.app   # Launch patched CrossOver

# Or double-click the generated Arknights Endfield.app

```text

Full requirements, manual deployment steps, and bottle/Gryphline setup: **[docs/installation.md](docs/installation.md)**.

## Technical Architecture

The project combines several compatibility layers:

1. **Two novel Rosetta 2 signal handling fixes** in `dlls/ntdll/unix/signal_x86_64.c`:
  - Skip multi-byte `0F 1F` NOP exception loops (VMProtect protector)
  - Deliver `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3` privileged instructions (ACE anti-cheat)

2. **dw-proton anti-cheat port** (17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, QPC timing loops)

3. **Surgical module swap** — only 3 Wine modules are swapped into CrossOver:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (17 backported NT kernel functions)

4. **Graphics translation pipeline**:
  - **Recommended:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`
  - **Optional:** GPTK4/D3DMetal 4 upgrade for enhanced performance
  - **Avoid:** NVIDIA DLSS under DXMT (causes black screen)

> See **[docs/technical.md](docs/technical.md)** for the full architectural deep dive.

## Graphics & Performance

### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |

> ⚠️ **Do NOT enable NVIDIA DLSS** in the in-game graphics settings — it causes a complete black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

> [!IMPORTANT]
> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

### Performance Tiers

| Mac Tier | Configuration | Expected FPS |
|----------|--------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ Not recommended | — |

> See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

## Installation & Setup

### Building the Patched Wine

```bash
./scripts/build-wine.sh all          # One-shot: deps -> fetch source -> apply patches -> configure -> build

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts-build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### Deploying into CrossOver

```bash
./scripts/swap-into-crossover.sh    # Scripted: swap modules, re-seal, create launcher app

# Or manually (auditable):

# Copy CrossOver, swap 3 patched modules, add rpath, re-sign

```bash

### Creating the Bottle & Installing Game

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle with D3DMetal + DLSS + MSync

# Then install via CrossOver GUI:

# Arknights Endfield → Install Application into Bottle

# Download Windows launcher from endfield.gryphline.com

```bash

### Running the Game

- **Double-click `Arknights Endfield.app`** — opens Gryphline launcher through direct wine path
- **Or start directly:** `./scripts/launch-endfield.sh` (handles wineserver cleanup, graphics args, debug logging)
- **Or invoke wine directly:**
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> See **[docs/installation.md](docs/installation.md)** for full requirements, manual deployment, and debug logging.

## Troubleshooting

### Common Failures

| Issue | Fix |
|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle |
| **ACE "driver error 13"** | Verify swap paths and that you launched the *patched* app |
| **Launcher opens then immediately closes** | Use the direct `wine --cx-app` path (generated `Arknights Endfield.app`), not the CrossOver GUI's Start button |
| **Game stopped launching after late-2026 update** | Capture failure log with `scripts/01-capture-failure.sh` and open issue #43 |
| **White/blank screen after game update** | Re-select DirectX 11 mode (launcher dropdown or `-force-d3d11`) |
| **Vulkan mode black screen after FPS/V-Sync change** | Force-quit leftover Wine processes; re-apply bottle with MSync disabled |
| **Bushes/grass render odd in Vulkan** | Delete `vulkan_pso_cache.bin` and let game rebuild |
| **High Resolution Mode white screen** | Leave High Resolution Mode off |
| **Black screen on later launches** | Delete game registry data (`HKCU\\Software\\Gryphline\\Endfield`) and log in again |
| **Two copies of game running** | Quit both instances and start one |
| **Freeze with sound still playing (16 GB Mac)** | Force-quit, free memory, relaunch; watch swap past ~6 GB |

> See **[docs/troubleshooting.md](docs/troubleshooting.md)** for comprehensive troubleshooting guide.

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license) — MIT cannot relicense them
- **Patches (`stage2-dwproton/`):** Originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game

> See **[patches/README.md](patches/README.md)** for full licensing details.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem

## Contributing / Upstreaming

- The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 450

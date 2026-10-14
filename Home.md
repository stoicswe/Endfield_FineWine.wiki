# Endfield_FineWine — Home Page

## Overview

**Endfield_FineWine** is a set of patches to **CrossOver's** (LGPL) Wine, along with accompanying scripts and documentation, designed to bring *Arknights: Endfield* to a near-native macOS gaming experience on Apple Silicon. This project provides the necessary compatibility edits to allow the game's anti-cheat services to operate seamlessly within the Crossover runtime on macOS.

This repository does **not** modify the game itself, nor does it contain any redistribution of CrossOver, Wine, Apple's Game Porting Toolkit, or the game binaries. You must bring your own licensed copies of each component before proceeding.

---

## Key Features

- ✅ **CrossOver-compatible** patching for macOS (Apple Silicon M-series only)
- ✅ **DXMT + D3DMetal** optimization for native Metal rendering
- ✅ **ACE Anti-Cheat integration** via dw-proton port
- ✅ **Performance tuning** targeting 120+ FPS on modern Macs
- ✅ **GPTK4 support** (optional) for enhanced Metal acceleration
- ⚠️ **No game logic modification** — purely compatibility-focused

---

## Badges

| Status | Link |
|--------|------|
| Build | [![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) |
| Nightly | [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) |
| Wiki Update | [![Update Wiki](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) |

---

## Quick Start

### Using the Patcher App (Recommended)

The easiest way to get started is by using the pre-built patcher application. The latest version is published on GitHub releases.

**⚠️ Important:** This patcher modifies CrossOver. Ensure you have a valid license before installation.

1. Download the latest **Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open the app and follow the guided installation steps.
3. Once installed, launch **CrossOver_Endfield_Patch.app** (not the stock CrossOver).

### Manual Build & Installation

For advanced users who want full control over the build process:

#### Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | Sequoia (15) or newer — tested on 27.0 / 26.5 |
| **Apple Silicon** | M1/M2/M3 series — Intel Macs are **not supported** |
| **Rosetta 2** | Required for x86_64 binaries — install via `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Version **26.3** (licensed) from [CodeWeavers](https://www.codeweavers.com/crossover) |
| **Xcode CLI / Homebrew** | `xcode-select --install` and `brew install` |
| **Disk space** | ~5 GB for the build tree |

#### Steps

```bash

# 1. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Build the patched Wine binary

./scripts/build-wine.sh all

# 3. Deploy the patched Wine into a custom CrossOver package

./scripts/swap-into-crossover.sh

# 4. Create a bootable bottle for distribution

./scripts/create-bottle.sh

# 5. Launch the game

open /Applications/CrossOver_Endfield_Patch.app
```html

> **Note:** The bottle script creates a Win11 64-bit bottle optimized for D3DMetal + DLSS. For macOS-only play, skip this step and run the patched app directly.

---

## Hardware Specifications & Performance

Tested on an **Apple M4 Pro** (MacBook Pro 12-core, 24 GB RAM), running **macOS 27.0** with **CrossOver 26.3** — achieving **120 FPS on Max settings** using **DXMT + `-force-d3d11`**. Memory usage is approximately **8–12 GB**.

### Performance Notes

- **Thermals:** The MacBook Air is **off-limits** due to lack of active cooling. Expect temperatures around 90°C; performance is CPU + RAM bound, not GPU-bound.
- **Graphics Backend:** The primary recommendation is **DXMT** with `-force-d3d11`. GPTK4/D3DMetal is optional and should be disabled when using the DXMT backend to avoid conflicts (DXMT has its own D3D11→Metal implementation).
- **Upscaling:** **Do NOT enable NVIDIA DLSS** — it causes a black screen under DXMT. Use **TAAU** first, or AMD FSR3 for upscaling.

For detailed benchmarks, per-chip FPS targets, and thermal behavior, see [docs/performance.md](docs/performance.md).

---

## Installation Guide

### Full Setup (Manual)

1. **Clone the repository**
   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```bash

2. **Build the patched Wine**
   ```bash
   ./scripts/build-wine.sh all
```bash
   This compiles the Wine patches, fetches dependencies, applies patches, configures the build, and produces the patched Wine binary.

3. **Deploy into Custom CrossOver Package**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
   This installs the patched Wine into `/Applications/CrossOver_Endfield_Patch.app`.

4. **Create a Bootable Bottle (Optional)**
   ```bash
   ./scripts/create-bottle.sh
```bash
   Creates a Win11 64-bit bottle optimized for D3DMetal + DLSS. Install the Gryphline launcher inside via CrossOver's GUI.

5. **Launch the Game**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

> **Full documentation** is available at [docs/installation.md](docs/installation.md).

### Bottle & Game Installation

The bottle script generates a portable executable that includes the patched Wine and MoltenVK (Apache-2.0). To run:

1. Mount the evaluation environment DMG first (contains GPTK4/D3DMetal).
2. Run the bottle script to create the `.app` bundle.
3. Double-click the resulting file to launch the game.

See [docs/installation.md](docs/installation.md) for complete instructions.

---

## User Guide

### Graphics & Performance

- **Primary backend:** DXMT with `-force-d3d11` flag for optimal Apple Silicon performance.
- **Alternative:** Enable GPTK4/D3DMetal in the launcher (dropdown → "Launch with DirectX 11") for additional Metal acceleration.
- **Upscaling:** Avoid NVIDIA DLSS entirely. Prefer TAAU or AMD FSR3.
- **Performance target:** 120+ FPS on Max settings on modern M-series Macs (tested on M4 Pro).

### Troubleshooting

Common issues and solutions:

| Issue | Cause | Solution |
|-------|-------|----------|
| Black screen after launch | Incorrect graphics backend | Ensure `CX_GRAPHICS_BACKEND=dxmt` is selected in the launcher |
| High temperature throttling | Sustained load on M-series | Reduce in-game resolution or close background apps |
| Anticheat detection | Missing ACE patches | Verify you're using the latest Patcher.app from releases |
| Bottle won't launch | GPTK4 conflict with DXMT | Disable GPTK4 when using DXMT backend |

For detailed troubleshooting, see [docs/troubleshooting.md](docs/troubleshooting.md).

---

## How It Works

### Architectural Deep Dive

The project implements several novel techniques to bridge the gap between CrossOver/Wine and macOS:

- **Two Rosetta 2 CPU bug fixes:**
  - Skipping multi-byte `0F 1F` NOP exception loops (Bug 45083)
  - Fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`
  
- **dw-proton ACE Anti-Cheat Port:** Includes 17 `ntoskrnl.exe` kernel backports, KiUser*Dispatcher int3 spoofer, and high-resolution QPC timing loops.

- **Module Swap & Dynamic Linking:** Only three Wine modules are swapped to minimize overhead while enabling ACE integration.

- **Graphics Translation Mechanics:** DXMT (`-force-d3d11`) operates as its own D3D11→Metal path. GPTK4/D3DMetal changes do not affect DXMT rendering.

For the full technical breakdown, see [docs/technical.md](docs/technical.md).

---

## License

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | **MIT** |
| Patches (`patches/`) | **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them |
| Stage2-dwproton/ patches | Originates from **dw-proton (Dawn Winery)**, retains upstream authors' rights |
| Binaries (FineWine Patcher.app) | Bundles LGPL-2.1-or-later Wine modules + Apache-2.0 MoltenVK |

You are free to use, modify, and distribute the scripts and documentation under the MIT license. The patched Wine modules are distributed under LGPL-2.1-or-later. The underlying CrossOver, Wine, Apple GPTK, and Arknights: Endfield are separate projects with their own licensing terms.

---

## Credits

- **dw-proton / Dawn Winery** — the Linux ACE/Endfield patches that serve as the foundation
- **CodeWeavers CrossOver** and the **Wine** project — the core platform
- **Apple Game Porting Toolkit** — D3DMetal implementation
- **Khronos Group MoltenVK** — Vulkan-on-Metal layer (Apache-2.0), bundled in the patcher app
- **WineHQ Bug 45083** — prior art that informed the Rosetta signal-handling fixes

---

## Contributing

Contributions to build scripts, packaging improvements, or broader testing are welcome. Please refer to [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- Report Rosetta signal-handling bugs to **CodeWeavers** (Bug 45083 is the reference)
- Submit pull requests for improved deployment workflows, cross-platform support, or new optimization passes

---

## Project Roadmap

| Milestone | Status | Notes |
|-----------|--------|-------|
| Executive Summary | Completed | Initial release of the patcher |
| Protector Fault Resolution | In Progress | Addressing ACE anti-cheat integration gaps |
| Linux vs. macOS Comparison | Planned | Benchmarking across architectures |
| Stage 1 Protector Fault | Ongoing | Finalizing dxmt-specific optimizations |
| Risk Assessment | Ongoing | Thermal management, security considerations |

---

## References

- [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- [Arknights: Endfield Official Site](https://arknights.com/en/endfield/)
- [CrossOver Documentation](https://www.codeweavers.com/crossover/docs/)
- [WineHQ Bug 45083](https://bugs.winehq.org/bug/45083)
- [dw-proton / Dawn Winery](https://dawn.wine/)

---

*Last updated: 2026-09-28*

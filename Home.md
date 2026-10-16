# Endfield_FineWine — Home Page

## Overview

**Endfield_FineWine** is a custom-patched **CrossOver** Wine build designed to run **Arknights: Endfield** natively on Apple Silicon Macs. This project provides the necessary compatibility edits to bridge the gap between the game's VMProtect/TenProtect armored runtime and macOS, enabling a near-native gaming experience.

This repository contains **patches** to CrossOver's Wine engine, along with **scripts** and **documentation** for building, installing, and deploying the patched application. It does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself—you must bring your own licensed copies of these components.

> ⚠️ **Disclaimer**: These patches are provided **as-is**. They adjust the crossover environment to allow Endfield's anti-cheat services to run uninterrupted, but they do **not** bypass any anti-cheat systems. Use at your own risk.

---

## Project Information

| Property | Value |
|----------|-------|
| **Name** | `Endfield_FineWine` |
| **Description** | Custom-patched CrossOver Wine build for running **Arknights: Endfield** on Apple Silicon Macs. Provides compatibility edits for VMProtect/TenProtect armor, ACE anti-cheat integration, and optimized D3D11→Metal rendering via DXMT. |
| **Release Badge** | [Build Status](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) • [Nightly Status](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) • [Wiki Update Status](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) |

[![Build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![Nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Wiki Update](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## Quick Start

### Using the Patcher App (Recommended)

The easiest way to get started is by using the pre-built **patcher** from the releases page. This delivers a ready-to-use patched version of CrossOver with the Endfield-specific modifications.

1. **Clone the repository** and download the latest release patcher:
   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
   ./scripts/swap-into-crossover.sh
```bash
   This will:
  - Deploy the patched Wine into `/Applications/CrossOver_Endfield_Patch.app`
  - Create a double-clickable `Arknights Endfield.app` launcher

2. **Open the patched application**:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash
   The launcher opens directly into the wine path (avoiding the Chromium QtWebEngine crash seen in the stock CrossOver installer).

3. **Launch the game** using either method below.

### Manual Build & Installation

For those who prefer a local build (or want to understand the process):

#### Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | Sequoia (15) or newer |
| **Apple Silicon** | M1/M2/M3 series (Intel Macs not supported) |
| **Rosetta 2** | Must be enabled (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver 26.3** | Licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLI / Homebrew** | `xcode-select --install` and `brew install` |
| **Disk space** | ~5 GB for the build tree |

#### Build Steps

```bash

# 1. Clone and enter the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine (dependencies → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 3. Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 5. Install the Gryphline launcher into the bottle via CrossOver's GUI

# Then run the bottleneck to play.

# 6. Launch the game

open /Applications/CrossOver_Endfield_Patch.app
```text

For complete details on installation, bottle creation, and launch options, see [`docs/installation.md`](docs/installation.md).

---

## Hardware Specifications & Real-World Performance

Tested on an **Apple M4 Pro** (MacBook Pro 12-core, 24 GB RAM), macOS 27.0, CrossOver 26.3 — achieving **~120 FPS on Max settings** using DXMT with `-force-d3d11`. Memory usage is approximately **8–12 GB**.

> ⚠️ **Note**: An Apple **MacBook Air** is **off-limits** due to lack of active cooling. Under sustained load, temperatures can reach ~90°C, making performance CPU/RAM-bound rather than GPU-bound.

### Graphics & Rendering Notes

- **DXMT** is used as the primary graphics backend (`CX_GRAPHICS_BACKEND=dxmt`).
- **GPTK4** is optional and only affects the separate D3DMetal path—it does **not** replace DXMT's native D3D11→Metal implementation.
- **Do NOT enable NVIDIA DLSS** in graphics settings — it causes a black screen under DXMT. Use **TAAU** (or AMD FSR3) instead for upscaling.

Full per-chip FPS breakdown, thermal behavior, swap pressure analysis, and optimization tips are documented in [`docs/performance.md`](docs/performance.md).

---

## Technical Architecture

This project implements several sophisticated techniques to make Arknights: Endfield run smoothly on Apple Silicon:

### Key Components

| Component | Purpose |
|-----------|---------|
| **Two Rosetta 2 Signal Handles** | Fixes multi-byte `0F 1F` NOP exception loops and corrects privileged `mov cr3` opcode classification in `signal_x86_64.c` — both critical for stable execution on Apple Silicon. |
| **dw-proton Anti-Cheat Port** | Integrates ACE (Anti-Cheat Engine) by adding 17 `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. The `ace-core/` package adds 7 new kernel imports that satisfy ACE-CORE's entry-check requirements. |
| **Module Swap & Dynamic Linking** | Only three Wine modules are swapped. The `@loader_path/../../../lib64` rpath is injected so D3DMetal can locate its resources correctly. |
| **Graphics Translation** | DXMT (`-force-d3d11`) operates as its own D3D11→Metal translator. Changes to GPTK4/D3DMetal do **not** affect DXMT rendering paths. |

For a deeper dive into the architecture, see [`docs/technical.md`](docs/technical.md).

---

## License

- **Documentation** (`scripts/`, `docs/`, `README`): **MIT License**
- **Patches** (`patches/`): **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project.
- **Source code** (scripts, documentation, README): MIT
- **Bundled assets** (FineWine Patcher.app, MoltenVK): Apache-2.0

The patched Wine modules are LGPL-licensed and distributed within the final patcher application. CrossOver, Wine, Apple's Game Porting Toolkit, and the game itself are **not** included in this repository.

---

## Getting Started

### Requirements Checklist

- [ ] macOS Sequoia (15) or newer
- [ ] Apple Silicon (M-series) — Intel Macs are not supported
- [ ] Rosetta 2 enabled
- [ ] CrossOver 26.3 (licensed)
- [ ] Xcode Command Line Tools installed
- [ ] Homebrew (for dependencies)
- [ ] Sufficient disk space (~5 GB)

### Installation Steps

1. **Download the patcher** from the releases page: [https://github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Swap the patched Wine** into your CrossOver installation:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. **Create the launcher** (`Arknights Endfield.app`) and open it.
4. **Launch the game** via the launcher or directly with `scripts/launch-endfield.sh`.

For detailed instructions, refer to [`docs/installation.md`](docs/installation.md).

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Chromium QtWebEngine crash** | Use the dedicated `Arknights Endfield.app` launcher (created by the patcher) instead of the stock CrossOver installer. |
| **Black screen after launch** | Ensure `CX_GRAPHICS_BACKEND=dxmt` is selected in the launcher dropdown (next to "Start"). Do **not** use NVIDIA DLSS — use TAAU or FSR3. |
| **Game freezes or stutters** | Keep the system cool. On MacBook Air, expect higher thermal throttling. Consider using a laptop stand or external cooling. |
| **Missing D3DMetal libraries** | Verify the DXMT backend is enabled. If using GPTK4, ensure it's configured correctly for the DXMT path. |

See [`docs/troubleshooting.md`](docs/troubleshooting.md) for additional troubleshooting guides and known issues.

---

## Development & Contributions

This project is actively maintained. Interested contributors can:

- Report **Rosetta signal-handling bugs** (Bug #45083) to CodeWeavers for potential upstream fixes.
- Improve **build/deploy scripts** in `scripts/`.
- Enhance **packaging** (e.g., creating better CXPatcher-style overlays).
- Test on additional chip architectures and macOS versions.

For contribution guidelines, see [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## Project History

- **Executive Summary**: First working CrossOver + Endfield combination, based on dw-proton's ACE/Endfield patches.
- **Milestone 1**: Core protector integration (ACE anti-cheat) — added 17 kernel backports and QPC timing loops.
- **Linux vs. macOS Comparison**: Detailed analysis of differences in VMProtect handling between platforms.
- **Stage 1 Protector Fault**: Resolution of early-stage compatibility issues with dm-trampoline and memory mapping.
- **Risks & Roadmap**: Ongoing monitoring of anti-cheat detection vectors and performance optimization targets.

---

## References

- [Source References](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/source.md)
- [dw-proton / Dawn Winery](https://dawn.wine/)
- [CodeWeavers CrossOver](https://www.codeweavers.com/crossover)
- [Wine](https://www.winehq.org/)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)

---

*Last updated: 2026-09-28*

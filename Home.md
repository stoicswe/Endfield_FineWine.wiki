# Endfield_FineWine — Arknights: Endfield on Apple Silicon

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience, including patches for the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Bottle and Game Install](#bottle-and-game-install)
  - [Running the Game](#running-the-game)
- [User Guide](#user-guide)
  - [Graphics and Performance](#graphics-and-performance)
  - [GPTK4 Upgrade](#gptk4-upgrade)
  - [Performance on 16GB Macs](#performance-on-16gb-macs)
- [How It Works](#how-it-works)
  - [The Working Solution](#the-working-solution)
  - [Rosetta Signal Fixes](#rosetta-signal-fixes)
  - [DWProton ACE Patches](#dwproton-ace-patches)
  - [Patch and Script Reference](#patch-and-script-reference)
- [Engineering Reference](#engineering-reference)
  - [CrossOver Wine Architecture](#crossover-wine-architecture)
  - [Building CrossOver Wine](#building-crossover-wine)
  - [Swapping into CrossOver](#swapping-into-crossover)
  - [Graphics Backends](#graphics-backends)
  - [Spoofing and Detection](#spoofing-and-detection)
- [Troubleshooting](#troubleshooting)
  - [Known Issues](#known-issues)
- [Development](#development)
  - [Contributing](#contributing)
  - [Development Setup](#development-setup)
  - [CI/CD Pipeline](#ci-cd-pipeline)
  - [Automated Deployment](#automated-deployment)
- [Project History](#project-history)
  - [Executive Summary](#executive-summary)
  - [Milestone 1 Results](#milestone-1-results)
  - [Linux vs macOS Comparison](#linux-vs-macos-comparison)
  - [Stage1 Protector Fault](#stage1-protector-fault)
  - [Risks and Roadmap](#risks-and-roadmap)
- [References](#references)
  - [Source References](#source-references)

---

## Overview

Endfield_FineWine is a set of patches to CrossOver's Wine, along with scripts and documentation, to enable running Arknights: Endfield on Apple Silicon Macs. The project does **not** bypass anticheat but adjusts the CrossOver environment to allow Endfield's anticheat services to run uninterrupted. It also optimizes the translated calls from DX11/Vulkan to Apple's D3DMetal.

### Key Features

- **Custom-Patched Wine**: Compatibility edits for Arknights: Endfield.
- **Anti-Cheat Support**: Adjustments for ACE anti-cheat to run on macOS.
- **Graphics Optimization**: Direct DirectX 11 → Metal pipeline.
- **Open Source**: Contributions and improvements are welcome.

---

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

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

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# (the plain Start button uses the game's default Vulkan renderer:

# experimental, see docs/graphics-performance.md)

```text

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Requirements

- **Hardware**: Apple Silicon Mac (M-series). Intel Macs are not supported.
- **Operating System**: macOS 15 (Sequoia) or newer.
- **Software**: CrossOver 26.3 (licensed), Rosetta 2, Xcode Command Line Tools, Homebrew.
- **Disk Space**: At least 5 GB for the build tree.
- **Time**: Building Wine can take 10 minutes to 2.5 hours depending on the number of cores.

---

## Getting Started

### Installation

- [Requirements](#requirements)
- [Manual Build and Installation](#manual-build-and-installation)

### Bottle and Game Install

- [Creating the Bottle](docs/bottle_and_game_install.md)

### Running the Game

- [Launch Options](docs/running_the_game.md)

---

## User Guide

### Graphics and Performance

- [Performance Breakdown](docs/graphics_and_performance.md)

### GPTK4 Upgrade

- [Upgrading to GPTK4](docs/gptk4_upgrade.md)

### Performance on 16GB Macs

- [Optimizations for 16GB Macs](docs/performance_on_16gb_macs.md)

---

## How It Works

### The Working Solution

- [Overview of the Solution](docs/the_working_solution.md)

### Rosetta Signal Fixes

- [Two Novel Rosetta 2 CPU Bug Fixes](docs/rosetta_signal_fixes.md)

### DWProton ACE Patches

- [dw-proton anti-cheat port](docs/dwproton_ace_patches.md)

### Patch and Script Reference

- [Patches and Scripts Documentation](docs/patch_and_script_reference.md)

---

## Engineering Reference

### CrossOver Wine Architecture

- [Architecture Overview](docs/crossover_wine_architecture.md)

### Building CrossOver Wine

- [Build Process](docs/building_crossover_wine.md)

### Swapping into CrossOver

- [Module Swapping](docs/swapping_into_crossover.md)

### Graphics Backends

- [DirectX 11 to Metal Pipeline](docs/graphics_backends.md)

### Spoofing and Detection

- [Anti-Cheat Spoofing](docs/spoofing_and_detection.md)

---

## Troubleshooting

### Known Issues

- [List of Known Issues](docs/known_issues.md)

---

## Development

### Contributing

- [How to Contribute](CONTRIBUTING.md)

### Development Setup

- [Setting Up the Development Environment](docs/development_setup.md)

### CI/CD Pipeline

- [Continuous Integration and Deployment](docs/ci_cd_pipeline.md)

### Automated Deployment

- [Automated Build and Deployment](docs/automated_deployment.md)

---

## Project History

### Executive Summary

- [Project Summary](docs/executive_summary.md)

### Milestone 1 Results

- [Results from Milestone 1](docs/milestone_1_results.md)

### Linux vs macOS Comparison

- [Comparison with Linux](docs/linux_vs_macos_comparison.md)

### Stage1 Protector Fault

- [Stage1 Protector Fault Analysis](docs/stage1_protector_fault.md)

### Risks and Roadmap

- [Risks and Future Plans](docs/risks_and_roadmap.md)

---

## References

### Source References

- [Source Code and References](docs/source_references.md)

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK and the game from their own sources, under their own licenses.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

## Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

For any questions or support, please visit the [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) or the [Discord Community](https://discord.gg/invite/endfieldfinewine) (if available).

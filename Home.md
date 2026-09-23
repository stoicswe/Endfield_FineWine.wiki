# Endfield_FineWine

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Welcome to the **Endfield_FineWine** project wiki!

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring Endfield to a near-native macOS gaming experience.

By leveraging patches from the `DW-Proton` project, we have resolved the game's VMProtect/TenProtect armor, allowed the **ACE anti-cheat** to run uninterupted, and optimized the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** Own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write-up of how it was found.

---

## 🗺️ Table of Contents

Navigate through the wiki using the sections below:

### Home

- [Overview](overview)
- [Quick Start](quick_start)

### Getting Started

- [Requirements](requirements)
- [Installation](installation)
- [Bottle and Game Install](bottle_and_game_install)
- [Running the Game](running_the_game)

### User Guide

- [Graphics and Performance](graphics_and_performance)
- [GPTK4 Upgrade](gptk4_upgrade)
- [Performance on 16GB Macs](performance_on_16gb_macs)

### How It Works

- [The Working Solution](the_working_solution)
- [Rosetta Signal Fixes](rosetta_signal_fixes)
- [DWProton ACE Patches](dwproton_ace_patches)
- [Patch and Script Reference](patch_and_script_reference)

### Engineering Reference

- [CrossOver Wine Architecture](crossover_wine_architecture)
- [Building CrossOver Wine](building_crossover_wine)
- [Swapping into CrossOver](swapping_into_crossover)
- [Graphics Backends](graphics_backends)
- [Spoofing and Detection](spoofing_and_detection)

### Troubleshooting

- [Troubleshooting](troubleshooting)
- [Known Issues](known_issues)

### Development

- [Contributing](contributing)
- [Development Setup](development_setup)
- [CI/CD Pipeline](ci_cd_pipeline)
- [Automated Deployment](automated_deployment)

### Project History

- [Executive Summary](executive_summary)
- [Milestone 1 Results](milestone_1_results)
- [Linux vs macOS Comparison](linux_vs_macos_comparison)
- [Stage1 Protector Fault](stage1_protector_fault)
- [Risks and Roadmap](risks_and_roadmap)

### References

- [Source References](source_references)

---

## ✨ Key Features

- **First Known Working Setup:** The first successful method to run Arknights: Endfield on Apple Silicon Macs.
- **Anti-Cheat & VMProtect Compatibility:** Successfully patches the game's VMProtect/TenProtect armor and ACE anti-cheat to function properly on macOS.
- **D3DMetal Optimization:** Translates and optimizes DX11/Vulkan rendering calls to Apple's D3DMetal for improved performance.
- **No DRM Circumvention:** Focuses purely on compatibility and environment adjustments without modifying game logic or bypassing anti-cheat protections.

---

## 🚀 Quick Start

You can get started with Endfield_FineWine using one of the two methods below:

### Method 1: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Method 2: Manual Build and Installation

#### Dependencies

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~20–60 min |

#### Build Commands

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# (the plain Start button uses the game's default Vulkan renderer, which

# white-screens under CrossOver 26.2)

```text

For full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options, see the detailed [Installation Guide](docs/installation.md).

---

## 📜 License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** These are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo **does not distribute** Wine, CrossOver, Apple's GPTK, MoltenVK, or the game. Get each from its source, under its own license.

---

## 🙏 Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

---

## 💬 Support & Contact

- **Bug Reports & Issues:** Please use the [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) page.
- **Upstreaming Fixes:** The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference).
- **Contributing:** PRs to improve the build/deploy scripts, packaging, and testing are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

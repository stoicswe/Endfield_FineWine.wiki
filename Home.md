# Endfield_FineWine

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

> **Endfield_FineWine** – Run *Arknights: Endfield* on Apple Silicon macOS with a custom‑patched CrossOver Wine build.  
> This project supplies the patches, scripts, and documentation needed to bring the game’s anti‑cheat and rendering stack to work on macOS **without** bypassing any protection.  

---

## ⚠️ Disclaimer

These patches for CrossOver are provided **as‑is**. While they allow the Endfield anti‑cheat to operate on macOS as it does on Windows, using this tool is entirely at your own risk. Running the game in an unsupported configuration may violate its Terms of Service.  

---

## Table of Contents

- [Overview](#overview)  
- [Quick Start](#quick-start)  
- [Getting Started](#getting-started)  
- [User Guide](#user-guide)  
- [How It Works](#how-it-works)  
- [Engineering Reference](#engineering-reference)  
- [Troubleshooting](#troubleshooting)  
- [Development](#development)  
- [Project History](#project-history)  
- [References](#references)  

---

## Overview

Endfield_FineWine is a **compatibility layer** that patches CrossOver’s Wine implementation so that *Arknights: Endfield* can run on Apple Silicon Macs.  

**Key Features**  

- ✅ Patched Wine modules that enable the Endfield ACE anti‑cheat under Rosetta 2.  
- ✅ Optional integration with Apple’s Game Porting Toolkit 4 (GPTK4) for DXMT‑based rendering.  
- ✅ Scripts to build, patch, and deploy a dedicated CrossOver bundle (`CrossOver_Endfield_Patch.app`).  
- ✅ Detailed performance tuning guide (target 120 FPS on M4 Pro, RAM ≈ 8‑12 GB).  
- ✅ Full documentation covering installation, troubleshooting, and engineering deep‑dives.  
- ✅ MIT‑licensed scripts & docs; Wine patches remain LGPL‑2.1‑or‑later.  

---

## Quick Start

### Using the Patcher.app (recommended)

1. Download the latest release from the **[Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)**.  
2. Open `FineWine Patcher.app`.  
3. (Optional) Mount the GPTK4 DMG *“Evaluation environment for Windows games …”* so the patcher can install D3DMetal.  
4. The patcher builds a patched Wine, creates a dedicated CrossOver bottle, and launches the game.  

### Manual Build & Installation

```bash

# 1️⃣ Clone the repo

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2️⃣ Build the patched Wine

./scripts/build-wine.sh all          # deps → fetch → patch → configure → build

# 3️⃣ Deploy into a custom CrossOver bundle

./scripts/swap-into-crossover.sh     # → /Applications/CrossOver_Endfield_Patch.app

# 4️⃣ Create the game bottle (Win11 64‑bit, D3DMetal backend)

./scripts/create-bottle.sh

# 5️⃣ Run the game

open /Applications/CrossOver_Endfield_Patch.app

# • In the launcher set the bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# • Launch with “DirectX 11” or add `-force-d3d11`

# • **Do NOT** enable NVIDIA DLSS – use TAAU or AMD FSR3 instead.

```text

Full requirements, bottle/Gryphline setup, and launch options are detailed in **[docs/installation.md](docs/installation.md)**.  

---

## Getting Started

- **[Requirements](requirements)** – Hardware, macOS, CrossOver, and dependency checklist.  
- **[Installation](installation)** – Step‑by‑step guide for both the Patcher.app and manual routes.  
- **[Bottle & Game Install](bottle_and_game_install)** – Creating the Wine bottle, installing the Gryphline launcher, and configuring GPTK4.  
- **[Running the Game](running_the_game)** – Launch options, graphics settings, and performance tips.  

---

## User Guide

- **[Graphics and Performance](graphics_and_performance)** – DXMT vs. D3DMetal, upscaling choices, FPS targets.  
- **[GPTK4 Upgrade](gptk4_upgrade)** – Why GPTK4 is highly recommended and how to install it.  
- **[Performance on 16 GB Macs](performance_on_16gb_macs)** – Optimisations for memory‑constrained systems.  

---

## How It Works

- **[The Working Solution](the_working_solution)** – High‑level view of the patched Wine pipeline.  
- **[Rosetta Signal Fixes](rosetta_signal_fixes)** – Two novel fixes for multi‑byte NOP loops and privileged `mov cr3` handling.  
- **[dw‑proton ACE Patches](dwproton_ace_patches)** – Kernel backports, int3 spoofer, QPC timing loops that enable the anti‑cheat.  
- **[Patch and Script Reference](patch_and_script_reference)** – Inventory of all patches, scripts, and their purposes.  

---

## Engineering Reference

- **[CrossOver Wine Architecture](crossover_wine_architecture)** – How CrossOver’s Wine differs from vanilla Wine.  
- **[Building CrossOver Wine](building_crossover_wine)** – Detailed build environment and flags.  
- **[Swapping into CrossOver](swapping_into_crossover)** – Mechanics of the module swap and rpath injection.  
- **[Graphics Backends](graphics_backends)** – DXMT, D3DMetal, and MoltenVK integration.  
- **[Spoofing and Detection](spoofing_and_detection)** – How the patches keep the ACE anti‑cheat satisfied without triggering false positives.  

---

## Troubleshooting

- **[Troubleshooting](troubleshooting)** – Common issues (black screen, crashes, anti‑cheat errors) and fixes.  
- **[Known Issues](known_issues)** – List of outstanding limitations and work‑arounds.  

---

## Development

- **[Contributing](contributing)** – How to submit patches, report bugs, and improve documentation.  
- **[Development Setup](development_setup)** – Setting up a local build/test environment.  
- **[CI/CD Pipeline](ci_cd_pipeline)** – GitHub Actions workflows that build, test, and update the wiki.  
- **[Automated Deployment](automated_deployment)** – Release automation for the Patcher.app.  

---

## Project History

- **[Executive Summary](executive_summary)** – Origins of the project and major milestones.  
- **[Milestone 1 Results](milestone_1_results)** – First successful run on Apple Silicon.  
- **[Linux vs. macOS Comparison](linux_vs_macos_comparison)** – Performance and compatibility differences.  
- **[Stage 1 Protector Fault](stage1_protector_fault)** – Early roadblock with VMProtect/TenProtect and its solution.  
- **[Risks and Roadmap](risks_and_roadmap)** – Known risks, legal considerations, and future work.  

---

## References

- **[Source References](source_references)** – External links, bug reports, and academic material that informed the patches.  

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).  
- **Patches (`patches/`):** modifications to Wine → **LGPL‑2.1‑or‑later** (cannot be relicensed to MIT).  
- The built Patcher.app bundles patched Wine modules (LGPL‑2.1‑or‑later) and MoltenVK (Apache‑2.0); see [patcher-app/README.md](patcher-app/README.md) for source‑offer details.  

---

## Credits

- **[dw‑proton / Dawn Winery](https://dawn.wine/)** – Original ACE/Endfield patches for Linux.  
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** – Foundation of this work.  
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** – D3DMetal support.  
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** – Vulkan‑on‑Metal layer (Apache‑2.0).  
- **WineHQ Bug 45083** reporters – Prior art on the Rosetta VMProtect problem.  

---

## Contributing

We welcome improvements to the build/deploy scripts, packaging, testing on additional Apple Silicon chips/macOS versions, and documentation. Please see **[CONTRIBUTING.md](CONTRIBUTING.md)** for guidelines.  

---  

*Happy gaming on macOS!* 🍇🍷

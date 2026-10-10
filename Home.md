# Endfield_FineWine — Home

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> **⚠️ These patches for Crossover are provided as‑is.** While the patches do allow for the Endfield anti‑cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

---

## Overview

**Endfield_FineWine** brings **Arknights: Endfield** to Apple Silicon Macs by patching a custom‑built CrossOver Wine distribution.  
The project builds on the **dw‑Proton** anti‑cheat ports, adds two novel Rosetta‑2 CPU bug fixes, and optimizes graphics translation (DXMT/D3DMetal) to achieve **near‑native performance** (120 FPS on max settings) while keeping RAM usage low (~8‑12 GB).

> **What this is:** a set of **patches** to CrossOver’s (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Key Features

- ✅ **Apple Silicon Compatibility** – Works on M‑series Macs (M4 Pro tested); Intel not supported.  
- ✅ **ACE Anti‑Cheat Support** – Endfield’s anti‑cheat runs uninterrupted via dw‑Proton patches.  
- ✅ **GPTK4 Integration** – Highly recommended Apple Game Porting Toolkit v4 for stable, high‑FPS Metal rendering.  
- ✅ **Performance Optimizations** – 120 FPS on max settings with ~50 % less RAM than pure D3DMetal; DXMT + `-force-d3d11` recommended.  
- ✅ **Rosetta Bug Fixes** – Two novel signal‑handling fixes that resolve VMProtect/TenProtect crashes on macOS.  
- ✅ **Easy Deployment** – One‑click patcher or fully auditable manual build scripts.  
- ✅ **Open‑Source & Auditable** – All patches are LGPL‑2.1 (Wine) or MIT (scripts/docs); source offers available for bundled artifacts.  

---

## Quick Start

### Using the Patcher.app
1. Grab the **latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run it and follow the on‑screen instructions – it will install the patched Wine into a copy of CrossOver and create the “Arknights Endfield” bottle.  
3. **Optional:** Mount Apple’s *Evaluation environment for Windows games…* DMG to install GPTK4 (highly recommended).  

> **Tip:** Set the bottle backend to **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) and launch with **DirectX 11** (`-force-d3d11`).  
> **Do NOT enable NVIDIA DLSS** – it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

### Manual Build & Install
1. Clone & build the patched Wine (see `scripts/build-wine.sh`).  
2. Deploy into a CrossOver copy (`scripts/swap-into-crossover.sh`).  
3. Create the bottle (`scripts/create-bottle.sh`) and install the Gryphline launcher via CrossOver’s GUI.  
4. Open **/Applications/CrossOver_Endfield_Patch.app** (not the stock CrossOver) and launch the game.

> **Full manual guide:** [docs/installation.md](docs/installation.md)  
> **Performance details:** [docs/performance.md](docs/performance.md)  

---

## Hardware Specs & Real‑World Performance

- **Test Machine:** Apple **M4 Pro** (12‑core, 24 GB), macOS 27.0, CrossOver 26.3.  
- **Result:** **120 FPS** on max settings using **DXMT + `-force-d3d11`** with **GPTK4** installed.  
- **RAM Usage:** ~8‑12 GB (≈50 % reduction vs. pure D3DMetal).  
- **Thermal:** ~90 °C on MacBook Pro; **MacBook Air is OFF‑LIMITS** (no active cooling).  

> **Important:** GPTK4 is **highly recommended** – without it you’ll see stuttering, lower framerates, and shader‑translation bottlenecks.  

---

## Technical Architecture (Under the Hood)

Curious how it all fits together? Dive into the deep‑dive at **[docs/technical.md](docs/technical.md)**, covering:

- Two novel **Rosetta 2 CPU bug fixes** (signal handling & privileged opcode classification).  
- **dw‑Proton anti‑cheat port** (17 kernel backports, int3 spoofer, high‑resolution QPC loops).  
- **Surgical module swap & dynamic linking** (3 Wine modules swapped, rpath injection for Metal).  
- **Graphics translation mechanics** (DXMT → Metal pipeline delivering 120 FPS with low RAM).  

---

## License

| Component | License |
|-----------|---------|
| **Scripts & Documentation** (`scripts/`, `docs/`, README) | [MIT](LICENSE) |
| **Patches** (`patches/`) | **LGPL‑2.1‑or‑later** (Wine's license) |
| **dw‑proton stage2 patches** | Retain upstream authors' rights (origin from **dw‑proton / Dawn Winery**) |
| **Built artifacts** (e.g., `FineWine Patcher.app`) | Bundles patched Wine (LGPL‑2.1) + MoltenVK (Apache‑2.0) |

> This repo’s source does **not** include Wine, CrossOver, Apple’s GPTK, or the game. Obtain each component from its own source under its own license.

---

## Credits

- **[dw‑proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches that formed the basis of stage 2.  
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — foundation.  
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal runtime.  
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan‑on‑Metal layer (Apache‑2.0).  
- **WineHQ Bug 45083** reporters — prior art that framed the Rosetta VMProtect problem.  

---

## 📚 Table of Contents (Wiki Navigation)

Below is the full navigation structure of the wiki. Click any section to jump to its main page.

- **[Home](#)**  
  - [Overview](docs/overview.md)  
  - [Quick Start](docs/quick_start.md)

- **[Getting Started](docs/requirements.md)**  
  - [Requirements](docs/requirements.md)  
  - [Installation](docs/installation.md)  
  - [Bottle & Game Install](docs/bottle_and_game_install.md)  
  - [Running the Game](docs/running_the_game.md)

- **[User Guide](docs/graphics_and_performance.md)**  
  - [Graphics & Performance](docs/graphics_and_performance.md)  
  - [GPTK4 Upgrade](docs/gptk4_upgrade.md)  
  - [Performance on 16 GB Macs](docs/performance_on_16gb_macs.md)

- **[How It Works](docs/the_working_solution.md)**  
  - [The Working Solution](docs/the_working_solution.md)  
  - [Rosetta Signal Fixes](docs/rosetta_signal_fixes.md)  
  - [DW‑Proton ACE Patches](docs/dwproton_ace_patches.md)  
  - [Patch & Script Reference](docs/patch_and_script_reference.md)

- **[Engineering Reference](docs/crossover_wine_architecture.md)**  
  - [Crossover Wine Architecture](docs/crossover_wine_architecture.md)  
  - [Building Crossover Wine](docs/building_crossover_wine.md)  
  - [Swapping Into Crossover](docs/swapping_into_crossover.md)  
  - [Graphics Backends](docs/graphics_backends.md)  
  - [Spoofing & Detection](docs/spoofing_and_detection.md)

- **[Troubleshooting](docs/troubleshooting.md)**  
  - [Troubleshooting](docs/troubleshooting.md)  
  - [Known Issues](docs/known_issues.md)

- **[Development](docs/contributing.md)**  
  - [Contributing](docs/contributing.md)  
  - [Development Setup](docs/development_setup.md)  
  - [CI/CD Pipeline](docs/ci_cd_pipeline.md)  
  - [Automated Deployment](docs/automated_deployment.md)

- **[Project History](docs/executive_summary.md)**  
  - [Executive Summary](docs/executive_summary.md)  
  - [Milestone 1 Results](docs/milestone_1_results.md)  
  - [Linux vs macOS Comparison](docs/linux_vs_macos_comparison.md)  
  - [Stage 1 Protector Fault](docs/stage1_protector_fault.md)  
  - [Risks & Roadmap](docs/risks_and_roadmap.md)

- **[References](docs/source_references.md)**  
  - [Source References](docs/source_references.md)

---

## Get Support & Contribute

- **Issues & Questions:** Open an issue in this repository.  
- **Contributing Guidelines:** See [CONTRIBUTING.md](CONTRIBUTING.md) for ways to improve scripts, packaging, testing, and upstream reporting.  
- **Testing on New Chips/macOS Versions:** PRs are welcome – the two Rosetta fixes are general CrossOver‑on‑Apple‑Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083).

---

*Welcome to the community!* 🎮  
If you have any questions, suggestions, or simply want to share your performance numbers, feel free to reach out. Happy gaming on Apple Silicon!
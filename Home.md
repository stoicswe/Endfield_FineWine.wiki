# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

---  

## Overview

**Endfield_FineWine** provides a **custom‑patched CrossOver Wine** build that enables **Arknights: Endfield** to run on Apple Silicon macOS with a near‑native experience.  

- **Patches** are applied to CrossOver’s (LGPL) Wine to allow the game’s **VMProtect/TenProtect armor**, **ACE anti‑cheat**, and **DX11/Vulkan → D3DMetal** translation to work correctly.  
- **We do NOT bypass anti‑cheat**; we only adjust the compatibility environment so the official anti‑cheat services can run uninterrupted.  
- The repository contains **patches, scripts, and documentation** only – you must supply your own licensed copies of CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), and the game.  

> **Scope & ethics** – This is pure compatibility work (the same category as Valve’s Proton on Linux). No game logic is altered, no DRM is circumvented, and no in‑game advantage is granted. Running the game in an unsupported configuration may violate its Terms of Service; the risk is yours (see [LICENSE](LICENSE)). The project is **not** affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.  

---  

## Quick Start

### 1️⃣ Using the Patcher.app (easiest)

Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and run **Patcher.app**. It will fetch, patch, and package a ready‑to‑use CrossOver bundle.

### 2️⃣ Manual Build & Installation

#### 📋 Dependencies

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required – run `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (licensed) – obtain from <https://www.codeweavers.com/crossover>. |
| **Xcode CLT / Homebrew** | `xcode-select --install` • <https://brew.sh> |
| **Disk / time** | ~5 GB build tree; ~10 min on a 10‑core M4, 1.5–2.5 h on a 3‑vCPU CI runner (cold start). |

#### 📂 Clone & Build Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1️⃣ Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 2️⃣ Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3️⃣ Create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 4️⃣ Launch the game – **do NOT** use the stock CrossOver app

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher, select “Launch with DirectX 11” from the dropdown next to Start.

```sql

Full requirements, auditable manual steps, bottle/Gryphline setup, and launch options are documented in **[docs/installation.md](docs/installation.md)**.

---  

## Hardware Specs & Real‑World Performance

- **Tested on:** Apple **M4 Pro** (12‑core CPU, 24 GB RAM), macOS 27.0, CrossOver 26.2/26.3.  
- **Performance:** ~**60 FPS** on **Medium** settings at 100 % render scale.  

⚠️ **MacBook Air is OFF‑LIMITS** – no active cooling; expect ~90 °C thermals and a fully maxed CPU. Performance is CPU + RAM bound, not GPU bound.  

For a detailed breakdown (per‑chip FPS targets, thermal behaviour, swap pressure, optimisation tips) see **[docs/performance.md](docs/performance.md)**.

---  

## Technical Architecture

Curious about the inner workings? Read **[docs/technical.md](docs/technical.md)** for a deep dive covering:

- Two novel Rosetta 2 CPU bug fixes (NOPs & `mov cr3` opcode handling).  
- **dw‑proton** anti‑cheat port (kernel backports, int3 spoofer, high‑resolution QPC loops).  
- Surgical module swap & dynamic linking – why only three Wine modules are swapped and how the `@loader_path/../../../lib64` rpath is injected.  
- Graphics translation mechanics: DirectX 11 → Metal pipeline vs broken DX12/Vulkan paths.  

---  

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT License.  
- **Patches (`patches/`):** LGPL‑2.1‑or‑later (Wine’s license). The `stage2-dwproton/` patches retain the upstream **dw‑proton** authors’ rights.  
- Built artifacts (e.g., `FineWine Patcher.app`) bundle patched Wine modules (LGPL‑2.1‑or‑later) and MoltenVK (Apache‑2.0). See **[patcher-app/README.md](patcher-app/README.md)** for source‑offer details.  

You must obtain CrossOver, GPTK, and the game from their respective sources under their own licenses.

---  

## Credits

- **[dw‑proton / Dawn Winery](https://dawn.wine/)** – Linux ACE/Endfield patches that stage 2 ports.  
- **CodeWeavers CrossOver** and the **[Wine](https://www.winehq.org/)** project – foundation of this work.  
- **Apple Game Porting Toolkit** – provides D3DMetal.  
- **Khronos Group MoltenVK** – Vulkan‑on‑Metal layer (Apache‑2.0); patched in the patcher app.  
- **WineHQ Bug 45083** reporters – prior art that framed the Rosetta VMProtect problem.  

---  

## Contributing / Upstreaming

The two Rosetta signal‑handling fixes are general CrossOver‑on‑Apple‑Silicon bugs; they are worth reporting to **CodeWeavers** (reference Bug 45083). Pull requests that improve build/deploy scripts, packaging (e.g., a CXPatcher‑style overlay), or testing on additional chips/macOS versions are welcome – see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

---  

## Navigation

| Section | Pages |
|---------|-------|
| **Home** | overview, quick_start |
| **Getting Started** | requirements, installation, bottle_and_game_install, running_the_game |
| **User Guide** | graphics_and_performance, gptk4_upgrade, performance_on_16gb_macs |
| **How It Works** | the_working_solution, rosetta_signal_fixes, dwproton_ace_patches, patch_and_script_reference |
| **Engineering Reference** | crossover_wine_architecture, building_crossover_wine, swapping_into_crossover, graphics_backends, spoofing_and_detection |
| **Troubleshooting** | troubleshooting, known_issues |
| **Development** | contributing, development_setup, ci_cd_pipeline, automated_deployment |
| **Project History** | executive_summary, milestone_1_results, linux_vs_macos_comparison, stage1_protector_fault, risks_and_roadmap |
| **References** | source_references |

---  

## Contact & Support

For questions, bug reports, or contribution inquiries, please open an **Issue** on the GitHub repository or reach out via the project’s **Discord** channel (link in the repository’s README).  

---  

*Happy gaming on Apple Silicon!*

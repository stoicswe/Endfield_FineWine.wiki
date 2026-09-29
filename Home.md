# Endfield_FineWine Wiki

> **Run Arknights: Endfield on Apple Silicon Macs** — A custom-patched CrossOver Wine solution that brings near-native macOS gaming experience to Arknights: Endfield.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## 🎮 Project Overview

**Endfield_FineWine** provides the necessary compatibility patches to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This project achieves what was previously considered impossible — CodeWeavers rated Endfield *"Installs, Will Not Run"* and community consensus held that CrossOver + Endfield could not work.

### What This Project Does

| ✅ **Provides** | ❌ **Does Not Provide** |
|----------------|------------------------|
| Patches to CrossOver's (LGPL) Wine | CrossOver, Wine, or Apple's Game Porting Toolkit |
| Scripts to build and deploy patches | The game itself (Arknights: Endfield) |
| Documentation and setup guides | DRM circumvention or anti-cheat bypass |
| Optimized D3DMetal translation | In-game advantages or modified game logic |

### Key Achievements

- **First known working setup** for Arknights: Endfield on macOS
- **~60 FPS on Medium** at 100% render scale (tested on M4 Pro, 24 GB)
- **ACE anti-cheat compatibility** via dw-proton kernel backports
- **Two novel Rosetta 2 CPU bug fixes** for VMProtect/TenProtect compatibility
- **DirectX 11 → Metal pipeline** via Apple's D3DMetal (GPTK)

> ⚠️ **Important:** This is compatibility work (same category as Valve's Proton on Linux). Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 📺 Demo

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

*Click the image above to watch a gameplay demonstration on YouTube.*

---

## 🚀 Quick Start

### Option 1: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Option 2: Manual Build and Installation

#### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Tools** | Xcode CLT (`xcode-select --install`) · [Homebrew](https://brew.sh) |
| **Resources** | ~5 GB disk space; build ~10 min on 10-core M4 |

#### Build Commands

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Creates: /Applications/CrossOver_Endfield_Patch.app

# 3. Create the game bottle

./scripts/create-bottle.sh

# Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# Then install the Gryphline launcher via CrossOver's GUI

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: dropdown next to Start → "Launch with DirectX 11"

```yaml

📖 **Full installation guide:** [Getting Started → Installation](getting_started/installation.md)

---

## 🖥️ Hardware Specs & Real-World Performance

| Configuration | Performance |
|---------------|-------------|
| **M4 Pro** (12-core, 24 GB), macOS 27.0, CrossOver 26.3 | ~60 FPS on Medium @ 100% render scale |
| **M3 Max / M2 Ultra** | Comparable; CPU + RAM bound, not GPU |
| **MacBook Air (any M-series)** | ❌ **OFF-LIMITS** — no active cooling, ~90°C thermals |

⚠️ **Expect fully maxed CPU and ~90°C thermals on any Mac.** Performance is CPU + RAM bound.

📊 **Full breakdown:** [User Guide → Graphics & Performance](user_guide/graphics_and_performance.md) | [Performance on 16GB Macs](user_guide/performance_on_16gb_macs.md)

---

## 📚 Wiki Navigation

### 🏠 Home

- [Overview](home/overview.md) — This page
- [Quick Start](home/quick_start.md) — Get running in minutes

### 📦 Getting Started

- [Requirements](getting_started/requirements.md) — Hardware, software, and license prerequisites
- [Installation](getting_started/installation.md) — Complete step-by-step setup guide
- [Bottle & Game Install](getting_started/bottle_and_game_install.md) — Creating the bottle and installing Gryphline launcher
- [Running the Game](getting_started/running_the_game.md) — Launch options, DX11 vs Vulkan, troubleshooting launch

### 🎯 User Guide

- [Graphics & Performance](user_guide/graphics_and_performance.md) — DX11/Metal pipeline, settings, FPS targets per chip
- [GPTK4 Upgrade](user_guide/gptk4_upgrade.md) — Installing Apple's Game Porting Toolkit 4 / D3DMetal
- [Performance on 16GB Macs](user_guide/performance_on_16gb_macs.md) — Swap pressure, memory optimization tips

### ⚙️ How It Works

- [The Working Solution](how_it_works/the_working_solution.md) — High-level architecture overview
- [Rosetta Signal Fixes](how_it_works/rosetta_signal_fixes.md) — Two novel CPU bug fixes in `signal_x86_64.c`
- [dw-proton ACE Patches](how_it_works/dwproton_ace_patches.md) — 17 kernel backports, int3 spoofer, QPC timing
- [Patch & Script Reference](how_it_works/patch_and_script_reference.md) — Complete inventory of patches and scripts

### 🔬 Engineering Reference

- [CrossOver Wine Architecture](engineering_reference/crossover_wine_architecture.md) — Wine on macOS internals
- [Building CrossOver Wine](engineering_reference/building_crossover_wine.md) — Build system deep dive
- [Swapping into CrossOver](engineering_reference/swapping_into_crossover.md) — Surgical module replacement & rpath injection
- [Graphics Backends](engineering_reference/graphics_backends.md) — D3DMetal, MoltenVK, DX11 vs DX12/Vulkan
- [Spoofing & Detection](engineering_reference/spoofing_and_detection.md) — Anti-cheat interaction details

### 🛠️ Troubleshooting

- [Troubleshooting Guide](troubleshooting/troubleshooting.md) — Common issues and solutions
- [Known Issues](troubleshooting/known_issues.md) — Documented limitations and workarounds

### 👨‍💻 Development

- [Contributing](development/contributing.md) — How to contribute, PR guidelines
- [Development Setup](development/development_setup.md) — Local dev environment
- [CI/CD Pipeline](development/ci_cd_pipeline.md) — GitHub Actions workflows
- [Automated Deployment](development/automated_deployment.md) — Release automation

### 📜 Project History

- [Executive Summary](project_history/executive_summary.md) — Project genesis and goals
- [Milestone 1 Results](project_history/milestone_1_results.md) — Initial breakthrough
- [Linux vs macOS Comparison](project_history/linux_vs_macos_comparison.md) — Porting challenges
- [Stage 1 Protector Fault](project_history/stage1_protector_fault.md) — VMProtect/TenProtect analysis
- [Risks & Roadmap](project_history/risks_and_roadmap.md) — Future direction and risks

### 📖 References

- [Source References](references/source_references.md) — Upstream projects, bugs, and prior art

---

## 📄 License

| Component | License |
|-----------|---------|
| **Scripts** (`scripts/`) and **Documentation** (`docs/`, README) | [MIT](LICENSE) |
| **Patches** (`patches/`) — modifications to Wine | **LGPL-2.1-or-later** (Wine's license) |
| **Stage 2 dw-proton patches** | Retain upstream authors' rights (Dawn Winery) |
| **Built artifacts** (Patcher.app) | Bundles patched Wine (LGPL-2.1-or-later) + MoltenVK (Apache-2.0) |

See [patches/README.md](patches/README.md) and [patcher-app/README.md](patcher-app/README.md) for details. This repo's source does **not** include Wine, CrossOver, Apple's GPTK, or the game.

---

## 🙏 Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2 basis)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## 🤝 Contributing & Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083). PRs welcome for:

- Build/deploy script improvements
- Packaging (e.g., CXPatcher-style overlay)
- Testing on more chips/macOS versions

See [CONTRIBUTING.md](CONTRIBUTING.md) and [Development → Contributing](development/contributing.md).

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases / Patcher.app** | [Latest Release](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Issue Tracker** | [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) |
| **Discussions** | [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions) |
| **CrossOver Download** | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Arknights: Endfield** | [Official Site](https://endfield.gryphline.com/) |

---

*Last updated: 2025 — Wiki generated from [update-wiki.yml](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) workflow*

# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> **⚠️ Important Notice:** These patches for CrossOver are provided as-is. While they enable *Arknights: Endfield* to run on macOS, using this tool is your own choice and you assume all associated risks. The patches adjust the environment to allow the game's anti-cheat to operate as on Windows; they do not bypass or disable it.

---

## 🎯 Overview

**Endfield_FineWine** is a set of patches and scripts that enables *Arknights: Endfield* to run on Apple Silicon Macs via a custom-patched version of **CrossOver Wine**. Built upon the `DW-Proton` project, this compatibility layer ensures the game's VMProtect/TenProtect armor, **ACE anti-cheat**, and rendering commands function correctly on macOS. The project aims for a near-native gaming experience without circumventing anti-cheat — it's compatibility work in the same spirit as Valve's Proton on Linux.

**Key Highlights:**
- 🍷 **Patched Wine:** Surgically modified CrossOver Wine to support macOS.
- 🛡️ **Anti-Cheat Compatible:** Allows Endfield's ACE anti-cheat to run uninterrupted.
- 🎨 **Graphics Translation:** Leverages DXMT (DirectX 11→Metal) and D3DMetal for optimal performance.
- 📦 **Automated Patcher:** Includes a `.app` tool for streamlined setup (fresh installs).
- 🔧 **Manual Build Option:** Full source-level build and deployment instructions.
- 📚 **Comprehensive Documentation:** Detailed guides for installation, performance tuning, and troubleshooting.

---

## ⚡ Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app (Recommended)

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Run **Automated Setup…** to:
  - Create a patched CrossOver copy.
  - Optionally install Apple's GPTK4 / D3DMetal 4 (link provided; not bundled).
  - Create a Windows 11 64-bit bottle with D3DMetal, MetalFX/DLSS, and MSync.
  - Install the Gryphline launcher.
3. Launch the game via `scripts/launch-endfield.sh` or the patched CrossOver app.

### Manual Build & Installation

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the game bottle

./scripts/create-bottle.sh

# 4. Run the game from the patched app

open /Applications/CrossOver_Endfield_Patch.app
```text
**Full manual guide:** [docs/installation.md](docs/installation.md)

---

## 🗺️ Wiki Navigation

Explore the documentation using the sections below. Click on any title to dive deeper.

| Section | Pages | Description |
|---------|-------|-------------|
| **Home** | [Overview](#), [Quick Start](quick_start) | You are here; introduction and fast-track setup. |
| **Getting Started** | [Requirements](getting_started/requirements), [Installation](getting_started/installation), [Bottle & Game Install](getting_started/bottle_and_game_install), [Running the Game](getting_started/running_the_game) | Step-by-step guides for setting up the environment. |
| **User Guide** | [Graphics & Performance](user_guide/graphics_and_performance), [GPTK4 Upgrade](user_guide/gptk4_upgrade), [Performance on 16GB MACs](user_guide/performance_on_16gb_macs) | Tuning and optimizing your experience. |
| **How It Works** | [The Working Solution](how_it_works/the_working_solution), [Rosetta Signal Fixes](how_it_works/rosetta_signal_fixes), [dw-proton ACE Patches](how_it_works/dwproton_ace_patches), [Patch & Script Reference](how_it_works/patch_and_script_reference) | Technical deep-dives into the patches. |
| **Engineering Reference** | [Crossover/Wine Architecture](engineering_reference/crossover_wine_architecture), [Building Crossover/Wine](engineering_reference/building_crossover_wine), [Swapping into Crossover](engineering_reference/swapping_into_crossover), [Graphics Backends](engineering_reference/graphics_backends), [Spoofing & Detection](engineering_reference/spoofing_and_detection) | Low-level engineering details. |
| **Troubleshooting** | [Troubleshooting](troubleshooting/troubleshooting), [Known Issues](troubleshooting/known_issues) | Help when things go wrong. |
| **Development** | [Contributing](development/contributing), [Development Setup](development/development_setup), [Running Tests](development/running_tests), [Test Coverage](development/test_coverage), [CI/CD Pipeline](development/ci_cd_pipeline), [Automated Deployment](development/automated_deployment) | For contributors and developers. |
| **Project History** | [Executive Summary](project_history/executive_summary), [Milestone 1 Results](project_history/milestone_1_results), [Linux vs macOS Comparison](project_history/linux_vs_macos_comparison), [Stage1 Protector Fault](project_history/stage1_protector_fault), [Risks & Roadmap](project_history/risks_and_roadmap) | Background and evolution of the project. |
| **References** | [Source References](references/source_references) | External links and citations. |

---

## 🖥️ Real-World Performance

Tested on an **Apple M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

- 🚀 **120 FPS** on Max settings using **DXMT + `-force-d3d11`**
- 📈 ~8–12 GB RAM usage
- ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling); expect ~90 °C thermals
- Performance is CPU + RAM bound, not GPU bound.

> **DLSS Note:** DXMT 0.80 (bundled with CrossOver 26.3) has an NGX bug causing a black screen. Use **TAAU** or **AMD FSR3** instead. A patched DXMT build (see [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) can enable DLSS via MetalFX.

**Full performance breakdown:** [docs/performance.md](docs/performance.md)

---

## 📋 System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / Time** | ~5 GB for build tree; build ~10 min on a 10-core M4, longer on fewer cores |

---

## 🔧 Technical Highlights

- **Two Novel Rosetta 2 CPU Bug Fixes:** Skips multi-byte `0F 1F` NOP exception loops and fixes privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton Anti-Cheat Port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, high-resolution QPC timing loops. Additional `ace-core/` module adds 7 new imports for the late-2026 `ACE-CORE*.sys` driver.
- **Surgical Module Swap:** Only 3 Wine modules are swapped; `@loader_path/../../../lib64` rpath injection ensures D3DMetal loads correctly.
- **Graphics Translation:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not affect DXMT rendering.

---

## 📄 License

- **Scripts & Documentation:** [MIT](LICENSE)
- **Patches (Wine modifications):** [LGPL-2.1-or-later](LICENSE) (Wine's license) — MIT cannot relicense them.
- **dw-proton stage2 patches:** Originate from the [dw-proton](https://dawn.wine/) project and retain upstream authors' rights.
- This repo does **not** include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts bundle patched Wine modules (LGPL) and MoltenVK (Apache-2.0). See [patcher-app/README.md](patcher-app/README.md) for corresponding-source offers.

---

## 🤝 Credits & Contributing

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer.
- **WineHQ Bug 45083** reporters — prior art for the Rosetta VMProtect problem.

**Contributing:** PRs are welcome for build/deploy scripts, packaging improvements, and testing on more chips/macOS versions. See [

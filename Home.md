# Endfield_FineWine Wiki

> **Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine**

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## 🎯 Project Overview

**Endfield_FineWine** provides the necessary compatibility patches to run **Arknights: Endfield** on Apple Silicon Macs through CrossOver Wine. This project achieves what was previously considered impossible — CodeWeavers rated Endfield *"Installs, Will Not Run"* and community consensus held that CrossOver + Endfield could not work.

### What This Project Does

- ✅ **Patches CrossOver's Wine** to support Endfield's VMProtect/TenProtect armor and ACE anti-cheat
- ✅ **Enables near-native performance** via Apple's D3DMetal translation layer
- ✅ **Does NOT bypass anti-cheat** — adjusts the environment to allow anti-cheat services to run uninterrupted
- ✅ **Provides full engineering documentation** of how the solution was discovered and implemented

### What This Project Is NOT

- ❌ Not a game crack, DRM bypass, or cheat tool
- ❌ Does not redistribute CrossOver, Wine, GPTK, or the game
- ❌ Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

> ⚠️ **Disclaimer**: These patches are provided as-is. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE).

---

## 📺 See It In Action

[![Watch on YouTube](https://github.com/stoicswe/Endfield_FineWine/raw/main/docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

*Click to watch the demonstration video on YouTube*

---

## 🖥️ Hardware Requirements & Performance

| Specification | Requirement |
|---------------|-------------|
| **Architecture** | Apple Silicon (M-series) — **Intel Macs not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 / 27.0 |
| **Cooling** | **Active cooling required** — MacBook Air is OFF-LIMITS |
| **CrossOver** | 26.3 (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |

### Real-World Performance (M4 Pro, 12-core, 24 GB, macOS 27.0)

- **~60 FPS on Medium** at 100% render scale
- **CPU + RAM bound**, not GPU bound
- Expect ~90°C thermals and fully maxed CPU
- See **[Performance Guide](User-Guide/graphics_and_performance)** for per-chip breakdowns

---

## 🚀 Quick Start

### Option 1: Use the Patcher.app (Recommended)

Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first.

### Option 2: Manual Build & Installation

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

# 4. Launch the game

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: dropdown next to Start → "Launch with DirectX 11"

```html

> 📖 **Full installation guide**: [Getting Started → Installation](Getting-Started/installation)

---

## 📚 Wiki Navigation

### 🏠 Home

- [Overview](Home/overview) — This page
- [Quick Start](Home/quick_start) — Get running in 5 minutes

### 📦 Getting Started

- [Requirements](Getting-Started/requirements) — Hardware, software, and prerequisites
- [Installation](Getting-Started/installation) — Step-by-step setup guide
- [Bottle & Game Install](Getting-Started/bottle_and_game_install) — Creating the bottle and installing the launcher
- [Running the Game](Getting-Started/running_the_game) — Launch options and first-run setup

### 🎮 User Guide

- [Graphics & Performance](User-Guide/graphics_and_performance) — D3DMetal vs Vulkan, settings, optimization
- [GPTK4 Upgrade](User-Guide/gptk4_upgrade) — Installing Apple's Game Porting Toolkit 4
- [Performance on 16GB Macs](User-Guide/performance_on_16gb_macs) — Memory optimization tips

### ⚙️ How It Works

- [The Working Solution](How-It-Works/the_working_solution) — High-level architecture overview
- [Rosetta Signal Fixes](How-It-Works/rosetta_signal_fixes) — Two novel CPU bug fixes
- [DWProton ACE Patches](How-It-Works/dwproton_ace_patches) — Anti-cheat compatibility layer
- [Patch & Script Reference](How-It-Works/patch_and_script_reference) — Complete patch inventory

### 🔬 Engineering Reference

- [CrossOver Wine Architecture](Engineering-Reference/crossover_wine_architecture) — Wine internals on macOS
- [Building CrossOver Wine](Engineering-Reference/building_crossover_wine) — Build system deep dive
- [Swapping Into CrossOver](Engineering-Reference/swapping_into_crossover) — Module replacement mechanics
- [Graphics Backends](Engineering-Reference/graphics_backends) — D3DMetal, MoltenVK, DX11/DX12/Vulkan
- [Spoofing & Detection](Engineering-Reference/spoofing_and_detection) — Anti-cheat interaction details

### 🛠️ Troubleshooting

- [Troubleshooting Guide](Troubleshooting/troubleshooting) — Common issues and fixes
- [Known Issues](Troubleshooting/known_issues) — Documented limitations

### 👨‍💻 Development

- [Contributing](Development/contributing) — How to contribute
- [Development Setup](Development/development_setup) — Local development environment
- [CI/CD Pipeline](Development/ci_cd_pipeline) — Automated build and test infrastructure
- [Automated Deployment](Development/automated_deployment) — Release automation

### 📜 Project History

- [Executive Summary](Project-History/executive_summary) — Project origins and goals
- [Milestone 1 Results](Project-History/milestone_1_results) — Initial breakthrough
- [Linux vs macOS Comparison](Project-History/linux_vs_macos_comparison) — Platform differences
- [Stage 1 Protector Fault](Project-History/stage1_protector_fault) — VMProtect analysis
- [Risks & Roadmap](Project-History/risks_and_roadmap) — Future direction

### 📖 References

- [Source References](References/source_references) — External documentation and prior art

---

## 🏗️ Technical Highlights

### Two Novel Rosetta 2 Fixes

1. **Multi-byte `0F 1F` NOP exception loops** — Fixed in `signal_x86_64.c`
2. **Privileged `mov cr3` opcode classification** — Corrected Rosetta misclassification

### DWProton Anti-Cheat Port

- 17 `ntoskrnl.exe` kernel backports
- `KiUser*Dispatcher` int3 spoofer
- High-resolution QPC timing loops

### Surgical Module Swap

Only **3 Wine modules** swapped with `@loader_path/../../../lib64` rpath injection for D3DMetal loading.

### Graphics Translation

- **DirectX 11 → Metal** (working, recommended)
- **DX12/Vulkan → Metal** (experimental, broken paths)

---

## 📄 License

| Component | License |
|-----------|---------|
| **Scripts (`scripts/`)** | [MIT](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE) |
| **Documentation (`docs/`, README)** | [MIT](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license) |
| **Stage 2 DWProton patches** | Upstream authors' rights retained |

> Built artifacts (e.g., `FineWine Patcher.app`) bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**). See [patcher-app/README.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/patcher-app/README.md) for corresponding-source offer.

---

## 🙏 Credits

- **[DWProton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (Stage 2 basis)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## 🤝 Contributing & Support

- **Issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions**: [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **Contributing Guide**: [Development → Contributing](Development/contributing)
- **Upstreaming**: The two Rosetta fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083)

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases / Patcher.app** | [Latest Release](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **CrossOver Download** | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Apple GPTK** | [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) |
| **Arknights: Endfield** | [Official Website](https://endfield.gryphline.com/) |

---

*Last updated: 2025 | Wiki generated from [repository documentation](https://github.com/stoicswe/Endfield_FineWine/tree/main/docs)*

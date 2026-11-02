# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

> **Use the latest available release patcher** found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
> Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom‑patched CrossOver Wine**. This project provides the compatibility edits needed to bring the game to a near‑native macOS gaming experience.  

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)  

---

## 🎯 Key Features

- **Apple Silicon‑only** support (M‑series Macs, Rosetta 2 required).  
- **Patched CrossOver** with DW‑Proton anti‑cheat backports, enabling Endfield’s ACE to run uninterrupted.  
- **Dual graphics paths**:  
  - `DXMT` + `-force-d3d11` (recommended for most rigs).  
  - Optional **Apple GPTK4 / D3DMetal** for native Metal rendering.  
- **Optimized translation** of DX11/Vulkan calls to Metal, delivering **120 FPS on Max settings** on an M4 Pro (see [performance.md](docs/performance.md)).  
- **Full engineering write‑up** – two novel Rosetta bug fixes, module‑swap strategy, and subsystem research.  
- **Automated patcher** for one‑click builds, bottle creation, and Gryphline launcher installation.  
- **Open‑source, auditable scripts** – everything is built from source, no redistributed binaries.  

---

## 🚀 Quick Start

> [!IMPORTANT]  
> **Fresh installs: order matters.**  
> 1️⃣ **Patch CrossOver first** – use the patcher or manual build.  
> 2️⃣ **Create the bottle** in the *patched* CrossOver.  
> 3️⃣ **Install the Gryphline launcher** from that bottle (never from the stock app).  

### Using the Patcher.app

1. Download the latest patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Create Patched Copy…** – builds the patched CrossOver.  
3. **Automated Setup…** – runs the full fresh‑install wizard:  
  - Creates the patched copy.  
  - Optionally installs Apple’s GPTK4 / D3DMetal (you supply the DMG).  
  - Prompts for the Gryphline installer.  
  - Configures a Windows 11 64‑bit bottle with D3DMetal, MetalFX/DLSS, and MSync.  
4. Launch the **patched CrossOver** (`/Applications/CrossOver_Endfield_Patch.app`).  
5. Inside the bottle, install the Gryphline launcher and run Endfield with **Launch with DirectX 11** (or `-force-d3d11`).  

### Manual Build & Install (for the curious)

```bash
git clone <repo> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # build patched Wine
./scripts/swap-into-crossover.sh     # deploy into a CrossOver copy
./scripts/create-bottle.sh           # create the "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app   # run the patched app
```html

Full step‑by‑step instructions are in **[Installation Guide](docs/installation.md)**.  

---

## 📚 Table of Contents

| Section | Page |
|---------|------|
| **Home** | [Overview](docs/overview.md) • [Quick Start](docs/quick_start.md) |
| **Getting Started** | [Requirements](docs/requirements.md) • [Installation](docs/installation.md) • [Bottle & Game Install](docs/bottle_and_game_install.md) • [Running the Game](docs/running_the_game.md) |
| **User Guide** | [Graphics & Performance](docs/graphics_and_performance.md) • [GPTK4 Upgrade](docs/gptk4_upgrade.md) • [Performance on 16 GB Macs](docs/performance_on_16gb_macs.md) |
| **How It Works** | [The Working Solution](docs/the_working_solution.md) • [Rosetta Signal Fixes](docs/rosetta_signal_fixes.md) • [DW‑Proton ACE Patches](docs/dwproton_ace_patches.md) • [Patch & Script Reference](docs/patch_and_script_reference.md) |
| **Engineering Reference** | [CrossOver/Wine Architecture](docs/crossover_wine_architecture.md) • [Building CrossOver Wine](docs/building_crossover_wine.md) • [Swapping Into CrossOver](docs/swapping_into_crossover.md) • [Graphics Backends](docs/graphics_backends.md) • [Spoofing & Detection](docs/spoofing_and_detection.md) |
| **Troubleshooting** | [Troubleshooting](docs/troubleshooting.md) • [Known Issues](docs/known_issues.md) |
| **Development** | [Contributing](docs/contributing.md) • [Development Setup](docs/development_setup.md) • [Running Tests](docs/running_tests.md) • [Test Coverage](docs/test_coverage.md) • [CI/CD Pipeline](docs/ci_cd_pipeline.md) • [Automated Deployment](docs/automated_deployment.md) |
| **Project History** | [Executive Summary](docs/executive_summary.md) • [Milestone 1 Results](docs/milestone_1_results.md) • [Linux vs. macOS Comparison](docs/linux_vs_macos_comparison.md) • [Stage 1 Protector Fault](docs/stage1_protector_fault.md) • [Risks & Roadmap](docs/risks_and_roadmap.md) |
| **References** | [Source References](docs/source_references.md) |

---

## 🔍 Explore the Wiki

- **Architecture Deep‑Dive** – learn about the two Rosetta bug fixes, DW‑Proton ACE backports, and the module‑swap strategy.  
- **Performance & Hardware** – see real‑world FPS targets, thermal behavior, and optimization tips for different Mac chips.  
- **Graphics Backends** – understand when to use DXMT vs. D3DMetal, DLSS compatibility, and the role of GPTK4.  
- **Troubleshooting** – common issues, black‑screen fixes, and how to verify you’re using the patched CrossOver.  
- **Contributing** – improve build scripts, report upstream bugs, or help expand documentation.  

---

## 🤝 Community & Support

- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  
- **Source & Issues:** [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)  
- **Discord/Slack:** (add your community link if you have one)  
- **Support:** For bugs or compatibility questions, please open an issue on GitHub and reference the relevant section of the wiki.  

> **⚠️ Disclaimer** – The patches are provided *as‑is*. While they enable Endfield’s anti‑cheat to run on macOS, you assume all risks associated with using this compatibility layer. Running the game in an unsupported configuration may violate its Terms of Service.  

---

## 📄 License & Credits

- **Project tooling, scripts, documentation:** **GNU GPL‑3.0-or‑later** (see [LICENSE](LICENSE)).  
- **Patches (`patches/`):** modifications to Wine → **LGPL‑2.1-or‑later** (Wine's license).  
- **dw‑proton stage 2 patches:** retain upstream authors' rights.  
- **MoltenVK:** bundled under **Apache‑2.0**.  

**Credits**  
- **[dw‑proton / Dawn Winery](https://dawn.wine/)** – Linux ACE/Endfield patches.  
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** – foundation.  
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** – D3DMetal.  
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** – Vulkan‑on‑Metal layer.  
- **WineHQ Bug 45083** reporters – prior art for the Rosetta VMProtect problem.  

---  

*Welcome to the Endfield_FineWine wiki! Use the navigation links above or the table of contents to dive deeper into the setup, performance tuning, engineering details, and more. Happy gaming on Apple Silicon!*

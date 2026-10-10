# Endfield_FineWine Wiki

![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

## 🍷 Arknights: Endfield on Apple Silicon via CrossOver Wine

**Endfield_FineWine** provides patched CrossOver Wine builds that enable Arknights: Endfield to run on macOS Apple Silicon with near-native performance. This project delivers the compatibility edits needed to run the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands on macOS, optimizing translated calls from DX11/Vulkan to Apple's D3DMetal.

> ⚠️ **These patches for Crossover are provided as-is.** While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on windows, it is your choice to use this tool and you therefore take on the risks associated with that.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 🛠️ Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`** with **GPTK4 (highly recommended)**, ~8–12 GB RAM. ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT]
> **Apple Game Porting Toolkit v4 (GPTK4) is highly recommended.** The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB) were achieved with the GPTK4 patch installed. Running without GPTK4 can cause severe stuttering, lower framerates, and shader translation bottlenecks.
>
> **⚠️ Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## 🚀 Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 installed is highly recommended

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Do NOT use NVIDIA DLSS — use TAAU or FSR3.

```html

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## 📚 Documentation Navigation

<div class="wiki-nav">

**Home**
- [overview](overview)
- [quick_start](quick_start)

**Getting Started**
- [requirements](getting_started/requirements)
- [installation](getting_started/installation)
- [bottle_and_game_install](getting_started/bottle_and_game_install)
- [running_the_game](getting_started/running_the_game)

**User Guide**
- [graphics_and_performance](user_guide/graphics_and_performance)
- [gptk4_upgrade](user_guide/gptk4_upgrade)
- [performance_on_16gb_macs](user_guide/performance_on_16gb_macs)

**How It Works**
- [the_working_solution](how_it_works/the_working_solution)
- [rosetta_signal_fixes](how_it_works/rosetta_signal_fixes)
- [dwproton_ace_patches](how_it_works/dwproton_ace_patches)
- [patch_and_script_reference](how_it_works/patch_and_script_reference)

**Engineering Reference**
- [crossover_wine_architecture](engineering_reference/crossover_wine_architecture)
- [building_crossover_wine](engineering_reference/building_crossover_wine)
- [swapping_into_crossover](engineering_reference/swapping_into_crossover)
- [graphics_backends](engineering_reference/graphics_backends)
- [spoofing_and_detection](engineering_reference/spoofing_and_detection)

**Troubleshooting**
- [troubleshooting](troubleshooting/troubleshooting)
- [known_issues](troubleshooting/known_issues)

**Development**
- [contributing](development/contributing)
- [development_setup](development/development_setup)
- [ci_cd_pipeline](development/ci_cd_pipeline)
- [automated_deployment](development/automated_deployment)

**Project History**
- [executive_summary](project_history/executive_summary)
- [milestone_1_results](project_history/milestone_1_results)
- [linux_vs_macos_comparison](project_history/linux_vs_macos_comparison)
- [stage1_protector_fault](project_history/stage1_protector_fault)
- [risks_and_roadmap](project_history/risks_and_roadmap)

**References**
- [source_references](references/source_references)

</div>

---

## 💡 Key Features

- **Patched CrossOver Wine** for Apple Silicon macOS
- **ACE anti-cheat compatibility** via dw-proton patches
- **D3DMetal optimization** through Game Porting Toolkit
- **120 FPS performance** on Max settings with M-series chips
- **Comprehensive documentation** covering build, deployment, and troubleshooting
- **Open source scripts** under MIT license (patches under LGPL-2.1-or-later)

---

## 📦 Requirements

### System Requirements

- **macOS**: 15 (Sequoia) or newer
- **Hardware**: Apple Silicon (M-series) — Intel not supported
- **Rosetta 2**: Required for x86_64 translation
- **CrossOver**: Version 26.3 or newer (licensed)

### Disk & Build Requirements

- **Disk space**: ~5 GB for build tree
- **Build time**: ~10 minutes on 10-core M4, 1.5–2.5 hours on 3-vCPU CI runner

---

## 🛡️ License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license) — modifications to Wine
- **This repo's source** does not include Wine, CrossOver, Apple's GPTK, or the game

---

## 👥 Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083** reporters — prior art framing the Rosetta VMProtect problem

---

## 📬 Contact & Support

- **GitHub**: [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions**: [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)

---

*Last updated: [Current Date]*

*This wiki is generated automatically from the [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) repository.*

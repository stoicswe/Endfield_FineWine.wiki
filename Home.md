# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project aims to provide the necessary compatibility edits needed to bring Arknights: Endfield to a near-native macOS gaming experience. Patches by the `DW-Proton` project have been used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS. This project does **NOT** bypass anticheat, but rather adjusts the crossover env to allow for Endfield's anticheat services to run uninterupted. Additiionally, we aim optimize the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write-up of how it was found.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Key Features

- **Apple Silicon Native**: Runs Arknights: Endfield on M-series Macs (Intel not supported)
- **Custom-Patched Wine**: Modifications to CrossOver's Wine base for macOS compatibility
- **Anti-Cheat Compatible**: ACE anti-cheat support via DW-Proton patches
- **D3DMetal Optimization**: Translates DX11/Vulkan calls to Apple's Metal API
- **First Working Setup**: Community consensus said it was impossible; this repo proves otherwise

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
| **CrossOver** | **26.2**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

#### Basic Steps

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # Build the patched Wine
./scripts/swap-into-crossover.sh     # Deploy into /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
open /Applications/CrossOver_Endfield_Patch.app   # Run the game
```html

> **Note**: In the launcher, use the dropdown next to Start -> "Launch with DirectX 11" (the plain Start button uses Vulkan, which white-screens under CrossOver 26.2).

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Wiki Navigation

### Getting Started

- [Requirements](requirements.md) — System prerequisites and hardware requirements
- [Installation](installation.md) — Full manual build and deployment guide
- [Bottle and Game Install](bottle_and_game_install.md) — Creating the Wine bottle and installing the game
- [Running the Game](running_the_game.md) — Launch configuration and options

### User Guide

- [Graphics and Performance](graphics_and_performance.md) — Settings, FPS optimization, and visual quality
- [GPTK4 Upgrade](gptk4_upgrade.md) — Upgrading to Apple's Game Porting Toolkit 4
- [Performance on 16GB Macs](performance_on_16gb_macs.md) — Memory management for lower-spec hardware

### How It Works

- [The Working Solution](the_working_solution.md) — Technical overview of the compatibility approach
- [Rosetta Signal Fixes](rosetta_signal_fixes.md) — ARM64 signal handling modifications
- [DW-Proton ACE Patches](dwproton_ace_patches.md) — Anti-cheat compatibility implementation
- [Patch and Script Reference](patch_and_script_reference.md) — Detailed patch documentation

### Engineering Reference

- [CrossOver Wine Architecture](crossover_wine_architecture.md) — Internal structure and components
- [Building CrossOver Wine](building_crossover_wine.md) — Compilation and build process
- [Swapping into CrossOver](swapping_into_crossover.md) — Deployment mechanics
- [Graphics Backends](graphics_backends.md) — D3DMetal, Vulkan, and DX11 translation
- [Spoofing and Detection](spoofing_and_detection.md) — Hardware ID and environment spoofing

### Troubleshooting

- [Troubleshooting](troubleshooting.md) — Common issues and solutions
- [Known Issues](known_issues.md) — Current limitations and workarounds

### Development

- [Contributing](contributing.md) — How to help and upstream changes
- [Development Setup](development_setup.md) — Local dev environment configuration
- [CI/CD Pipeline](ci_cd_pipeline.md) — Automated build and test workflows
- [Automated Deployment](automated_deployment.md) — Release automation

### Project History

- [Executive Summary](executive_summary.md) — Project origins and goals
- [Milestone 1 Results](milestone_1_results.md) — Initial compatibility achievements
- [Linux vs macOS Comparison](linux_vs_macos_comparison.md) — Cross-platform analysis
- [Stage 1 Protector Fault](stage1_protector_fault.md) — Early technical challenges
- [Risks and Roadmap](risks_and_roadmap.md) — Future plans and considerations

### References

- [Source References](source_references.md) — External resources and citations

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo **does not distribute** Wine, CrossOver, Apple's GPTK, MoltenVK, or the game. Get each from its source, under its own license.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

## Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

**Need help?** Check the [Troubleshooting](troubleshooting.md) section first, then open an [Issue](https://github.com/stoicswe/Endfield_FineWine/issues) on GitHub.

# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> **Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).**

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience, using patches from the `DW-Proton` project as the basis for handling the game's VMProtect/TenProtect armor, **ACE anti-cheat**, and rendering commands. This project does **NOT** bypass anticheat, but rather adjusts the CrossOver environment to allow Endfield's anticheat services to run uninterrupted, while optimizing translated calls from DX11/Vulkan to Apple's **D3DMetal**.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write-up of how it was found.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Key Features

- **Apple Silicon Native**: Custom-patched CrossOver Wine optimized for M-series chips (Intel not supported)
- **Anti-Cheat Compatibility**: DW-Proton based ACE anti-cheat port with 17 `ntoskrnl.exe` kernel backports and high-resolution timing loops
- **Graphics Translation**: Direct DX11 → Metal pipeline via D3DMetal (DX12/Vulkan paths remain experimental)
- **Rosetta 2 Fixes**: Two novel CPU bug fixes for multi-byte NOP exception loops and privileged `mov cr3` opcode classification
- **First Working Setup**: First known working CrossOver + Endfield configuration with complete engineering documentation

---

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Manual Build (Summary)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # Build patched Wine
./scripts/swap-into-crossover.sh     # Deploy to /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
open /Applications/CrossOver_Endfield_Patch.app  # Run via patcher app
```html

**Full requirements and detailed steps:** See **[Getting Started → Installation](docs/installation.md)**

---

## Hardware Specs & Performance

Tested on Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — ~**60 FPS on Medium** at 100% render scale.

⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals and a fully maxed CPU on any Mac; performance is CPU + RAM bound, not GPU.

➜ See **[User Guide → Graphics & Performance](docs/graphics-performance.md)** for full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Wiki Navigation

### Getting Started

- **[Requirements](docs/requirements.md)** — Hardware, macOS, CrossOver, and dependency prerequisites
- **[Installation](docs/installation.md)** — Complete manual build and deployment guide
- **[Bottle & Game Install](docs/bottle_and_game_install.md)** — Creating the Wine bottle and installing Gryphline launcher
- **[Running the Game](docs/running_the_game.md)** — Launch options and configuration

### User Guide

- **[Graphics & Performance](docs/graphics-performance.md)** — FPS targets, thermal behaviour, optimization tips
- **[GPTK4 Upgrade](docs/gptk4_upgrade.md)** — Upgrading to Apple's latest Game Porting Toolkit
- **[Performance on 16GB Macs](docs/performance_on_16gb_macs.md)** — Memory management for lower-spec systems

### How It Works

- **[The Working Solution](docs/the_working_solution.md)** — Architectural overview of the compatibility solution
- **[Rosetta Signal Fixes](docs/rosetta_signal_fixes.md)** — Detailed explanation of the two CPU bug fixes
- **[DW-Proton ACE Patches](docs/dwproton_ace_patches.md)** — Anti-cheat porting details and kernel backports
- **[Patch & Script Reference](docs/patch_and_script_reference.md)** — Technical reference for all patches and scripts

### Engineering Reference

- **[CrossOver Wine Architecture](docs/crossover_wine_architecture.md)** — Wine internals and CrossOver-specific modifications
- **[Building CrossOver Wine](docs/building_crossover_wine.md)** — Build system, dependencies, and compilation
- **[Swapping into CrossOver](docs/swapping_into_crossover.md)** — Deployment mechanics and rpath injection
- **[Graphics Backends](docs/graphics_backends.md)** — D3DMetal, Vulkan, and DX11 translation layers
- **[Spoofing & Detection](docs/spoofing_and_detection.md)** — Anti-cheat evasion techniques and detection avoidance

### Troubleshooting

- **[Troubleshooting](docs/troubleshooting.md)** — Common issues and solutions
- **[Known Issues](docs/known_issues.md)** — Current limitations and workarounds

### Development

- **[Contributing](docs/contributing.md)** — How to contribute and upstream changes
- **[Development Setup](docs/development_setup.md)** — Local development environment setup
- **[CI/CD Pipeline](docs/ci_cd_pipeline.md)** — Automated build and test pipelines
- **[Automated Deployment](docs/automated_deployment.md)** — Release automation and patcher distribution

### Project History

- **[Executive Summary](docs/executive_summary.md)** — Project origins and goals
- **[Milestone 1 Results](docs/milestone_1_results.md)** — Initial testing results and findings
- **[Linux vs macOS Comparison](docs/linux_vs_macos_comparison.md)** — Platform differences and porting challenges
- **[Stage 1 Protector Fault](docs/stage1_protector_fault.md)** — VMProtect/TenProtect analysis and solutions
- **[Risks & Roadmap](docs/risks_and_roadmap.md)** — Future plans and potential risks

### References

- **[Source References](docs/source_references.md)** — Technical references and prior art

---

## License & Credits

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license); `stage2-dwproton/` patches retain upstream authors' rights from the **dw-proton (Dawn Winery)** project
- **Built artifacts** bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0) — see [patcher-app/README.md](patcher-app/README.md) for corresponding-source offer

**Credits:**
- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art for Rosetta VMProtect problem

---

## Support & Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see **[Development → Contributing](docs/contributing.md)**.

For issues, feature

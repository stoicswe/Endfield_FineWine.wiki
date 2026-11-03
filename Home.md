# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

**⚠️ These patches for Crossover are provided as‑is.** They enable the Endfield anti‑cheat to run on macOS, but you assume all risks associated with using this tool.  

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)  

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  

> CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write‑up of how it was found.  

---  

## What this is

- **A set of patches** to CrossOver’s (LGPL) Wine, plus scripts and documentation to build and deploy them.  
- **Does NOT contain or redistribute** CrossOver, Wine, Apple’s Game Porting Toolkit, or the game – you provide your own licensed copies.  
- **Scope & ethics:** compatibility work only (same category as Valve’s Proton on Linux). No in‑game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.  

---  

## Quick Start

> [!IMPORTANT]  
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/...`) and re‑create them from the patched copy.  

### Using the Patcher.app

1. Grab the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run **Create Patched Copy…** – it produces a patched CrossOver app with a progress window.  
3. (Optional) Choose **Automated Setup…** to perform a full fresh install:  
  - Creates the patched copy,  
  - Optionally installs Apple’s GPTK4 / D3DMetal (read from a DMG you mount),  
  - Downloads the Gryphline installer,  
  - Sets bottle options (Win11 64‑bit, D3DMetal + DLSS + MSync by default),  
  - Creates the bottle and launches the installer.  

> GPTK4 is **optional** when using `CX_GRAPHICS_BACKEND=dxmt`. It only upgrades the separate D3DMetal backend; DXMT has its own D3D11→Metal path.  

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` • [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB for the build tree; ~10 min on a 10‑core M4, 1.5–2.5 h cold on a 3‑vCPU CI runner. |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1️⃣ build the patched Wine (deps → fetch → patch → configure → build)

./scripts/swap-into-crossover.sh     # 2️⃣ deploy into a copy of CrossOver → /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3️⃣ create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher via CrossOver’s GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4️⃣ run the game – NOT the stock CrossOver app
```html

*Full requirements, auditable manual deployment, bottle/Gryphline setup, and launch options are documented in **[docs/installation.md](docs/installation.md)**.*  

> The build scripts show a live terminal dashboard (checklist, progress bars, scrolling logs). Set `NO_UI=1` to force plain output; logs are written to `build/<step>.log` for auditability.  

---  

## Hardware Specs & Real‑World Performance

Tested on an Apple **M4 Pro** (12‑core CPU, 24 GB RAM), macOS 27.0, CrossOver 26.2/26.3 – **≈120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM. ⚠️ **MacBook Air is OFF‑LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.  

> [!IMPORTANT]  
> **GPTK4 is not a DXMT dependency.** DXMT implements its own D3D11→Metal path and does **not** load D3DMetal. GPTK4 only changes the separate D3DMetal backend; keep it optional when `CX_GRAPHICS_BACKEND=dxmt`.  
> **DLSS on DXMT** depends on the installed DXMT build. CrossOver 26.3’s bundled DXMT 0.80 contains an NGX resource‑parameter bug that causes a black screen; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).  

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per‑chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.  

---  

## Getting Started

- **Requirements** – see the *Hardware Specs & Real‑World Performance* section and the *Dependencies* table above.  
- **Installation** – detailed step‑by‑step instructions are in **[docs/installation.md](docs/installation.md)**.  
- **Bottle & Game Install** – covered in the *Manual Build and Installation* steps.  
- **Running the Game** – launch via the Gryphline launcher with **Launch with DirectX 11** (dropdown next to *Start* → “Launch with DirectX 11”) or add the `-force-d3d11` flag. Direct execution of `Endfield.exe` via `scripts/launch-endfield.sh` is **not supported** for regular use.  

---  

## User Guide

- **Graphics & Performance** – **[docs/graphics_and_performance.md](docs/graphics_and_performance.md)**  
- **GPTK4 Upgrade** – optional D3DMetal/DLSS improvements; see **[docs/gptk4_upgrade.md](docs/gptk4_upgrade.md)**.  
- **Performance on 16 GB Macs** – tips for memory‑constrained machines in **[docs/performance_on_16gb_macs.md](docs/performance_on_16gb_macs.md)**.  

---  

## How It Works

- **The Working Solution** – high‑level overview in **[docs/the_working_solution.md](docs/the_working_solution.md)**.  
- **Rosetta Signal Fixes** – details on the two Rosetta‑2 CPU bug patches in **[docs/rosetta_signal_fixes.md](docs/rosetta_signal_fixes.md)**.  
- **dw‑proton ACE Patches** – kernel backports, int3 spoofer, and timing loops explained in **[docs/dwproton_ace_patches.md](docs/dwproton_ace_patches.md)**.  
- **Patch & Script Reference** – full reference for all scripts and patch files in **[docs/patch_and_script_reference.md](docs/patch_and_script_reference.md)**.  

---  

## Engineering Reference

- **Crossover/Wine Architecture** – **[crossover_wine_architecture](docs/crossover_wine_architecture.md)**  
- **Building Crossover Wine** – **[building_crossover_wine](docs/building_crossover_wine.md)**  
- **Swapping into Crossover** – **[swapping_into_crossover](docs/swapping_into_crossover.md)**  
- **Graphics Backends** – **[graphics_backends](docs/graphics_backends.md)**  
- **Spoofing & Detection** – **[spoofing_and_detection](docs/spoofing_and_detection.md)**  

---  

## Troubleshooting

- **Common Problems** – **[troubleshooting](docs/troubleshooting.md)**  
- **Known Issues** – **[known_issues](docs/known_issues.md)**  

---  

## Development

- **Contributing** – **[contributing](CONTRIBUTING.md)**  
- **Development Setup** – **[development_setup](docs/development_setup.md)**  
- **Running Tests** – **[running_tests](docs/running_tests.md)**  
- **Test Coverage** – **[test_coverage](docs/test_coverage.md)**  
- **CI/CD Pipeline** – **[ci_cd_pipeline](docs/ci_cd_pipeline.md)**  
- **Automated Deployment** – **[automated_deployment](docs/automated_deployment.md)**  

---  

## Project History

- **Executive Summary** – **[executive_summary](docs/executive_summary.md)**  
- **Milestone 1 Results** – **[milestone_1_results](docs/milestone_1_results.md)**  
- **Linux vs macOS Comparison** – **[linux_vs_macos_comparison](docs/linux_vs_macos_comparison.md)**  
- **Stage 1 Protector Fault** – **[stage1_protector_fault](docs/stage1_protector_fault.md)**  
- **Risks & Roadmap** – **[risks_and_roadmap](docs/risks_and_roadmap.md)**  

---  

## References

- **Source References** – **[source_references](docs/source_references.md)**  

---  

*Welcome to the Endfield_FineWine wiki! If you have questions or want to contribute, please open an issue or reach out via the project’s GitHub discussions.*

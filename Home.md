# Endfield_FineWine — Arknights: Endfield on Apple Silicon

![Build status](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)  
![Nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)  
![Wiki docs](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)  

> **Description** – Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  

---  

## Overview

**Endfield_FineWine** is a set of patches to CrossOver’s (LGPL) Wine, plus scripts and documentation that let you run **Arknights: Endfield** on an Apple‑Silicon macOS system through a custom‑patched CrossOver Wine bottle.  

- **Patches** modify only Wine (LGPL‑2.1) and do **not** redistribute CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK) or the game itself.  
- The solution **does not bypass** the game’s anti‑cheat (ACE); it merely adjusts the CrossOver environment so ACE can run unhindered.  
- Graphics translation is handled by **DXMT** (`-force-d3d11`) and optionally by **GPTK4/D3DMetal** for improved MetalFX/DLSS support.  

> **What this is:** a collection of **patches**, **scripts**, and **documentation** to build, deploy, and run a patched CrossOver Wine bottle that can launch Arknights: Endfield on macOS.  

### Key Features

- **Fresh‑install order matters** – patch CrossOver first, then create the bottle and install the Gryphline launcher from the patched app.  
- **Automated Setup** (`Patcher.app`) creates a patched CrossOver copy, optionally installs Apple’s GPTK4/D3DMetal, and builds the bottle with default settings (Win11 64‑bit, D3DMetal + DLSS + MSync).  
- **Manual build** scripts (`build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`) give an auditable, reproducible build process.  
- **Performance** – Tested on an M4 Pro (12‑core, 24 GB) with **≈120 FPS** on max settings (DXMT + `-force-d3d11`).  
- **Safety & ethics** – You own the game; no DRM circumvention, no in‑game advantage, and all work stays within the LGPL‑2.1 Wine license.  

---  

## Quick Start

> **⚠️ Fresh installs: order matters.**  
> 1. **Patch CrossOver first** (using `Patcher.app` or the release patcher).  
> 2. **Create the “Arknights Endfield” bottle** with the patched CrossOver.  
> 3. **Install the Gryphline launcher** *from the patched* CrossOver app (delete any launchers created by the stock app).  
> 4. **Run the game** via `scripts/launch-endfield.sh` or the bottle’s launcher.  

### Using the Patcher.app

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run **Patcher.app** → **Create Patched Copy…** (produces a patched CrossOver bundle).  
3. (Optional) Choose **Automated Setup…** to perform a full fresh install:  
  - Creates the patched copy,  
  - Optionally installs Apple’s GPTK4/D3DMetal (you must supply the DMG yourself),  
  - Downloads the Gryphline installer,  
  - Sets bottle options (Win11 64‑bit, D3DMetal, MetalFX/DLSS, MSync).  
4. After installation, launch the game with `scripts/launch-endfield.sh` (or the bottle’s launcher).  

### Manual Build & Installation

#### Dependencies

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` • [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB build tree; ~10 min on an M4 (10‑core) or 1.5–2.5 h on a 3‑vCPU CI runner. |

#### Cloning & Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1️⃣ Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/swap-into-crossover.sh     # 2️⃣ Deploy into a copy of CrossOver → /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3️⃣ Create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher via CrossOver’s GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4️⃣ Run the game – NOT the stock CrossOver app
```text

Full documentation, auditable steps, and log files are in **[docs/installation.md](docs/installation.md)**.  

---  

## Hardware Specs & Real‑World Performance

- **Tested hardware:** Apple **M4 Pro** (12‑core CPU, 24 GB RAM), macOS 27.0, CrossOver 26.2/26.3.  
- **Performance:** **≈120 FPS** on Max settings using **DXMT + `-force-d3d11`**, memory usage **8–12 GB**.  
- **MacBook Air** is **off‑limits** (no active cooling). Expect **≈90 °C** thermals; the system is CPU + RAM bound, not GPU bound.  

> **⚠️ Important** – **GPTK4 is not a DXMT dependency.** DXMT implements its own D3D11→Metal path; GPTK4 only modifies the separate D3DMetal backend. Keep GPTK4 optional when using `CX_GRAPHICS_BACKEND=dxmt`.  

> **DLSS on DXMT** depends on the DXMT build. CrossOver 26.3’s bundled DXMT 0.80 contains an NGX resource‑parameter bug that results in a black screen. Use **TAAU** or **AMD FSR3** with that build, or apply the fix from **[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)**. FineWine 1.2.3 does not ship that fix. See **[DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds)**.  

For a complete performance breakdown (per‑chip FPS targets, thermal behaviour, swap pressure, optimisation tips) see **[docs/performance.md](docs/performance.md)**.  

---  

## Navigation

Below is a quick‑link table of contents that mirrors the wiki’s navigation structure. Click any heading to jump to the corresponding page.  

| Section | Pages |
|---------|-------|
| **Home** | overview, quick_start |
| **Getting Started** | requirements, installation, bottle_and_game_install, running_the_game |
| **User Guide** | graphics_and_performance, gptk4_upgrade, performance_on_16gb_macs |
| **How It Works** | the_working_solution, rosetta_signal_fixes, dwproton_ace_patches, patch_and_script_reference |
| **Engineering Reference** | crossover_wine_architecture, building_crossover_wine, swapping_into_crossover, graphics_backends, spoofing_and_detection |
| **Troubleshooting** | troubleshooting, known_issues |
| **Development** | contributing, development_setup, running_tests, test_coverage, ci_cd_pipeline, automated_deployment |
| **Project History** | executive_summary, milestone_1_results, linux_vs_macos_comparison, stage1_protector_fault, risks_and_roadmap |
| **References** | source_references |

---  

## License

- **Project tooling, scripts, documentation & patcher UI:** [GNU GPL‑3.0-or-later](LICENSE).  
- **Patches (`patches/`):** modifications to **Wine** → **LGPL‑2.1-or-later** (cannot be relicensed).  
- **`stage2-dwproton/` patches:** retain upstream authors’ rights (Dawn Winery).  
- **Built artifacts** (e.g., `FineWine Patcher.app`) bundle patched Wine modules (LGPL‑2.1) and MoltenVK (Apache‑2.0). See **[patcher-app/README.md](patcher-app/README.md)** for source‑offer details.  

---  

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** – Linux ACE/Endfield patches (stage 2).  
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** – foundation.  
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** – D3DMetal.  
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** – Vulkan‑on‑Metal (Apache‑2.0).  
- **WineHQ Bug 45083** reporters – prior art for Rosetta VMProtect issues.  

---  

## Contributing / Upstreaming

The two Rosetta signal‑handling fixes are general CrossOver‑on‑Apple‑Silicon bugs; consider reporting them to **CodeWeavers** (reference Bug 45083). Pull requests that improve build/deploy scripts, packaging, or testing on additional chips/macOS versions are welcome – see **[CONTRIBUTING.md](CONTRIBUTING.md)**.  

---  

*For support or questions, open an issue on the GitHub repository or join the project’s discussion channels.*

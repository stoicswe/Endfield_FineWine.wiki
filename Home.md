# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

---  

## Overview

**Endfield_FineWine** provides a set of **patches** to CrossOver’s (LGPL) Wine, together with scripts and documentation that let you run **Arknights: Endfield** on an Apple Silicon Mac through a **custom‑patched CrossOver Wine** environment.  

- The patches enable the game’s **anti‑cheat (ACE)** and **VMProtect/TenProtect** protections to run on macOS without modification.  
- Graphics are translated from DirectX 11/Vulkan to Apple’s **D3DMetal** via **DXMT** (`-force-d3d11`) and optional **Apple Game Porting Toolkit (GPTK4)**.  
- This is **compatibility work only** – no DRM circumvention, no in‑game advantage, and no redistribution of CrossOver, Wine, GPTK, or the game itself.  

> **⚠️ Disclaimer** – The patches are provided *as‑is*. Using them involves the usual risks of running an unsupported configuration (potential ToS violations, instability, etc.). See the [LICENSE](LICENSE) for details.  

---  

## Quick Start

### 1️⃣ Using the Patcher.app (recommended)

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
  - The release also contains `Arknights.Endfield.app.zip` – a double‑clickable launcher alias. Drop it next to the patched CrossOver app.  

2. **Run the patcher** (double‑click `Patcher.app`).  
  - It will install Apple’s **GPTK4 / D3DMetal** if you first mount the *“Evaluation environment for Windows games …”* DMG (the DMG is **not** bundled).  
  - It creates a double‑clickable `Arknights Endfield.app` that launches the Gryphline launcher via the direct Wine path (avoids the Chromium renderer crash).  

3. **Start the game**  
  - Open `Arknights Endfield.app` to install/update/play.  
  - To launch directly (once installed), run `scripts/launch-endfield.sh`.  

> **Tip:** In the launcher, set the **Graphics Backend** to **“Launch with DirectX 11”** (or add `-force-d3d11`). **Do NOT enable NVIDIA DLSS** – it causes a black screen. Use **TAAU** or **FSR3** for upscaling instead.  

### 2️⃣ Manual Build & Installation

#### Dependencies

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required – run `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (licensed) – obtain from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` • [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; ~10 min on an M4 (10‑core) or 1.5–2.5 h on a 3‑vCPU CI runner. |

#### Cloning & Building

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1️⃣ Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 2️⃣ Deploy into a copy of CrossOver and create the launcher app

./scripts/swap-into-crossover.sh

# 3️⃣ Create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 4️⃣ Run the game

open /Applications/CrossOver_Endfield_Patch.app
```yaml

Full step‑by‑step instructions, bottle configuration, and launch options are in **[docs/installation.md](docs/installation.md)**.  

---  

## Hardware Specs & Real‑World Performance

- **Tested on:** Apple **M4 Pro** (12‑core CPU, 24 GB RAM), macOS 27.0, CrossOver 26.2/26.3.  
- **Performance:** **≈120 FPS** on Max settings using **DXMT + `-force-d3d11`**, memory usage **8–12 GB**.  
- **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling; expect **~90 °C** thermals and CPU/RAM‑bound performance.  

> **Important:** **GPTK4 is not a DXMT dependency.** DXMT implements its own D3D11→Metal path; GPTK4 only affects the separate D3DMetal backend. Keep GPTK4 optional when using `CX_GRAPHICS_BACKEND=dxmt`.  

> **⚠️ Do NOT enable NVIDIA DLSS** in the graphics settings – it results in a black screen under DXMT. Use **TAAU** (or AMD FSR3) for upscaling instead.  

For a complete breakdown (per‑chip FPS targets, thermal behaviour, swap pressure, optimisation tips) see **[docs/performance.md](docs/performance.md)**.  

---  

## Navigation

- **Home** – *You are here*  
- **Getting Started** – [requirements](#requirements) • [installation](#installation) • [bottle_and_game_install](#bottle_and_game_install) • [running_the_game](#running_the_game)  
- **User Guide** – [graphics_and_performance](#graphics_and_performance) • [gptk4_upgrade](#gptk4_upgrade) • [performance_on_16gb_macs](#performance_on_16gb_macs)  
- **How It Works** – [the_working_solution](#the_working_solution) • [rosetta_signal_fixes](#rosetta_signal_fixes) • [dwproton_ace_patches](#dwproton_ace_patches) • [patch_and_script_reference](#patch_and_script_reference)  
- **Engineering Reference** – [crossover_wine_architecture](#crossover_wine_architecture) • [building_crossover_wine](#building_crossover_wine) • [swapping_into_crossover](#swapping_into_crossover) • [graphics_backends](#graphics_backends) • [spoofing_and_detection](#spoofing_and_detection)  
- **Troubleshooting** – [troubleshooting](#troubleshooting) • [known_issues](#known_issues)  
- **Development** – [contributing](#contributing) • [development_setup](#development_setup) • [running_tests](#running_tests) • [test_coverage](#test_coverage) • [ci_cd_pipeline](#ci_cd_pipeline) • [automated_deployment](#automated_deployment)  
- **Project History** – [executive_summary](#executive_summary) • [milestone_1_results](#milestone_1_results) • [linux_vs_macos_comparison](#linux_vs_macos_comparison) • [stage1_protector_fault](#stage1_protector_fault) • [risks_and_roadmap](#risks_and_roadmap)  
- **References** – [source_references](#source_references)  

---  

## Requirements

1. **Mac** – Apple Silicon (M‑series). Intel Macs are **not** supported.  
2. **macOS** – Version 15 (Sequoia) or newer; tested on 27.0 and 26.5.  
3. **Rosetta 2** – mandatory for Intel‑only binaries; install via `softwareupdate --install-rosetta --agree-to-license`.  
4. **CrossOver** – licensed version **26.3** (or newer) from CodeWeavers.  
5. **Xcode Command Line Tools** – `xcode-select --install`.  
6. **Homebrew** – optional but recommended for dependency management.  

---  

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT License.  
- **Patches (`patches/`):** modifications to Wine → **LGPL‑2.1‑or‑later**. The upstream `dw-proton` patches retain their original licensing.  
- **Built artifacts** (e.g., `FineWine Patcher.app`) bundle patched Wine modules (LGPL) and MoltenVK (Apache‑2.0). See `patcher-app/README.md` for source‑offer details.  

---  

## Credits

- **dw‑proton / Dawn Winery** – original ACE/Endfield patches that formed the basis of this work.  
- **CodeWeavers CrossOver** and the **Wine** project – foundation of the compatibility layer.  
- **Apple Game Porting Toolkit** – provides D3DMetal.  
- **Khronos Group MoltenVK** – Vulkan‑on‑Metal implementation (Apache‑2.0).  
- **Bug 45083** reporters – prior art that highlighted the Rosetta VMProtect issue.  

---  

## Contact / Support

For questions, bug reports, or contribution inquiries, please open an **Issue** on the GitHub repository or reach out via the project’s Discord channel (link in the repository’s README).  

---  

*Welcome to Endfield_FineWine – where Arknights: Endfield meets native‑like performance on Apple Silicon!*

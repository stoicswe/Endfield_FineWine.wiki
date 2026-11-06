# Endfield_FineWine — Home

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> [!WARNING]
> These patches for Crossover are provided **as‑is**. While the patches do allow the Endfield anti‑cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.  
> Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

## Overview

**Endfield_FineWine** lets you run **Arknights: Endfield** on Apple Silicon Macs through a custom‑patched CrossOver Wine. It provides the necessary compatibility edits to bring the game to a near‑native macOS gaming experience, using the **dw‑Proton** patches as a foundation for VMProtect/TenProtect armor, the ACE anti‑cheat, and rendering commands.  

> **What this is:** a set of **patches** to CrossOver’s (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game — you bring your own licensed copies of each.

## Key Features

- **Patched Wine** with dw‑Proton anti‑cheat backports and Rosetta‑2 bug fixes.  
- **Two graphics backends**: **DXMT** (D3D11→Metal) and **GPTK4/D3DMetal** (native Metal path).  
- **Optimized for Apple Silicon** (M4 Pro tested at 120 FPS on Max settings, DXMT + `-force-d3d11`).  
- **Full engineering write‑up** of how the previously “impossible” setup was discovered.  
- **Automated patcher** for a one‑click fresh install (creates patched CrossOver, bottle, and Gryphline launcher).  
- **Manual build scripts** for an auditable, reproducible deployment.  

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re‑create them from the patched copy.

### Using the Patcher.app
1. Download the latest patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run the patcher → **Create Patched Copy…** (produces a standalone patched CrossOver).  
3. Choose **Automated Setup…** → follow the wizard:
   - Creates the patched CrossOver.  
   - Optionally installs Apple’s GPTK4 / D3DMetal 4 (you supply the DMG).  
   - Asks you to download the Gryphline installer.  
   - Reviews bottle settings (Windows 11 64‑bit, D3DMetal, MetalFX/DLSS, MSync by default).  
   - Creates the bottle in the patched app and starts the installer.  

Once installed, launch the Gryphline launcher **with DirectX 11** (see [docs/installation.md](docs/installation.md#5-run-the-game)).  

### Manual Build & Install (for advanced users)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1️⃣ build the patched Wine
./scripts/swap-into-crossover.sh     # 2️⃣ deploy into a copy of CrossOver → /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # 3️⃣ create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
open /Applications/CrossOver_Endfield_Patch.app   # 4️⃣ run the game (NOT the stock CrossOver)
```

Full requirements, a manual auditable deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## 📚 Table of Contents

Below is a quick navigation to every major wiki section. Click any link to jump straight to that page.

### Home
- [Overview](docs/overview.md)  
- [Quick Start](docs/quick_start.md)

### Getting Started
- [Requirements](docs/requirements.md)  
- [Installation](docs/installation.md)  
- [Bottle & Game Install](docs/bottle_and_game_install.md)  
- [Running the Game](docs/running_the_game.md)

### User Guide
- [Graphics & Performance](docs/graphics_and_performance.md)  
- [GPTK4 Upgrade](docs/gptk4_upgrade.md)  
- [Performance on 16 GB Macs](docs/performance_on_16gb_macs.md)

### How It Works
- [The Working Solution](docs/the_working_solution.md)  
- [Rosetta Signal Fixes](docs/rosetta_signal_fixes.md)  
- [dw‑Proton ACE Patches](docs/dwproton_ace_patches.md)  
- [Patch & Script Reference](docs/patch_and_script_reference.md)

### Engineering Reference
- [CrossOver Wine Architecture](docs/crossover_wine_architecture.md)  
- [Building CrossOver Wine](docs/building_crossover_wine.md)  
- [Swapping Into CrossOver](docs/swapping_into_crossover.md)  
- [Graphics Backends](docs/graphics_backends.md)  
- [Spoofing & Detection](docs/spoofing_and_detection.md)

### Troubleshooting
- [Troubleshooting](docs/troubleshooting.md)  
- [Known Issues](docs/known_issues.md)

### Development
- [Contributing](docs/contributing.md)  
- [Development Setup](docs/development_setup.md)  
- [Running Tests](docs/running_tests.md)  
- [Test Coverage](docs/test_coverage.md)  
- [CI/CD Pipeline](docs/ci_cd_pipeline.md)  
- [Automated Deployment](docs/automated_deployment.md)

### Project History
- [Executive Summary](docs/executive_summary.md)  
- [Milestone 1 Results](docs/milestone_1_results.md)  
- [Linux vs macOS Comparison](docs/linux_vs_macos_comparison.md)  
- [Stage1 Protector Fault](docs/stage1_protector_fault.md)  
- [Risks & Roadmap](docs/risks_and_roadmap.md)

### References
- [Source References](docs/source_references.md)

---

## Technical Architecture (Under the Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep‑dive, including:

- **Two novel Rosetta 2 CPU bug fixes** (multi‑byte `0F 1F` NOP exception loops & privileged `mov cr3` opcode classification).  
- **dw‑Proton anti‑cheat port** (17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, high‑resolution QPC timing loops).  
- **Surgical module swap & dynamic linking** (why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected for D3DMetal).  
- **Graphics translation mechanics** (DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering).  

Complete subsystem research and milestone reports are available in **[docs/](docs/)**.

---

## Hardware Specs & Real‑World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12‑core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.  

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.  

> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3’s bundled DXMT 0.80 has an NGX resource‑parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See **[DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-p‑patched‑builds)**.

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per‑chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL‑3.0‑or‑later](LICENSE).  
- **Patches (`patches/`):** modifications to **Wine**, so they remain **LGPL‑2.1‑or‑later** (Wine's license). The `stage2‑dwproton/` patches originate from the **dw‑proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).  
- This repo’s **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g., `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL‑2.1‑or‑later**) and MoltenVK (**Apache‑2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding‑source offer.

---

## Credits

- **[dw‑proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.  
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.  
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.  
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan‑on‑Metal layer (Apache‑2.0); bundled patched in the patcher app.  
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

---

## Contributing / Upstreaming

The two Rosetta signal‑handling fixes are general CrossOver‑on‑Apple‑Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g., a CXPatcher‑style overlay), and testing on more chips/macOS versions are welcome — see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

---

## Project Website & Support

- **Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  
- **Issues & Discussions:** Use the GitHub
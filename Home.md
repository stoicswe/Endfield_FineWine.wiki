# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

[![Watch on YouTube](https://img.youtube.com/vi/baokvOArBKc/0.jpg)](https://www.youtube.com/watch?v=baokvOArBKc)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project aims to provide the necessary compatibility edits needed to bring Arknights: Endfield to a near-native macOS gaming experience. Patches by the `DW-Proton` project have been used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS. This project does **NOT** bypass anticheat, but rather adjusts the crossover env to allow for Endfield's anticheat services to run uninterrupted. Additionally, we aim to optimize the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write-up of how it was found.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

- [Endfield_FineWine — Arknights: Endfield on Apple Silicon](#endfield_finewine---arknights-endfield-on-apple-silicon)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Quick Start](#quick-start)
    - [Using the Patcher.app](#using-the-patcherapp)
    - [Manual Build and Installation](#manual-build-and-installation)
  - [Technical Architecture](#technical-architecture-under-the-hood)
  - [Hardware Specs & Real-World Performance](#hardware-specs--real-world-performance)
  - [License](#license)
  - [Credits](#credits)
  - [Contributing](#contributing--upstreaming)

---

## Overview

This project provides compatibility patches for running **Arknights: Endfield** on Apple Silicon Macs using CrossOver Wine. The patches enable:

- ✅ ACE anti-cheat operation on macOS
- ✅ VMProtect/TenProtect armor compatibility
- ✅ DirectX 11 to Metal translation via DXMT
- ✅ Near-native performance on supported hardware

**Key Features:**
- Custom-patched CrossOver Wine with Rosetta 2 fixes
- DW-Proton ACE/anti-cheat compatibility layer
- Optimized D3D11→Metal translation
- Automated build and deployment scripts
- Full engineering documentation

---

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Releases (and nightlies) also ship **`Arknights.Endfield.app.zip`** — the double-clickable launcher alias — which you can drop next to the patched app.

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

It also drops a **double-clickable `Arknights Endfield.app`** next to the patched CrossOver that **opens the Gryphline launcher** through the *direct* wine path — that path stays up where the CrossOver GUI's *Start* button crashes the launcher's Chromium renderer ([docs/15](docs/project-information/15-launcher-qtwebengine-crash.md)). Use it to install/update/play. To start the game **directly** (once installed), use `scripts/launch-endfield.sh`.

### Manual Build and Installation

#### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

# …and create a double-clickable "Arknights Endfield.app" launcher

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

# DLSS needs the DXMT NGX fix; see the compatibility note above.

```text

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:
- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, **calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes**, and ships an `lsass.exe` stub (see [docs/14](docs/project-information/14-ace-core-regression.md)).
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.
- Complete subsystem research and milestone reports in [docs/](docs/).

---

## Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM. ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK and the game from their own sources, under their own licenses.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

---

## Contributing / upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Navigation

### [Home](README.md)

### Getting Started

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [Bottle and Game Install](docs/bottle_and_game_install.md)
- [Running the Game](docs/running_the_game.md)

### User Guide

- [Graphics and Performance](docs/graphics_and_performance.md)
- [GPTK4 Upgrade](docs/gptk4_upgrade.md)
- [Performance on 16GB Macs](docs/performance_on_16gb_macs.md)

### How It Works

- [The Working Solution](docs/the_working_solution.md)
- [Rosetta Signal Fixes](docs/rosetta_signal_fixes.md)
- [DW-Proton ACE Patches](docs/dwproton_ace_patches.md)
- [Patch and Script Reference](docs/patch_and_script_reference.md)

### Engineering Reference

- [CrossOver Wine Architecture](docs/crossover_wine_architecture.md)
- [Building CrossOver Wine](docs/building_crossover_wine.md)
- [Swapping into CrossOver](docs/swapping_into_crossover.md)
- [Graphics Backends](docs/graphics_backends.md)
- [Spoofing and Detection](docs/spoofing_and_detection.md)

### Troubleshooting

- [Troubleshooting](docs/troubleshooting.md)
- [Known Issues](docs/known_issues.md)

### Development

- [Contributing](CONTRIBUTING.md)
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
- [Risks and Roadmap](docs/risks_and_roadmap.md)

### References

- [Source References](docs/source_references.md)

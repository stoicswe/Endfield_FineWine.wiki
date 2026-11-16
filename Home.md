# Endfield_FineWine

**Run *Arknights: Endfield* on Apple Silicon through a custom-patched CrossOver Wine.**

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> [!WARNING]
> These CrossOver patches are provided **as-is**. While they allow Endfield's anti-cheat to operate on macOS much as it does on Windows, using this tool is your choice and you accept the associated risks. Running the game in an unsupported configuration may violate its Terms of Service. See [LICENSE](LICENSE).

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Quick Start](#quick-start)
  - [Requirements](#requirements)
  - [Using the Patcher.app](#using-the-patcherapp)
  - [Manual Build and Installation](#manual-build-and-installation)
- [Hardware & Performance at a Glance](#hardware--performance-at-a-glance)
- [Wiki Navigation](#wiki-navigation)
- [License](#license)
- [Credits](#credits)
- [Contributing](#contributing)
- [Support](#support)

---

## Overview

CodeWeavers rated Endfield *"Installs, Will Not Run"*, and the community consensus was that CrossOver + Endfield was impossible. This repository is the **first known working setup**, along with the full engineering write-up of how it was found.

Endfield_FineWine provides the compatibility edits needed to bring *Arknights: Endfield* to a near-native macOS gaming experience on Apple Silicon. Patches from the **dw-proton** project form the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.

> [!NOTE]
> This project does **not** bypass anti-cheat. It adjusts the CrossOver environment so Endfield's anti-cheat services can run uninterrupted. We additionally aim to optimize the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

**What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

**Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Key Features

| Feature | Details |
|---|---|
| **Patched CrossOver Wine** | Surgical module swap of only 3 Wine modules, with `@loader_path/../../../lib64` rpath injection so D3DMetal can load. |
| **ACE anti-cheat support** | 17 `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops ported from dw-proton. |
| **ACE-CORE (late-2026) support** | 7 additional `ntoskrnl.exe` imports, `DriverInit` called with kernel return-address bits so ACE-CORE's entry check passes, plus an `lsass.exe` stub. |
| **Two novel Rosetta 2 CPU bug fixes** | Skips multi-byte `0F 1F` NOP exception loops and fixes privileged `mov cr3` opcode classification in `signal_x86_64.c`. |
| **DXMT graphics backend** | DXMT's own D3D11→Metal implementation (`CX_GRAPHICS_BACKEND=dxmt`), independent of GPTK4/D3DMetal. |
| **DLSS / MetalFX upscaling** | Available on DXMT builds carrying the NGX fix (see the [DLSS compatibility note](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds)). |
| **One-click Patcher.app** | GUI patcher with *Create Patched Copy…* and *Automated Setup…* flows, including optional GPTK4 installation. |
| **Auditable build pipeline** | Terminal dashboard with live progress, per-step logs in `build/*.log`, and CI/nightly automation. |

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Requirements

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; ~10 min build on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

➜ Full prerequisites and an auditable manual deployment: **[Installation](installation)**

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

- **Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
- **Automated Setup…** does the whole fresh install from the CrossOver selected on the main page: it creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app, and starts the installer.

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11** ([Running the Game](running_the_game)). Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not** a supported way to use FineWine; it remains available for reference and can stop at a black window on recent game builds.

### Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```html

Additional notes for step 4:

- GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend.
- Set the bottle backend to DXMT (`CX_GRAPHICS_BACKEND=dxmt`).
- In the launcher, use the dropdown next to **Start** → **Launch with DirectX 11**, or add the `-force-d3d11` flag.
- Stock DXMT: use **TAAU** or **FSR3**. DLSS needs the DXMT NGX fix.

> [!TIP]
> The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

---

## Hardware & Performance at a Glance

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, with ~8–12 GB RAM usage.

> [!CAUTION]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

- ➜ Per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips: **[Graphics & Performance](graphics_and_performance)**
- ➜ 16 GB configurations: **[Performance on 16 GB Macs](performance_on_16gb_macs)**
- ➜ Full breakdown: [`docs/performance.md`](docs/performance.md)

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

---

## Wiki Navigation

### 🏠 Home

- [Overview](overview) — what the project is and what it is not
- [Quick Start](quick_start) — the shortest path to a running game

### 🚀 Getting Started

- [Requirements](requirements) — hardware, macOS, CrossOver, and toolchain prerequisites
- [Installation](installation) — full requirements, manual deployment, and launch options
- [Bottle & Game Install](bottle_and_game_install) — creating the bottle and installing the Gryphline launcher
- [Running the Game](running_the_game) — launch options and the supported DirectX 11 path

### 🎮 User Guide

- [Graphics & Performance](graphics_and_performance) — backends, upscaling, and per-chip FPS targets
- [GPTK4 Upgrade](gptk4_upgrade) — installing Apple's D3DMetal 4 and when it matters
- [Performance on 16 GB Macs](performance_on_16gb_macs) — tuning for lower-memory machines

### 🔧 How It Works

- [The Working Solution](the_working_solution) — the end-to-end picture of what makes Endfield run
- [Rosetta Signal Fixes](rosetta_signal_fixes) — the two general CrossOver-on-Apple-Silicon CPU bug fixes
- [dw-proton ACE Patches](dwproton_ace_patches) — kernel backports, dispatcher spoofing, and QPC timing
- [Patch & Script Reference](patch_and_script_reference) — every patch stage and script explained

### 🏗️ Engineering Reference

- [CrossOver/Wine Architecture](crossover_wine_architecture) — how the pieces fit together
- [Building CrossOver Wine](building_crossover_wine) — the build pipeline in detail
- [Swapping into CrossOver](swapping_into_crossover) — the surgical module swap and rpath injection
- [Graphics Backends](graphics_backends) — DXMT vs. D3DMetal, and how translation works
- [Spoofing & Detection](spoofing_and_detection) — anti-cheat interaction and detection surface

### 🩺 Troubleshooting

- [Troubleshooting](troubleshooting) — common failures and fixes
- [Known Issues](known_issues) — tracked limitations and workarounds

### 💻 Development

- [Contributing](contributing) — how to propose changes
- [Development Setup](development_setup) — local environment and workflow
- [Running Tests](running_tests) — test commands and expectations
- [Test Coverage](test_coverage) — what is and isn't covered
- [CI/CD Pipeline](ci_cd_pipeline) — build, nightly, and wiki workflows
- [Automated Deployment](automated_deployment) — release and patcher packaging

### 📜 Project History

- [Executive Summary](executive_summary) — the findings in brief
- [Milestone 1 Results](milestone_1_results) — the first working milestone
- [Linux vs. macOS Comparison](linux_vs_macos_comparison) — where the two platforms diverge
- [Stage 1 Protector Fault](stage1_protector_fault) — the VMProtect/TenProtect investigation
- [Risks & Roadmap](risks_and_roadmap) — known risks and planned work

### 📚 References

- [Source References](source_references) — upstream projects, bugs, and prior art

---

## License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they remain **LGPL-2.1-or-later** (Wine's license) and cannot be relicensed by this project. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK, and the game from their own sources, under their own licenses.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) and [Contributing](contributing).

---

## Support

| Resource | Link |
|---|---|
| **Source code** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases (patcher downloads)** | [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Project website** | [endfield-f

# Endfield_FineWine

**Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine.**

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app) · **Releases:** [github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases)

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

---

## Table of Contents

| Section | Pages |
|---|---|
| [🏠 Home](#-home) | [Overview](overview) · [Quick Start](quick_start) |
| [🚀 Getting Started](#-getting-started) | [Requirements](requirements) · [Installation](installation) · [Bottle & Game Install](bottle_and_game_install) · [Running the Game](running_the_game) |
| [🎮 User Guide](#-user-guide) | [Graphics & Performance](graphics_and_performance) · [GPTK4 Upgrade](gptk4_upgrade) · [Performance on 16 GB Macs](performance_on_16gb_macs) |
| [🔬 How It Works](#-how-it-works) | [The Working Solution](the_working_solution) · [Rosetta Signal Fixes](rosetta_signal_fixes) · [dw-proton ACE Patches](dwproton_ace_patches) · [Patch & Script Reference](patch_and_script_reference) |
| [⚙️ Engineering Reference](#️-engineering-reference) | [CrossOver/Wine Architecture](crossover_wine_architecture) · [Building CrossOver Wine](building_crossover_wine) · [Swapping Into CrossOver](swapping_into_crossover) · [Graphics Backends](graphics_backends) · [Spoofing & Detection](spoofing_and_detection) |
| [🛠️ Troubleshooting](#️-troubleshooting) | [Troubleshooting](troubleshooting) · [Known Issues](known_issues) |
| [👩‍💻 Development](#-development) | [Contributing](contributing) · [Development Setup](development_setup) · [Running Tests](running_tests) · [Test Coverage](test_coverage) · [CI/CD Pipeline](ci_cd_pipeline) · [Automated Deployment](automated_deployment) |
| [📜 Project History](#-project-history) | [Executive Summary](executive_summary) · [Milestone 1 Results](milestone_1_results) · [Linux vs macOS Comparison](linux_vs_macos_comparison) · [Stage 1 Protector Fault](stage1_protector_fault) · [Risks & Roadmap](risks_and_roadmap) |
| [📚 References](#-references) | [Source References](source_references) |

---

## 🏠 Home

### Overview

**Endfield_FineWine** provides the compatibility edits needed to bring *Arknights: Endfield* to a near-native macOS gaming experience on Apple Silicon. Patches from the [`DW-Proton`](https://dawn.wine/) project form the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.

This project does **not** bypass anti-cheat. Instead, it adjusts the CrossOver environment so Endfield's anti-cheat services can run uninterrupted. Additionally, it aims to optimize the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This repository is the **first known working setup**, plus the full engineering write-up of how it was found.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### Key Features

| Feature | Description |
|---|---|
| 🧩 **Patched CrossOver Wine** | A surgical three-module swap into a copy of CrossOver, leaving the stock app untouched. |
| 🛡️ **ACE Anti-Cheat Compatibility** | 17 `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. |
| 🐞 **Two Novel Rosetta 2 Fixes** | Skips multi-byte `0F 1F` NOP exception loops and corrects privileged `mov cr3` opcode classification in `signal_x86_64.c`. |
| 🎨 **DXMT / D3DMetal Rendering** | `-force-d3d11` on DXMT for a native D3D11→Metal path; optional GPTK4/D3DMetal backend. |
| 🖥️ **One-Click Patcher.app** | Create a patched copy, run automated setup, and optionally install Apple's GPTK4 from a DMG you supply. |
| 📊 **Live Build Dashboard** | Build scripts render a step checklist, progress bars, and a scrolling log tail in the terminal. |
| 📈 **120 FPS on Max Settings** | Measured on an M4 Pro (12-core, 24 GB) at ~8–12 GB RAM. |

### Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

> [!CAUTION]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

➜ See [Graphics & Performance](graphics_and_performance) for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See [DLSS compatibility](graphics_backends#dlss-under-dxmt-stock-and-patched-builds).

---

## 🚀 Getting Started

### Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

#### Option A — Using Patcher.app (recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

- **Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
- **Automated Setup…** does the whole fresh install from the CrossOver selected on the main page:
  1. Creates the patched copy.
  2. Optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled).
  3. Asks you to download the Gryphline installer.
  4. Lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default).
  5. Creates the bottle in the patched app and starts the installer.

The patcher can install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11** (see [Running the Game](running_the_game)).

> [!NOTE]
> Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not** a supported way to use FineWine. It stays available for reference and can stop at a black window on recent game builds.

#### Option B — Manual Build and Installation

**Dependencies**

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

**Clone and build locally**

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

# DLSS needs the DXMT NGX fix; see the compatibility note above.

```python

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

**Next steps:** [Requirements](requirements) → [Installation](installation) → [Bottle & Game Install](bottle_and_game_install) → [Running the Game](running_the_game)

---

## 🎮 User Guide

Everything you need to tune the experience after the game is running.

- **[Graphics & Performance](graphics_and_performance)** — backend selection, DXMT vs D3DMetal, per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.
- **[GPTK4 Upgrade](gptk4_upgrade)** — installing Apple's Game Porting Toolkit 4 / D3DMetal 4 from a DMG you supply, and when it actually helps.
- **[Performance on 16 GB Macs](performance_on_16gb_macs)** — memory pressure, swap behaviour, and settings that keep 16 GB machines playable.

---

## 🔬 How It Works

Curious about how this works under the hood without cluttering up the setup guide? Start here.

- **[The Working Solution](the_working_solution)** — the end-to-end story of what actually made Endfield run.
- **[Rosetta Signal Fixes](rosetta_signal_fixes)** — the two novel Rosetta 2 CPU bug fixes: skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **[dw-proton ACE Patches](dwproton_ace_patches)** — the anti-cheat port: 17 `ntoskrnl.exe` kernel backports, the `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, **calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes**, and ships an `lsass.exe` stub (see [Stage 1 Protector Fault](stage1_protector_fault)).
- **[Patch & Script Reference](patch_and_script_reference)** — every patch, script, and flag in one place.

---

## ⚙️ Engineering Reference

Deep dives for anyone building, auditing, or extending the project.

- **[CrossOver/Wine Architecture](crossover_wine_architecture)** — how CrossOver's Wine tree is laid out and where the patches land.
- **[Building CrossOver Wine](building_crossover_wine)** — the full build pipeline: deps → fetch → patch → configure → build.
- **[Swapping Into CrossOver](swapping_into_crossover)** — why only **3 Wine modules** are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **[Graphics Backends](graphics_backends)** — DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.
- **[Spoofing & Detection](spoofing_and_detection)** — what the anti-cheat observes, what the patches adjust, and the boundaries

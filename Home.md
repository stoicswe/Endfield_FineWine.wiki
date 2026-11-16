# Endfield_FineWine

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Run Arknights: Endfield on an Apple Silicon Mac through a custom-patched CrossOver Wine.**

This project provides the compatibility patches needed to bring *Arknights: Endfield* to a near-native macOS gaming experience. Patches from the [`DW-Proton`](https://dawn.wine/) project form the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

> [!NOTE]
> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Quick Start](#quick-start)
- [Hardware & Performance](#hardware--performance)
- [How It Works](#how-it-works)
- [Wiki Navigation](#wiki-navigation)
  - [Home](#home)
  - [Getting Started](#getting-started)
  - [User Guide](#user-guide)
  - [How It Works](#how-it-works-1)
  - [Engineering Reference](#engineering-reference)
  - [Troubleshooting](#troubleshooting)
  - [Development](#development)
  - [Project History](#project-history)
  - [References](#references)
- [Support & Community](#support--community)
- [License](#license)
- [Credits](#credits)
- [Contributing](#contributing)

---

## Overview

CodeWeavers rated Endfield *"Installs, Will Not Run"*, and the community consensus was that CrossOver + Endfield was impossible. **This repository is the first known working setup**, plus the full engineering write-up of how it was found.

The project does **not** bypass anti-cheat. Instead, it adjusts the CrossOver environment so that Endfield's anti-cheat services can run uninterrupted. Additionally, the project aims to optimize the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

---

## Key Features

| Feature | Description |
|---|---|
| **Patched CrossOver Wine** | A build pipeline that applies the Endfield compatibility patches to CrossOver's Wine and deploys them into a separate app bundle. |
| **ACE Anti-Cheat Compatibility** | Ports the `dw-proton` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops so ACE runs as it does on Windows. |
| **ACE-CORE Driver Support** | Adds the 7 new `ntoskrnl.exe` imports requested by late-2026 `ACE-CORE*.sys`, calls `DriverInit` with kernel return-address bits, and ships an `lsass.exe` stub. |
| **Rosetta 2 Bug Fixes** | Two novel fixes: skipping multi-byte `0F 1F` NOP exception loops and correcting privileged `mov cr3` opcode classification in `signal_x86_64.c`. |
| **DXMT / D3DMetal Rendering** | DXMT (`-force-d3d11`) provides its own D3D11→Metal path; GPTK4/D3DMetal is an optional, separate backend. |
| **One-Click Patcher.app** | A GUI that creates the patched CrossOver copy, optionally installs GPTK4, and runs the full automated fresh-install flow. |
| **Live Build Dashboard** | Build scripts render a terminal dashboard with step checklists, progress bars, and per-step log tails. |

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

- **Create Patched Copy…** — produces the patched CrossOver on its own, with a progress window.
- **Automated Setup…** — performs the whole fresh install from the CrossOver selected on the main page:
  1. Creates the patched copy.
  2. Optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled).
  3. Asks you to download the Gryphline installer.
  4. Lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default).
  5. Creates the bottle in the patched app and starts the installer.

The patcher can install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11** (see [Running the Game](running_the_game)). Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not** a supported way to use FineWine; it remains available for reference and can stop at a black window on recent game builds.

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

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

# DLSS needs the DXMT NGX fix; see the compatibility note below.

```python

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: see [Installation](installation).

---

## Hardware & Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

> [!CAUTION]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

➜ See [Graphics & Performance](graphics_and_performance) for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips. For 16 GB machines, see [Performance on 16 GB Macs](performance_on_16gb_macs).

---

## How It Works

Curious about how this works under the hood without cluttering up the setup guide? Start with [The Working Solution](the_working_solution), then dive deeper:

- **Two novel Rosetta 2 CPU bug fixes** — skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`. See [Rosetta Signal Fixes](rosetta_signal_fixes).
- **dw-proton anti-cheat port** — 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, **calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes**, and ships an `lsass.exe` stub. See [dw-proton ACE Patches](dwproton_ace_patches).
- **Surgical module swap & dynamic linking** — why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load. See [Swapping into CrossOver](swapping_into_crossover).
- **Graphics translation mechanics** — DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering. See [Graphics Backends](graphics_backends).

Complete subsystem research and milestone reports live in the [Project History](#project-history) section.

---

## Wiki Navigation

### Home

| Page | Description |
|---|---|
| [Overview](overview) | What Endfield_FineWine is, what it is not, and who it is for. |
| [Quick Start](quick_start) | The fastest path from zero to a running game. |

### Getting Started

| Page | Description |
|---|---|
| [Requirements](requirements) | Hardware, macOS version, CrossOver, and toolchain prerequisites. |
| [Installation](installation) | Full install guide, including manual (auditable) deployment. |
| [Bottle & Game Install](bottle_and_game_install) | Creating the bottle and installing the Gryphline launcher. |
| [Running the Game](running_the_game) | Launch options, `-force-d3d11`, and backend selection. |

### User Guide

| Page | Description |
|---|---|
| [Graphics & Performance](graphics_and_performance) | Backends, FPS targets, thermals, and optimisation tips. |
| [GPTK4 Upgrade](gptk4_upgrade) | Installing Apple's Game Porting Toolkit / D3DMetal 4. |
| [Performance on 16 GB Macs](performance_on_16gb_macs) | Swap pressure, memory tuning, and realistic expectations. |

### How It Works

| Page | Description |
|---|---|
| [The Working Solution](the_working_solution) | The end-to-end explanation of why this configuration works. |
| [Rosetta Signal Fixes](rosetta_signal_fixes) | The two Rosetta 2 CPU bug fixes in detail. |
| [dw-proton ACE Patches](dwproton_ace_patches) | Kernel backports, dispatcher spoofer, and ACE-CORE support. |
| [Patch & Script Reference](patch_and_script_reference) | Every patch and script, what it does, and when to use it. |

### Engineering Reference

| Page | Description |
|---|---|
| [CrossOver Wine Architecture](crossover_wine_architecture) | How CrossOver's Wine layout differs from upstream Wine. |
| [Building CrossOver Wine](building_crossover_wine) | The build pipeline, step by step. |
| [Swapping into CrossOver](swapping_into_crossover) | Module swap strategy and rpath injection. |
| [Graphics Backends](graphics_backends) | DXMT vs. D3DMetal vs. MoltenVK, and how they interact. |
| [Spoofing & Detection](spoofing_and_detection) | What is spoofed, why, and the detection surface. |

### Troubleshooting

| Page | Description |
|---|---|
| [Troubleshooting](troubleshooting) | Common failures and their fixes. |
| [Known Issues](known_issues) | Current limitations and open bugs. |

### Development

| Page | Description |
|---|---|
| [Contributing](contributing) | How to contribute and what is most needed. |
| [Development Setup](development_setup) | Local environment for working on the project. |
| [Running Tests](running_tests) | Test suites and how to execute them. |
| [Test Coverage](test_coverage) | What is covered and what is not. |
| [CI/CD Pipeline](ci_cd_pipeline) | GitHub Actions workflows and build matrix. |
| [Automated Deployment](automated_deployment) | Release and nightly artifact generation. |

### Project History

| Page | Description |
|---|---|
| [Executive Summary](executive_summary) | The short version of the whole engineering

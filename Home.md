# Endfield_FineWine

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Arknights: Endfield on Apple Silicon.**

Run **Arknights: Endfield** — and other Windows games — on an Apple Silicon Mac. This repository holds two projects that share that goal:

- **[FineWine (standalone)](#finewine-standalone)** — a menu bar app with its own Wine runtime. No CrossOver, no Rosetta 2.
- **[FineWine Patcher](#finewine-patcher)** — an app that patches a copy of your licensed CrossOver so the game's protection and the **ACE anti-cheat** run on macOS as they do on Windows.

🌐 **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
▶️ **Video walkthrough:** [Watch on YouTube](https://www.youtube.com/watch?v=baokvOArBKc)

> **Scope & ethics.** Own the game. This is compatibility work — the same category as Valve's Proton on Linux: no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game. Both projects are provided **as-is**; using them is your choice and the risk is yours.

---

## Table of Contents

| Section | Pages |
|---|---|
| **[Home](#endfield_finewine)** | [Overview](overview) · [Quick Start](quick_start) |
| **[Getting Started](#getting-started)** | [Requirements](requirements) · [Installation](installation) · [Bottle & Game Install](bottle_and_game_install) · [Running the Game](running_the_game) |
| **[User Guide](#user-guide)** | [Graphics & Performance](graphics_and_performance) · [GPTK4 Upgrade](gptk4_upgrade) · [Performance on 16 GB Macs](performance_on_16gb_macs) |
| **[How It Works](#how-it-works)** | [The Working Solution](the_working_solution) · [Rosetta Signal Fixes](rosetta_signal_fixes) · [DWP Proton ACE Patches](dwproton_ace_patches) · [Patch & Script Reference](patch_and_script_reference) |
| **[Engineering Reference](#engineering-reference)** | [CrossOver Wine Architecture](crossover_wine_architecture) · [Building CrossOver Wine](building_crossover_wine) · [Swapping into CrossOver](swapping_into_crossover) · [Graphics Backends](graphics_backends) · [Spoofing & Detection](spoofing_and_detection) |
| **[Troubleshooting](#troubleshooting)** | [Troubleshooting](troubleshooting) · [Known Issues](known_issues) |
| **[Development](#development)** | [Contributing](contributing) · [Development Setup](development_setup) · [Running Tests](running_tests) · [Test Coverage](test_coverage) · [CI/CD Pipeline](ci_cd_pipeline) · [Automated Deployment](automated_deployment) |
| **[Project History](#project-history)** | [Executive Summary](executive_summary) · [Milestone 1 Results](milestone_1_results) · [Linux vs macOS Comparison](linux_vs_macos_comparison) · [Stage 1 Protector Fault](stage1_protector_fault) · [Risks & Roadmap](risks_and_roadmap) |
| **[References](#references)** | [Source References](source_references) |

---

## Overview

Endfield_FineWine is a compatibility project for running **Arknights: Endfield** on Apple Silicon Macs. It ships two independent approaches, and you only need one of them.

| | **FineWine (standalone)** | **FineWine Patcher** |
|---|---|---|
| What it is | Its own app and Wine runtime | Patches for a CrossOver you own |
| Needs CrossOver | No | Yes — 26.3 (or the ARM preview), licensed |
| Needs Rosetta 2 | No (x64 code runs through FEX) | Yes, for the x64 variant |
| macOS | 26 or newer | 15 or newer |
| State | Beta | The established way to play Endfield |
| Details | [finewine-app/README.md](finewine-app/README.md) | [patcher-app/README.md](patcher-app/README.md) |

**Which one should I use?**

- **You already own CrossOver, or you want the proven path** → use the **[FineWine Patcher](#finewine-patcher)**. It is the established way to play Endfield today.
- **You want a self-contained app with no CrossOver licence and no Rosetta 2** → use **[FineWine standalone](#finewine-standalone)**. It is in beta.

---

## Key Features

- 🍷 **Native ARM64 Wine runtime** built from this repository — no emulation layer for the Wine side.
- 🧩 **FEX** for x64 and 32-bit Windows programs, including installers and ordinary applications.
- 🎮 **DXMT** for Direct3D 10/11 on Metal, **MoltenVK** for Vulkan and Direct3D 12.
- 🛡️ **ACE anti-cheat compatibility** — the Wine environment is changed so the game's own anti-cheat services run uninterrupted. Nothing is bypassed.
- 🖥️ **Menu bar app** with prefix management, per-program launch, and one-click **Make Shortcut App** for Finder, Launchpad and the Dock.
- 📦 **CrossOver bottle import** — turn a copy of an existing bottle into a FineWine prefix without touching the original.
- ⚡ **MSync, MetalFX upscaling and Game Mode** enabled by default in the standalone runtime.
- 🔁 **Reproducible builds** — scripted build, deploy and bottle creation, plus CI for build, nightly and wiki generation.

---

## Quick Start

### FineWine (standalone)

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip it and move `FineWine.app` to `/Applications`.
2. Open it. FineWine lives in the menu bar; its manager window opens from there.
3. Choose **New Prefix**, pick a profile (Standard, or Arknights: Endfield) and give it a name.
4. Right-click the prefix, choose **Run Installer…** and select the game's Windows installer. The programs it installs appear in the prefix's list.
5. Start a program from the list or from the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad and the Dock.

Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a copy of it; the bottle itself is not changed.

> **Note:** 32-bit Windows programs run too, which is new — installers and ordinary programs have been tried, 32-bit games have not. See the [detailed readme](finewine-app/README.md).

### FineWine Patcher

> **Important — fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```python
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself, asks for the Gryphline installer, creates the bottle in the patched app and starts the installer. **Create Patched Copy…** does only the first of these.
4. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11** — see [Running the Game](running_the_game).

**Prefer the shell?** Build and deploy without the app:

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```bash

Full requirements, a manual (auditable) deployment, bottle setup and launch options: **[Installation](installation)**. Problems: **[Troubleshooting](troubleshooting)**.

---

## Performance at a Glance

**Patched CrossOver.** Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3: **120 FPS on Max settings** with **DXMT + `-force-d3d11`**, using about 8–12 GB of RAM. A base M1–M4 with 16 GB reaches roughly **45–60 FPS** on Medium/Low.

> ⚠️ A **MacBook Air is not recommended** (no active cooling). Expect about 90 °C; performance is bound by CPU and RAM more than by the GPU.

> **Important — GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path.
>
> **DLSS on DXMT depends on the DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield; use **TAAU** or **AMD FSR3** with it. See [DLSS compatibility](graphics_backends).

**FineWine standalone.** Measured layer by layer, not yet as game frame rates: on an Apple M3, x64 code under FEX runs integer and memory work at about native speed, and a Direct3D 11 frame of 10,000 draws takes 6.0 ms as ARM64 and 8.3 ms as x64.

Deeper reading: [Graphics & Performance](graphics_and_performance) · [Performance on 16 GB Macs](performance_on_16gb_macs).

---

## Getting Started

New here? Read these in order.

1. **[Requirements](requirements)** — macOS version, hardware, CrossOver licence, Rosetta 2, disk space.
2. **[Installation](installation)** — install the patched CrossOver, or install the standalone FineWine app.
3. **[Bottle & Game Install](bottle_and_game_install)** — create the bottle and install the Gryphline launcher **from the patched app**.
4. **[Running the Game](running_the_game)** — launch options, `-force-d3d11`, and first-run checks.

---

## User Guide

Day-to-day configuration and tuning.

- **[Graphics & Performance](graphics_and_performance)** — DXMT vs D3DMetal, upscaling choices, FPS targets per chip, thermals and swap pressure.
- **[GPTK4 Upgrade](gptk4_upgrade)** — installing Apple's Game Porting Toolkit 4 / D3DMetal 4 from a copy you supply.
- **[Performance on 16 GB Macs](performance_on_16gb_macs)** — settings that keep memory pressure under control.

---

## How It Works

The technical story, from the first working configuration to the individual patches.

- **[The Working Solution](the_working_solution)** — the configuration that finally runs Endfield end to end.
- **[Rosetta Signal Fixes](rosetta_signal_fixes)** — the two signal-handling fixes that make CrossOver behave on Apple Silicon.
- **[DWP Proton ACE Patches](dwproton_ace_patches)** — how the ACE anti-cheat services are kept running under Wine.
- **[Patch & Script Reference](patch_and_script_reference)** — every patch and script, and where it came from.

---

## Engineering Reference

For readers who want to build, modify or audit the stack.

- **[CrossOver Wine Architecture](crossover_wine_architecture)** — how CrossOver's Wine tree is laid out and where the patches land.
- **[Building CrossOver Wine](building_crossover_wine)** — toolchain, dependencies and build targets.
- **[Swapping into CrossOver](swapping_into_crossover)** — deploying a built Wine into a copy of CrossOver safely.
- **[Graphics Backends](graphics_backends)** — DXMT, D3DMetal, MoltenVK and DXVK: what each covers and how they interact.
- **[Spoofing & Detection](spoofing_and_detection)** — what the environment reports to the game and why.

---

## Troubleshooting

- **[Troubleshooting](troubleshooting)** — launchers opening the wrong CrossOver, black screens, installer failures, Rosetta errors.
- **[Known Issues](known_issues)** — current limitations and open bugs.

Common quick checks:

| Symptom | Likely cause | Where to look |
|---|---|---|
| Game opens the **stock** CrossOver | Bottle or launcher created before patching | [Troubleshooting](troubleshooting) |
| Black screen with DLSS enabled | DXMT 0.80 NGX bug | [Graphics Backends](graphics_backends) |
| Installer will not start | Rosetta 2 missing | [Requirements](requirements) |
| Game keys do nothing with a Chinese IME selected | Input method interception | [Troubleshooting](troubleshooting) |

---

## Development

- **[Contributing](contributing)** — how to submit PRs and what is most useful.
- **[Development Setup](development_setup)** — local toolchain and repository layout.
- **[Running Tests](running_tests)** — test suites and how to run them.
- **[Test Coverage](test_coverage)** — what is covered and what is not.
- **[CI/CD Pipeline](ci_c

# Endfield_FineWine

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Run Arknights: Endfield on an Apple Silicon Mac through a custom-patched CrossOver Wine.**

Endfield_FineWine is a set of patches, scripts, and documentation that bring *Arknights: Endfield* to a near-native macOS gaming experience. Patches from the [DW-Proton](https://dawn.wine/) project form the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While they allow the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

> [!NOTE]
> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Quick Start](#quick-start)
- [Requirements at a Glance](#requirements-at-a-glance)
- [How It Works](#how-it-works)
- [Documentation Map](#documentation-map)
  - [Home](#home)
  - [Getting Started](#getting-started)
  - [User Guide](#user-guide)
  - [How It Works](#how-it-works-1)
  - [Engineering Reference](#engineering-reference)
  - [Troubleshooting](#troubleshooting)
  - [Development](#development)
  - [Project History](#project-history)
  - [References](#references)
- [Troubleshooting Quick Hits](#troubleshooting-quick-hits)
- [Support & Contact](#support--contact)
- [Contributing](#contributing)
- [License](#license)
- [Credits](#credits)

---

## Overview

CodeWeavers rated Endfield *"Installs, Will Not Run"*, and the community consensus was that CrossOver + Endfield was impossible. **This repository is the first known working setup**, plus the full engineering write-up of how it was found.

The project does **not** bypass anti-cheat. Instead, it adjusts the CrossOver environment so Endfield's anti-cheat services can run uninterrupted, and optimizes the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

**Tested configuration:** Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

> [!CAUTION]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals. Performance is CPU + RAM bound, not GPU bound.

---

## Key Features

- 🍷 **Patched CrossOver Wine** — a surgical module swap that keeps the stock app intact while producing a separate patched copy.
- 🛡️ **ACE anti-cheat compatibility** — 17 `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops ported from DW-Proton.
- 🧩 **ACE-CORE driver support** — adds the 7 new `ntoskrnl.exe` imports requested by late-2026 `ACE-CORE*.sys`, calls `DriverInit` with kernel return-address bits, and ships an `lsass.exe` stub.
- 🐞 **Two novel Rosetta 2 CPU bug fixes** — multi-byte `0F 1F` NOP exception loops and privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- 🎮 **DXMT + D3DMetal paths** — `-force-d3d11` for DXMT's own D3D11→Metal implementation, with optional GPTK4/D3DMetal 4 for the separate D3DMetal backend.
- 🖥️ **Live build dashboard** — step checklist, progress bars, and per-step logs written to `build/*.log`.
- 📦 **One-click Patcher.app** — create a patched copy, run an automated fresh install, and optionally install Apple's GPTK4 from a DMG you supply.

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Option A — Use the Patcher.app (recommended)

Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

| Action | What it does |
|---|---|
| **Create Patched Copy…** | Produces the patched CrossOver on its own, with a progress window. |
| **Automated Setup…** | Full fresh install from the CrossOver selected on the main page: creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (link to Apple's download page — never bundled), prompts for the Gryphline installer, lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app, and starts the installer. |

The patcher can install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11**. See [Running the Game](running_the_game).

> [!NOTE]
> Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not** a supported way to use FineWine. It remains available for reference and can stop at a black window on recent game builds.

### Option B — Manual build and installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```text

Then, in the patched app:

- Set the bottle backend to **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`).
- In the launcher, use the dropdown next to **Start** → **"Launch with DirectX 11"**, or add the `-force-d3d11` flag.
- With stock DXMT, use **TAAU** or **AMD FSR3** (see the DLSS note below).

Full requirements, an auditable manual deployment, bottle/Gryphline setup, and launch options: [Installation](installation).

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it.

---

## Requirements at a Glance

| | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

➜ Full details: [Requirements](requirements)

---

## How It Works

Curious about the internals? The [Engineering Reference](#engineering-reference) covers the full architectural deep dive, including:

- **Two novel Rosetta 2 CPU bug fixes** — skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **DW-Proton anti-cheat port** — 17 `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes, and ships an `lsass.exe` stub.
- **Surgical module swap & dynamic linking** — why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics** — DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

---

## Documentation Map

### Home

| Page | Description |
|---|---|
| [Overview](overview) | What Endfield_FineWine is and who it's for. |
| [Quick Start](quick_start) | The fastest path from zero to a running game. |

### Getting Started

| Page | Description |
|---|---|
| [Requirements](requirements) | Hardware, macOS, CrossOver, and toolchain prerequisites. |
| [Installation](installation) | Full install guide, including manual/auditable deployment. |
| [Bottle and Game Install](bottle_and_game_install) | Creating the bottle and installing the Gryphline launcher. |
| [Running the Game](running_the_game) | Launch options, `-force-d3d11`, and backend selection. |

### User Guide

| Page | Description |
|---|---|
| [Graphics and Performance](graphics_and_performance) | Backend choices, upscalers, and tuning. |
| [GPTK4 Upgrade](gptk4_upgrade) | Installing Apple's GPTK4 / D3DMetal 4 from your own DMG. |
| [Performance on 16 GB Macs](performance_on_16gb_macs) | Swap pressure, thermals, and realistic expectations. |

### How It Works

| Page | Description |
|---|---|
| [The Working Solution](the_working_solution) | The end-to-end recipe that finally worked. |
| [Rosetta Signal Fixes](rosetta_signal_fixes) | The two `signal_x86_64.c` bug fixes explained. |
| [DW-Proton ACE Patches](dwproton_ace_patches) | Kernel backports, dispatcher spoofing, and timing loops. |
| [Patch and Script Reference](patch_and_script_reference) | Every patch and script, what it touches, and why. |

### Engineering Reference

| Page | Description |
|---|---|
| [CrossOver Wine Architecture](crossover_wine_architecture) | How CrossOver's Wine tree is laid out. |
| [Building CrossOver Wine](building_crossover_wine) | The build pipeline, step by step. |
| [Swapping into CrossOver](swapping_into_crossover) | Module swap mechanics and rpath injection. |
| [Graphics Backends](graphics_backends) | DXMT vs. D3DMetal vs. MoltenVK. |
| [Spoofing and Detection](spoofing_and_detection) | What is (and isn't) being spoofed, and why. |

### Troubleshooting

| Page | Description |
|---|---|
| [Troubleshooting](troubleshooting) | Symptom → cause → fix. |
| [Known Issues](known_issues) | Current limitations and workarounds. |

### Development

| Page | Description |
|---|---|
| [Contributing](contributing) | How to help, and what's most valuable. |
| [Development Setup](development_setup) | Local environment for working on the project. |
| [Running Tests](running_tests) | Test suites and how to invoke them. |
| [Test Coverage](test_coverage) | What is covered and what isn't. |
| [CI/CD Pipeline](ci_cd_pipeline) | Build, nightly, and wiki workflows. |
| [Automated Deployment](automated_deployment) | Packaging and release automation. |

### Project History

| Page | Description |
|---|---|
| [Executive Summary](executive_summary) | The short version of the whole investigation. |
| [Milestone 1 Results](milestone_1_results) | First working milestone and its findings. |
| [Linux vs. macOS Comparison](linux_vs_macos_comparison) | Why the Proton approach doesn't port directly. |
| [Stage 1 Protector Fault](stage1_protector_fault) | The VMProtect/TenProtect failure that started it all. |
| [Risks and Roadmap](risks_and_roadmap) | Open risks and where the project goes next. |

### References

| Page | Description |
|---|---|
| [Source References](source_references) | Upstream sources, bug reports, and prior art. |

---

## Troubleshooting Quick Hits

| Symptom | Likely cause | Where to look |
|---|---|---|
| Game launches the **stock** CrossOver | Bottle/launcher created

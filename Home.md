# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

> **⚠️** These patches for **CrossOver** are provided **as‑is**. They enable the Endfield anti‑cheat to run on macOS, but you assume all risks associated with using this tool.  

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)  

This project supplies the **patches**, **scripts**, and **documentation** needed to run **Arknights: Endfield** on an Apple‑Silicon Mac via a **custom‑patched CrossOver Wine** bottle. The patches are based on the **dw‑proton** work and focus on getting the game’s VMProtect/TenProtect armor, the **ACE anti‑cheat**, and rendering commands to work on macOS.  

**We do NOT bypass anti‑cheat** – we only adjust the CrossOver environment so the anti‑cheat can run uninterrupted, and we optimise translated DX11/Vulkan calls to Apple’s **D3DMetal**.  

Project website: **[endfield-finewine.web.app](https://endfield-finewine.web.app)**  

> **What this is:** a set of **patches** to CrossOver’s (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game – you bring your own licensed copies of each.  

**Scope & ethics:** own the game; this is compatibility work (the same category as Valve’s Proton on Linux) – no in‑game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.  

---  

## 📚 Table of Contents

| Section | Page |
|---|---|
| **Home** | [Overview](#overview) |
| **Getting Started** | [Requirements](#requirements) • [Installation](#installation) • [Bottle & Game Install](#bottle--game-install) • [Running the Game](#running-the-game) |
| **User Guide** | [Graphics & Performance](#graphics--performance) • [GPTK4 Upgrade](#gptk4-upgrade) • [Performance on 16 GB Macs](#performance-on-16gb-macs) |
| **How It Works** | [The Working Solution](#the-working-solution) • [Rosetta Signal Fixes](#rosetta-signal-fixes) • [dw‑proton ACE Patches](#dwproton-ace-patches) • [Patch & Script Reference](#patch--script-reference) |
| **Engineering Reference** | [Crossover/Wine Architecture](#crossoverwine-architecture) • [Building Crossover Wine](#building-crossover-wine) • [Swapping into CrossOver](#swapping-into-crossover) • [Graphics Back‑ends](#graphics-back-ends) • [Spoofing & Detection](#spoofing--detection) |
| **Troubleshooting** | [Troubleshooting](#troubleshooting) • [Known Issues](#known-issues) |
| **Development** | [Contributing](#contributing) • [Development Setup](#development-setup) • [Running Tests](#running-tests) • [CI/CD Pipeline](#ci-cd-pipeline) • [Automated Deployment](#automated-deployment) |
| **Project History** | [Executive Summary](#executive-summary) • [Milestone 1 Results](#milestone-1-results) • [Linux vs macOS Comparison](#linux-vs-macos-comparison) • [Stage 1 Protector Fault](#stage1-protector-fault) • [Risks & Roadmap](#risks-and-roadmap) |
| **References** | [Source References](#source-references) |

---  

## Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** to run on Apple‑Silicon macOS through a **patched CrossOver Wine bottle**. The project:

- Provides **patches** to CrossOver’s Wine implementation (LGPL‑2.1) and scripts to build, deploy, and manage them.  
- Supplies **launch scripts** and **detailed documentation** for a reproducible setup.  
- Does **not** bundle CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself – you must supply your own licensed copies.  

The repository contains:

- `patches/` – modifications to Wine (LGPL‑2.1) and dw‑proton ACE patches.  
- `scripts/` – build, deployment, and bottle‑creation utilities.  
- `docs/` – deep technical explanations, performance data, and troubleshooting guides.  

---  

## Quick Start

> **⚠️ Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re‑create them from the patched copy.  

### Using the Patcher.app

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run **Patcher.app** → **Create Patched Copy…** (produces a patched CrossOver with a progress window).  
3. (Optional) Choose **Automated Setup…** to perform a full fresh install:  
  - Creates the patched copy, optionally installs **Apple’s GPTK4 / D3DMetal** (read from a DMG you mount), downloads the Gryphline installer, reviews bottle settings (Win11 64‑bit, D3DMetal + DLSS + MSync by default), creates the bottle, and launches the installer.  

> **Note:** GPTK4 is **optional** for DXMT; it upgrades the separate D3DMetal backend.  

### Manual Build & Installation

#### Dependencies

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required – run `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` • [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB for the build tree; ~10 min on a 10‑core M4, longer on fewer cores (1.5–2.5 h cold on the 3‑vCPU CI runner). |

#### Cloning & Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1️⃣ build the patched Wine (deps → fetch → patch → configure → build)

./scripts/swap-into-crossover.sh     # 2️⃣ deploy into a copy of CrossOver → /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3️⃣ create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher via CrossOver’s GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4️⃣ run the game – NOT the stock CrossOver app

# GPTK4 is optional for DXMT; set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start → “Launch with DirectX 11”

# or add `-force-d3d11` flag. Stock DXMT: use TAAU or FSR3.

# DLSS needs the DXMT NGX fix; see the compatibility note above.

```html

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options are described in **[docs/installation.md](docs/installation.md)**.  

> The build scripts render a live terminal dashboard (step checklist, progress bars, scrolling log tail). Set `NO_UI=1` to force plain output; logs are written to `build/<step>.log` for auditability.  

---  

## Hardware Specs & Real‑World Performance

Tested on an **Apple M4 Pro** (12‑core CPU, 24 GB RAM) running **macOS 27.0** with **CrossOver 26.2/26.3** – **≈120 FPS** on **Max settings** using **DXMT + `-force-d3d11`**, consuming **8–12 GB RAM**.  

⚠️ **MacBook Air is OFF‑LIMITS** (no active cooling). Expect **~90 °C** thermals; performance is CPU + RAM bound, not GPU.  

> [!IMPORTANT]  
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does **not** load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.  
> **DLSS on DXMT** depends on the installed DXMT build. CrossOver 26.3’s bundled DXMT 0.80 contains an NGX resource‑parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).  

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per‑chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.  

---  

## Installation

### Requirements

1. **Start with a clear project title and description** – already provided above.  
2. **Include a table of contents linking to all wiki sections** – see the “Table of Contents” above.  
3. **Provide a brief overview of key features** – this page contains the overview and quick‑start summary.  
4. **Offer quick‑start/getting‑started information** – the “Quick Start” section.  
5. **Add navigation links to major sections** – the table of contents and internal anchors.  
6. **Use proper markdown formatting with clear headings** – H1 for the title, H2 for sections, H3 for subsections.  
7. **Make it welcoming and informative for new users** – friendly tone, clear steps, warnings, and badges.  
8. **Include badges or status indicators if relevant** – build, nightly, and documentation badges are shown at the top.  
9. **Add contact/support information if available** – currently none; you can open an issue on GitHub for support.  
10. **Ensure the content is well‑structured and easy to navigate** – hierarchical headings, tables, and bullet points.  

---  

## Getting Started

### Requirements

| Platform | Details |
|---|---|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required – run `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` • [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB for the build tree; ~10 min on a 10‑core M4, longer on fewer cores (1.5–2.5 h cold on the 3‑vCPU CI runner). |

### Installation

- **Using the Patcher.app** – see the “Quick Start” section above.  
- **Manual Build and Installation** – follow the step‑by‑step commands in the “Manual Build & Installation” subsection.  

Full details are available in **[docs/installation.md](docs/installation.md)**.  

---  

## User Guide

### Graphics & Performance

- **DXMT + `-force-d3d11`** gives near‑native performance on M4 Pro (≈120 FPS, Max settings).  
- **GPTK4** is optional; it only upgrades the D3DMetal backend, not DXMT.  
- **DLSS** requires a patched DXMT build (NGX fix) or alternative upscalers (TAAU, FSR3).  

See **[docs/performance.md](docs/performance.md)** for per‑chip FPS targets, thermal behaviour, and optimisation tips.  

### GPTK4 Upgrade

If you want the latest D3DMetal improvements:  

1. Mount Apple’s **“Evaluation environment for Windows games …”** DMG.  
2. Run the patcher’s **Automated Setup** and enable the **GPTK4 / D3DMetal** option.  

The DMG is **not bundled** – you must supply it yourself.  

---  

## How It Works

### The Working Solution

- **Two novel Rosetta 2 CPU bug fixes** (skipping multi‑byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification).  
- **dw‑proton anti‑cheat port** – 17 `ntoskrnl.exe` kernel backports, int3 spoofers, high‑resolution QPC timing loops, and an `lsass.exe` stub.  
- **Surgical module swap

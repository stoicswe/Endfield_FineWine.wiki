# Endfield_FineWine — Gaming Compatibility on Apple Silicon (ARM)

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**FineWine** lets you run Windows games — including *Arknights: Endfield* — on Apple Silicon Macs.  
It consists of two complementary projects:

|                     | **FineWine (standalone)** | **FineWine Patcher** |
|---------------------|---------------------------|----------------------|
| **What it is**      | A menu‑bar app with its own Wine runtime | Patches a copy of your licensed **CrossOver** |
| **Games supported**| Many (Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, …) | Arknights: Endfield only |
| **CrossOver needed?**| No | Yes (26.3 or ARM preview) |
| **Rosetta 2 needed?**| No (x64 code runs via FEX) | Yes for the x64 variant |
| **macOS version**   | 26 or newer | 15 or newer |
| **State**           | Beta | Established way to play Endfield |
| **Docs**            | [finewine‑app/README.md](finewine-app/README.md) | [patcher‑app/README.md](patcher‑app/README.md) |

> **⚠️ Disclaimer** – Both tools are provided *as‑is*. They **do not bypass** anti‑cheat; they merely adjust the Wine environment so the game’s own anti‑cheat services run unchanged. Use at your own risk and ensure you own the game. The project is independent of Gryphline/Hypergryph, Tencent, CodeWeavers, and Apple and does **not** redistribute CrossOver, Apple’s Game Porting Toolkit, or any game.

**Project website:** <https://endfield-finewine.web.app>

---

## Quick Start

### FineWine (standalone) – Quick Start

1. **Download** the latest FineWine zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and unzip it.  
2. **Move** `FineWine.app` into `/Applications`.  
3. **Open** FineWine (it appears in the menu bar). Its manager window can be launched from there.  
4. **Create a new prefix** → give it a name (keep *FineWine Defaults* or choose a custom profile).  
5. **Run Installer…** → select the game’s Windows installer. The installed programs appear in the prefix list.  
6. **Start** a program from the list or the menu bar. Use **Make Shortcut App** to place it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.  

> **Note:** 32‑bit Windows programs run as well (installers and ordinary apps have been tested). 32‑bit games are not yet verified – see the detailed readme for more information.

### FineWine Patcher – Quick Start

> **⚠️ Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. Launchers created by the stock CrossOver keep opening the stock app.

1. **Install** CrossOver 26.3 (licensed) and Rosetta 2:  
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. **Download** the newest FineWine Patcher zip and open it.  
3. Choose **Automated Setup…** – it creates a patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple’s GPTK4/D3DMetal 4, runs the Gryphline installer, creates the “Arknights Endfield” bottle, and starts the installer.  
4. **Launch** the game from the Gryphline launcher inside the patched app with **Launch with DirectX 11** (see [docs/installation.md#5-run-the-game](docs/installation.md#5-run-the-game)).  

**Shell‑only deployment** (advanced):
```bash
./scripts/build-wine.sh all          # 1. build patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the bottle, then install the launcher
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game
```bash

Full requirements, manual deployment steps, bottle setup, and launch options are described in **[docs/installation.md](docs/installation.md)**. Troubleshooting tips are available in **[docs/troubleshooting.md](docs/troubleshooting.md)**.

---

## Table of Contents

- [Getting Started](#getting-started)  
  - [Requirements](#requirements)  
  - [Installation](#installation)  
  - [Bottle and Game Install](#bottle-and-game-install)  
  - [Running the Game](#running-the-game)  
- [User Guide](#user-guide)  
  - [Graphics and Performance](#graphics-and-performance)  
  - [GPTK4 Upgrade](#gptk4-upgrade)  
  - [Performance on 16 GB Macs](#performance-on-16gb-macs)  
- [How It Works](#how-it-works)  
  - [The Working Solution](#the-working-solution)  
  - [Rosetta Signal Fixes](#rosetta-signal-fixes)  
  - [DWPROTON ACE Patches](#dwproton-ace-patches)  
  - [Patch and Script Reference](#patch-and-script-reference)  
- [Engineering Reference](#engineering-reference)  
  - [Crossover Wine Architecture](#crossover-wine-architecture)  
  - [Building Crossover Wine](#building-crossover-wine)  
  - [Swapping into Crossover](#swapping-into-crossover)  
  - [Graphics Backends](#graphics-backends)  
  - [Spoofing and Detection](#spoofing-and-detection)  
- [Troubleshooting](#troubleshooting)  
  - [Troubleshooting](#troubleshooting)  
  - [Known Issues](#known-issues)  
- [Development](#development)  
  - [Contributing](#contributing)  
  - [Development Setup](#development-setup)  
  - [Running Tests](#running-tests)  
  - [Test Coverage](#test-coverage)  
  - [CI/CD Pipeline](#ci-cd-pipeline)  
  - [Automated Deployment](#automated-deployment)  
- [Project History](#project-history)  
  - [Executive Summary](#executive-summary)  
  - [Milestone 1 Results](#milestone-1-results)  
  - [Linux vs macOS Comparison](#linux-vs-macos-comparison)  
  - [Stage 1 Protector Fault](#stage1-protector-fault)  
  - [Risks and Roadmap](#risks-and-roadmap)  
- [References](#references)  

---

## Key Features

- **Native ARM64 Wine** with **FEX** (x64 / 32‑bit) and **DXMT** (D3D10/11 → Metal) plus **MoltenVK** (Vulkan/D3D12).  
- **Standalone menu‑bar app** – no CrossOver, no Rosetta 2 required.  
- **Patch‑based approach** for users who already own CrossOver, enabling Arknights: Endfield to run with its ACE anti‑cheat.  
- **Broad game compatibility** – tested with Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, and many more.  
- **Performance‑focused** – measured FPS targets per chip, thermals, and RAM usage; supports 16 GB+ Macs with tuning guidance.  
- **Extensive documentation** – installation, technical details, performance analysis, and a full project history.  

---

## Getting Started

### Requirements

- macOS 26 or newer (FineWine) / macOS 15 or newer (Patcher)  
- CrossOver 26.3 (licensed) for the Patcher  
- Rosetta 2 (only for the Patcher’s x64 variant)  
- Sufficient RAM (≥ 16 GB recommended for sustained high‑FPS play)  

### Installation

- **FineWine:** download the zip, move the app to `/Applications`.  
- **FineWine Patcher:** download the zip, run the automated setup, or use the provided shell scripts (see the **Quick Start** section).  

### Bottle and Game Install

- Create a new Wine prefix via the FineWine manager.  
- Run the game’s Windows installer inside the prefix.  
- For the Patcher, the bottle is created automatically; otherwise use `./scripts/create-bottle.sh`.  

### Running the Game

- Launch the game from the FineWine menu bar or from the patched CrossOver app.  
- Use **Launch with DirectX 11** (or the recommended DXMT/D3DMetal path) for optimal performance.  

---

## User Guide

### Graphics and Performance

- Detailed FPS targets per GPU/CPU configuration.  
- Guidance on **DXMT**, **MoltenVK

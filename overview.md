# Endfield_FineWine — Overview

## Table of Contents

- [Project Introduction](#project-introduction)
- [Key Features](#key-features)
- [How It Works (High-Level Architecture)](#how-it-works-high-level-architecture)
- [System Requirements](#system-requirements)
- [Quick Start Guide](#quick-start-guide)
- [Documentation Index](#documentation-index)
- [Project Structure](#project-structure)
- [License & Ethics](#license--ethics)
- [Credits](#credits)

---

## Project Introduction

**Endfield_FineWine** is a custom-patched CrossOver Wine project that enables running **Arknights: Endfield** on Apple Silicon Macs. This was previously considered impossible — CodeWeavers rated the game *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This repository is the first known working setup.

> **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
> **Releases:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

### What This Project Is

A set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### What This Project Does

- **Defeats the VMProtect/TenProtect ("tpshell") protector layer** — two novel Rosetta 2 CPU bug fixes
- **Patches the ACE (Anti-Cheat Expert) anti-cheat** — ports dw-proton's Linux patches to macOS
- **Enables graphics rendering** — via D3DMetal / DXMT / MoltenVK translation to Metal
- **Achieves near-native performance** — 120 FPS on Max settings on M4 Pro

---

## Key Features

### 🎮 Game Compatibility

- Runs **Arknights: Endfield** on Apple Silicon Macs
- Passes ACE anti-cheat without bypassing it
- Supports DirectX 11 rendering (recommended) and Vulkan

### 🔧 Technical Innovations

| Feature | Description |
|---------|-------------|
| **Rosetta 2 NOP Fix** | Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 erroneously faults on |
| **Rosetta 2 Privileged Instruction Fix** | Correctly delivers `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3` (anti-VM probe) |
| **dw-proton Anti-Cheat Port** | 17 `ntoskrnl.exe` kernel backports + `KiUser*Dispatcher` int3 spoofer |
| **ACE-CORE Support** | Handles the late-2026 `ACE-CORE*.sys` driver regression |
| **Surgical Module Swap** | Only 3 Wine modules swapped into stock CrossOver |
| **GPTK4 Integration** | Optional upgrade to D3DMetal 4 for best performance |

### 📦 Deployment Options

- **FineWine Patcher.app** — GUI app for automated setup
- **Shell scripts** — for manual, auditable deployment
- **NotProton Integration** — run through Steam on macOS

---

## How It Works (High-Level Architecture)

### The Three-Layer Problem

Arknights: Endfield was blocked by three independent layers:

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect / TenProtect Armor"]
    Armor -->|0F 1F NOP faults| RosettaFix1["Rosetta Fix 1: NOP Skip"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hook| Spoof["int3 Dispatcher Spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe Backports"]
    Game --> Unity["Unity Renderer"]
    Unity -->|"DirectX 11"| DXMT["DXMT / D3DMetal"]
    DXMT --> Metal["Apple Silicon Metal GPU"]
```html

### The Three Swapped Modules

Instead of rebuilding the entire CrossOver app, only three core modules are surgically swapped:

| Module | Location | Contains |
|--------|----------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Translation

```javascript
Endfield (DX11 via -force-d3d11)
    → DXMT or D3DMetal (DirectX → Metal)
    → Apple Silicon GPU (Metal 3 / Metal 4)
```text

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series). Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB for the build tree |
| **Game** | Licensed Arknights: Endfield via Gryphline launcher |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling. Expect ~90°C thermals; actively cooled Macs required.

---

## Quick Start Guide

### Option A: Using the Patcher App (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** — produces the patched CrossOver
2. **Automated Setup…** — does the whole fresh install:
  - Creates the patched copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4
  - Creates the bottle (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  - Starts the Gryphline installer

### Option B: Manual Build and Installation

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# 4. Install the Gryphline launcher via CrossOver's GUI

# 5. Launch with DirectX 11 from the Gryphline launcher

```sql

### Launch Settings

Once the game is installed:
- Open the Gryphline launcher from the patched CrossOver's bottle page
- Select **Launch with DirectX 11** from the dropdown next to Start

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the launcher from the patched app.

---

## Documentation Index

### User Guides

| Document | Description |
|----------|-------------|
| [installation.md](installation.md) | Full requirements, build, deploy, bottle setup, launch, debug logging |
| [graphics-performance.md](graphics-performance.md) | DirectX 11 rule, backend selection, GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac measurements |

### Engineering Documentation

| Document | Description |
|----------|-------------|
| [13-working-solution.md](project-information/13-working-solution.md) | ✅ The complete working solution |
| [14-ace-core-regression.md](project-information/14-ace-core-regression.md) | ACE-CORE driver regression analysis |
| [10-milestone-1-results.md](project-information/10-milestone-1-results.md) | The actual failure signature captured |
| [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison |
| [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) | Stage 1 protector fault investigation |

### Subsystem Research

| Document | Description |
|----------|-------------|
| [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) | ACE anti-cheat internals |
| [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | dw-proton patch inventory |
| [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) | CrossOver Wine on macOS architecture |
| [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) | Building CrossOver Wine from source |
| [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) | Swapping modules into CrossOver |
| [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) | Graphics and GPTK overview |
| [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface |

### Mod Injection Research

| Document | Description |
|----------|-------------|
| [mod-injection/README.md](mod-injection/README.md) | XXMI/EFMI mod loading research |
| [mod-injection/07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md) | Mod → backend chain layering |

---

## Project Structure

```text
Endfield_FineWine/
├── README.md                    # Quick start and project overview
├── docs/                        # User guides and engineering docs
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   └── project-information/     # Full engineering write-up
├── patches/                     # Wine patches (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/        # Our Rosetta 2 fixes
│   │   └── stage2-dwproton/     # dw-proton anti-cheat ports
│   └── README.md
├── scripts/                     # Build, deploy, bottle, launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── README.md
├── patcher-app/                 # FineWine Patcher.app (SwiftPM)
│   └── README.md
├── mod-injection/               # XXMI/EFMI mod research
└── .github/workflows/           # CI: builds, nightly, wiki generator
```text

---

## License & Ethics

### Licensing

| Component | License |
|-----------|---------|
| Project tooling, scripts, docs, patcher UI | [GNU GPL-3.0-or-later](LICENSE) |
| Patches (`patches/`) | [LGPL-2.1-or-later](LICENSE) (Wine's license) |
| `stage2-dwproton/` patches | dw-proton upstream authors' rights |
| Built artifacts (patched Wine modules) | [LGPL-2.1-or-later](LICENSE) |
| MoltenVK (bundled) | Apache-2.0 |

### Scope & Ethics

- **Compatibility work** — same category as Valve's Proton on Linux
- **No in-game advantage**, no modified game logic, no DRM circumvention
- Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — prior art for the Rosetta VMProtect problem

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

> **⚠️ These patches for Crossover are provided as-is.** While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on windows, it is your choice to use this tool and you therefore take on the risks associated with that.

# Endfield_FineWine — Arknights: Endfield on Apple Silicon

## Overview

**Endfield_FineWine** is a comprehensive compatibility solution that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project represents the first known working setup for Endfield on macOS, combining novel Rosetta 2 bug fixes, anti-cheat patches, and graphics optimization.

> **⚠️ Important:** These patches for Crossover are provided as-is. While the patches allow Endfield's anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

## What This Project Does

This project provides:

- **Custom-patched CrossOver Wine** with anti-cheat compatibility fixes
- **Rosetta 2 bug fixes** for VMProtect/TenProtect protector layers
- **ACE anti-cheat patches** based on the dw-proton project
- **Graphics optimization** for Apple Silicon's Metal framework
- **Complete build and deployment scripts** for end-to-end setup

## Key Achievements

### 🎯 **First Working Setup**

- Previously rated *"Installs, Will Not Run"* by CodeWeavers
- Community consensus was that CrossOver + Endfield was impossible
- This repository is the **first known working setup** plus full engineering write-up

### 🔧 **Technical Innovations**

- **Two novel Rosetta 2 signal handling fixes** (multi-byte NOP exception loops and privileged instruction classification)
- **Port of dw-proton anti-cheat patches** (17 ntoskrnl.exe kernel backports, KiUserDispatcher int3 spoof)
- **Surgical module swap architecture** (only 3 Wine modules swapped, preserving CrossOver's proprietary components)

### 📊 **Performance Results**

- **120 FPS on Max settings** using DXMT + `-force-d3d11` on M4 Pro
- **~50% RAM reduction** compared to D3DMetal path
- **Viable on 16 GB Macs** with proper settings optimization

## Quick Start

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
**Automated Setup…** does the whole fresh install from the CrossOver selected on the main page: it creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app and starts the installer.

### Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```text

## Technical Architecture

### Core Components

| Component | Purpose | Location |
|-----------|---------|----------|
| **Rosetta Fixes** | Multi-byte NOP exception handling & privileged instruction classification | `dlls/ntdll/unix/signal_x86_64.c` |
| **ACE Patches** | Anti-cheat compatibility (17 ntoskrnl exports, int3 dispatcher spoof) | `patches/stage2-dwproton/` |
| **Graphics Backend** | DirectX → Metal translation (DXMT/D3DMetal) | CrossOver's `lib64/apple_gptk` |
| **Module Swap** | Surgical replacement of 3 core Wine modules | `scripts/swap-into-crossover.sh` |

### Graphics Backends Comparison

| Backend | Performance | RAM Usage | Mod Support | Recommended |
|---------|-------------|-----------|-------------|-------------|
| **DXMT** | ⭐ Best (~120 FPS) | ~8-12 GB | ✅ Full | **Recommended** |
| **D3DMetal** | 🔶 Good (~60 FPS) | ~16 GB | ✅ Full | Fallback |
| **DXVK** | ❌ Slow | ~12 GB | ❌ Limited | Not recommended |
| **Vulkan** | 🔶 Smooth | ~6 GB | ⚠️ Partial | Alternative |

## System Requirements

### Minimum Requirements

- **Mac:** Apple Silicon (M-series) — Intel not supported
- **macOS:** 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver:** 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode CLT / Homebrew:** `xcode-select --install` · [brew.sh](https://brew.sh)
- **Disk / time:** ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores

### Recommended Hardware

- **Apple M4 Pro** (MacBook Pro 12-core, 24 GB) — optimal performance
- **Apple M3 Pro/Max** — good performance, slightly lower FPS
- **Apple M4 Max (32 GB+)** — best performance on highest settings
- **⚠️ MacBook Air is OFF-LIMITS** (no active cooling)

## Performance Characteristics

### Frame Rate Targets (October 2026)

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom; D3DMetal or DXMT — **cap 60 FPS**, 1080p-class | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |

### Bottleneck Analysis

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game\'s main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

## Key Features

### 🎮 Gaming Experience

- **Endfield runs at 120 FPS** on Max settings with DXMT backend
- **Memory-efficient** (~8-12 GB vs ~16 GB with D3DMetal)
- **Compatible with mods** (EFMI/3DMigoto) when using DXMT
- **Supports all graphics settings** (DLSS, TAAU, FSR3, etc.)

### 🛡️ Anti-Cheat Compatibility

- **ACE anti-cheat fully passes** (no more "driver error 13")
- **Protector armor works** (VMProtect/TenProtect tpshell)
- **Kernel driver compatibility** (ACE-BASE.sys emulation)
- **Timing checks handled** (QPC-based NtDelayExecution)

### 🔧 Development Tools

- **Complete build scripts** with live terminal dashboard
- **Automated deployment** via Patcher.app GUI
- **Comprehensive logging** and debugging tools
- **Failure capture scripts** for troubleshooting

## Getting Started Guide

### Step 1: Choose Your Setup Method

#### Option A: Use the FineWine Patcher (Recommended)

1. Download the latest release from [releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run the Patcher.app
3. Follow the guided setup (patcher → bottle → install launcher)

#### Option B: Manual Build (For Advanced Users)

1. Clone the repository
2. Run `./scripts/build-wine.sh all`
3. Deploy with `./scripts/swap-into-crossover.sh`
4. Create bottle with `./scripts/create-bottle.sh`
5. Install Gryphline launcher manually

### Step 2: Install the Game

Once the bottle is created:
1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Log in and let the launcher download the game

### Step 3: Launch the Game

**Recommended:** Use the launcher script
```bash
./scripts/launch-endfield.sh
```bash

**Or directly:** Use Wine with DX11 flag
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Technical Documentation

For deeper technical details, refer to:

- **[docs/technical.md](docs/technical.md)** - Complete architectural deep dive
- **[docs/installation.md](docs/installation.md)** - Detailed installation guide
- **[docs/performance.md](docs/performance.md)** - Performance measurements and optimization
- **[docs/troubleshooting.md](docs/troubleshooting.md)** - Common issues and solutions

## License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE)
- **Patches (`patches/`):** Modifications to Wine, so they remain **LGPL-2.1-or-later** (Wine's license)
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game — you bring your own licensed copies of each.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Community Links

- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **GitHub Repository:** [GitHub](https://github.com/stoicswe/Endfield_FineWine)
- **Discord Community:** Join for real-time support and discussions

---

*This documentation is continuously updated. For the latest information, check the official repository and project website.*

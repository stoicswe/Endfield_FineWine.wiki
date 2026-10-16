# Endfield_FineWine — Arknights: Endfield on Apple Silicon

> **⚠️ Disclaimer:** These patches for Crossover are provided as-is. While the patches enable the Endfield anti-cheat to operate on macOS like it does on Windows, they do **not** bypass any anti-cheat systems. They are compatibility-only modifications that adjust the crossover environment to allow Endfield's anti-cheat services to run uninterrupted. This project is **not** affiliated with CodeWeavers, Tencent, Gryphline, or Apple.

---

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [Technical Architecture](#technical-architecture)
6. [Graphics & Performance](#graphics--performance)
7. [Getting Started](#getting-started)
8. [How It Works](#how-it-works)
9. [Engineering Reference](#engineering-reference)
10. [Troubleshooting](#troubleshooting)
11. [Development](#development)
12. [Project History](#project-history)
13. [License & Credits](#license--credits)

---

## Overview

**[Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)** is a custom-patched **CrossOver** Wine build designed to run **Arknights: Endfield** natively on **Apple Silicon** Macs. By applying patches derived from the **DW-Proton** project, this repository provides the necessary compatibility edits to bridge the gap between the game's VMProtect/TenProtect armor and macOS's security model.

Unlike traditional cheat tools, this project contains **no in-game advantages, no modified game logic, and no DRM circumvention**. Its sole purpose is to enable the game's built-in anti-cheat services to function smoothly within the macOS environment. Think of it as a cross-over adapter—similar in spirit to Valve's Proton on Linux—but tailored specifically for Apple Silicon.

The core improvements include:

- **VMProtect/TenProtect support** via DW-Proton's ACE anti-cheat integration
- **ACE anti-cheat** port with kernel-level backports and QPC timing loops
- **DX11 → D3DMetal optimization** leveraging Apple's Game Porting Toolkit (GPTK4)
- **Performance tuning** targeting the M-series chip ecosystem (M1, M2, M3 series)

> **Current benchmark:** On an Apple M4 Pro (MacBook Pro 12-core, 24 GB RAM), the patched version achieves **~120 FPS** on Max settings using DXMT with `-force-d3d11`, consuming 8–12 GB RAM.

For detailed benchmarks, thermal behavior, and optimization tips, see [`docs/performance.md`](docs/performance.md).

---

## Quick Start

### Using the Patcher App (Recommended)

The easiest way to get started is by downloading the latest **Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). This pre-built application includes:

- A patched version of CrossOver Wine optimized for macOS
- An optional **GPTK4/D3DMetal** bootstrap for advanced graphics paths
- A double-clickable **`Arknights.Endfield.app`** launcher that opens the Gryphline client directly through the native Wine path (bypassing the broken Chromium renderer in the stock CrossOver GUI)

To play the game once installed, simply run:

```bash
scripts/launch-endfield.sh
```bash

### Manual Build & Installation

If you prefer a local build, follow these steps:

1. **Clone the repository**
   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```bash

2. **Build the patched Wine**
   ```bash
   ./scripts/build-wine.sh all
```bash
   This fetches dependencies, applies patches, configures, and compiles the Wine binary.

3. **Deploy into CrossOver**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
   This creates a patched copy of CrossOver at `/Applications/CrossOver_Endfield_Patch.app` and generates a double-clickable `Arknights Endfield.app` launcher.

4. **Create a bottle for distribution**
   ```bash
   ./scripts/create-bottle.sh
```bash
   This produces a Win11 64-bit bottle configured with D3DMetal + DLSS + MSync support, ready to be installed alongside the Gryphline launcher via CrossOver's GUI.

5. **Launch the game**
   Open `/Applications/CrossOver_Endfield_Patch.app` and select **"Launch with DirectX 11"** (or add `-force-d3d11` to the command line). For optimal performance, set the bottle backend to `DXMT` and ensure GPTK4 is mounted before launching.

---

## Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M1/M2/M3 series) | Intel-based Macs are **not supported** |
| **macOS** | Version 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (optional on Apple Silicon) | Install via `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) | Must be a genuine license |
| **Xcode Command Line Tools** | Installed via `xcode-select --install` | Needed for compilation |
| **Disk space** | ~5 GB for build tree | Build time: ~10 min on M4 (longer on lower-core devices) |

---

## Installation

See [`docs/installation.md`](docs/installation.md) for a complete walkthrough covering:

- Detailed prerequisites and system requirements
- Step-by-step manual deployment
- Bottle creation and Gryphline integration
- Launch options and troubleshooting flags

### Summary Checklist

- [ ] CrossOver 26.3 (licensed) installed
- [ ] Xcode CLI tools installed
- [ ] All dependencies fetched (via `build-wine.sh`)
- [ ] Patched Wine compiled successfully
- [ ] Bottle created and Gryphline linked
- [ ] Launcher launched with correct graphics backend

---

## Technical Architecture

This project combines several cutting-edge techniques to achieve near-native macOS performance for a Windows game:

### Core Components

1. **DW-Proton ACE Anti-Cheat Port**  
   The heart of the solution. 17 `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops enable the game's anti-cheat to operate without interference. Additionally, the `ace-core/` set introduces seven new kernel imports that satisfy the late-2026 `ACE-CORE*.sys` driver requirements, along with an `lsass.exe` stub to pass ACE-CORE's entry-check validation.

2. **Two Novel Rosetta 2 CPU Bug Fixes**  
  - Skipping multi-byte `0F 1F` NOP exception loops that cause hangs on Apple Silicon
  - Correcting privileged `mov cr3` opcode classification in `signal_x86_64.c`

3. **DX11 → D3DMetal Translation**  
   The project uses **DXMT** (DirectX 11 to Metal) as its primary rendering backend, leveraging Apple's Game Porting Toolkit (GPTK4) for Metal acceleration. This path remains isolated from the GPTK4/D3DMetal branch—those changes affect a separate code path entirely.

4. **Module Swapping & Dynamic Linking**  
   Only three Wine modules are surgically replaced, and the `@loader_path/../../../lib64` RPath is injected so D3DMetal can locate its resources correctly.

### Subsystems

- **Subsystem Research** — Full analysis of how each component interacts with macOS security models
- **Graphics Backends** — Comparison of DXMT vs. GPTK4/D3DMetal approaches
- **Spoofing & Detection** — Mitigation strategies against potential detection vectors

For deeper dives, refer to [`docs/technical.md`](docs/technical.md).

---

## Graphics & Performance

### Performance Benchmarks

On an **Apple M4 Pro** (12-core, 24 GB RAM):

| Setting | FPS | Memory | Notes |
|---------|-----|--------|-------|
| **Max** (DXMT + `-force-d3d11`) | **~120 FPS** | 8–12 GB | Best case; requires good cooling |
| **High** (DXMT + TAAU) | ~100 FPS | 10+ GB | Stability-focused |
| **Balanced** (DXMT + AMD FSR3) | ~85 FPS | 8 GB | Good balance of quality/speed |

> **Note:** The MacBook Air is **off-limits** due to lack of active cooling. Thermal throttling will occur quickly (~90°C), reducing performance significantly.

### Optimization Tips

- **Enable GPTK4/D3DMetal** in the bottle for Metal acceleration
- **Avoid DLSS on stock DXMT** — the bundled DXMT 0.80 has an NGX resource-parameter bug causing black screens. Use TAAU or AMD FSR3 instead
- **Switch to TAAU or FSR3** if using the stock DXMT backend (see [`docs/performance.md`](docs/performance.md))
- Keep **GPTK4** optional when using `CX_GRAPHICS_BACKEND=dxmt` — DXMT has its own D3D11→Metal implementation independent of GPTK4

---

## Getting Started

### Prerequisites

Before beginning, ensure you have:

- A modern Apple Silicon Mac (M1/M2/M3 series)
- macOS Sequoia (15) or later
- A licensed **CrossOver 26.3** instance
- Xcode Command Line Tools installed

### Installation Steps

1. **Clone the repository** and enter the directory
2. **Build the patched Wine** using the provided script
3. **Swap the patched Wine into CrossOver** (creates a dedicated patched app)
4. **Create a bottle** for portable distribution
5. **Launch** via the double-clickable `Arknights Endfield.app` launcher

For a complete walkthrough, see [`docs/installation.md`](docs/installation.md).

### Running the Game

Once installed, launch the game with:

```bash
scripts/launch-endfield.sh
```bash

Or manually:

```bash
CX_GRAPHICS_BACKEND=dxmt CX_GRAPHICS_BACKEND=dxmt /Applications/CrossOver_Endfield_Patch.app
```bash

Set the bottle backend to `DXMT` and choose **"Launch with DirectX 11"** in the launcher's startup menu.

---

## How It Works

### The Working Solution

The project solves the fundamental challenge of running a Windows game on macOS: **cross-platform compatibility without compromising security**. Rather than attempting to modify the game itself (which would constitute cheating), this approach adjusts the Wine layer to present the game with a compatible environment.

Key mechanisms:

- **VMProtect/TenProtect handling** — DW-Proton patches ensure the game's protection layers can operate within macOS's memory sandbox
- **ACE anti-cheat integration** — The ACE core is ported into the Wine stack, providing the necessary anti-cheat functionality
- **Graphics pipeline translation** — DX11/Vulkan calls are translated to D3DMetal via DXMT, enabling hardware-accelerated rendering on Apple Silicon

### Rosetta 2 Signal Fixes

Two critical CPU-level fixes address common Apple Silicon issues:

1. **Multi-byte `0F 1F` NOP exception loop skip** — Prevents infinite loops during signal handling
2. **Privileged `mov cr3` opcode classification** — Ensures correct privilege level tracking for kernel operations

These were reported in [WineHQ Bug 45083](https://github.com/WineAdditions/Wine/issues/45083) and are now fixed in this build.

### DW-Proton ACE Patches

The core anti-cheat infrastructure comes from the **DW-Proton** project (Dawn Winery). This includes:

- **17 `ntoskrnl.exe` kernel backports** addressing Windows-specific vulnerabilities
- **KiUser*Dispatcher int3 spoofer** — prevents kernel int3 injection detection
- **High-resolution QPC timing loops** — ensures accurate timing checks for anti-cheat integrity verification
- **ace-core/** — additional kernel components that implement ACE-CORE drivers and the lsass.exe stub

### Module Swapping & Dynamic Linking

Only three Wine modules are replaced to minimize disruption:

- **DX11 backend** → **DXMT (D3D11→Metal)**
- **GPTK4 integration** for Metal acceleration
- **Custom loader path injection** (`@loader_path/../../../lib64`) to resolve D3DMetal dependencies

This surgical approach preserves most existing functionality while achieving macOS-native performance.

---

## Engineering Reference

### Crossover Wine Architecture

A deep dive into how the patched Wine integrates with CrossOver's overall architecture:

- **Module replacement strategy** — Why only three specific modules need swapping
- **RPath injection** — Ensuring D3DMetal can find its libraries
- **Binary compatibility** — Maintaining API stability across platform transitions

### Building CrossOver Wine

The `build-wine.sh` script orchestrates a complex build pipeline:

1. **Fetch dependencies** — Pulls required packages from various sources
2. **Apply patches** — Loads the DW-Proton ACE patches and other modifications
3. **Configure** — Sets up compiler flags and linker options
4. **Compile** — Builds the final Wine binary with all patches applied

### Swapping Into CrossOver

The `swap-into-crossover.sh` script handles deployment:

- Creates a dedicated patched CrossOver application at `/Applications/CrossOver_Endfield_Patch.app`
- Generates a double-clickable `Arknights Endfield.app` launcher
- Optionally installs GPTK4/D3DMetal for enhanced graphics performance

### Graphics Backends

Comparison of rendering paths:

| Backend | Pros | Cons |
|---------|------|------|
| **DXMT** | Native Apple Metal, low overhead | Requires DXMT 0.80+ with NGX fix |
| **GPTK4/D3DMetal** | Broad compatibility, Vulkan support | Heavier, different optimization profile |

### Spoofing & Detection

Mitigation strategies to avoid detection:

- Minimal footprint compared to commercial solutions
- Avoiding suspicious process behaviors
- Using legitimate Wine binaries (no hidden proxies)

For full details, see [`docs/technical.md`](docs/technical.md).

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Black screen after launch** | Stock DXMT NGX resource-parameter bug | Switch to TAAU or AMD FSR3; use DXMT 1.0+ with the NGX fix |
| **Game crashes on startup** | Missing GPTK4/D3MMetal libraries | Ensure GPTK4 is mounted before launching; verify bottle backend is set to `dxmt

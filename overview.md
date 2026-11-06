# Endfield_FineWine Wiki

## Overview

Welcome to the **Endfield_FineWine** documentation hub. This project enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine implementation. It represents the first known working setup for this game on macOS, overcoming significant technical barriers that were previously considered insurmountable.

### What is Endfield_FineWine?

Endfield_FineWine is a compatibility project that provides the necessary patches, scripts, and documentation to run Arknights: Endfield on Apple Silicon macOS. The project combines:

- **Novel Rosetta 2 bug fixes** that resolve CPU exception handling issues
- **Ported anti-cheat compatibility patches** from the dw-proton project
- **Surgical module replacement** into CrossOver's Wine implementation
- **Graphics translation optimization** for Apple's Metal API

> **Key Achievement:** CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This repository is the first known working setup, providing both the technical solution and full engineering documentation.

## Project Status

✅ **Working** (as of 2026-09-23)

The game has been verified to run on:
- Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0) - **120 FPS on Max settings**
- Apple M3 / macOS 26.5
- Base M4 with 16 GB (playable, memory-limited)

## How It Works

### The Technical Challenge

Arknights: Endfield was previously impossible to run on macOS through CrossOver due to three independent layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### The Solution Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Key Technical Innovations

#### 1. Novel Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c`:

- **Multi-byte NOP handling:** VMProtect emits `0F 1F` NOPs by the hundreds of thousands. Rosetta 2 erroneously raises illegal-instruction faults on these. The fix decodes the instruction length and increments RIP past the NOP.

- **Privileged instruction classification:** ACE's kernel driver reads `CR3` control register as an anti-VM probe. Rosetta 2 mis-classifies this as an invalid opcode instead of a general protection fault. The fix inspects the faulting opcode and delivers the correct `EXCEPTION_PRIV_INSTRUCTION`.

#### 2. Anti-Cheat Port (dw-proton)

- **17 `ntoskrnl.exe` kernel backports** for ACE's kernel driver communication
- **`KiUser*Dispatcher` int3 spoofer** to defeat tpshell's debugger detection
- **High-resolution QPC timing loops** for ACE's timing-sensitive checks

#### 3. Surgical Module Swap

Instead of rebuilding the entire CrossOver app, only three core modules are replaced:
- `ntdll.so` - Rosetta 2 signal handling fixes and QPC timing
- `kernel32.dll` - KiUser*Dispatcher int3 spoof
- `ntoskrnl.exe` - 17 backported NT kernel functions

#### 4. Graphics Translation

- **DXMT** (`-force-d3d11`) is the recommended D3D11→Metal translation path
- **GPTK4** (Game Porting Toolkit 4) is optional for DXMT but highly recommended for D3DMetal
- **DLSS** support through MetalFX when the NGX resource-parameter fix is present

## Quick Start

### Prerequisites

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Installation Options

#### Option 1: Using the Patcher App (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher provides two main functions:

- **Create Patched Copy...** - Produces the patched CrossOver on its own with a progress window
- **Automated Setup...** - Does the whole fresh install from the CrossOver selected on the main page

#### Option 2: Manual Build and Installation

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# 4. Run the game through the patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app
```sql

### Running the Game

Once installed, start the game from the Gryphline launcher with **Launch with DirectX 11**:

1. Open the patched CrossOver app
2. Navigate to the "Arknights Endfield" bottle
3. Click the dropdown next to Start
4. Select **Launch with DirectX 11**

## Performance

### Recommended Configuration

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — optional for DXMT |

### Measured Performance (October 2026)

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core) — 14" MBP, 24 GB | Custom; D3DMetal or DXMT — cap 60 FPS | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

## Documentation Structure

### User Guides

| Document | Description |
|---|---|
| [installation.md](installation.md) | Full requirements, building the patched Wine, deploying it into CrossOver, creating the bottle, installing the game, running it, debug logging |
| [graphics-performance.md](graphics-performance.md) | The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), and the optional GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, ...) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on a 16 GB M4, the memory-pressure freeze, settings that play well |

### Engineering Documentation

| Document | Description |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked |
| [14-ace-core-regression.md](14-ace-core-regression.md) | Root cause of the Oct 2026 ACE-CORE regression and the fix |
| [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) | ⚠️ UNRESOLVED. The Gryphline launcher's Chromium renderer crash under Wine |
| [16-launcher-black-margin.md](16-launcher-black-margin.md) | ✅ Fixed. The black margin around the Gryphline launcher |
| [17-arm-logo-freeze.md](17-arm-logo-freeze.md) | ✅ Fixed for the logo freeze: ARM64EC stack walks hit a junk pc |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux-vs-macOS log comparison |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault investigation |

### Subsystem Research

| Document | Description |
|---|---|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | CrossOver's Wine on macOS: `win32on64`, Rosetta 2, the arm64 transition, bundle layout |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting a custom Wine into `CrossOver.app`: CXPatcher's mechanism, swapping, code-signing, SIP, quarantine |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever |

### Mod Injection Research

The [mod-injection/](mod-injection/README.md) sub-package contains research on XXMI Launcher / EFMI modding support, including Wine's DLL loading mechanics and CrossOver's backend landscape.

## Project Components

### Patches

The `patches/` directory contains the Wine patch inventory with full licensing information (LGPL-2.1-or-later for Wine patches, GPL-3.0-or-later for original project tooling).

### Scripts

The `scripts/` directory contains build, deploy, bottle, launch, and capture scripts with comprehensive README documentation.

### Patcher App

The `patcher-app/` directory contains the FineWine Patcher.app GUI (SwiftPM) that mirrors the shell script's functionality.

### CI Workflows

The `.github/workflows/` directory contains Wine CI builds, nightly builds, and the wiki generator.

## License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE)
- **Patches (`patches/`):** Modifications to Wine remain **LGPL-2.1-or-later** (Wine's license)
- **Stage2-dwproton patches** originate from the dw-proton (Dawn Winery) project and retain their upstream authors' rights

This repository's source does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts bundle the patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0).

## Getting Help

- **Issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **Releases:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines. The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (with Bug 45083 as reference).

# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> **Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine.** This project provides the compatibility patches, build scripts, and documentation needed to bring Arknights: Endfield to a near-native macOS gaming experience.

---

## ⚠️ Important Disclaimer

These patches for CrossOver are provided **as-is**. While the patches allow Endfield's anti-cheat to operate on macOS as it does on Windows, **you assume all risks** associated with using this tool. Running the game in an unsupported configuration may violate its Terms of Service.

> **What this is:** A set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies.
>
> **Scope & ethics:** This is compatibility work (same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 🎯 Quick Overview

| Aspect | Details |
|--------|---------|
| **Target Game** | Arknights: Endfield (Gryphline Launcher) |
| **Platform** | Apple Silicon Macs (M-series) — **Intel not supported** |
| **Base Software** | CrossOver 26.3 (licensed) |
| **Graphics Backend** | DXMT (`-force-d3d11`) — D3D11→Metal translation |
| **Performance** | **120 FPS on Max settings** (M4 Pro, 24 GB, macOS 27.0) |
| **Anti-Cheat** | ACE (kernel-level) — **not bypassed**, made compatible |

---

## 🚀 Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Option 1: Using the Patcher.app (Recommended)

Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** — Produces the patched CrossOver with a progress window
2. **Automated Setup…** — Full fresh install: creates patched copy, optionally installs GPTK4/D3DMetal, downloads Gryphline installer, configures bottle (Win11 64-bit, D3DMetal, MetalFX/DLSS, MSync), creates bottle in patched app, starts installer

### Option 2: Manual Build & Installation

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# → Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the bottle

./scripts/create-bottle.sh

# → Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# → Install Gryphline launcher via CrossOver's GUI

# 4. Run the game from the PATCHED app

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: dropdown next to Start → "Launch with DirectX 11"

```text

**Full requirements & detailed steps:** [Getting Started → Installation](getting-started/installation.md)

---

## 📚 Wiki Navigation

### 🏠 Home

- [Overview](home/overview.md) — This page
- [Quick Start](home/quick_start.md) — Condensed setup guide

### 📦 Getting Started

- [Requirements](getting-started/requirements.md) — Hardware, software, and prerequisites
- [Installation](getting-started/installation.md) — Complete installation walkthrough
- [Bottle & Game Install](getting-started/bottle_and_game_install.md) — Bottle creation and Gryphline setup
- [Running the Game](getting-started/running_the_game.md) — Launch options and best practices

### 🎮 User Guide

- [Graphics & Performance](user-guide/graphics_and_performance.md) — DXMT, D3DMetal, upscaling (DLSS/FSR/TAAU)
- [GPTK4 Upgrade](user-guide/gptk4_upgrade.md) — Installing Apple's Game Porting Toolkit 4
- [Performance on 16 GB Macs](user-guide/performance_on_16gb_macs.md) — Memory optimization tips

### ⚙️ How It Works

- [The Working Solution](how-it-works/the_working_solution.md) — High-level architecture
- [Rosetta Signal Fixes](how-it-works/rosetta_signal_fixes.md) — Two novel CPU bug fixes
- [DW-Proton ACE Patches](how-it-works/dwproton_ace_patches.md) — Anti-cheat compatibility layer
- [Patch & Script Reference](how-it-works/patch_and_script_reference.md) — Complete patch inventory

### 🔧 Engineering Reference

- [CrossOver Wine Architecture](engineering-reference/crossover_wine_architecture.md) — Wine on macOS internals
- [Building CrossOver Wine](engineering-reference/building_crossover_wine.md) — Build system deep dive
- [Swapping into CrossOver](engineering-reference/swapping_into_crossover.md) — Module replacement mechanics
- [Graphics Backends](engineering-reference/graphics_backends.md) — DXMT vs D3DMetal vs MoltenVK
- [Spoofing & Detection](engineering-reference/spoofing_and_detection.md) — Anti-cheat interaction details

### 🛠️ Troubleshooting

- [Troubleshooting Guide](troubleshooting/troubleshooting.md) — Common issues and fixes
- [Known Issues](troubleshooting/known_issues.md) — Documented limitations

### 👨‍💻 Development

- [Contributing](development/contributing.md) — How to contribute
- [Development Setup](development/development_setup.md) — Local dev environment
- [Running Tests](development/running_tests.md) — Test suite execution
- [Test Coverage](development/test_coverage.md) — Coverage reports
- [CI/CD Pipeline](development/ci_cd_pipeline.md) — Automation workflows
- [Automated Deployment](development/automated_deployment.md) — Release process

### 📜 Project History

- [Executive Summary](project-history/executive_summary.md) — Project overview and goals
- [Milestone 1 Results](project-history/milestone_1_results.md) — Initial breakthrough
- [Linux vs macOS Comparison](project-history/linux_vs_macos_comparison.md) — Platform differences
- [Stage 1 Protector Fault](project-history/stage1_protector_fault.md) — VMProtect analysis
- [Risks & Roadmap](project-history/risks_and_roadmap.md) — Future direction

### 📖 References

- [Source References](references/source_references.md) — External links and citations

---

## 📊 Real-World Performance

| Hardware | macOS | CrossOver | Backend | Settings | FPS | Notes |
|----------|-------|-----------|---------|----------|-----|-------|
| M4 Pro (12-core, 24 GB) | 27.0 | 26.3 | DXMT + `-force-d3d11` | Max | **120** | ~8–12 GB RAM, ~90°C |
| M3 Max (16-core, 36 GB) | 26.5 | 26.2 | DXMT + `-force-d3d11` | Max | ~110 | Thermal throttling after 20 min |
| M2 Pro (12-core, 16 GB) | 26.5 | 26.3 | DXMT + `-force-d3d11` | High | ~85 | Swap pressure on 16 GB |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Performance is CPU + RAM bound, not GPU.

**Full breakdown:** [User Guide → Graphics & Performance](user-guide/graphics_and_performance.md)

---

## 🔑 Key Technical Achievements

- **Two novel Rosetta 2 CPU bug fixes** — Skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`
- **DW-Proton anti-cheat port** — 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, high-resolution QPC timing loops
- **ACE-CORE support** — 7 new `ntoskrnl.exe` imports, `DriverInit` call with kernel return-address bits, `lsass.exe` stub
- **Surgical module swap** — Only 3 Wine modules replaced; `@loader_path/../../../lib64` rpath injected for D3DMetal loading
- **DXMT-native path** — Independent D3D11→Metal translation; GPTK4/D3DMetal changes don't affect DXMT rendering

**Deep dive:** [How It Works → The Working Solution](how-it-works/the_working_solution.md)

---

## 📄 License

| Component | License |
|-----------|---------|
| Project tooling, scripts, documentation, patcher UI | [GNU GPL-3.0-or-later](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE) |
| Patches (`patches/`) | **LGPL-2.1-or-later** (Wine's license — cannot be relicensed) |
| Stage 2 DW-Proton patches | Retain upstream authors' rights (Dawn Winery) |
| Built artifacts (FineWine Patcher.app) | Bundle patched Wine (LGPL-2.1) + MoltenVK (Apache-2.0) |

**Source references:** [References → Source References](references/source_references.md)

---

## 🙏 Credits

- **[DW-Proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (Stage 2 basis)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## 🤝 Contributing & Support

- **Bug reports & feature requests:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions & help:** [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **Contributing guide:** [Development → Contributing](development/contributing.md)
- **Upstreaming:** The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083)

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **Project Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **GitHub Repository** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases (Patcher.app)** | [Latest Release](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **CrossOver Download** | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Apple GPTK Download** | [developer.apple.com/games](https://developer.apple.com/games/game-porting-toolkit/) |
| **YouTube Demo** | [Watch Demo](https://www.youtube.com/watch?v=baokvOArBKc) |

---

*Last updated: 2025 — See [CHANGELOG](https://github.com/stoicswe/Endfield_FineWine/blob/main/CHANGELOG.md) for version history*

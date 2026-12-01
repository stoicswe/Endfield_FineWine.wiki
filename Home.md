# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

**Run Arknights: Endfield and other Windows games on Apple Silicon Macs.** This repository provides two complementary solutions that share the same goal: making Windows games work on macOS without compromise.

---

## 🎯 Project Overview

| | **FineWine (Standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | A complete menu bar app with its own Wine runtime | Patches your licensed CrossOver 26.3 for Endfield |
| **Games supported** | Many: Endfield, Control Resonant, ZZZ, Genshin, Cities: Skylines II, and more | **Arknights: Endfield only** |
| **Requires CrossOver** | ❌ No | ✅ Yes (licensed 26.3 or ARM preview) |
| **Requires Rosetta 2** | ❌ No (uses FEX for x64) | ✅ Yes (for x64 variant) |
| **macOS minimum** | 26 (Tahoe) or newer | 15 (Sequoia) or newer |
| **Status** | Beta | Established, production-ready |
| **Documentation** | [finewine-app/README.md](finewine-app/README.md) | [patcher-app/README.md](patcher-app/README.md) |

> ⚠️ **Important Disclaimer:** Both tools are provided as-is. Neither bypasses anti-cheat—they modify the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours. This is compatibility work (like Valve's Proton on Linux)—no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service.

**Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## 🚀 Quick Start

### FineWine (Standalone) — For Multiple Games

```bash

# 1. Download latest release

# https://github.com/stoicswe/Endfield_FineWine/releases

# 2. Install

unzip FineWine-*.zip
mv FineWine.app /Applications/

# 3. Open FineWine from menu bar → New Prefix → Choose profile → Run Installer

```python

**Already have a CrossOver bottle?** Use **Import CrossOver Bottle…** to convert it to a FineWine prefix (original bottle unchanged).

### FineWine Patcher — For Endfield on CrossOver

```bash

# Prerequisites: CrossOver 26.3 (licensed) + Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 1. Download FineWine Patcher from releases

# 2. Open it → Choose "Automated Setup…"

# • Creates patched copy: /Applications/CrossOver_Endfield_Patch.app

# • Optionally installs GPTK4/D3DMetal 4

# • Creates bottle and launches Gryphline installer

# 3. Run game from patched app with "Launch with DirectX 11"

```bash

**CLI Alternative:**
```bash
./scripts/build-wine.sh all          # Build patched Wine
./scripts/swap-into-crossover.sh     # Deploy into CrossOver copy
./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app
```bash

---

## 📚 Documentation Navigation

### 🏠 Getting Started

| Page | Description |
|------|-------------|
| [Overview](overview.md) | Project philosophy, scope, and ethics |
| [Quick Start](quick_start.md) | 5-minute setup for both FineWine and Patcher |
| [Requirements](requirements.md) | Hardware, macOS, and software prerequisites |
| [Installation](installation.md) | Detailed install guides for both solutions |
| [Bottle & Game Install](bottle_and_game_install.md) | Creating prefixes/bottles and installing games |
| [Running the Game](running_the_game.md) | Launch options, DX11 vs DX12, shortcuts |

### 🎮 User Guide

| Page | Description |
|------|-------------|
| [Graphics & Performance](graphics_and_performance.md) | DXMT, D3DMetal, MetalFX, DLSS/FSR, settings |
| [GPTK4 Upgrade](gptk4_upgrade.md) | Installing and using Apple's Game Porting Toolkit 4 |
| [Performance on 16 GB Macs](performance_on_16gb_macs.md) | Optimization for memory-constrained systems |

### ⚙️ How It Works

| Page | Description |
|------|-------------|
| [The Working Solution](the_working_solution.md) | Architecture overview of the Endfield fix |
| [Rosetta Signal Fixes](rosetta_signal_fixes.md) | The two critical Rosetta 2 signal-handling patches |
| [DWProton ACE Patches](dwproton_ace_patches.md) | Anti-cheat compatibility patches from DWProton |
| [Patch & Script Reference](patch_and_script_reference.md) | Complete inventory of all patches and scripts |

### 🔬 Engineering Reference

| Page | Description |
|------|-------------|
| [CrossOver Wine Architecture](crossover_wine_architecture.md) | How CrossOver's Wine differs from upstream |
| [Building CrossOver Wine](building_crossover_wine.md) | Build system, dependencies, and configuration |
| [Swapping into CrossOver](swapping_into_crossover.md) | The module swap mechanism |
| [Graphics Backends](graphics_backends.md) | DXMT, D3DMetal, MoltenVK, DXVK deep dive |
| [Spoofing & Detection](spoofing_and_detection.md) | Windows version spoofing, hardware IDs, anti-detection |

### 🛠️ Troubleshooting

| Page | Description |
|------|-------------|
| [Troubleshooting Guide](troubleshooting.md) | Common issues, error codes, and solutions |
| [Known Issues](known_issues.md) | Tracked bugs, workarounds, and status |

### 👨‍💻 Development

| Page | Description |
|------|-------------|
| [Contributing](contributing.md) | PR guidelines, code style, testing requirements |
| [Development Setup](development_setup.md) | Local build environment, toolchain, dependencies |
| [Running Tests](running_tests.md) | Test suite structure and execution |
| [Test Coverage](test_coverage.md) | Coverage reports and gaps |
| [CI/CD Pipeline](ci_cd_pipeline.md) | GitHub Actions workflows and automation |
| [Automated Deployment](automated_deployment.md) | Release process and artifact publishing |

### 📜 Project History

| Page | Description |
|------|-------------|
| [Executive Summary](executive_summary.md) | High-level project retrospective |
| [Milestone 1 Results](milestone_1_results.md) | First major deliverable outcomes |
| [Linux vs macOS Comparison](linux_vs_macos_comparison.md) | Proton vs FineWine architectural differences |
| [Stage 1: Protector Fault](stage1_protector_fault.md) | The initial blocker and its resolution |
| [Risks & Roadmap](risks_and_roadmap.md) | Known risks and future direction |

### 📖 References

| Page | Description |
|------|-------------|
| [Source References](source_references.md) | Upstream projects, papers, and external resources |

---

## 📊 Performance Snapshot

| Configuration | Chip | Settings | FPS | Notes |
|---------------|------|----------|-----|-------|
| **Patched CrossOver + DXMT** | M4 Pro (12C, 24GB) | Max | **120 FPS** | DXMT + `-force-d3d11`, 8–12 GB RAM |
| **Patched CrossOver + DXMT** | Base M1–M4 (16GB) | Medium/Low | 45–60 FPS | CPU/RAM bound |
| **FineWine (Standalone)** | M3 | D3D11 10k draws | 6.0 ms (ARM64) / 8.3 ms (x64) | FEX near-native for integer/memory |

> **MacBook Air:** Supported with **16 GB+ RAM recommended**. No fan = thermal throttling (~90°C). Frame rates start high, drop after minutes. Use lower settings, FPS cap, or MetalFX upscaling. Cooling pad helps.

---

## 🔗 Key Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases (Downloads)** | [Latest Releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Project Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **YouTube Demo** | [Watch Demo](https://www.youtube.com/watch?v=baokvOArBKc) |
| **CrossOver 26.3** | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Issue Tracker** | [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) |
| **Discussions** | [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions) |

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Improving build/deploy scripts
- Enhancing the FineWine and Patcher apps
- Testing on more Apple Silicon chips and macOS versions
- Documentation improvements

> **Note:** The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs. They're worth reporting to CodeWeavers (WineHQ Bug 45083 is the reference).

---

## 📄 License & Attribution

This project builds on the work of many open-source projects:

- **Wine** — Windows compatibility layer
- **DXMT** — Direct3D 10/11 on Metal
- **FEX** — x86/x64 emulation on ARM64
- **MoltenVK** — Vulkan on Metal
- **DWProton** — Anti-cheat compatibility patches
- **Proton** — Valve's Wine fork (compatibility switches, per-game fixes)
- **CrossOver** — CodeWeavers' commercial Wine (patched, not redistributed)
- **Game Porting Toolkit** — Apple's D3DMetal framework

See individual component licenses in [finewine-app/README.md](finewine-app/README.md) and [patcher-app/README.md](patcher-app/README.md).

---

**Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.** The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game files.

---

*Last updated: See [GitHub commits](https://github.com/stoicswe/Endfield_FineWine/commits/main) for latest changes.*

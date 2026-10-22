# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience.

> ⚠️ **Important Disclaimer**: These patches for CrossOver are provided as-is. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.

---

## 🎯 What This Project Does

| Aspect | Details |
|--------|---------|
| **Core Purpose** | Patches to CrossOver's Wine + scripts/documentation to build and deploy them |
| **Anti-Cheat** | Does **NOT** bypass anticheat — adjusts CrossOver env to allow ACE services to run uninterrupted |
| **Graphics** | Optimizes translated calls from DX11/Vulkan to Apple's **D3DMetal** via DXMT |
| **Scope** | Compatibility work only (like Valve's Proton) — no in-game advantage, no modified game logic, no DRM circumvention |
| **Legal** | Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple |

---

## 📋 Table of Contents

### 🏠 Getting Started

- [Overview](overview.md) — Project overview and philosophy
- [Quick Start](quick_start.md) — Get running in minutes

### 🚀 Installation & Setup

- [Requirements](requirements.md) — Hardware, software, and license prerequisites
- [Installation](installation.md) — Step-by-step build and deploy guide
- [Bottle & Game Install](bottle_and_game_install.md) — Creating the bottle and installing Gryphline launcher
- [Running the Game](running_the_game.md) — Launch commands and best practices

### 🎮 User Guide

- [Graphics & Performance](graphics_and_performance.md) — DXMT, D3DMetal, DLSS/FSR, and tuning
- [GPTK4 Upgrade](gptk4_upgrade.md) — Installing Apple's Game Porting Toolkit 4
- [Performance on 16GB Macs](performance_on_16gb_macs.md) — Memory optimization tips

### 🔧 How It Works (Technical Deep Dive)

- [The Working Solution](the_working_solution.md) — Architecture overview
- [Rosetta Signal Fixes](rosetta_signal_fixes.md) — Two novel CPU bug fixes
- [DWProton ACE Patches](dwproton_ace_patches.md) — Anti-cheat compatibility layer
- [Patch & Script Reference](patch_and_script_reference.md) — Complete patch inventory

### 📚 Engineering Reference

- [CrossOver Wine Architecture](crossover_wine_architecture.md) — Wine internals on macOS
- [Building CrossOver Wine](building_crossover_wine.md) — Build system deep dive
- [Swapping into CrossOver](swapping_into_crossover.md) — Module replacement mechanics
- [Graphics Backends](graphics_backends.md) — DXMT vs D3DMetal vs MoltenVK
- [Spoofing & Detection](spoofing_and_detection.md) — Anti-cheat interaction details

### 🛠 Troubleshooting

- [Troubleshooting Guide](troubleshooting.md) — Common issues and fixes
- [Known Issues](known_issues.md) — Documented limitations

### 👨‍💻 Development

- [Contributing](contributing.md) — How to contribute
- [Development Setup](development_setup.md) — Local dev environment
- [Running Tests](running_tests.md) — Test suite execution
- [Test Coverage](test_coverage.md) — Coverage reports
- [CI/CD Pipeline](ci_cd_pipeline.md) — Automation workflows
- [Automated Deployment](automated_deployment.md) — Release process

### 📜 Project History

- [Executive Summary](executive_summary.md) — Project milestones
- [Milestone 1 Results](milestone_1_results.md) — Initial breakthrough
- [Linux vs macOS Comparison](linux_vs_macos_comparison.md) — Platform differences
- [Stage 1 Protector Fault](stage1_protector_fault.md) — VMProtect analysis
- [Risks & Roadmap](risks_and_roadmap.md) — Future direction

### 📖 References

- [Source References](source_references.md) — Upstream projects and citations

---

## ⚡ Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Option 1: Use the Patcher.app (Recommended)

Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

- **Create Patched Copy…** — Produces the patched CrossOver with a progress window
- **Automated Setup…** — Full fresh install: creates patched copy, optionally installs GPTK4/D3DMetal, downloads Gryphline installer, configures bottle (Win11 64-bit, D3DMetal, MetalFX/DLSS, MSync), creates bottle in patched app, starts installer

### Option 2: Manual Build

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# → Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the bottle

./scripts/create-bottle.sh

# → Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# → Install Gryphline launcher via CrossOver's GUI

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# Use scripts/launch-endfield.sh or the wine command from installation docs

```bash

---

## 🖥 Hardware Specs & Real-World Performance

| Configuration | Result |
|---------------|--------|
| **Tested On** | Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 |
| **Performance** | **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM |
| **Thermals** | ~90 °C under load — performance is CPU + RAM bound, not GPU |
| **⚠️ MacBook Air** | **OFF-LIMITS** (no active cooling) |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS via MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

📊 **Full breakdown**: [docs/performance.md](docs/performance.md) — per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## 🏗 Technical Architecture Highlights

Curious about the engineering? Read the full [Technical Deep Dive](docs/technical.md) covering:

- **Two novel Rosetta 2 CPU bug fixes**: skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`
- **dw-proton anti-cheat port**: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, high-resolution QPC timing loops, plus `ace-core/` additions for late-2026 `ACE-CORE*.sys` driver
- **Surgical module swap & dynamic linking**: why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load
- **Graphics translation mechanics**: DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering

---

## 📄 License

| Component | License |
|-----------|---------|
| **Scripts (`scripts/`) and documentation (`docs/`, README)** | [MIT](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license — MIT cannot relicense them) |
| **Stage 2 DWProton patches** | Retain upstream authors' rights (Dawn Winery project) |
| **Built artifacts (FineWine Patcher.app)** | Bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) |

> This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Get CrossOver, GPTK and the game from their own sources, under their own licenses.

---

## 🙏 Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches that Stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — Foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art framing the Rosetta VMProtect problem

---

## 🤝 Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve build/deploy scripts, packaging (e.g. CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases / Patcher Download** | [Latest Release](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Issue Tracker** | [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) |
| **Discussions** | [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions) |
| **CrossOver Purchase** | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Apple GPTK Download** | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) |

---

*Last updated: See [CHANGELOG.md](CHANGELOG.md) for version history.*

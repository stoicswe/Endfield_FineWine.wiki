# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

**Run Arknights: Endfield and other Windows games on an Apple Silicon Mac.** This repository holds two projects that share that goal:

| | **FineWine (standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | Its own app and Wine runtime | Patches for a CrossOver you own |
| **Needs CrossOver** | No | Yes, 26.3 (or the ARM preview), licensed |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes for the x64 variant |
| **macOS** | 26 or newer | 15 or newer |
| **State** | Beta | The established way to play Endfield |
| **Details** | [finewine-app/README.md](finewine-app/README.md) | [patcher-app/README.md](patcher-app/README.md) |

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

⚠️ **Both are provided as-is.** Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> **Scope & ethics:** Own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Table of Contents

### 🏠 Getting Started

- [Overview](overview.md) — Project overview and philosophy
- [Quick Start](quick_start.md) — Get running in minutes
- [Requirements](requirements.md) — Hardware, software, and license requirements
- [Installation](installation.md) — Step-by-step installation guide
- [Bottle & Game Install](bottle_and_game_install.md) — Creating bottles and installing the game
- [Running the Game](running_the_game.md) — Launch options and best practices

### 📖 User Guide

- [Graphics & Performance](graphics_and_performance.md) — DXMT, D3DMetal, DLSS/FSR, and tuning
- [GPTK4 Upgrade](gptk4_upgrade.md) — Upgrading to Apple's Game Porting Toolkit 4
- [Performance on 16GB Macs](performance_on_16gb_macs.md) — Optimizing for memory-constrained systems

### ⚙️ How It Works

- [The Working Solution](the_working_solution.md) — High-level architecture
- [Rosetta Signal Fixes](rosetta_signal_fixes.md) — The two critical Rosetta 2 patches
- [DWProton ACE Patches](dwproton_ace_patches.md) — Anti-cheat compatibility patches
- [Patch & Script Reference](patch_and_script_reference.md) — Complete patch inventory

### 🔧 Engineering Reference

- [CrossOver Wine Architecture](crossover_wine_architecture.md) — CrossOver internals
- [Building CrossOver Wine](building_crossover_wine.md) — Build system deep dive
- [Swapping into CrossOver](swapping_into_crossover.md) — Deployment mechanics
- [Graphics Backends](graphics_backends.md) — DXMT, MoltenVK, D3DMetal
- [Spoofing & Detection](spoofing_and_detection.md) — Environment spoofing details

### 🛠️ Troubleshooting

- [Troubleshooting Guide](troubleshooting.md) — Common issues and fixes
- [Known Issues](known_issues.md) — Documented limitations

### 👨‍💻 Development

- [Contributing](contributing.md) — How to contribute
- [Development Setup](development_setup.md) — Local development environment
- [Running Tests](running_tests.md) — Test suite execution
- [Test Coverage](test_coverage.md) — Coverage reports
- [CI/CD Pipeline](ci_cd_pipeline.md) — Automation workflows
- [Automated Deployment](automated_deployment.md) — Release process

### 📜 Project History

- [Executive Summary](executive_summary.md) — Project retrospective
- [Milestone 1 Results](milestone_1_results.md) — First milestone outcomes
- [Linux vs macOS Comparison](linux_vs_macos_comparison.md) — Platform differences
- [Stage 1 Protector Fault](stage1_protector_fault.md) — Early technical challenge
- [Risks & Roadmap](risks_and_roadmap.md) — Future direction

### 📚 References

- [Source References](source_references.md) — Upstream projects and citations

---

## Quick Start

### FineWine (Standalone) — No CrossOver Required

1. **Download** the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Unzip** and move `FineWine.app` to `/Applications`
3. **Open** it — FineWine lives in the menu bar; its manager window opens from there
4. **Choose** **New Prefix**, pick a profile (Standard, or Arknights: Endfield) and give it a name
5. **Right-click** the prefix, choose **Run Installer…** and select the game's Windows installer
6. **Start** a program from the list or from the menu bar — **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad and the Dock

> Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a copy of it; the bottle itself is not changed.

> [!NOTE]
> FineWine cannot run 32-bit Windows programs. It installs the common 32-bit installers itself and says so for the rest; see the [detailed readme](finewine-app/README.md).

---

### FineWine Patcher — Patch Your Licensed CrossOver

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

1. **Install** [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. **Download** the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it
3. **Choose** **Automated Setup…** — It creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself, asks for the Gryphline installer, creates the bottle in the patched app and starts the installer. **Create Patched Copy…** does only the first of these.
4. **Start** the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11** ([installation guide](installation.md#5-run-the-game))

**Building and deploying from the shell instead, without the app:**
```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```bash

Full requirements, a manual (auditable) deployment, the bottle setup and launch options: [docs/installation.md](docs/installation.md). Problems: [docs/troubleshooting.md](docs/troubleshooting.md).

---

## Performance Snapshot

| Configuration | Chip | Settings | FPS | Notes |
|---|---|---|---|---|
| **Patched CrossOver + DXMT** | M4 Pro (12-core, 24GB) | Max | **120 FPS** | `-force-d3d11`, 8–12 GB RAM |
| **Patched CrossOver + DXMT** | Base M1–M4 (16GB) | Medium/Low | 45–60 FPS | CPU/RAM bound |
| **FineWine Standalone** | M3 | D3D11 (10k draws) | 6.0 ms (ARM64) / 8.3 ms (x64) | Layer benchmarks, not game FPS |

⚠️ **MacBook Air is not recommended** (no active cooling). Expect ~90°C; performance is bound by CPU and RAM more than by GPU.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path.
>
> **DLSS on DXMT depends on the DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield; use **TAAU** or **AMD FSR3** with it. See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds).

**More performance details:**
- [Performance Targets](performance.md) — FPS targets per chip, thermals, swap pressure and tuning
- [16GB Mac Optimization](performance_on_16gb_macs.md) — Memory-constrained tuning
- [FineWine Runtime Analysis](project-information/22-performance.md) — Engineering measurements
- [Performance Deep Dive](project-information/29-performance-analysis.md) — Layer-by-layer analysis

---

## Key Documentation

| Document | Purpose |
|---|---|
| [installation.md](installation.md) | Complete setup guide for patched CrossOver |
| [troubleshooting.md](troubleshooting.md) | Common issues, fixes, and diagnostics |
| [technical.md](technical.md) | How the patches work: Rosetta fixes, anti-cheat port, module swap, graphics paths |
| [finewine-runtime-format.md](finewine-runtime-format.md) | Describing another Wine build so FineWine can use it |
| [patches/README.md](patches/README.md) | Every patch and its origin |
| [project-information/](project-information/) | Engineering write-ups in chronological order |

---

## Contributing

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

---

## Support & Community

- **GitHub Issues:** [Report bugs or request features](https://github.com/stoicswe/Endfield_FineWine/issues)
- **GitHub Discussions:** [Ask questions and share experiences](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

*Last updated: Generated from repository documentation. For the latest changes, see the [repository](https://github.com/stoicswe/Endfield_FineWine).*

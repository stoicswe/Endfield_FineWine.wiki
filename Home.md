# FineWine Wiki

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Run Arknights: Endfield and other Windows games on Apple Silicon Macs.**

![FineWine UI](./docs/images/fine_wine_ui.png)

---

## 🎯 Project Overview

FineWine is a compatibility layer project that enables running **Arknights: Endfield** and other Windows games on Apple Silicon (ARM) Macs. The repository contains two complementary projects:

| Project | Description | Best For |
|---------|-------------|----------|
| **[FineWine (Standalone)](#finewine-standalone)** | A native ARM64 menu bar app with its own Wine runtime (Wine 12 + FEX + DXMT). No CrossOver or Rosetta 2 required. | Running multiple games; users who don't own CrossOver |
| **[FineWine Patcher](#finewine-patcher)** | Patches a licensed copy of CrossOver 26.3 so Endfield's protection and ACE anti-cheat run on macOS. | Arknights: Endfield specifically; existing CrossOver users |

> **⚠️ Important Disclaimer**
>
> Both tools are provided **as-is**. Neither bypasses anti-cheat—they modify the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.
>
> **Scope & Ethics:** You must own the game. This is compatibility work (like Valve's Proton on Linux)—no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

**Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## 📚 Table of Contents

### 🏠 Getting Started

- [Overview](overview.md) — Project introduction and architecture
- [Quick Start](quick_start.md) — Get running in 5 minutes
- [Requirements](getting-started/requirements.md) — Hardware, macOS, and software prerequisites
- [Installation](getting-started/installation.md) — Step-by-step setup for both projects
- [Bottle & Game Install](getting-started/bottle_and_game_install.md) — Creating prefixes/bottles and installing games
- [Running the Game](getting-started/running_the_game.md) — Launch options and shortcuts

### 👤 User Guide

- [Graphics & Performance](user-guide/graphics_and_performance.md) — DXMT, D3DMetal, upscaling, and tuning
- [GPTK4 Upgrade](user-guide/gptk4_upgrade.md) — Installing Apple's Game Porting Toolkit 4
- [Performance on 16 GB Macs](user-guide/performance_on_16gb_macs.md) — Optimization for memory-constrained systems

### ⚙️ How It Works

- [The Working Solution](how-it-works/the_working_solution.md) — High-level architecture
- [Rosetta Signal Fixes](how-it-works/rosetta_signal_fixes.md) — The two critical Rosetta 2 patches
- [DWProton & ACE Patches](how-it-works/dwproton_ace_patches.md) — Anti-cheat compatibility details
- [Patch & Script Reference](how-it-works/patch_and_script_reference.md) — All patches and automation scripts

### 🔧 Engineering Reference

- [CrossOver Wine Architecture](engineering-reference/crossover_wine_architecture.md) — CrossOver internals
- [Building CrossOver Wine](engineering-reference/building_crossover_wine.md) — Compilation from source
- [Swapping into CrossOver](engineering-reference/swapping_into_crossover.md) — Runtime replacement process
- [Graphics Backends](engineering-reference/graphics_backends.md) — DXMT, MoltenVK, vkd3d, WineD3D
- [Spoofing & Detection](engineering-reference/spoofing_and_detection.md) — Environment spoofing techniques

### 🛠️ Troubleshooting

- [Troubleshooting Guide](troubleshooting/troubleshooting.md) — Common issues and solutions
- [Known Issues](troubleshooting/known_issues.md) — Documented limitations

### 💻 Development

- [Contributing](development/contributing.md) — How to contribute
- [Development Setup](development/development_setup.md) — Build environment setup
- [Running Tests](development/running_tests.md) — Test suite execution
- [Test Coverage](development/test_coverage.md) — Coverage reports
- [CI/CD Pipeline](development/ci_cd_pipeline.md) — Automation workflows
- [Automated Deployment](development/automated_deployment.md) — Release process

### 📜 Project History

- [Executive Summary](project-history/executive_summary.md) — Project timeline and achievements
- [Milestone 1 Results](project-history/milestone_1_results.md) — Initial proof of concept
- [Linux vs macOS Comparison](project-history/linux_vs_macos_comparison.md) — Platform differences
- [Stage 1 Protector Fault](project-history/stage1_protector_fault.md) — Early technical challenges
- [Risks & Roadmap](project-history/risks_and_roadmap.md) — Future direction

### 📖 References

- [Source References](references/source_references.md) — Upstream projects, licenses, and citations

---

## 🚀 Quick Start

### FineWine (Standalone) — No CrossOver Needed

1. **Download** the latest `FineWine.zip` from [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Unzip** and move `FineWine.app` to `/Applications`
3. **Open** FineWine (menu bar app) → click the icon to open the main window
4. **Click `Add New (+)`** → `New Prefix` → name it → keep **FineWine Defaults**
5. **Right-click prefix** → `Run Installer…` → select your game's Windows installer
6. **Launch** from the list or menu bar → `Make Shortcut App` for Dock/Launchpad access

> **Already have a CrossOver bottle?** Use `Add New → Import CrossOver Bottle…` to convert it (original unchanged).

### FineWine Patcher — For CrossOver 26.3 Owners

> **⚠️ Order Matters:** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. Launchers created by stock CrossOver will open the stock app.

1. **Install** [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. **Download** `FineWine Patcher` from [Releases](https://github.com/stoicswe/Endfield_FineWine/releases) and open it
3. **Choose `Automated Setup…`** — creates `/Applications/CrossOver_Endfield_Patch.app`, optionally adds GPTK4, creates the bottle, and launches the Gryphline installer
4. **Run the game** from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**

**CLI Alternative:**
```bash
./scripts/build-wine.sh all          # 1. Build patched Wine
./scripts/swap-into-crossover.sh     # 2. Deploy into CrossOver copy
./scripts/create-bottle.sh           # 3. Create bottle & install launcher
open /Applications/CrossOver_Endfield_Patch.app  # 4. Play!
```bash

---

## 🎮 Supported Games (FineWine Standalone)

| Game | Status | Notes |
|------|--------|-------|
| **Arknights: Endfield** | ✅ Tested | Primary target |
| **Control Resonant** | ✅ Tested | |
| **Zenless Zone Zero** | ✅ Tested | |
| **Genshin Impact** | ✅ Tested | |
| **Cities: Skylines II** | ✅ Tested | |
| **Minecraft** | ✅ Tested | |
| **Roblox** | ✅ Tested | |
| *Other Windows games* | 🧪 Experimental | Try it! |

---

## 📊 Performance Snapshot

| Configuration | Hardware | Settings | FPS | Notes |
|---------------|----------|----------|-----|-------|
| **Patched CrossOver** | M4 Pro (12C, 24GB) | Max, DXMT + `-force-d3d11` | **120 FPS** | 8–12 GB RAM |
| **Patched CrossOver** | Base M1–M4 (16GB) | Medium/Low | 45–60 FPS | CPU/RAM bound |
| **FineWine Standalone** | M3 | D3D11 10k draws (ARM64) | 6.0 ms/frame | Native ARM64 |
| **FineWine Standalone** | M3 | D3D11 10k draws (x64/FEX) | 8.3 ms/frame | ~38% overhead |

> **MacBook Air:** Supported with **16 GB+ RAM recommended**. No fan = thermal throttling (~90°C). Use frame caps, MetalFX upscaling, lower settings, or a cooling pad for sustained play.

---

## 🔗 Key Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases / Downloads** | [Latest Releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Project Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **Issue Tracker** | [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) |
| **Discussions** | [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions) |
| **YouTube Demo** | [FineWine Patcher Demo](https://www.youtube.com/watch?v=baokvOArBKc) |

---

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](development/contributing.md) for guidelines. Areas of interest:

- Build/deploy script improvements
- Testing on more Apple Silicon chips (M1/M2/M3/M4, Pro/Max/Ultra)
- macOS version compatibility (15 Sequoia → 27+)
- Game compatibility reports
- Documentation improvements

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs—consider reporting them to CodeWeavers (WineHQ Bug 45083).

---

## 📄 License

This project aggregates multiple upstream projects with varying licenses. See [Source References](references/source_references.md) for the complete license breakdown of all components.

---

*Last updated: Generated from repository documentation. For the latest changes, check the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine).*

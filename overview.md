# Endfield_FineWine — Arknights: Endfield on Apple Silicon

> **Run Arknights: Endfield and other Windows games on Apple Silicon Macs.** This project provides two complementary solutions that share the same goal: making Windows games work on macOS without requiring CrossOver or Rosetta 2 (for the standalone version).

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## 🎯 Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** (and other Windows games) on Apple Silicon Macs by providing two distinct approaches:

| | **FineWine (Standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | A complete, self-contained menu bar app with its own Wine runtime | An app that patches your licensed CrossOver 26.3 to run Endfield |
| **Needs CrossOver** | ❌ No | ✅ Yes (26.3 or ARM preview, licensed) |
| **Needs Rosetta 2** | ❌ No (x64 runs through FEX) | ✅ Yes (for x64 variant) |
| **macOS Requirement** | 26 (Tahoe) or newer | 15 (Sequoia) or newer |
| **Current State** | Beta | Established way to play Endfield |
| **Best For** | Users who want a standalone solution without CrossOver | Users who already own CrossOver and want maximum compatibility |

> ⚠️ **Important Disclaimer:** Both tools are provided as-is. Neither bypasses anti-cheat — they modify the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service.

---

## 🍷 FineWine (Standalone)

A **menu bar application** that manages Wine prefixes, runs installed programs, and creates Mac apps for each one. Its Wine runtime is built from this repository and includes:

- **Native ARM64 Wine** — no Rosetta 2 required
- **FEX** — for x64 and 32-bit Windows programs
- **DXMT** — Direct3D 10/11 → Metal translation
- **MoltenVK** — Vulkan and Direct3D 12 → Metal

### Quick Start

1. **Download** the latest FineWine zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Unzip** and move `FineWine.app` to `/Applications`
3. **Open** FineWine — it lives in the menu bar; click to open the manager window
4. **Create a Prefix** — choose **New Prefix**, pick a profile (Standard or Arknights: Endfield), name it
5. **Install the Game** — right-click the prefix → **Run Installer…** → select the Windows installer
6. **Play** — start from the list or menu bar; use **Make Shortcut App** to add to `~/Applications/FineWine`

> 💡 **Already have the game in CrossOver?** Use **Import CrossOver Bottle…** to create a FineWine prefix from a copy of your bottle (the original is unchanged).

### Key Features

- ✅ **32-bit Windows programs supported** (installers and ordinary programs tested)
- ✅ **Mac-style file dialogs** (native open/save panels)
- ✅ **Automatic MetalFX upscaling** and **Game Mode** integration
- ✅ **MSync** enabled by default for better synchronization performance
- ✅ **Per-prefix configuration** (Windows version, DPI, graphics backend, DLL overrides)

📖 **Full documentation:** [finewine-app/README.md](finewine-app/README.md)

---

## 🔧 FineWine Patcher

An application that **patches a copy of CrossOver 26.3** so that Arknights: Endfield's protection and the **ACE anti-cheat** run on macOS as they do on Windows. Your original CrossOver installation is never modified.

### Quick Start

> ⚠️ **CRITICAL: Order matters for fresh installs!** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every launcher with the bundle ID of the CrossOver that created it.

1. **Install prerequisites:**
  - [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed)
  - Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`

2. **Download** the latest FineWine Patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it

3. **Choose Automated Setup…** — it will:
  - Create the patched copy (`/Applications/CrossOver_Endfield_Patch.app`)
  - Optionally install Apple's GPTK4 / D3DMetal 4 (from a DMG you provide)
  - Ask for the Gryphline installer
  - Create the bottle in the patched app
  - Start the installer

4. **Run the game** from the Gryphline launcher in the **patched app** using **Launch with DirectX 11**

### Command-Line Alternative

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle and install the launcher

./scripts/create-bottle.sh

# 4. Run the game from the patched app

open /Applications/CrossOver_Endfield_Patch.app
```text

📖 **Full documentation:** [patcher-app/README.md](patcher-app/README.md)  
📖 **Detailed installation guide:** [docs/installation.md](docs/installation.md)  
📖 **Troubleshooting:** [docs/troubleshooting.md](docs/troubleshooting.md)

---

## 📊 Performance

### Patched CrossOver (Reference: M4 Pro, 24 GB, macOS 27.0)

| Configuration | Expected FPS | Notes |
|---|---|---|
| **Max Settings, DXMT + `-force-d3d11` + TAAU** | **~120 FPS** | Optimal setup; 8–12 GB RAM |
| Medium, D3DMetal fallback | ~60 FPS | |
| Base M1–M4 (16 GB), Medium/Low | ~45–60 FPS | Memory constrained |

> ⚠️ **MacBook Air not recommended** — no active cooling leads to thermal throttling. Expect ~90°C on Pro models; performance is CPU/RAM bound, not GPU.

### FineWine Standalone (Measured on M3)

| Metric | ARM64 | x64 (via FEX) |
|---|---|---|
| Integer/memory workloads | ~Native speed | ~Native speed |
| D3D11 frame (10,000 draws) | 6.0 ms | 8.3 ms |

### Key Performance Insights

- **DXMT + `-force-d3d11`** is the recommended graphics path (independent of GPTK)
- **GPTK4 upgrades D3DMetal only** — does not affect DXMT performance
- **DLSS on DXMT** requires a specific NGX fix (use TAAU/FSR3 on stock CrossOver 26.3 DXMT 0.80)
- **16 GB Macs:** Playable at Low/Medium; quit background apps to reduce memory pressure

📖 **Detailed performance analysis:** [docs/performance.md](docs/performance.md)  
📖 **16 GB Mac guidance:** [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)  
📖 **Graphics backends & GPTK4:** [docs/graphics-performance.md](docs/graphics-performance.md)

---

## 📚 Documentation Index

### User Guides

| Document | Description |
|---|---|
| [Installation & Setup](docs/installation.md) | Complete requirements, build, deploy, bottle creation, game install, launch |
| [Graphics & Performance](docs/graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4, renderer choices |
| [Troubleshooting](docs/troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) | Memory-constrained Mac settings, memory-pressure freeze, Vulkan renderer |

### Technical Deep Dives

| Document | Description |
|---|---|
| [Technical Architecture](docs/technical.md) | Rosetta 2 fixes, anti-cheat patches, module swap, graphics pipeline |
| [FineWine Runtime Format](docs/finewine-runtime-format.md) | `runtime.json` format for describing Wine builds to FineWine |
| [Project Information](docs/project-information/) | Engineering write-ups in chronological order |
| [Patches Inventory](patches/README.md) | Every patch with source and licensing information |

### Component Documentation

| Component | Documentation |
|---|---|
| **FineWine App** | [finewine-app/README.md](finewine-app/README.md) |
| **FineWine Patcher** | [patcher-app/README.md](patcher-app/README.md) |
| **Scripts** | [scripts/README.md](scripts/README.md) |
| **Mod Injection Research** | [mod-injection/README.md](mod-injection/README.md) |

---

## 🛠️ Requirements Summary

| Requirement | FineWine Standalone | FineWine Patcher |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Apple Silicon (M-series) |
| **macOS** | 26 (Tahoe) or newer | 15 (Sequoia) or newer |
| **CrossOver** | Not needed | 26.3 (licensed) |
| **Rosetta 2** | Not needed | Required (`softwareupdate --install-rosetta`) |
| **Xcode CLT** | For building only | For building only |
| **Homebrew** | For building only | For building only |
| **Disk Space** | ~5 GB for build | ~5 GB for build |
| **Build Time** | 20–60 minutes | 20–60 minutes |

---

## 🤝 Contributing

Contributions are welcome! Areas where help is especially appreciated:

- **Build & deploy scripts** improvements
- **App enhancements** (FineWine menu bar app, Patcher GUI)
- **Testing** on more Apple Silicon chips and macOS versions
- **Documentation** improvements and translations

📖 **Contributing guide:** [CONTRIBUTING.md](CONTRIBUTING.md)

> **Note on Rosetta fixes:** The two Rosetta 2 signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

---

## 🔗 Quick Links

| Resource | Link |
|---|---|
| **Project Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **GitHub Repository** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases / Downloads** | [Latest Releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Issues / Bug Reports** | [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) |
| **Discussions** | [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions) |
| **YouTube Demo** | [Watch on YouTube](https://www.youtube.com/watch?v=baokvOArBKc) |

---

## ⚖️ Scope & Ethics

- **Own the game** — this is compatibility work (same category as Valve's Proton on Linux)
- **No in-game advantage** — no modified game logic, no DRM circumvention
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
- **No redistribution** of CrossOver, Apple's Game Porting Toolkit, or any game files
- **Running in unsupported configuration** may violate Terms of Service — your choice, your risk

---

## 📄 License

This project is licensed under the terms specified in [LICENSE](LICENSE). The Wine patches are LGPL-2.1 licensed (matching Wine). Third-party components retain their original licenses — see [patches/README.md](patches/README.md) for the full inventory.

---

*Last updated: 2026-09-28 | [Edit this page](https://github.com/stoicswe/Endfield_FineWine/edit/main/docs/overview.md)*

# Endfield_FineWine — Arknights: Endfield on Apple Silicon  

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

---

## What is Endfield_FineWine?

Endfield_FineWine lets you run **Arknights: Endfield** on an Apple Silicon Mac by patching a custom‑CrossOver Wine build.  
It provides the compatibility edits needed to bring the game to a near‑native macOS gaming experience, including:

* **ACE anti‑cheat** support (no cheating, just uninterrupted anti‑cheat services)  
* **DW‑Proton** patches for VMProtect/TenProtect armor and rendering  
* **D3DMetal** optimization (DX11/Vulkan → Metal translation)  
* **Rosetta 2 bug fixes** for signal handling and privileged‑instruction detection  

> *“Installs, Will Not Run”* → **Now works** (first known functional setup + full engineering write‑up).

---

## 📖 Table of Contents  

| Section | Pages |
|---------|-------|
| **Home** | [Overview](#overview) • [Quick Start](#quick-start) |
| **Getting Started** | [Requirements](#requirements) • [Installation](#installation) • [Bottle & Game Install](#bottle--game-install) • [Running the Game](#running-the-game) |
| **User Guide** | [Graphics & Performance](#graphics--performance) • [GPTK4 Upgrade](#gptk4-upgrade) • [Performance on 16 GB Macs](#performance-on-16‑gb-macs) |
| **How It Works** | [The Working Solution](#the-working-solution) • [Rosetta Signal Fixes](#rosetta-signal-fixes) • [DW‑Proton ACE Patches](#dw-proton-ace-patches) • [Patch & Script Reference](#patch--script-reference) |
| **Engineering Reference** | [CrossOver Wine Architecture](#crossover-wine-architecture) • [Building CrossOver Wine](#building-crossover-wine) • [Swapping Into CrossOver](#swapping-into-crossover) • [Graphics Backends](#graphics-backends) • [Spoofing & Detection](#spoofing--detection) |
| **Troubleshooting** | [Troubleshooting](#troubleshooting) • [Known Issues](#known-issues) |
| **Development** | [Contributing](#contributing) • [Development Setup](#development-setup) • [CI/CD Pipeline](#cicd-pipeline) • [Automated Deployment](#automated-deployment) |
| **Project History** | [Executive Summary](#executive-summary) • [Milestone 1 Results](#milestone‑1-results) • [Linux vs macOS Comparison](#linux-vs-macos-comparison) • [Stage 1 Protector Fault](#stage‑1-protector-fault) • [Risks & Roadmap](#risks-and-roadmap) |
| **References** | [Source References](#source-references) |

*(All linked pages are part of the wiki – click a title to jump straight to that section.)*

---

## 🚀 Key Features  

- **Patched Wine for Apple Silicon** – built on CrossOver 26.3 with DW‑Proton stage‑2 patches.  
- **ACE Anti‑Cheat Compatibility** – Endfield’s anti‑cheat runs uninterrupted.  
- **D3DMetal Optimisation** – DX11 → Metal pipeline for stable, high‑FPS gameplay.  
- **Rosetta 2 Bug Fixes** – two novel signal‑handling fixes (multi‑byte NOP loops & privileged `mov cr3`).  
- **Performance** – ~60 FPS on Medium at 100 % render scale on an M4 Pro (24 GB).  
- **Open‑Source Build Scripts** – fully auditable, manual deployment, and CI‑tested.  

---

## 📅 Quick Start  

### 1️⃣ Using the Patcher.app (recommended)  
1. Grab the **latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. If you have Apple’s **GPTK4 / D3DMetal** DMG mounted as “Evaluation environment for Windows games …” the patcher will automatically install it (you supply the DMG – it’s never bundled).  

### 2️⃣ Manual Build & Install (for power users)  

| Step | Command | What it does |
|------|---------|--------------|
| **Dependencies** | `brew install ...` (see [docs/installation.md](docs/installation.md)) | Xcode CLT, Homebrew, Rosetta 2 |
| **Clone & Build Wine** | `./scripts/build-wine.sh all` | Fetch, patch, configure, compile patched Wine |
| **Deploy into CrossOver** | `./scripts/swap-into-crossover.sh` | Copies patched Wine into a dedicated `/Applications/CrossOver_Endfield_Patch.app` |
| **Create Bottle** | `./scripts/create-bottle.sh` | Makes an “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync) |
| **Install Game** | Open the bottle in CrossOver GUI → install Gryphline launcher | Follow the on‑screen prompts |
| **Run** | `open /Applications/CrossOver_Endfield_Patch.app` | Choose **Launch with DirectX 11** from the dropdown next to **Start** (Vulkan is experimental) |

> **Full manual guide** – including bottle setup, launch options, and troubleshooting – lives in [docs/installation.md](docs/installation.md).

---

## 🔥 Hardware Specs & Real‑World Performance  

- **Tested on:** Apple **M4 Pro** (12‑core, 24 GB) – macOS 27.0, CrossOver 26.2/26.3  
- **Result:** ~**60 FPS** on Medium at 100 % render scale.  
- **Thermal note:** MacBook Air is **off‑limits** (no active cooling). Expect ~90 °C and a fully‑maxed CPU on any Mac; performance is CPU + RAM bound, not GPU.  

> **Deep dive** – per‑chip FPS targets, thermal behaviour, swap pressure, and optimisation tips: [docs/performance.md](docs/performance.md).

---

## 🛠️ Technical Architecture (Under the Hood)  

Curious about the inner workings without getting lost in the setup?  

- **Two novel Rosetta 2 CPU bug fixes** – skipping multi‑byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.  
- **DW‑Proton anti‑cheat port** – 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, high‑resolution QPC timing loops.  
- **Surgical module swap & dynamic linking** – only 3 Wine modules swapped; `@loader_path/../../../lib64` rpath injected for D3DMetal.  
- **Graphics translation mechanics** – DirectX 11 → Metal pipeline vs broken DX12/Vulkan paths.  

Full architectural deep‑dive: **[docs/technical.md](docs/technical.md)**  

---

## 📄 License  

| Component | License |
|-----------|---------|
| **Scripts & Documentation** (`scripts/`, `docs/`, README) | [MIT](LICENSE) |
| **Patches** (`patches/`) – modifications to Wine | **LGPL‑2.1‑or‑later** (Wine’s license) |
| **Stage2‑dwproton patches** | Retain upstream authors’ rights (origin from **dw‑proton / Dawn Winery**) |
| **Built artifacts** (patched Wine modules, MoltenVK) | LGPL‑2.1‑or‑later / Apache‑2.0 (see [patcher-app/README.md](patcher-app/README.md)) |

*This repo does **not** include Wine, CrossOver, Apple’s GPTK, or the game – you supply your own licensed copies.*

---

## 🙏 Credits  

- **[dw‑proton / Dawn Winery](https://dawn.wine/)** – Linux ACE/Endfield patches that formed the basis of stage 2.  
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** – foundation.  
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** – D3DMetal.  
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** – Vulkan‑on‑Metal layer (Apache‑2.0).  
- **WineHQ Bug 45083** reporters – prior art that framed the Rosetta VMProtect problem.  

---

## 🤝 Contributing / Upstreaming  

- The two Rosetta signal‑handling fixes are general CrossOver‑on‑Apple‑Silicon bugs – please **report them to CodeWeavers** (reference Bug 45083).  
- PRs to improve build/deploy scripts, packaging (e.g., a CXPatcher‑style overlay), and testing on more chips/macOS versions are welcome.  
- See **[CONTRIBUTING.md](CONTRIBUTING.md)** for detailed guidelines.  

---

## 📬 Support & Contact  

- **Issues & Discussions** – use the GitHub repo’s issue tracker.  
- **Discord / Slack** – if a community channel exists, link it here.  
- **Email** – optional; include a generic contact like `contact@endfieldfinewine.org`.  

---

## 🔗 Quick Navigation (Horizontal)

[Overview](#overview) • [Quick Start](#quick-start) • [Installation](#installation) • [Technical Architecture](#technical-architecture) • [License](#license) • [Credits](#credits) • [Contributing](#contributing) • [Support](#support)

---

*Welcome to Endfield_FineWine – the first documented, working solution for Arknights: Endfield on Apple Silicon. Dive in, build, test, and help keep the macOS gaming community moving forward!*
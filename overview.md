# Endfield_FineWine — Overview

Welcome to the **Home** section of the **Endfield_FineWine** wiki — the front door to the project documentation for running **Arknights: Endfield** on **Apple Silicon** Macs.

---

## 📖 What Is Endfield_FineWine?

**Endfield_FineWine** is a community project that makes **Arknights: Endfield** run on **Apple Silicon** Macs (M-series) by using a **custom-patched version of CrossOver Wine**.

> **Project description:** Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The project provides:

- **Patches** applied to [CrossOver](https://www.codeweavers.com/crossover)'s Wine (LGPL-2.1) — based on patches from the [DW-Proton](https://dawn.wine/) project
- **Scripts** to build, deploy, and launch the patched environment
- **Documentation** covering installation, troubleshooting, performance, and deep technical architecture
- A **FineWine Patcher.app** GUI that automates the whole setup

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## 🎯 The Problem

**CodeWeavers rated *Arknights: Endfield* *"Installs, Will Not Run"* on macOS**, and the community consensus was that CrossOver + Endfield was impossible.

The game was blocked by three independent layers:

1. **VMProtect / TenProtect armor** (`EndfieldBase.dll`) — anti-tamper exception-handling loops
2. **ACE Anti-Cheat** (`ACE-BASE.sys` kernel driver + user-mode services) — kernel API stubs and dispatcher spoofing
3. **Graphics translation** — DirectX 11/Vulkan → Apple Metal

This repository is the **first known working setup** for running Endfield on Apple Silicon via CrossOver, plus the full engineering write-up of how it was found.

---

## ✅ Current Status

> [!SUCCESS]
> **Working as of the latest releases.** The project has successfully brought Arknights: Endfield past the VMProtect protector, past the ACE anti-cheat, and into rendering — verified on Apple M4 Pro, M3, and 16 GB MacBook configurations.

### What this is (and is not)

> [!NOTE]
> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

> [!WARNING]
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention.

> [!CAUTION]
> Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see the [LICENSE](LICENSE)).

---

## 🧩 What the Project Does

- Applies **two novel Rosetta 2 CPU bug fixes** (multi-byte NOP skipping and privileged instruction classification) in Wine's signal handler
- Ports **dw-proton anti-cheat patches** (17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, QPC timing loops)
- Handles **surgical module swaps** into a copy of CrossOver
- Optimizes **DX11/Vulkan → Apple D3DMetal** graphics translation

### What this project does **NOT** do

> [!IMPORTANT]
> This project does **NOT** bypass the anti-cheat. It adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

---

## 🖥️ Hardware & Real-World Performance

> [!IMPORTANT]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

### Tested Configuration

| Component | Details |
|---|---|
| **Mac** | Apple M4 Pro (MacBook Pro, 12-core CPU, 24 GB) |
| **macOS** | 27.0 (tested), 26.5 |
| **CrossOver** | 26.2 / 26.3 |
| **Performance** | **~120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM |

### Performance Tiers

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core) | Custom; cap 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |

> [!TIP]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## 🚀 Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**.

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

- **Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
- **Automated Setup…** does the whole fresh install from the CrossOver selected on the main page: creates the patched copy, optionally installs Apple's GPTK4 / D3DMetal, asks you to download the Gryphline installer, lets you review bottle settings, creates the bottle in the patched app and starts the installer.

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## 🏗️ Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide?

Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:

- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops.
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.

---

## 📄 License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE).
- **Patches (`patches/`):** modifications to **Wine**, so they remain **LGPL-2.1-or-later** (Wine's license) and cannot be relicensed by this project.
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game.

---

## 🙏 Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0).
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

---

## 🧭 Where to Go Next

| Document | Description |
|---|---|
| **[Installation & Setup](docs/installation.md)** | Full requirements, building the patched Wine, deploying it into CrossOver, creating the bottle, installing the game, running it, debug logging. |
| **[Technical Architecture](docs/technical.md)** | Deep dive into the Rosetta fixes, anti-cheat port, module swap, and graphics pipeline. |
| **[Graphics & Performance](docs/graphics-performance.md)** | DirectX 11 rule, backend selection (D3DMetal/DXMT/DXVK), optional GPTK4 upgrade, measured numbers. |
| **[Troubleshooting](docs/troubleshooting.md)** | Common failures and fixes (damaged bundle, white screen, error 1114, …). |
| **[Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md)** | Measured memory/CPU/GPU behaviour on a 16 GB M4, the memory-pressure freeze, settings that play well. |
| **[NotProton Integration](docs/notproton.md)** | Running Arknights: Endfield through Steam with NotProton and the FineWine-patched CrossOver. |

---

## 🤝 Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with WineHQ Bug 45083 as reference).

PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

*This wiki documents the **Endfield_FineWine** project — Arknights: Endfield on Apple Silicon via custom-patched CrossOver Wine. Compatibility work in the same category as Valve's Proton on Linux; no in-game advantage, no modified game logic, no DRM circumvention.*
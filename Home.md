# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

Run **Arknights: Endfield** and other Windows games on an Apple Silicon Mac. This repository holds two projects that share that goal:

- **[FineWine (standalone)](#finewine-standalone)** — a standalone menu bar app with its own Wine. It needs no CrossOver and no Rosetta 2.
- **[FineWine Patcher](#finewine-patcher)** — an app that patches a copy of your licensed CrossOver so the game's protection and the **ACE anti-cheat** run on macOS as they do on Windows.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## ⚠️ Scope & Ethics

Both projects are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Project Comparison

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **What it is** | Its own app and Wine runtime | Patches for a CrossOver you own |
| **Needs CrossOver** | No | Yes, 26.3 (or the ARM preview), licensed |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes for the x64 variant |
| **macOS** | 26 or newer | 15 or newer |
| **State** | Beta | The established way to play Endfield |
| **Details** | [finewine-app/README.md](finewine-app/README.md) | [patcher-app/README.md](patcher-app/README.md) |

---

## Quick Start

### FineWine (Standalone)

A menu bar app that manages Wine prefixes, runs the programs installed in them, and makes a Mac app for each one. Its Wine runtime is built from this repository: native ARM64 Wine, FEX for x64 and 32-bit programs, DXMT for Direct3D 10/11 on Metal, and MoltenVK for Vulkan and Direct3D 12.

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip it, and move `FineWine.app` to `/Applications`.
2. Open it. FineWine lives in the menu bar; its manager window opens from there.
3. Choose **New Prefix**, pick a profile (Standard, or Arknights: Endfield), and give it a name.
4. Right-click the prefix, choose **Run Installer…**, and select the game's Windows installer. The programs it installs appear in the prefix's list.
5. Start a program from the list or from the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a copy of it; the bottle itself is not changed.

> [!NOTE]
> 32-bit Windows programs run too, which is new: installers and ordinary programs have been tried, 32-bit games have not. See the [detailed readme](finewine-app/README.md).

### FineWine Patcher

An app that turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`.
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself, asks for the Gryphline installer, creates the bottle in the patched app, and starts the installer. **Create Patched Copy…** does only the first of these.
4. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11** ([docs/installation.md](docs/installation.md#5-run-the-game)).

Building and deploying from the shell instead, without the app:

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```

Full requirements, a manual (auditable) deployment, the bottle setup, and launch options: [docs/installation.md](docs/installation.md). Problems: [docs/troubleshooting.md](docs/troubleshooting.md).

---

## Wiki Navigation

Use the links below to browse the project wiki.

### Home
- [Overview](overview)
- [Quick Start](quick_start)

### Getting Started
- [Requirements](requirements)
- [Installation](installation)
- [Bottle & Game Install](bottle_and_game_install)
- [Running the Game](running_the_game)

### User Guide
- [Graphics & Performance](graphics_and_performance)
- [GPTK4 Upgrade](gptk4_upgrade)
- [Performance on 16 GB Macs](performance_on_16gb_macs)

### How It Works
- [The Working Solution](the_working_solution)
- [Rosetta Signal Fixes](rosetta_signal_fixes)
- [DWProton ACE Patches](dwproton_ace_patches)
- [Patch & Script Reference](patch_and_script_reference)

### Engineering Reference
- [CrossOver Wine Architecture](crossover_wine_architecture)
- [Building CrossOver Wine](building_crossover_wine)
- [Swapping into CrossOver](swapping_into_crossover)
- [Graphics Backends](graphics_backends)
- [Spoofing & Detection](spoofing_and_detection)

### Troubleshooting
- [Troubleshooting](troubleshooting)
- [Known Issues](known_issues)

### Development
- [Contributing](contributing)
- [Development Setup](development_setup)
- [Running Tests](running_tests)
- [Test Coverage](test_coverage)
- [CI/CD Pipeline](ci_cd_pipeline)
- [Automated Deployment](automated_deployment)

### Project History
- [Executive Summary](executive_summary)
- [Milestone 1 Results](milestone_1_results)
- [Linux vs macOS Comparison](linux_vs_macos_comparison)
- [Stage 1 Protector Fault](stage1_protector_fault)
- [Risks & Roadmap](risks_and_roadmap)

### References
- [Source References](source_references)

---

## Key Features

- **Run Windows games on Apple Silicon** — Play Arknights: Endfield and other Windows titles natively on Mac without needing a Windows PC.
- **FineWine Standalone** — Self-contained menu bar app with its own Wine runtime; no CrossOver or Rosetta 2 required.
- **FineWine Patcher** — Patches a licensed copy of CrossOver 26.3 to support ACE anti-cheat and game protection on macOS.
- **Direct3D Support** — DXMT for D3D10/11 on Metal, MoltenVK for Vulkan and D3D12, and DXVK for D3D9 on Vulkan.
- **32-bit Support** — FineWine standalone can run 32-bit Windows installers and programs (32-bit games untested).
- **Shortcut Apps** — Create standalone Mac apps from Windows programs for Finder, Launchpad, and the Dock.
- **CrossOver Bottle Import** — Import an existing CrossOver bottle into FineWine without modifying the original.

---

## Documentation

- [docs/installation.md](docs/installation.md), [docs/troubleshooting.md](docs/troubleshooting.md) — setting up and fixing the patched CrossOver.
- [docs/technical.md](docs/technical.md) — how the CrossOver patches work: the two Rosetta 2 fixes, the anti-cheat port, the module swap, and the graphics paths.
- [docs/finewine-runtime-format.md](docs/finewine-runtime-format.md) — describing another Wine build so FineWine can use it.
- [docs/project-information/](docs/project-information/) — engineering write-ups, in the order the work was done.
- [patches/README.md](patches/README.md) — every patch and where it came from.

### Performance Highlights

**Patched CrossOver.** Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3: **120 FPS on Max settings** with **DXMT + `-force-d3d11`**, about 8–12 GB of RAM. A base M1–M4 with 16 GB reaches about 45–60 FPS on Medium/Low. ⚠️ A **MacBook Air is not recommended** (no active cooling).

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path.
>
> **DLSS on DXMT depends on the DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield; use **TAAU** or **AMD FSR3** with it. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

**FineWine standalone.** Measured layer by layer: on an Apple M3, x64 code under FEX runs integer and memory work at about native speed, and a Direct3D 11 frame of 10,000 draws takes 6.0 ms as ARM64 and 8.3 ms as x64. MSync, automatic MetalFX upscaling, and Game Mode are on by default.

More performance reading:
- [docs/performance.md](docs/performance.md) — FPS targets per chip, thermals, swap pressure, and tuning.
- [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)
# Endfield_FineWine Wiki

![Endfield_FineWine Banner](https://raw.githubusercontent.com/stoicswe/Endfield_FineWine/main/docs/screenshot_2026.09.28.png)

## 🍷 Arknights: Endfield on Apple Silicon

**Endfield_FineWine** provides custom-patched CrossOver Wine compatibility layers enabling Arknights: Endfield to run on macOS Apple Silicon with near-native performance. This project delivers the necessary patches, scripts, and documentation to bring the game's VMProtect/TenProtect anti-cheat and rendering pipeline to macOS through surgical Wine modifications and DXMT/D3DMetal translation.

<div align="center">

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

</div>

⚠️ **These patches for Crossover are provided as-is.** While the patches allow the Endfield anti-cheat to operate on macOS, usage carries associated risks. This project does **not** bypass anti-cheat but rather adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 📋 Table of Contents

| Section | Pages |
|---------|-------|
| [Home](Home) | overview, quick_start |
| [Getting Started](Getting_Started) | requirements, installation, bottle_and_game_install, running_the_game |
| [User Guide](User_Guide) | graphics_and_performance, gptk4_upgrade, performance_on_16gb_macs |
| [How It Works](How_It_Works) | the_working_solution, rosetta_signal_fixes, dwproton_ace_patches, patch_and_script_reference |
| [Engineering Reference](Engineering_Reference) | crossover_wine_architecture, building_crossover_wine, swapping_into_crossover, graphics_backends, spoofing_and_detection |
| [Troubleshooting](Troubleshooting) | troubleshooting, known_issues |
| [Development](Development) | contributing, development_setup, running_tests, test_coverage, ci_cd_pipeline, automated_deployment |
| [Project History](Project_History) | executive_summary, milestone_1_results, linux_vs_macos_comparison, stage1_protector_fault, risks_and_roadmap |
| [References](References) | source_references |

---

## 🚀 Quick Start

### 📦 Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

- **Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
- **Automated Setup…** does the whole fresh install: creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal**, asks you to download the Gryphline installer, lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app and starts the installer.

> ⚠️ **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### 🛠️ Manual Build and Installation

#### Dependencies

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

#### Build Commands

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game
```python

Full requirements, manual (auditable) deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

---

## 📊 Hardware & Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## 🏗️ Technical Architecture (Under The Hood)

Curious about how this works without cluttering the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:

- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, **calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes**, and ships an `lsass.exe` stub.
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.
- Complete subsystem research and milestone reports in [docs/](docs/).

---

## 📄 License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they remain **LGPL-2.1-or-later** (Wine's license) and cannot be relicensed by this project. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer.

---

## 👥 Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

---

## 🤝 Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">

**Need help?** Open an issue on the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine/issues) or check the [Troubleshooting](Troubleshooting) section.

</div>

---

*Generated from the Endfield_FineWine project wiki. Last updated: [Current Date]*

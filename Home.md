# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## Overview

**Endfield_FineWine** provides a set of patches, scripts, and documentation to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This project achieves what was previously considered impossible: running the game's VMProtect/TenProtect armor and **ACE anti-cheat** on macOS with near-native performance.

> ⚠️ **Important Disclaimer**: These patches are provided as-is. While they allow Endfield's anti-cheat to operate on macOS like it does on Windows, using this tool is your choice and you assume all associated risks. Running the game in an unsupported configuration may violate its Terms of Service.

### What This Project Is

- **Patches** to CrossOver's (LGPL) Wine for ACE anti-cheat compatibility
- **Scripts** to build, deploy, and automate the patched environment
- **Documentation** covering the full engineering write-up of how this was achieved
- **Compatibility work** — same category as Valve's Proton on Linux

### What This Project Is NOT

- ❌ Does **not** bypass anti-cheat
- ❌ Does **not** contain or redistribute CrossOver, Wine, Apple's GPTK, or the game
- ❌ Does **not** modify game logic or provide in-game advantages
- ❌ Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

---

## Table of Contents

### 🏠 Getting Started

| Section | Description |
|---------|-------------|
| [Overview](overview.md) | Project overview and key concepts |
| [Quick Start](quick_start.md) | Fastest path to running the game |
| [Requirements](requirements.md) | Hardware, software, and dependency requirements |
| [Installation](installation.md) | Step-by-step installation guide |
| [Bottle & Game Install](bottle_and_game_install.md) | Creating the bottle and installing the Gryphline launcher |
| [Running the Game](running_the_game.md) | Launch options and runtime configuration |

### 📖 User Guide

| Section | Description |
|---------|-------------|
| [Graphics & Performance](graphics_and_performance.md) | DXMT, D3DMetal, DLSS/FSR configuration |
| [GPTK4 Upgrade](gptk4_upgrade.md) | Installing Apple's Game Porting Toolkit 4 |
| [Performance on 16GB Macs](performance_on_16gb_macs.md) | Optimization tips for memory-constrained systems |

### ⚙️ How It Works

| Section | Description |
|---------|-------------|
| [The Working Solution](the_working_solution.md) | High-level architecture of the compatibility layer |
| [Rosetta Signal Fixes](rosetta_signal_fixes.md) | Two novel Rosetta 2 CPU bug fixes |
| [dw-proton ACE Patches](dwproton_ace_patches.md) | Anti-cheat kernel backports and spoofing |
| [Patch & Script Reference](patch_and_script_reference.md) | Complete reference for all patches and scripts |

### 🔬 Engineering Reference

| Section | Description |
|---------|-------------|
| [CrossOver Wine Architecture](crossover_wine_architecture.md) | CrossOver/Wine internals on macOS |
| [Building CrossOver Wine](building_crossover_wine.md) | Build process and toolchain details |
| [Swapping into CrossOver](swapping_into_crossover.md) | Surgical module replacement technique |
| [Graphics Backends](graphics_backends.md) | DXMT, D3DMetal, MoltenVK deep dive |
| [Spoofing & Detection](spoofing_and_detection.md) | Anti-cheat interaction and evasion |

### 🛠️ Troubleshooting

| Section | Description |
|---------|-------------|
| [Troubleshooting](troubleshooting.md) | Common issues and solutions |
| [Known Issues](known_issues.md) | Documented limitations and workarounds |

### 👨‍💻 Development

| Section | Description |
|---------|-------------|
| [Contributing](contributing.md) | How to contribute to the project |
| [Development Setup](development_setup.md) | Setting up a development environment |
| [Running Tests](running_tests.md) | Test suite execution |
| [Test Coverage](test_coverage.md) | Coverage reports and metrics |
| [CI/CD Pipeline](ci_cd_pipeline.md) | Automated build and release process |
| [Automated Deployment](automated_deployment.md) | Release automation details |

### 📜 Project History

| Section | Description |
|---------|-------------|
| [Executive Summary](executive_summary.md) | Project history and major milestones |
| [Milestone 1 Results](milestone_1_results.md) | Initial breakthrough findings |
| [Linux vs macOS Comparison](linux_vs_macos_comparison.md) | Platform differences and porting challenges |
| [Stage 1 Protector Fault](stage1_protector_fault.md) | VMProtect/TenProtect analysis |
| [Risks & Roadmap](risks_and_roadmap.md) | Future direction and known risks |

### 📚 References

| Section | Description |
|---------|-------------|
| [Source References](source_references.md) | External links, citations, and prior art |

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

| Mode | Description |
|------|-------------|
| **Create Patched Copy…** | Produces the patched CrossOver on its own (with a progress window) |
| **Automated Setup…** | Full fresh install: creates patched copy, optionally installs GPTK4/D3DMetal, downloads Gryphline installer, reviews bottle settings, creates bottle, starts installer |

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it with `scripts/launch-endfield.sh` (or the `wine` command in [Installation](installation.md#5-run-the-game)); the Gryphline launcher is only needed to install and update the game.

### Manual Build and Installation

#### Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / Time** | ~5 GB for build tree; ~10 min on 10-core M4, 1.5–2.5 h cold on 3-vCPU CI |

#### Build Commands

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. Build patched Wine (deps → fetch → patch → configure → build)

./scripts/swap-into-crossover.sh     # 2. Deploy into CrossOver copy → /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. Create "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# Then install Gryphline launcher via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. Run the game — NOT the stock CrossOver app

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in launcher: dropdown next to Start → "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

```python

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[Installation Guide](installation.md)**.

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, scrolling tail of each step's log; full logs in `build/*.log`). Piped output / CI gets plain log — set `NO_UI=1` to force it.

---

## Hardware Specs & Real-World Performance

| Configuration | Results |
|---------------|---------|
| **Tested Hardware** | Apple M4 Pro (MacBook Pro 12-core, 24 GB) |
| **macOS** | 27.0 |
| **CrossOver** | 26.2 / 26.3 |
| **Performance** | **120 FPS on Max settings** using **DXMT + `-force-d3d11`** |
| **Memory Usage** | ~8–12 GB RAM |
| **Thermals** | ~90 °C (CPU + RAM bound, not GPU) |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling)

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See [DLSS Compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

➜ See **[Performance Guide](graphics_and_performance.md)** for full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Technical Architecture Highlights

Curious about how this works under the hood? Read the **[Technical Deep Dive](the_working_solution.md)** for:

- **Two novel Rosetta 2 CPU bug fixes:** Skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops
- **ACE-CORE support:** 7 new `ntoskrnl.exe` imports, `DriverInit` call with kernel return-address bits, and `lsass.exe` stub
- **Surgical module swap & dynamic linking:** Why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes don't alter DXMT rendering

Complete subsystem research and milestone reports in the **[Project History](executive_summary.md)** section.

---

## License

| Component | License |
|-----------|---------|
| **Scripts (`scripts/`) and Documentation (`docs/`, README)** | [MIT](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license — MIT cannot relicense them) |
| **Stage 2 dw-proton patches** | Retain upstream authors' rights (Dawn Winery project) |
| **Built artifacts (FineWine Patcher.app)** | Bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) |

See [patches/README.md](patches/README.md) and [patcher-app/README.md](patcher-app/README.md) for details. This repo's source does not include Wine, CrossOver, Apple's GPTK, or the game — obtain them from their own sources under their own licenses.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches that Stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — Foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art framing the Rosetta VMProtect problem

---

## Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve build/deploy scripts, packaging (e.g., CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Support & Community

- **Issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions**: [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **Releases**: [Latest Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Video Demo**: [YouTube Walkthrough](https://www.youtube.com/watch?v=baokvOArBKc)

---

*Last updated: 2025 | Endfield_FineWine v1.2.3*

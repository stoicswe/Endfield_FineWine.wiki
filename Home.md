# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run natively on **Apple Silicon Macs** by applying a custom set of compatibility patches to **CrossOver Wine**. This project focuses on bridging the gap between Windows-exclusive game components — such as **VMProtect/TenProtect**, the **ACE anti-cheat**, and **DirectX 11/Vulkan rendering** — and macOS through **D3DMetal** and **Rosetta 2**.

This is **not** a DRM bypass or cheat tool. Instead, it modifies the Wine environment to ensure that Endfield's anti-cheat and rendering systems operate correctly within a macOS context.

> 🔗 **Latest Release Patcher**:  
> Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

---

## Table of Contents

### 🏠 Home
- [Overview](#overview)
- [Quick Start](#quick-start)

### 🚀 Getting Started
- [Requirements](requirements.md)
- [Installation](installation.md)
- [Bottle & Game Installation](bottle_and_game_install.md)
- [Running the Game](running_the_game.md)

### 🎮 User Guide
- [Graphics & Performance](graphics_and_performance.md)
- [GPTK4 Upgrade](gptk4_upgrade.md)
- [Performance on 16GB Macs](performance_on_16gb_macs.md)

### ⚙️ How It Works
- [The Working Solution](the_working_solution.md)
- [Rosetta Signal Fixes](rosetta_signal_fixes.md)
- [DW-Proton ACE Patches](dwproton_ace_patches.md)
- [Patch & Script Reference](patch_and_script_reference.md)

### 🛠 Engineering Reference
- [CrossOver Wine Architecture](crossover_wine_architecture.md)
- [Building CrossOver Wine](building_crossover_wine.md)
- [Swapping Into CrossOver](swapping_into_crossover.md)
- [Graphics Backends](graphics_backends.md)
- [Spoofing & Detection](spoofing_and_detection.md)

### ❓ Troubleshooting
- [Troubleshooting Guide](troubleshooting.md)
- [Known Issues](known_issues.md)

### 💻 Development
- [Contributing](contributing.md)
- [Development Setup](development_setup.md)
- [CI/CD Pipeline](ci_cd_pipeline.md)
- [Automated Deployment](automated_deployment.md)

### 📜 Project History
- [Executive Summary](executive_summary.md)
- [Milestone 1 Results](milestone_1_results.md)
- [Linux vs macOS Comparison](linux_vs_macos_comparison.md)
- [Stage 1 Protector Fault](stage1_protector_fault.md)
- [Risks & Roadmap](risks_and_roadmap.md)

### 📘 References
- [Source References](source_references.md)

---

## Key Features

- ✅ Runs **Arknights: Endfield** on **Apple Silicon Macs**
- ✅ Custom-patched **CrossOver Wine** with full **ACE anti-cheat** support
- ✅ Optimized **DirectX 11 → Metal** translation via **D3DMetal**
- ✅ Fixes for **Rosetta 2 CPU bugs** affecting VMProtect/TenProtect
- ✅ Surgical module swaps with minimal footprint
- ✅ Full documentation and reproducible builds
- ✅ No DRM circumvention — ethical compatibility layer

---

## Quick Start

### Option 1: Using the Patcher App (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Option 2: Manual Build and Installation

#### Prerequisites

| Requirement           | Details                                                                 |
|-----------------------|-------------------------------------------------------------------------|
| **Hardware**          | Apple Silicon (M-series); Intel not supported                           |
| **macOS Version**     | 15 (Sequoia) or newer — tested on 27.0 / 26.5                           |
| **Rosetta 2**         | Required: `softwareupdate --install-rosetta --agree-to-license`         |
| **CrossOver**         | Version **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh)                |
| **Disk / Time**       | ~5 GB for the build tree; ~10 min on a 10-core M4                       |

#### Steps

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. Build the patched Wine
./scripts/swap-into-crossover.sh     # 2. Deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. Create the "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app   # 4. Run the game
```

> 📝 For full instructions, see [Installation Guide](installation.md).

---

## Technical Highlights

Curious how this works? Here's a sneak peek:

- **Two novel Rosetta 2 CPU bug fixes**: Skips multi-byte `0F 1F` NOP exception loops and fixes privileged `mov cr3` opcode classification.
- **DW-Proton anti-cheat port**: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops.
- **Surgical module swap**: Only 3 Wine modules are swapped, with injected `@loader_path/../../../lib64` rpath for D3DMetal loading.
- **Graphics translation**: Direct DirectX 11 → Metal pipeline optimized for Apple GPUs.

📘 Read more in the [Technical Deep Dive](the_working_solution.md).

---

## Performance Snapshot

Tested on an **Apple M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

- **~60 FPS on Medium** at 100% render scale
- ⚠️ **MacBook Air is OFF-LIMITS** due to lack of active cooling
- Performance is **CPU + RAM bound**, not GPU-bound

📊 See [Performance Breakdown](graphics_and_performance.md) for details.

---

## License

- **Scripts and Documentation**: [MIT](LICENSE)
- **Patches**: Modifications to Wine — licensed under **LGPL-2.1-or-later**
- **Patcher App**: Bundles patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**)

See [patches/README.md](patches/README.md) and [patcher-app/README.md](patcher-app/README.md) for details.

---

## Contributing

We welcome contributions! Whether it's improving build scripts, expanding testing across devices, or refining documentation — your help is appreciated.

See [Contributing Guidelines](contributing.md) to get started.

---

## Stay Connected

- 🔗 [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- 🐛 [Report Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- 🧪 [Join Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)

---

*Not affiliated with Gryphline, Hypergryph, Tencent, CodeWeavers, or Apple. This project is community-driven compatibility engineering.*
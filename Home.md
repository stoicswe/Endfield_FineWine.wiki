# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides compatibility patches, build scripts, and documentation to bring Arknights: Endfield to macOS. It builds on patches from the **DW-Proton** project to support VMProtect/TenProtect, the **ACE anti-cheat**, and rendering commands, while optimizing translated calls from DX11/Vulkan to Apple's **D3DMetal** (primarily via DXMT).

> ⚠️ **Disclaimer:** These patches for CrossOver are provided as-is. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, use of this tool is at your own risk. This project does **NOT** bypass anti-cheat; it adjusts the CrossOver environment so Endfield's anti-cheat services can run uninterrupted. Running the game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

> **What this is:** a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Wiki Navigation

Use the links below to explore the project documentation.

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

- **Apple Silicon (M-series) support** — patched CrossOver Wine builds for macOS on Apple Silicon; Intel is not supported.
- **ACE anti-cheat compatibility** — ports from the DW-Proton project enable Endfield's anti-cheat to run under macOS without bypassing it.
- **Rosetta 2 signal-handling fixes** — novel fixes for multi-byte NOP exception loops and privileged `mov cr3` opcode classification.
- **Graphics translation** — DXMT (`-force-d3d11`) provides a native D3D11→Metal path; GPTK4/D3DMetal is optional and upgrades the separate D3DMetal backend.
- **Double-clickable launcher** — releases ship `Arknights.Endfield.app.zip`, a double-clickable launcher alias you can drop next to the patched app.
- **Open build & deploy scripts** — auditable scripts for building patched Wine, swapping it into CrossOver, creating bottles, and launching the game.

---

## Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

> ⚠️ **MacBook Air is off-limits** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** first (or AMD FSR3 if you prefer its image) for upscaling.

➜ See **[Performance](graphics_and_performance)** for the full breakdown: per-chip FPS targets, thermal behavior, swap pressure, and optimization tips.

---

## Quick Start

### Option 1: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Releases (and nightlies) also ship **`Arknights.Endfield.app.zip`** — the double-clickable launcher alias — which you can drop next to the patched app.

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

It also drops a **double-clickable `Arknights Endfield.app`** next to the patched CrossOver that opens the Gryphline launcher through the direct wine path. Use it to install, update, and play. To start the game directly once installed, use `scripts/launch-endfield.sh`.

### Option 2: Manual Build and Installation

#### Dependencies
| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
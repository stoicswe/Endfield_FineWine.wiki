# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. Patches from the `DW-Proton` project form the basis for getting the game's VMProtect/TenProtect armor, **ACE anti-cheat**, and rendering commands to run properly on macOS.

> ⚠️ **Important Notice:** These patches for CrossOver are provided as-is. While they allow the Endfield anti-cheat to operate on macOS like on Windows, using this tool is your choice and you take on the associated risks. This project does **NOT** bypass anticheat but adjusts the CrossOver environment to allow Endfield's anticheat services to run uninterrupted.

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Getting Started](#getting-started)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [Bottle and Game Install](#bottle-and-game-install)
  - [Running the Game](#running-the-game)
- [User Guide](#user-guide)
  - [Graphics and Performance](#graphics-and-performance)
  - [GPTK4 Upgrade](#gptk4-upgrade)
  - [Performance on 16GB MACs](#performance-on-16gb-macs)
- [How It Works](#how-it-works)
  - [The Working Solution](#the-working-solution)
  - [Rosetta Signal Fixes](#rosetta-signal-fixes)
  - [DWProton ACE Patches](#dwproton-ace-patches)
  - [Patch and Script Reference](#patch-and-script-reference)
- [Engineering Reference](#engineering-reference)
  - [CrossOver Wine Architecture](#crossover-wine-architecture)
  - [Building CrossOver Wine](#building-crossover-wine)
  - [Swapping Into CrossOver](#swapping-into-crossover)
  - [Graphics Backends](#graphics-backends)
  - [Spoofing and Detection](#spoofing-and-detection)
- [Troubleshooting](#troubleshooting)
  - [Troubleshooting](#troubleshooting)
  - [Known Issues](#known-issues)
- [Development](#development)
  - [Contributing](#contributing)
  - [Development Setup](#development-setup)
  - [Running Tests](#running-tests)
  - [Test Coverage](#test-coverage)
  - [CI/CD Pipeline](#ci-cd-pipeline)
  - [Automated Deployment](#automated-deployment)
- [Project History](#project-history)
  - [Executive Summary](#executive-summary)
  - [Milestone 1 Results](#milestone-1-results)
  - [Linux vs macOS Comparison](#linux-vs-macos-comparison)
  - [Stage1 Protector Fault](#stage1-protector-fault)
  - [Risks and Roadmap](#risks-and-roadmap)
- [References](#references)
  - [Source References](#source-references)

## Overview

Endfield_FineWine is a set of **patches** to CrossOver's (LGPL) Wine, along with **scripts** and **documentation** to build and deploy them. It enables running **Arknights: Endfield** on Apple Silicon Macs by addressing compatibility issues, particularly around the game's anti-cheat system and rendering commands.

### Key Features

- **Custom-Patched CrossOver Wine**: Adjustments to allow Endfield's ACE anti-cheat to run on macOS.
- **DW-Proton Based Patches**: Utilizes patches from the DW-Proton project for VMProtect/TenProtect armor and rendering.
- **DXMT Graphics Translation**: Implements DXMT for D3D11→Metal translation, with optional GPTK4/D3DMetal support.
- **Automated Setup**: The Patcher.app can automate the entire setup process, including creating a patched CrossOver and setting up the game bottle.
- **Performance Optimization**: Achieves up to 120 FPS on Max settings on M4 Pro hardware with DXMT and `-force-d3d11`.

### Important Notes

- **Scope & Ethics**: This is compatibility work similar to Valve's Proton on Linux. It does not modify game logic, bypass DRM, or provide in-game advantages. Running the game in an unsupported configuration may violate its Terms of Service.
- **Licensing**: Scripts and documentation are MIT licensed. Patches are LGPL-2.1-or-later due to Wine's license. The project does not include or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install
> the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates
> with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the
> stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created
> (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Use **Create Patched Copy…** to produce the patched CrossOver.
3. Use **Automated Setup…** for a full fresh install, which includes:
  - Creating the patched CrossOver.
  - Optionally installing Apple's GPTK4 / D3DMetal 4 (link provided).
  - Downloading the Gryphline installer.
  - Creating the bottle with recommended settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync).
  - Starting the installer.

### Manual Build and Installation

For those who prefer a manual approach, follow these steps:

1. **Dependencies**: Ensure you have an Apple Silicon Mac, macOS 15+, Rosetta 2, CrossOver 26.3, and Xcode CLT/Homebrew.
2. **Clone and Build**:
   ```bash
   git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
   ./scripts/build-wine.sh all
```bash
3. **Deploy into CrossOver**:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
4. **Create Bottle**:
   ```bash
   ./scripts/create-bottle.sh
```bash
5. **Run the Game**: Use the patched CrossOver app to start the game.

For detailed instructions, see [docs/installation.md](docs/installation.md).

## Getting Started

### Requirements

- **Hardware**: Apple Silicon (M-series); Intel Macs are not supported.
- **macOS**: 15 (Sequoia) or newer (tested on 27.0 / 26.5).
- **Rosetta 2**: Required; install with `softwareupdate --install-rosetta --agree-to-license`.
- **CrossOver**: 26.3, licensed, from [CodeWeavers](https://www.codeweavers.com/crossover).
- **Development Tools**: Xcode CLT or Homebrew.
- **Disk Space**: ~5 GB for the build tree.

### Installation

Follow the [installation guide](docs/installation.md) for a step-by-step manual deployment.

### Bottle and Game Install

After setting up the patched CrossOver, create a bottle with the recommended settings and install the Gryphline launcher. Detailed instructions are in [docs/bottle_and_game_install.md](docs/bottle_and_game_install.md).

### Running the Game

Once installed, run the game using the patched CrossOver. For launch options and troubleshooting, see [docs/running_the_game.md](docs/running_the_game.md).

## User Guide

### Graphics and Performance

For optimal graphics settings and performance, refer to [docs/graphics_and_performance.md](docs/graphics_and_performance.md). The project supports DXMT and D3DMetal backends, with recommendations for different hardware configurations.

### GPTK4 Upgrade

GPTK4 is optional when using DXMT. It only affects the separate D3DMetal path. See [docs/gptk4_upgrade.md](docs/gptk4_upgrade.md) for details.

### Performance on 16GB MACs

Performance on 16GB RAM Macs is covered in [docs/performance_on_16gb_macs.md](docs/performance_on_16gb_macs.md), including swap pressure and optimization tips.

## How It Works

### The Working Solution

An overview of the solution architecture is provided in [docs/the_working_solution.md](docs/the_working_solution.md).

### Rosetta Signal Fixes

Two novel Rosetta 2 CPU bug fixes are implemented to handle signal exceptions and privileged opcode classification. Details are in [docs/rosetta_signal_fixes.md](docs/rosetta_signal_fixes.md).

### DWProton ACE Patches

The project ports 17 `ntoskrnl.exe` kernel backports and other components from DW-Proton to support the ACE anti-cheat. See [docs/dwproton_ace_patches.md](docs/dwproton_ace_patches.md).

### Patch and Script Reference

A reference for all patches and scripts is available in [docs/patch_and_script_reference.md](docs/patch_and_script_reference.md).

## Engineering Reference

### CrossOver Wine Architecture

The architecture of the patched Wine and how it integrates with CrossOver is explained in [docs/crossover_wine_architecture.md](docs/crossover_wine_architecture.md).

### Building CrossOver Wine

Build instructions and configuration options are in [docs/building_crossover_wine.md](docs/building_crossover_wine.md).

### Swapping Into CrossOver

The process of deploying the patched Wine into CrossOver is detailed in [docs/swapping_into_crossover.md](docs/swapping_into_crossover.md).

### Graphics Backends

Information on DXMT and D3DMetal backends is in [docs/graphics_backends.md](docs/graphics_backends.md).

### Spoofing and Detection

How the project handles detection and spoofing is covered in [docs/spoofing_and_detection.md](docs/spoofing_and_detection.md).

## Troubleshooting

### Troubleshooting

Common issues and solutions are in [docs/troubleshooting.md](docs/troubleshooting.md).

### Known Issues

A list of known issues and workarounds is available in [docs/known_issues.md](docs/known_issues.md).

## Development

### Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for ways to contribute.

### Development Setup

Setup instructions for developers are in [docs/development_setup.md](docs/development_setup.md).

### Running Tests

Test procedures are in [docs/running_tests.md](docs/running_tests.md).

### Test Coverage

Test coverage details are in [docs/test_coverage.md](docs/test_coverage.md).

### CI/CD Pipeline

Information on the CI/CD pipeline is in [docs/ci_cd_pipeline.md](docs/ci_cd_pipeline.md).

### Automated Deployment

Automated deployment processes are in [docs/automated_deployment.md](docs/automated_deployment.md).

## Project History

### Executive Summary

The project history and executive summary are in [docs/executive_summary.md](docs/executive_summary.md).

### Milestone 1 Results

Results from the first milestone are in [docs/milestone_1_results.md](docs/milestone_1_results.md).

### Linux vs macOS Comparison

A comparison between Linux and macOS implementations is in [docs/linux_vs_macos_comparison.md](docs/linux_vs_macos_comparison.md).

### Stage1 Protector Fault

Details on the Stage1 protector fault are in [docs/stage1_protector_fault.md](docs/stage1_protector_fault.md).

### Risks and Roadmap

The risks and future roadmap are in [docs/risks_and_roadmap.md](docs/risks_and_roadmap.md).

## References

### Source References

A list of source references and further reading is in [docs/source_references.md](docs/source_references.md).

---

## Support and Contact

For questions, bug reports, or contributions, please visit the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine) or open an issue. You can also join the community discussions on the GitHub forums.

**Disclaimer**: This project is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. Use at your own risk.

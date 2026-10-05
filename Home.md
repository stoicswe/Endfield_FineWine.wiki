# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

## Overview

Welcome to the official wiki for **Endfield_FineWine**. This project enables you to run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**.

Our goal is to provide the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. Patches by the `DW-Proton` project have been used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.

> **Note:** This project does **NOT** bypass anticheat. It adjusts the CrossOver environment to allow for Endfield's anticheat services to run uninterrupted, while optimizing translated calls from DX11/Vulkan to Apple's **D3DMetal**.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

---

## Wiki Navigation

Use the table of contents below to navigate the full documentation suite.

| Section | Pages |
| :--- | :--- |
| **[Home](#)** | [Overview](#overview), [Quick Start](#quick-start) |
| **[Getting Started](getting-started/requirements)** | [Requirements](getting-started/requirements), [Installation](getting-started/installation), [Bottle & Game Install](getting-started/bottle_and_game_install), [Running the Game](getting-started/running_the_game) |
| **[User Guide](user-guide/graphics_and_performance)** | [Graphics & Performance](user-guide/graphics_and_performance), [GPTK4 Upgrade](user-guide/gptk4_upgrade), [Performance on 16GB Macs](user-guide/performance_on_16gb_macs) |
| **[How It Works](how-it-works/the_working_solution)** | [The Working Solution](how-it-works/the_working_solution), [Rosetta Signal Fixes](how-it-works/rosetta_signal_fixes), [DWProton ACE Patches](how-it-works/dwproton_ace_patches), [Patch & Script Reference](how-it-works/patch_and_script_reference) |
| **[Engineering Reference](engineering-reference/crossover_wine_architecture)** | [CrossOver Wine Architecture](engineering-reference/crossover_wine_architecture), [Building CrossOver Wine](engineering-reference/building_crossover_wine), [Swapping into CrossOver](engineering-reference/swapping_into_crossover), [Graphics Backends](engineering-reference/graphics_backends), [Spoofing & Detection](engineering-reference/spoofing_and_detection) |
| **[Troubleshooting](troubleshooting/troubleshooting)** | [Troubleshooting
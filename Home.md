# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the compatibility edits needed to bring Arknights: Endfield to a near-native macOS gaming experience.

Patches from the **DW-Proton** project form the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS. This project does **NOT** bypass anti-cheat; it adjusts the CrossOver environment so Endfield's anti-cheat services can run uninterrupted. We additionally optimize translated calls from DX11/Vulkan to Apple's **D3DMetal**.

> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## ⚠️ Important Notice

> These patches for CrossOver are provided as-is. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

---

## What This Project Is

> A set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Hardware Specs & Real-World Performance](#hardware-specs--real-world-performance)
- [Quick Start](#quick-start)
- [Wiki Navigation](#wiki-navigation)
- [Technical Architecture Overview](#technical-architecture-overview)
- [License](#license)
- [Credits](#credits)
- [Contributing](#contributing)
- [Support & Contact](#support--contact)

---

## Key Features

- **Apple Silicon support:** Runs Arknights: Endfield on M-series Macs via patched CrossOver Wine (Intel is not supported).
- **ACE anti-cheat compatibility:** Enables Endfield's anti-cheat to operate on macOS without bypassing or modifying it.
- **Graphics backends:** Supports DXMT (`-force-d3d11`) and D3DMetal, with optional Apple GPTK4 upgrades.
- **Automated tooling:** `Patcher.app` and build scripts handle patching, deployment, bottle creation, and launching.
- **Open source:** Tooling under GPL-3.0-or-later; Wine patches remain LGPL-2.1-or-later.

---

## Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

- **120 FPS on Max settings** using **DXMT + `-force-d3d11`**
- **~8–12 GB RAM** usage
- ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling)
- Expect ~90 °C thermals; performance is **CPU + RAM bound**, not GPU bound

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation. GPTK4 only changes the separate D3DMetal path. Stock DXMT in CrossOver 26.3 may require TAAU or FSR3 instead of DLSS due to an NGX resource-parameter bug.

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behavior, swap pressure, and optimization tips.

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Option 1: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** — produces the patched CrossOver on its own (with a progress window).
2. **Automated Setup…** — performs the full fresh install:
   - Creates the patched copy
   - Optionally installs Apple's GPTK4 / D3DMetal (you supply the DMG; it is never bundled)
   - Prompts you to download the Gryphline installer
   - Lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
   - Creates the bottle in the patched app and starts the installer
3. Once installed, start the game with `scripts/launch-endfield.sh` (or the `wine` command in [docs/installation.md](docs/installation.md#5-run-the-game)). The Gryphline launcher is only needed to install and update the game.

### Option 2: Manual Build & Installation

#### Dependencies

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com
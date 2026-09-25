# Endfield_FineWine Wiki

![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg) ![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg) ![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)

## Project Overview

**Endfield_FineWine** — Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Key Features

- **Custom-patched Wine** enabling Arknights: Endfield on Apple Silicon macOS
- **ACE anti-cheat compatibility** through dw-proton kernel backports
- **D3DMetal** graphics translation (DirectX 11 → Metal)
- **Near-native performance** (~60 FPS on Medium at 100% render scale on M4 Pro)
- **Full engineering documentation** of compatibility solutions
- **Open-source scripts** and build automation

---

## Quick Start

### Using the Patcher.app
Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for build tree; ~10 min on 10-core M4 |

#### Build Steps

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # Build patched Wine

./scripts/swap-into-crossover.sh     # Deploy into CrossOver app

./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle

open /Applications/CrossOver_Endfield_Patch.app   # Launch the game
```

Full requirements, manual deployment, bottle setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Navigation

### Table of Contents

| Section | Pages |
|---|---|
| **[Home]()** | This page |
| **[Getting Started](getting_started)** | Requirements, Installation, Bottle & Game Install, Running the Game |
| **[User Guide](user_guide)** | Graphics & Performance, GPTK4 Upgrade, Performance on 16GB Macs |
| **[How It Works](how_it_works)** | The Working Solution, Rosetta Signal Fixes, dw-proton ACE Patches, Patch & Script Reference |
| **[Engineering Reference](engineering_reference)** | CrossOver Wine Architecture, Building Crossover Wine, Swapping into Crossover, Graphics Backends, Spoofing & Detection |
| **[Troubleshooting](troubleshooting)** | Troubleshooting, Known Issues |
| **[Development](development)** | Contributing, Development Setup, CI/CD Pipeline, Automated Deployment |
| **[Project History](project_history)** | Executive Summary, Milestone 1 Results, Linux vs macOS Comparison, Stage1 Protector Fault, Risks & Roadmap |
| **[References](references)** | Source References |

---

## Hardware & Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — ~**60 FPS on Medium** at 100% render scale.

⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals and a fully maxed CPU on any Mac; performance is CPU + RAM bound, not GPU.

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Need Help?

- **Documentation:** Browse the [docs/](docs/) directory
- **Issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussion:** [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **License:** [LICENSE](LICENSE)

---

*Last updated: [Current Date]*

*This wiki is generated automatically from the [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) repository.*
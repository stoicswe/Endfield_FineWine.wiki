# Endfield_FineWine — Development Documentation

> **Status:** ✅ Working (as of 2026‑09‑23). Verified on an Apple **M4 Pro** (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and a base M4 with 16 GB.

This document consolidates the development workflow, architecture, testing, CI/CD, contribution, and release processes for the **Endfield_FineWine** project. It is organized around the ten requirements you specified.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci-cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting Tips](#7-debugging-and-troubleshooting-tips)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Links to Development Tools](#10-links-to-development-tools)

---

## 1. Development Environment Setup

### Hardware Requirements

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M‑series: M1/M2/M3/M4) | Intel is **not supported**. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 | Rosetta 2 is required. |
| **Rosetta 2** | Installed & active | `softwareupdate --install-rosetta --agree-to-license` |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10‑core M4, longer on fewer cores | Cold build on a 3‑vCPU CI runner takes ~1.5–2.5 h. |

### Software Prerequisites

| Component | Version / Source |
|---|---|
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `[brew.sh](https://brew.sh)` (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |
| **GPTK4** *(highly recommended)* | Apple’s Game Porting Toolkit 4 (optional, see §4) |

### Build Steps

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 3. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the bottle and install the game

./scripts/create-bottle.sh

# 5. Run the game (from the patched CrossOver app, not the stock one)

open /Applications/CrossOver_Endfield_Patch.app
```bash

> **Tip:** For a GUI‑driven experience, use the **FineWine Patcher.app** (bundled in releases). It automates steps 2–4 and offers an optional GPTK4 / D3DMetal 4 installation step.

### Dependencies (Homebrew)

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libs

brew install freetype gnutls molten-vk sdl2
```yaml

⚠️ **Critical:** Homebrew’s `bison` must be **≥ 3.0** and ahead of macOS’s system bison (2.3) on PATH, or configure will fail. Verify with `which bison`.

---

## 2. Coding Standards and Guidelines

### Documentation Conventions

- **Confidence tagging:** Every claim that matters is tagged inline as `[confidence: high]`, `[confidence: medium]`, or `[confidence: low]`. This is especially important when primary evidence comes from Linux/Proton sources and macOS behavior is inferred.
- **⚠️ VERIFIER CAUTION:** Mark places where adversarial fact‑checking downgraded, corrected, or refuted the original research. Several are load‑bearing.
- **macOS‑specific unknowns:** Explicitly called out because nearly all primary evidence is Linux/Proton.
- **Docs numbered `00`–`09`** were written during the research phase; `10`–`14` track implementation results. The unnumbered pages (`installation.md`, `graphics-performance.md`, `troubleshooting.md`) are the user‑facing guides.

### Licensing

| Component | License |
|---|---|
| Original project tooling, scripts, documentation, patcher UI | **GNU GPL‑3.0‑or‑later** |
| Patches (`patches/`) | **LGPL‑2.1‑or‑later** (Wine’s license); cannot be relicensed by this project |
| MoltenVK (bundled) | **Apache‑2.0** |
| CrossOver, Wine, Apple’s GPTK, the game | Their own licensed copies (not bundled) |

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve’s Proton on Linux) — no in‑game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).

### Patch Provenance

- Patches originate from the **dw‑proton (Dawn Win

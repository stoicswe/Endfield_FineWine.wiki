# Endfield_FineWine — Development Documentation

This document covers the development lifecycle of **Endfield_FineWine**, a project that provides custom-patched CrossOver Wine builds enabling **Arknights: Endfield** to run on Apple Silicon Macs.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
9. [Build and Release Processes](#build-and-release-processes)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools and Resources](#development-tools-and-resources)

---

## Project Overview

**Endfield_FineWine** is a compatibility project that ports custom Wine patches (derived from the [dw-proton](https://dawn.wine/) project by Dawn Winery) into a custom-patched CrossOver Wine build, allowing *Arknights: Endfield* to run on Apple Silicon Macs.

**Core purpose:** Bring the game's VMProtect/TenProtect armor, ACE anti-cheat, and DX11/Vulkan rendering to run under CrossOver on Apple Silicon.

**Key facts:**

- **Status:** Working solution (as of the latest research phase) — the game reaches login and gameplay.
- **Patches used as basis:** `DW-Proton` project patches.
- **Anti-cheat handling:** Does **NOT** bypass anti-cheat; adjusts the CrossOver environment so ACE services run uninterrupted.
- **Graphics:** Optimizes translated calls from DX11/Vulkan to Apple's D3DMetal.

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |
| **GPTK4** | Optional, highly recommended — Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM) |

### 1.2 Initial Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```python

### 1.3 Build Dependencies

The build script runs a staged pipeline. Individual steps:

```bash
./scripts/build-wine.sh deps

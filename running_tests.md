# Endfield_FineWine — Development Documentation

This document is the single source of truth for **developing** Endfield_FineWine: how to set up a development environment, how the code is structured, standards, testing, CI/CD, debugging, building, releasing, and contributing.

For the user-facing quick start, see the [project README](../README.md). For the engineering deep-dive, see the [docs index](docs/README.md).

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure and Architecture](#2-project-structure-and-architecture)
3. [Coding Standards and Guidelines](#3-coding-standards-and-guidelines)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting Tips](#7-debugging-and-troubleshooting-tips)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools and Resources](#10-development-tools-and-resources)

---

## 1. Development Environment Setup

### 1.1 Overview

Endfield_FineWine develops a **custom-patched CrossOver Wine** that allows *Arknights: Endfield* to run on Apple Silicon macOS. Development therefore requires a full Apple Silicon toolchain: macOS, Homebrew, CrossOver 26.3, Rosetta 2, and the ability to build Wine from source.

### 1.2 Hardware Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### 1.3 macOS Environment Setup

```bash

# Rosetta 2 (required — the patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon → /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Standard toolchain deps for the Wine build

brew install bison mingw-wine64 meson pkg-config git make flex
```bash

> **Note:** The build intentionally uses a **64-bit-only Wine** with the **standard toolchain** — no `cx-llvm` / `win32on64` custom compiler is needed because Endfield is 64-bit only. See [docs/installation.md](docs/installation.md).

### 1.4 CrossOver Setup

1. Install **CrossOver 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Create the bottle via the patched app (see [Quick Start](../README.md#quick-start)).
3. Keep in mind the **fresh-install ordering rule**: patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the **patched** app. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle/launcher made in the stock app keeps opening the stock CrossOver.

### 1.5 Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```bash

Step-by-step build phases:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### 1.6 Running the Game During Development

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 1.7 Development Environment Checklist

- [ ] Apple Silicon Mac running macOS 15+ (Sequoia) or newer
- [ ] Rosetta 2 installed
- [ ] CrossOver 26.3 installed and licensed
- [ ] Xcode CLT + Homebrew installed
- [ ] ~5 GB free disk space for the build tree
- [ ] Patched CrossOver built and swapped (`CrossOver_Endfield_Patch.app`)
- [ ] Bottle `Arknights Endfield` created and configured

---

## 2. Project Structure and Architecture

### 2.1 Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                  # Release/CI helper scripts (Python)
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                # CI/CD
│       ├── build.yml

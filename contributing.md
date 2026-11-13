# Endfield_FineWine — Development Documentation

Comprehensive development documentation for the Endfield_FineWine project: a set of patches to CrossOver's (LGPL) Wine, plus scripts, a Swift patcher app, and documentation, that let **Arknights: Endfield** run on Apple Silicon macOS.

> **Scope reminder:** this repository does *not* contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each. Patches in `patches/` remain **LGPL-2.1-or-later** (Wine's license); the project's own tooling, scripts, docs, and patcher UI are **GPL-3.0-or-later**. See [LICENSE](LICENSE) and [patches/README.md](patches/README.md).

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Build Process](#4-build-process)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Debugging & Troubleshooting](#7-debugging--troubleshooting)
8. [Release Process](#8-release-process)
9. [Contribution & Code Review Guidelines](#9-contribution--code-review-guidelines)
10. [Development Tools & Links](#10-development-tools--links)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Value |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required (the patched Wine is x86_64) |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 (1.5–2.5 h cold on the 3-vCPU CI runner) |

> [!WARNING]
> **MacBook Air is off-limits** for testing — no active cooling. Expect ~90 °C thermals under sustained play; performance is CPU + RAM bound, not GPU bound. See [docs/performance.md](docs/performance.md).

### 1.2 Initial Setup

```bash

# 1. Install Rosetta 2 (required for the x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# 2. Install toolchain

xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 4. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 5. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # -> /Applications/CrossOver_Endfield_Patch.app

# 6. Create the game bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync
```python

### 1.3 Build Script Behaviour

The build scripts render a **live dashboard** in the terminal (step checklist, progress bars, a scrolling tail of each step's log). Piped output and CI get the plain log instead:

```bash
NO_UI=1 ./scripts/build-wine.sh all   # force plain log output
```python

Full output of every step is always written to `build/<step>.log`.

### 1.4 Optional: GPTK4 / D3DMetal 4

Apple's GPTK4 is **never bundled** (licensing). Mount the *"Evaluation environment for Windows games …"* DMG first; the patcher or `swap-into-crossover.sh` reads it from the copy you supply:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

> [!NOTE]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## 2. Project Structure & Architecture

### 2.1 Directory Layout

```bash
Endfield_FineWine/
├── patcher-app/                  # FineWine Patcher.app (SwiftPM, SwiftUI)
│   ├── Sources/FineWinePatcher/  # PatcherEngine.swift, ContentView.swift, ModChain.swift, …
│   ├── Tests/FineWinePatcherTests/
│   ├── scripts/
│   │   ├── verify-app-payload.py         # verifies the patched payload inside the .app
│   │   └── check-telemetry-privacy.py    # checks the app for telemetry/privacy leaks
│   └── README.md
├── scripts/                      # build / deploy / launch / diagnostics (bash + helpers)
│   ├── build-wine.sh             # deps -> fetch -> patch -> configure -> build
│   ├── swap-into-crossover.sh    # deploy modules into a CrossOver copy + re-seal
│   ├── create-bottle.sh          # create the "Arknights Endfield" bottle
│   ├── launch-endfield.sh        # reference direct-launch helper (unsupported path)
│   ├── notproton-register.sh     # Steam/NotProton integration
│   ├── build-moltenvk.sh         # build the patched MoltenVK
│   ├── package.sh / apply-modules.sh
│   ├── 01-capture-failure.sh     # failure-log capture helper
│   └── lib/                      # shared helpers (e.g. menu-helper.sh)
├── patches/                      # Wine patches (LGPL-2.1-or-later)
│   ├── x64/stage1-macos/         # the two novel Rosetta 2 signal fixes
│   ├── x64/stage2-dwproton/      # dw-proton ACE port (incl. ace-core/)
│   ├── ARM/                      # CrossOver ARM (experimental) patches
│   └── README.md
├── tests/
│   └── test-msync-waitall.py     # MSync wait-all behaviour test
├── docs/                         # user guides + engineering write-up
│   ├── technical.md, performance.md, installation.md,
│   ├── troubleshooting.md, graphics-performance.md, notproton.md
│   ├── project-information/      # numbered research/milestone reports (00–19)
│   └── mod-injection/            # XXMI/EFMI mod-loading research
├── .github/
│   ├── workflows/                # build.yml, nightly.yml, update-wiki.yml
│   └── scripts/                  # CI automation (Python)
└── README.md, LICENSE, CONTRIBUTING.md
```python

### 2.2 Architecture Overview

The solution combines **two novel Rosetta 2 signal-handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic-linker `LC_RPATH` corrections, and a **surgical module swap** into CrossOver:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal

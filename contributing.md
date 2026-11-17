# Endfield_FineWine — Developer Documentation

> **Audience:** contributors, maintainers, and anyone building, testing, or extending the patched CrossOver Wine stack that runs **Arknights: Endfield** on Apple Silicon macOS.
>
> **Scope:** this document covers the development environment, repository architecture, coding standards, build and test procedures, CI/CD, release engineering, debugging, and code review. For end-user instructions see [`docs/installation.md`](docs/installation.md); for the engineering narrative see [`docs/13-working-solution.md`](docs/13-working-solution.md).

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Building the Project](#4-building-the-project)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Release Process](#7-release-process)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Development Tools & Links](#11-development-tools--links)
12. [Appendix: Glossary](#12-appendix-glossary)

---

## 1. Development Environment Setup

### 1.1 Hardware and OS requirements

| Component | Requirement | Notes |
|---|---|---|
| **CPU** | Apple Silicon (M1–M5) | Intel Macs are **not supported** — the patched Wine is x86_64 and relies on Rosetta 2. |
| **macOS** | 15 (Sequoia) or newer | Development and CI target macOS 26.x / 27.x. |
| **RAM** | 16 GB minimum, 24 GB+ recommended | The build tree plus a running bottle is memory-hungry. |
| **Disk** | ~10 GB free | ~5 GB build tree, plus CrossOver copies and bottles. |
| **Cooling** | Actively cooled Mac | MacBook Air is unsuitable for sustained testing (see [`docs/performance.md`](docs/performance.md)). |

### 1.2 Required tooling

```bash

# 1. Rosetta 2 — required for the x86_64 Wine build and runtime

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools (clang, make, codesign, install_name_tool)

xcode-select --install

# 3. Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies used by scripts/build-wine.sh deps

brew install bison mingw-w64 meson pkg-config cmake ninja

# 5. Python 3 (CI helper scripts, payload verification, tests)

brew install python@3.12
```python

> **`bison` gotcha:** macOS ships bison 2.3; Wine's configure requires ≥ 3.0. `brew install bison` and ensure `/opt/homebrew/opt/bison/bin` precedes `/usr/bin` on `PATH`. This is the single most common build failure.

### 1.3 Licensed software you must supply

The repository **does not** contain or redistribute any of the following. You must obtain your own licensed copies:

| Software | Source | Used for |
|---|---|---|
| **CrossOver 26.3** | [codeweavers.com](https://www.codeweavers.com/crossover) | The base app the patched modules are swapped into. |
| **Arknights: Endfield** | [endfield.gryphline.com](https://endfield.gryphline.com) | The game itself (installed via the Gryphline launcher). |
| **Apple GPTK 4** *(optional)* | [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) | D3DMetal 4 upgrade. Never bundled. |

### 1.4 First-time setup

```bash

# Clone your fork

git clone git@github.com:<you>/Endfield_FineWine.git
cd Endfield_FineWine

# Verify the toolchain

which bison          # must NOT be /usr/bin/bison
arch -x86_64 /usr/bin/true && echo "Rosetta OK"
python3 --version    # 3.10+
swift --version      # Swift 5.9+ (Xcode CLT)

# Build the patched Wine (deps -> fetch -> apply -> configure -> build)

./scripts/build-wine.sh all

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh
```bash

Full build details are in [`docs/installation.md`](docs/installation.md) and [`docs/project-information/04-building-crossover-wine.md`](docs/project-information/04-building-crossover-wine.md).

### 1.5 Editor / IDE setup

| Area | Recommended setup |
|---|---|
| **Swift (patcher app)** | Xcode 16+ or VS Code + Swift extension. Open `patcher-app/Package.swift` as a SwiftPM package. |
| **Shell** | `shellcheck` + `shfmt`. Both are run in CI. |
| **Python** | `ruff` (lint + format) and `pytest`. |
| **Wine patches** | Any editor; review with `git apply --check` and `git diff --stat`. |
| **Markdown** | `markdownlint`; the wiki is generated from `docs/`. |

---

## 2. Project Structure & Architecture

### 2.1 Top-level layout

```text
Endfield_FineWine/
├── patches/                     # Wine source patches (LGPL-2.1-or-later)
│   ├── x64/
│   │   ├── stage1-macos/        # Rosetta 2 signal fixes, winemac alpha, swapchain
│   │   ├── stage2-dwproton/     # Ported dw-proton ACE patches
│   │   │   ├── misc/            # int3 dispatcher spoof, NtDelayExecution QPC
│   │   │   ├── em-backports/    # ntoskrnl.exe implementations
│   │   │   └── ace-core/        # ACE-CORE driver fixes (0001–0019)
│   │   └── moltenvk/            # Patched MoltenVK (ray tracing, MetalFX)
│   ├── ARM/                     # CrossOver ARM (aarch64) patches
│   │   ├── stage1-macos/
│   │   └── winemac-shim/        # Runtime alpha shim for the launcher
│   ├── runtime/                 # FineWine runtime (upstream Wine) patches
│   ├── fex/                     # FEX x64 emulator patches
│   └── dxmt/                    # DXMT patches
├── scripts/                     # Build / deploy / test shell scripts
│   ├── build-wine.sh            # x64 Wine build pipeline
│   ├── build-wine-arm.sh        # ARM Wine build pipeline
│   ├── swap-into-crossover.sh   # Module swap + re-seal
│   ├── create-bottle.sh         # Bottle creation & settings
│   ├── package.sh               # Package patched modules
│   ├── apply-modules.sh         # Apply packaged modules
│   ├── launch-endfield.sh       # Direct launch (unsupported, reference)
│   ├── notproton-register.sh    # Steam/NotProton integration
│   ├── 01-capture-failure.sh    # Failure log capture helper
│   ├── test-finewine-runtime.sh # Runtime integration tests
│   ├── test-moltenvk-raytracing.sh
│   ├── bench-finewine-runtime.sh
│   └── lib/                     # Shared helpers (menu-helper.sh, fex-pkg_resources.py, …)
├── patcher-app/                 # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/ # PatcherEngine, ContentView, ModChain, ArmNtdllFix, …
│   ├── Tests/FineWinePatcherTests/
│   ├── scripts/                 # verify-app-payload.py, check-telemetry-privacy.py
│   ├── build-app.sh
│   └── Package.swift
├── tests/                       # Python tests (e.g. test-msync-waitall.py)
├── docs/                        # User guides + engineering write-up
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   └── project-information/     # Numbered research & milestone docs
├── mod-injection/               # XXMI/EFMI modding research (docs only)
├── research/                    # Compatibility-layer research notes
├── .github/
│   ├── workflows/               # build.yml, nightly.yml, update-wiki.yml
│   └── scripts/                 # Release/wiki/announcement automation
├── LICENSE                      # GPL-3.0-or-later (tooling)
└── README.md
```python

### 2.2 The patch pipeline

The project applies patches in **three ordered stages**:

```mermaid
flowchart LR
    A[CrossOver 26.3 Wine source] --> B[stage1-macos]
    B --> C[stage2-dwproton/misc]
    C --> D[stage2-dwproton/em-backports]
    D --> E[stage2-dwproton/ace-core]
    E --> F[Build 64-bit Wine]
    F --> G[Swap 5 modules into CrossOver copy]
    G --> H[Re-seal bundle ad-hoc]
```html

| Stage | Purpose | Key files |
|---|---|---|
| **stage1-macos** | Rosetta 2 signal-handling fixes (`0F 1F` NOP skip, `mov cr3`

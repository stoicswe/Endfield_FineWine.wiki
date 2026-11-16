# Endfield_FineWine — Development Documentation

> **Audience:** contributors, maintainers, and anyone building, testing, or reviewing changes to Endfield_FineWine.
> **Scope:** how the repository is laid out, how to build and test it, how CI/CD and releases work, and how to debug the compatibility layer.
>
> **What this project is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts**, a **Swift patcher app**, and **documentation**, that let *Arknights: Endfield* run on Apple Silicon macOS. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.
>
> **Start here for end-user instructions:** [`README.md`](../README.md), [`docs/installation.md`](../docs/installation.md), [`docs/troubleshooting.md`](../docs/troubleshooting.md). This document is the *developer* companion.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Repository Structure & Architecture](#2-repository-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Build Process](#4-build-process)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Release Process](#7-release-process)
8. [Code Review Procedures](#8-code-review-procedures)
9. [Contribution Guidelines](#9-contribution-guidelines)
10. [Debugging & Troubleshooting](#10-debugging--troubleshooting)
11. [Development Tools & Links](#11-development-tools--links)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on 26.5 and 27.0. |
| **Rosetta 2** | Required for the x86_64 build path: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI. |
| **Disk** | ~5 GB for the build tree (source + objects + staged app copies). |
| **Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner. |

> **MacBook Air is not a supported development target.** No active cooling → sustained Rosetta translation thermally throttles hard. Use a MacBook Pro, Mac Studio, or Mac mini.

### 1.2 Toolchain

```bash

# Xcode command-line tools (clang, make, codesign, install_name_tool, ditto)

xcode-select --install

# Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies used by scripts/build-wine.sh deps

brew install bison mingw-w64 meson pkg-config

# Optional, for the ARM / runtime / graphics pipelines

brew install llvm lld            # ARM64X modules, FEX, DXMT
```python

**Bison gotcha:** macOS ships bison 2.3; Wine's configure requires ≥ 3.0. Homebrew's `bison` must be **first on `PATH`** or configure fails *after* a long build. Verify:

```bash
which bison        # must NOT be /usr/bin/bison
bison --version    # must be >= 3.0
```python

### 1.3 Python and Swift

- **Python:** the repository's Python tooling is **standard-library only** (no `requirements.txt`, no third-party packages). Any Python ≥ 3.9 works. Scripts live in `patcher-app/scripts/`, `scripts/lib/`, `tests/`, and `.github/scripts/`.
- **Swift:** the patcher app is a SwiftPM package. Use the toolchain from Xcode CLT (Swift 5.9+). No external Swift dependencies.

```bash
swift --version
swift build --package-path patcher-app
```bash

### 1.4 First-time setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 1. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 4. Launch the patched app (NOT the stock CrossOver)

open /Applications/CrossOver_Endfield_Patch.app
```python

### 1.5 Environment variables you will use

| Variable | Used by | Purpose |
|---|---|---|
| `NO_UI=1` | `build-wine.sh`, `swap-into-crossover.sh` | Force plain log output instead of the live terminal dashboard (auto-set when piped/CI). |
| `GPTK_DIR` | `swap-into-crossover.sh` | Path to a mounted GPTK DMG's `redist/lib/external`; installs D3DMetal 4 into the patched app. |
| `SKIP_GPTK=1` | `swap-into-crossover.sh` | Rebuild with stock D3DMetal 3.0 (revert a GPTK upgrade). |
| `MVK_VER` | `swap-into-crossover.sh` | Pin a MoltenVK release (default 1.4.2). |
| `MOD_CHAIN=1` | `swap-into-crossover.sh` | Enable the optional EFMI mod-chain step (see `mod-injection/08`). |
| `MOD_BOTTLE`, `MOD_APP`, `MOD_IMPORTER`, `MOD_CHAIN_MODE` | mod-chain step | Bottle name, patched app, EFMI folder, `path`/`copy` mode. |
| `SKIP_APP_PATCH=1` | `swap-into-crossover.sh` | Run only the mod-chain step against an existing app. |
| `MSYNC=0`, `BACKEND=d3dmetal`, `UPDATE=1`, `METAL_HUD=1` | `create-bottle.sh` | Override bottle defaults / re-apply settings to an existing bottle. |
| `DEBUG=light` / `DEBUG=1` | `launch-endfield.sh` | Wine errors only / full CrossOver log. |
| `GFXARGS` | `launch-endfield.sh` | Override graphics args (e.g. `-force-vulkan`). |
| `CX_LOG` | CrossOver `bin/wine` | Write the wrapper's own log; enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname`. |
| `ARM_WINE_TAG` | `build-wine-arm.sh` | Pin the upstream Wine tag for the ARM payload (default `wine-11.21`). |
| `ARM_PAYLOAD_DIR` | `build-app.sh` | Bundle a test ARM payload without touching `build/wine-arm-payload`. |
| `MVK_FLAVOR`, `MVK_ARCH` | `build-moltenvk.sh` | `finewine` (patched) vs stock; `aarch64` for the ARM payload. |

> **Important:** CrossOver's `bin/wine` is a Perl wrapper that **overwrites `WINEDEBUG`**. Pass debug channels with `--debugmsg`, not by exporting `WINEDEBUG`.

---

## 2. Repository Structure & Architecture

### 2.1 Top-level layout

```text
Endfield_FineWine/
├── README.md                     # quick start + project overview
├── CONTRIBUTING.md               # contribution guide
├── LICENSE                       # GPL-3.0-or-later (tooling)
├── docs/                         # user guides + engineering write-up
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   ├── notproton.md
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/      # numbered deep-dives (01–25)
├── mod-injection/                # XXMI/EFMI research sub-package
├── research/                     # platform research notes
├── patches/                      # Wine patches (LGPL-2.1-or-later)
│   ├── x64/
│   │   ├── stage1-macos/         # Rosetta signal fixes, winemac alpha, nsi
│   │   ├── stage2-dwproton/      # ACE backports, int3 spoof, QPC timing
│   │   │   └── ace-core/         # ACE-CORE driver fixes
│   │   └── moltenvk/
│   ├── ARM/                      # ARM64 payload patches
│   ├── runtime/                  # upstream-Wine runtime patches (FineWine.app)
│   ├── dxmt/                     # DXMT patches
│   ├── fex/                      # FEX patches
│   └── README.md                 # patch inventory + licensing
├── scripts/                      # build / deploy / bottle / launch / capture
│   ├── build-wine.sh
│   ├── build-wine-arm.sh
│   ├── build-finewine-runtime.sh
│   ├── build-moltenvk.sh
│   ├── build-dxmt.sh
│   ├── build-fex.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── package.sh
│   ├── apply-modules.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   ├── test-finewine-runtime.sh
│   ├── bench-finewine-runtime.sh
│   ├── test-moltenvk-raytracing.sh
│   ├── lib/                      # shared helpers (menu-helper.sh, fex-pkg_resources.py, …)
│   └── README.md
├── patcher-app/                  # FineWine Patcher.app (SwiftPM)
│   ├── Package.swift
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   ├── D3DMetalRepair.swift
│   │   ├── ArmNtdllFix.swift
│   │   └── ArmEmulatorIdentity.swift
│   ├── Tests/FineWinePatcherTests/
│   ├── scripts/
│   │   ├── verify-app-payload.py
│   │   └── check-telemetry-privacy.py
│   ├── build-app.sh
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── finewine-app/                 # FineWine runtime manager (SwiftPM)
├── runtime-extras/               # steam-helper, etc.
└── .github/
    ├── workflows/
    │   ├── build.yml
    │   ├── nightly.yml
    │   └── update-wiki.yml
    └── scripts/
        ├── update-issue-version-dropdowns.py
        ├── validate-issue-version.py
        ├── post-bluesky-thread.py
        ├── announce-discord-release.py
        ├── generate-wiki.py
        └── generate-release-notes.py
```bash

### 2.2 Component responsibilities

| Component | Language | Responsibility |
|---|---|---|
| `patches/` | C (Wine) | The actual compatibility fixes. Split by stage and target. |
| `scripts/` | Bash | Reference implementation of every build/deploy step. The patcher app mirrors these. |
| `patcher-app/` | Swift | GUI equivalent of the scripts: patched-copy creation, GPTK install, bottle setup, mod chain,

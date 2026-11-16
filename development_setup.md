# Endfield_FineWine — Development Documentation

> **Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine.
> This document is for **contributors and maintainers**: how to set up a development environment, how the
> repository is organised, how to build/test/release, and how to debug the compatibility layers.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
**Releases:** [github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases)

---

## Table of Contents

1. [What This Project Is (and Is Not)](#1-what-this-project-is-and-is-not)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Repository Structure & Architecture](#3-repository-structure--architecture)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Build Process](#5-build-process)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Release Process](#8-release-process)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Debugging & Troubleshooting](#10-debugging--troubleshooting)
11. [Contribution Guidelines](#11-contribution-guidelines)
12. [Development Tools & References](#12-development-tools--references)

---

## 1. What This Project Is (and Is Not)

Endfield_FineWine is a **compatibility-engineering project**. It ships:

| Component | What it is | Licence |
|---|---|---|
| `patches/` | Modifications to **Wine** (LGPL-2.1-or-later) — Rosetta 2 signal fixes, dw-proton anti-cheat ports, ACE-CORE backports, ARM/runtime patches | LGPL-2.1-or-later |
| `scripts/` | Build, swap, bottle, launch and capture tooling | GPL-3.0-or-later |
| `patcher-app/` | `FineWine Patcher.app` — a SwiftPM GUI that mirrors the scripts | GPL-3.0-or-later |
| `docs/`, `mod-injection/`, `project-information/` | User guides + full engineering write-up | GPL-3.0-or-later |
| `.github/` | CI workflows, wiki generation, release automation | GPL-3.0-or-later |

**It does NOT contain or redistribute** CrossOver, Wine binaries, Apple's Game Porting Toolkit / D3DMetal, MoltenVK source beyond the patched build, or the game itself. Contributors must supply their own licensed copies.

> ⚠️ **Scope & ethics.** This is compatibility work in the same category as Valve's Proton. It does **not** bypass anti-cheat, modify game logic, or circumvent DRM — it adjusts the Wine environment so ACE's own services can run. Running the game in an unsupported configuration may violate its Terms of Service; that risk belongs to the user. See [`LICENSE`](../LICENSE).

---

## 2. Development Environment Setup

### 2.1 Hardware & OS baseline

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Reference dev machine: M4 Pro, macOS 27.0. |
| **Cooling** | Actively cooled Mac required (MacBook Pro / Studio / mini). **MacBook Air is off-limits** — no fans, sustained Rosetta translation throttles hard. |
| **RAM** | 16 GB minimum (playable, memory-limited); 24 GB+ recommended for development. |
| **Disk** | ~5 GB for the build tree, plus a CrossOver install and a game install. |

### 2.2 Required toolchain

```bash

# 1. Rosetta 2 — the patched Wine is x86_64

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies (installed by scripts/build-wine.sh deps, but useful to know)

brew install bison mingw-w64 meson pkg-config
```bash

> **`bison` is the #1 documented build failure.** Homebrew's `bison` must be **≥ 3.0 and ahead of
> macOS's system `bison` (2.3) on `PATH`**, or `configure` dies with *"Your bison version is too old"* —
> often after a multi-hour build. Verify with `which bison` (must **not** be `/usr/bin/bison`).

### 2.3 CrossOver

The swapped modules must match the Wine ABI of the installed CrossOver. **CrossOver 26.3** is the supported target (Wine 11.0 ABI).

```bash

# Verify your installed version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

A licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) is required — the project never bundles it.

### 2.4 Clone and bootstrap

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Optional: verify the tree is sane before building

ls scripts/ patches/ patcher-app/ docs/
```text

### 2.5 Environment variables used across the toolchain

| Variable | Used by | Purpose |
|---|---|---|
| `NO_UI=1` | `build-wine.sh` | Force plain log output instead of the live terminal dashboard (CI does this implicitly). |
| `GPTK_DIR` | `swap-into-crossover.sh` | Path to a mounted GPTK DMG's `redist/lib/external` — installs D3DMetal 4. |
| `SKIP_GPTK=1` | `swap-into-crossover.sh` | Rebuild with stock D3DMetal 3.0. |
| `MVK_VER` | `swap-into-crossover.sh` | Pin a MoltenVK release (default 1.4.2). |
| `MOD_CHAIN=1` | `swap-into-crossover.sh` | Opt into the EFMI mod-chain step. |
| `MOD_BOTTLE`, `MOD_APP`, `MOD_IMPORTER`, `MOD_CHAIN_MODE` | mod-chain step | Bottle name, patched app, EFMI folder, `path`/`copy` mode. |
| `SKIP_APP_PATCH=1` | `swap-into-crossover.sh` | Run only the mod-chain phase against an existing app. |
| `MSYNC`, `BACKEND`, `UPDATE`, `METAL_HUD` | `create-bottle.sh` | Bottle settings overrides. |
| `DEBUG=light` / `DEBUG=1` | `launch-endfield.sh` | Wine errors only / full CrossOver log. |
| `GFXARGS` | `launch-endfield.sh` | Override graphics args (e.g. `-force-vulkan`). |
| `ARM_WINE_TAG` | `build-wine-arm.sh` | Wine tag for the ARM payload (default `wine-11.21`). |
| `ARM_PAYLOAD_DIR` | `build-app.sh` | Bundle a test ARM payload without touching `build/wine-arm-payload`. |
| `MVK_FLAVOR`, `MVK_ARCH` | `build-moltenvk.sh` | `finewine` flavour / `aarch64` target. |

> **CrossOver's `bin/wine` is a Perl wrapper** that overwrites `WINEDEBUG`. To pass debug channels, use
> `--debugmsg` (e.g. `--debugmsg err+all`) or set `CX_LOG`. An exported `WINEDEBUG` never reaches Wine.

---

## 3. Repository Structure & Architecture

### 3.1 Top-level layout

```text
Endfield_FineWine/
├── patches/                     # Wine patches (LGPL-2.1-or-later)
│   ├── x64/
│   │   ├── stage1-macos/        # Rosetta 2 signal fixes, winemac alpha, swapchain
│   │   ├── stage2-dwproton/     # dw-proton port: ntoskrnl, int3 spoof, QPC timing
│   │   │   └── ace-core/        # ACE-CORE driver backports (0001–0019)
│   │   └── moltenvk/            # Patched MoltenVK (ray tracing, MetalFX)
│   ├── ARM/                     # CrossOver ARM payload patches (Wine 11.21)
│   │   └── winemac-shim/        # Runtime alpha shim for the launcher
│   ├── runtime/                 # FineWine runtime patches (x18, low memory, JIT pages)
│   ├── fex/                     # FEX patches (x18 reads)
│   └── dxmt/                    # DXMT patches (MetalFX, DXGI, D3D12 coexistence)
├── scripts/                     # Build / swap / bottle / launch / capture (GPL-3.0-or-later)
│   ├── build-wine.sh            # deps → fetch → apply → configure → build
│   ├── build-wine-arm.sh        # ARM payload build
│   ├── build-finewine-runtime.sh
│   ├── build-fex.sh
│   ├── build-dxmt.sh
│   ├── build-moltenvk.sh
│   ├── swap-into-crossover.sh   # Deploy modules into a CrossOver copy
│   ├── create-bottle.sh         # Create/update the "Arknights Endfield" bottle
│   ├── launch-endfield.sh       # Direct launch (unsupported; reference only)
│   ├── notproton-register.sh    # Steam/NotProton integration
│   ├── package.sh               # Package built modules
│   ├── apply-modules.sh         # Apply packaged modules
│   ├── test-finewine-runtime.sh # Runtime integration tests
│   ├── test-moltenvk-raytracing.sh
│   ├── bench-finewine-runtime.sh
│   ├── 01-capture-failure.sh    # Failure-capture helper
│   └── lib/                     # Shared helpers (menu-helper.sh, fex-pkg_resources.py, …)
├── patcher-app/                 # FineWine Patcher.app (SwiftPM, GPL-3.0-or-later)
│   ├── Sources/FineWinePatcher/ # PatcherEngine.swift, ModChain.swift, D3DMetalRepair.swift, …
│   ├── Tests/FineWinePatcherTests/
│   ├── scripts/                 # verify-app-payload.py, check-telemetry-privacy.py
│   └── build-app.sh
├── tests/                       # Cross-cutting tests (test-msync-waitall.py, runtime/, moltenvk/)
├── docs/                        # User guides + engineering write-up
├── mod-injection/               # XXMI/EFMI research sub-package
├── project-information/         # Deep-dive engineering archive (00–25)
├── .github/
│   ├── workflows/               # build.yml, nightly.yml, update-wiki.yml
│   └── scripts/                 # Release/wiki/issue automation (Python)
├── finewine-app/                # FineWine runtime manager (Swift)
└── runtime-extras/              # steam-helper, etc.
```python

### 3.2 The layered architecture

The project is a **pipeline**, not a monolith. Each stage is independently testable:

```python
┌──────────────────────────────────────────────────────────────────────┐
│ 1. PATCH      patches/x64/stage1-macos  +  stage2-dwproton/ace-core  │
│               (Rosetta NOP/CR3 fixes, ntoskrnl backports, int3 spoof)│
└───────────────────────────────┬──────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 2. BUILD      scripts/build-wine.sh all                              │
│               64-bit-only Wine, standard toolchain, under arch -x86_64│
└───────────────────────────────┬──────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 3. SWAP       scripts/swap-into-crossover.sh                         │
│               Copy CrossOver.app → replace 3–5 modules → re-seal     │
│               (optional: GPTK4 D3DMetal, patched MoltenVK)           │
└───────────────────────────────┬──────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 4. BOTTLE     scripts/create-bottle.sh                               │
│               Win11 64-bit, D3DMetal/DXMT, MSync, DLSS/MetalFX       │
└───────────────────────────────┬──────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│ 5. RUN        Gryphline launcher → "Launch with Direct

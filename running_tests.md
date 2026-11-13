# Endfield_FineWine — Developer Documentation

Comprehensive engineering guide for contributing to **Endfield_FineWine**, a project that patches CrossOver's Wine to run *Arknights: Endfield* on Apple Silicon macOS. This document covers environment setup, architecture, coding standards, testing, CI/CD, build/release, debugging, code review, and contribution workflow.

> **Scope reminder:** This repository contains **patches, scripts, and documentation** — it does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. All work is compatibility engineering (the same category as Valve's Proton on Linux): no anti-cheat bypass, no modified game logic, no DRM circumvention.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Coding Standards and Guidelines](#4-coding-standards-and-guidelines)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Build and Release Processes](#7-build-and-release-processes)
8. [Debugging and Troubleshooting](#8-debugging-and-troubleshooting)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Development Tools and Links](#11-development-tools-and-links)

---

## 1. Project Overview

Endfield_FineWine makes *Arknights: Endfield* run on Apple Silicon by applying a minimal set of patches to CrossOver's Wine (LGPL), then surgically swapping only the affected modules into a copy of CrossOver. The three original blockers were:

1. **VMProtect / TenProtect ("tpshell") protector** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert)** anti-cheat (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-CORE*.sys`)
3. **Graphics translation** (Unity IL2CPP rendering via D3DMetal / DXMT)

### Component Map

| Component | Language | License | Purpose |
|---|---|---|---|
| `patches/` | C (Wine diffs) | LGPL-2.1-or-later | Wine source patches (Rosetta fixes, dw-proton ACE port, ACE-CORE) |
| `scripts/` | Bash | GPL-3.0-or-later | Build, swap, bottle, launch, capture, packaging |
| `patcher-app/` | Swift (SwiftPM) | GPL-3.0-or-later | `FineWine Patcher.app` GUI |
| `patcher-app/scripts/` | Python | GPL-3.0-or-later | Payload verification, telemetry privacy checks |
| `.github/scripts/` | Python | GPL-3.0-or-later | Release notes, wiki generation, Discord/Bluesky announcements |
| `tests/` | Python | GPL-3.0-or-later | Unit/integration tests |
| Bundled MoltenVK | C++ | Apache-2.0 | Vulkan-on-Metal layer (patched, bundled in patcher) |

> **Licensing guardrail:** Patches in `patches/` are modifications to Wine and **remain LGPL-2.1-or-later** — they cannot be relicensed. The `stage2-dwproton/` patches retain their upstream dw-proton authors' rights. Never bundle CrossOver-owned DLLs into the repository or release artifacts.

---

## 2. Development Environment Setup

### 2.1 Prerequisites

| Requirement | Notes |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not** supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Rosetta 2** | Required for x86_64 Wine builds: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (swapped modules must match the Wine 11.0 ABI). Licensed copy from codeweavers.com |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB build tree; ~10 min build on a 10-core M4 (1.5–2.5 h cold on the 3-vCPU CI runner) |

### 2.2 Clone and Bootstrap

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install build toolchain dependencies (bison, mingw-w64, meson, pkg-config, ...)

./scripts/build-wine.sh deps
```python

> **Toolchain gotcha:** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or `configure` dies with "Your bison version is too old" — often *after* a long build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 2.3 Python Tooling (for scripts and tests)

The Python helper scripts and tests use only the standard library where possible. Set up a virtualenv for local test runs:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip

# Install test/dev dependencies if a requirements file is present:

# pip install -r requirements-dev.txt

```python

### 2.4 Swift Tooling (for the patcher app)

The patcher app is a SwiftPM package under `patcher-app/`:

```bash
cd patcher-app
swift build          # build the package
swift test           # run the Swift test suite (see §5)
```python

Building the distributable `.app` bundle uses `patcher-app/build-app.sh` (requires full Xcode for MoltenVK builds).

### 2.5 First Build Sanity Check

```bash

# Full pipeline: deps -> fetch -> patch -> configure -> build

./scripts/build-wine.sh all

# Or step by step (useful when something needs attention):

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```python

> The build scripts render a live terminal dashboard (step checklist, progress bars, log tail). Full logs land in `build/<step>.log`. Piped output / CI gets the plain log — set `NO_UI=1` to force it.

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── patches/                       # Wine source patches (LGPL-2.1-or-later)
│   ├── README.md                  # Patch inventory + licensing/provenance
│   ├── x64/
│   │   ├── stage1-macos/          # Rosetta 2 signal fixes (our novel work)
│   │   ├── stage2-dwproton/       # dw-proton ACE port
│   │   │   └── ace-core/          # ACE-CORE*.sys regression fixes (0001–0019)
│   │   └── moltenvk/              # Patched MoltenVK (from mary-ext fork)
│   └── ARM/
│       ├── stage1-macos/          # ARM64EC ntdll / nsi fixes
│       └── winemac-shim/          # Runtime alpha library for CrossOver ARM
├── scripts/                       # Build/deploy/launch shell scripts (GPL-3.0)
│   ├── build-wine.sh              # Build patched Wine (x86_64)
│   ├── build-wine-arm.sh          # Build patched Wine (ARM64)
│   ├── swap-into-crossover.sh     # Deploy modules into a CrossOver copy
│   ├── create-bottle.sh           # Create the "Arknights Endfield" bottle
│   ├── launch-endfield.sh         # Direct launch (unsupported; reference)
│   ├── build-moltenvk.sh          # Build patched MoltenVK
│   ├── package.sh                 # Package modules
│   ├── apply-modules.sh           # Apply packaged modules
│   ├── notproton-register.sh      # Steam/NotProton integration
│   ├── 01-capture-failure.sh      # Failure-log capture helper
│   └── lib/menu-helper.sh         # Menu Helper replacement script
├── patcher-app/                   # FineWine Patcher.app (Swift/SwiftPM, GPL-3.0)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift    # Core patch orchestration
│   │   ├── ContentView.swift      # SwiftUI UI
│   │   ├── ModChain.swift         # EFMI mod-chain support
│   │   ├── D3DMetalRepair.swift   # GPTK glue-mismatch repair
│   │   ├── ArmNtdllFix.swift      # ARM ntdll binary patches
│   │   ├── ArmEmulatorIdentity.swift
│   │   └── SetupEngine.swift      # Automated Setup phase
│   ├── Tests/FineWinePatcherTests/ # Swift tests (ModChainTests.swift, ...)
│   ├── scripts/
│   │   ├── verify-app-payload.py  # Verify bundled module payload
│   │   └── check-telemetry-privacy.py
│   ├── build-app.sh
│   └── README.md                  # Licensing + corresponding-source offer
├── tests/                         # Python tests
│   └── test-msync-waitall.py
├── .github/
│   ├── workflows/                 # CI/CD (build.yml, nightly.yml, update-wiki.yml)
│   └── scripts/                   # Release automation (Python)
│       ├── generate-release-notes.py
│       ├── generate-wiki.py
│       ├── announce-discord-release.py
│       ├── post-bluesky-thread.py
│       ├── validate-issue-version.py
│       └── update-issue-version-dropdowns.py
├── docs/                          # User guides + engineering write-ups
├── mod-injection/                 # XXMI/EFMI mod-loading research
└── README.md
```text

### 3.2 The Surgical Module Swap

Rather than rebuilding all of CrossOver (which bundles proprietary components), the project builds a **minimal 64-bit-only Wine** and swaps **only the patched modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions |
| `lsass.exe` | *(new file)* | ACE-CORE process-list check stub |
| `wineboot.exe` | `lib/wine/x86_64-windows/wineboot.exe` | Starts `lsass.exe` stub |
| `wineserver` | `bin/wineserver` + `CrossOver-Hosted Application/wineserver` | Token/directory kernel objects |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

### 3.3 The `LC_RPATH` Requirement

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Because dyld resolves rpaths through the calling binary, the swap scripts inject `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` via `install_name_tool`. **Without this, `cxcompatdb.so` silently fails to load and the game falls back to wined3d (error `80004005`).**

### 3.4 Architecture Flow

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe backported functions"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 to Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

For the full architectural deep dive, see [`docs/technical.md`](docs/technical.md) and the numbered research documents in [`docs/project-information/`](docs/project-information/).

---

## 4. Coding Standards and Guidelines

### 4.1 General Principles

- **Minimal, surgical changes.** The project swaps only what is necessary. Prefer the smallest patch that solves the problem.
- **Match the surrounding style.** Each file's existing conventions (indentation, naming, comment density) take precedence over personal preference.
- **Document the "why."** Patches and non-obvious code carry comments explaining the underlying bug (e.g., `/* workaround for tpshell */`, `/* Rosetta faults on 0F 1F NOP */`).
- **Tag confidence in research docs.** Research/engineering docs use inline `[confidence: high/medium/low]` and `⚠️ VERIFIER CAUTION` markers.

### 4.2 Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

set -euo pipefail    # Always: fail on error, undefined vars, and pipe failures

# Use clear, quoted variable expansions

CXR="$APP/Contents/SharedSupport/CrossOver"

# Prefer functions over copy-paste; keep steps idempotent

swap_module() {
  local src="$1" dest="$2"

# ...

}
```python

- Start every script with `set -euo pipefail`.
- Quote all variable expansions (`"$VAR"`) to survive spaces in paths.
- Make steps **idempotent** — re-running must be safe (the swap/patch tooling is designed to be re-runnable).
- Support `NO_UI=1` for plain, pipe-friendly output.
- Write full logs to `build/<step>.log` regardless of UI mode.

### 4.3 Python Scripts (`.github/scripts/`, `patcher-app/scripts/`)

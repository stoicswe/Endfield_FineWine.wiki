# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging & Troubleshooting](#7-debugging--troubleshooting)
8. [Build & Release Processes](#8-build--release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools & Links](#10-development-tools--links)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, 1.5–2.5 h cold on a 3-vCPU CI runner |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling. Expect ~90 °C thermals and a fully maxed CPU.

### 1.2 Toolchain Installation

```bash

# Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew dependencies

brew install bison mingw-w64 meson pkg-config flex git make

# Verify bison version (must be ≥3.0, NOT /usr/bin/bison)

which bison          # must resolve to /opt/homebrew/bin/bison
bison --version      # must show ≥3.0
```bash

### 1.3 Repository Bootstrap

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify the project structure

ls -la

# Expected: patches/  scripts/  docs/  .github/  patcher-app/  LICENSE  README.md

```bash

### 1.4 Environment Variables

```bash

# Add to ~/.zshrc or ~/.bashrc

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export MACOSX_DEPLOYMENT_TARGET=10.14
export GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external"  # optional, for GPTK4
```bash

### 1.5 CrossOver Licensing

CrossOver 26.3 must be purchased and installed from [codeweavers.com](https://www.codeweavers.com/crossover). The project does **not** redistribute CrossOver, Wine, Apple's GPTK, or the game.

---

## 2. Project Structure & Architecture

### 2.1 Top-Level Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # CI build pipeline
│       ├── nightly.yml               # Nightly build pipeline
│       └── update-wiki.yml           # Wiki update pipeline
├── patches/
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Our Rosetta 2 signal fixes
│   │   └── 0001-rosetta-nop-skip.patch
│   └── stage2-dwproton/              # Ported dw-proton anti-cheat patches
│       ├── 0001-em-backports/
│       └── 0002-misc-dw/
├── scripts/
│   ├── build-wine.sh                 # Full Wine build pipeline
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver
│   ├── create-bottle.sh              # Create the "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Launch helper with -force-d3d11
│   ├── 01-capture-failure.sh         # Debug log capture
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package patched modules
│   └── apply-modules.sh              # Apply modules to CrossOver
├── docs/                             # Full engineering write-up (see below)
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
├── LICENSE                           # MIT (scripts/docs), LGPL-2.1 (patches)
└── README.md                         # Quick-start overview
```sql

### 2.2 Documentation Structure

| Document | Purpose |
|---|---|
| `installation.md` | Full requirements, build, deploy, bottle, launch, debug logging |
| `graphics-performance.md` | Backend selection, GPTK4 upgrade, Vulkan experimental |
| `troubleshooting.md` | Common failures and fixes |
| `performance.md` | Hardware specs, FPS targets, thermal behaviour |
| `technical.md` | Comprehensive technical architecture overview |
| `13-working-solution.md` | The working solution — two Rosetta fixes, full patch set |
| `10-milestone-1-results.md` | Captured failure signature on stock CrossOver |
| `01-ace-anticheat-and-endfield.md` | ACE anti-cheat & Endfield specifics |
| `02-dwproton-ace-patches.md` | Patch-level inventory of dw-proton fixes |
| `04-building-crossover-wine.md` | Building CrossOver's Wine from source |
| `05-swapping-into-crossover.md` | Code-signing, SIP, CXPatcher mechanism |
| `06-graphics-and-gptk.md` | GPTK4 / D3DMetal / DXMT / DXVK research |
| `07-rosetta-and-windows-spoofing.md` | Rosetta detection surface & OS spoofing |
| `09-implementation-roadmap.md` | Ordered milestone plan |
| `14-performance-on-16gb-macs.md` | Measured memory/CPU/GPU on 16 GB Macs |
| `references.md` | Consolidated source list |

### 2.3 Architectural Overview

The project operates at three layers:

```text
┌─────────────────────────────────────────────────────┐
│  Layer 1: Rosetta 2 Signal Handling Fixes            │
│  (dlls/ntdll/unix/signal_x86_64.c)                  │
│  • 0F 1F multi-byte NOP skip                         │
│  • Privileged instruction (mov cr3) classification   │
├─────────────────────────────────────────────────────┤
│  Layer 2: Anti-Cheat Compatibility (dw-proton port)  │
│  (dlls/kernel32/module.c, dlls/ntdll/unix/sync.c,   │
│   dlls/ntoskrnl.exe/)                                │
│  • KiUser*Dispatcher int3 spoof                      │
│  • 17 ntoskrnl.exe em-backports                      │
│  • NtDelayExecution via QPC                          │
├─────────────────────────────────────────────────────┤
│  Layer 3: Graphics & Deployment                      │
│  (scripts/, patcher-app/, docs/graphics-performance) │
│  • Surgical module swap into CrossOver               │
│  • LC_RPATH correction for cxcompatdb.so             │
│  • D3DMetal backend configuration                    │
│  • GPTK4 optional upgrade                            │
└─────────────────────────────────────────────────────┘
```yaml

### 2.4 The Surgical Module Swap

Only **three Wine modules** are swapped into a copy of CrossOver:

| Module | Location | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries. The `ntdll.so` requires `@loader_path/../../../lib64` rpath injection so `cxcompatdb.so` can load `libgnutls.30.dylib` and enable D3DMetal.

---

## 3. Coding Standards & Guidelines

### 3.1 Patch Format

All patches follow the standard `git format-patch` convention with `git apply`. Patch files are named with a numeric prefix and descriptive title:

```python
patches/stage1-macos/0001-rosetta-nop-skip.patch
patches/stage2-dwproton/0001-em-backports/0001-ntoskrnl-KeAcquireGuardedMutex.patch
```python

### 3.2 C Code Conventions

Patches modify Wine's C source code. Key conventions observed in this project:

- **Arch guards**: All architecture-specific code is wrapped in `#ifdef __x86_64__` (the Rosetta-translated build is x86_64).
- **Process gating**: The int3 hack uses `needs_int3_hack()` matching `Endfield.exe` or `EM-Win64-Shipping.exe` via `wcsicmp`.
- **Environment overrides**: `PROTON_ENABLE_INT3_HACK=1` force-enables the int3 hack.
- **Error handling**: Wine's existing `is_privileged_instr()` is used for privileged instruction classification rather than custom logic.

### 3.3 Shell Script Conventions

All build/deploy scripts use `#!/usr/bin/env bash` with `set -euo pipefail`:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Script-specific logic here

```python

Scripts accept environment variable overrides for configuration:

```bash

# Example: override the GPTK directory

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# Example: skip GPTK integration

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```python

### 3.4 Python Script Conventions

CI/CD Python scripts (`.github/scripts/`) follow standard Python 3 conventions:

```python

# !/usr/bin/env python3

"""Generate wiki documentation from docs/ markdown files."""

import sys
from pathlib import Path

# Standard library only — no external dependencies

```python

### 3.5 Documentation Conventions

All docs use these inline tags:

- **`[confidence: high/medium/low]`** — marks claim confidence level
- **`⚠️ VERIFIER CAUTION`** — marks where adversarial fact-check downgraded or corrected the original research
- **`⚠️ CORRECTION:`** — marks a specific factual correction
- **`[confidence: high — CONFIRMED]`** — verified against primary sources

---

## 4. Testing Procedures

> **Note:** This project currently has **no automated test suite** (`Has Tests: False`). Testing is performed manually on physical Apple Silicon hardware.

### 4.1 Manual Test Matrix

| Test | Command / Method | Expected Result |
|---|---|---|
| Build succeeds | `./scripts/build-wine.sh all` | Completes without errors |
| Module swap works | `./scripts/swap-into-crossover.sh` | `CrossOver_Endfield_Patch.app` created and verifies |
| Bundle signature valid | `codesign --verify --deep --strict "$APP"` | Passes |
| Bottle creation | `./scripts/create-bottle.sh` | "Arknights Endfield" bottle with D3DMetal + DLSS + MSync |
| Game launches | `./scripts/launch-endfield.sh` | Reaches login screen |
| DirectX 11 rendering | Launch with `-force-d3d11` | Game renders correctly |
| Debug log capture | `DEBUG=light ./scripts/launch-endfield.sh` | Log file written to `~/endfield-debug/` |

### 4.2 Test Hardware

| Configuration | Chip | RAM | macOS | Result |
|---|---|---|---|---|
| Reference | M4 Pro (12-core) | 24 GB | 27.0 | ~60 FPS Medium, 100% render |
| Secondary | M3 | — | 26.5 | Works |
| Budget | Base M4 | 16 GB | 27.0 | Playable at Low, memory-limited |

### 4.3 Failure Capture Test

```bash

# Capture a failure log for bug reports

./scripts/01-capture-failure.sh

# Output goes to ~/endfield-debug/<timestamp>/

```python

---

## 5. CI/CD Pipeline

The project uses **GitHub Actions** with three workflows:

### 5.1 Build Pipeline (`.github/workflows/build.yml`)

Triggers on pushes and pull requests to `main`. Builds the patched Wine from source to validate that all patches apply cleanly and the build completes.

```yaml

# Simplified representation

name: Build
on: [push, pull_request]
jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: brew install bison mingw-w64 meson pkg-config
      - name: Build patched Wine
        run: ./scripts/build-wine.sh all
```python

**Build time:** ~1.5–2.5 hours on the 3-vCPU CI runner; ~10 minutes on a 10-core M4.

### 5.2 Nightly Pipeline (`.github/workflows/nightly.yml`)

Scheduled nightly builds that produce pre-built artifacts for testing on newer CrossOver versions or macOS releases.

### 5.3 Wiki Update Pipeline (`.github/workflows/update-wiki.yml`)

Triggers on documentation changes. Runs `.github/scripts/generate-wiki.py` to regenerate the project wiki from the `docs/` markdown files.

### 5.4 CI/CD Scripts

```python

# .github/scripts/generate-wiki.py

"""Generate wiki documentation from docs/ markdown files."""

# Reads docs/*.md, generates structured wiki output

# .github/scripts/generate-release-notes.py

"""Generate release notes from git history and patch metadata."""

# Produces changelog entries for each release

```text

### 5.5 Build Artifacts

The build produces:
- Patched Wine binaries in `build/wine-build64/`
- A deployable `CrossOver_Endfield_Patch.app` after `swap-into-crossover.sh`
- Optional `FineWine Patcher.app` in `patcher-app/

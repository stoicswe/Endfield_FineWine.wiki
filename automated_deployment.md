# Endfield_FineWine — Development Guide

> **Scope.** This document is for people who build, test, patch, or contribute to
> Endfield_FineWine. It covers the development environment, repository layout, architecture,
> coding standards, testing, CI/CD, release engineering, debugging, and review process.
>
> **End users** should start with the [README](../README.md) and
> [docs/installation.md](../docs/installation.md) instead.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Repository Structure](#3-repository-structure)
4. [Architecture](#4-architecture)
5. [Coding Standards and Guidelines](#5-coding-standards-and-guidelines)
6. [Testing](#6-testing)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Build and Release Process](#8-build-and-release-process)
9. [Debugging and Troubleshooting](#9-debugging-and-troubleshooting)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Contribution Guidelines](#11-contribution-guidelines)
12. [Development Tools and Links](#12-development-tools-and-links)

---

## 1. Project Overview

**Endfield_FineWine** is a compatibility project that makes **Arknights: Endfield** run on
Apple Silicon macOS through a **custom-patched CrossOver Wine**. It does not redistribute
CrossOver, Wine, Apple's Game Porting Toolkit, or the game — it ships **patches**, **build and
deploy scripts**, a **GUI patcher**, and **documentation**.

### What the project actually does

| Layer | Problem | Solution |
|---|---|---|
| **Protector** (`EndfieldBase.dll`, VMProtect/TenProtect "tpshell") | Rosetta 2 faults on multi-byte `0F 1F` NOPs and mis-classifies privileged instructions | Two fixes in `dlls/ntdll/unix/signal_x86_64.c` |
| **ACE anti-cheat** (`ACE-BASE.sys`, `ACE-CORE*.sys`) | Wine lacks NT kernel exports and dispatcher semantics ACE probes | dw-proton backports + `KiUser*Dispatcher` int3 spoof + ACE-CORE patches |
| **Graphics** | DX12 white-screens under `vkd3d` | Force DirectX 11 (`-force-d3d11`) through DXMT or D3DMetal |
| **Deployment** | CrossOver is a signed, sealed bundle | Surgical 3–5 module swap + ad-hoc re-seal |

### Key constraints that shape development

- **x86_64 only.** The load-bearing `KiUser*Dispatcher` int3 spoof is `#ifdef __x86_64__`.
  The build runs under Rosetta 2 (`arch -x86_64`).
- **CrossOver version is pinned.** The swapped modules must match the Wine ABI of the
  installed CrossOver (currently **26.3**, Wine 11.0). A mismatch links but crashes at runtime.
- **Licensing is load-bearing.** Tooling is GPL-3.0-or-later; `patches/` are LGPL-2.1-or-later
  (they modify Wine); dw-proton patches retain upstream authorship. **Never bundle CrossOver
  or Apple binaries** in the repo or in release artifacts.

---

## 2. Development Environment Setup

### 2.1 Hardware and OS requirements

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel is **not** supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5 and 27.0 |
| **RAM** | 16 GB minimum, 24 GB+ recommended | The game is memory-bound, not GPU-bound |
| **Cooling** | Active cooling required | MacBook Air is explicitly unsupported |
| **Disk** | ~5 GB for the build tree | Plus CrossOver and the game |

### 2.2 Prerequisites

```bash

# Rosetta 2 — required, the patched Wine is x86_64

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Install a **licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).
The build scripts read from `/Applications/CrossOver.app` and produce a *separate* patched copy;
the original is never modified.

### 2.3 Clone and bootstrap

```bash
git clone https://github.com/<your-fork>/Endfield_FineWine.git
cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

The build script renders a live terminal dashboard (step checklist, progress bars, log tail).
Full logs always land in `build/<step>.log`. Set `NO_UI=1` to force plain output (CI does this).

### 2.4 Step-by-step build (recommended while developing)

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # CrossOver 26.3 Wine source (~142 MB), git-init
./scripts/build-wine.sh apply      # git apply the full patch series
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```python

> [!IMPORTANT]
> **`bison` must be ≥ 3.0 and ahead of `/usr/bin/bison` (2.3) on `PATH`.** This is the single
> most common build failure and it surfaces *after* a long compile. Verify with
> `which bison` — it must not print `/usr/bin/bison`.

### 2.5 Deploy into a patched CrossOver copy

```bash
./scripts/swap-into-crossover.sh

# -> /Applications/CrossOver_Endfield_Patch.app

```bash

This copies `CrossOver.app`, swaps the patched modules, injects the `LC_RPATH` that
`cxcompatdb.so` needs, re-seals the bundle ad-hoc, and verifies it **before** first launch.

### 2.6 Create the bottle

```bash
./scripts/create-bottle.sh

# "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

```bash

> [!WARNING]
> **Order matters.** Patch CrossOver **first**, then create the bottle and install the
> Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the
> bundle identifier of the app that created it — a launcher made in stock CrossOver keeps
> opening stock CrossOver.

### 2.7 Patcher app (Swift) development

The GUI patcher is a SwiftPM package:

```bash
cd patcher-app
swift build
swift test
./build-app.sh          # produces "FineWine Patcher.app"
```python

Requires Xcode (full, not just CLT) for the Swift toolchain and `codesign`.

### 2.8 Python tooling

The repo's Python scripts are dependency-free (stdlib only) and target **Python 3.11+**:

```bash
python3 --version
python3 -m unittest discover -s tests -p 'test_*.py'
```python

---

## 3. Repository Structure

```text
Endfield_FineWine/
├── README.md                     # Quick start + project summary
├── LICENSE                       # GPL-3.0-or-later (tooling)
├── CONTRIBUTING.md               # Contribution rules
│
├── patches/                      # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                 # Patch inventory + provenance
│   ├── x64/
│   │   ├── stage1-macos/         # Our Rosetta fixes, winemac alpha, etc.
│   │   ├── stage2-dwproton/      # Ported dw-proton ACE patches
│   │   │   ├── misc/             # int3 spoof, NtDelayExecution QPC
│   │   │   ├── em-backports/     # ntoskrnl.exe implementations
│   │   │   └── ace-core/         # ACE-CORE*.sys regression fixes
│   │   └── moltenvk/             # Patched MoltenVK (Vulkan renderer)
│   ├── ARM/                      # CrossOver ARM (experimental) patches
│   └── runtime/                  # FineWine runtime patches (upstream Wine)
│
├── scripts/                      # Build / deploy / diagnose (shell)
│   ├── build-wine.sh             # deps|fetch|apply|configure|build
│   ├── build-wine-arm.sh         # ARM variant
│   ├── build-moltenvk.sh
│   ├── build-finewine-runtime.sh
│   ├── swap-into-crossover.sh    # Deploy modules + re-seal
│   ├── create-bottle.sh          # Bottle config
│   ├── launch-endfield.sh        # Direct launch (unsupported, reference)
│   ├── notproton-register.sh     # Steam/NotProton integration
│   ├── package.sh / apply-modules.sh
│   ├── 01-capture-failure.sh     # Failure log capture
│   ├── test-finewine-runtime.sh
│   ├── bench-finewine-runtime.sh
│   └── lib/
│       ├── fex-pkg_resources.py
│       └── menu-helper.sh
│
├── patcher-app/                  # SwiftPM GUI patcher
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   ├── D3DMetalRepair.swift
│   │   ├── ArmNtdllFix.swift
│   │   └── ContentView.swift
│   ├── Tests/FineWinePatcherTests/
│   ├── scripts/
│   │   ├── verify-app-payload.py
│   │   └── check-telemetry-privacy.py
│   └── build-app.sh
│
├── tests/                        # Python + C test programs
│   ├── test-msync-waitall.py
│   ├── runtime/                  # d3d11-clear.c, d3d12-clear.c, x64-stress.c, ...
│   └── moltenvk/                 # raytracing.c, rtpipeline.c, metalfx.c
│
├── docs/                         # User guides + engineering write-up
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   ├── notproton.md
│   └── project-information/      # Numbered research docs (01–25)
│
├── mod-injection/                # XXMI/EFMI research sub-package
│
└── .github/
    ├── workflows/
    │   ├── build.yml
    │   ├── nightly.yml
    │   └── update-wiki.yml
    └── scripts/
        ├── generate-wiki.py
        ├── generate-release-notes.py
        ├── validate-issue-version.py
        ├── update-issue-version-dropdowns.py
        ├── announce-discord-release.py
        └── post-bluesky-thread.py
```text

### Where things live, by task

| Task | Files |
|---|---|
| Fix a Wine behaviour | `patches/x64/stage1-macos/` or `stage2-dwproton/` |
| Change build/deploy | `scripts/build-wine.sh`, `scripts/swap-into-crossover.sh` |
| Change the GUI | `patcher-app/Sources/FineWinePatcher/` |
| Change bottle defaults | `scripts/create-bottle.sh`, `patcher-app/.../SetupEngine.swift` |
| Add a test | `tests/`, `patcher-app/Tests/`, `tests/runtime/` |
| Change CI | `.github/workflows/` |
| Document behaviour | `docs/` (user) or `docs/project-information/` (engineering) |

---

## 4. Architecture

### 4.1 The layered model

```bash
┌──────────────────────────────────────────────────────────────┐
│  Endfield.exe  (Unity IL2CPP, x86_64 PE32+)                  │
├──────────────────────────────────────────────────────────────┤
│  Protector: VMProtect / TenProtect ("tpshell")               │
│    → Rosetta fix 1: skip 0F 1F multi-byte NOPs               │
│    → Rosetta fix 2: mov cr3 → EXCEPTION_PRIV_INSTRUCTION     │
├──────────────────────────────────────────────────────────────┤
│  ACE anti-cheat (ACE-Base64.dll, ACE-Service64.exe, *.sys)   │
│    → ntoskrnl.exe backports (17 + ACE-CORE set)              │
│    → KiUser*Dispatcher int3 spoof (kernel32.dll)             │
│    → NtDelayExecution via QPC (ntdll.so)                     │
├──────────────────────────────────────────────────────────────┤
│  Wine 11.0 (CrossOver 26.3), x86_64 under Rosetta 2          │
├──────────────────────────────────────────────────────────────┤
│  Graphics: DXMT (D3D11→Metal) or D3DMetal (GPTK)             │
├──────────────────────────────────────────────────────────────┤
│  macOS / Apple Silicon GPU                                   │
└──────────────────────────────────────────────────────────────┘
```text

### 4.2 The surgical module swap

Rather than rebuilding all of CrossOver (which bundles proprietary components and a custom
Clang), the project builds a **minimal 64-bit-only Wine** and swaps only the modules that
carry the fixes:

| Module | Destination in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports |
| `lsass.exe

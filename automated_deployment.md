# Endfield_FineWine — Development Documentation

Arknights: Endfield on Apple Silicon macOS via a custom-patched CrossOver Wine. This repository provides patches to CrossOver's (LGPL) Wine, build/deploy scripts, and documentation to bring the game's VMProtect/TenProtect armor, ACE anti-cheat, and D3DMetal rendering pipeline to Apple Silicon Macs.

> **Scope & ethics:** This is compatibility work (same category as Valve's Proton on Linux). It does **not** bypass anti-cheat, modify game logic, or circumvent DRM. You must bring your own licensed copies of CrossOver, Apple's Game Porting Toolkit (GPTK), and Arknights: Endfield. Running in an unsupported configuration may violate the game's Terms of Service; that risk is yours. See [LICENSE](LICENSE).

---

## Table of Contents

1. [Project Overview & Architecture](#1-project-overview--architecture)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure](#3-project-structure)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Build Process](#5-build-process)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-ci-cd-pipeline)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Release Process](#9-release-process)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Contribution Guidelines](#11-contribution-guidelines)
12. [Development Tools & Links](#12-development-tools--links)
13. [License & Legal](#13-license--legal)

---

## 1. Project Overview & Architecture

### What This Project Is

Endfield_FineWine is a set of **patches to CrossOver's Wine**, plus **scripts and documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.

### Technical Architecture

The solution combines three independent layers that previously blocked Arknights: Endfield on macOS:

| Layer | Component | Problem | Fix |
|-------|-----------|---------|-----|
| **Protector** | VMProtect / TenProtect ("tpshell") | `EndfieldBase.dll` emits multi-byte `0F 1F` NOPs that Rosetta 2 faults on | Rosetta Fix 1: decode and skip NOP faults in `signal_x86_64.c` |
| **Anti-Cheat** | ACE (Anti-Cheat Expert) | `mov rbx, cr3` privileged probe misclassified by Rosetta; missing `ntoskrnl.exe` exports | Rosetta Fix 2: deliver `EXCEPTION_PRIV_INSTRUCTION`; dw-proton `ntoskrnl.exe` backports (17 functions); `KiUser*Dispatcher` int3 spoof; QPC timing |
| **Graphics** | Unity IL2CPP renderer | DX12/Vulkan fail under CrossOver; D3DMetal/DXMT translation needed | Surgical module swap; `-force-d3d11` + DXMT backend; optional GPTK4 |

### The Surgical Module Swap

Instead of replacing the entire CrossOver bundle, only **three core Wine modules** are swapped into a copy of CrossOver:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

A critical dependency is the `LC_RPATH` fix: `ntdll.so` loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The build scripts inject `@loader_path/../../../lib64` into `ntdll.so` via `install_name_tool` so D3DMetal initializes correctly.

---

## 2. Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk** | ~5 GB for the build tree |
| **Build time** | ~10–60 min on M4 Pro; 1.5–2.5 h cold on 3-vCPU CI runner |

### Software Dependencies

| Tool | Purpose | Install Command |
|------|---------|-----------------|
| CrossOver | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) | Download from CodeWeavers |
| Xcode Command Line Tools | Compiler, headers | `xcode-select --install` |
| Homebrew | Package manager (Apple Silicon, `/opt/homebrew`) | [brew.sh](https://brew.sh) |
| bison | Parser generator (≥3.0 required) | `brew install bison` |
| mingw-w64 | Windows cross-compiler | `brew install mingw-w64` |
| meson | Build system | `brew install meson` |
| pkg-config | Library configuration | `brew install pkg-config` |

> **Important:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system `bison` (2.3) on `PATH`, or `configure` fails with "Your bison version is too old." Verify with `which bison` — it must **not** be `/usr/bin/bison`.

### Initial Setup

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode CLT

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```html

---

## 3. Project Structure

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine CI build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki auto-update
├── docs/                             # User & engineering documentation
│   ├── installation.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── graphics-performance.md
│   └── project-information/          # Deep-dive research docs (00–15)
├── mod-injection/                    # XXMI/EFMI modding research
├── patches/
│   ├── stage1-macos/                 # Novel Rosetta 2 signal fixes
│   ├── stage2-dwproton/              # dw-proton ACE patch port
│   │   └── ace-core/                 # ACE-CORE regression fixes
│   ├── moltenvk/                     # Patched MoltenVK
│   └── README.md                     # Patch inventory & licensing
├── scripts/
│   ├── build-wine.sh                 # Build patched Wine (deps → fetch → patch → configure → build)
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh              # Create the Arknights Endfield bottle
│   ├── launch-endfield.sh            # Launch the game with debug logging options
│   ├── make-launcher-app.sh          # Create double-clickable Arknights Endfield.app
│   ├── 01-capture-failure.sh         # Failure log capture helper
│   └── README.md                     # Script inventory
├── tests/
│   └── test-msync-waitall.py         # MSync wait-all test
├── LICENSE
├── README.md                         # Quick start & project overview
└── CONTRIBUTING.md                   # Contribution guidelines
```bash

### Key Directories

| Directory | Contents |
|-----------|----------|
| `patches/stage1-macos/` | Two novel Rosetta 2 signal-handling fixes (NOP skip, privileged instruction classification) |
| `patches/stage2-dwproton/` | Port of Linux dw-proton ACE patches: `ntoskrnl.exe` backports, dispatcher spoof, QPC timing |
| `patches/ace-core/` | Fixes for the late-2026 ACE-CORE driver regression (return-address bits, `lsass.exe` stub, MDL implementations) |
| `scripts/` | Shell scripts for building, deploying, bottling, launching, and capturing failure logs |
| `docs/project-information/` | Numbered research documents (00–15) covering the engineering investigation |

---

## 4. Coding Standards & Guidelines

### C / Wine Patches

All Wine patches are modifications to Wine source and are licensed **LGPL-2.1-or-later**. Follow these conventions:

1. **Match Wine coding style** — consult the [Wine Hacking Guide](https://wiki.winehq.org/Hacker_Guide).
2. **Guard architecture-specific code** — the int3 dispatcher spoof is `#ifdef __x86_64__`-guarded because it only compiles into x86_64 Wine builds.
3. **Document the "why"** — every patch must include a comment explaining the bug it fixes and the platform it affects (e.g., `/* workaround for tpshell */`).
4. **Keep patches minimal** — surgical changes to specific functions rather than broad refactors.
5. **Test compilation** — `make dlls/ntoskrnl.exe/all` (or relevant module) must pass before submitting.

### Shell Scripts

- Use `#!/usr/bin/env bash` or `#!/bin/bash`.
- Quote all variable expansions.
- Use `set -euo pipefail` where appropriate.
- Provide clear usage messages and error handling.
- Scripts should be idempotent where possible (e.g., re-running `swap-into-crossover.sh` should not break an existing deployment).

### Python Scripts

- Target Python 3.
- Follow [PEP 8](https://pep8.org/).
- Include docstrings for public functions.
- Scripts in `.github/scripts/` are CI helpers and should fail fast on errors.

### Documentation

- Use Markdown with proper heading hierarchy (`#` → `##` → `###`).
- Tag confidence levels inline: `[confidence: high/medium/low]`.
- Mark macOS-specific unknowns explicitly, since most primary evidence is from Linux/Proton.
- Use `⚠️ VERIFIER CAUTION` for claims that were corrected or refuted during adversarial fact-checking.

---

## 5. Build Process

### One-Shot Build

```bash
./scripts/build-wine.sh all
```bash

This performs: **deps → fetch → apply → configure → build** (~20–60 min on Apple Silicon).

### Step-by-Step Build

```bash

# 1. Install Homebrew dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only under arch -x86_64 (Rosetta host)

./scripts/build-wine.sh configure

# 5. Build with make -j

./scripts/build-wine.sh build
```yaml

### Build Notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain (Apple/Homebrew clang + `mingw-w64`).
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). Only 3 core modules are swapped into CrossOver, which already provides everything else.
- The patch set and what each patch does: [`patches/README.md`](patches/README.md).

### Deploy into CrossOver (Scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set).
3. Injects `@loader_path/../../../lib64` rpath into `ntdll.so`.
4. Re-seals the bundle with an ad-hoc signature and verifies it.
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`.
6. Creates a double-clickable `Arknights Endfield.app` launcher.

### Manual Deploy

See [`docs/installation.md`](docs/installation.md) §2 for the manual swap procedure using `ditto`, `install_name_tool`, and `codesign`.

---

## 6. Testing Procedures

### Test Suite

The repository includes a Python test suite:

| Test | Location | Purpose |
|------|----------|---------|
| MSync wait-all | `tests/test-msync-waitall.py` | Validates MSync synchronization behavior |

### Running Tests

```bash
python3 tests/test-msync-waitall.py
```python

### Manual Testing Checklist

Before submitting changes, verify:

- [ ] Build completes without errors: `./scripts/build-wine.sh all`
- [ ] Patched modules compile: `make dlls/ntdll/all dlls/kernel32/all dlls/

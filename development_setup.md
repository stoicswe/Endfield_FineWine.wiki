# Endfield_FineWine — Development Documentation

This guide is for **contributors and maintainers** of Endfield_FineWine — the patch set, build tooling, patcher app, and CI that let *Arknights: Endfield* run on Apple Silicon macOS under a custom-patched CrossOver Wine.

It covers environment setup, coding standards, architecture, testing, CI/CD, debugging, code review, contribution flow, and the build/release process.

> **Scope reminder:** This project ships **patches and tooling only**. It does **not** bundle or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, MoltenVK binaries, or the game. Never add any of those (or CrossOver-owned DLLs) to the repository or a release artifact.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Build Process](#4-build-process)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Debugging & Troubleshooting](#7-debugging--troubleshooting)
8. [Code Review Procedures](#8-code-review-procedures)
9. [Contribution Guidelines](#9-contribution-guidelines)
10. [Build & Release Process](#10-build--release-process)
11. [Development Tools & Links](#11-development-tools--links)

---

## 1. Development Environment Setup

### 1.1 Platform requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not** supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Rosetta 2** | Required for the x86_64 Wine build: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (swapped modules must match the Wine 11.0 ABI), licensed |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB build tree; ~20–60 min build (1.5–2.5 h cold on a 3-vCPU CI runner) |

### 1.2 Clone and bootstrap

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install build toolchain dependencies (bison, mingw-w64, meson, pkg-config, ...)

./scripts/build-wine.sh deps
```bash

> **Toolchain note:** the build is intentionally **64-bit-only** and uses the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`). It does **not** need CodeWeavers' patched `cx-llvm`/`win32on64` compiler, because *Endfield* is a 64-bit-only title.

### 1.3 Component toolchains

| Component | Language / toolchain | Build command |
|---|---|---|
| Wine patch build | C, `configure`/`make`, mingw-w64 | `./scripts/build-wine.sh all` |
| MoltenVK patch | C++/Objective-C++, full Xcode | `scripts/build-moltenvk.sh` |
| ARM Wine payload | C, `configure`/`make` | `scripts/build-wine-arm.sh` |
| FineWine Patcher.app | Swift / SwiftPM | `swift build` (or `scripts/build-app.sh`) |
| CI & release scripts | Python 3 | invoked by workflows |

### 1.4 Environment variables you will use

| Variable | Effect |
|---|---|
| `NO_UI=1` | Force plain log output (used by CI / piped output); disables the live terminal dashboard |
| `DEBUG=light` / `DEBUG=1` | Capture Wine error-only / full CrossOver logs (direct launch, unsupported for gameplay) |
| `GPTK_DIR` | Point the swap at a mounted GPTK DMG's `redist/lib/external` |
| `SKIP_GPTK=1` | Rebuild the patched app with stock D3DMetal 3.0 |
| `MVK_VER` / `MVK_ARCH` | Pin a MoltenVK release / target arch (`aarch64` for ARM) |
| `ARM_WINE_TAG` | Wine tag for the ARM build (default `wine-11.21`) |
| `MOD_CHAIN`, `MOD_BOTTLE`, … | Enable the optional EFMI mod-chain step in the swap script |

---

## 2. Project Structure & Architecture

### 2.1 Repository layout

```bash
Endfield_FineWine/
├── scripts/                     # Build / deploy / bottle / launch / capture shell scripts
│   ├── build-wine.sh            # deps → fetch → apply → configure → build
│   ├── build-wine-arm.sh        # ARM64EC Wine payload build
│   ├── build-moltenvk.sh        # Patched MoltenVK build
│   ├── swap-into-crossover.sh   # Deploy patched modules into a CrossOver copy
│   ├── create-bottle.sh         # Create/update the "Arknights Endfield" bottle
│   ├── launch-endfield.sh       # (Unsupported) direct game launch helper
│   ├── notproton-register.sh    # Register the runner with NotProton/Steam
│   ├── package.sh / apply-modules.sh
│   ├── 01-capture-failure.sh    # Failure-log capture helper
│   └── lib/menu-helper.sh       # Menu Helper replacement script
├── patches/                     # Wine source patches (LGPL-2.1-or-later)
│   ├── x64/stage1-macos/        # Rosetta signal fixes (0F 1F NOP skip, mov cr3)
│   ├── x64/stage2-dwproton/     # dw-proton port: misc/, em-backports/, ace-core/
│   ├── x64/moltenvk/            # Patched MoltenVK (from mary-ext fork)
│   ├── ARM/stage1-macos/        # ARM64EC ntdll/nsi fixes
│   └── ARM/winemac-shim/        # Runtime alpha shim for CrossOver ARM
├── patcher-app/                 # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/ # PatcherEngine.swift, ContentView.swift, ModChain.swift, ...
│   ├── Tests/FineWinePatcherTests/  # e.g. ModChainTests.swift
│   ├── scripts/                 # verify-app-payload.py, check-telemetry-privacy.py
│   └── build-app.sh
├── tests/                       # Python tests (e.g. test-msync-waitall.py)
├── docs/                        # User guides + engineering write-ups (see docs/README.md)
├── mod-injection/               # XXMI/EFMI mod-loading research
├── research/                    # Compatibility-layer research notes
└── .github/
    ├── workflows/               # build.yml, nightly.yml, update-wiki.yml
    └── scripts/                 # Python CI/release automation
```python

### 2.2 Runtime architecture (what the patches do)

The solution combines **two novel Rosetta 2 signal-handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic-linker `LC_RPATH` correction, and a **surgical 3-module swap** into CrossOver.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe backported functions"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```javascript

Only **three modules** are swapped into CrossOver (plus `lsass.exe`/`wineboot.exe`/`wineserver` for the ACE-CORE fix set):

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Backported NT kernel functions |

### 2.3 The `LC_RPATH` requirement (critical)

CrossOver's `ntdll.so` dlopens `cxcompatdb.so` at process start to configure the graphics backend. That library depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Because dyld resolves a dlopen'd library's rpaths through the **calling image**, the swapped `ntdll.so` must carry CrossOver's rpath:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

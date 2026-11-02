# Endfield_FineWine Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
3. [Coding Standards & Guidelines](#coding-standards--guidelines)  
4. [Project Structure & Architecture](#project-structure--architecture)  
5. [Testing Procedures](#testing-procedures)  
6. [CI/CD Pipeline](#ci-cd-pipeline)  
7. [Contribution Guidelines](#contribution-guidelines)  
8. [Debugging & Troubleshooting](#debugging--troubleshooting)  
9. [Build & Release Process](#build--release-process)  
10. [Code Review Procedures](#code-review-procedures)  
10. [Development Tools & Links](#development-tools--links)  

---  

## Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity IL2CPP game) to run on Apple Silicon macOS through a **custom‑patched CrossOver Wine** build.  

- The project is **purely user‑space** – no kernel‑driver changes, no DRM circumvention, and it does **not** redistribute CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself.  
- All patches are **LGPL‑2.1‑or‑later** (Wine) or **GNU GPL‑3.0‑or‑later** (scripts, app, docs).  
- The repository is organized into three main areas:  

| Area | Purpose | Key Files |
|------|---------|-----------|
| **Core compatibility** | Patches to Wine (`patches/`) and the custom Wine build (`scripts/build-wine.sh`, `scripts/swap-into-crossover.sh`). | `patches/`, `scripts/` |
| **Application & UI** | The **FineWine Patcher** GUI (SwiftUI) and the **XXMI/3DMigoto** mod‑loader integration (`patcher-app/`). | `patcher-app/`, `patcher-app/README.md` |
| **Documentation & Guides** | User‑facing guides, architecture notes, experiment plan, and reference material. | `docs/`, `README.md`, `project-information/` |

---  

## Development Environment Setup

### 1. Prerequisites

| Tool | Minimum version | Install command |
|------|----------------|-----------------|
| **Homebrew** | 4.0+ | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Xcode Command Line Tools** | 15.0+ | `xcode-select --install` |
| **Git** | 2.40+ | `brew install git` |
| **Python 3.11** | 3.11+ | `brew install python@3.11` |
| **Swift** (for the Patcher app) | 5.9+ | Xcode 15+ (install from App Store) |
| **Xcode** (optional, for building the Patcher app) | 15.0+ | App Store |
| **Docker** (optional, for CI) | 24.0+ | `brew install --cask docker` |
| **GitHub CLI** (optional) | 2.35+ | `brew install gh` |
| **Ansible** (optional, for reproducible env) | 2.15+ | `brew install ansible` |

### 2. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 3. Set up the development environment

```bash

# 1. Install required Homebrew packages

brew install \
  bison \
  mingw-w64 \
  meson \
  pkg-config \
  freetype \
  gnutls \
  molten-vk \
  sdl2 \
  gphoto2 \
  gst-plugins-base \
  krb5 \
  sane-backends \
  git \
  python@3.11 \
  clang \
  llvm \
  cmake \
  ninja \
  ninja-build \
  zip \
  unzip \
  xz \
  openssl \
  libffi \
  zlib

# 2. Ensure the correct clang is on PATH (Homebrew clang 16+)

export CC=$(brew --prefix clang)/bin/clang
export CXX=$(brew --prefix clang)/bin/clang++

# 3. Verify the patched clang (if you use the cx-llvm bottle)

# (skip if you are building the standard Wine source)

brew install gcenx/wine/cx-llvm   # optional – see issue #51 for status

# 4. Add the custom Wine build script to your PATH

export PATH="$PWD/scripts:$PATH"
```bash

### 4. Verify the build environment

```bash

# Check that the required tools are reachable

which wine64
which clang
which meson
which ninja
which swiftc   # optional, for Patcher app
```bash

If any command fails, revisit the Homebrew installation or the `PATH` export.

---  

## Coding Standards & Guidelines

| Area | Rule |
|------|------|
| **Language** | Use **Swift** for the Patcher GUI, **Bash** for scripts, **Python 3.11** for helper utilities, and **C** for Wine patches. |
| **Formatting** | Follow the **Google C++ Style Guide** for C files (`clang-format -style=google`). For Swift, use **SwiftLint** with the `SwiftLint` configuration shipped in `patcher-app/`. |
| **Naming** | - Types: `PascalCase` (classes, structs). <br> - Functions & variables: `snake_case`. <br> - Constants: `UPPER_SNAKE_CASE`. |
| **Comments** | - Block comments: `/** … */` <br> - Inline comments: `#` on the same line, no trailing spaces. <br> - Docstrings for public functions (`///`). |
| **Error handling** | - Return `Result` types (`enum Success { case ok, case error(String) }`) in Swift. <br> - In Bash, use `set -e` and explicit `echo "ERROR: …"` for fatal failures. |
| **Logging** | - Use `CX_LOG` (the project’s logging wrapper) for all runtime messages. <br> - In scripts, write to `~/endfield-debug/<timestamp>/cxlog.txt`. |
| **Testing** | - Unit tests in Swift (`patcher-app/Tests/`) and Python (`tests/`). <br> - Integration tests run via the `scripts/` harness (`scripts/run-tests.sh`). |
| **Commit messages** | - Prefix with a short imperative verb (`Add`, `Fix`, `Refactor`, `Docs`). <br> - Include a short description and a longer explanatory paragraph if needed. <br> - Reference issue numbers (`Fix #43`). |
| **Branching** | - `main` = stable, production‑ready builds. <br> - `dev` = ongoing work, CI runs on every push. <br> - Feature branches: `feature/<short‑description>`. |
| **Versioning** | - Use **Semantic Versioning** (`MAJOR.MINOR.PATCH`). <br> - Tag releases with `vX.Y.Z` and push to GitHub. |
| **Documentation** | - All public APIs must have a docstring/comments. <br> - README, CONTRIBUTING, and architecture docs are required. |

### 4.1. Linting & Formatting

```bash

# Swift

brew install swiftlint
swiftlint # runs all checks

# C

clang-format -i $(git ls-files '*.c' '*.h')
```bash

### 4.2. Code Review Checklist

- [ ] Does the change respect the **license** (LGPL‑2.1 for Wine patches, GPL‑3.0 for scripts)?  
- [ ] Are **unit tests** added or updated?  
- [ ] Is the **build** clean (`make clean && make -j$(sysctl -n hw.ncpu)`)?  
- [ ] Are **runtime logs** captured (`CX_LOG`) and reviewed?  
- [ ] Does the change **not** introduce new runtime dependencies?  
- [ ] Is the **documentation** (README, docs) updated if the public API changed?  

---  

## Project Structure & Architecture

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions CI workflows
├─ docs/                         # Architecture, experiment plan, user guides
│   ├─ 01-...md
│   ├─ 02-...md
│   └─ 13-working-solution.md
├─ project-information/           # Deep technical write‑ups
│   ├─ 01-ace-anticheat-and-endfield.md
│   ├─ 02-dwproton-ace-patches.md
│   └─ 13-working-solution.md
├─ patches/                       # Wine patches (LGPL‑2.1)
│   ├─ x64/
│   │   ├─ stage1-macos/
│   │   └─ stage2-dwproton/
│   └─ README.md
├─ scripts/                       # Build, swap, bottle creation, capture
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   └─ run-tests.sh
├─ patcher-app/                   # FineWine Patcher GUI (SwiftUI)
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ModChain.swift
│   │   │   └─ PatcherEngine.swift
│   │   └─ ContentView.swift
│   ├─ Tests/
│   │   └─ FineWinePatcherTests/
│   ├─ ContentView.swift
│   ├─ PatcherEngine.swift
│   └─ README.md
├─ patcher-app/README.md
├─ README.md
└─ CONTRIBUTING.md
```text

### 4.1. Core Compatibility Layer

- **Wine patches** (`patches/`) are applied to a **stand‑alone Wine source tree** that is built by `scripts/build-wine.sh`.  
- The **swap script** (`scripts/swap-into-crossover.sh`) copies the patched binaries into a copy of `CrossOver.app`, re‑signs the bundle, and removes quarantine attributes.  
- The **custom Wine** is **x86_64** (run under Rosetta 2) – the `win32on64` compiler is **not required** for Endfield (the game is 64‑bit only).  

### 4.2. Patcher Application

- The **Patcher** is a **stand‑alone SwiftUI app** (`patcher-app/`).  
- It mirrors the steps performed by the shell script, exposing them via a **single “Mod Chain”** button.  
- The app **does not** modify any Wine DLLs; it only edits `d3dx.ini` inside the EFMI folder and copies the backend `d3d11.dll` into the patched app bundle.  

### 4.3. Mod Loader Integration

- **XXMI Launcher** and **EFMI** are separate Windows‑style packages that run under Wine.  
- The **injector** (`3dmloader.dll`) is loaded by the launcher, which then injects the **XXMI `d3d11.dll`** into the game process.  
- The **load‑order** is controlled by the `[System] proxy_d3d11` entry in `d3dx.ini` (see §7).  

---  

## Testing Procedures

### 5.1. Unit Tests

| Language | Framework | Location |
|----------|-----------|----------|
| Swift | XCTest | `patcher-app/Tests/FineWinePatcherTests/` |
| Python | pytest | `tests/` (e.g., `tests/test_swap.py`) |
| Bash | Bats (optional) | `scripts/` |

**Example Swift test** (`patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift`):

```swift
import XCTest
@testable import FineWinePatcher

final class ModChainTests: XCTestCase {

    func testApplyIsIdempotent() throws {
        let plan = try makeTestPlan()
        try PatcherEngine.shared.applyModChain(plan: plan)
        // Re‑apply must be a no‑op
        try PatcherEngine.shared.applyModChain(plan: plan)
        // Verify state unchanged
        XCTAssertEqual(plan.d3dxIni.lastModified, plan.d3dxIni.lastModified)
    }
}
```text

### 5.2. Integration / End‑to‑End Tests

- **A1 – Injection verification** – run the XXMI Launcher, enable EFMI, and watch `WINEDEBUG=+loaddll` output for `d3d11.dll`.  
- **A2 – Backend switch** – change `CX_GRAPHICS_BACKEND` in `cxbottle.conf` and verify the game still launches.  
- **A3 – Crash‑free launch** – run the game for at least 30 min, capture `cxlog.txt`, verify no `EXCEPTION_ACCESS_VIOLATION` or `stack overflow` loops.  

### 5.3. Performance & Memory

- Use `top`, `vm_stat`, and `iosh` to record RAM/CPU usage on a 16 GB M4 Mac.  
- Verify that the **memory‑pressure freeze** does **not** occur when the game is launched with the patched Wine and the recommended settings (`DXMT` + `-force-d3d11`).  

### 5.4. Test Automation

The CI pipeline (see §6) runs the following steps on each push:

1. **Lint** – `swiftlint`, `clang-format`, `shellcheck`.  
2. **Unit tests** – `swift test` and `pytest`.  
3. **Integration test** – spin up a temporary bottle, run `scripts/run-tests.sh`, capture logs, and assert that the game reaches the login screen.  

All tests must pass before a PR can be merged.

---  

## CI/CD Pipeline

### 6.1. GitHub Actions Workflow

File: `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [ main, dev ]
  pull_request:
    branches: [ main, dev ]

jobs:
  build-and-test:
    runs-on: macos-latest
    env:
      CC: clang
      CXX: clang++
      BISON: $(brew --prefix bison)/bin/bison
      MACOSX_DEPLOYMENT_TARGET: 10.14

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # needed for version bumping

      - name: Set up Homebrew
        run: |
          /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
          brew install bison mingw-w64 meson pkg-config clang clang++ ninja

      - name: Install additional deps
        run: |
          brew install freetype gnutls molten-vk sdl2 gphoto2 gst-plugins-base krb5 sane-backends

      - name: Build custom Wine
        run: |
          chmod +x scripts/build-wine.sh
          ./scripts/build-wine.sh all

      - name: Run unit tests
        run: |
          cd patcher-app
          swift test

      - name: Run integration tests
        run: |
          ./scripts/run-tests.sh

      - name: Lint
        run: |
          brew install swiftlint
          swiftlint

      - name: Upload logs on failure
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: debug-logs
          path: ~/endfield-debug/**/*.txt
```text

### 6.2. Release Process

1. **Tag a release** on `main` (e.g., `v1.2.0`).  
2. GitHub Actions automatically builds the **universal binary** for macOS (x86_64) and publishes it as a **GitHub Release asset**.  
3. The release notes include:  

  - New patch set (list of `patches/` files).  
  - Known issues and work‑arounds.  
  - Instructions for a fresh install (run `./scripts/build-wine.sh all && ./scripts/swap-into-crossover.sh`).  

4. **Version bump** – edit `VERSION` in `README.md` and commit the change before tagging.  

---  

## Contribution Guidelines

1. **Fork** the repository and create a **feature branch** (`git checkout -b feature

# Endfield_FineWine Development Documentation

> **Status:** ✅ Working (2026‑09‑23)  
> **Target Platform:** Apple Silicon macOS (M‑series)  
> **Core Engine:** Custom‑patched CrossOver Wine (x86_64 under Rosetta 2)  
> **Game:** Arknights: Endfield (Unity IL2CPP, DirectX 11)  

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)  
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)  
3. [Project Structure and Architecture](#3-project-structure-and-architecture)  
4. [Testing Procedures](#4-testing-procedures)  
5. [CI/CD Pipeline](#5-ci-cd-pipeline)  
6. [Contribution Guidelines](#6-contribution-guidelines)  
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)  
8. [Build and Release Processes](#8-build-and-release-processes)  
9. [Code Review Procedures](#9-code-review-procedures)  
10. [Links to Development Tools](#10-links-to-development-tools)  

---

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Requirement |
|-----------|-------------|
| **OS** | macOS 15 (Sequoia) or newer; Apple Silicon (M1/M2/M3/M4) |
| **Compiler** | Xcode Command Line Tools (`xcode-select --install`) |
| **Homebrew** | Installed (`/opt/homebrew/bin/brew`) |
| **Python** | 3.11+ (for scripts) |
| **Git** | 2.40+ |
| **CrossOver** | 26.3+ (or 27.0 Preview) – licensed copy required |

### 1.2 Homebrew Packages

```bash
brew install \
  bison \
  gcenx/wine/cx-llvm \
  flex \
  mingw-w64 \
  pkg-config \
  freetype \
  gnutls \
  sdl2 \
  molten-vk \
  meson \
  ninja \
  git \
  python \
  clang \
  clang-format \
  clang-tidy \
  pre-commit \
  python-pip \
  pipx
```python

### 1.3 Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 1.4 Building the Patched Wine (x86_64 under Rosetta 2)

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Install dependencies (see 1.2) and ensure bison ≥ 3.0 is on PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# Build the Wine source (64‑bit, Rosetta)

./scripts/build-wine.sh all
```python

**Key script (`scripts/build-wine.sh`)**  
```bash

# !/usr/bin/env bash

set -euo pipefail

# Parse arguments

MODE=${1:-all}
BUILD_ROOT="${PWD}/build"

# 1) Deps

./scripts/build-wine.sh deps

# 2) Fetch source (CrossOver 26.3 source tarball)

./scripts/build-wine.sh fetch

# 3) Apply patches

./scripts/build-wine.sh apply

# 4) Configure & build

./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```python

**Important notes**
- The build forces `arch -x86_64` (Rosetta 2) – the `win32on64` compiler is **not** needed for Endfield (64‑bit only).  
- Ensure `bison` ≥ 3.0 is on `PATH`; otherwise the configure step fails.  

### 1.4 Deploying the Patched Wine into CrossOver

```bash

# 1) Copy the CrossOver app (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2) Swap the Wine binaries into the new app

./scripts/swap-into-crossover.sh \
  --app /Applications/CrossOver_Endfield_Patch.app \
  --bottle "Arknights Endfield" \
  --mode path   # or --mode copy for copy‑mode fallback
```python

**`scripts/swap-into-crossover.sh`** (excerpt)
```bash

# !/usr/bin/env bash

set -euo pipefail

APP_PATH="${1:-/Applications/CrossOver.app}"
BOTTLE_NAME="${2:-Arknights Endfield}"
MODE="${3:-path}"   # "path" or "copy"

# Locate the patched app bundle

CXR="${APP_PATH}/Contents/SharedSupport/CrossOver"

# Copy the 3 patched modules

cp -a "${BUILD_ROOT}/dlls/ntdll/ntdll.so" "${CXR}/lib/wine/x86_64-unix/ntdll.so"
cp -a "${BUILD_ROOT}/dlls/kernel32/kernel32.dll" "${CXR}/lib/wine/x86_64-windows/kernel32.dll"
cp -a "${BUILD_ROOT}/dlls/ntoskrnl/ntoskrnl.exe" "${CXR}/lib/wine/x86_64-windows/ntoskrnl.exe"

# Re‑sign the bundle (ad‑hoc signature)

codesign --force --sign - "${APP_PATH}"
xattr -drs com.apple.quarantine "${APP_PATH}"
```bash

### 1.5 Optional: GPTK4 / D3DMetal 4 Upgrade (optional)

If you want the newest graphics stack, mount Apple’s **Game Porting Toolkit 4** DMG and run:

```bash
GPTK_DIR="/Volumes/GamePortingToolkit4/redist/lib/external"
./scripts/swap-into-crossover.sh \
  --app /Applications/CrossOver_Endfield_Patch.app \
  --bottle "Arknights Endfield" \
  --gptk "$GPTK_DIR"
```bash

> **Note:** The GPTK step is optional; DXMT (DXMT) works without it and is the recommended path for Endfield.

---

## 2. Coding Standards and Guidelines

### 2.1 General Principles

- **Readability > cleverness** – code should be understandable to a newcomer.
- **Consistency** – follow the style of the existing codebase (mostly Python and C/C++).
- **Self‑documenting** – use clear names, docstrings, and comments where intent is not obvious.
- **No magic numbers** – define constants for all magic values.

### 2.2 Python Style

- **PEP 8** (PEP 20) with `black` formatting and `isort` sorting.
- **Type hints** – required for all public functions and modules.
- **Docstrings** – use Google style (`"""Brief summary\n\nDetailed description\n\nArgs:\n    arg1 (type): description\n\nReturns:\n    type: description\n"""`).

### 2.2 C/C++ Style

- **clang‑format** with `-style=file` (configuration in `.clang-format`).
- **Clang‑tidy** enabled in CI; treat warnings as errors.
- **Naming**
  - Types: `PascalCase` (e.g., `PatcherEngine`).
  - Functions & variables: `snake_case` (e.g., `apply_mod_chain`).
  - Constants: `UPPER_SNAKE_CASE` (e.g., `CX_GRAPHICS_BACKEND`).

### 2.3 Commit Messages

- **Prefix** with the type (`feat:`, `fix:`, `chore:`, `refactor:`, `test:`).
- **Short summary** (≤ 50 characters).
- **Optional body** (wrapped at 72 chars) explaining *why* the change was needed.
- **Example**  
  ```text
  feat: add support for DXMT backend selection
  Add CX_GRAPHICS_BACKEND=dxmt to cxbottle.conf and update backend parsing.
```sql

### 2.4 Pull Request Process

1. **Branch naming** – `feature/<short-description>` or `bugfix/<issue‑id>`.
2. **Open a PR** against `main`.
3. **CI runs** automatically (see §5). All checks must pass before review.
4. **Two reviewers** must approve (or one senior reviewer).  
5. **Squash‑merge** after CI passes and all required checks are green.

### 2.5 Linting & Formatting

- **Python** – `black`, `isort`, `flake8`, `pylint`.
- **C/C++** – `clang-format`, `clang-tidy`.
- CI enforces these automatically; local runs are encouraged.

---

## 3. Project Structure and Architecture

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions, issue templates
├─ .vscode/                     # VS Code settings (optional)
├─ patches/                     # Wine patches (LGPL‑2.1)
│   ├─ x64/
│   │   ├─ stage1-macos/        # Rosetta 2 NOP & privileged‑instruction fixes
│   │   └─ stage2-dwproton/     # dw-proton ACE patches
│   └─ ... (other arch/OS patches)
├─ scripts/                     # Build, swap, launch, capture scripts
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   └─ 01-capture-failure.sh
├─ patcher-app/                 # FineWine Patcher GUI (SwiftPM)
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ChainBackend.swift
│   │   │   ├─ PatcherEngine.swift
│   │   │   └─ ContentView.swift
│   └─ Tests/
│       └─ ModChainTests.swift
├─ src/                         # Core Wine source (patched)
│   ├─ dlls/
│   │   ├─ ntdll/
│   │   ├─ kernel32/
│   │   └─ ntoskrnl/
│   └─ ... (other Wine modules)
├─ tests/                       # Unit & integration tests
│   ├─ unit/
│   └─ integration/
├─ docs/                        # All documentation (this file + others)
│   ├─ 01-development.md
│   ├─ 02-coding-standards.md
│   └─ ... (roadmap, troubleshooting, etc.)
└─ README.md
```python

### 3.1 Key Modules

| Module | Purpose | Primary Language |
|--------|---------|------------------|
| `patches/` | Wine source patches (LGPL‑2.1) | C |
| `scripts/` | Build, swap, launch, capture utilities | Bash / Python |
| `patcher-app/` | GUI for applying patches, creating bottles, signing | Swift |
| `src/` | Patched Wine source (ntdll, kernel32, ntoskrnl, etc.) | C |
| `tests/` | Unit & integration tests (pytest, XCTest) | Python / Swift |

### 3.2 Architecture Overview

```python
+-------------------+       +-------------------+       +-------------------+
|  Endfield Game  | <---> |  CrossOver Wine   | <---> |  Apple D3DMetal   |
| (Unity IL2CPP)   |       | (x86_64 + Rosetta) |       |  (Metal 4)        |
+-------------------+       +-------------------+       +-------------------+
          ^                         ^                         ^
          |                         |                         |
          |                         |                         |
          v                         v                         v
+-------------------+       +-------------------+       +-------------------+
|  Patcher App      | <---> |  Patch Scripts    | <---> |  System Calls     |
| (GUI)             |       | (bash / Python)   |       |  (DXMT, D3DMetal) |
+-------------------+       +-------------------+       +-------------------+
```python

- **Game → Launcher → Wine** – The Gryphline launcher (`Launcher.exe`) spawns `Endfield.exe` with `-force-d3d11`.  
- **Wine → D3DMetal** – The patched `ntdll.so` injects the `0F 1F` NOP‑skip and privileged‑instruction fixes, enabling ACE to load.  
- **D3DMetal → Metal** – DXMT or D3DMetal backend translates DirectX 11 calls to Metal, which the Apple GPU executes.

---

## 4. Testing Procedures

### 4.1 Unit Tests

- **Framework:** `pytest` (Python) + `XCTest` (Swift) for UI components.  
- **Coverage:** `pytest-cov` for Python; `xcodebuild -coverage` for Swift.  
- **Run:**  
  ```bash

# Python unit tests

  pytest -vv tests/unit

# Swift UI tests

  xcodebuild test -scheme PatcherEngine -destination 'platform=macOS,arch=arm64'
```text

### 4.2 Integration Tests

- **Scripted end‑to‑end flows** using the provided scripts:
  - `scripts/create-bottle.sh` – creates a fresh bottle with the desired backend.  
  - `scripts/swap-into-crossover.sh` – swaps patched Wine into CrossOver.  
  - `scripts/01-capture-failure.sh` – captures logs for a given launch.  

- **Example flow** (full launch):
  ```bash
  ./scripts/create-bottle.sh --backend dxmt --name "Arknights Endfield"
  ./scripts/swap-into-crossover.sh --app /Applications/CrossOver_Endfield_Patch.app
  ./scripts/launch-endfield.sh --debugmsg "+process,+

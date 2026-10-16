# Endfield_FineWine — Development Documentation

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools and Links](#development-tools-and-links)

---

## Development Environment Setup

### Prerequisites

| Component | Requirements |
|-----------|------------|
| **Hardware** | Apple Silicon Mac (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |

### Required Dependencies

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Build tools (verify versions)

which bison        # Must be ≥ 3.0 (not /usr/bin/bison)
which meson
which git
which make
which flex
```bash

### Directory Structure

```bash
Endfield_FineWine/
├── docs/                    # Documentation (this repo)
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/deploy/launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftUI)
├── tests/                 # Test suite
├── .github/               # CI/CD workflows
├── LICENSE
└── README.md
```bash

### Initial Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
           freetype gnutls molten-vk sdl2

# Install Rosetta 2 (if not already)

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver 26.3 is installed

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should output: wine-26.3.0 (or similar)

```text

---

## Coding Standards and Guidelines

### General Conventions

1. **Confidence Tagging**: All claims tagged inline as `[confidence: high/medium/low]`
2. **VERIFIER CAUTION**: Mark places where adversarial fact-checking downgraded/corrected/refuted original findings
3. **macOS-specific unknowns**: Explicitly called out since primary evidence is Linux/Proton
4. **Code block formatting**: Use fenced code blocks with appropriate language specifiers

### Python Script Standards

```python

# scripts/generate-wiki.py - Example structure

def main():
    """Generate wiki documentation from project data."""

# ... implementation

    pass

if __name__ == "__main__":
    main()
```bash

### Shell Script Standards

```bash

# scripts/build-wine.sh - Example structure

# !/usr/bin/env bash

set -euo pipefail

# Exit on error, treat unset variables as error, fail on pipe errors

# One-shot build

./scripts/build-wine.sh all

# Step-by-step

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```yaml

### Documentation Conventions

- **Numbered docs**: `00`–`09` written during research phase; `10`–`14` track implementation results
- **Unnumbered guides**: `installation.md`, `graphics-performance.md`, `troubleshooting.md`
- **Confidence inline**: `[confidence: high/medium/low]` on claims where it matters
- **VERIFIER CAUTION**: Marks corrected/refuted findings
- **macOS unknowns**: Explicitly called out

---

## Project Structure and Architecture

### High-Level Architecture

```text
Endfield_FineWine/
├── patches/                    # Wine module patches
│   ├── stage1-macos/           # Rosetta 2 bug fixes (our additions)
│   └── stage2-dwproton/        # dw-proton ACE patches
├── scripts/                    # Automation scripts
│   ├── build-wine.sh           # Build patched Wine from source
│   ├── swap-into-crossover.sh # Deploy into CrossOver app
│   ├── create-bottle.sh        # Create game bottle
│   ├── launch-endfield.sh      # Launch the game
│   └── ...
├── patcher-app/               # GUI patcher (SwiftUI)
│   ├── Sources/FineWinePatcher/
│   └── ContentView.swift
├── tests/                      # Test suite
│   └── test-msync-waitall.py
└── .github/                    # CI/CD workflows
```text

### Core Components

#### 1. Wine Patching System

- **Two novel Rosetta 2 bug fixes** in `dlls/ntdll/unix/signal_x86_64.c`:
  - `0F 1F` multi-byte NOP skip (VMProtect/TenProtect protector)
  - `mov cr3` privileged instruction → `EXCEPTION_PRIV_INSTRUCTION` delivery
- **dw-proton ACE patches** (17 ntoskrnl.exe backports, int3 dispatcher spoof)
- **Surgical module swap**: Only 3 modules replaced in CrossOver:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 spoof)
  - `ntoskrnl.exe` (17 kernel backports)

#### 2. Graphics Backend Architecture

```text
Endfield Engine (Unity IL2CPP)
       │
       ▼
DirectX 11 (-force-d3d11) ← Required (DX12/Vulkan fail)
       │
       ▼
Graphics Translation:
  ├─ DXMT (D3D11 → Metal) ← Recommended
  │   └─ Supports TAAU/FSR3/DLSS (with NGX fix)
  └─ D3DMetal (GPTK) ← Optional upgrade (GPTK4)
       └─ D3DMetal 3.0 bundled with CrossOver 26
```python

#### 3. Deployment Pipeline

```python
Build Patched Wine
       │
       ▼
Swap modules into CrossOver copy
       │
       ▼
Create bottle (Arknights Endfield)
       │
       ▼
Install Gryphline launcher
       │
       ▼
Launch via patched CrossOver
```text

### Key Files and Their Purposes

| File/Script | Purpose |
|-------------|---------|
| `scripts/build-wine.sh` | Build patched Wine from CrossOver 26.3 source |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into CrossOver app |
| `scripts/create-bottle.sh` | Create game bottle with D3DMetal/DXMT settings |
| `scripts/launch-endfield.sh` | Launch the game with proper flags |
| `patches/stage1-macos/` | Our Rosetta 2 bug fixes |
| `patches/stage2-dwproton/` | dw-proton ACE patches |
| `patcher-app/` | GUI application for building/deploying |

---

## Testing Procedures

### Test Suite

The project includes one test file:

```bash

# Run the existing test

python3 -m pytest tests/test-msync-waitall.py
```python

### Test Coverage

| Test File | Purpose |
|-----------|---------|
| `tests/test-msync-waitall.py` | Tests MSync (Mach semaphore synchronization) behavior |

### Manual Testing Checklist

After building and deploying:

1. **Launch verification**: Game reaches login screen
2. **Graphics backend**: DXMT + `-force-d3d11` renders correctly
3. **Anti-cheat**: ACE passes without driver errors
4. **Performance**: FPS targets met (120 FPS on M4 Pro, ~45-60 on base M1/M2)
5. **Thermal**: Chip reaches ~90°C under sustained play (normal for this workload)
6. **Memory**: 16 GB Macs may experience swap pressure; quit background apps

### Test Commands

```bash

# Capture debug log

DEBUG=1 ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh > cxlog.txt 2>&1

# Lightweight: only error channels

$CXBIN/wine --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "Endfield.exe" > wine.log 2>&1
```python

---

## CI/CD Pipeline

### Workflows

The project has three GitHub Actions workflows:

1. **`build.yml`** — Build patched Wine from source
2. **`nightly.yml`** — Nightly builds and testing
3. **`update-wiki.yml`** — Generate wiki documentation

### Build Workflow (`build.yml`)

```yaml
name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Homebrew
        uses: Homebrew/actions/setup-homebrew@master
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Install dependencies
        run: |
          brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
                   freetype gnutls molten-vk sdl2
      
      - name: Build patched Wine
        run: |
          ./scripts/build-wine.sh all
          
      - name: Swap into CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
          
      - name: Create bottle
        run: |
          ./scripts/create-bottle.sh
```yaml

### Nightly Workflow (`nightly.yml`)

```yaml
name: Nightly

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly-build:
    runs-on: macos-latest
    steps:
      - ... (same as build workflow)
      - name: Run tests
        run: python3 -m pytest tests/
      
      - name: Generate release notes
        run: |
          ./scripts/generate-release-notes.py
```python

### Wiki Update Workflow (`update-wiki.yml`)

```yaml
name: Update Wiki

on:
  push:
    branches: [ main ]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Generate wiki
        run: |
          ./scripts/generate-wiki.py
          git add docs/wiki/
          git commit -m "Update wiki documentation"
          git push
```text

### CI/CD Checks

| Check | Description |
|-------|-------------|
| `build-wine` | Patched Wine builds successfully |
| `swap-crossover` | Module swap into CrossOver works |
| `create-bottle` | Bottle creation completes |
| `launch-test` | Game launches to login screen |
| `tests` | All unit tests pass |

---

## Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Create a branch** from `main`: `git checkout -b feature/short-description`
3. **Run the test suite** to ensure baseline passes
4. **Make your changes** following the coding standards
5. **Commit with clear messages**: `git commit -m "feat: add new functionality"`
6. **Push to your fork**: `git push origin feature/short-description`
7. **Open a Pull Request**

### Branch Naming Conventions

- `feature/...` — New features
- `bugfix/...` — Bug fixes
- `hotfix/...` — Critical production fixes
- `docs/...` — Documentation updates
- `refactor/...` — Code restructuring

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Types:
- `feat` — New feature
- `fix` — Bug fix
- `docs` — Documentation changes
- `style` — Formatting, missing semi-colons, etc.
- `refactor` — Code refactoring
- `test` — Adding missing tests
- `chore` — Update build scripts, etc.

### Pull Request Process

1. **Fill PR template** with:
  - Description of changes
  - Reason for changes
  - Testing performed
  - Screenshots (if UI changes)

2. **Link related issues**: `Fixes #123` or `Related to #456`

3. **Request review** from maintainers

4. **Address feedback** promptly

5. **Squash and merge** once approved

### Code of Conduct

- Be respectful and inclusive
- Assume good faith
- Focus on the technical discussion
- No harassment or discrimination

---

## Debugging and Troubleshooting Tips

### Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Version mismatch | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` which re-seals |
| **ACE "driver error 13"** | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths; launch patched app only |
| **Launcher crashes (QtWebEngine)** | Chromium renderer under Wine | Use `scripts/launch-endfield.sh` or direct `wine --cx-app` path |
| **White/blank screen after update** | Renderer reset to Vulkan/DX12 | Re-select DirectX 11 in launcher settings |
| **Black screen on later launches** | Registry data corruption | Delete `HKCU\\Software\\Gryphline\\Endfield` via regedit |
| **Game runs but ACE reports STOPPED** | ACE-CORE watchdog timeout | Harmless for gameplay; user-mode ACE stays connected |
| **High Resolution Mode white screen** | Quadruples pixel count | Leave High Resolution Mode off |
| **Vulkan mode black screen after FPS change** | MoltenVK swapchain bug | Upgrade to MoltenVK 1.4.2 or play in DX11 |

### Debug Logging

```bash

# Lightweight: only error channels

$CXBIN/wine --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "Endfield.exe" > wine.log 2>&1

# Full log with timestamps and PIDs

CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt" \
  "$CXBIN/wine" --bottle

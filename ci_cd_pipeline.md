# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Links to Development Tools](#links-to-development-tools)

---

## 1. Development Environment Setup

### Prerequisites

| Component | Requirements |
|-----------|------------|
| **OS** | macOS 15 (Sequoia) or newer, Apple Silicon (M-series) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **CrossOver** | Licensed version 26.3 from CodeWeavers |
| **Disk space** | ~5 GB for build tree |

### Required Tools

```bash

# Install Homebrew dependencies

brew install bison flex mingw-w64 pkg-config git make

# Verify Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver is installed and at correct version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should report Wine 11.0 (CrossOver 26.3)

```bash

### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Set up git submodules if needed

git submodule update --init --recursive

# Create a dedicated build directory

mkdir -p build && cd build
```bash

### Build Dependencies Verification

```bash

# Check bison version (must be ≥ 3.0)

bison --version | head -1

# Verify mingw-w64 is available

which x86_64-w64-mingw32-gcc

# Check pkg-config

pkg-config --version
```yaml

---

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims where they matter
- **⚠️ VERIFIER CAUTION** marks adversarial fact-check corrections
- **macOS-specific unknowns** explicitly called out (primary evidence from Linux/Proton)
- All markdown follows GitHub Flavored Markdown specification

### Python Script Conventions

```python

# Script naming: lowercase with underscores

# Example: scripts/build-wine.sh, scripts/swap-into-crossover.sh

# Shebang for shell scripts

# !/usr/bin/env bash

# Error handling

set -euo pipefail

# Logging pattern

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >&2
}

# Exit on critical errors

die() {
    log "ERROR: $*"
    exit 1
}
```python

### Shell Script Guidelines

- Use `arch -x86_64 bash` for x86_64 builds under Rosetta 2
- Always quote variables to prevent word splitting
- Use `set -euo pipefail` for error handling
- Document environment variables at function start
- Prefer `install_name_tool` over `install_name` for rpath management

### Documentation Standards

- Inline confidence: `[confidence: high/medium/low]`
- `⚠️ VERIFIER CAUTION` for corrected/refuted findings
- `macOS-specific unknown` for unmeasured claims
- Code blocks with syntax highlighting
- Tables for configuration and state

### File Naming Conventions

- Scripts: `verb-noun.sh` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- Patches: `XX-description.patch` (e.g., `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch`)
- Documentation: `XX-topic.md` (e.g., `01-ace-anticheat-and-endfield.md`)
- Tests: `test-*.py` or `test-*.sh`

---

## 3. Project Structure and Architecture

### Top-Level Directory Layout

```text
Endfield_FineWine/
├── .github/                    # CI/CD workflows
│   ├── workflows/
│   └── scripts/
├── docs/                       # Documentation (this repo)
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-ace-core-regression.md
│   ├── graphics-performance.md
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── technical.md
├── patches/                    # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/           # Rosetta 2 bug fixes
│   └── stage2-dwproton/        # dw-proton ACE patches
├── scripts/                    # Build/deploy/launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ...
├── patcher-app/              # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   ├── Tests/
│   └── ContentView.swift
├── tests/                      # Test suite
│   └── test-msync-waitall.py
├── LICENSE                     # MIT for scripts/docs, LGPL for patches
├── README.md                   # User-facing quick start
└── CONTRIBUTING.md           # Contribution guidelines
```text

### Key Architecture Components

#### Wine Patching System

```text
┌─────────────────────────────────────────────────────────────┐
│  CrossOver 26.3 (Wine 11.0)                                 │
│  └─┬  Three patched modules swapped:                         │
│     │  1. ntdll.so  → Rosetta 2 signal fixes                │
│     │  2. kernel32.dll → int3 dispatcher spoof               │
│     │  3. ntoskrnl.exe → 17 kernel backports                │
│     └─┬  GPTK4/D3DMetal optional upgrade                    │
│        │                                                       │
│  Patched app: CrossOver_Endfield_Patch.app                  │
│  └─ Bottle: Arknights Endfield (win64)                      │
│       └─ Graphics: DXMT + -force-d3d11 (recommended)        │
└─────────────────────────────────────────────────────────────┘
```text

#### Patch Set Composition

| Category | Files | Purpose |
|----------|-------|---------|
| **Stage 1 (macOS)** | `dlls/ntdll/unix/signal_x86_64.c` | Two Rosetta 2 bug fixes: `0F 1F` NOP-skip + privileged-instruction handling |
| **Stage 2 (dw-proton)** | `dlls/kernel32/module.c` | int3-stub `KiUser*Dispatcher` spoof |
| | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` QPC reimplementation |
| | `dlls/ntoskrnl.exe/` | 17 ntoskrnl.exe em-backports for ACE |
| | `dlls/win32u/vulkan.c` | Build fix for minimal Wine |

### Module Swap Architecture

Instead of rebuilding entire CrossOver, the project:

1. Builds minimal 64-bit-only Wine (no graphics libs)
2. Swaps only 3 core modules into CrossOver copy
3. Preserves CrossOver's D3DMetal/Metal + fonts/TLS
4. Adds `@loader_path/../../../lib64` rpath to ntdll.so

---

## 4. Testing Procedures

### Test Suite

The project includes one test file:

```python

# tests/test-msync-waitall.py

"""Test MSync waitall behavior in CrossOver Wine"""
import subprocess
import pytest

def test_msync_waitall():
    """Verify MSync synchronization works correctly"""

# Test implementation

    pass
```javascript

### Testing Strategy

| Test Level | Scope | Execution |
|------------|-------|-----------|
| **Unit** | Individual script functions | `pytest tests/` |
| **Integration** | End-to-end bottle creation | Manual verification |
| **Hardware** | Game launch on target Mac | `scripts/01-capture-failure.sh` |

### Running Tests

```bash

# Run the existing test suite

pytest tests/

# Verify MSync behavior specifically

./scripts/01-capture-failure.sh --help

# Capture failure logs for debugging

DEBUG=light ./scripts/launch-endfield.sh

# or

DEBUG=1 ./scripts/launch-endfield.sh  # Full CrossOver log
```text

### Test Coverage

- **Current coverage**: 1 unit test file
- **Gap**: Hardware-level game launch testing requires physical Mac
- **TODO**: Add automated bottle creation tests

### Failure Capture Workflow

```bash

# Standard failure capture

./scripts/01-capture-failure.sh

# With debug channels

CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt" \
  ./scripts/launch-endfield.sh

# Lightweight stderr redirect

"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  > wine.log 2>&1
```python

---

## 5. CI/CD Pipeline

### GitHub Actions Workflows

The project has three primary workflows:

```yaml

# .github/workflows/build.yml

name: Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # 2:00 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - runs-on: macos-latest

# Nightly build and release notes generation

      - uses: actions/checkout@v4
      - name: Generate release notes
        run: |
          python .github/scripts/generate-release-notes.py
      - name: Update wiki
        run: |
          python .github/scripts/generate-wiki.py
```python

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki
on:
  push:
    branches: [main]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki documentation
        run: |
          python .github/scripts/generate-wiki.py
```python

### Pipeline Stages

1. **Build**: Compile patched Wine from source
2. **Deploy**: Swap modules into CrossOver copy
3. **Test**: Verify bottle creation and game launch
4. **Generate**: Create wiki and release notes
5. **Publish**: Push artifacts to releases

### CI/CD Artifacts

- `FineWine Patcher.app` bundles
- Patched Wine build artifacts
- Wiki documentation (auto-generated)
- Release notes (auto-generated)

### Pipeline Status Badges

The README includes these badges:

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

---

## 6. Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the roadmap**: `docs/09-implementation-roadmap.md`
3. **Check open issues**: GitHub Issues
4. **Set up environment**: Follow `Development Environment Setup` section

### Branch Naming Conventions

```text
feature/xxx        # New feature
bugfix/xxx         # Bug fix
hotfix/xxx         # Critical production fix
docs/xxx           # Documentation update
wip/xxx            # Work in progress
```html

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```yaml

Types:
- `feat` — New feature
- `fix` — Bug fix
- `docs` — Documentation change
- `style` — Formatting, missing semi-colons, etc.
- `refactor` — Code change that neither fixes a bug nor adds a feature
- `test` — Adding missing tests or correcting existing tests
- `chore` — Updating build tasks, package manager configs, etc.

### Pull Request Process

1. **Create a branch** from `main`
2. **Make changes** following coding standards
3. **Add/update tests

# Endfield_FineWine — Development Documentation

> **Endfield_FineWine** is a set of patches, scripts, and documentation that enable **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This document covers the development environment, coding standards, architecture, CI/CD, contribution guidelines, and build/release processes.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [CI/CD Pipeline](#4-cicd-pipeline)
5. [Contribution Guidelines](#5-contribution-guidelines)
6. [Debugging and Troubleshooting](#6-debugging-and-troubleshooting)
7. [Build and Release Processes](#7-build-and-release-processes)
8. [Code Review Procedures](#8-code-review-procedures)
9. [Development Tools](#9-development-tools)

---

## 1. Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Notes |
|-------------|------------------|-------|
| **Hardware** | Apple Silicon (M-series) | Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 / 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon path: `/opt/homebrew`) |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Git** | 2.30+ | For cloning and patch management |

### Installing Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison flex git make pkg-config meson ninja

# Install cross-compilation tools

brew install mingw-w64

# Install additional tools

brew install coreutils gnu-sed
```bash

### Cloning the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Setting Up the Build Environment

```bash

# Install Homebrew dependencies for Wine build

./scripts/build-wine.sh deps

# Verify the toolchain

arch -x86_64 clang --version
arch -x86_64 gcc --version
```python

### Python Environment (for scripts)

The project includes Python scripts for wiki generation and release notes:

```bash

# Create a virtual environment

python3 -m venv .venv
source .venv/bin/activate

# Install dependencies (if any are added in the future)

pip install -r requirements.txt 2>/dev/null || echo "No requirements.txt found"
```python

---

## 2. Coding Standards and Guidelines

### General Principles

- **Clarity over cleverness**: Code should be readable and maintainable.
- **Document assumptions**: Especially for Wine patches and macOS-specific behavior.
- **Minimal changes**: Patches should be surgical and targeted.
- **Cross-platform awareness**: While macOS is the target, consider Linux/Wine compatibility where relevant.

### Shell Script Standards

All shell scripts in `scripts/` follow these conventions:

```bash

# !/usr/bin/env bash

set -euo pipefail  # Exit on error, undefined vars, pipe failures

# Use descriptive variable names

PATCH_DIR="${PATCH_DIR:-$(pwd)/patches}"
BUILD_DIR="${BUILD_DIR:-$(pwd)/build}"

# Functions should be well-documented

usage() {
    echo "Usage: $0 [deps|fetch|apply|configure|build|all]"
    echo "  deps     - Install Homebrew dependencies"
    echo "  fetch    - Download CrossOver Wine source"
    echo "  apply    - Apply all patches"
    echo "  configure - Configure the build"
    echo "  build    - Compile Wine"
    echo "  all      - Run all steps (default)"
}
```python

### Python Script Standards

Python scripts in `.github/scripts/` follow PEP 8:

```python

# !/usr/bin/env python3

"""Generate wiki documentation from markdown files."""

import os
import sys
from pathlib import Path

def main():
    """Main entry point for wiki generation."""
    docs_dir = Path(__file__).parent.parent.parent / "docs"

# ... implementation

```text

### Patch Standards

- Patches must include a descriptive header comment.
- Each patch should address a single concern.
- Patches must apply cleanly to the target Wine version.
- Include `#ifdef` guards for architecture-specific code.

Example patch header:
```c
/*
- Workaround for tpshell (TenProtect shell) dispatcher detection.
- Returns an int3 stub for KiUserApcDispatcher/KiUserCallbackDispatcher
- to defeat ACE's environment probe.
 *
- See: docs/02-dwproton-ace-patches.md
 */
```html

### Git Commit Standards

- Use clear, descriptive commit messages.
- Reference relevant documentation or issues.
- Separate commits for patches, scripts, and documentation.

```html
Format: <type>(<scope>): <subject>

Examples:
  fix(scripts): handle missing GPTK_DIR gracefully
  feat(patches): add Rosetta 2 NOP-skip fix for 0F 1F
  docs: update installation guide for CrossOver 26.3
```text

---

## 3. Project Structure and Architecture

### Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # CI build workflow
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki update workflow
├── docs/
│   ├── installation.md               # Installation guide
│   ├── graphics-performance.md       # Graphics backend documentation
│   ├── troubleshooting.md          # Common issues and fixes
│   ├── technical.md                  # Technical architecture
│   ├── performance.md                # Performance benchmarks
│   ├── 14-performance-on-16gb-macs.md # 16GB Mac performance
│   ├── project-information/          # Research documentation
│   │   ├── 00-EXECUTIVE-SUMMARY.md
│   │   ├── 01-ace-anticheat-and-endfield.md
│   │   ├── 02-dwproton-ace-patches.md
│   │   ├── 03-crossover-wine-architecture.md
│   │   ├── 04-building-crossover-wine.md
│   │   ├── 05-swapping-into-crossover.md
│   │   ├── 06-graphics-and-gptk.md
│   │   ├── 07-rosetta-and-windows-spoofing.md
│   │   ├── 08-risks-unknowns-open-questions.md
│   │   ├── 09-implementation-roadmap.md
│   │   ├── 10-milestone-1-results.md
│   │   ├── 11-linux-vs-macos-comparison.md
│   │   ├── 12-stage1-protector-fault.md
│   │   ├── 13-working-solution.md
│   │   ├── references.md
│   │   └── README.md
│   └── mod-injection/                # Mod injection research
│       ├── 01-xxmi-efmi-mod-loading.md
│       ├── 02-wine-dll-loading-and-mod-dlls.md
│       ├── 03-crossover-backend-landscape.md
│       ├── 04-dwproton-and-related-patches.md
│       ├── 05-known-issues-and-references.md
│       ├── 06-experiment-plan.md
│       ├── 07-load-ordering-and-chaining.md
│       ├── 08-patcher-integration-plan.md
│       └── README.md
├── patches/
│   ├── stage1-macos/                 # macOS-specific Rosetta fixes
│   ├── stage2-dwproton/              # dw-proton anti-cheat patches
│   ├── moltenvk/                     # MoltenVK patches
│   └── README.md                     # Patch inventory and licensing
├── scripts/
│   ├── build-wine.sh                 # Build patched Wine
│   ├── swap-into-crossover.sh        # Deploy patches into CrossOver
│   ├── create-bottle.sh              # Create game bottle
│   ├── launch-endfield.sh            # Launch game with debug options
│   ├── capture-failure.sh            # Capture failure logs
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package patched modules
│   ├── apply-modules.sh              # Apply modules to CrossOver
│   └── README.md                     # Script documentation
├── patcher-app/                      # FineWine Patcher.app GUI
│   ├── Sources/FineWinePatcher/
│   ├── Tests/FineWinePatcherTests/
│   └── README.md
├── LICENSE                           # MIT for scripts/docs, LGPL for patches
├── README.md                         # Project overview
└── CONTRIBUTING.md                   # Contribution guidelines
```text

### Architecture Overview

The project follows a **layered architecture**:

```text
┌─────────────────────────────────────────────────────────┐
│                    Endfield Game (x86_64)               │
├─────────────────────────────────────────────────────────┤
│  CrossOver Wine (x86_64 under Rosetta 2)               │
│  ├─ Patched ntdll.so (Rosetta fixes + QPC timing)      │
│  ├─ Patched kernel32.dll (int3 dispatcher spoof)       │
│  └─ Patched ntoskrnl.exe (17 kernel backports)         │
├─────────────────────────────────────────────────────────┤
│  CrossOver Runtime (D3DMetal/DXMT/DXVK + GPTK4)        │
├─────────────────────────────────────────────────────────┤
│  macOS (Apple Silicon, Metal, Rosetta 2)                │
└─────────────────────────────────────────────────────────┘
```text

### Key Components

1. **Patches (`patches/`)**
  - `stage1-macos/`: Rosetta 2 signal handling fixes (NOP-skip, privileged instruction)
  - `stage2-dwproton/`: Anti-cheat patches ported from dw-proton (ntoskrnl backports, int3 spoof, QPC timing)
  - `moltenvk/`: MoltenVK patches for Vulkan renderer support

2. **Scripts (`scripts/`)**
  - `build-wine.sh`: Orchestrates the Wine build process
  - `swap-into-crossover.sh`: Deploys patched modules into CrossOver
  - `create-bottle.sh`: Creates the game bottle with correct settings
  - `launch-endfield.sh`: Launches the game with debug options

3. **Patcher App (`patcher-app/`)**
  - GUI application for non-developer users
  - Mirrors the script-based workflow
  - Written in Swift using SwiftPM

4. **CI/CD (`.github/workflows/`)**
  - Automated builds, nightly builds, and wiki updates

---

## 4. CI/CD Pipeline

### Workflows

The project uses GitHub Actions for continuous integration and deployment:

#### Build Workflow (`build.yml`)

```yaml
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
      - name: Install dependencies
        run: ./scripts/build-wine.sh deps
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Verify build
        run: |
          file build/wine-build64/dlls/ntdll/ntdll.so
          codesign --verify build/wine-build64/dlls/ntdll/ntdll.so
```yaml

#### Nightly Workflow (`nightly.yml`)

```yaml
name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build with latest patches
        run: ./scripts/build-wine.sh all
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: nightly-build
          path: build/wine-build64/
```yaml

#### Wiki Update Workflow (`update-wiki.yml`)

```yaml
name: Generate Wiki Documentation
on:
  push:
    branches: [main]
    paths:
      - 'docs/**'
  workflow_dispatch:

jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
      - name: Deploy wiki
        uses: actions/configure-pages@v4
        with:
          publish_dir: ./wiki
```python

### Build Status Badges

The README includes CI status badges:

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

### Release Process

Releases are managed through GitHub Releases:

1. **Tag creation**: `git tag -a v1.0.0 -m "Release v1.0.0"`
2. **Push tags**: `git push origin v1.0.0`
3. **GitHub Actions** automatically builds and packages the release
4. **Release notes** are generated by `.github/scripts/generate-release-notes.py`

---

## 5. Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Run tests and verify builds
5. Submit a pull request

### What We're Looking For

- **Bug fixes** for the patched Wine modules
- **Documentation improvements** in `docs/`
- **Script enhancements** in `scripts/`
- **Performance optimizations**
- **Testing on additional hardware configurations**

### What We're NOT Looking For

- Changes to game files or anti-cheat bypass
- Redistribution of proprietary software (CrossOver, Wine, GPTK, game files)
- Modifications that provide in-game advantages

### Pull Request Process

1. Ensure your code follows the [coding standards](#2-coding-standards-and-guidelines)
2. Update documentation if your changes affect user workflows
3. Add or update tests if applicable (note: this project currently has no tests)
4. Ensure CI passes
5. Get at least one approval from maintainers

### Reporting Issues

When reporting issues, please include:

- macOS version and hardware (M-series chip model)
- CrossOver version
- Steps to reproduce
- Relevant logs (use `DEBUG=1 ./scripts/launch-endfield.sh`)
- Expected vs. actual behavior

---

## 6. Debugging and Troubleshooting

### Debug Logging

The project provides several debugging tools:

#### Launch with Debug Output

```bash

# Light debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+seh,+virtual" \
  --wait-children --cx-app "$TARGET"
```bash

#### Capture Failure Logs

```bash

# Use the failure capture script

./scripts/capture-failure.sh

# Or manually with Wine debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Common Debugging Scenarios

#### 1. Wine Module Loading Issues

```bash

# Check which d3d11.dll is loaded

WINEDEBUG=+loaddll wine Endfield.exe 2>&1 | grep d3d11

# Check library dependencies

otool -L build/wine-build64/dlls/ntdll/ntdll.so
```bash

#### 2. Code Signing Issues

```bash

# Verify bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check entitlements

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app

# Re-seal if needed

codesign --force --sign - --preserve-metadata=entitlements /

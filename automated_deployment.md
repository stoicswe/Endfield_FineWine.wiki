# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat support, graphics translation, and Rosetta 2 compatibility fixes.

## Table of Contents

- [1. Development Environment Setup](#1-development-environment-setup)
- [2. Coding Standards & Guidelines](#2-coding-standards--guidelines)
- [3. Project Structure & Architecture](#3-project-structure--architecture)
- [4. Testing Procedures](#4-testing-procedures)
- [5. CI/CD Pipeline](#5-cicd-pipeline)
- [6. Contribution Guidelines](#6-contribution-guidelines)
- [7. Debugging & Troubleshooting](#7-debugging--troubleshooting)
- [8. Build & Release Processes](#8-build--release-processes)
- [9. Code Review Procedures](#9-code-review-procedures)
- [10. Development Tools & Resources](#10-development-tools--resources)

---

## 1. Development Environment Setup

### Prerequisites

#### Hardware Requirements

- **Apple Silicon Mac** (M-series, actively cooled - MacBook Air is OFF-LIMITS)
- **24 GB+ Unified Memory** recommended (16 GB minimum, with performance limitations)
- **macOS 15 (Sequoia)** or newer (tested on 27.0)

#### Software Dependencies

```bash

# Required system tools

xcode-select --install                    # Xcode Command Line Tools
softwareupdate --install-rosetta --agree-to-license  # Rosetta 2

# Package manager (Homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Project dependencies

brew install bison git make pkg-config mingw-w64 meson freetype gnutls molten-vk sdl2
```bash

#### CrossOver Installation

```bash

# Download licensed CrossOver 26.3 from CodeWeavers

# Install to /Applications/CrossOver.app

```bash

#### Development Tools

```bash

# For building Wine from source

brew install gcenx/wine/cx-llvm  # CrossOver's patched clang (if available)

# Or compile from sources if needed

```bash

### Environment Configuration

#### Shell Environment

```bash

# Set up build directories

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
export PATH="$PATH:/usr/local/bin:/opt/homebrew/bin"

# macOS deployment target

export MACOSX_DEPLOYMENT_TARGET=10.14

# Bison must be first in PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
```bash

#### Bottle Configuration

```bash

# Create and configure the Arknights Endfield bottle

export BOTTLE_NAME="Arknights Endfield"
export BOTTLE_PATH="$HOME/Library/Application Support/CrossOver/Bottles/$BOTTLE_NAME"

# Set graphics backend and MSync

export CX_GRAPHICS_BACKEND="dxmt"
export WINEMSYNC="1"
```python

---

## 2. Coding Standards & Guidelines

### Code Style

#### Python Scripts

```python

# !/usr/bin/env python3

"""
Module docstring with brief description.
"""

import os
import sys
from pathlib import Path

# Use double quotes for strings

def example_function(param_name: str) -> bool:
    """Example function with type hints."""
    if not param_name:
        return False
    return True
```python

#### Shell Scripts

```bash

# !/usr/bin/env bash

# Use bash 4+ features

set -euo pipefail

# Indentation with 2 spaces

function example_function() {
    local param_name="$1"
    
    if [[ -z "$param_name" ]]; then
        return 1
    fi
    
    echo "Processing: $param_name"
}
```bash

### Documentation Standards

#### Markdown Documentation

- Use `#` for main title, `##` for sections, `###` for subsections
- Include `⚠️` for warnings, `✅` for completed items, `❌` for not applicable
- Use tables for comparisons and specifications
- Include code blocks with proper syntax highlighting

#### Code Comments

```c
/**
- Function: handle_cet_nop
- Description: Rosetta 2 fix for multi-byte NOP handling
- Parameters:
- - rip: Instruction pointer
- - trap_info: Trap information structure
- Returns: NTSTATUS
 */
static NTSTATUS handle_cet_nop(CONTEXT *context, TRAP_INFO *trap_info)
{
    /* Decode multi-byte NOP (0F 1F) and advance RIP */
    if (trap_info->exception_record->ExceptionCode == EXCEPTION_ILLEGAL_INSTRUCTION) {
        /* Check for 0F 1F multi-byte NOP */
        if (is_multibyte_nop(context->Rip)) {
            context->Rip += get_nop_length(context->Rip);
            return STATUS_SUCCESS;
        }
    }
    return STATUS_NOT_IMPLEMENTED;
}
```python

### Licensing Headers

```python

# MIT License

# Copyright (c) 2026 Endfield_FineWine Contributors

#

# Permission is hereby granted, free of charge, to any person obtaining a copy

# of this software and associated documentation files, to deal in the Software

# without restriction, including without limitation the rights to use, copy,

# modify, merge, publish, distribute, sublicense, and/or sell copies of the

# Software, and to permit persons to whom the Software is furnished to do so,

# subject to the following conditions:

#

# The above copyright notice and this permission notice shall be included in all

# copies or substantial portions of the Software.

#

# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR

# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,

# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE

# AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER

# LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE

# OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF

# ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

```text

---

## 3. Project Structure & Architecture

### Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   └── workflows/              # CI/CD workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                        # Documentation
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── troubleshooting.md
├── scripts/                     # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── capture-failure.sh
├── patches/                     # Wine patches
│   ├── stage1-macos/            # Rosetta 2 fixes
│   └── stage2-dwproton/         # dw-proton ACE patches
├── mod-injection/              # Mod loading research
│   ├── README.md
│   └── *.md (detailed research)
├── project-information/         # Technical architecture docs
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   └── *.md (milestone reports)
├── LICENSE
├── README.md
└── *.py, *.sh, *.swift, *.c, *.h   # Source files
```text

### Architecture Overview

#### Core Components

1. **Patched Wine Modules**
  - `ntdll.so` - Rosetta 2 signal handling fixes
  - `kernel32.dll` - KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe` - 17 ntoskrnl.exe em-backports

2. **Graphics Translation**
  - **DXMT** - DirectX 11 → Metal translation (recommended)
  - **D3DMetal** - DirectX 11/12 → Metal (GPTK4 optional)
  - **DXVK** - DirectX → Vulkan → MoltenVK (experimental)

3. **Anti-Cheat Compatibility**
  - ACE kernel driver emulation
  - Timing fixes (`NtDelayExecution` via QPC)
  - Environment detection spoofing

#### Build Process Flow

```mermaid
graph TD
    A[Start] --> B[Build Dependencies]
    B --> C[Download CrossOver Wine Source]
    C --> D[Apply Patches]
    D --> E[Configure Wine]
    E --> F[Build Wine]
    F --> G[Swap into CrossOver]
    G --> H[Create Bottle]
    H --> I[Install Game]
    I --> J[Test Launch]
```yaml

### Key Files

#### Critical Configuration Files

**Bottle Configuration (`cxbottle.conf`)**
```ini
{
    "win64": true,
    "graphics": {
        "backend": "dxmt",
        "dlss": true,
        "msync": true
    },
    "environment_variables": {
        "CX_GRAPHICS_BACKEND": "dxmt",
        "WINEMSYNC": "1"
    }
}
```text

**Game Settings (`Endfield.exe` registry)**
```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Gryphline\Endfield]
"GraphicsQuality"=dword:00000002
"ResolutionWidth"=dword:02560
"ResolutionHeight"=dword:01600
"ForceD3D11"=dword:00000001
```text

---

## 4. Testing Procedures

### Test Suite Structure

#### Unit Tests

```bash

# Run all tests

./scripts/test-all.sh

# Run specific test module

./scripts/test-module.sh tests/test-msync-waitall.py
```bash

#### Integration Tests

```bash

# Test build process

./scripts/build-wine.sh all

# Test deployment

./scripts/swap-into-crossover.sh

# Test bottle creation

./scripts/create-bottle.sh
```bash

### Test Scripts

#### Test Runner Script

```bash

# !/bin/bash

# scripts/test-all.sh

set -euo pipefail

echo "Running Endfield_FineWine test suite..."

# Unit tests

echo "Running unit tests..."
python -m pytest tests/ -v

# Build tests

echo "Testing build process..."
./scripts/build-wine.sh --dry-run

# Integration tests

echo "Testing integration..."
./scripts/swap-into-crossover.sh --dry-run

echo "All tests passed!"
```bash

#### Failure Capture Script

```bash

# !/bin/bash

# scripts/capture-failure.sh

set -euo pipefail

TIMESTAMP=$(date +%Y%m%d-%H%M%S)
OUTDIR="failure-logs/${TIMESTAMP}"

mkdir -p "$OUTDIR"
export CX_LOG="$OUTDIR/cxlog.txt"
export WINEDEBUG="err+all,+seh,+module,+ntoskrnl"

echo "Capturing failure logs to $OUTDIR"
echo "Log file: $CX_LOG"

# Launch with debug logging

./scripts/launch-endfield.sh

# Collect logs if game fails

if [ ! -f "$CX_LOG" ]; then
    cp -r ~/Library/Logs/CrossOver "$OUTDIR/" 2>/dev/null || true
    cp -r ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield "$OUTDIR/" 2>/dev/null || true
fi

echo "Failure logs saved to $OUTDIR"
```python

### Test Coverage

#### Code Coverage Configuration

```python

# pytest.ini

[pytest]
testpaths = tests/
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = -v --cov=scripts --cov-report=html --cov-report=term-missing

[tool:pytest]
markers =
    integration: marks tests as integration tests
    unit: marks tests as unit tests
    slow: marks tests as slow running
```python

---

## 5. CI/CD Pipeline

### GitHub Actions Workflow

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build Endfield_FineWine

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-14 # Apple Silicon
    strategy:
      matrix:
        python-version: [3.9, 3.10, 3.11]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest pytest-cov
    
    - name: Set up Homebrew
      run: |
        HOMEBREW_NO_AUTO_UPDATE=1
        brew install bison git make pkg-config mingw-w64 meson freetype gnutls molten-vk sdl2
    
    - name: Build Wine
      run: |
        ./scripts/build-wine.sh all
      timeout-minutes: 120
    
    - name: Test build
      run: |
        ./scripts/test-all.sh
      timeout-minutes: 60
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: build-artifacts-${{ matrix.python-version }}
        path: |
          build/
          artifacts/
        retention-days: 7
```python

#### Nightly Testing (`.github/workflows/nightly.yml`)

```yaml
name: Nightly Testing

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly-test:
    runs-on: macos-14
    strategy:
      matrix:
        backend: [dxmt, d3dmetal, dxvk]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up environment
      run: |
        export CX_GRAPHICS_BACKEND=${{ matrix.backend }}
        export WINEMSYNC=1
    
    - name: Run integration test
      run: |
        ./scripts/create-bottle.sh
        ./scripts/capture-failure.sh
      timeout-minutes: 180
    
    - name: Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: nightly-test-${{ matrix.backend }}-${{ github.run_number }}
        path: |
          failure-logs/
          test-results/
        retention-days: 3
```bash

#### Wiki Update (`.github/workflows/update-wiki.yml`)

```yaml
name: Update Wiki Documentation

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  update-wiki:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Generate Wiki Documentation
      run: |
        python scripts/generate-wiki.py
        git config --local user.email "action@github.com"
        git config --local user.name "GitHub Action"
        git add docs/
        git commit -m "Auto-update wiki documentation" || exit 0
        git push
```bash

### Environment Variables

#### Build Configuration

```bash

# Build options

export WINE_VERSION="26.3.0"
export BOTTLE_NAME="Arknights Endfield"
export GRAPHICS_BACKEND="dxmt"
export ENABLE_MSYNC="1"
export ENABLE_DLSS="1"
export GPTK4_OPTIONAL="1"

# Debug options

export DEBUG_LEVEL="light"
export WINEDEBUG="err+all,+seh"
export CX_LOG="true"
```text

---

## 6. Contribution Guidelines

### Code Contribution Process

#### Pull Request Template

```markdown

## Description

Brief description of changes...

## Changes Made

- [ ] Added/Modified feature
- [ ] Fixed bug
- [ ] Updated documentation
- [ ] Improved performance
- [ ] Added tests

## Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Performance benchmarks met

## Breaking Changes

- [ ] No breaking changes
- [ ] Documented breaking changes

## Related Issues

- Fixes: #123
- Related: #456

## Code Quality

- [ ] Follows coding standards
- [ ] Includes documentation
- [ ] Has test coverage
- [ ] Passes linting
```bash

#### Branch Strategy

```bash

# Main branch - production ready

git checkout main

# Development branch - active work

git checkout develop

# Feature branches

git checkout -b feature/your-feature-name

# Hotfix branches

git checkout -b hotfix/critical-fix
```bash

### Commit Message Guidelines

#### Conventional Commits

```bash

# Feature

git commit -m "feat: add new graphics backend selection"

# Fix

git commit -m "fix: resolve ACE kernel driver crash"

# Documentation

git commit -m "docs: update installation instructions"

# Refactoring

git commit -m "refactor: clean up build scripts"

# Performance

git commit -m "perf: improve DXMT shader compilation"

# Tests

git commit -m "test: add integration tests for bottle creation"
```text

### Pull Request Checklist

#### Pre-Merge Requirements

- [ ] Code follows project coding standards
- [ ] All tests pass
- [ ] Documentation updated
- [ ] No breaking changes without documentation
- [ ] Code reviewed by at least one maintainer
- [ ] Changes signed off by contributor
- [ ] License headers present
- [ ] Dependencies updated if needed

#### Review Process

```bash

# Request review from maintainer

git checkout feature/your-feature-name
git push origin feature/your-feature-name

# Create pull request

# Fill out PR template

# Request review from @maintainer

# Address feedback

git commit --amend
git push --force
```text

### License Compliance

#### Contribution License Agreement

```markdown
By contributing to Endfield_FineWine, you agree to:

1. Grant a non-exclusive, royalty-free license

# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Build and Release Process](#build-and-release-process)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project combines:

- **Rosetta 2 bug fixes** for VMProtect/TenProtect protector handling
- **Anti-cheat patches** ported from the dw-proton project (ACE anti-cheat support)
- **Graphics translation** optimizations (DXMT, D3DMetal, MoltenVK)
- **Build and deployment scripts** for patching CrossOver
- **A GUI patcher application** for end-user convenience

The project consists of:
- Wine patches (LGPL-2.1-or-later)
- Python scripts for build/deployment
- Swift application for the GUI patcher
- Comprehensive documentation

---

## Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Installation |
|-------------|-----------------|--------------|
| macOS | 15.0 (Sequoia) | System update |
| Apple Silicon | M-series required | N/A |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | 4.0+ | [brew.sh](https://brew.sh) |
| CrossOver | 26.3 (licensed) | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Git | 2.30+ | `brew install git` |
| Python | 3.10+ | `brew install python@3.10` |

### Installing Dependencies

```bash

# Install Homebrew dependencies

brew install git python@3.10 meson ninja pkg-config \
  bison flex mingw-w64 gnutls sdl2

# Install Xcode Command Line Tools

xcode-select --install

# Install Rosetta 2 (required for x86_64 Wine builds)

softwareupdate --install-rosetta --agree-to-license
```bash

### Cloning the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive
```bash

### Setting Up the Build Environment

```bash

# Set up environment variables for building

export CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
export WINE_BUILD_DIR="$PWD/build/wine-build64"
export PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"

# Verify CrossOver installation

"$CX_ROOT/bin/wine" --version
```python

### Python Script Dependencies

The project's Python scripts use only standard library modules. No additional pip packages are required for the core functionality.

For the patcher application development:

```bash

# Install Swift (for the GUI patcher)

# Download from https://www.swift.org/download/

# Or use Xcode's bundled Swift

```text

---

## Project Structure

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/              # CI/CD helper scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/            # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/                  # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/         # Rosetta 2 bug fixes
│   ├── stage2-dwproton/      # Anti-cheat patches from dw-proton
│   └── README.md
├── scripts/                  # Build and deployment scripts
│   ├── build-wine.sh         # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy patches into CrossOver
│   ├── create-bottle.sh      # Create CrossOver bottle
│   ├── launch-endfield.sh    # Launch the game
│   ├── 01-capture-failure.sh # Capture failure logs
│   └── README.md
├── patcher-app/              # GUI patcher application (Swift)
│   ├── Sources/FineWinePatcher/
│   ├── Tests/FineWinePatcherTests/
│   └── README.md
├── tests/                    # Test suite
│   └── test-msync-waitall.py
├── docs/                     # Documentation
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── project-information/
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── 03-crossover-wine-architecture.md
│       ├── 04-building-crossover-wine.md
│       ├── 05-swapping-into-crossover.md
│       ├── 06-graphics-and-gptk.md
│       ├── 07-rosetta-and-windows-spoofing.md
│       ├── 08-risks-unknowns-open-questions.md
│       ├── 09-implementation-roadmap.md
│       ├── 10-milestone-1-results.md
│       ├── 11-linux-vs-macos-comparison.md
│       ├── 12-stage1-protector-fault.md
│       ├── 13-working-solution.md
│       ├── 14-ace-core-regression.md
│       ├── 15-launcher-qtwebengine-crash.md
│       ├── references.md
│       └── README.md
├── LICENSE                   # MIT for scripts/docs, LGPL for patches
├── README.md
└── CONTRIBUTING.md
```python

### Key Components

| Component | Location | Description |
|-----------|----------|-------------|
| Wine Patches | `patches/` | Modifications to CrossOver's Wine (LGPL) |
| Build Scripts | `scripts/` | Shell scripts for building and deploying |
| Patcher App | `patcher-app/` | Swift GUI application |
| CI/CD Scripts | `.github/scripts/` | Python scripts for automation |
| Tests | `tests/` | Python test suite |
| Documentation | `docs/` | Comprehensive technical documentation |

---

## Coding Standards and Guidelines

### Shell Scripts (`scripts/`)

- Use `#!/usr/bin/env bash` shebang
- Enable strict mode: `set -euo pipefail`
- Use 4-space indentation
- Quote all variable expansions
- Use `[[ ]]` for conditionals instead of `[ ]`
- Document functions with comments
- Use descriptive variable names

```bash

# !/usr/bin/env bash

set -euo pipefail

# Function to build Wine with patches

build_wine() {
    local build_dir="$1"
    local source_dir="$2"
    
    echo "Building Wine in $build_dir"
    mkdir -p "$build_dir"
    cd "$build_dir"
    
# Configure and build

    arch -x86_64 "$source_dir/configure" \
        --enable-win64 \
        --with-vulkan \
        --disable-tests
    
    make -j"$(sysctl -n hw.ncpu)"
}
```python

### Python Scripts (`.github/scripts/`)

- Follow PEP 8 style guide
- Use type hints for function signatures
- Include docstrings for all functions
- Use `argparse` for command-line argument parsing
- Handle errors gracefully with try/except blocks

```python

# !/usr/bin/env python3

"""Generate release notes from git commits."""

import argparse
import subprocess
from typing import List, Dict

def get_commits_since_tag(tag: str) -> List[Dict[str, str]]:
    """Get commits since the specified tag."""
    result = subprocess.run(
        ["git", "log", f"{tag}..HEAD", "--pretty=format:%H|%s|%an"],
        capture_output=True,
        text=True,
        check=True
    )

# Parse and return commits

    ...
```json

### Swift Code (`patcher-app/`)

- Follow Swift API Design Guidelines
- Use meaningful type names
- Prefer value types over reference types
- Use `guard` for early returns
- Document public APIs with doc comments

```swift
/// Manages the mod chain configuration for EFMI integration.
struct ModChain {
    /// The graphics backend to chain to.
    let backend: ChainBackend
    
    /// The target DLL path in the CrossOver bundle.
    var targetPath: String {
        switch backend {
        case .d3dmetal:
            return "lib64/apple_gptk/wine/x86_64-windows/d3d11.dll"
        case .dxmt:
            return "lib/dxmt/x86_64-windows/d3d11.dll"
        case .dxvk:
            return "lib/dxvk/x86_64-windows/d3d11.dll"
        case .none:
            return ""
        }
    }
}
```text

### Patch Files

- Use descriptive filenames with sequential numbering
- Include a header comment explaining the patch purpose
- Reference upstream sources where applicable
- Keep patches minimal and focused

```diff

# 0001-ntdll-Add-Rosetta-NOP-skip-fix.patch

# Fixes Rosetta 2 faulting on multi-byte 0F 1F NOP instructions.

# See: docs/project-information/12-stage1-protector-fault.md

--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,15 @@ static void handle_cet_nop(...)
     case 0x1E:
         /* RDSSP */
         ...
- case 0x1F:
- /* Multi-byte NOP (0F 1F) - skip under Rosetta */
- {
- int len = decode_nop_length(context->regs.rip);
- context->regs.rip += len;
- return;
- }
     default:
         ...
```html

---

## Testing Procedures

### Test Suite Structure

The project includes tests in `tests/`:

```javascript
tests/
└── test-msync-waitall.py    # Tests MSync wait-all functionality
```python

### Running Tests

```bash

# Run all tests

python3 -m pytest tests/ -v

# Run specific test

python3 tests/test-msync-waitall.py

# Run with verbose output

python3 -m pytest tests/ -v --tb=short
```python

### Test Categories

#### Unit Tests

Unit tests verify individual components in isolation:

```python

# Example test structure

import unittest

class TestMSyncWaitAll(unittest.TestCase):
    def test_wait_all_returns_correct_count(self):
        """Test that wait_all returns the correct number of signaled objects."""

# Test implementation

        pass
    
    def test_timeout_behavior(self):
        """Test timeout behavior when no objects are signaled."""

# Test implementation

        pass
```python

#### Integration Tests

Integration tests verify the complete build and deployment pipeline:

```bash

# Test the full build pipeline

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```python

#### CI Tests

The CI pipeline runs automated tests on every push and pull request:

```yaml

# .github/workflows/build.yml

name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: python3 -m pytest tests/ -v
```python

### Test Coverage

| Component | Coverage | Notes |
|-----------|----------|-------|
| Build scripts | ✅ | Tested in CI |
| Patch application | ✅ | Verified in CI |
| Module swapping | ✅ | Tested in CI |
| Bottle creation | ✅ | Tested in CI |
| Mod chain integration | ✅ | 9 tests in Swift |
| Failure capture | ✅ | Manual verification |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses three main workflows:

#### 1. Build Workflow (`.github/workflows/build.yml`)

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
        run: |
          brew install meson ninja pkg-config bison flex mingw-w64
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: python3 -m pytest tests/ -v
      - name: Verify patches
        run: ./scripts/verify-patches.sh
```python

#### 2. Nightly Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # Run at 2 AM UTC daily
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build with latest CrossOver
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
      - name: Run integration tests
        run: python3 -m pytest tests/ -v
```python

#### 3. Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

```yaml
name: Generate Wiki Documentation
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
      - name: Deploy wiki
        run: |
          git config --global user.name "github-actions"
          git config --global user.email "github-actions@github.com"

# Deploy to wiki repository

```python

### CI/CD Scripts

The `.github/scripts/` directory contains Python scripts for CI/CD automation:

| Script | Purpose |
|--------|---------|
| `post-bluesky-thread.py` | Post release announcements to Bluesky |
| `validate-issue-version.py` | Validate issue version labels |
| `generate-wiki.py` | Generate wiki documentation from docs |
| `update-issue-version-dropdowns.py` | Update issue template version dropdowns |
| `announce-discord-release.py` | Announce releases on Discord |
| `generate-release-notes.py` | Generate release notes from commits |

### Build Artifacts

CI builds produce:
- Patched Wine binaries
- CrossOver_Endfield_Patch.app bundle
- Test reports
- Release notes

---

## Build and Release Process

### Building Wine from Source

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install Homebrew dependencies
./scripts/build-wine.sh fetch     # Download CrossOver Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile
```bash

### Deploying to CrossOver

```bash

# Deploy patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh

# With GPTK4 support

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# With mod chain support

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

### Creating a Bottle

```bash

# Create the Arknights Endfield bottle

./scripts/create-bottle.sh

# With custom settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```python

### Release Process

1. **Update version numbers** in relevant files
2. **Run full test suite**:
   ```bash
   python3 -m pytest tests/ -v
```python
3. **Build the patcher app**:
   ```bash
   cd patcher-app
   swift build -c release
```bash
4. **Create release branch**:
   ```bash
   git checkout -b release/v1.2.4
```bash
5. **Update documentation** if needed
6. **Create GitHub release** with:
  - Compiled patcher app
  - Patch files
  - Release notes (auto-generated)
7. **Publish release**:
   ```bash
   gh release create v1.2.4 --generate-notes
```bash

### Release Checklist

- [ ] All tests pass
- [ ] Documentation updated
- [ ] Version numbers updated
- [ ] Changelog updated
- [ ] Release notes generated
- [ ] Binary artifacts built
- [ ] Discord announcement sent
- [ ] Bluesky post published

---

## Code Review Procedures

### Pull Request Requirements

All pull requests must:

1. **Pass

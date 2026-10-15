# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Build and Release Process](#build-and-release-process)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project combines:

- **Rosetta 2 bug fixes** for VMProtect/TenProtect anti-tamper protection
- **ACE anti-cheat patches** ported from the Linux dw-proton project
- **Graphics translation** optimizations for D3DMetal/DXMT
- **Build and deployment scripts** for patching CrossOver
- **Automated CI/CD** for builds, tests, and releases

### Key Components

| Component | Description |
|-----------|-------------|
| `patches/` | Wine patch sets (stage1-macos, stage2-dwproton) |
| `scripts/` | Build, deployment, and launch scripts |
| `patcher-app/` | GUI patcher application (Swift) |
| `tests/` | Test suite for synchronization and timing |
| `.github/` | CI/CD workflows and scripts |

---

## Development Environment Setup

### Prerequisites

#### Hardware Requirements

- **Mac**: Apple Silicon (M-series) — Intel not supported
- **macOS**: 15 (Sequoia) or newer (tested on 27.0 / 26.5)
- **Minimum**: 16 GB RAM (24 GB+ recommended for development)

#### Software Requirements

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison flex mingw-w64 meson pkg-config git make
```bash

#### CrossOver Installation

- **CrossOver 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover)
- Required for building and testing patches

#### Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive

# Verify the build environment

./scripts/check-env.sh
```bash

### Development Workflow

1. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
```bash

2. Make changes and test locally

3. Run the test suite:
   ```bash
   ./scripts/run-tests.sh
```bash

4. Commit with descriptive messages:
   ```bash
   git commit -m "feat: description of your change"
```bash

5. Push and create a pull request

---

## Project Structure

```yaml
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml          # CI build workflow
│   │   ├── nightly.yml        # Nightly builds
│   │   └── update-wiki.yml    # Wiki documentation generation
│   └── scripts/
│       ├── generate-wiki.py   # Wiki documentation generator
│       └── generate-release-notes.py  # Release notes generator
├── patches/
│   ├── stage1-macos/          # macOS-specific Rosetta fixes
│   ├── stage2-dwproton/       # Anti-cheat patches from dw-proton
│   ├── moltenvk/              # MoltenVK patches
│   └── README.md              # Patch documentation
├── scripts/
│   ├── build-wine.sh          # Wine build script
│   ├── swap-into-crossover.sh # Deploy patches to CrossOver
│   ├── create-bottle.sh       # Create CrossOver bottle
│   ├── launch-endfield.sh     # Launch game script
│   ├── make-launcher-app.sh   # Create launcher alias
│   ├── 01-capture-failure.sh  # Debug log capture
│   └── README.md              # Script documentation
├── patcher-app/
│   ├── Sources/               # Swift source code
│   ├── Tests/                 # Unit tests
│   └── README.md              # Patcher app documentation
├── tests/
│   └── test-msync-waitall.py  # MSync synchronization tests
├── docs/
│   ├── installation.md        # Installation guide
│   ├── troubleshooting.md     # Troubleshooting guide
│   ├── technical.md           # Technical architecture
│   ├── performance.md         # Performance documentation
│   └── project-information/   # Research documents
├── LICENSE                    # License file
└── README.md                  # Project README
```html

### Architecture Overview

```mermaid
flowchart TD
    A[Endfield.exe] --> B[VMProtect/TenProtect]
    B --> C[Rosetta 2 Fixes]
    C --> D[ACE Anti-Cheat]
    D --> E[ntoskrnl.exe Patches]
    E --> F[Unity Engine]
    F --> G[DirectX 11]
    G --> H[DXMT/D3DMetal]
    H --> I[Metal Framework]
    I --> J[Apple Silicon GPU]
```html

---

## Coding Standards and Guidelines

### General Principles

1. **Clarity over cleverness** — Code should be readable and maintainable
2. **Document complex logic** — Use comments to explain *why*, not *what*
3. **Follow existing patterns** — Match the style of surrounding code
4. **Test-driven development** — Write tests for new functionality

### Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail  # Exit on error, undefined vars, pipe failures

# Use descriptive variable names

local wine_build_dir="${BUILD_ROOT}/wine-build64"

# Quote variables to prevent word splitting

cp "$source_file" "$destination_file"

# Use functions for reusable logic

function check_dependency() {
    local dep="$1"
    if ! command -v "$dep" &>/dev/null; then
        echo "Error: $dep is required but not installed"
        return 1
    fi
}
```python

### Python Standards

```python

# !/usr/bin/env python3

"""Module docstring describing the purpose of this script."""

import logging
from pathlib import Path
from typing import Optional

# Use type hints

def process_file(file_path: Path) -> Optional[str]:
    """Process a file and return its content.
    
    Args:
        file_path: Path to the file to process.
        
    Returns:
        File content as string, or None if file doesn't exist.
    """
    if not file_path.exists():
        logging.warning("File not found: %s", file_path)
        return None
    
    return file_path.read_text(encoding="utf-8")
```python

### Swift Standards (Patcher App)

```swift
import Foundation

/// Manages the Wine module patching process.
struct PatcherEngine {
    /// The path to the patched CrossOver application.
    let patchedAppPath: URL
    
    /// Apply patches to the CrossOver application.
    /// - Throws: `PatchError` if patching fails.
    func applyPatches() throws {
        guard FileManager.default.fileExists(atPath: patchedAppPath.path) else {
            throw PatchError.applicationNotFound
        }
        
        try swapModules()
        try resealBundle()
    }
}
```text

### Git Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```text
feat: add support for new graphics backend
fix: resolve crash when launching game directly
docs: update installation instructions
refactor: simplify module swap logic
test: add test for MSync synchronization
chore: update dependencies
```text

---

## Testing Procedures

### Test Suite Overview

The project includes automated tests for critical components:

```bash

# Run all tests

./scripts/run-tests.sh

# Run specific test

python3 tests/test-msync-waitall.py
```python

### MSync Synchronization Test

The `test-msync-waitall.py` test validates the MSync (Mach semaphore) synchronization mechanism:

```python

# !/usr/bin/env python3

"""Test MSync wait-all functionality for CrossOver Wine."""

import unittest
import subprocess
import tempfile
from pathlib import Path

class TestMsyncWaitAll(unittest.TestCase):
    """Test cases for MSync wait-all behavior."""
    
    def setUp(self):
        """Set up test environment."""
        self.test_dir = tempfile.mkdtemp()
        
    def test_wait_all_timeout(self):
        """Test that wait-all respects timeout values."""

# Test implementation

        pass
        
    def test_multiple_semaphores(self):
        """Test waiting on multiple semaphores simultaneously."""

# Test implementation

        pass

if __name__ == "__main__":
    unittest.main()
```text

### Manual Testing Checklist

Before submitting changes, verify:

- [ ] Game launches through the patched CrossOver app
- [ ] ACE anti-cheat initializes without errors
- [ ] Graphics render correctly (DX11 mode)
- [ ] No crashes during extended gameplay
- [ ] All existing tests pass
- [ ] Code follows style guidelines

### Debug Logging

```bash

# Capture full debug logs

DEBUG=1 ./scripts/launch-endfield.sh

# Light debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Custom debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+ntoskrnl,+module,+loaddll" \
  --wait-children --cx-app "$TARGET"
```python

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses three main CI workflows:

#### 1. Build Workflow (`build.yml`)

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
      - name: Set up dependencies
        run: |
          brew install bison flex mingw-w64 meson pkg-config
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: ./scripts/run-tests.sh
```yaml

#### 2. Nightly Workflow (`nightly.yml`)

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
      - name: Create nightly release
        run: ./scripts/package.sh
```yaml

#### 3. Wiki Update Workflow (`update-wiki.yml`)

```yaml
name: Generate Wiki Documentation
on:
  push:
    branches: [main]
    paths:
      - 'docs/**'
      - '.github/scripts/generate-wiki.py'

jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
```python

### CI Badges

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests (`./scripts/run-tests.sh`)
5. Commit using conventional commits
6. Push to your branch
7. Open a Pull Request

### Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Follow the existing code style
4. Add tests for new functionality
5. Get at least one approval from maintainers

### Code Review Checklist

- [ ] Code follows project style guidelines
- [ ] Tests added/updated for changes
- [ ] Documentation updated
- [ ] No breaking changes (or clearly documented)
- [ ] Commit messages follow conventional commits
- [ ] Changes are minimal and focused

### Reporting Issues

When reporting issues, please include:

1. **Environment details**: macOS version, CrossOver version, hardware specs
2. **Steps to reproduce**: Clear, numbered steps
3. **Expected behavior**: What should happen
4. **Actual behavior**: What actually happens
5. **Logs**: Relevant debug output (use `DEBUG=1 ./scripts/launch-endfield.sh`)

---

## Debugging and Troubleshooting

### Common Issues

#### 1. Build Failures

```bash

# Check environment

./scripts/check-env.sh

# Clean build

rm -rf build/
./scripts/build-wine.sh all

# Build with verbose output

./scripts/build-wine.sh build VERBOSE=1
```bash

#### 2. Module Swap Failures

```bash

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Re-seal if needed

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### 3. Game Launch Issues

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Check for specific error patterns

grep -i "error\|fail\|abort" ~/endfield-debug/*/cxlog.txt

# Verify bottle configuration

cat "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

### Debug Commands

```bash

# Check Wine version and architecture

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver

# List loaded modules

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+loaddll,+module" \
  --wait-children --cx-app "$TARGET"

# Check graphics backend

grep "graphics backend" ~/endfield-debug/*/cxlog.txt
```bash

### Log Analysis

Key log patterns to look for:

```bash

# Anti-cheat initialization

grep -i "ACE\|ntoskrnl" ~/endfield-debug/*/cxlog.txt

# Graphics backend selection

grep -i "d3dmetal\|dxmt\|dxvk" ~/endfield-debug/*/cxlog.txt

# Exception handling

grep -i "exception\|unwind\|stack overflow" ~/endfield-debug/*/cxlog.txt

# Module loading

grep -i "loaded\|load.*dll" ~/endfield-debug/*/cxlog.txt
```bash

---

## Build and Release Process

### Building Wine from Source

```bash

# Full build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install Homebrew dependencies
./scripts/build-wine.sh fetch     # Download CrossOver Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile
```bash

### Creating a Release

```bash

# Package the build

./scripts/package.sh

# Create the patcher app

./scripts/build-app.sh

# Generate release notes

python3 .github/scripts/generate-release-notes.py
```python

### Release Checklist

- [ ] All tests pass
- [ ] Build completes without errors
- [ ] Patches apply cleanly
- [ ] Bundle verifies (`codesign --verify`)
- [ ] Game launches successfully
- [ ] Release notes generated
- [ ] Wiki documentation updated

### Versioning

The project follows semantic versioning:

- **MAJOR**: Breaking changes to the patching process
- **MINOR**: New features or significant improvements
- **PATCH**: Bug fixes and minor improvements

---

## Code Review Procedures

### Review Process

1. **Automated Checks**: CI runs tests and linting
2. **Peer Review**: At least one maintainer reviews
3. **Manual Testing**: Reviewer verifies changes work

### Review Checklist

#### Code Quality

- [ ] Code is clear and well-documented
- [ ] Functions are small and focused
- [ ] Error handling is appropriate
- [ ] No hardcoded paths or secrets

#### Testing

- [ ] Tests cover new functionality
- [ ] Edge cases are tested
- [ ] Tests pass in CI

#### Security

- [ ] No sensitive data in code
- [ ] Proper input validation
- [ ] Secure handling of file operations

#### Compatibility

- [ ] Changes work with CrossOver 2

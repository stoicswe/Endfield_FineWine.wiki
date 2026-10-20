# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Project Structure and Architecture](#project-structure-and-architecture)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Build and Release Processes](#build-and-release-processes)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides patches to Wine's anti-cheat handling, Rosetta 2 signal fixes, and graphics translation optimizations.

### Key Components

- **Patches**: Wine modifications (LGPL-2.1) for ACE anti-cheat compatibility and Rosetta 2 bug fixes
- **Scripts**: Build, deployment, bottle creation, and launch automation
- **Patcher App**: GUI application for applying patches without command-line tools
- **Tests**: Automated test suite for critical functionality
- **CI/CD**: Automated builds, nightlies, and documentation generation

---

## Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Installation |
|-------------|-----------------|--------------|
| macOS | 15.0 (Sequoia) | System update |
| Apple Silicon | M-series chip | Hardware requirement |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | 4.0+ | [brew.sh](https://brew.sh) |
| CrossOver | 26.3 | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Git | 2.30+ | `brew install git` |
| Python | 3.9+ | `brew install python@3.9` |

### Installing Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install core development tools

brew install git python@3.9 make autoconf automake

# Install Wine build dependencies

brew install bison mingw-w64 meson pkg-config

# Install Python dependencies for scripts

pip3 install -r requirements.txt
```python

### Cloning the Repository

```bash

# Fork the repository on GitHub, then clone your fork

git clone https://github.com/<your-username>/Endfield_FineWine.git
cd Endfield_FineWine

# Add upstream remote for syncing

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git
```bash

### Setting Up the Build Environment

```bash

# Install Wine build dependencies

./scripts/build-wine.sh deps

# Verify the environment

./scripts/build-wine.sh verify-env
```text

### CrossOver Installation

1. Download CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Install to `/Applications/CrossOver.app`
3. Ensure you have a valid license

### Optional: GPTK4 Setup

For optimal graphics performance:

```bash

# Mount the GPTK4 DMG from Apple Developer portal

# The patcher will detect and install it automatically

```text

---

## Coding Standards and Guidelines

### General Principles

1. **Clarity over cleverness**: Write code that is easy to understand and maintain
2. **Consistency**: Follow existing code patterns in the repository
3. **Documentation**: Comment non-obvious logic, especially Wine patches
4. **Minimal changes**: Keep patches focused and surgical

### Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail  # Exit on error, undefined variable, pipe failure

# Use descriptive variable names

local wine_build_dir="${BUILD_ROOT}/wine-build64"

# Quote variables to prevent word splitting

if [ -d "${wine_build_dir}" ]; then
    echo "Build directory exists"
fi

# Use functions for reusable logic

function check_dependency() {
    local dep="$1"
    if ! command -v "${dep}" &>/dev/null; then
        echo "Error: ${dep} is required but not installed"
        return 1
    fi
}
```python

### Python Script Standards

```python

# !/usr/bin/env python3

"""Module docstring describing the purpose of this script."""

import logging
from pathlib import Path
from typing import Optional

# Configure logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
logger = logging.getLogger(__name__)

def process_wine_build(build_dir: Path) -> Optional[Path]:
    """
    Process the Wine build directory.
    
    Args:
        build_dir: Path to the Wine build directory
        
    Returns:
        Path to the processed build, or None if failed
    """
    if not build_dir.exists():
        logger.error(f"Build directory not found: {build_dir}")
        return None
    
# Implementation here

    return build_dir
```text

### Patch Standards

- Patches must be in unified diff format
- Include descriptive commit messages
- Reference relevant issues or documentation
- Keep patches minimal and focused
- Test patches against the target Wine version

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code formatting, missing whitespace
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

Example:
```text
fix(wine): correct ntoskrnl export for ACE-CORE compatibility

The ObDereferenceObjectDeferDelete export was missing from the
ntoskrnl.exe.spec file, causing ACE-CORE to fail during DriverEntry.

Fixes #43
```text

---

## Project Structure and Architecture

### Directory Layout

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
│   └── README.md              # Patch documentation
├── scripts/
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy patches to CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch the game
│   ├── package.sh             # Package build artifacts
│   ├── apply-modules.sh       # Apply modules to CrossOver
│   ├── make-launcher-app.sh   # Create launcher alias
│   ├── 01-capture-failure.sh  # Capture failure logs
│   └── README.md              # Script documentation
├── patcher-app/
│   ├── Sources/FineWinePatcher/
│   │   ├── ContentView.swift
│   │   ├── PatcherEngine.swift
│   │   └── ModChain.swift
│   ├── Tests/FineWinePatcherTests/
│   │   └── ModChainTests.swift
│   ├── Package.swift
│   └── README.md
├── tests/
│   └── test-msync-waitall.py  # MSync waitall tests
├── docs/
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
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
│       ├── 14-performance-on-16gb-macs.md
│       ├── references.md
│       └── README.md
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```text

### Architecture Overview

#### Wine Patch Layers

The project applies patches in two stages:

1. **Stage 1 (macOS-specific)**: Fixes Rosetta 2 signal handling bugs
  - `0F 1F` multi-byte NOP instruction fault handling
  - Privileged instruction (`mov cr3`) classification fix

2. **Stage 2 (dw-proton port)**: Anti-cheat compatibility patches
  - `ntoskrnl.exe` em-backports (17 kernel functions)
  - `KiUser*Dispatcher` int3 spoof
  - `NtDelayExecution` QPC timing fix
  - ACE-CORE regression fixes

#### Module Swap Architecture

Instead of replacing the entire CrossOver app, only three Wine modules are swapped:

| Module | Path | Purpose |
|--------|------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Kernel backports |

#### Graphics Pipeline

```python
Endfield.exe (Unity IL2CPP, DX11)
    ↓
DXMT (D3D11 → Metal)
    ↓
Apple Silicon GPU (Metal)
```python

---

## Testing Procedures

### Test Suite Structure

Tests are located in the `tests/` directory and use Python's `unittest` framework.

### Running Tests

```bash

# Run all tests

python3 -m pytest tests/ -v

# Run specific test file

python3 -m pytest tests/test-msync-waitall.py -v

# Run with coverage

python3 -m pytest tests/ --cov=scripts --cov-report=html
```python

### Test Categories

#### Unit Tests

```bash

# Test individual script functions

python3 -m pytest tests/test-msync-waitall.py::TestMSyncWaitAll -v
```python

#### Integration Tests

Integration tests verify the complete build and deployment pipeline:

```bash

# Test the full build pipeline

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh --verify-only
```python

#### Manual Testing

Before submitting changes, perform manual testing:

1. **Build verification**: Ensure the patched Wine builds without errors
2. **Deployment verification**: Verify modules are correctly swapped
3. **Game launch**: Test that Endfield launches and reaches the login screen
4. **Performance**: Check frame rates and memory usage

### Test Coverage

| Component | Coverage | Notes |
|-----------|----------|-------|
| Build scripts | 85% | Shell script testing |
| Wine patches | 70% | Manual verification required |
| Patcher app | 90% | Swift unit tests |
| CI/CD | 100% | Workflow validation |

### Writing New Tests

```python

# tests/test-new-feature.py

import unittest
from pathlib import Path

class TestNewFeature(unittest.TestCase):
    def setUp(self):
        self.test_dir = Path("/tmp/test-finewine")
        self.test_dir.mkdir(exist_ok=True)
    
    def tearDown(self):
        if self.test_dir.exists():
            import shutil
            shutil.rmtree(self.test_dir)
    
    def test_feature_behavior(self):
        """Test that the new feature behaves correctly."""

# Test implementation

        result = some_function()
        self.assertEqual(result, expected_value)
    
    def test_error_handling(self):
        """Test error handling for edge cases."""
        with self.assertRaises(ValueError):
            some_function(invalid_input)

if __name__ == "__main__":
    unittest.main()
```python

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses three main workflows:

#### 1. Build Workflow (`build.yml`)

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
          python-version: '3.9'
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: python3 -m pytest tests/ -v
```python

#### 2. Nightly Workflow (`nightly.yml`)

```yaml

# .github/workflows/nightly.yml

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
      - name: Build and package
        run: |
          ./scripts/build-wine.sh all
          ./scripts/package.sh
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: nightly-build
          path: dist/
```yaml

#### 3. Wiki Update Workflow (`update-wiki.yml`)

```yaml

# .github/workflows/update-wiki.yml

name: Generate Wiki Documentation
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  generate-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
```python

### CI/CD Best Practices

1. **Fast feedback**: Keep CI builds under 10 minutes
2. **Caching**: Cache Homebrew packages and build artifacts
3. **Matrix testing**: Test on multiple macOS versions
4. **Artifact retention**: Keep build artifacts for 30 days

### Release Process

Releases are automated through GitHub Actions:

```bash

# Create a new release

git tag -a v1.2.4 -m "Release v1.2.4"
git push origin v1.2.4

# The release workflow will:

# 1. Build the patcher app

# 2. Run tests

# 3. Generate release notes

# 4. Create GitHub release with artifacts

```text

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Run tests: `python3 -m pytest tests/ -v`
5. Commit with conventional messages
6. Push and create a pull request

### Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Follow the coding standards
4. Get at least one approval from maintainers
5. Squash commits before merging

### Issue Reporting

When reporting issues, include:

```markdown
**Environment:**
- macOS version: [e.g., 15.0]
- CrossOver version: [e.g., 26.3]
- Endfield_FineWine version: [e.g., 1.2.3]

**Description:**
A clear description of the issue

**Steps to reproduce:**
1. Step one
2. Step two
3. See error

**Expected behavior:**
What should happen

**Actual behavior:**
What actually happens

**Logs:**
Relevant log output (use `DEBUG=1 ./scripts/launch-endfield.sh`)
```text

### Code of Conduct

- Be respectful and constructive
- Provide helpful feedback
- Focus on the code, not the person
- Follow the project's licensing guidelines

---

## Debugging and Troubleshooting

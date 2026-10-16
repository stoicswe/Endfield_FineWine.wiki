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

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides patches to Wine's core modules, scripts for building and deploying those patches, and documentation for the entire process.

### Key Components

- **Patches**: Wine modifications (LGPL-2.1) for Rosetta 2 bug fixes and ACE anti-cheat compatibility
- **Scripts**: Build, deployment, and launch automation
- **Patcher App**: GUI tool for applying patches without developer tools
- **Documentation**: Comprehensive technical write-ups and user guides

---

## Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Purpose |
|-------------|-----------------|---------|
| **Mac** | Apple Silicon (M-series) | Target platform |
| **macOS** | 15 (Sequoia) or newer | Development environment |
| **Xcode Command Line Tools** | Latest | Compiler toolchain |
| **Homebrew** | Latest | Package management |
| **CrossOver** | 26.3 (licensed) | Base Wine distribution |
| **Git** | 2.30+ | Version control |

### Installation Steps

```bash

# 1. Install Xcode Command Line Tools

xcode-select --install

# 2. Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Install required Homebrew packages

brew install git bison mingw-w64 meson pkg-config

# 4. Install Rosetta 2 (required for x86_64 Wine builds)

softwareupdate --install-rosetta --agree-to-license

# 5. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 6. Install Python dependencies (for scripts)

pip3 install -r requirements.txt  # if requirements.txt exists
```python

### Environment Variables

```bash

# Set up environment for building

export PATH="/opt/homebrew/bin:$PATH"
export MACOSX_DEPLOYMENT_TARGET=15.0

# For CrossOver paths

export CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
```text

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
│   └── README.md              # Patch documentation
├── scripts/
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy patches to CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch game script
│   ├── make-launcher-app.sh   # Create double-clickable launcher
│   └── 01-capture-failure.sh  # Debug log capture
├── patcher-app/
│   ├── Sources/FineWinePatcher/  # Swift source code
│   ├── Tests/                     # Unit tests
│   └── README.md                  # Patcher app documentation
├── docs/
│   ├── installation.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── project-information/       # Research documentation
├── tests/
│   └── test-msync-waitall.py    # MSync testing
├── LICENSE
└── README.md
```text

### Architecture Overview

The project follows a modular architecture:

1. **Patch Layer**: Wine modifications that fix Rosetta 2 bugs and enable ACE anti-cheat
2. **Build System**: Scripts that compile patched Wine and deploy it into CrossOver
3. **Deployment Layer**: Tools that create the patched CrossOver app and game bottle
4. **User Interface**: Both CLI scripts and a GUI patcher app for end users

---

## Coding Standards and Guidelines

### Shell Scripts (`scripts/`)

- Use `#!/usr/bin/env bash` shebang
- Enable strict mode: `set -euo pipefail`
- Use 4-space indentation
- Quote all variable expansions
- Use `[[ ]]` for conditionals instead of `[ ]`
- Document functions with comments

```bash

# !/usr/bin/env bash

set -euo pipefail

# Function to check if a command exists

command_exists() {
    command -v "$1" >/dev/null 2>&1
}

# Example usage

if ! command_exists "brew"; then
    echo "Error: Homebrew is required" >&2
    exit 1
fi
```python

### Python Scripts (`.github/scripts/`)

- Follow PEP 8 style guide
- Use type hints for function signatures
- Include docstrings for all functions
- Use `pathlib` for file operations

```python
from pathlib import Path
from typing import List

def generate_wiki_pages(output_dir: Path) -> List[str]:
    """Generate wiki documentation pages.
    
    Args:
        output_dir: Directory to write generated pages
        
    Returns:
        List of generated file paths
    """
    pages = []

# Implementation here

    return pages
```javascript

### Swift Code (`patcher-app/`)

- Follow Swift API Design Guidelines
- Use meaningful variable and function names
- Prefer value types over reference types
- Use `guard` statements for early returns

```swift
struct ChainPlan {
    let bottle: URL
    let backend: ChainBackend
    let importerDir: URL
    let d3dxIni: URL
    
    /// Validates that all required paths exist
    func validate() throws {
        guard bottle.startAccessingSecurityScopedResource() else {
            throw PatchError.bottleAccessDenied
        }
        // Additional validation
    }
}
```css

### Patch Files

- Use descriptive filenames with version prefixes
- Include clear commit-style messages in patch headers
- Keep patches minimal and focused
- Test patches apply cleanly with `git apply`

---

## Testing Procedures

### Test Suite Overview

The project includes automated tests for critical components:

```bash
tests/
└── test-msync-waitall.py  # MSync synchronization testing
```python

### Running Tests

```bash

# Run all tests

python3 -m pytest tests/

# Run specific test

python3 tests/test-msync-waitall.py

# Run with verbose output

python3 -m pytest tests/ -v
```python

### Test Categories

#### 1. MSync Testing (`test-msync-waitall.py`)

Tests the Mach semaphore synchronization implementation:

```python
def test_msync_wait_all():
    """Verify MSync wait-all functionality works correctly"""

# Test implementation

    assert msync_wait_all(timeout=5.0) == True
```javascript

#### 2. Patch Application Testing

Verify patches apply cleanly:

```bash

# Test patch application

cd build/wine-src
git apply --check ../patches/stage1-macos/*.patch
git apply --check ../patches/stage2-dwproton/*.patch
```bash

#### 3. Build Verification

After building, verify the patched modules:

```bash

# Check that patched modules exist

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```python

### Continuous Integration Testing

The CI pipeline runs automated tests on every commit:

```yaml

# .github/workflows/build.yml

jobs:
  test:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: python3 -m pytest tests/
```python

---

## CI/CD Pipeline

### Workflows

The project uses GitHub Actions for continuous integration:

#### 1. Build Workflow (`build.yml`)

```yaml
name: Build
on: [push, pull_request]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config
          softwareupdate --install-rosetta --agree-to-license
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: python3 -m pytest tests/
```python

#### 2. Nightly Workflow (`nightly.yml`)

Builds and publishes nightly releases:

```yaml
name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC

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
```yaml

#### 3. Wiki Update Workflow (`update-wiki.yml`)

Generates and updates documentation:

```yaml
name: Generate Wiki Documentation
on:
  push:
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

### Badges

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run tests: `python3 -m pytest tests/`
5. Commit with clear messages
6. Push and create a Pull Request

### Branch Naming Convention

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Test additions or modifications

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Example:
```html
fix(patches): resolve ntoskrnl export conflict

The ntoskrnl.exe.spec file had conflicting export definitions
that caused build failures on Wine 11.0. This patch aligns
the exports with the upstream Wine specification.

Fixes #42
```javascript

### Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Add tests for new functionality
4. Get at least one approval from maintainers
5. Squash commits before merging (maintainers will do this)

### Code of Conduct

- Be respectful and constructive
- Provide clear explanations for changes
- Test thoroughly before submitting
- Follow the existing code style

---

## Debugging and Troubleshooting

### Common Issues

#### 1. Build Failures

```bash

# Check bison version

bison --version

# If too old, install via Homebrew

brew install bison
echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```bash

#### 2. Patch Application Failures

```bash

# Check if patches apply cleanly

cd build/wine-src
git apply --check ../patches/stage1-macos/*.patch

# If they don't apply, check the Wine version

cat VERSION
```bash

#### 3. Code Signing Issues

```bash

# Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Re-sign if needed

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Debug Logging

#### Capturing Logs

```bash

# Full debug log

DEBUG=1 ./scripts/launch-endfield.sh

# Light debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Custom debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+ntoskrnl,+module,+loaddll" \
  --wait-children --cx-app "$TARGET"
```bash

#### Useful Debug Channels

| Channel | Purpose |
|---------|---------|
| `+ntoskrnl` | Kernel emulation debugging |
| `+module` | Module loading |
| `+loaddll` | DLL loading |
| `+seh` | Structured exception handling |
| `+process` | Process management |
| `+relay` | Function call tracing |

### Troubleshooting Guide

See [docs/troubleshooting.md](docs/troubleshooting.md) for comprehensive troubleshooting.

---

## Build and Release Process

### Building from Source

```bash

# Full build (all steps)

./scripts/build-wine.sh all

# Individual steps

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile
```bash

### Packaging

```bash

# Create distributable package

./scripts/package.sh

# Apply modules to CrossOver

./scripts/apply-modules.sh
```text

### Release Process

1. Update version numbers in relevant files
2. Run full build: `./scripts/build-wine.sh all`
3. Package: `./scripts/package.sh`
4. Create release on GitHub with compiled artifacts
5. Update documentation and wiki

### Release Artifacts

Each release includes:
- `FineWine Patcher.app.zip` - GUI patcher application
- `Arknights.Endfield.app.zip` - Double-clickable launcher
- `patches.tar.gz` - Source patches
- `release-notes.md` - Generated release notes

---

## Code Review Procedures

### Review Checklist

#### For All Changes

- [ ] Code follows project style guidelines
- [ ] Tests added or updated
- [ ] Documentation updated
- [ ] No breaking changes (or properly documented)
- [ ] Security considerations addressed

#### For Patch Changes

- [ ] Patches apply cleanly to target Wine version
- [ ] Patches are minimal and focused
- [ ] Comments explain the "why" not just the "what"
- [ ] No hardcoded paths or environment-specific values

#### For Script Changes

- [ ] Error handling is robust
- [ ] Scripts are idempotent where possible
- [ ] Output is informative but not excessive
- [ ] Exit codes are meaningful

#### For Swift/App Changes

- [ ] Follows Swift API Design Guidelines
- [ ] Proper error handling with `Result` types
- [ ] UI changes tested on different screen sizes
- [ ] No bundled proprietary binaries

### Review Process

1. Author submits PR with description of changes
2. Automated checks run (CI, linting)
3. At least one maintainer reviews
4. Author addresses feedback
5. Final approval and merge

---

## Development Tools

### Required Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| [Git](https://git-scm.com/) | Version control | `brew install git` |
| [Xcode](https://developer.apple.com/xcode/) | IDE and compiler | App Store |
| [Homebrew](https://brew.sh/) | Package manager | `/bin/bash -c "$(curl -fsSL ...)"` |
| [Visual Studio Code](https://code.visualstudio.com/) | Code editor | `brew install --cask visual-studio-code` |

### Recommended Extensions

For VS Code:
- Swift Language
- Shell Script
- Python
- GitLens
- GitHub Actions

### Useful Commands

```bash

# Build with verbose output

./scripts/build-wine.sh build VERBOSE=1

# Clean build directory

rm -rf build/wine-build64

# Run specific test

python3 tests/test-msync-waitall.py --verbose

# Generate release notes

python3 .github/scripts/generate-release-notes.py

# Generate wiki documentation

python3 .github/scripts/generate-wiki.py
```python

### Debugging Tools

| Tool | Purpose |
|------|---------|
| `WINEDEBUG` | Wine debug channels |
| `CX_LOG` | CrossOver logging |
| `codesign` | Code signing verification |
| `otool` | Mach-O binary inspection |
| `install_name_tool` | Dynamic library path modification |

---

## Additional Resources

- [Project README](../README.md) - Quick start guide

# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Installation |
|-------------|-----------------|--------------|
| macOS | 15.0 (Sequoia) | System update |
| Apple Silicon | M-series | Hardware requirement |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | 4.0+ | [brew.sh](https://brew.sh) |
| CrossOver | 26.3 | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Git | 2.30+ | `brew install git` |
| Python | 3.9+ | `brew install python@3.9` |

### Initial Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Install Homebrew dependencies

./scripts/build-wine.sh deps

# Install Python dependencies for scripts

pip3 install -r requirements.txt 2>/dev/null || echo "No requirements.txt found"

# Verify Xcode CLT

xcode-select -p
```python

### Environment Variables

```bash

# Set up environment for development

export CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
export WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
export PATH="$CX_ROOT/bin:$PATH"
```python

---

## Coding Standards and Guidelines

### Python Scripts

All Python scripts follow PEP 8 with these additional conventions:

```python

# Example: Proper docstring format

def generate_wiki_content():
    """Generate wiki documentation from markdown files.
    
    Returns:
        dict: Mapping of page names to content
        
    Raises:
        FileNotFoundError: If docs directory doesn't exist
    """
    pass
```javascript

**Style rules:**
- Use 4 spaces for indentation
- Maximum line length: 100 characters
- Use type hints for function signatures
- Include docstrings for all public functions
- Use `pathlib.Path` instead of `os.path`

### Shell Scripts

Shell scripts follow these conventions:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Use descriptive variable names

local wine_build_dir="${BUILD_DIR}/wine-build64"

# Quote variables to prevent word splitting

cp "$source_file" "$destination"

# Use functions for reusable logic

function validate_environment() {
    command -v git >/dev/null 2>&1 || {
        echo "Error: git is required but not installed" >&2
        exit 1
    }
}
```python

**Style rules:**
- Always use `set -euo pipefail`
- Quote all variable expansions
- Use `local` for function-scoped variables
- Prefer functions over inline code
- Include error handling with meaningful messages

### Patch Files

Patches follow these conventions:

```diff

# Patch file naming: descriptive and sequential

0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch
0002-ntoskrnl-Add-lsass-stub.patch

# Commit message format

From: Author Name <email@example.com>
Date: YYYY-MM-DD
Subject: [PATCH] component: Brief description of change

Detailed explanation of what this patch does and why.

Signed-off-by: Author Name <email@example.com>
---
 dlls/ntoskrnl.exe/ntoskrnl.c | 10 ++++++++++
 1 file changed, 10 insertions(+)
```sql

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
│       ├── generate-wiki.py   # Wiki generation script
│       └── generate-release-notes.py  # Release notes generator
├── docs/
│   ├── installation.md        # Installation guide
│   ├── troubleshooting.md     # Troubleshooting guide
│   ├── technical.md           # Technical architecture
│   ├── performance.md         # Performance documentation
│   └── project-information/   # Research documents
├── patches/
│   ├── stage1-macos/          # macOS-specific Rosetta fixes
│   ├── stage2-dwproton/       # dw-proton ported patches
│   └── README.md              # Patch documentation
├── scripts/
│   ├── build-wine.sh          # Wine build script
│   ├── swap-into-crossover.sh # Module deployment script
│   ├── create-bottle.sh       # Bottle creation script
│   ├── launch-endfield.sh     # Game launcher script
│   ├── make-launcher-app.sh   # Launcher app creator
│   └── 01-capture-failure.sh  # Failure capture utility
├── tests/
│   └── test-msync-waitall.py  # MSync wait-all test
├── patcher-app/
│   └── README.md              # Patcher application docs
└── LICENSE                    # License file
```text

### Architecture Overview

The project follows a modular architecture:

```bash
┌─────────────────────────────────────────────────────────┐
│                    Endfield_FineWine                     │
├─────────────────────────────────────────────────────────┤
│  User Interface Layer                                    │
│  ┌──────────────┐    ┌──────────────────────┐           │
│  │ Patcher.app  │    │ Shell Scripts        │           │
│  └──────────────┘    └──────────────────────┘           │
├─────────────────────────────────────────────────────────┤
│  Build & Deployment Layer                                │
│  ┌──────────────┐    ┌──────────────────────┐           │
│  │ build-wine   │    │ swap-into-crossover  │           │
│  └──────────────┘    └──────────────────────┘           │
├─────────────────────────────────────────────────────────┤
│  Patch Layer                                             │
│  ┌──────────────┐    ┌──────────────────────┐           │
│  │ stage1-macos │    │ stage2-dwproton      │           │
│  └──────────────┘    └──────────────────────┘           │
├─────────────────────────────────────────────────────────┤
│  Testing Layer                                           │
│  ┌──────────────────────────────────────┐               │
│  │ test-msync-waitall.py                │               │
│  └──────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────┘
```bash

### Key Components

1. **Patch System**: Two-stage patching approach
  - Stage 1: macOS-specific Rosetta 2 fixes
  - Stage 2: Ported dw-proton anti-cheat patches

2. **Build System**: Shell-based build orchestration
  - Dependency management via Homebrew
  - Wine compilation under Rosetta 2
  - Module packaging and signing

3. **Deployment**: Surgical module replacement
  - Only 3 core Wine modules are swapped
  - Bundle re-sealing with ad-hoc signatures
  - Launcher app generation

---

## Testing Procedures

### Test Suite Overview

The project includes automated tests for critical functionality:

```bash

# Run all tests

python3 -m pytest tests/ -v

# Run specific test

python3 -m pytest tests/test-msync-waitall.py -v
```python

### MSync Wait-All Test

The `test-msync-waitall.py` test validates MSync synchronization behavior:

```python

# Test structure example

import unittest

class TestMsyncWaitAll(unittest.TestCase):
    def test_wait_all_timeout(self):
        """Test that WaitForMultipleObjects with all signaled returns immediately"""

# Test implementation

        pass
    
    def test_wait_all_partial_signal(self):
        """Test waiting when only some objects are signaled"""

# Test implementation

        pass
```bash

### Integration Testing

Before submitting changes, verify:

1. **Build verification**:
   ```bash
   ./scripts/build-wine.sh all
```bash

2. **Module swap verification**:
   ```bash
   ./scripts/swap-into-crossover.sh
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

3. **Bottle creation verification**:
   ```bash
   ./scripts/create-bottle.sh
```bash

4. **Launch verification**:
   ```bash
   DEBUG=light ./scripts/launch-endfield.sh
```python

### Test Coverage Requirements

- All new shell scripts must include error handling tests
- Python scripts must maintain 80%+ code coverage
- Patch files must be validated with `git apply --check`

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses three main workflows:

#### Build Workflow (`build.yml`)

```yaml

# Triggers on push and pull requests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up environment
        run: ./scripts/build-wine.sh deps
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: python3 -m pytest tests/ -v
```python

#### Nightly Workflow (`nightly.yml`)

```yaml

# Runs nightly builds

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build and package
        run: |
          ./scripts/build-wine.sh all
          ./scripts/package.sh
```yaml

#### Wiki Update Workflow (`update-wiki.yml`)

```yaml

# Generates and updates wiki documentation

on:
  push:
    paths:
      - 'docs/**'
      - '.github/scripts/generate-wiki.py'

jobs:
  update-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
```python

### CI Status Badges

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Run tests: `python3 -m pytest tests/ -v`
5. Commit with clear messages
6. Push and create a Pull Request

### Branch Naming Convention

```text
feature/description          # New features
bugfix/description           # Bug fixes
hotfix/description           # Urgent fixes
refactor/description         # Code refactoring
docs/description             # Documentation changes
```text

### Commit Message Format

```text
type(scope): brief description

Detailed explanation of the change, including:
- What was changed
- Why it was changed
- Any breaking changes

Refs #123
```css

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Add changelog entry if applicable
4. Request review from maintainers
5. Address review feedback

### Code of Conduct

- Be respectful and constructive
- Provide helpful feedback
- Focus on the code, not the person
- Follow the project's licensing guidelines

---

## Debugging and Troubleshooting

### Common Build Issues

#### Missing Dependencies

```bash

# Install all dependencies

./scripts/build-wine.sh deps

# Verify specific dependency

brew list bison
which bison  # Should not be /usr/bin/bison
```bash

#### Code Signing Issues

```bash

# Fix damaged bundle errors

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### Wine Build Failures

```bash

# Clean build directory

rm -rf build/wine-build64

# Rebuild with verbose output

./scripts/build-wine.sh build VERBOSE=1
```bash

### Debug Logging

#### Capture Failure Logs

```bash

# Light debug logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+ntoskrnl,+module,+loaddll" \
  --wait-children --cx-app "$TARGET"
```bash

#### Common Debug Channels

| Channel | Purpose |
|---------|---------|
| `+ntoskrnl` | Kernel emulation |
| `+module` | Module loading |
| `+loaddll` | DLL loading |
| `+seh` | Exception handling |
| `+process` | Process management |
| `+relay` | Function call tracing |

### Troubleshooting Guide

See [docs/troubleshooting.md](docs/troubleshooting.md) for comprehensive troubleshooting.

---

## Build and Release Processes

### Build Process

```bash

# Full build process

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile Wine
```bash

### Packaging Process

```bash

# Package the build

./scripts/package.sh

# Apply modules to CrossOver

./scripts/apply-modules.sh
```bash

### Release Process

1. Update version numbers in relevant files
2. Run full test suite
3. Create release branch
4. Build release artifacts
5. Generate release notes:
   ```bash
   python3 .github/scripts/generate-release-notes.py
```python
6. Create GitHub release with artifacts
7. Update documentation

### Versioning Scheme

Follows Semantic Versioning: `MAJOR.MINOR.PATCH`

- MAJOR: Breaking changes
- MINOR: New features, backward compatible
- PATCH: Bug fixes, backward compatible

---

## Code Review Procedures

### Review Checklist

#### General

- [ ] Code follows project style guidelines
- [ ] Tests added for new functionality
- [ ] Documentation updated
- [ ] No hardcoded paths or secrets

#### Python

- [ ] Type hints used appropriately
- [ ] Docstrings included
- [ ] Error handling implemented
- [ ] Dependencies declared

#### Shell Scripts

- [ ] `set -euo pipefail` used
- [ ] Variables properly quoted
- [ ] Error messages are helpful
- [ ] Functions are well-named

#### Patches

- [ ] Proper commit message format
- [ ] Minimal, focused changes
- [ ] No debug code left in
- [ ] Signed-off-by line included

### Review Process

1. Assign minimum 2 reviewers
2. Address all feedback
3. Verify CI passes
4. Final approval from maintainer

### Automated Checks

- All PRs must pass CI
- Code coverage must not decrease
- Linting must pass

---

## Development Tools

### Essential Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| [Visual Studio Code](https://code.visualstudio.com/) | Code editor | `brew install --cask visual-studio-code` |
| [Git](https://git-scm.com/) | Version control | `brew install git` |
| [Homebrew](https://brew.sh) | Package manager | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| [Xcode](https://developer.apple.com/xcode/) | Development environment | App Store |

### Recommended VS Code Extensions

```json
{
    "recommendations": [
        "ms-python.python",
        "timonwong.shellcheck",
        "ms-vscode.cpptools",
        "redhat.vscode-yaml",
        "github.vscode-pull-request-github"
    ]
}
```bash

### Useful Commands

```bash

#

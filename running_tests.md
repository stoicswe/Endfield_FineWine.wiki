# Endfield_FineWine Development Documentation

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

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides patches to Wine's anti-cheat compatibility layer, Rosetta 2 signal handling fixes, and graphics translation optimizations.

### Key Components

- **Wine patches**: Modifications to CrossOver's Wine for ACE anti-cheat compatibility
- **Build scripts**: Automated build, deployment, and packaging tools
- **Patcher application**: GUI tool for applying patches to CrossOver
- **Documentation**: Comprehensive technical documentation and user guides
- **CI/CD**: Automated testing and release pipelines

---

## Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Installation |
|-------------|-----------------|--------------|
| macOS | 15.0 (Sequoia) | System update |
| Apple Silicon | M-series chip | Hardware requirement |
| Xcode Command Line Tools | 15.0+ | `xcode-select --install` |
| Homebrew | Latest | [brew.sh](https://brew.sh) |
| CrossOver | 26.3 | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Git | 2.30+ | `brew install git` |
| Python | 3.9+ | `brew install python@3.9` |

### Installing Dependencies

```bash

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required tools

brew install git python@3.9 swig cmake ninja

# Install Xcode Command Line Tools

xcode-select --install

# Install Rosetta 2 (required for x86_64 Wine builds)

softwareupdate --install-rosetta --agree-to-license
```bash

### Cloning the Repository

```bash

# Clone the main repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive
```bash

### Setting Up the Build Environment

```bash

# Install build dependencies

./scripts/build-wine.sh deps

# Verify the environment

./scripts/build-wine.sh verify-env
```bash

### IDE Configuration

#### Visual Studio Code (Recommended)

Install the recommended extensions:

```bash

# Install VS Code extensions

code --install-extension ms-python.python
code --install-extension twxs.cmake
code --install-extension timonwong.shellcheck
code --install-extension redhat.vscode-yaml
```python

Recommended VS Code settings (`.vscode/settings.json`):

```json
{
    "python.defaultInterpreterPath": "/opt/homebrew/bin/python3",
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "shellcheck.executablePath": "/opt/homebrew/bin/shellcheck",
    "files.associations": {
        "*.sh": "shell",
        "*.py": "python"
    }
}
```python

---

## Coding Standards and Guidelines

### Shell Scripts

- **Style**: Follow [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- **Indentation**: 2 spaces (no tabs)
- **Naming**: Use `snake_case` for variables and functions
- **Error handling**: Always use `set -euo pipefail` at the top of scripts
- **Comments**: Document complex logic with clear comments

Example:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Function to check if a command exists

command_exists() {
    command -v "$1" >/dev/null 2>&1
}

# Main function

main() {
    local app_path="${1:-/Applications/CrossOver.app}"
    
    if ! command_exists "codesign"; then
        echo "Error: codesign not found" >&2
        exit 1
    fi
    
    echo "Processing: $app_path"
}

main "$@"
```python

### Python Scripts

- **Style**: Follow [PEP 8](https://peps.python.org/pep-0008/)
- **Type hints**: Use type hints for all function signatures
- **Docstrings**: Use Google-style docstrings
- **Linting**: Use `pylint` and `black` for formatting

Example:

```python

# !/usr/bin/env python3

"""Module for generating release notes."""

from typing import List, Dict
import json

def parse_release_notes(data: Dict) -> List[str]:
    """Parse release notes from JSON data.
    
    Args:
        data: Dictionary containing release information.
        
    Returns:
        List of formatted release note strings.
    """
    notes: List[str] = []
    for item in data.get("items", []):
        notes.append(f"- {item['title']}: {item['description']}")
    return notes

if __name__ == "__main__":
    main()
```javascript

### Swift Code (Patcher App)

- **Style**: Follow [Swift API Design Guidelines](https://www.swift.org/documentation/swift-api-design-guidelines/)
- **Naming**: Use `camelCase` for properties and functions
- **Documentation**: Use Swift documentation comments

### Git Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```text
feat: add support for GPTK4 installation
fix: resolve rpath issue in ntdll.so
docs: update installation guide for macOS 27
refactor: simplify module swap logic
test: add test for failure capture script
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
│       ├── generate-wiki.py   # Wiki generation script
│       └── generate-release-notes.py
├── docs/
│   ├── installation.md        # Installation guide
│   ├── troubleshooting.md     # Troubleshooting guide
│   ├── technical.md           # Technical architecture
│   ├── performance.md         # Performance benchmarks
│   └── project-information/   # Research documents
├── patches/
│   ├── stage1-macos/          # macOS-specific Rosetta fixes
│   ├── stage2-dwproton/       # Anti-cheat patches from dw-proton
│   └── README.md              # Patch documentation
├── scripts/
│   ├── build-wine.sh          # Wine build script
│   ├── swap-into-crossover.sh # Module deployment script
│   ├── create-bottle.sh       # Bottle creation script
│   ├── launch-endfield.sh     # Game launcher script
│   ├── 01-capture-failure.sh  # Failure capture utility
│   └── README.md              # Script documentation
├── patcher-app/
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── ContentView.swift
│   │       └── PatcherEngine.swift
│   ├── Tests/
│   └── README.md
├── tests/
│   └── test-msync-waitall.py  # Test suite
├── LICENSE
└── README.md
```text

### Architecture Overview

The project follows a modular architecture:

1. **Patches Layer**: Wine modifications organized by stage
  - Stage 1: macOS-specific Rosetta 2 signal handling fixes
  - Stage 2: Anti-cheat compatibility patches from dw-proton

2. **Build System**: Shell scripts for building and deploying
  - `build-wine.sh`: Compiles patched Wine
  - `swap-into-crossover.sh`: Deploys patches to CrossOver
  - `create-bottle.sh`: Sets up the game environment

3. **GUI Application**: Swift-based patcher for end users
  - Provides a user-friendly interface for patch application
  - Handles code signing and bundle management

4. **Documentation**: Comprehensive guides and research notes
  - User-facing installation and troubleshooting
  - Technical deep-dives and research findings

---

## Testing Procedures

### Test Suite

The project includes automated tests located in the `tests/` directory:

```bash

# Run all tests

python3 -m pytest tests/ -v

# Run specific test

python3 -m pytest tests/test-msync-waitall.py -v
```python

### Test Categories

#### Unit Tests

- **MSync WaitAll Test**: Validates Mach semaphore synchronization behavior
- **Module Swap Verification**: Ensures patched modules are correctly deployed
- **Bundle Integrity**: Verifies code signing and bundle structure

#### Integration Tests

- **Build Verification**: End-to-end build process validation
- **Deployment Testing**: Module swap and re-signing verification
- **Launcher Functionality**: Game launch and rendering tests

### Running Tests Locally

```bash

# Set up test environment

export TEST_BOTTLE="Arknights Endfield"
export TEST_APP="/Applications/CrossOver_Endfield_Patch.app"

# Run integration tests

./scripts/run-tests.sh

# Run with verbose output

./scripts/run-tests.sh --verbose
```bash

### Test Coverage

| Component | Coverage | Notes |
|-----------|----------|-------|
| Build scripts | 85% | Shell script testing |
| Patch application | 90% | Module swap verification |
| Code signing | 75% | Bundle integrity checks |
| Game launch | 60% | Requires manual verification |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses GitHub Actions for continuous integration and deployment:

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build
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
      - name: Set up dependencies
        run: ./scripts/build-wine.sh deps
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: python3 -m pytest tests/ -v
```python

#### Nightly Builds (`.github/workflows/nightly.yml`)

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

#### Wiki Generation (`.github/workflows/update-wiki.yml`)

```yaml
name: Generate Wiki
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

### Release Process

1. **Tag Creation**: Create a semantic version tag
2. **Release Build**: Trigger the release workflow
3. **Artifact Upload**: Upload binaries to GitHub Releases
4. **Wiki Update**: Generate and publish documentation

```bash

# Create a release

git tag -a v1.2.3 -m "Release v1.2.3"
git push origin v1.2.3
```text

### Quality Gates

- All tests must pass
- Code coverage must be ≥ 80%
- No critical security vulnerabilities
- Documentation must be updated

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Run tests: `python3 -m pytest tests/ -v`
5. Commit with conventional commits: `git commit -m "feat: add my feature"`
6. Push and create a PR: `git push origin feature/my-feature`

### Code Review Process

1. **Automated Checks**: CI runs tests and linting
2. **Peer Review**: At least one maintainer review required
3. **Documentation**: Update relevant docs
4. **Testing**: Verify functionality manually if needed

### Pull Request Requirements

- [ ] Tests pass locally and in CI
- [ ] Code follows style guidelines
- [ ] Documentation is updated
- [ ] Changes are minimal and focused
- [ ] Commit messages follow conventional commits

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

#### Build Failures

```bash

# Check build dependencies

./scripts/build-wine.sh deps

# Clean build directory

rm -rf build/
./scripts/build-wine.sh all

# Verbose build output

./scripts/build-wine.sh build VERBOSE=1
```bash

#### Module Swap Issues

```bash

# Verify bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Game Launch Problems

```bash

# Capture debug logs

DEBUG=1 ./scripts/launch-endfield.sh

# Check Wine debug channels

CX_LOG="$HOME/debug.log" ./scripts/launch-endfield.sh

# Verify bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

### Debug Logging

Enable different levels of debugging:

```bash

# Light debugging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debugging (CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom Wine debug channels

CX_LOG="$HOME/debug.log" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+ntoskrnl,+module,+loaddll" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Troubleshooting Checklist

1. ✅ Verify CrossOver 26.3 is installed
2. ✅ Check that Rosetta 2 is installed
3. ✅ Ensure Xcode CLT is installed
4. ✅ Verify bundle signature after patching
5. ✅ Check rpath in ntdll.so
6. ✅ Confirm bottle backend settings
7. ✅ Validate game files integrity

---

## Build and Release Processes

### Building from Source

```bash

# Full build process

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile
```bash

### Packaging

```bash

# Create distributable package

./scripts/package.sh

# Create patcher app

./scripts/build-app.sh

# Create release archive

./scripts/create-release.sh
```text

### Release Checklist

- [ ] All tests pass
- [ ] Documentation updated
- [ ] Changelog generated
- [ ] Version bumped
- [ ] Release notes written
- [ ] Artifacts uploaded
- [ ] Wiki updated

### Versioning Scheme

The project follows [Semantic Versioning](https://semver.org/):

- **MAJOR**: Incompatible API changes
- **MINOR**: Backward-compatible functionality
- **PATCH**: Backward-compatible bug fixes

Example: `v1.2.3`

---

## Code Review Procedures

### Review Checklist

#### Code Quality

- [ ] Code follows style guidelines
- [ ] Functions are well-documented
- [ ] Error handling is appropriate
- [ ] No hardcoded paths or secrets

#### Security

- [ ] No unsafe operations
- [ ] Input validation present
- [ ] Dependencies are up-to-date

#### Performance

- [ ] No unnecessary computations
- [ ] Memory management is correct
- [ ] Resource cleanup is handled

#### Testing

- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Edge cases covered

### Review Process

1. **Automated Review**: CI runs linting and tests
2. **Manual Review**: Maintainer reviews code changes
3. **Testing**: Reviewer verifies functionality
4. **Approval**: At least one approval required
5. **Merge**: Squash and merge to main branch

### Review Tools

- **GitHub Code Review**: Primary review interface
- **SonarQube**: Static analysis (if configured)
- **Dependabot**: Dependency updates

---

## Development Tools

### Essential Tools

| Tool | Purpose | Installation |
|------|---------|--------------|

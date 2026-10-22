# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Architecture](#architecture)
5. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Build and Release Process](#build-and-release-process)
9. [Code Review Procedures](#code-review-procedures)
10. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine is a project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project combines:

- **Rosetta 2 bug fixes** for VMProtect/TenProtect anti-tamper protection
- **ACE anti-cheat compatibility patches** ported from the Linux dw-proton project
- **Graphics translation** via D3DMetal/DXMT/MoltenVK
- **Build and deployment automation** scripts and a GUI patcher

The project consists of:
- Wine patches (LGPL-2.1)
- Python scripts for build/deployment
- Swift-based GUI patcher application
- GitHub Actions CI/CD workflows
- Comprehensive documentation

---

## Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Installation |
|-------------|-----------------|--------------|
| macOS | 15.0 (Sequoia) | System update |
| Apple Silicon | M-series chip | Hardware requirement |
| Xcode Command Line Tools | 15.0 | `xcode-select --install` |
| Homebrew | 4.0+ | [brew.sh](https://brew.sh) |
| CrossOver | 26.3 | [CodeWeavers](https://www.codeweavers.com/crossover) |
| Git | 2.30+ | `brew install git` |
| Python | 3.10+ | `brew install python@3.10` |

### Python Dependencies

```bash

# Install Python dependencies

pip3 install -r requirements.txt

# Or install individually

pip3 install pyobjc-framework-Cocoa pyobjc-framework-Security
```python

### Swift Development

```bash

# Install Swift toolchain (if not already present)

xcode-select --install

# Verify Swift installation

swift --version
```bash

### Wine Build Dependencies

```bash

# Install Homebrew dependencies

brew install bison flex mingw-w64 pkg-config meson ninja

# Ensure bison is first on PATH (macOS ships bison 2.3)

echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```bash

### Environment Variables

```bash

# Set up environment for Wine builds

export MACOSX_DEPLOYMENT_TARGET=10.14
export CC=clang
export CXX=clang++
```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive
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
│       ├── post-bluesky-thread.py
│       ├── update-issue-version-dropdowns.py
│       ├── generate-wiki.py
│       ├── generate-release-notes.py
│       ├── validate-issue-version.py
│       └── announce-discord-release.py
├── patches/
│   ├── stage1-macos/          # Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/       # Anti-cheat patches from dw-proton
│   └── README.md              # Patch licensing and descriptions
├── scripts/
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy patches into CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch game script
│   ├── package.sh             # Package build artifacts
│   ├── apply-modules.sh       # Apply modules to CrossOver
│   ├── build-moltenvk.sh      # Build patched MoltenVK
│   └── README.md              # Script documentation
├── patcher-app/
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   └── ...
│   ├── Tests/FineWinePatcherTests/
│   │   └── ModChainTests.swift
│   ├── Package.swift
│   └── README.md
├── tests/
│   └── test-msync-waitall.py  # MSync wait-all test
├── docs/
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── project-information/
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
│   │   ├── 14-ace-core-regression.md
│   │   ├── 15-launcher-qtwebengine-crash.md
│   │   ├── 14-performance-on-16gb-macs.md
│   │   ├── graphics-performance.md
│   │   ├── mod-injection/
│   │   │   ├── README.md
│   │   │   ├── 01-xxmi-efmi-mod-loading.md
│   │   │   ├── 02-wine-dll-loading-and-mod-dlls.md
│   │   ├── mod-injection/
│   │   │   ├── 03-crossover-backend-landscape.md
│   │   │   ├── 04-dwproton-and-related-patches.md
│   │   │   ├── 05-known-issues-and-references.md
│   │   │   ├── 06-experiment-plan.md
│   │   │   ├── 07-load-ordering-and-chaining.md
│   │   │   └── 08-patcher-integration-plan.md
│   │   └── references.md
├── LICENSE
└── README.md
```text

---

## Architecture

### System Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```javascript

### Key Components

1. **Rosetta 2 Signal Handling Fixes** (`signal_x86_64.c`)
  - Multi-byte NOP (`0F 1F`) skip fix
  - Privileged instruction (`mov cr3`) classification fix

2. **Anti-Cheat Compatibility Layer**
  - `ntoskrnl.exe` backports (17 kernel functions)
  - `KiUser*Dispatcher` int3 spoof
  - QPC timing loop for `NtDelayExecution`

3. **Graphics Translation Pipeline**
  - DXMT (DirectX 11 → Metal)
  - D3DMetal (DirectX 11/12 → Metal)
  - MoltenVK (Vulkan → Metal)

4. **Deployment Tools**
  - Shell scripts for build/deploy
  - Swift GUI patcher application
  - GitHub Actions CI/CD

---

## Coding Standards and Guidelines

### Python Scripts

#### Style Guide

- Follow [PEP 8](https://peps.python.org/pep-0008/)
- Use type hints for function signatures
- Maximum line length: 100 characters
- Use `black` for formatting

```bash

# Format Python code

pip3 install black
black scripts/
```python

#### Error Handling

```python
import logging
import sys

def main():
    try:

# Main logic here

        pass
    except Exception as e:
        logging.error(f"Operation failed: {e}")
        sys.exit(1)
```python

#### Logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)
```python

### Shell Scripts

#### Style Guide

- Use `set -euo pipefail` for strict error handling
- Quote all variable expansions
- Use `[[ ]]` for conditionals
- Document functions with comments

```bash

# !/usr/bin/env bash

set -euo pipefail

# Function to build Wine

build_wine() {
    local build_dir="${1:-build}"
    echo "Building Wine in ${build_dir}"

# Build logic here

}
```bash

### Swift Code

#### Style Guide

- Follow [Swift API Design Guidelines](https://swift.org/documentation/swift-api-design-guidelines/)
- Use `let` for constants, `var` for variables
- Prefer value types over reference types
- Use optionals appropriately

```swift
import Foundation

struct ChainPlan {
    let bottle: URL
    let backend: ChainBackend
    let importerDir: URL
    let d3dxIni: URL
    let mode: Mode
    let targetPathInBottle: String
    let sourceFile: URL
}
```javascript

### Patch Files

#### Style Guide

- Use descriptive commit messages
- Include context in patch descriptions
- Follow Wine's coding conventions for C code
- Group related changes logically

---

## Testing Procedures

### Test Suite Structure

```javascript
tests/
├── test-msync-waitall.py    # MSync wait-all functionality test
└── ...                      # Additional tests as needed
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

#### 1. Unit Tests

- Test individual script functions
- Verify patch application
- Check configuration parsing

#### 2. Integration Tests

- Test full build pipeline
- Verify CrossOver deployment
- Check bottle creation

#### 3. Functional Tests

- Game launch verification
- Graphics backend testing
- Performance benchmarking

### CI Testing

The CI pipeline runs tests automatically on every push and pull request:

```yaml

# .github/workflows/build.yml

name: Build
on: [push, pull_request]
jobs:
  test:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: python3 -m pytest tests/
```python

### Manual Testing Checklist

Before submitting changes:

- [ ] Build completes successfully
- [ ] Patches apply cleanly
- [ ] CrossOver app deploys correctly
- [ ] Bottle creation works
- [ ] Game launches and reaches login screen
- [ ] Graphics render correctly
- [ ] All existing tests pass

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.10'
      - name: Install dependencies
        run: pip3 install -r requirements.txt
      - name: Run tests
        run: python3 -m pytest tests/
      - name: Build Wine
        run: ./scripts/build-wine.sh all
```python

#### Nightly Workflow (`.github/workflows/nightly.yml`)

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
```yaml

#### Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

```yaml
name: Generate Wiki Documentation
on:
  push:
    branches: [main]
jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
```python

### CI/CD Badges

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

### Release Process

1. **Tag Creation**: Create a new git tag for the release
2. **CI Build**: The nightly workflow builds and packages the release
3. **Release Notes**: Generated automatically by `generate-release-notes.py`
4. **Distribution**: Release published to GitHub Releases
5. **Announcement**: Discord announcement via `announce-discord-release.py`

---

## Build and Release Process

### Building from Source

#### Full Build

```bash

# Clone and build everything

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh
```bash

#### Step-by-Step Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch Wine source

./scripts/build-wine.sh fetch

# 3. Apply patches

./scripts/build-wine.sh apply

# 4. Configure build

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```bash

### Packaging

```bash

# Package the build

./scripts/package.sh

# Apply modules to CrossOver

./scripts/apply-modules.sh
```text

### Release Checklist

Before creating a release:

1. [ ] All tests pass
2. [ ] Documentation is up to date
3. [ ] Changelog is updated
4. [ ] Version numbers are consistent
5. [ ] Release notes are generated
6. [ ] Binary artifacts are built and tested

### Versioning Scheme

The project follows semantic versioning: `MAJOR.MINOR.PATCH`

- **MAJOR**: Breaking changes to the patching approach
- **MINOR**: New features or significant improvements
- **PATCH**: Bug fixes and minor updates

---

## Code Review Procedures

### Pull Request Requirements

1. **Description**: Clear description of changes and rationale
2. **Tests**: All existing tests pass; new tests added for new functionality
3. **Documentation**: Documentation updated if needed
4. **Code Quality**: Follows coding standards
5. **Security**: No security vulnerabilities introduced

### Review Checklist

#### General

- [ ] Code follows project style guidelines
- [ ] Changes are well-documented
- [ ] No hardcoded secrets or credentials
- [ ] Error handling is appropriate

#### Python Scripts

- [ ] Type hints used where appropriate
- [ ] Functions have docstrings
- [ ] No unused imports
- [ ] Logging is consistent

#### Shell Scripts

- [ ] `set -euo pipefail` is used
- [ ] Variables are properly quoted
- [ ] Error messages are clear
- [ ] Exit codes are appropriate

#### Swift Code

- [ ] Follows Swift API Design Guidelines
- [ ] Optionals are handled properly
- [ ] No force unwrapping
- [ ] Memory management is correct

#### Patches

- [ ] Patches apply cleanly
- [ ] No unnecessary changes
- [

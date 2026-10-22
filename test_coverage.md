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
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
12. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project combines:

- **Rosetta 2 bug fixes** in Wine's signal handling
- **Anti-cheat patches** ported from the Linux dw-proton project
- **Graphics translation** via D3DMetal, DXMT, or MoltenVK
- **Automation scripts** for building, deploying, and managing the patched environment

The project consists of:
- Wine patches (`patches/`)
- Build and deployment scripts (`scripts/`)
- A GUI patcher application (`patcher-app/`)
- Comprehensive documentation (`docs/`)
- CI/CD workflows (`.github/workflows/`)

---

## Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Installation |
|-------------|-----------------|--------------|
| macOS | 15 (Sequoia) or newer | System update |
| Apple Silicon | M-series chip | Hardware requirement |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | Latest | [brew.sh](https://brew.sh) |
| CrossOver | 26.3 | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Git | 2.30+ | `brew install git` |
| Python | 3.9+ | `brew install python@3.9` |

### Installing Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required tools

brew install git python@3.9 make autoconf automake libtool pkg-config

# Install optional tools for development

brew install swiftlint swift-format
```python

### Cloning the Repository

```bash

# Clone the main repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Set up git hooks for pre-commit checks

cp scripts/git-hooks/pre-commit .git/hooks/
chmod +x .git/hooks/pre-commit
```bash

### Setting Up the Build Environment

```bash

# Install Wine build dependencies

./scripts/build-wine.sh deps

# Verify the environment

./scripts/build-wine.sh check-env
```text

### CrossOver Setup

1. Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Ensure CrossOver is installed at `/Applications/CrossOver.app`
3. Install Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`

---

## Project Structure

```text
Endfield_FineWine/
├── patches/                    # Wine patches (LGPL-2.1)
│   ├── stage1-macos/          # Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/       # Anti-cheat patches from dw-proton
│   ├── moltenvk/              # Patched MoltenVK for Vulkan
│   └── README.md              # Patch inventory and licensing
├── scripts/                   # Build and deployment scripts
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy patches into CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch game with proper flags
│   ├── package.sh             # Package modules for distribution
│   ├── apply-modules.sh       # Apply modules to CrossOver
│   ├── build-moltenvk.sh      # Build patched MoltenVK
│   ├── 01-capture-failure.sh  # Capture debug logs
│   └── README.md              # Script documentation
├── patcher-app/               # GUI patcher application (Swift)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   └── ...
│   ├── Tests/FineWinePatcherTests/
│   ├── Package.swift
│   └── README.md
├── docs/                      # Technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── project-information/
│   └── mod-injection/
├── .github/
│   ├── workflows/
│   │   ├── build.yml          # CI build workflow
│   │   ├── nightly.yml        # Nightly builds
│   │   ├── update-wiki.yml    # Wiki generation
│   │   └── release.yml        # Release workflow
│   └── scripts/
│       ├── post-bluesky-thread.py
│       ├── update-issue-version-dropdowns.py
│       ├── generate-wiki.py
│       ├── generate-release-notes.py
│       ├── validate-issue-version.py
│       └── announce-discord-release.py
├── tests/
│   └── test-msync-waitall.py  # MSync wait-all test
├── LICENSE
└── README.md
```bash

### Key Directories

- **`patches/`**: Contains all Wine patches organized by stage. These are modifications to Wine (LGPL-2.1).
- **`scripts/`**: Shell scripts for building, deploying, and managing the patched environment.
- **`patcher-app/`**: Swift Package Manager project for the GUI patcher application.
- **`docs/`**: Comprehensive technical documentation including research notes and user guides.
- **`.github/`**: CI/CD workflows and helper scripts.

---

## Architecture

### System Architecture

```mermaid
flowchart TD
    subgraph "Apple Silicon Mac"
        A[Endfield.exe<br/>Unity IL2CPP] --> B[VMProtect/TenProtect<br/>tpshell]
        B --> C[Rosetta 2<br/>x86_64 → arm64]
        C --> D[Patched Wine<br/>x86_64 under Rosetta]
        D --> E[ACE Anti-Cheat<br/>Kernel Driver Emulation]
        D --> F[Graphics Translation]
        F --> G[D3DMetal/DXMT/MoltenVK<br/>DirectX → Metal]
        G --> H[Apple Silicon GPU<br/>Metal API]
    end

    subgraph "Patched Components"
        D -.-> I[ntdll.so<br/>Rosetta fixes]
        D -.-> J[kernel32.dll<br/>int3 dispatcher spoof]
        D -.-> K[ntoskrnl.exe<br/>17 kernel backports]
    end
```javascript

### Patch Layers

1. **Stage 1 (macOS-specific)**: Fixes Rosetta 2 signal handling bugs
  - Multi-byte NOP (`0F 1F`) fault handling
  - Privileged instruction (`mov cr3`) exception classification

2. **Stage 2 (dw-proton port)**: Anti-cheat compatibility
  - `ntoskrnl.exe` kernel function backports
  - `KiUser*Dispatcher` int3 spoof
  - QPC-based timing for `NtDelayExecution`

3. **Graphics Layer**: Translation from DirectX to Metal
  - D3DMetal (DirectX 11/12 → Metal)
  - DXMT (DirectX 11 → Metal)
  - MoltenVK (Vulkan → Metal)

### Module Swap Architecture

Instead of replacing the entire CrossOver application, only three core Wine modules are swapped:

| Module | Path | Purpose |
|--------|------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |

---

## Coding Standards and Guidelines

### Shell Scripts

- Use `#!/usr/bin/env bash` as the shebang
- Enable strict mode: `set -euo pipefail`
- Use 4-space indentation
- Quote all variable expansions
- Use `[[ ]]` for conditionals instead of `[ ]`
- Document functions with comments

```bash

# !/usr/bin/env bash

set -euo pipefail

# Description: Build the patched Wine

# Usage: ./scripts/build-wine.sh [deps|fetch|apply|configure|build|all]

build_wine() {
    local step="${1:-all}"
    
    case "$step" in
        deps)
            install_dependencies
            ;;
        fetch)
            fetch_wine_source
            ;;

# ... other cases

    esac
}
```json

### Swift Code (Patcher App)

- Follow Swift API Design Guidelines
- Use SwiftLint for code style enforcement
- Use `swift-format` for consistent formatting
- Document public APIs with DocC comments

```swift
/// Manages the patch chain for EFMI mod injection.
///
/// This class handles the configuration of `proxy_d3d11` in EFMI's `d3dx.ini`
/// to ensure proper module loading order.
struct ChainBackend {
    /// The graphics backend type.
    enum BackendType: String {
        case d3dmetal
        case dxmt
        case dxvk
        case none
    }
    
    /// The target DLL path for the chain.
    let targetPath: String
}
```python

### Python Scripts

- Follow PEP 8 style guide
- Use type hints for function signatures
- Include docstrings for all functions
- Use `argparse` for command-line interfaces

```python

# !/usr/bin/env python3

"""Post Bluesky thread handler for release announcements."""

import argparse
from typing import Optional

def post_thread(thread_id: str, message: str) -> Optional[str]:
    """Post a thread to Bluesky.
    
    Args:
        thread_id: The ID of the thread to post to.
        message: The message content to post.
        
    Returns:
        The URL of the posted thread, or None if failed.
    """

# Implementation here

    pass
```text

### Patch Files

- Use clear, descriptive commit messages
- Include the original author when porting patches
- Follow the `git format-patch` format
- Include context lines for easy review

---

## Testing Procedures

### Test Suite

The project includes automated tests located in `tests/`:

```bash

# Run all tests

python3 tests/test-msync-waitall.py

# Run with verbose output

python3 tests/test-msync-waitall.py --verbose
```python

### Test Categories

1. **MSync Wait-All Test** (`tests/test-msync-waitall.py`)
  - Tests the MSync synchronization mechanism
  - Verifies proper wait-all behavior under load

2. **Patch Application Tests**
  - Verify patches apply cleanly to Wine source
  - Check for conflicts with CrossOver modifications

3. **Module Swap Tests**
  - Verify patched modules load correctly
  - Test code signing and bundle integrity

4. **Integration Tests**
  - End-to-end testing of the patcher workflow
  - Bottle creation and game launch verification

### Running Tests Locally

```bash

# Install test dependencies

pip3 install pytest

# Run the MSync test

python3 tests/test-msync-waitall.py

# Run patch application tests

./scripts/build-wine.sh apply --dry-run
```python

### CI Test Matrix

The CI pipeline runs tests across multiple configurations:

| Configuration | macOS Version | CrossOver Version | Architecture |
|---------------|---------------|-------------------|--------------|
| Primary | macOS 27.0 | CrossOver 26.3 | x86_64/Rosetta |
| Secondary | macOS 26.5 | CrossOver 26.3 | x86_64/Rosetta |
| Compatibility | macOS 26.5 | CrossOver 26.2 | x86_64/Rosetta |

---

## CI/CD Pipeline

### Workflow Files

Located in `.github/workflows/`:

1. **`build.yml`** - Main build and test workflow
2. **`nightly.yml`** - Nightly builds with latest patches
3. **`update-wiki.yml`** - Auto-generates wiki documentation
4. **`release.yml`** - Release packaging and distribution

### Build Workflow (`build.yml`)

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
    strategy:
      matrix:
        macos-version: [14, 15, 26, 27]
        crossover-version: [26.2, 26.3]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up environment
        run: |
          ./scripts/build-wine.sh deps
          
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
          
      - name: Run tests
        run: |
          python3 tests/test-msync-waitall.py
          
      - name: Verify patches
        run: |
          ./scripts/build-wine.sh apply --check
```python

### Nightly Workflow (`nightly.yml`)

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
      
      - name: Build with latest patches
        run: |
          ./scripts/build-wine.sh all
          
      - name: Package artifacts
        run: |
          ./scripts/package.sh
          
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: nightly-build
          path: build/
```yaml

### Release Workflow (`release.yml`)

```yaml
name: Release
on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build release
        run: |
          ./scripts/build-wine.sh all
          ./scripts/package.sh
          
      - name: Generate release notes
        run: |
          python3 .github/scripts/generate-release-notes.py
          
      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          files: |
            build/*.tar.gz
            build/*.dmg
```text

### GitHub Scripts

Helper scripts in `.github/scripts/`:

- **`generate-release-notes.py`**: Generates changelog from commits
- **`generate-wiki.py`**: Auto-generates wiki documentation
- **`post-bluesky-thread.py`**: Posts release announcements to Bluesky
- **`announce-discord-release.py`**: Announces releases on Discord
- **`update-issue-version-dropdowns.py`**: Updates version dropdowns in issues
- **`validate-issue-version.py`**: Validates issue version tags

---

## Build and Release Process

### Building from Source

```bash

# 1. Clone and enter the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Install dependencies

./scripts/build-wine.sh deps

# 3. Build the patched Wine

./scripts/build-wine.sh all

# 4. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 5. Create the game bottle

./scripts/create-bottle.sh
```bash

### Building the Patcher App

```bash

# Build the GUI patcher

cd patcher-app
swift build -c release

# Run tests

swift test
```bash

### Release Process

1. **Update version numbers** in `patcher-app/Package.swift` and relevant scripts
2. **Run the full build**:
   ```bash
   ./scripts/build-wine.sh all
   cd patcher-app && swift build -c release
```bash
3. **Package artifacts**:
   ```bash
   ./scripts/package.sh
```bash
4. **Create a git tag**:
   ```bash
   git tag -a v1.2.3 -m "Release v1.2.3"
   git push origin v1.2.3
```bash
5. **CI will automatically**:
  - Build and test the release
  - Generate release notes
  - Create a GitHub Release with artifacts
  - Post announcements to Bluesky and Discord

### Versioning Scheme

The project follows [Semantic Versioning](https://semver.org/):

- **MAJOR**: Incompatible API changes
- **MINOR**: New functionality in a backward-compatible manner
- **PATCH**: Backward-compatible bug fixes

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Run tests: `python3 tests/test-msync-waitall.py`
5. Commit with clear messages
6. Push to your fork
7.

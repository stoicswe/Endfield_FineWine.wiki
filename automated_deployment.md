# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure and Architecture](#2-project-structure-and-architecture)
3. [Coding Standards and Guidelines](#3-coding-standards-and-guidelines)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci-cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools and Resources](#10-development-tools-and-resources)

---

## 1. Development Environment Setup

### Hardware Requirements

- **Apple Silicon Mac** (M-series chip required; Intel not supported)
- **Actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini); MacBook Air is NOT recommended due to lack of active cooling
- Minimum 16 GB Unified Memory (24 GB+ recommended for optimal performance)

### Software Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 and 26.5 |
| **Rosetta 2** | Required | Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | Must match the Wine ABI version; download from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Required | Install via: `xcode-select --install` |
| **Homebrew** | Required | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For the build tree |
| **Build Time** | ~10-150 minutes | Varies by hardware (10 min on 10-core M4, 1.5-2.5 h on CI runner) |

### Initial Setup

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode CLI tools

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config
```bash

### Verification

```bash

# Verify Rosetta 2 is installed

sysctl -n sysctl.proc_translated

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```text

---

## 2. Project Structure and Architecture

### Repository Structure

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   ├── troubleshooting.md
│   └── ... (other documentation)
├── patches/
│   ├── README.md
│   ├── stage1-macos/
│   └── stage2-dwproton/
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ... (other utility scripts)
├── tests/
│   └── test-msync-waitall.py
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```text

### Technical Architecture Overview

The solution combines several key components to enable Arknights: Endfield to run on Apple Silicon:

#### Core Components

1. **Rosetta 2 Signal Handling Fixes** (in `dlls/ntdll/unix/signal_x86_64.c`):
  - Fix for multi-byte `0F 1F` NOP exception loops
  - Fix for privileged `mov cr3` opcode classification

2. **Anti-Cheat Port** (from dw-proton/Linux):
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - High-resolution QPC timing loops in `ntdll.so`

3. **Surgical Module Swap**:
  - Only 3 Wine modules are swapped into CrossOver:
    - `ntdll.so` (Rosetta fixes + QPC timing)
    - `kernel32.dll` (int3 spoof)
    - `ntoskrnl.exe` (kernel backports)
  - All other libraries remain stock CodeWeavers binaries

4. **Graphics Translation Pipeline**:
  - **Recommended**: DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`
  - **Alternative**: D3DMetal with GPTK4 for DX12 → Metal 4 path
  - DXMT provides thinner translation layer (~8-12 GB RAM vs ~16 GB for D3DMetal)

#### Module Swap Architecture

```mermaid
graph TD
    A[Endfield.exe] --> B[VMProtect/TenProtect]
    B --> C[ROSSETA FIX 1: NOP Skip]
    C --> D[ACE Anti-Cheat]
    D --> E[ROSSETA FIX 2: Privileged Instruction]
    E --> F[KiUser*Dispatcher Spoof]
    F --> G[ntoskrnl.exe Backports]
    G --> H[NtDelayExecution QPC Timing]
    A --> I[Unity Engine Renderer]
    I --> J[DirectX 11 (-force-d3d11)]
    J --> K[DXMT (D3D11 → Metal)]
    K --> L[Apple Silicon GPU]
```yaml

### Key Implementation Details

- **LC_RPATH Correction**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` dependency resolution
- **Code Signing**: Ad-hoc signature preserves entitlements while allowing modified binaries to run
- **Bottle Configuration**: Creates Windows 11 64-bit bottle with D3DMetal + DLSS + MSync enabled
- **Launcher Alias**: `Arknights Endfield.app` bypasses Chromium renderer crash in CrossOver GUI Start button

---

## 3. Coding Standards and Guidelines

### Python Standards

Based on the scripts in `.github/scripts/` and `tests/`:
- Follow [PEP 8](https://pep8.org/) for style guidelines
- Use 4 spaces per indentation level
- Limit lines to 79 characters
- Use descriptive variable and function names
- Include docstrings for all public functions
- Use type hints where beneficial
- Handle exceptions explicitly rather than using bare `except:`

Example from `.github/scripts/generate-wiki.py`:
```python

# !/usr/bin/env python3

"""
Generate wiki documentation from markdown files.
"""

import os
import sys
import subprocess
from pathlib import Path

def main() -> int:
    """Main entry point for wiki generation."""

# Implementation details...

    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

### Shell Script Standards

For scripts in `scripts/`:
- Use `#!/usr/bin/env bash` shebang
- Set `set -euo pipefail` for robust error handling
- Use descriptive variable names
- Comment complex logic
- Validate inputs early
- Return meaningful exit codes
- Use `[[ ]]` for conditionals instead of `[ ]`
- Quote variables to prevent word splitting

Example from `scripts/build-wine.sh`:
```bash

# !/usr/bin/env bash

set -euo pipefail

# Build the patched Wine for Endfield_FineWine

# Usage: ./scripts/build-wine.sh [all|deps|fetch|apply|configure|build]

main() {
    local action="${1:-all}"
    
    case "$action" in
        deps)
            install_dependencies
            ;;
        fetch)
            fetch_wine_source
            ;;

# ... other cases

    esac
}

main "$@"
```python

### Documentation Standards

- Use Markdown (.md) format
- Follow consistent heading hierarchy (H1 → H2 → H3)
- Include code blocks with syntax highlighting
- Use admonitions (`> [!NOTE]`, `> [!WARNING]`, etc.) for important information
- Link to related documents using relative paths
- Keep documentation updated with code changes

### Commit Message Guidelines

- Use imperative mood ("Add feature" not "Added feature")
- Keep subject line under 50 characters
- Blank line between subject and body
- Wrap body at 72 characters
- Reference issues/PRs when applicable
- Use conventional prefixes when appropriate (fix:, feat:, docs:, etc.)

---

## 4. Testing Procedures

### Test Suite Overview

The project includes tests to verify functionality:
- `tests/test-msync-waitall.py`: Tests MSync wait-all functionality
- Additional tests may exist in the test suite

### Running Tests

```bash

# Run all tests

python -m pytest tests/

# Run specific test file

python -m pytest tests/test-msync-waitall.py

# Run with verbose output

python -m pytest tests/ -v
```python

### Test Environment Requirements

- Apple Silicon Mac with Rosetta 2
- CrossOver 26.3 installed
- Build environment set up as per [Development Environment Setup](#1-development-environment-setup)
- Sufficient disk space (~5 GB)

### Test Coverage Expectations

- Unit tests for core utility functions
- Integration tests for build/deploy scripts
- Regression tests for known issues
- Tests should cover both success and failure paths

### Writing New Tests

1. Place new test files in the `tests/` directory
2. Follow existing test patterns and conventions
3. Use descriptive test names that clearly indicate what is being tested
4. Include both positive and negative test cases
5. Mock external dependencies when appropriate
6. Ensure tests are deterministic and don't rely on external state

---

## 5. CI/CD Pipeline

### GitHub Actions Workflows

The project uses three main workflows defined in `.github/workflows/`:

#### 1. Build Workflow (build.yml)

- **Trigger**: On push to main branch, pull requests, and manual dispatch
- **Purpose**: Build the patched Wine and create release artifacts
- **Jobs**:
  - `build`: Compiles Wine from source with patches
  - `swap`: Deploys patched Wine into CrossOver
  - `package`: Creates the final release artifacts
  - `upload`: Uploads artifacts to GitHub Releases

#### 2. Nightly Workflow (nightly.yml)

- **Trigger**: On schedule (daily) and manual dispatch
- **Purpose**: Create nightly builds for testing latest changes
- **Similar to build workflow** but tagged as nightly releases

#### 3. Wiki Generation Workflow (update-wiki.yml)

- **Trigger**: On push to main branch and manual dispatch
- **Purpose**: Generate and update project documentation/wiki
- **Jobs**:
  - `generate-wiki`: Runs `.github/scripts/generate-wiki.py`
  - `commit-wiki`: Commits generated documentation back to repository

### Workflow Configuration

All workflows run on `macos-latest` runners (Apple Silicon) and include:
- Checkout of repository
- Setup of build dependencies (Homebrew packages)
- Execution of build scripts
- Artifact upload/download between jobs
- Proper permissions and security settings

### Manual Workflow Triggers

Workflows can be triggered manually via:
1. GitHub UI: Actions → [Workflow Name] → Run workflow
2. GitHub CLI: `gh workflow run [workflow-name].yml`
3. API calls to GitHub Actions endpoint

### Monitoring and Debugging

- View workflow runs in GitHub UI under Actions tab
- Check logs for each job and step
- Use `actions/download-artifact` to retrieve build outputs
- Re-run failed jobs with debugging enabled if needed

---

## 6. Contribution Guidelines

### How to Contribute

1. Fork the repository on GitHub
2. Clone your fork locally
3. Create a new branch for your feature/fix
4. Make your changes
5. Ensure tests pass
6. Commit your changes following [commit message guidelines](#commit-message-guidelines)
7. Push to your fork
8. Open a Pull Request against the main branch

### Pull Request Process

1. **Title**: Clear, descriptive title following conventional commits
2. **Description**:
  - Summary of changes
  - Related issue numbers (if applicable)
  - Testing performed
  - Any breaking changes or migration notes
3. **Review Process**:
  - At least one maintainer must approve
  - Address all review comments
  - Keep branch up-to-date with main branch
  - Squash commits if requested
4. **Merging**:
  - Maintainer merges after approval
  - Delete branch after merge (optional but recommended)

### Issue Reporting

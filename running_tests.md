# Endfield_FineWine — Developer Documentation

> **Arknights: Endfield on Apple Silicon macOS via custom-patched CrossOver Wine**

---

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

### Hardware Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Memory** | 16 GB minimum; 24 GB+ recommended |

### Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

# Install if not present:

/bin/bash -c "$(curl -fsSL https://brew.sh)"

# Build dependencies

brew install bison mingw-w64 meson pkg-config
brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install git make flex
```bash

### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive

# Set up the build environment

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="$(brew --prefix)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### IDE and Editor Configuration

- **VS Code** with extensions:
  - Shell Script (for `.sh` files)
  - Swift (for `patcher-app/` sources)
  - Markdown All Tools (for documentation)
  - GitLens — Git supercharged
- **Xcode** for the Swift patcher app development
- **Terminal** (or iTerm2) with Rosetta 2 confirmed active

### Environment Verification

```bash

# Verify toolchain

which bison && bison --version
which clang && clang --version
which meson && meson --version
which pkg-config && pkg-config --version

# Verify Rosetta 2 (should report translated)

sysctl proc_translated

# Verify architecture

uname -m  # Should be arm64 (host), but build targets x86_64
```text

---

## Coding Standards and Guidelines

### General Principles

1. **All patches must apply cleanly** to CrossOver 26.3's Wine 11.0 source tree
2. **Minimal, surgical changes** — only modify what is strictly necessary
3. **Preserve upstream code style** in modified files
4. **Every patch must include a descriptive header comment** explaining the purpose
5. **No hardcoded paths** — use environment variables and configuration files
6. **Scripts must be idempotent** where possible

### Shell Script Standards (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- coding: utf-8 -*-

#

# Description: What this script does

# Usage: ./script-name.sh [options]

# Set the script to exit on error and trace commands

set -euo pipefail

# Use strict mode

IFS=$'\t\n'

# Script directory (for sourcing other scripts)

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

# Color output for readability

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

log_info()  { echo -e "${GREEN}[INFO]${NC}  $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC}  $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*"; }
log_debug() { [ "${DEBUG:-0}" = "1" ] && echo -e "[DEBUG] $*" || true; }

# Usage function

usage() {
    cat <<EOF
Usage: $(basename "$0") [OPTIONS]

Options:
  --help          Show this help message
  --verbose       Enable verbose output
  --dry-run       Show what would be done without executing

Environment Variables:
  DEBUG=1         Enable debug logging
  SKIP_GPTK=1     Skip GPTK4 installation step
EOF
}
```python

**Requirements:**
- Always use `set -euo pipefail`
- Quote all variable expansions
- Use `$(command)` for command substitution (not backticks)
- Validate inputs before use
- Clean up temporary files on exit (trap)

### Patches Standards (`patches/`)

- Each patch file must have a clear, descriptive filename
- Patches must be in unified diff format (`git diff` style)
- Include context lines (minimum 3 lines)
- Patches must apply with `git apply` on a clean tree
- Group related patches in subdirectories with README.md

### Swift Standards (`patcher-app/`)

Follow Apple's Swift API Design Guidelines:
- Use clear, descriptive names (not abbreviations where possible)
- Prefer `let` over `var` when values don't change
- Use guard statements for early exits
- Document public APIs with Swift Documentation Comments
- Use `OSLog` for structured logging

```swift
import Foundation
import OSLog

/// Applies the FineWine patch set to a CrossOver application bundle.
final class PatcherEngine {
    private let logger = Logger(subsystem: "com.stoicswe.EndfieldFineWine", category: "patcher")
    
    /// The source CrossOver application to patch.
    let sourceApp: URL
    
    /// The destination for the patched application.
    let destination: URL
    
    /// Initializes a new patcher engine.
    /// - Parameters:
    ///   - sourceApp: The original CrossOver.app location
    ///   - destination: Where to create the patched copy
    init(sourceApp: URL, destination: URL) {
        self.sourceApp = sourceApp
        self.destination = destination
    }
}
```text

### Documentation Standards

- Use [CommonMark](https://commonmark.org/) Markdown syntax
- Tag confidence levels inline: `[confidence: high/medium/low]`
- Mark macOS-specific unknowns: `⚠️ macOS unknown`
- Use fenced code blocks with language tags
- Include code examples for all scripts
- Keep user-facing docs separate from engineering docs

---

## Project Structure and Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes automation
│   └── workflows/
│       ├── build.yml                 # Wine build CI
│       ├── nightly.yml               # Nightly build pipeline
│       ├── update-wiki.yml           # Auto-update project wiki
│       └── test.yml                  # Test suite runner
├── docs/                             # User-facing documentation
│   ├── installation.md
│   ├── performance.md
│   ├── troubleshooting.md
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
│       └── 15-launcher-qtwebengine-crash.md
├── mod-injection/                    # Mod loading research
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                          # Wine patch files (LGPL)
│   ├── README.md
│   ├── stage1-macos/                 # Rosetta 2 fixes
│   └── stage2-dwproton/              # dw-proton anti-cheat ports
│       └── ace-core/                 # ACE-CORE driver fixes
├── patcher-app/                      # FineWine Patcher.app (Swift)
│   ├── README.md
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ContentView.swift
│   │       └── ModChain.swift
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── scripts/                          # Build, deploy, and utility scripts
│   ├── README.md
│   ├── build-wine.sh                 # Build patched Wine
│   ├── swap-into-crossover.sh        # Deploy into CrossOver
│   ├── create-bottle.sh              # Create game bottle
│   ├── launch-endfield.sh            # Launch the game
│   ├── make-launcher-app.sh          # Create launcher alias
│   ├── package.sh                    # Package release artifacts
│   ├── apply-modules.sh              # Apply patched modules
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── 01-capture-failure.sh         # Capture failure logs
│   └── ...
├── tests/                            # Python test suite
│   └── test-msync-waitall.py
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```python

### Architecture Overview

```mermaid
flowchart TD
    subgraph Build["Build Pipeline"]
        A[Fetch CrossOver Source] --> B[Apply Patches]
        B --> C[Configure 64-bit-only]
        C --> D[Build Wine Modules]
    end

    subgraph Deploy["Deployment"]
        D --> E[Swap 3 Modules]
        E --> F[Re-seal Bundle]
        F --> G[Create Bottle]
        G --> H[Install Game]
    end

    subgraph Runtime["Runtime Architecture"]
        H --> I["Endfield.exe (Unity IL2CPP)"]
        I --> J["VMProtect/TenProtect Armor"]
        J --> K["Rosetta Fix 1: NOP Skip"]
        J --> L["ACE Anti-Cheat"]
        L --> M["Rosetta Fix 2: PRIV_INSTRUCTION"]
        L --> N["ntoskrnl.exe Backports"]
        L --> O["KiUser*Dispatcher Spoof"]
        I --> P["Unity Renderer"]
        P --> Q["DXMT / D3DMetal"]
        Q --> R["Apple Silicon GPU (Metal)"]
    end
```html

### Module Swap Architecture

The project surgically replaces only **three core modules** in a copy of CrossOver:

| Module | Location | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

---

## Testing Procedures

### Test Types

#### 1. Unit Tests (Python)

Located in `tests/`:

```bash

# Run the test suite

python -m pytest tests/ -v

# Run specific test file

python -m pytest tests/test-msync-waitall.py -v

# Run with coverage

python -m pytest tests/ --cov=. --cov-report=term-missing
```python

**Test file:** `tests/test-msync-waitall.py`
- Tests MSync wait-all behavior
- Validates that all Wine server wait operations complete correctly
- Critical for ensuring game process synchronization

#### 2. Patcher App Tests (Swift)

```bash

# Run Swift tests

cd patcher-app
swift test

# Run with verbose output

swift test --verbose

# Run specific test target

swift test --filter FineWinePatcherTests.ModChainTests
```text

**Test coverage:** `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift`
- Apply/re-apply idempotence
- Byte-identical revert verification
- CRLF preservation
- Backend parsing validation

#### 3. Build Verification Tests

```bash

# Verify patches apply cleanly

./scripts/build-wine.sh apply

# Verify build completes

./scripts/build-wine.sh build

# Verify module swap

./scripts/swap-into-crossover.sh

# Verify bottle creation

./scripts/create-bottle.sh
```text

#### 4. Integration Tests

Manual verification steps after each build:

1. **Patch application:** All patches apply without conflicts
2. **Build completion:** Wine modules compile successfully
3. **Module swap:** CrossOver bundle verifies with `codesign --verify`
4. **Bottle creation:** Game bottle initializes correctly
5. **Game launch:** Game reaches login screen
6. **Graphics rendering:** Game renders through D3DMetal/DXMT
7. **Anti-cheat pass:** ACE initializes without errors

### Test Environment

```bash

# Set up test environment

export TEST_BOTTLE="Test_Arknights_Endfield"
export TEST_APP="/Applications/CrossOver_Endfield_Patch.app"
export WINEDEBUG="+ntoskrnl,+module,+loaddll,+seh"
```text

### Known Test Cases

| Test ID | Description | Expected Result |
|---|---|---|
| T-001 | Patch series applies cleanly | `git apply` succeeds for all patches |
| T-002 | Wine build completes | `make` returns exit code 0 |
| T-003 | Module swap succeeds | `codesign --verify` passes |
| T-004 | Game reaches login screen | No ACE errors in log |
| T-005 | DX11 rendering works | Game renders through D3DMetal |
| T-006 | MSync waitall | No deadlock in Wine server |
| T-007 | ModChain apply/revert | `d3dx.ini` byte-identical after revert |

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build Pipeline (`.github/workflows/build.yml`)

```yaml
name: Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config
          brew install freetype gnutls molten

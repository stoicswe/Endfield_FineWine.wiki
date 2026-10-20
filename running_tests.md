# Endfield_FineWine — Developer Documentation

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

| Requirement | Version / Detail | Notes |
|---|---|---|
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 and 26.5 |
| **Hardware** | Apple Silicon (M-series) | Intel Macs not supported |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 | Licensed copy from CodeWeavers |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **Git** | Latest | |
| **Disk Space** | ~5 GB | For the build tree |
| **Build Time** | ~10 min (M4 10-core) | 1.5–2.5 h on slower hardware |

### Toolchain Installation

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# 5. Verify toolchain

which bison

# Must NOT be /usr/bin/bison (system bison is v2.3; need >= 3.0)

clang --version
xcode-select -p
```bash

### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Configure git

git config user.name "Your Name"
git config user.email "your.email@example.com"

# Install pre-commit hooks (if configured)

./scripts/install-hooks.sh
```bash

### IDE and Editor Configuration

**Recommended:**
- **VS Code** with extensions:
  - GitLens
  - ShellCheck
  - SwiftLint (for `patcher-app/`)
- **Xcode** for Swift development (`patcher-app/`)
- **Terminal** ( iTerm2 or VS Code integrated terminal)

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/bin:$PATH"
export HOMEBREW_PREFIX="/opt/homebrew"

# For CrossOver development

export CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
```text

---

## Coding Standards and Guidelines

### General Principles

1. **Portability**: Code must run on Apple Silicon (arm64) via Rosetta 2 translation
2. **Minimal changes**: Only modify what's necessary; preserve upstream behavior
3. **Backward compatibility**: Changes must not break existing functionality
4. **Documentation**: Every non-obvious change must include a comment explaining the why

### C / C++ Standards (Wine Patches)

```c
// Use C99 / C11 standards as defined by upstream Wine
// Follow Wine's coding style:
// - 4-space indentation
// - Snake_case for functions
// - UPPER_CASE for constants and macros
// - Pointer type followed by variable name: `type_t *var`

// Example patch structure

# ifdef __x86_64__

// Architecture-specific code goes here
static BOOL needs_int3_hack(void)
{
    // Always explain WHY a workaround exists
    /* workaround for tpshell dispatcher probe */
    ...
}

# endif

```python

### Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail

# Use functions for logical blocks

# Validate inputs early

# Provide clear error messages

# Use descriptive variable names

# Example function

deploy_patched_app() {
    local source_app="$1"
    local dest_app="$2"
    
    if [[ ! -d "$source_app" ]]; then
        echo "Error: Source app not found: $source_app" >&2
        return 1
    fi
    
# ... deployment logic ...

}
```json

### Swift Standards (patcher-app/)

```swift
// Follow Swift API Design Guidelines
// Use descriptive names
// Prefer value types
// Mark internal APIs with fileprivate when appropriate

// Example
final class PatcherEngine {
    // MARK: - Properties
    
    private let sourceApp: URL
    private let destinationApp: URL
    
    // MARK: - Initialization
    
    init(source: URL, destination: URL) {
        self.sourceApp = source
        self.destinationApp = destination
    }
    
    // MARK: - Public Methods
    
    func patch() throws {
        // Implementation
    }
}
```python

### Python Standards

```python

# !/usr/bin/env python3

"""
Module docstring explaining purpose and usage.
"""
from __future__ import annotations

import argparse
import sys
from pathlib import Path

def main() -> int:
    """Main entry point."""
    parser = argparse.ArgumentParser(description="...")
    args = parser.parse_args()
    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

### Naming Conventions

| Context | Convention | Example |
|---|---|---|
| Files | `kebab-case` | `build-wine.sh`, `swap-into-crossover.sh` |
| Directories | `kebab-case` | `stage1-macos`, `stage2-dwproton` |
| Patches | `NNNN-description.patch` | `0001-nop-skip.patch` |
| Functions | `snake_case` (C/Python), `camelCase` (Swift) | `handle_cet_nop`, `applyModChain` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_BUILD_RETRIES` |
| Variables | `lowercase` (C), `lowerCamelCase` (Swift) | `build_dir`, `patchedApp` |

### Patch Submission Guidelines

1. Each patch should address a single logical change
2. Patches must apply cleanly to the base Wine source
3. Include a descriptive commit message
4. Reference upstream issue/PR if applicable
5. Mark macOS-specific changes clearly

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/                    # CI/CD workflows and scripts
│   ├── scripts/                # CI helper scripts
│   │   ├── generate-wiki.py
│   │   ├── generate-release-notes.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   └── announce-discord-release.py
│   └── workflows/              # GitHub Actions workflows
├── docs/                       # Documentation
│   ├── project-information/    # Engineering deep dives
│   ├── mod-injection/           # Modding research
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── technical.md
├── patches/                    # Wine patches
│   ├── stage1-macos/           # Rosetta 2 fixes
│   ├── stage2-dwproton/        # dw-proton anti-cheat ports
│   │   └── ace-core/           # ACE-CORE driver support
│   └── README.md
├── scripts/                    # Build, deploy, and utility scripts
│   ├── build-wine.sh           # Main build orchestrator
│   ├── swap-into-crossover.sh  # Deploy into CrossOver
│   ├── create-bottle.sh        # Create game bottle
│   ├── launch-endfield.sh      # Game launcher
│   ├── make-launcher-app.sh    # Create double-clickable alias
│   ├── build-moltenvk.sh       # Build patched MoltenVK
│   ├── package.sh              # Package artifacts
│   ├── apply-modules.sh        # Apply patched modules
│   └── README.md
├── patcher-app/                # FineWine Patcher GUI (Swift)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   ├── Tests/
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   └── README.md
├── tests/                      # Test files
│   └── test-msync-waitall.py
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```python

### Architecture Overview

```mermaid
flowchart TD
    subgraph Build Pipeline
        A[Clone Repo] --> B[build-wine.sh]
        B --> C[Fetch Wine Source]
        C --> D[Apply Patches]
        D --> E[Configure & Build]
        E --> F[Minimal 64-bit Wine]
    end

    subgraph Deployment
        F --> G[swap-into-crossover.sh]
        G --> H[Copy CrossOver.app]
        H --> I[Swap 3 Modules]
        I --> J[Re-seal Bundle]
        J --> K[CrossOver_Endfield_Patch.app]
    end

    subgraph Runtime
        K --> L[Create Bottle]
        L --> M[Install Gryphline Launcher]
        M --> N[Launch Endfield.exe]
        N --> O[ACE Anti-Cheat]
        O --> P[DX11 Rendering]
        P --> Q[D3DMetal / DXMT]
        Q --> R[Metal / Apple Silicon GPU]
    end

    subgraph Patched Modules
        S[ntdll.so] --> T[Rosetta Fixes + QPC Timing]
        U[kernel32.dll] --> V[int3 Dispatcher Spoof]
        W[ntoskrnl.exe] --> X[17 Kernel Backports]
    end
```html

### Key Components

#### 1. Patched Wine Modules

| Module | Path | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, `0F 1F` NOP skip, privileged instruction classification, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 stub spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports for ACE driver |

#### 2. Patch Categories

**Stage 1 — macOS Rosetta Fixes** (`patches/stage1-macos/`):
- `0F 1F` multi-byte NOP exception loop skip
- Privileged `mov cr3` opcode classification fix
- Applied to `dlls/ntdll/unix/signal_x86_64.c`

**Stage 2 — dw-proton Ports** (`patches/stage2-dwproton/`):
- `ntoskrnl.exe` kernel backports (17 functions)
- `KiUser*Dispatcher` int3 spoofer
- High-resolution QPC timing loops
- `ace-core/` — ACE-CORE driver support (7 new imports, `DriverInit` return-address fix, `lsass.exe` stub)

#### 3. Build System

```python
build-wine.sh
├── deps       # Install Homebrew dependencies
├── fetch      # Download CrossOver 26.3 Wine source
├── apply      # git apply all patches
├── configure  # 64-bit-only, under arch -x86_64
└── build      # make -j
```yaml

#### 4. Graphics Backend Selection

| Backend | Flag | Translator | Use Case |
|---|---|---|---|
| D3DMetal | `CX_GRAPHICS_BACKEND=d3dmetal` | D3DMetal (DX→Metal directly) | Default, stable |
| DXMT | `CX_GRAPHICS_BACKEND=dxmt` | DXMT (D3D11→Metal) | Recommended, better performance |
| DXVK | `CX_GRAPHICS_BACKEND=dxvk` | DXVK + MoltenVK (DX→Vulkan→Metal) | Fallback |

---

## Testing Procedures

### Test Types

#### 1. Unit Tests

```bash

# Run Python tests

python -m pytest tests/

# Run Swift tests (patcher-app)

cd patcher-app
swift test
```python

#### 2. Integration Tests

```bash

# Test build pipeline

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build

# Test swap pipeline

./scripts/swap-into-crossover.sh

# Test bottle creation

./scripts/create-bottle.sh

# Test game launch

./scripts/launch-endfield.sh
```text

#### 3. Manual Testing Checklist

**Before each release:**
- [ ] Fresh build from clean clone
- [ ] All patches apply cleanly
- [ ] Build completes without errors
- [ ] Swap into CrossOver succeeds
- [ ] Bundle verifies (`codesign --verify`)
- [ ] Bottle creation works
- [ ] Game launches to login screen
- [ ] Graphics renders correctly (DX11 mode)
- [ ] No ACE error dialogs
- [ ] Performance acceptable (≥60 FPS on target hardware)

**Regression tests:**
- [ ] `test-msync-waitall.py` passes
- [ ] `ModChainTests.swift` passes (9 tests)
- [ ] Patcher app builds and opens
- [ ] All CI/CD workflows pass

### Test Data and Fixtures

```yaml
tests/
├── test-msync-waitall.py    # MSync waitall behavior
├── fixtures/                # Test fixtures
│   ├── sample-d3dx.ini     # EFMI config sample
│   └── test-bottle/         # Test bottle snapshot
└── expected/                # Expected outputs
    ├── build-log.txt
    └── swap-log.txt
```bash

### Debugging Test Failures

```bash

# Capture detailed build output

./scripts/build-wine.sh build 2>&1 | tee build-debug.log

# Run tests with verbose output

python -m pytest tests/ -v --tb=long

# Swift tests with debug output

swift test --verbose

# Check specific test

swift test --filter ModChainTests.testApplyIdempotence
```python

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build Workflow (`.github/workflows/build.yml`)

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
          brew install bison mingw-w64 meson pkg-config
      
      - name: Build patched Wine
        run: ./scripts/build-wine.sh all
        
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: wine-build
          path: build/wine-build64/
```yaml

#### Nightly Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly Build
on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Build nightly
        run: ./scripts/build-wine.sh all
        
      - name: Create nightly release
        run: .github/scripts/generate-release-notes.py
```yaml

#### Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

```yaml
name: Update Wiki
on:
  push:
    paths:
      - 'docs/**'
      - 'README.md'
    branches: [main]

jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki documentation
        run: python .github/scripts/generate-wiki.py
```python

### CI Scripts

#### `.github/scripts/generate-release-notes.py`

Automatically generates release notes from commit history, categorizing changes by type (fix, feature, build).

#### `.github/scripts/update-issue-version-dropdowns.py`

Updates GitHub issue templates with current version dropdowns from the latest releases.

#### `.github

# Endfield_FineWine — Development Documentation

## Table of Contents

- [1. Development Environment Setup](#1-development-environment-setup)
- [2. Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
- [3. Project Structure and Architecture](#3-project-structure-and-architecture)
- [4. Testing Procedures](#4-testing-procedures)
- [5. CI/CD Pipeline](#5-ci--cd-pipeline)
- [6. Contribution Guidelines](#6-contribution-guidelines)
- [7. Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
- [8. Build and Release Processes](#8-build-and-release-processes)
- [9. Code Review Procedures](#9-code-review-procedures)
- [10. Development Tools and References](#10-development-tools-and-references)

---

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### 1.2 Initial Setup Script

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config flex

# 5. Verify bison version (must be >= 3.0, ahead of macOS system bison 2.3)

which bison

# Should NOT be /usr/bin/bison

```bash

### 1.3 Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Configure git for the Wine submodule (if applicable)

git submodule update --init

# Set up build environment variables

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```python

### 1.4 IDE and Editor Configuration

The project follows standard macOS development conventions. Recommended editors:

- **VS Code** with extensions:
  - Shell Script (for `.sh` files)
  - Swift (for `patcher-app/` sources)
  - Python (for `.github/scripts/` and `tests/`)
  - Markdown All Tools (for documentation)
- **Xcode** for the Swift patcher app (`patcher-app/`)

### 1.5 Version Control Conventions

- **Main branch**: Stable release line
- **Development branches**: Feature work, prefixed with `feature/` or `fix/`
- **Wine patches**: Applied in order from `patches/` directory; see [patches/README.md](patches/README.md) for the patch inventory and licensing

---

## 2. Coding Standards and Guidelines

### 2.1 Language-Specific Standards

#### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# - Use `set -euo pipefail` for strict error handling

# - Prefer `$(command)` over backticks for command substitution

# - Use `readonly` for constants

# - Validate inputs at function entry points

# - Quote all variable expansions

# Example:

set -euo pipefail

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly CX_ROOT="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

usage() {
    cat <<EOF
Usage: $(basename "$0") [OPTIONS]

Options:
  --help    Show this help message
EOF
}

main() {
    local arg1="${1:-}"

# ...

}
main "$@"
```python

**Rules:**
- Shebang: `#!/usr/bin/env bash`
- Indentation: 4 spaces
- Functions: snake_case, declared before use
- Error handling: Always check exit codes, use `set -euo pipefail`
- Logging: Use `echo` for user-facing output, reserve `printf` for formatted output

#### Python Scripts (`.github/scripts/`, `tests/`)

```python

# !/usr/bin/env python3

"""
Module docstring describing purpose, parameters, and return values.
"""

from __future__ import annotations

import argparse
import sys
from pathlib import Path
from typing import Optional

def main() -> int:
    parser = argparse.ArgumentParser(description="...")
    parser.add_argument("--verbose", action="store_true")
    args = parser.parse_args()
    return 0

if __name__ == "__main__":
    sys.exit(main())
```javascript

**Rules:**
- PEP 8 compliance (line length: 100 characters)
- Type hints on all public functions
- Docstrings on all modules, classes, and public functions
- Use `pathlib.Path` for file path operations
- Use `argparse` for CLI interfaces

#### Swift (`patcher-app/`)

**Rules:**
- Swift API Safety: Prefer non-optional types where possible
- Use `let` for immutables, `var` only when mutation is required
- Mark private helpers with `private`
- Use `OSLog` for structured logging (not `print`)
- Follow Apple's Swift API Design Guidelines

```swift
import Foundation
import OSLog

private let logger = Logger(subsystem: "com.stoicswe.Endfield_FineWine", category: "patcher")

final class PatcherEngine {
    private let sourceURL: URL
    private let destinationURL: URL
    
    init(source: URL, destination: URL) {
        self.sourceURL = source
        self.destinationURL = destination
    }
    
    func patch() throws -> PatchResult {
        logger.info("Starting patch operation")
        // ...
    }
}
```html

### 2.2 Patch Development Standards

Patches in `patches/` must:

1. **Be self-documenting**: Each patch file includes a header comment describing:
  - What it changes
  - Why it's needed (game-specific context)
  - Origin (our fix, dw-proton, upstream Wine)
  - Any known limitations

2. **Apply cleanly**: Must `git apply` against the target Wine source tree
  - Use `git apply --check` before committing
  - Rebase patches when the underlying Wine source changes

3. **Respect licensing**:
  - `patches/stage1-macos/`: MIT (our original work)
  - `patches/stage2-dwproton/`: LGPL-2.1-or-later (dw-proton provenance)
  - `patches/moltenvk/`: Apache-2.0

### 2.3 Documentation Standards

- **Confidence tags**: Inline `[confidence: high/medium/low]` on claims where it matters
- **⚠️ VERIFIER CAUTION**: Marks where adversarial review downgraded, corrected, or refuted original findings
- **Code blocks**: Use fenced code blocks with language identifiers
- **Cross-references**: Use relative links within the documentation set

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI helper scripts
│   │   ├── generate-wiki.py       # Wiki documentation generator
│   │   └── generate-release-notes.py  # Release notes automation
│   └── workflows/
│       ├── build.yml              # Main build pipeline
│       ├── nightly.yml            # Nightly build pipeline
│       └── update-wiki.yml        # Wiki update pipeline
├── docs/                          # User-facing documentation
│   ├── installation.md            # Setup guide
│   ├── graphics-performance.md    # Graphics backend guide
│   ├── troubleshooting.md         # Common failures
│   ├── performance.md             # Hardware performance data
│   ├── technical.md               # Deep architecture dive
│   └── project-information/       # Engineering research archive
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── ...
│       └── references.md
├── mod-injection/                 # Modding research sub-package
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── ...
│   └── 08-patcher-integration-plan.md
├── patches/                       # Wine patches (LGPL)
│   ├── README.md                  # Patch inventory + licensing
│   ├── stage1-macos/              # Our Rosetta fixes (MIT)
│   ├── stage2-dwproton/           # dw-proton ACE patches (LGPL)
│   │   └── ace-core/              # ACE-CORE regression fixes
│   └── moltenvk/                  # MoltenVK patches (Apache-2.0)
├── patcher-app/                   # FineWine Patcher.app (Swift)
│   ├── README.md
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── scripts/                       # Build, deploy, and utility scripts (MIT)
│   ├── README.md
│   ├── build-wine.sh              # Build patched Wine
│   ├── swap-into-crossover.sh     # Deploy into CrossOver
│   ├── create-bottle.sh           # Create game bottle
│   ├── launch-endfield.sh         # Launch the game
│   ├── make-launcher-app.sh       # Create launcher alias
│   ├── build-moltenvk.sh          # Build patched MoltenVK
│   ├── package.sh                 # Package release artifacts
│   ├── apply-modules.sh           # Apply patched modules
│   ├── 01-capture-failure.sh      # Failure log capture
│   └── ...
├── tests/                         # Test suite
│   └── test-msync-waitall.py      # MSync waitall test
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```python

### 3.2 Architecture Overview

```mermaid
flowchart TD
    subgraph Build Pipeline
        A[Build Wine] --> B[Apply Patches]
        B --> C[Configure]
        C --> D[Compile]
    end
    
    subgraph Deployment
        D --> E[Swap Modules]
        E --> F[Re-sign Bundle]
        F --> G[Create Bottle]
        G --> H[Install Game]
    end
    
    subgraph Runtime
        H --> I[Launch Game]
        I --> J[Rosetta 2 Translation]
        J --> K[ACE Anti-Cheat]
        K --> L[Unity IL2CPP Engine]
        L --> M[DX11 Graphics]
        M --> N[D3DMetal / DXMT]
        N --> O[Apple Silicon Metal]
    end
```html

### 3.3 Module Swap Architecture

The project surgically replaces only **three core Wine modules** in a copy of CrossOver:

| Module | Path | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**Additional modules** (for ACE-CORE support):
- `lsass.exe` — stub for ACE-CORE's process list scan
- `wineserver` — kernel object routing for tokens/directories

### 3.4 Graphics Backend Architecture

```sql
Endfield.exe (DirectX 11 via -force-d3d11)
       │
       ▼
┌──────────────────────────────────────────┐
│  CrossOver Graphics Backend Selector      │
│  (cxcompatdb.so per-process)             │
└──────────┬───────────────────────────────┘
           │
    ┌──────┼──────┬──────────┐
    ▼      ▼      ▼          ▼
  DXMT  D3DMetal DXVK    wined3d
    │      │      │          │
    ▼      ▼      ▼          ▼
  Metal  Metal  Vulkan    Direct3D
```text

---

## 4. Testing Procedures

### 4.1 Test Suite

The project includes automated tests in `tests/`:

```bash

# Run the test suite

python3 -m pytest tests/ -v

# Or run individual test files

python3 -m pytest tests/test-msync-waitall.py -v
```python

**Test coverage:**

| Test File | Description |
|---|---|
| `tests/test-msync-waitall.py` | MSync waitall behavior verification |

### 4.2 Patcher App Tests

```bash

# Navigate to patcher-app directory

cd patcher-app

# Run Swift tests

swift test

# Run specific test target

swift test --filter FineWinePatcherTests.ModChainTests
```text

**Test categories:**
- Apply/re-apply idempotence
- Commented-example preservation
- User-chain replacement and restoration
- No-`[System]` error handling
- Byte-identical revert (LF and CRLF)
- Copy mode staging and reversion
- Backend parsing

### 4.3 Manual Testing Procedures

#### 4.3.1 Build Verification

```bash

# 1. Verify Wine builds successfully

./scripts/build-wine.sh all

# 2. Check build artifacts exist

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```bash

#### 4.3.2 Module Swap Verification

```bash

# Run the swap script

./scripts/swap-into-crossover.sh

# Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Verify modules are in place

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
file "$CXR/lib/wine/x86_64-unix/ntdll.so"
file "$CXR/lib/wine/x86_64-windows/kernel32.dll"
file "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

#### 4.3.3 Bottle Creation and Game Launch

```bash

# Create the game bottle

./scripts/create-bottle.sh

# Launch the game (once installed)

DEBUG=light ./scripts/launch-endfield.sh

# Or with full debug logging

DEBUG=1 ./scripts/launch-endfield.sh
```text

### 4.4 Hardware Testing Checklist

Testing must be performed on actual Apple Silicon hardware:

- [ ] **M4 Pro (24 GB)**: Max settings, DXMT + `-force-d3d11`, target 120 FPS
- [ ] **M3 / M4 (16 GB)**: Low/Medium settings, verify memory-pressure behavior
- [ ] **macOS 27.0**: CrossOver 26.3 + GPTK4
- [ ] **macOS 26.5**: CrossOver 26.3 stock D3DMetal 3.0
- [ ]

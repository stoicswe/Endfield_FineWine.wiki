# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging & Troubleshooting](#debugging--troubleshooting)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for anti-cheat compatibility
- **Build scripts** to compile patched Wine from source
- **Deployment scripts** to swap modules into CrossOver.app
- **GUI Patcher App** (Swift/SwiftUI) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

- Two novel Rosetta 2 bug fixes in `signal_x86_64.c`
- Port of dw-proton's ACE anti-cheat patches (17 ntoskrnl.exe backports)
- Surgical module swap architecture (only 3 Wine modules replaced)
- DXMT graphics backend optimization for Apple Silicon

### License

- **Tooling/Scripts/UI**: GNU GPL-3.0-or-later
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **Built artifacts**: Bundle patched Wine modules (LGPL-2.1) + MoltenVK (Apache-2.0)

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac Hardware** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Git** | Latest | For cloning and patch management |

### Initial Setup

```bash

# 1. Install Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# 5. Verify bison version (must be ≥3.0 and first in PATH)

which bison  # Should be /opt/homebrew/bin/bison, NOT /usr/bin/bison
bison --version

# 6. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 7. Verify CrossOver 26.3 is installed

ls /Applications/CrossOver.app
```bash

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### Patcher App Development (Swift)

```bash

# Open in Xcode

open patcher-app/FineWinePatcher.xcodeproj

# Or build via SwiftPM

cd patcher-app
swift build -c release
```text

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # Documentation (this file + more)
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   ├── mod-injection/
│   └── project-information/
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── x64/
│   │   ├── stage1-macos/           # Rosetta 2 fixes
│   │   ├── stage2-dwproton/        # dw-proton ACE patches
│   │   ├── moltenvk/               # MoltenVK patches
│   │   └── ARM/                    # ARM64 patches
│   └── ARM/
├── patcher-app/                    # FineWine Patcher.app (Swift/SwiftUI)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # Main UI
│   │   ├── ModChain.swift          # Mod injection support
│   │   ├── ChainBackend.swift
│   │   └── Models/
│   ├── Tests/
│   ├── Resources/
│   ├── Package.swift
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Launch game (reference)
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── build-fex.sh                # Build FEX for x64 emulation
│   ├── build-dxmt.sh               # Build DXMT
│   ├── notproton-register.sh       # NotProton integration
│   ├── 01-capture-failure.sh       # Debug capture helper
│   ├── lib/
│   │   ├── fex-pkg_resources.py
│   │   └── menu-helper.sh
│   └── README.md
├── tests/                          # Test scripts
│   └── test-msync-waitall.py
├── build/                          # Build output (gitignored)
│   ├── wine-src/                   # Wine source tree
│   ├── wine-build64/               # 64-bit build output
│   └── *.log                       # Build logs
├── LICENSE                         # GPL-3.0
├── CONTRIBUTING.md
├── README.md
└── .gitignore
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                      Endfield_FineWine Stack                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Game       │    │   Launcher   │    │   Anti-Cheat │      │
│  │  Endfield.exe│◄───│  GRYPHLINK   │◄───│     ACE      │      │
│  │  (Unity      │    │  Launcher.exe│    │  (ACE-BASE.sys)     │
│  │   IL2CPP)    │    │              │    │              │      │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘      │
│         │                   │                   │               │
│         ▼                   ▼                   ▼               │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Patched CrossOver Wine (x86_64)              │  │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐  │  │
│  │  │  ntdll.so   │ │ kernel32.dll│ │    ntoskrnl.exe     │  │  │
│  │  │  (Rosetta   │ │ (int3 stub  │ │  (17 kernel        │  │  │
│  │  │   fixes +   │ │  for KiUser*│ │   backports for     │  │  │
│  │  │   QPC wait) │ │  Dispatcher)│ │   ACE driver)       │  │  │
│  │  └─────────────┘ └─────────────┘ └─────────────────────┘  │  │
│  │         │                   │                   │          │  │
│  │         └───────────────────┼───────────────────┘          │  │
│  │                             ▼                              │  │
│  │                    ┌─────────────────┐                     │  │
│  │                    │  cxcompatdb.so  │  (Graphics backend) │  │
│  │                    │  D3DMetal/DXMT  │                     │  │
│  │                    └────────┬────────┘                     │  │
│  └─────────────────────────────┼──────────────────────────────┘  │
│                                │                                 │
│                                ▼                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Apple Silicon GPU                       │  │
│  │              (Metal 3/4 via D3DMetal/DXMT)                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```text

### Module Swap Architecture

Only **3 core modules** are swapped into CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

### LC_RPATH Fix

The patched `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal loading:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## Coding Standards & Guidelines

### Shell Scripts (Bash)

```bash

# !/usr/bin/env bash

# -*- coding: utf-8 -*-

# Script description

# Usage: ./script-name.sh [options]

set -euo pipefail  # Strict mode

# Constants

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Color output

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

# Logging functions

log_info()  { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# Error handling

cleanup() {

# Cleanup code here

    log_info "Cleanup complete"
}
trap cleanup EXIT

# Main function

main() {

# Implementation

}

# Entry point

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```python

**Standards:**
- Use `set -euo pipefail` at top
- Declare variables as `readonly` when possible
- Use functions for reusable logic
- Log with consistent prefixes: `[INFO]`, `[WARN]`, `[ERROR]`
- Handle signals with `trap`
- Validate inputs early
- Use `shellcheck` for linting

### Python Scripts

```python

# !/usr/bin/env python3

# -*- coding: utf-8 -*-

"""
Module description.

Usage:
    python script.py [options]
"""

from __future__ import annotations

import argparse
import logging
import sys
from pathlib import Path
from typing import Optional

# Configure logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    datefmt="%H:%M:%S"
)
logger = logging.getLogger(__name__)

def parse_args() -> argparse.Namespace:
    """Parse command line arguments."""
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("--option", help="Option description")
    parser.add_argument("--verbose", "-v", action="store_true")
    return parser.parse_args()

def main() -> int:
    """Main entry point."""
    args = parse_args()
    
    if args.verbose:
        logger.setLevel(logging.DEBUG)
    
    try:

# Implementation

        logger.info("Operation completed successfully")
        return 0
    except Exception as e:
        logger.error(f"Operation failed: {e}")
        return 1

if __name__ == "__main__":
    sys.exit(main())
```python

**Standards:**
- Type hints required (`from __future__ import annotations`)
- Use `pathlib` for paths
- Structured logging with `logging` module
- Argument parsing with `argparse`
- Return exit codes (0=success, non-zero=failure)
- Run `ruff` or `black` for formatting

### Swift (Patcher App)

```swift
// File: PatcherEngine.swift
// Description: Core patching logic

import Foundation
import CryptoKit

/// Errors that can occur during patching
enum PatchError: LocalizedError {
    case sourceNotFound(String)
    case codesignFailed(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .sourceNotFound(let path):
            return "Source not found: \(path)"
        case .codesignFailed(let details):
            return "Code signing failed: \(details)"
        case .verificationFailed(let details):
            return "Verification failed: \(details)"
        }
    }
}

/// Main patching engine
final class PatcherEngine {
    private let sourceApp: URL
    private let destinationApp: URL
    
    init(sourceApp: URL, destinationApp: URL) {
        self.sourceApp = sourceApp
        self.destinationApp = destinationApp
    }
    
    /// Apply patches to create patched CrossOver
    func patch() throws {
        try copyCrossOver()
        try swapModules()
        try updateBundleIdentifier()
        try reseedLaunchers()
        try codesignBundle()

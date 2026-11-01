# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Project Structure & Architecture](#project-structure--architecture)
3. [Coding Standards & Guidelines](#coding-standards--guidelines)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging & Troubleshooting](#debugging--troubleshooting)
8. [Build & Release Processes](#build--release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools & Links](#development-tools--links)

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **macOS** | 15 (Sequoia) or newer | Host OS (tested on 27.0, 26.5) |
| **Apple Silicon** | M-series (M1/M2/M3/M4) | Target architecture; Intel not supported |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | Base Wine distribution from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest (Apple Silicon) | [brew.sh](https://brew.sh) - `/opt/homebrew` |
| **Git** | Latest | Source control |

### Build Dependencies (via Homebrew)

```bash

# Core build tools

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional but recommended

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

> **Note:** System `bison` is 2.3 (too old). Homebrew's `bison` (≥3.0) **must** be first on PATH:
> ```bash
> export PATH="$(brew --prefix bison)/bin:$PATH"
> ```

### Repository Setup

```bash

# Clone your fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive
```bash

### Environment Variables

```bash

# Build configuration

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
export MACOSX_DEPLOYMENT_TARGET=10.14

# Compiler (uses system clang for 64-bit-only build)

export CC=clang
export CXX=clang++

# CrossOver paths

export CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
export CX_BIN="$CX_ROOT/bin"
```bash

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── notproton.md
│   └── project-information/        # Engineering deep-dives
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
│       ├── 14-performance-on-16gb-macs.md
│       └── 15-launcher-qtwebengine-crash.md
├── mod-injection/                  # Modding research (XXMI/EFMI)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                        # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── stage1-macos/               # Novel Rosetta 2 fixes
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   └── stage2-dwproton/            # Ported dw-proton patches
│       ├── em-backports/
│       ├── misc/
│       └── ace-core/               # ACE-CORE regression fixes
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── README.md
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   └── ...
│   ├── Tests/
│   └── build-app.sh
├── scripts/                        # Build & deployment scripts
│   ├── README.md
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy patched modules to CrossOver
│   ├── create-bottle.sh            # Create & configure game bottle
│   ├── launch-endfield.sh          # Game launcher with debug support
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package built modules
│   ├── apply-modules.sh            # Apply modules to CrossOver copy
│   ├── notproton-register.sh       # NotProton integration
│   ├── 01-capture-failure.sh       # Failure capture helper
│   ├── diagnose-vulkan.sh          # Vulkan diagnostics
│   └── check-telemetry-privacy.py  # Privacy validation
├── tests/                          # Test scripts
│   └── test-msync-waitall.py
├── LICENSE                         # GPL-3.0-or-later (tooling)
├── CONTRIBUTING.md                 # Contribution guidelines
└── README.md                       # Project overview
```text

### Architecture Overview

```python
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Stage 1    │    │   Stage 2    │    │  Graphics    │      │
│  │  (macOS)     │    │  (dw-proton) │    │  Pipeline    │      │
│  ├──────────────┤    ├──────────────┤    ├──────────────┤      │
│  │ • 0F 1F NOP  │    │ • 17 ntoskrnl│    │ • DXMT       │      │
│  │   skip       │    │   backports  │    │ • D3DMetal   │      │
│  │ • mov cr3    │    │ • KiUser*    │    │ • DXVK+Molten│      │
│  │   fix        │    │   int3 spoof │    │   VK         │      │
│  │ • QPC timing │    │ • NtDelayExec│    │ • GPTK4 opt  │      │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘      │
│         │                   │                   │              │
│         └───────────────────┼───────────────────┘              │
│                             ▼                                  │
│                    ┌──────────────────┐                        │
│                    │  Surgical Swap   │                        │
│                    │  3 Wine Modules  │                        │
│                    ├──────────────────┤                        │
│                    │ ntdll.so         │                        │
│                    │ kernel32.dll     │                        │
│                    │ ntoskrnl.exe     │                        │
│                    └────────┬─────────┘                        │
│                             ▼                                  │
│                    ┌──────────────────┐                        │
│                    │ CrossOver 26.3   │                        │
│                    │ (Patched Copy)   │                        │
│                    └────────┬─────────┘                        │
│                             ▼                                  │
│                    ┌──────────────────┐                        │
│                    │ Arknights:       │                        │
│                    │ Endfield Bottle  │                        │
│                    └──────────────────┘                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```yaml

### Key Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **Rosetta Fixes** | `patches/stage1-macos/` | Fix VMProtect NOP faults & privileged instruction misclassification |
| **ACE Patches** | `patches/stage2-dwproton/` | Port Linux dw-proton anti-cheat compatibility patches |
| **Build System** | `scripts/build-wine.sh` | Orchestrates Wine build (deps → fetch → patch → configure → build) |
| **Deployment** | `scripts/swap-into-crossover.sh` | Swaps 3 modules into CrossOver copy, re-signs bundle |
| **Bottle Manager** | `scripts/create-bottle.sh` | Creates Win11 64-bit bottle with D3DMetal/DXMT + MSync |
| **Launcher** | `scripts/launch-endfield.sh` | Runs game with `-force-d3d11`, handles wineserver cleanup |
| **Patcher GUI** | `patcher-app/` | SwiftUI app for non-technical users |

---

## Coding Standards & Guidelines

### Shell Scripts (Primary Language)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# File: scripts/example.sh

# Description: Brief description of what this script does

# Usage: ./scripts/example.sh [options]

set -euo pipefail  # Strict mode: exit on error, unset vars, pipe failures

# ─── Constants ────────────────────────────────────────────────────

readonly SCRIPT_NAME="$(basename "$0")"
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

# ─── Colors (for TTY output) ──────────────────────────────────────

if [[ -t 1 ]] && [[ -z "${NO_COLOR:-}" ]]; then
    readonly RED='\033[0;31m'
    readonly GREEN='\033[0;32m'
    readonly YELLOW='\033[1;33m'
    readonly BLUE='\033[0;34m'
    readonly NC='\033[0m'  # No Color
else
    readonly RED='' GREEN='' YELLOW='' BLUE='' NC=''
fi

# ─── Logging Functions ────────────────────────────────────────────

log_info()    { echo -e "${BLUE}[INFO]${NC} $*"; }
log_success() { echo -e "${GREEN}[OK]${NC} $*"; }
log_warn()    { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error()   { echo -e "${RED}[ERROR]${NC} $*" >&2; }
log_debug()   { [[ "${DEBUG:-0}" == "1" ]] && echo -e "[DEBUG] $*"; }

# ─── Helper Functions ─────────────────────────────────────────────

usage() {
    cat <<EOF
Usage: $SCRIPT_NAME [OPTIONS]

Options:
  -h, --help       Show this help
  -v, --verbose    Enable verbose output
  --dry-run        Show what would be done without executing
EOF
}

# ─── Main ─────────────────────────────────────────────────────────

main() {
    local verbose=0
    local dry_run=0

    while [[ $# -gt 0 ]]; do
        case $1 in
            -h|--help) usage; exit 0 ;;
            -v|--verbose) verbose=1 ;;
            --dry-run) dry_run=1 ;;
            *) log_error "Unknown option: $1"; usage; exit 1 ;;
        esac
        shift
    done

# Implementation here

    log_info "Starting $SCRIPT_NAME"

# ...

    log_success "Completed successfully"
}

main "$@"
```python

### Python Scripts (CI/CD Automation)

```python

# !/usr/bin/env python3

# -*- coding: utf-8 -*-

"""
Module: generate_wiki
Description: Generates wiki documentation from docs/
"""

from __future__ import annotations

import argparse
import logging
import sys
from pathlib import Path
from typing import Final

# ─── Constants ────────────────────────────────────────────────────

PROJECT_ROOT: Final[Path] = Path(__file__).parent.parent.parent
DOCS_DIR: Final[Path] = PROJECT_ROOT / "docs"
WIKI_DIR: Final[Path] = PROJECT_ROOT / "wiki"

# ─── Logging Setup ────────────────────────────────────────────────

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    datefmt="%H:%M:%S",
)
logger = logging.getLogger(__name__)

# ─── Functions ────────────────────────────────────────────────────

def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Generate wiki from docs")
    parser.add_argument("--dry-run", action="store_true", help="Preview changes")
    parser.add_argument("--force", action="store_true", help="Overwrite existing")
    return parser.parse_args()

def main() -> int:
    args = parse_args()
    logger.info("Starting wiki generation")
    
    try:

# Implementation

        logger.info("Wiki generation complete")
        return 0
    except Exception as e:
        logger.exception("Wiki generation failed: %s", e)
        return 1

if __name__ == "__main__":
    sys.exit(main())
```python

### Swift (Patcher App)

```swift
// File: Sources/FineWinePatcher/PatcherEngine.swift
// Description: Core patching logic for FineWine Patcher.app

import Foundation
import CryptoKit

/// Errors that can occur during patching
enum PatchError: LocalizedError {
    case sourceNotFound(String)
    case codesignFailed(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .sourceNotFound(let path): return "Source not found: \(path)"

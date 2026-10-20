# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for anti-cheat compatibility
- **Build scripts** to compile the patched Wine
- **Deployment scripts** to swap modules into CrossOver
- **Bottle creation** and game launch automation
- **GUI patcher application** (FineWine Patcher.app) for end-users

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 NOP-skip (`0F 1F` multi-byte NOPs) |
| **ACE Anti-Cheat** | `ntoskrnl.exe` backports (17 functions) + `KiUser*Dispatcher` int3 spoof |
| **Graphics** | DXMT (`-force-d3d11`) for D3D11→Metal translation |
| **Module Swap** | Surgical replacement of 3 Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) |

### License Summary

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, `README.md`) | MIT |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| `stage2-dwproton/` patches | Retain upstream dw-proton authors' rights |
| Built artifacts (Patcher.app) | Bundle LGPL-2.1-or-later Wine modules + Apache-2.0 MoltenVK |

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Hardware** | Apple Silicon (M-series) | Intel Macs not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Build Time** | ~20-60 min | ~10 min on 10-core M4; 1.5-2.5h on 3-vCPU CI |

### Required Homebrew Packages

```bash

# Toolchain dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (for Wine build)

brew install freetype gnutls molten-vk sdl2

# Optional: for DXVK/Vulkan testing

brew install glslang
```bash

### Environment Variables

```bash

# Build environment (from scripts/build-wine.sh)

export PATH="/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# CrossOver paths

export CX_ROOT="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
export CX_BIN="$CX_ROOT/bin"
export WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
```bash

### Verify Setup

```bash

# Verify Rosetta 2

sysctl -n sysctl.proc_translated  # Should return 1 for x86_64 processes

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify toolchain

which bison  # Must be /opt/homebrew/bin/bison (>= 3.0), NOT /usr/bin/bison (2.3)
bison --version
clang --version
meson --version
```html

---

## Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine build CI
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki updates
├── docs/                             # Comprehensive documentation
│   ├── installation.md               # User installation guide
│   ├── graphics-performance.md       # Graphics backend details
│   ├── troubleshooting.md            # Common issues & fixes
│   ├── performance.md                # Hardware specs & benchmarks
│   ├── technical.md                  # Deep technical architecture
│   ├── project-information/          # Engineering research docs (00-15)
│   └── mod-injection/                # XXMI/EFMI mod research
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Rosetta 2 signal fixes (novel)
│   │   └── 0001-ntdll-signal-x86_64-*.patch
│   ├── stage2-dwproton/              # Ported dw-proton ACE patches
│   │   ├── em-backports/             # 17 ntoskrnl.exe functions
│   │   ├── misc/                     # int3 hack, QPC timing, etc.
│   │   └── ace-core/                 # ACE-CORE regression fixes
│   └── moltenvk/                     # MoltenVK patches (optional)
├── scripts/                          # Build & deployment automation
│   ├── README.md                     # Script documentation
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Module deployment
│   ├── create-bottle.sh              # Bottle creation & config
│   ├── launch-endfield.sh            # Game launcher
│   ├── make-launcher-app.sh          # Creates Arknights Endfield.app
│   ├── build-moltenvk.sh             # MoltenVK build (needs full Xcode)
│   ├── package.sh                    # Package built modules
│   ├── apply-modules.sh              # Apply modules to CrossOver
│   ├── 01-capture-failure.sh         # Debug log capture
│   └── test-msync-waitall.py         # MSync test
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── README.md                     # Patcher documentation
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ModChain.swift            # EFMI mod chain support
│   │   └── ContentView.swift         # SwiftUI interface
│   ├── Tests/
│   │   └── ModChainTests.swift       # Unit tests
│   └── build-app.sh                  # App build script
├── tests/
│   └── test-msync-waitall.py         # MSync waitall test
├── build/                            # Build output (gitignored)
│   ├── wine-src/                     # Wine source tree
│   └── wine-build64/                 # 64-bit build artifacts
├── LICENSE                           # MIT for scripts/docs
├── CONTRIBUTING.md                   # Contribution guidelines
├── README.md                         # Project overview & quick start
└── CHANGELOG.md                      # Release history
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                     macOS Host (Apple Silicon)                  │
├─────────────────────────────────────────────────────────────────┤
│  CrossOver_Endfield_Patch.app (Patched CrossOver Bundle)       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Wine (x86_64, Rosetta 2 translated)                      │  │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐  │  │
│  │  │ ntdll.so    │ │ kernel32.dll│ │ ntoskrnl.exe        │  │  │
│  │  │ (PATCHED)   │ │ (PATCHED)   │ │ (PATCHED)           │  │  │
│  │  │ • NOP skip  │ │ • int3 hack │ │ • 17 kernel funcs   │  │  │
│  │  │ • CR3 fix   │ │             │ │                     │  │  │
│  │  └─────────────┘ └─────────────┘ └─────────────────────┘  │  │
│  │         │              │                    │              │  │
│  │         └──────────────┼────────────────────┘              │  │
│  │                        ▼                                   │  │
│  │  ┌─────────────────────────────────────────────────────┐   │  │
│  │  │ cxcompatdb.so → Graphics Backend Selection          │   │  │
│  │  │   • D3DMetal (GPTK)  • DXMT  • DXVK  • WineD3D      │   │  │
│  │  └─────────────────────────────────────────────────────┘   │  │
│  │                        │                                   │  │
│  │                        ▼                                   │  │
│  │  ┌─────────────────────────────────────────────────────┐   │  │
│  │  │ D3DMetal.framework / DXMT / MoltenVK → Metal → GPU  │   │  │
│  │  └─────────────────────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Bottle: ~/Library/Application Support/CrossOver/Bottles/      │
│  Arknights Endfield/                                            │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ drive_c/                                                  │  │
│  │   ├─ Program Files/GRYPHLINK/                             │  │
│  │   │   ├─ Launcher.exe          (QtWebEngine/CEF)         │  │
│  │   │   └─ games/Arknights Endfield/                        │  │
│  │   │       ├─ Endfield.exe        (Unity IL2CPP)          │  │
│  │   │       ├─ EndfieldBase.dll    (VMProtect/TenProtect)  │  │
│  │   │       └─ unityplayer.dll                              │  │
│  │   └─ windows/system32/                                    │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```text

### Module Swap Details

Only **3 core modules** are swapped into CrossOver; everything else remains stock:

| Module | Source Location | Destination in CrossOver | Purpose |
|--------|-----------------|--------------------------|---------|
| `ntdll.so` | `build/wine-build64/dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing, rpath for `cxcompatdb.so` |
| `kernel32.dll` | `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# SPDX-License-Identifier: MIT

# Copyright (c) 2024-2026 Endfield_FineWine contributors

set -euo pipefail
IFS=$'\n\t'

# Use descriptive function names

build_wine_stage() {
    local stage="$1"
    case "$stage" in
        deps|fetch|apply|configure|build|all)

# Implementation

            ;;
        *)
            die "Unknown stage: $stage"
            ;;
    esac
}

# Error handling

die() {
    printf 'ERROR: %s\n' "$*" >&2
    exit 1
}

# Logging

log() { printf '[%s] %s\n' "$(date -u +%H:%M:%S)" "$*"; }
warn() { printf 'WARN: %s\n' "$*" >&2; }

# Prefer local variables

# Use [[ ]] for conditionals

# Quote all variables

# Use $(...) not backticks

```python

### Python Scripts (`.github/scripts/`)

```python

# !/usr/bin/env python3

# -*- coding: utf-8 -*-

# SPDX-License-Identifier: MIT

"""Module docstring describing purpose."""

from __future__ import annotations

import argparse
import json
import subprocess
import sys
from pathlib import Path
from typing import Any, Dict, List, Optional

def main() -> int:
    parser = argparse.ArgumentParser(description="Description")
    parser.add_argument("--option", help="Help text")
    args = parser.parse_args()
    
# Implementation

    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

### Swift Code (`patcher-app/`)

```swift
// SPDX-License-Identifier: MIT
// Copyright © 2024-2026 Endfield_FineWine contributors

import Foundation
import CryptoKit

/// Brief description of the type.
final class PatcherEngine {
    // MARK: - Properties
    
    private let fileManager: FileManager
    private let processRunner: ProcessRunner
    
    // MARK: - Initialization
    
    init(fileManager: FileManager = .default,
         processRunner: ProcessRunner = ProcessRunner()) {
        self.fileManager = fileManager
        self.processRunner = processRunner
    }
    
    // MARK: - Public API
    
    /// Applies the patch to the CrossOver bundle.
    /// - Parameters:
    ///   - source: Path to the original CrossOver.app
    ///   - destination: Path for the patched output
    /// - Throws: `PatchError` on failure
    func patch(source: URL, destination: URL) throws {
        // Implementation with proper error handling
    }
}

// MARK: - Errors

enum PatchError: LocalizedError {
    case sourceNotFound(URL)
    case codesignFailed(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .sourceNotFound(let url):
            return "Source CrossOver not found at \(url.path)"
        case .codesignFailed(let details):
            return "Code signing failed:

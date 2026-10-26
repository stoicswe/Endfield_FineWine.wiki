# Endfield_FineWine — Development Documentation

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

**Endfield_FineWine** enables running *Arknights: Endfield* on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for ACE anti-cheat compatibility
- **Build scripts** to compile patched Wine from source
- **Deployment scripts** to swap modules into CrossOver.app
- **GUI Patcher** (Swift/SwiftUI) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| VMProtect/TenProtect | Rosetta 2 NOP-skip (`0F 1F` multi-byte NOPs) |
| ACE Anti-Cheat | dw-proton kernel backports + `KiUser*Dispatcher` int3 spoof |
| Graphics | DXMT (`-force-d3d11`) + optional GPTK4/D3DMetal 4 |
| Deployment | Surgical 3-module swap into CrossOver 26.3 |

### License

- **Tooling, scripts, docs, patcher UI**: GNU GPL-3.0-or-later
- **Wine patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights
- **Built artifacts**: Bundle patched Wine (LGPL-2.1) + MoltenVK (Apache-2.0)

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB | For build tree |

### Required Homebrew Packages

```bash

# Build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime dependencies (CrossOver provides most, but useful for standalone testing)

brew install freetype gnutls molten-vk sdl2

# For MoltenVK patching (optional)

brew install cmake python3
```python

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### Verify Setup

```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Should output: 26.3.0

# Verify Wine architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Should show: Mach-O 64-bit executable x86_64

# Check Rosetta 2

sysctl -n sysctl.proc_translated

# Should return: 1 (when running under Rosetta)

```text

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & engineering documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── mod-injection/              # Modding research (XXMI/EFMI)
│   └── project-information/        # Engineering write-ups (00-15)
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── stage1-macos/               # Rosetta 2 signal fixes
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip.patch
│   ├── stage2-dwproton/            # dw-proton ACE patches
│   │   ├── em-backports/           # 17 ntoskrnl.exe functions
│   │   ├── misc/                   # int3 hack, QPC timing, etc.
│   │   └── ace-core/               # ACE-CORE regression fixes
│   └── moltenvk/                   # MoltenVK patches
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   └── Models.swift
│   ├── Tests/
│   ├── Resources/
│   ├── Package.swift
│   └── build-app.sh
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver.app
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Game launcher
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules for distribution
│   ├── apply-modules.sh            # Apply modules to CrossOver
│   ├── 01-capture-failure.sh       # Debug log capture
│   └── README.md
├── tests/
│   └── test-msync-waitall.py       # MSync test
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md
└── README.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                     CrossOver_Endfield_Patch.app                │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              Contents/SharedSupport/CrossOver             │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│  │  │ lib/wine/   │  │ lib64/wine/ │  │ lib64/apple_gpt/│   │  │
│  │  │ x86_64-     │  │ x86_64-     │  │ D3DMetal 4      │   │  │
│  │  │ windows/    │  │ windows/    │  │ (GPTK4, opt)    │   │  │
│  │  │ kernel32.dll│  │ ntoskrnl.exe│  │                 │   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────────┘   │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ lib/wine/x86_64-unix/ntdll.so  ← PATCHED MODULES   │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Arknights Endfield Bottle                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  drive_c/                                                 │  │
│  │  ├── Program Files/GRYPHLINK/games/Arknights Endfield/   │  │
│  │  │   ├── Endfield.exe          (Unity IL2CPP, 64-bit)    │  │
│  │  │   ├── EndfieldBase.dll      (VMProtect/TenProtect)    │  │
│  │  │   └── unityplayer.dll       (Unity engine)            │  │
│  │  ├── Windows/System32/                                    │  │
│  │  │   ├── d3d11.dll            (wined3d - NOT USED)       │  │
│  │  │   └── dxgi.dll             (wined3d - NOT USED)       │  │
│  │  └── users/crossover/                                     │  │
│  └───────────────────────────────────────────────────────────┘  │
│  cxbottle.conf: CX_GRAPHICS_BACKEND=dxmt, WINEMSYNC=1          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Runtime Execution                          │
│  Endfield.exe → Rosetta 2 (x86_64→ARM64) → DXMT → Metal → GPU  │
│       │                                                         │
│       ├── ntdll.so: 0F 1F NOP skip, mov cr3 → PRIV_INSTR       │
│       ├── kernel32.dll: KiUser*Dispatcher → int3 stub          │
│       └── ntoskrnl.exe: 17 kernel backports for ACE            │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Patched Modules

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 backported NT kernel functions |

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# 1. Use strict mode

set -euo pipefail

# 2. Use descriptive variable names

CROSSOVER_APP="/Applications/CrossOver.app"
PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"
BUILD_DIR="${PWD}/build"

# 3. Functions for reusable logic

log_info() { echo -e "\033[1;34m[INFO]\033[0m $*"; }
log_error() { echo -e "\033[1;31m[ERROR]\033[0m $*" >&2; }
log_success() { echo -e "\033[1;32m[OK]\033[0m $*"; }

# 4. Error handling with cleanup

cleanup() {
    local exit_code=$?
    if [[ $exit_code -ne 0 ]]; then
        log_error "Script failed at line $1"
    fi
    exit $exit_code
}
trap 'cleanup $LINENO' ERR

# 5. Use arrays for command arguments

configure_args=(
    --enable-win64
    --with-vulkan
    --disable-tests
    --without-alsa

# ...

)

# 6. Quote all variables

cp "$SOURCE_FILE" "$DEST_DIR/"

# 7. Document complex logic with comments

# The rpath fix ensures cxcompatdb.so can load libgnutls from lib64/

install_name_tool -add_rpath "@loader_path/../../../lib64" "$NTDLL_PATH"
```python

### Python Scripts (`.github/scripts/`)

```python

# !/usr/bin/env python3

"""Module docstring describing purpose."""

from __future__ import annotations

import argparse
import json
import logging
import sys
from pathlib import Path
from typing import Optional

# Type hints required

def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("--input", type=Path, required=True)
    parser.add_argument("--output", type=Path, default=Path("output.json"))
    parser.add_argument("--verbose", action="store_true")
    return parser.parse_args()

def main() -> int:
    args = parse_args()
    logging.basicConfig(
        level=logging.DEBUG if args.verbose else logging.INFO,
        format="%(levelname)s: %(message)s"
    )
    
    try:

# Implementation

        return 0
    except Exception as e:
        logging.exception("Fatal error")
        return 1

if __name__ == "__main__":
    sys.exit(main())
```python

### Swift Code (`patcher-app/`)

```swift
// MARK: - PatcherEngine.swift

import Foundation
import CryptoKit

/// Core patching engine for FineWine Patcher.app
final class PatcherEngine {
    
    // MARK: - Types
    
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
                return "Bundle verification failed: \(details)"
            }
        }
    }
    
    // MARK: - Properties
    
    private let fileManager = FileManager.default
    private let processRunner = ProcessRunner()
    
    // MARK: - Public API
    
    /// Apply patches to CrossOver copy
    /// - Parameters:
    ///   - source: Path to original CrossOver.app
    ///   - destination: Path for patched copy
    ///   - progress: Progress callback (0.0-1.0)
    func patch(
        source: URL,
        destination: URL,
        progress: @escaping (Double) -> Void
    ) async throws {
        // Implementation with structured concurrency
    }
    
    // MARK: - Private Methods
    
    private func swapModules(into app: URL) throws {
        // Module swapping logic
    }
    
    private func resignBundle(_ app: URL) throws {
        // Ad-hoc re-signing with entitlement preservation
    }
}
```text

### Patch Files (`patches/`)

```diff

# Patch format: unified diff with context

# File: patches/stage1-macos/0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip.patch

From: FineWine Project <finewine@endfield-finewine.web.app>
Subject: [PATCH] ntdll: Add 0F 1F multi-byte NOP skip for Rosetta 2

Rosetta 2 incorrectly faults on multi-byte NOP instructions (0F 1F /0)
emitted by VMProtect/TenProtect. Add decoding and RIP advancement
to handle these as true no-ops.

Signed-off-by: FineWine Contributors

---
 dlls/ntdll/unix/signal_x86_64.c |

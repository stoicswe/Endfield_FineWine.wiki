# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build System](#build-system)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Release Process](#release-process)
10. [Code Review Procedures](#code-review-procedures)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for anti-cheat compatibility
- **Build scripts** to compile patched Wine modules
- **Deployment scripts** to swap modules into CrossOver.app
- **GUI Patcher App** (Swift/SwiftUI) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 `0F 1F` NOP fault fix in `signal_x86_64.c` |
| **ACE Anti-Cheat** | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof + QPC timing |
| **Graphics** | DXMT (D3D11→Metal) with `-force-d3d11`; GPTK4 optional for D3DMetal |
| **Deployment** | Surgical 3-module swap (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) + `LC_RPATH` fix |

### License Structure

| Component | License |
|-----------|---------|
| Tooling, scripts, docs, patcher UI | GPL-3.0-or-later |
| Wine patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| dw-proton patches | Retain upstream authors' rights |
| Built artifacts | Bundle LGPL-2.1 Wine modules + Apache-2.0 MoltenVK |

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
| **Disk Space** | ~5 GB | For build tree |
| **Build Time** | ~10 min (M4 10-core) | 1.5–2.5h cold on 3-vCPU CI |

### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but these help)

brew install freetype gnutls molten-vk sdl2

# Optional: for MoltenVK patching

brew install cmake python3
```python

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/opt/bison/bin:$PATH"  # bison 3.0+ must precede system bison 2.3
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$HOME/Endfield_FineWine/build"
export INSTALLROOT="$HOME/Endfield_FineWine/install"
```bash

### Verify Setup

```bash

# Check Rosetta 2

arch -x86_64 /bin/bash -c 'echo "Rosetta works"'

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Should output: 26.3.0

# Check Wine architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Should show: Mach-O 64-bit executable x86_64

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
├── docs/                           # User & developer documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   ├── mod-injection/              # Modding research (XXMI/EFMI)
│   └── project-information/        # Engineering write-ups (00-25)
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── x64/
│   │   ├── stage1-macos/           # Rosetta 2 fixes (novel)
│   │   ├── stage2-dwproton/        # Ported from dw-proton
│   │   │   ├── em-backports/       # 17 ntoskrnl.exe functions
│   │   │   ├── misc-dw/            # int3 hack, QPC timing, etc.
│   │   │   └── ace-core/           # ACE-CORE regression fixes
│   │   └── moltenvk/               # MoltenVK patches
│   └── ARM/                        # CrossOver ARM patches
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   ├── ChainBackend.swift      # Backend detection
│   │   └── ...                     # Other Swift modules
│   ├── Tests/                      # Swift unit/integration tests
│   ├── Resources/                  # Payload modules, scripts
│   ├── Package.swift               # SwiftPM manifest
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver.app
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Direct launch (unsupported)
│   ├── notproton-register.sh       # Steam/NotProton integration
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── build-fex.sh                # Build FEX for x64 emulation
│   ├── build-dxmt.sh               # Build DXMT
│   ├── 01-capture-failure.sh       # Debug capture helper
│   ├── lib/                        # Shared library functions
│   │   ├── menu-helper.sh
│   │   └── fex-pkg_resources.py
│   └── README.md
├── tests/                          # Test scripts
│   └── test-msync-waitall.py
├── build/                          # Build output (gitignored)
│   ├── wine-src/                   # CrossOver Wine source
│   ├── wine-build64/               # 64-bit build tree
│   ├── *.log                       # Build step logs
│   └── CrossOver_patched.app/      # Staged patched app
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md                 # Contribution guidelines
├── README.md                       # Project overview
└── .gitignore
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │   Source     │    │   Build      │    │   Deploy         │  │
│  │   (patches/) │───▶│   (scripts/) │───▶│   (swap script)  │  │
│  └──────────────┘    └──────────────┘    └────────┬─────────┘  │
│                                                    │            │
│  ┌──────────────┐    ┌──────────────┐             ▼            │
│  │   Patcher    │    │   Bottle     │    ┌──────────────────┐  │
│  │   App (Swift)│───▶│   Setup      │───▶│ CrossOver_Endfield│  │
│  └──────────────┘    └──────────────┘    │ _Patch.app       │  │
│                                           └────────┬─────────┘  │
│                                                    │            │
│                                           ┌────────▼─────────┐  │
│                                           │  Arknights       │  │
│                                           │  Endfield Bottle │  │
│                                           │  (Win11, DXMT,   │  │
│                                           │   MSync, DLSS)   │  │
│                                           └────────┬─────────┘  │
│                                                    │            │
│                                           ┌────────▼─────────┐  │
│                                           │  Gryphline       │  │
│                                           │  Launcher        │  │
│                                           │  (Launch with    │  │
│                                           │   DirectX 11)    │  │
│                                           └──────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```text

### Core Module Swap (Surgical Replacement)

Only **3 modules** are replaced in CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# 1. Strict mode

set -euo pipefail
IFS=$'\n\t'

# 2. Use functions for modularity

function log_info() {
    echo "[INFO] $*" >&2
}

function log_error() {
    echo "[ERROR] $*" >&2
}

# 3. Validate inputs early

function validate_crossover_version() {
    local version="$1"
    [[ "$version" == "26.3"* ]] || {
        log_error "CrossOver 26.3 required, found $version"
        return 1
    }
}

# 4. Use descriptive variable names

readonly CROSSOVER_APP="/Applications/CrossOver.app"
readonly PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"
readonly BUILD_DIR="${BUILDROOT:-$PWD/build}"

# 5. Cleanup on exit

trap 'cleanup_on_exit' EXIT
function cleanup_on_exit() {

# Restore state, kill processes, etc.

}

# 6. Prefer explicit over implicit

# Good: cp -v "$SRC" "$DST"

# Avoid: cp "$SRC" "$DST" 2>/dev/null || true

```python

### Python Scripts (`.github/scripts/`, `scripts/lib/`)

```python

# !/usr/bin/env python3

# -*- coding: utf-8 -*-

"""
Module docstring describing purpose.
"""

from __future__ import annotations
import argparse
import logging
import sys
from pathlib import Path
from typing import Optional

# Type hints required for public functions

def process_issue(issue_number: int, dry_run: bool = False) -> bool:
    """Process a GitHub issue.
    
    Args:
        issue_number: The issue to process.
        dry_run: If True, only simulate changes.
        
    Returns:
        True if successful, False otherwise.
    """
    logger = logging.getLogger(__name__)
    try:

# Implementation

        return True
    except Exception as e:
        logger.exception("Failed to process issue %d", issue_number)
        return False

def main() -> int:
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("--dry-run", action="store_true")
    parser.add_argument("issue", type=int)
    args = parser.parse_args()
    
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s [%(levelname)s] %(message)s"
    )
    
    return 0 if process_issue(args.issue, args.dry_run) else 1

if __name__ == "__main__":
    sys.exit(main())
```python

### Swift Code (`patcher-app/`)

```swift
// MARK: - Module Documentation
/// Brief description of the module's purpose.
///
/// Longer explanation if needed, including any important caveats
/// or architectural decisions.

import Foundation
import CryptoKit

// MARK: - Public Types

/// Description of what this type represents.
public struct ChainPlan: Sendable {
    public let bottle: URL
    public let backend: ChainBackend
    public let importerDir: URL
    public let d3dxIni: URL
    public let mode: Mode
    public let targetPathInBottle: String
    public let sourceFile: URL
    
    public enum Mode: Sendable {
        case path(String)      // Z:\ absolute path
        case copy(String)      // Filename next to EFMI
    }
}

// MARK: - Public Functions

/// Applies the mod chain configuration to the bottle.
/// - Parameter plan: The validated chain plan.
/// - Throws: `PatchError` if any step fails.
public func applyModChain(_ plan: ChainPlan) throws {
    // Implementation with proper error handling
    try backupOriginalFile(plan.d3dxIni)
    try editD3dxIni(plan)
    try writeStateFile(plan)
    try verifyApplication(plan)
}

// MARK: - Private Helpers

private func backupOriginalFile(_ url: URL) throws {
    let backup = url.appendingPathExtension("cxorig")
    guard !FileManager.default.fileExists(atPath: backup.path) else { return }
    try FileManager.default.copyItem(at: url, to: backup)
}
```javascript

### Patch Files (`patches/`)

```diff

# Patch header format

# Subject: [PATCH] Brief description

# Author: Name <email>

# Date: YYYY-MM-DD

# Description: Longer explanation of what and why

--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,25 @@ static LONG WINAPI segv_handler(PEXCEPTION_POINTERS ex)
     }

- /* Handle multi-byte NOP (0F 1F) faults from VMProtect/TenProtect */
- if (is_0f_1f_nop(fault_addr)) {
- RIP = skip_0f

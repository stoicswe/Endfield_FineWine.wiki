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

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Two novel Rosetta 2 signal-handling fixes** in `ntdll.so`
- **Port of dw-proton anti-cheat patches** (17 `ntoskrnl.exe` backports, int3 dispatcher spoof, QPC timing)
- **Surgical module swap** (only 3 Wine modules replaced)
- **Graphics translation** via DXMT/D3DMetal with optional GPTK4
- **Patcher.app** GUI for automated deployment

### Key Technical Achievements

| Component | Description |
|-----------|-------------|
| **Rosetta Fix 1** | Decodes & skips multi-byte `0F 1F` NOP faults from VMProtect |
| **Rosetta Fix 2** | Delivers `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3` (ACE anti-VM probe) |
| **ACE Port** | 17 kernel backports + `KiUser*Dispatcher` int3 spoof + QPC timing |
| **Module Swap** | Only `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` replaced |
| **RPATH Fix** | `@loader_path/../../../lib64` injected for D3DMetal loading |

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
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Build Time** | ~10 min (M4 10-core) | 1.5–2.5h cold on 3-vCPU CI |

### Initial Setup

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# 5. Verify bison version (must be ≥3.0 and first on PATH)

which bison  # Should be /opt/homebrew/bin/bison, NOT /usr/bin/bison
bison --version

# 6. Clone repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Environment Variables

```bash

# Optional: Force plain log output (no TUI dashboard)

export NO_UI=1

# Optional: CrossOver version pinning

export CROSSOVER_VERSION=26.3

# Optional: Parallel build jobs

export MAKEFLAGS="-j$(sysctl -n hw.ncpu)"
```bash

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
├── docs/                           # Documentation (this file + user guides)
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   ├── project-information/        # Engineering deep-dives
│   │   ├── 00-EXECUTIVE-SUMMARY.md
│   │   ├── 01-ace-anticheat-and-endfield.md
│   │   ├── 02-dwproton-ace-patches.md
│   │   ├── 03-crossover-wine-architecture.md
│   │   ├── 04-building-crossover-wine.md
│   │   ├── 05-swapping-into-crossover.md
│   │   ├── 06-graphics-and-gptk.md
│   │   ├── 07-rosetta-and-windows-spoofing.md
│   │   ├── 08-risks-unknowns-open-questions.md
│   │   ├── 09-implementation-roadmap.md
│   │   ├── 10-milestone-1-results.md
│   │   ├── 11-linux-vs-macos-comparison.md
│   │   ├── 12-stage1-protector-fault.md
│   │   ├── 13-working-solution.md
│   │   ├── 14-ace-core-regression.md
│   │   ├── 15-launcher-qtwebengine-crash.md
│   │   ├── 16-launcher-black-margin.md
│   │   ├── 17-arm-logo-freeze.md
│   │   ├── 18-d3dmetal-glue-mismatch.md
│   │   ├── 19-arm-wine-11.21.md
│   │   ├── 20-finewine-runtime-spike.md
│   │   ├── 21-metal4-and-ray-tracing.md
│   │   ├── 22-performance.md
│   │   ├── 23-behaving-like-a-mac-game.md
│   │   ├── 24-steam-stand-in-for-hoyoverse.md
│   │   ├── 25-32-bit-programs-and-installers.md
│   │   └── references.md
│   └── mod-injection/              # Mod loading research
│       ├── README.md
│       ├── 01-xxmi-efmi-mod-loading.md
│       ├── 02-wine-dll-loading-and-mod-dlls.md
│       ├── 03-crossover-backend-landscape.md
│       ├── 04-dwproton-and-related-patches.md
│       ├── 05-known-issues-and-references.md
│       ├── 06-experiment-plan.md
│       ├── 07-load-ordering-and-chaining.md
│       └── 08-patcher-integration-plan.md
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ContentView.swift
│   │       ├── ModChain.swift
│   │       └── ...
│   ├── Tests/
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   ├── Resources/
│   │   └── payload/                # Patched Wine modules (LGPL)
│   ├── Package.swift
│   └── README.md
├── patches/                        # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── x64/
│   │   ├── stage1-macos/           # Rosetta 2 fixes (our novel patches)
│   │   │   ├── 0001-ntdll-Skip-0F-1F-NOPs.patch
│   │   │   ├── 0002-ntdll-Privileged-instr-mov-cr3.patch
│   │   │   └── ...
│   │   ├── stage2-dwproton/        # Ported dw-proton patches
│   │   │   ├── em-backports/
│   │   │   ├── misc/
│   │   │   └── ace-core/
│   │   └── moltenvk/               # MoltenVK patches
│   └── ARM/                        # ARM64 patches (experimental)
├── scripts/                        # Build/deploy/launch scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy patched modules to CrossOver
│   ├── create-bottle.sh            # Create & configure game bottle
│   ├── launch-endfield.sh          # Direct game launch (unsupported)
│   ├── notproton-register.sh       # NotProton/Steam integration
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── build-fex.sh                # Build FEX for ARM64
│   ├── build-dxmt.sh               # Build DXMT
│   ├── 01-capture-failure.sh       # Failure capture for debugging
│   ├── lib/
│   │   ├── fex-pkg_resources.py
│   │   └── menu-helper.sh
│   └── README.md
├── tests/                          # Test scripts
│   ├── test-msync-waitall.py
│   └── runtime/                    # Runtime benchmarks
├── build/                          # Build artifacts (gitignored)
│   ├── wine-src/                   # Wine source tree
│   ├── wine-build64/               # 64-bit build output
│   └── *.log                       # Build logs
├── LICENSE                         # GPL-3.0-or-later (tooling)
├── CONTRIBUTING.md
├── README.md
└── .gitignore
```html

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"] --> Armor["VMProtect/TenProtect Armor"]
    Armor -->|0F 1F NOPs| RosettaFix1["Rosetta Fix 1: Skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3| RosettaFix2["Rosetta Fix 2: PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher| Spoof["kernel32.dll int3 spoof"]
    ACE -->|Kernel APIs| Ntoskrnl["ntoskrnl.exe 17 backports"]
    ACE -->|Timing| QPC["ntdll.so QPC wait"]
    Game --> Unity["Unity Renderer"]
    Unity -->|-force-d3d11| DXMT["DXMT (D3D11→Metal)"]
    DXMT --> Metal["Apple GPU (Metal 3/4)"]
```json

### Module Swap Architecture

Only **3 modules** are swapped into CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing, signal handling |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` RPATH for `cxcompatdb.so` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# vim: set ft=sh ts=4 sw=4 et :

# 1. Use strict mode

set -euo pipefail
IFS=$'\n\t'

# 2. Functions over inline code

log_info() { printf '\033[1;34m[INFO]\033[0m %s\n' "$*"; }
log_warn() { printf '\033[1;33m[WARN]\033[0m %s\n' "$*" >&2; }
log_error() { printf '\033[1;31m[ERROR]\033[0m %s\n' "$*" >&2; }

# 3. Validate inputs early

validate_crossover_version() {
    local version="$1"
    [[ "$version" =~ ^26\.3(\.[0-9]+)?$ ]] || {
        log_error "CrossOver must be 26.3.x, got: $version"
        return 1
    }
}

# 4. Use descriptive variable names

readonly CROSSOVER_APP="/Applications/CrossOver.app"
readonly PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"
readonly BUILD_DIR="${PWD}/build"

# 5. Cleanup on exit

cleanup() {
    local exit_code=$?
    [[ -n "${TMPDIR:-}" ]] && rm -rf "${TMPDIR}"
    exit $exit_code
}
trap cleanup EXIT INT TERM
```python

### Python Scripts (`.github/scripts/`, `scripts/`)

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

# Type hints required

def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("--verbose", "-v", action="count", default=0)
    parser.add_argument("input", type=Path, help="Input file")
    return parser.parse_args()

def main() -> int:
    args = parse_args()
    logging.basicConfig(
        level=logging.DEBUG if args.verbose else logging.INFO,
        format="%(levelname)s: %(message)s"
    )

# Implementation

    return 0

if __name__ == "__main__":
    sys.exit(main())
```text

### Swift Code (`patcher-app/`)

```swift
// MARK: - Module Documentation
/// Brief description of the type's purpose.
///
/// Longer explanation if needed, including any invariants or
/// thread-safety guarantees.

import Foundation
import CryptoKit

// Use structs for value types, classes for reference semantics
struct ChainPlan: Codable, Equatable {
    let bottle: URL
    let backend: ChainBackend
    let importerDir: URL
    let d3dxIni: URL
    let mode: Mode
    let targetPathInBottle: String
    let sourceFile: URL
    
    enum Mode: String, Codable { case path, copy }
}

// Errors conform to LocalizedError for user-facing messages
enum PatchError: LocalizedError {
    case bottleNotFound(String)
    case backendUnsupported(String)
    case codesignFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .bottleNotFound(let name): return "Bottle '\(name)' not found"
        case .backendUnsupported(let b): return "Backend '\(b)' not supported"
        case .codesignFailed(let msg): return "Code signing failed: \(msg)"
        }
    }
}

// Async/await for I/O operations
final class PatcherEngine {
    func applyModChain(plan: ChainPlan) async throws {
        // Implementation with structured concurrency
    }
}
```python

### Patch Files (`patches/`)

- **Format**: Unified diff (`diff -u`)
- **Naming**: `NNNN-component-Description.patch` (4-digit sequence)
- **Headers**: Include `Subject:`, `Author:`, `Date:` in commit message style
- **Scope**: One logical change per patch
- **Testing**: Must apply cleanly with `git apply --check`

```diff
Subject: [PATCH 1/2] ntdll: Skip 0F

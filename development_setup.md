# Endfield_FineWine — Developer Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Build and Release Processes](#build-and-release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Code Review Procedures](#code-review-procedures)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools and Resources](#development-tools-and-resources)

---

## Overview

Endfield_FineWine provides compatibility patches that enable **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project ports anti-cheat (ACE) compatibility fixes from dw-proton and adds novel Rosetta 2 signal handling corrections.

**Key Technologies:**
- Wine / CrossOver 26.3 (Wine 11.0 base)
- Apple Silicon (ARM64) via Rosetta 2 (x86_64 translation)
- Swift (patcher GUI), Shell (build scripts), Python (CI/CD scripts)
- D3DMetal / DXMT / DXVK graphics backends
- MoltenVK for Vulkan→Metal translation

**Repository:** [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel Macs are not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **Git** | Latest | For cloning and patch management |
| **Disk Space** | ~5 GB | For the full build tree |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison          # Must be >= 3.0 (ahead of system bison 2.3)
brew install flex
brew install pkg-config
brew install meson
brew install mingw-w64

# Runtime libraries

brew install freetype
brew install gnutls
brew install molten-vk
brew install sdl2

# For DXVK/MoltenVK builds

brew install glslang
```bash

### Environment Configuration

```bash

# Set up PATH (ensure Homebrew tools take precedence)

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"

# Verify bison version

which bison
bison --version    # Must show >= 3.0

# Verify Xcode CLT

xcode-select -p    # Should point to a valid CLT path
```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive

# Verify branch and clean state

git status
git branch
```bash

### Build Tools Verification

```bash

# Verify compiler

clang --version
clang++ --version

# Verify build tools

make --version
pkg-config --version
meson --version

# Verify Wine build prerequisites

which wine   # Should not find system wine
```text

---

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── .github/
│   ├── workflows/              # GitHub Actions CI/CD workflows
│   ├── scripts/                # CI/CD helper scripts
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── generate-release-notes.py
├── patcher-app/                # FineWine Patcher.app (Swift GUI)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ContentView.swift
│   │   │   └── ModChain.swift
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   ├── Tests/
│   └── README.md
├── patches/                    # Wine patch inventory
│   ├── x64/
│   │   ├── stage1-macos/      # Rosetta 2 fixes
│   │   └── stage2-dwproton/   # dw-proton ACE patches
│   │       └── ace-core/      # ACE-CORE driver patches
│   └── README.md
├── scripts/                    # Build, deploy, and utility scripts
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy into CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Direct game launcher
│   ├── build-moltenvk.sh      # Build patched MoltenVK
│   ├── package.sh             # Package artifacts
│   ├── apply-modules.sh       # Apply module swaps
│   ├── notproton-register.sh  # Steam/NotProton integration
│   ├── 01-capture-failure.sh  # Failure log capture
│   └── lib/                   # Shared script libraries
│       └── menu-helper.sh
├── docs/                       # Documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── notproton.md
│   └── project-information/
├── mod-injection/              # Modding research (EFMI/XXMI)
├── build/                      # Build artifacts and logs
├── LICENSE
├── CONTRIBUTING.md
├── README.md
└── CREDITS.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    CrossOver_Endfield_Patch.app              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Contents/SharedSupport/CrossOver/                    │  │
│  │  ├── bin/          # Wine loader, wineserver         │  │
│  │  ├── lib/wine/     # 32-bit PE libraries            │  │
│  │  ├── lib64/wine/   # 64-bit PE libraries            │  │
│  │  │   └── apple_gptk/ # D3DMetal/GPTK payload         │  │
│  │  ├── lib64/        # macOS dylibs (MoltenVK, etc.)   │  │
│  │  └── etc/          # Configuration                   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│               Swapped Modules (3 core modules)               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  ntdll.so      → Rosetta fixes + QPC timing          │  │
│  │  kernel32.dll  → KiUser*Dispatcher int3 spoof        │  │
│  │  ntoskrnl.exe  → 17 NT kernel backports + ACE-CORE  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Game Bottle (Arknights Endfield)          │
│  • Windows 11 64-bit, D3DMetal backend, MSync enabled       │
│  • Gryphline launcher → Endfield.exe (Unity IL2CPP)         │
│  • ACE anti-cheat → D3DMetal/DXMT → Metal                  │
└─────────────────────────────────────────────────────────────┘
```bash

### Key Components

| Component | Language | Purpose |
|---|---|---|
| `scripts/build-wine.sh` | Bash | Build patched Wine from CrossOver source |
| `scripts/swap-into-crossover.sh` | Bash | Deploy patched modules into CrossOver.app |
| `scripts/create-bottle.sh` | Bash | Create game bottle with correct settings |
| `patcher-app/` | Swift | GUI patcher application |
| `.github/scripts/*.py` | Python | CI/CD automation |
| `patches/x64/stage1-macos/` | Diff patches | Rosetta 2 NOP and privileged instruction fixes |
| `patches/x64/stage2-dwproton/` | Diff patches | dw-proton ACE anti-cheat patches |
| `patches/x64/stage2-dwproton/ace-core/` | Diff patches | ACE-CORE driver regression fixes |

---

## Coding Standards and Guidelines

### Shell Scripting Standards

All build and deployment scripts follow these conventions:

```bash

# !/usr/bin/env bash

# Strict mode: exit on error, undefined variables, and pipe failures

set -euo pipefail

# Use project-relative paths

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

# Logging with timestamps

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

# Error handling with context

error_exit() {
    log "ERROR: $*" >&2
    exit 1
}

# Verify prerequisites before proceeding

verify_prerequisites() {
    command -v clang >/dev/null 2>&1 || error_exit "clang is required"
    command -v make >/dev/null 2>&1 || error_exit "make is required"
}
```python

**Shell Script Conventions:**
- Always use `#!/usr/bin/env bash` shebang
- Enable `set -euo pipefail` for safety
- Use functions for logical blocks
- Log with timestamps and severity levels
- Validate inputs and prerequisites
- Support `--help` and dry-run modes where appropriate
- Write full logs to `build/<step>.log` files

### Swift Standards (Patcher App)

```swift
import Foundation

// Use SwiftPM for building
// Package.swift should target macOS 13+

struct PatcherEngine {
    // Use result types, not error throwing
    enum PatchError: Error {
        case invalidSource(String)
        case swapFailed(String)
        case codeSigningFailed(String)
    }
    
    // Async operations on main actor where UI is involved
    @MainActor
    func applyPatch() async -> Result<String, PatchError> {
        // ...
    }
}
```javascript

**Swift Conventions:**
- Target macOS 13.0+ (Sequoia)
- Use Swift Concurrency (`async`/`await`, `Task`)
- Prefer `Result<T, Error>` for fallible operations
- Use `@MainActor` for UI updates
- Follow Apple's API design guidelines (lowerCamelCase for variables, Action verbs for functions)
- Include unit tests in `patcher-app/Tests/`

### Python Standards (CI/CD Scripts)

```python

# !/usr/bin/env python3

"""
CI/CD helper script for GitHub Actions.
Follows PEP 8 and uses type hints.
"""
from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path
from typing import Any

def main() -> int:
    parser = argparse.ArgumentParser(description="Generate wiki documentation")
    parser.add_argument("--repo-path", type=Path, required=True)
    args = parser.parse_args()
    
    try:

# Implementation

        return 0
    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        return 1

if __name__ == "__main__":
    sys.exit(main())
```python

**Python Conventions:**
- Python 3.10+ with type hints
- PEP 8 compliance
- Use `argparse` for CLI arguments
- Type-annotated functions
- Descriptive docstrings
- Handle errors gracefully with exit codes

### Patch File Conventions

Wine patches follow upstream conventions:

```diff
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -1234,6 +1234,12 @@ static BOOL handle_cet_nop(void *addr)
     case 0x1E: /* CET shadow stack NOP */
         /* ... existing handling ... */
         break;
- case 0x1F: /* Multi-byte NOP (0F 1F) */
- /* VMProtect emits 0F 1F NOPs pervasively;
- * Rosetta 2 raises illegal instruction on them.
- * Decode and skip past the instruction. */
- /* ... decode modrm, SIB, displacement ... */
- break;
     default:
         return FALSE;
 }
```text

**Patch Conventions:**
- Patches must apply cleanly to the target Wine version
- Include descriptive commit messages
- Reference upstream issues/PRs where applicable
- Keep patches minimal and surgical
- Document the "why" in comments, not just the "what"

---

## Build and Release Processes

### Building the Patched Wine

The build process follows a strict sequence:

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step for debugging

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches (stage1 + stage2)
./scripts/build-wine.sh configure  # Configure 64-bit-only build
./scripts/build-wine.sh build      # Compile with make
```yaml

**Build Requirements:**
- CrossOver 26.3 source tarball (~142 MB)
- All patches must apply cleanly
- 64-bit-only build (no `win32on64` needed for Endfield)
- Build output: `build/wine-build64/dlls/`

### Build Environment

```bash

# Environment variables for build

export PATH="/opt/homebrew/bin:$PATH"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export NO_UI=1  # Disable TUI for CI/automated builds
```bash

### Swapping Modules into CrossOver

```bash

# Deploy patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh

# With GPTK4 (optional)

GPTK_DIR="/Volumes/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```text

**What the swap does:**
1. Copies `/Applications/CrossOver.app` to staging
2. Swaps 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so`
4. Changes bundle ID to `com.codeweavers.CrossOvEF`
5. Re-seals with ad-hoc signature
6. Installs as `/Applications/CrossOver_Endfield_Patch.app`

### Creating the Game Bottle

```bash

# Create bottle with optimal settings

./scripts/create-bottle.sh

# Re-apply settings to existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Custom settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
METAL_HUD=1 ./scripts/create-bottle.sh
```yaml

**Bottle Configuration:**
- Windows 11 64-bit
- Graphics backend: `d3dmetal` (or `dxmt`)
- DLSS (MetalFX): enabled
- MSync: enabled
- Bottle name: `Arknights Endfield`

### Release Process

```bash

# Build release artifacts

./scripts/build-wine.sh all
./scripts/package.sh

# Create GitHub release (via CI or manually)

# Tags follow semantic versioning: v1.2.3

git

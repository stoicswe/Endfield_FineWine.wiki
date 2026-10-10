# Endfield_FineWine — Development Documentation

> Comprehensive developer guide for building, modifying, and contributing to the Endfield_FineWine project. This document covers environment setup, coding standards, architecture, CI/CD, contribution guidelines, debugging, build/release processes, code review, and tools.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [CI/CD Pipeline](#4-ci--cd-pipeline)
5. [Contribution Guidelines](#5-contribution-guidelines)
6. [Debugging and Troubleshooting](#6-debugging-and-troubleshooting)
7. [Build and Release Processes](#7-build-and-release-processes)
8. [Code Review Procedures](#8-code-review-procedures)
9. [Development Tools and Links](#9-development-tools-and-links)

---

## 1. Development Environment Setup

### 1.1 Hardware Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel Macs are not supported** |
| **Recommended** | M4 Pro / M3 Pro / M4 Max with 24 GB+ unified memory |
| **Minimum** | Base M1/M2/M3/M4 with 16 GB (playable but memory-limited) |
| **Disk Space** | ~5 GB for the build tree |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is OFF-LIMITS** — no active cooling leads to severe thermal throttling |

### 1.2 Software Requirements

```bash

# macOS version

macOS 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5

# Rosetta 2 (required — the patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# CrossOver (must be 26.3 specifically — the swapped modules must match the build's Wine 11.0 ABI)

# Licensed copy from https://www.codeweavers.com/crossover

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

# https://brew.sh

```bash

### 1.3 Build Dependencies

Install the following via Homebrew before building:

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install git make
```bash

> **⚠️ Critical:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 1.4 Environment Configuration

The build runs under Rosetta 2 (x86_64 host). The following environment variables are used during the build:

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 1.5 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Optional: configure git for the Wine submodule

git submodule update --init
```python

---

## 2. Coding Standards and Guidelines

### 2.1 Python (`.github/scripts/`)

The project uses Python for CI/CD automation scripts. Follow PEP 8 with these additions:

```python

# Standard header for all Python scripts

# !/usr/bin/env python3

"""
<Script name> — <one-line description>

Author: <author>
License: MIT (see LICENSE)
"""
import sys
from pathlib import Path

# Use type hints for public functions

def generate_wiki(output_path: Path) -> int:
    """Generate wiki documentation from markdown sources.

    Args:
        output_path: Destination directory for generated wiki pages.

    Returns:
        Number of pages generated.
    """
    ...
```python

**Guidelines:**
- Target Python 3.9+ (compatible with GitHub Actions runners)
- Use `pathlib.Path` for filesystem operations (no bare string paths)
- Prefer `argparse` over `sys.argv` for CLI scripts
- All public functions must have docstrings with Args/Returns
- Use `#!/usr/bin/env python3` shebang and make scripts executable
- Maximum line length: 100 characters
- Use `flake8` for linting (configuration in `setup.cfg` or `.flake8`)

### 2.2 Shell Scripts (`scripts/`)

All shell scripts must follow POSIX shell best practices:

```bash

# !/usr/bin/env bash

# scripts/build-wine.sh — Build the patched Wine from source

#

# Usage:

# ./scripts/build-wine.sh deps       # Install Homebrew dependencies

# ./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source

# ./scripts/build-wine.sh apply      # Apply all patches

# ./scripts/build-wine.sh configure  # Configure the build

# ./scripts/build-wine.sh build      # Compile

# ./scripts/build-wine.sh all        # All of the above

set -euo pipefail

# --- Configuration -----------------------------------------------------------

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
BUILD_DIR="$REPO_ROOT/build"

# --- Functions ----------------------------------------------------------------

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >&2
}

die() {
    log "ERROR: $*"
    exit 1
}

# --- Main ---------------------------------------------------------------------

main() {
    local phase="${1:-all}"
    case "$phase" in
        deps)      install_deps ;;
        fetch)     fetch_source ;;
        apply)     apply_patches ;;
        configure) configure_build ;;
        build)     compile_wine ;;
        all)       install_deps && fetch_source && apply_patches && configure_build && compile_wine ;;
        *)         die "Unknown phase: $phase" ;;
    esac
}

main "$@"
```python

**Guidelines:**
- Always use `#!/usr/bin/env bash` shebang
- `set -euo pipefail` at the top of every script
- Use `SCRIPT_DIR` and `REPO_ROOT` patterns for path resolution
- Functions use `snake_case` naming
- Use `log()` for all output to stderr; reserve stdout for machine-readable output
- Validate all inputs; call `die()` on errors
- Never use `rm -rf` on variables without first verifying they are non-empty
- Use `mktemp` for temporary files and clean up with `trap`

### 2.3 Swift (`patcher-app/`)

The GUI patcher app uses Swift Package Manager. Follow Swift API Design Guidelines:

```swift
import Foundation

/// Engine that orchestrates the CrossOver patching workflow.
final class PatcherEngine {
    // MARK: - Properties
    
    private let fileManager: FileManager
    private var progress: Double = 0.0
    
    // MARK: - Initialization
    
    init(fileManager: FileManager = .default) {
        self.fileManager = fileManager
    }
    
    // MARK: - Public API
    
    /// Patches a CrossOver copy with the FineWine Wine modules.
    /// - Parameters:
    ///   - sourceURL: URL of the original CrossOver.app
    ///   - destinationURL: URL for the patched output
    /// - Throws: `PatchError` if any step fails
    func patch(source: URL, destination: URL) throws {
        do {
            try copyCrossOver(source: source, to: destination)
            try swapModules(into: destination)
            try resealBundle(at: destination)
            try verifyPatchedApp(at: destination)
        } catch {
            throw PatchError.patchFailed(error.localizedDescription)
        }
    }
}

// MARK: - Error Types

enum PatchError: Error, LocalizedError {
    case copyFailed(String)
    case moduleSwapFailed(String)
    case codeSigningFailed(String)
    case verificationFailed(String)
    case patchFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .copyFailed(let msg): return "Copy failed: \(msg)"
        case .moduleSwapFailed(let msg): return "Module swap failed: \(msg)"
        case .codeSigningFailed(let msg): return "Code signing failed: \(msg)"
        case .verificationFailed(let msg): return "Verification failed: \(msg)"
        case .patchFailed(let msg): return "Patch failed: \(msg)"
        }
    }
}
```javascript

**Guidelines:**
- Use SwiftPM (`Package.swift`)
- Prefer `let` over `var` where possible
- Use `do/try/catch` for error handling
- Mark internal APIs with `private` or `fileprivate`
- Use `MARK: -` comments to organize code
- All public APIs must have documentation comments
- Use `URL` types for filesystem paths (never `String`)

### 2.4 Wine Patches (`patches/`)

Wine patches are C code applied via `git apply`. Each patch must:

1. Be self-contained and minimal
2. Include a descriptive commit message
3. Target a specific file and function
4. Be compatible with the Wine 11.0 codebase
5. Include `#ifdef` guards for architecture-specific code

```c
/* Example: Rosetta 2 NOP skip fix
- In dlls/ntdll/unix/signal_x86_64.c, handle_cet_nop():
- When Rosetta 2 raises an illegal-instruction fault on a multi-byte
- 0F 1F NOP, decode the instruction length and advance RIP past it.
 */
static BOOL handle_cet_nop( CONTEXT *context, BOOL *handled )
{
    ...
    case 0x1F:  /* 0F 1F multi-byte NOP */
    {
        /* Decode mod/rm, SIB, displacement to compute instruction length */
        BYTE modrm = ...;
        ...
        context->Rip += instruction_length;
        *handled = TRUE;
        return TRUE;
    }
    ...
}
```javascript

**Guidelines:**
- Use K&R brace style (opening brace on same line)
- Use 4-space indentation (tabs for Makefiles)
- Prefix static functions with `static`
- Use `FIXME` for known issues, `TODO` for future work
- Keep patches minimal — only change what is necessary
- Document the "why" in comments, not the "what"

### 2.5 Documentation Standards

All documentation follows these conventions:

- **Confidence tags:** `[confidence: high/medium/low]` on claims where accuracy matters
- **⚠️ VERIFIER CAUTION:** Marks where adversarial review corrected or refuted original findings
- **Code blocks:** Use fenced code blocks with language identifiers
- **Diagrams:** Use Mermaid for flowcharts and architecture diagrams
- **Tables:** Use GitHub-flavored markdown tables
- **Callouts:** Use `> [!NOTE]`, `> [!WARNING]`, `> [!IMPORTANT]` for callout blocks

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD helper scripts (Python)
│   │   ├── generate-wiki.py       # Generates project wiki from docs/
│   │   └── generate-release-notes.py  # Generates release notes from commits
│   └── workflows/
│       ├── build.yml               # Main build workflow
│       ├── nightly.yml             # Nightly build & release
│       └── update-wiki.yml         # Wiki documentation generator
├── docs/                          # User-facing documentation
│   ├── installation.md             # Full setup guide
│   ├── graphics-performance.md     # Graphics backend guide
│   ├── troubleshooting.md          # Common failures & fixes
│   ├── performance.md              # Hardware benchmarks
│   ├── 14-performance-on-16gb-macs.md  # Memory-constrained guide
│   ├── technical.md                # Architecture deep-dive
│   ├── mod-injection/              # Modding research (separate sub-package)
│   │   ├── README.md
│   │   ├── 01-xxmi-efmi-mod-loading.md
│   │   ├── 02-wine-dll-loading-and-mod-dlls.md
│   │   ├── 03-crossover-backend-landscape.md
│   │   ├── 04-dwproton-and-related-patches.md
│   │   ├── 05-known-issues-and-references.md
│   │   ├── 06-experiment-plan.md
│   │   ├── 07-load-ordering-and-chaining.md
│   │   └── 08-patcher-integration-plan.md
│   └── project-information/        # Engineering research docs
│       ├── README.md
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
│       └── 13-working-solution.md
├── patches/                       # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                  # Patch inventory & licensing
│   ├── stage1-macos/              # Our original Rosetta 2 fixes
│   └── stage2-dwproton/           # dw-proton ACE patches (ported)
├── scripts/                       # Build, deploy & utility scripts
│   ├── build-wine.sh              # Build the patched Wine
│   ├── swap-into-crossover.sh     # Deploy into CrossOver
│   ├── create-bottle.sh           # Create the game bottle
│   ├── launch-endfield.sh         # Launch the game
│   ├── build-moltenvk.sh          # Build patched MoltenVK
│   ├── package.sh                 # Package release artifacts
│   ├── apply-modules.sh           # Apply module swaps
│   └── 01-capture-failure.sh      # Capture debug logs
├── patcher-app/                   # FineWine Patcher.app (Swift GUI)
│   ├── README.md
│   ├── Package.swift
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ContentView.swift
│   │       └── ModChain.swift
│   └── Tests/
│       └── Fine

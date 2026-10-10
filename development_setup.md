# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [CI/CD Pipeline](#cicd-pipeline)
5. [Contribution Guidelines](#contribution-guidelines)
6. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
7. [Build and Release Processes](#build-and-release-processes)
8. [Code Review Procedures](#code-review-procedures)
9. [Development Tools and Links](#development-tools-and-links)

---

## Development Environment Setup

### Prerequisites

Endfield_FineWine targets **Apple Silicon (M-series)** Macs. The development environment must match the target architecture.

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 | Licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon at `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For the full build tree |
| **Build Time** | ~20–60 min | On a 10-core M4; longer on fewer cores |

### Toolchain Installation

```bash

# 1. Install Rosetta 2 (if not already present)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies via Homebrew

brew install bison flex pkg-config meson mingw-w64

# 5. Verify bison version (must be ≥ 3.0; macOS ships 2.3)

which bison

# Must NOT return /usr/bin/bison

```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Configure git

git config user.name "Your Name"
git config user.email "your.email@example.com"

# Install pre-commit hooks (if configured)

# ./scripts/install-hooks.sh

```bash

### Environment Variables

The build scripts rely on several environment variables. Set them in your shell profile or a `.env` file:

```bash

# Build configuration

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"

# CrossOver paths

export CX_APP="/Applications/CrossOver.app"
export CX_ROOT="$CX_APP/Contents/SharedSupport/CrossOver"

# GPTK4 (optional, for graphics performance)

# export GPTK_DIR="/Volumes/<GPTK-volume>/redist/lib/external"

# Debug control

# export DEBUG=1          # Full debug logging

# export DEBUG=light      # Errors only

```bash

### IDE and Editor Configuration

The project follows standard macOS development conventions. Recommended editors:

- **VS Code** with the following extensions:
  - Markdown All Parsers (for documentation)
  - ShellCheck (for shell scripts)
  - SwiftLint (for `patcher-app/`)
  - GitLens (for git history)
- **Xcode** for the `patcher-app/` Swift project

---

## Coding Standards and Guidelines

### Shell Scripts (`scripts/`)

All shell scripts must follow these conventions:

```bash

# !/usr/bin/env bash

# scripts/example.sh — Description of what this script does

#

# Usage: ./scripts/example.sh [command]

# all       — Full build pipeline

# deps      — Install dependencies only

# fetch     — Download source only

set -euo pipefail

# --- Configuration -----------------------------------------------------------

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

# --- Functions ----------------------------------------------------------------

log()  { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"; }
die()  { log "ERROR: $*" >&2; exit 1; }

# --- Main ---------------------------------------------------------------------

main() {
    local command="${1:-all}"
    case "$command" in
        all)    build_deps; build_fetch; build_apply; build_configure; build_build ;;
        deps)   build_deps ;;
        fetch)  build_fetch ;;
        *)      die "Unknown command: $command"; exit 1 ;;
    esac
}

main "$@"
```python

**Rules:**
- Always use `set -euo pipefail`
- Always resolve script directory with `$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)`
- Use `log()` and `die()` helper functions for consistent output
- Validate inputs and provide clear error messages
- Use `readonly` for constants that should not change
- Prefer `$(...)` over backticks for command substitution
- Use `[[ ]]` for conditional tests (bash-specific)
- Quote all variable expansions

### Swift (`patcher-app/`)

The patcher app follows Swift concurrency and safety conventions:

```swift
import Foundation

/// Represents a phase of the patching process.
enum PatchPhase: String, CaseIterable {
    case validate
    case swap
    case sign
    case verify
    
    var description: String {
        switch self {
        case .validate: return "Validating source"
        case .swap: return "Swapping modules"
        case .sign: return "Code signing"
        case .verify: return "Verifying bundle"
        }
    }
}

/// Engine that orchestrates the patching pipeline.
final class PatcherEngine {
    private let fileManager = FileManager.default
    private var phases: [PatchPhase] = []
    
    /// Runs the full patch pipeline.
    /// - Parameters:
    ///   - source: Path to the source CrossOver app.
    ///   - destination: Path for the patched output.
    func patch(source: String, destination: String) throws {
        log("Starting patch pipeline")
        
        for phase in PatchPhase.allIterable {
            try execute(phase: phase, source: source, destination: destination)
        }
        
        log("Patch pipeline complete")
    }
    
    private func execute(phase: PatchPhase, source: String, destination: String) throws {
        log("Phase: \(phase.description)")
        switch phase {
        case .validate:
            try validate(source: source)
        case .swap:
            try swapModules(source: source, destination: destination)
        case .sign:
            try signBundle(at: destination)
        case .verify:
            try verifyBundle(at: destination)
        }
    }
    
    private func log(_ message: String) {
        print("[PatcherEngine] \(message)")
    }
}
```json

**Rules:**
- Use `final` classes unless subclassing is explicitly needed
- Prefer `let` over `var` where possible
- Use `throw`/`do`/`catch` for error handling
- Prefer `async`/`await` over completion handlers
- Use `Sendable` types for concurrency safety
- Document all public APIs with `///` comments
- Use `// MARK: -` to organize code sections

### Python (`.github/scripts/`)

The CI/CD scripts use Python 3:

```python

# !/usr/bin/env python3

"""
generate-wiki.py — Generate wiki documentation from markdown sources.

Usage: python3 .github/scripts/generate-wiki.py [--output-dir PATH]
"""
from __future__ import annotations

import argparse
import sys
from pathlib import Path
from typing import Optional

def parse_args() -> argparse.Namespace:
    """Parse command-line arguments."""
    parser = argparse.ArgumentParser(
        description="Generate wiki documentation from markdown sources"
    )
    parser.add_argument(
        "--output-dir",
        type=Path,
        default=Path("wiki"),
        help="Output directory for generated wiki pages",
    )
    return parser.parse_args()

def generate_wiki(output_dir: Path) -> int:
    """Generate wiki pages from markdown documentation.
    
    Returns:
        Number of pages generated.
    """
    docs_dir = Path("docs")
    if not docs_dir.is_dir():
        print(f"Error: docs directory not found: {docs_dir}", file=sys.stderr)
        return 0
    
    output_dir.mkdir(parents=True, exist_ok=True)
    count = 0
    
    for md_file in sorted(docs_dir.glob("*.md")):
        if md_file.name == "README.md":
            continue

# Process markdown file

        output_file = output_dir / md_file.name
        output_file.write_text(md_file.read_text())
        count += 1
    
    return count

def main() -> None:
    """Main entry point."""
    args = parse_args()
    count = generate_wiki(args.output_dir)
    print(f"Generated {count} wiki pages in {args.output_dir}")

if __name__ == "__main__":
    main()
```python

**Rules:**
- Use `from __future__ import annotations` for modern type hints
- Use `pathlib.Path` for file operations
- Use `argparse` for CLI interfaces
- Type annotate all public functions
- Use `#!/usr/bin/env python3` shebang
- Follow PEP 8 (line length ≤ 99, spaces around operators)

### Documentation Standards

All documentation must follow these conventions:

- **Markdown** with proper heading hierarchy (`#` → `##` → `###`)
- **Confidence tags** inline: `[confidence: high/medium/low]` on claims
- **Verifier caution** markers: `⚠️ VERIFIER CAUTION` where claims were corrected
- **Code blocks** with language specifiers for syntax highlighting
- **Callout boxes** using `> [!NOTE]`, `> [!IMPORTANT]`, `> [!WARNING]`
- **Tables** for comparisons and structured data
- **Mermaid diagrams** for architecture flowcharts

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```html
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```html

**Types:**
- `feat` — A new feature
- `fix` — A bug fix
- `docs` — Documentation changes
- `chore` — Tooling, build, or dependency changes
- `refactor` — Code change that neither fixes a bug nor adds a feature
- `test` — Adding or fixing tests

**Examples:**
```text
fix: add 0F 1F NOP decode to handle_cet_nop

feat(patcher): add mod-chain EFMI support

docs: update installation guide for GPTK4
```text

---

## Project Structure and Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py  # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine build CI
│       ├── nightly.yml               # Nightly build CI
│       └── update-wiki.yml           # Wiki update CI
├── docs/                             # User guides & engineering docs
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── 13-working-solution.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   └── ... (additional research docs)
├── mod-injection/                    # Modding research sub-package
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patcher-app/                      # FineWine Patcher.app (Swift)
│   ├── README.md
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── ContentView.swift
│   │       ├── PatcherEngine.swift
│   │       └── ModChain.swift
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── patches/                          # Wine patches (LGPL)
│   ├── README.md
│   ├── stage1-macos/                 # Rosetta 2 fixes (our original work)
│   └── stage2-dwproton/              # dw-proton ACE patches
├── scripts/                          # Build, deploy, and utility scripts
│   ├── build-wine.sh                 # Build patched Wine
│   ├── swap-into-crossover.sh        # Deploy into CrossOver
│   ├── create-bottle.sh              # Create game bottle
│   ├── launch-endfield.sh            # Launch the game
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package release artifacts
│   └── ...
├── README.md                         # Project overview & quick start
├── LICENSE                           # MIT (scripts/docs), LGPL (patches)
├── CONTRIBUTING.md                   # Contribution guidelines
└── Makefile                          # Build automation
```python

### Architecture Overview

```mermaid
flowchart TD
    subgraph Build["Build Pipeline"]
        A[Dependencies] --> B[Fetch Source]
        B --> C[Apply Patches]
        C --> D[Configure]
        D --> E[Build Modules]
    end

    subgraph Deploy["Deployment"]
        E --> F[Swap into CrossOver]
        F --> G[Code Sign]
        G --> H[Verify Bundle]
    end

    subgraph Runtime["Runtime"]
        H --> I[Create Bottle]
        I --> J[Install Game]
        J --> K[Launch via Patched App]
    end

    subgraph Graphics["Graphics Pipeline"]
        K --> L["-force-d3d11"]
        L --> M[DXMT / D3DMetal]
        M --> N[Metal Framework]
        N --> O[Apple Silicon GPU]
    end

    subgraph AntiCheat["Anti-Cheat Path"]
        K --> P[VMProtect / TenProtect]
        P --> Q["Rosetta Fixes (ntdll.so)"]
        Q --> R[ACE Anti-Cheat]
        R --> S["ntoskrnl Backports"]
        S --> T["KiUser* int3 Spoof"]
    end
```javascript

### Module Responsibility Matrix

| Module | Responsibility | Location |
|---|---|---|
| `ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing | `lib/wine/x86_64-unix/ntdll.so` |
| `kernel32.dll` | KiUser*Dispatcher int3 spoof | `lib/wine/x86_64-windows/kernel32.dll` |
| `ntoskrnl.exe` | 17 NT kernel function backports | `lib/wine/x86_64-windows/ntoskrnl.exe` |
| `cxcompatdb.so` | Graphics backend selection | `lib/wine/x86_64-unix/cxcompatdb.so` |
| `D3DMetal.framework` | DirectX → Metal translation | `lib64/apple_gptk/external/` |
| `MoltenVK` | Vulkan → Metal translation | `lib64/libMoltenVK.dylib` |
| `FineWine Patcher.app` | GUI for module swap + GPTK install | `patcher

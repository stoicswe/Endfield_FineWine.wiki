# Endfield_FineWine — Development Documentation

Arknights: Endfield on Apple Silicon macOS. This repository contains two projects that share that goal:

- **FineWine (standalone)** — a menu bar app with its own Wine runtime (native ARM64 Wine, FEX for x64, DXMT, MoltenVK). No CrossOver, no Rosetta 2.
- **FineWine Patcher** — an app that patches a licensed copy of CrossOver 26.3 so the game's protection and ACE anti-cheat run on macOS.

> ⚠️ Both are provided as-is. Neither bypasses anti-cheat; they change the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Project Structure and Architecture](#project-structure-and-architecture)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Build Process](#build-process)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#ci-cd-pipeline)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Contribution Guidelines](#contribution-guidelines)
9. [Code Review Procedures](#code-review-procedures)
10. [Release Process](#release-process)
11. [Development Tools and References](#development-tools-and-references)

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is not supported |
| **macOS** | 26 or newer (FineWine standalone); 15 or newer (Patcher) | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required for Patcher | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | `xcode-select --install` | Required for builds and code signing |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon, `/opt/homebrew` |
| **CrossOver** | 26.3 (licensed) | Required for the Patcher workflow |
| **Disk space** | ~5 GB | For the Wine build tree |
| **Build time** | 20–60 minutes | Depends on machine |

### 1. Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 2. Install Homebrew Dependencies

```bash
brew install bison mingw-w64 meson pkg-config
```bash

Additional runtime libraries may be needed depending on the build target:

```bash
brew install freetype gnutls molten-vk sdl2
```bash

> ⚠️ **Bison version:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on `PATH`. Verify with `which bison` — it must not be `/usr/bin/bison`.

### 3. Environment Setup

For Wine builds (x86_64 under Rosetta 2):

```bash
export PATH="/opt/homebrew/bin:$PATH"
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

The build is intentionally **64-bit-only** and runs under `arch -x86_64` (Rosetta host). No `cx-llvm` or `win32on64` is needed because Endfield is 64-bit only.

### 4. Verify the Environment

```bash

# Check architecture

uname -m
sysctl -n machdep.cpu.brand_string

# Check Rosetta 2

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Check Xcode CLT

xcode-select -p
```sql

---

## Project Structure and Architecture

### Top-Level Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # Python automation scripts
│   │   ├── generate-wiki.py
│   │   ├── generate-release-notes.py
│   │   ├── announce-discord-release.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── validate-issue-version.py
│   └── workflows/            # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                     # User-facing guides
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   ├── graphics-performance.md
│   ├── finewine-runtime-format.md
│   └── project-information/  # Engineering write-ups (00–30)
├── finewine-app/             # FineWine standalone app
├── patcher-app/              # FineWine Patcher.app (SwiftPM)
├── patches/                  # Wine patch inventory
│   ├── x64/
│   │   ├── stage1-macos/     # Rosetta 2 fixes
│   │   └── stage2-dwproton/  # dw-proton ACE patches
│   └── ARM/
├── scripts/                  # Build, deploy, and runtime scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   └── lib/
│       ├── fex-pkg_resources.py
│       └── menu-helper.sh
├── tests/                    # Test suite
│   ├── test-msync-waitall.py
│   └── runtime/
│       ├── make-icons.py
│       └── ...
└── README.md                 # Project quick start
```text

### Architecture Overview

#### FineWine (Standalone)

A menu bar application that manages Wine prefixes, runs installed programs, and creates Mac apps for each program. Its Wine runtime is built from this repository:

- **Native ARM64 Wine** — runs ARM64 Windows programs directly
- **FEX** — translates x64 Windows code to ARM64
- **DXMT** — Direct3D 10/11 → Metal translation
- **MoltenVK** — Vulkan → Metal

#### FineWine Patcher

Patches a licensed copy of CrossOver 26.3 by surgically swapping three core Wine modules:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

#### Runtime Format (`runtime.json`)

FineWine runtimes are described by a `runtime.json` file (format version 2). Key fields:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | text | Unique name (letters, digits, `.`, `-`, `_`) |
| `name` | text | Display name |
| `version` | text | Runtime version |
| `architecture` | text | Mac-side architecture (`arm64`, `x86_64`) |
| `root` | text | Absolute path to the Wine build |
| `loader` | text | Wine loader path relative to build |
| `server` | text | Wine server path relative to build |
| `capabilities` | list | FineWine features the runtime supports |

---

## Coding Standards and Guidelines

### Python Scripts (`.github/scripts/`)

- Follow PEP 8 where practical
- Use type hints for public functions
- Include docstrings for all modules and public functions
- Scripts must be executable and have proper shebangs (`#!/usr/bin/env python3`)
- Error handling with descriptive messages and non-zero exit codes
- Logging via the `logging` module, not `print`

Example structure:

```python

# !/usr/bin/env python3

"""Generate release notes from GitHub release data."""

import logging
import sys
from pathlib import Path

logger = logging.getLogger(__name__)

def main() -> int:
    """Entry point for release notes generation."""
    try:

# implementation

        return 0
    except Exception as exc:
        logger.exception("Failed to generate release notes: %s", exc)
        return 1

if __name__ == "__main__":
    sys.exit(main())
```python

### Shell Scripts (`scripts/`)

- Use `#!/usr/bin/env bash` shebang
- Set `set -euo pipefail` for safety
- Quote all variable expansions
- Use `[[ ]]` for conditionals, not `[ ]`
- Provide `--help` or usage information for user-facing scripts
- Log to stderr; reserve stdout for machine-parseable output

Example:

```bash

# !/usr/bin/env bash

set -euo pipefail

usage() {
    echo "Usage: $0 <command> [options]"
    exit 1
}

main() {
    local cmd="${1:-}"
    shift || true
    case "$cmd" in
        all) build_all "$@" ;;
        *) usage ;;
    esac
}

main "$@"
```bash

### Swift (Patcher App)

- Follow Swift API Design Guidelines
- Use `struct` for value types, `class` only when reference semantics are needed
- Proper error handling with `throws` and `do/catch`
- Access control: mark internal implementation details as `internal` or `private`
- SwiftPM package structure with clear target separation

### C / Wine Patches (`patches/`)

- Follow Wine coding style (see Wine `README` and `STYLE` guidelines)
- Patches must apply cleanly with `git apply`
- Include descriptive commit messages
- Architecture guards (`#ifdef __x86_64__`) must be explicit and correct
- No detection-evasion patches beyond what is necessary for compatibility

### Documentation Standards

- Markdown with proper heading hierarchy (`#` → `##` → `###`)
- Code blocks with language identifiers
- Tables for comparisons and specifications
- Confidence tags for research claims: `[confidence: high/medium/low]`
- ⚠️ VERIFIER CAUTION markers for corrected or uncertain claims

### Commit Conventions

- Imperative mood: "Fix signal handling" not "Fixed signal handling"
- Scope prefix when appropriate: `patches:`, `scripts:`, `docs:`
- Reference issue numbers when applicable

---

## Build Process

### Building the Patched Wine

```bash

# One-shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

Build output lands in `build/wine-build64/`.

### Deploying into CrossOver

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set)
3. Re-seals the bundle with an ad-hoc signature
4. Verifies the bundle
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

**With GPTK4:**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

### Manual Deployment

See `docs/installation.md` section "Deploy into CrossOver — manual" for the step-by-step manual procedure, including `install_name_tool` rpath fixes and `codesign` re-sealing.

### Building the Patcher App

The FineWine Patcher is a SwiftPM application in `patcher-app/`:

```bash
cd patcher-app
swift build
swift run
```bash

### Code Signing Requirements

All swapped Mach-O files and the outer bundle must be code-signed:

```bash

# Sign individual swapped modules

codesign --force --sign - /path/to/ntdll.so

# Re-seal the outer bundle (preserves entitlements)

codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# Verify before first launch

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```html

> ⚠️ **Critical:** Do not strip the bundle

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

**Endfield_FineWine** provides patches to CrossOver's Wine to run **Arknights: Endfield** on Apple Silicon macOS. The project:

- Patches Wine's signal handling for Rosetta 2 compatibility (VMProtect/TenProtect)
- Ports `dw-proton` anti-cheat patches for ACE (Anti-Cheat Expert)
- Swaps only 3 core Wine modules into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- Provides build scripts, a GUI patcher app, and bottle automation

**Key Technologies:** Wine 11.0 (CrossOver 26.3), Rosetta 2, D3DMetal/DXMT, MoltenVK, MSync

**License:** Scripts/docs = MIT; Patches = LGPL-2.1-or-later (Wine's license)

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac Hardware** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5, 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest (Apple Silicon) | `/opt/homebrew` — [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB | For build tree |

### Homebrew Dependencies

```bash

# Core build tools

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional: for DXVK/Vulkan work

brew install glslang
```bash

> **Critical:** Ensure Homebrew's `bison` (≥3.0) is **first on PATH** — macOS ships 2.3 which fails configure.
> ```bash
> export PATH="$(brew --prefix bison)/bin:$PATH"
> ```

### Repository Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive
```bash

### CrossOver Source

The build uses CrossOver 26.3's Wine source (~142 MB):

```bash

# Downloaded automatically by build-wine.sh fetch

# Source URL: https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

```text

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/           # CI/CD automation scripts
│   │   ├── announce-discord-release.py
│   │   ├── generate-release-notes.py
│   │   ├── generate-wiki.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── validate-issue-version.py
│   └── workflows/         # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                  # Technical documentation (see docs/README.md)
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── project-information/   # Research & implementation logs
│   └── mod-injection/         # XXMI/EFMI mod research
├── patches/               # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── stage1-macos/      # Rosetta 2 signal fixes (novel)
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   ├── stage2-dwproton/   # Ported from dw-proton (Dawn Winery)
│   │   ├── em-backports/  # 17 ntoskrnl.exe functions
│   │   ├── misc/          # int3 hack, NtDelayExecution QPC, etc.
│   │   └── ace-core/      # ACE-CORE driver fixes (7 new imports + DriverInit return addr)
│   └── moltenvk/          # MoltenVK patches for Vulkan
├── patcher-app/           # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   └── Models.swift
│   ├── Tests/
│   ├── Resources/
│   ├── Package.swift
│   └── build-app.sh
├── scripts/               # Build, deploy, bottle, launch scripts
│   ├── README.md
│   ├── build-wine.sh          # Main build orchestrator
│   ├── swap-into-crossover.sh # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh       # Create/configure "Arknights Endfield" bottle
│   ├── launch-endfield.sh     # Launch game with -force-d3d11
│   ├── build-moltenvk.sh      # Build patched MoltenVK (needs full Xcode)
│   ├── package.sh             # Package modules for distribution
│   ├── apply-modules.sh       # Apply modules to CrossOver
│   ├── 01-capture-failure.sh  # Debug log capture
│   ├── diagnose-vulkan.sh
│   ├── check-telemetry-privacy.py
│   └── test-msync-waitall.py
├── tests/
│   └── test-msync-waitall.py
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    CrossOver_Endfield_Patch.app                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Contents/SharedSupport/CrossOver/                         │  │
│  │  ├── bin/wine, wineserver, wineloader                      │  │
│  │  ├── lib/wine/x86_64-unix/ntdll.so        ← PATCHED        │  │
│  │  ├── lib/wine/x86_64-windows/kernel32.dll  ← PATCHED        │  │
│  │  ├── lib/wine/x86_64-windows/ntoskrnl.exe  ← PATCHED        │  │
│  │  ├── lib64/apple_gptk/... (D3DMetal/GPTK4)                 │  │
│  │  ├── lib/dxmt/... (DXMT backend)                          │  │
│  │  └── lib/dxvk/... (DXVK backend)                          │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Bottle: ~/Library/Application Support/CrossOver/Bottles/       │
│  Arknights Endfield/                                            │
│  ├── cxbottle.conf  (CX_GRAPHICS_BACKEND=dxmt, WINEMSYNC=1)    │
│  ├── drive_c/                                                   │
│  │   ├── Program Files/GRYPHLINK/... (launcher)                │
│  │   └── Program Files/GRYPHLINK/games/Arknights Endfield/     │
│  │       └── Endfield.exe  (Unity IL2CPP, -force-d3d11)        │
│  └── dosdevices/                                                │
└─────────────────────────────────────────────────────────────────┘
```python

### Three Patched Modules

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes (0F 1F NOP skip, `mov cr3` → `PRIV_INSTRUCTION`), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUserApcDispatcher` / `KiUserCallbackDispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 backported NT kernel functions + ACE-CORE imports |

### Critical Runtime Dependency: `LC_RPATH`

`ntdll.so` must load `cxcompatdb.so` (graphics backend selector), which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The build injects:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so
```bash

Without this, D3DMetal silently fails → `80004005` device creation error.

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# SPDX-License-Identifier: MIT

set -euo pipefail
IFS=$'\n\t'

# Use descriptive variable names

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Functions over inline code

log_info() { printf '\033[1;34m[INFO]\033[0m %s\n' "$*"; }
log_error() { printf '\033[1;31m[ERROR]\033[0m %s\n' "$*" >&2; }
die() { log_error "$*"; exit 1; }

# Validate inputs early

[[ -n "${1:-}" ]] || die "Usage: $0 <arg>"

# Prefer explicit paths over relative

readonly BUILD_DIR="${PROJECT_ROOT}/build"
```python

**Standards:**
- `set -euo pipefail` at top of every script
- Functions for reusable logic
- Descriptive `readonly` variables
- Error messages to stderr, info to stdout
- ANSI colors for interactive output only (check `[ -t 1 ]`)
- ShellCheck clean (`shellcheck scripts/*.sh`)

### Python Scripts (`.github/scripts/`, `patcher-app/scripts/`)

```python

# !/usr/bin/env python3

# SPDX-License-Identifier: MIT

"""Module docstring describing purpose."""

from __future__ import annotations

import argparse
import logging
import sys
from pathlib import Path
from typing import Optional

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    datefmt="%H:%M:%S",
)
log = logging.getLogger(__name__)

def main(argv: Optional[list[str]] = None) -> int:
    parser = argparse.ArgumentParser(description="Brief description")
    parser.add_argument("--verbose", "-v", action="store_true")
    args = parser.parse_args(argv)

    if args.verbose:
        log.setLevel(logging.DEBUG)

    try:

# ... implementation

        return 0
    except Exception as e:
        log.exception("Fatal error: %s", e)
        return 1

if __name__ == "__main__":
    sys.exit(main())
```python

**Standards:**
- Type hints (`from __future__ import annotations`)
- `argparse` for CLI
- Structured logging
- Exit codes: 0 = success, 1 = error, 2 = usage error
- `black` + `ruff` formatting (configured in `pyproject.toml` if present)

### Swift (patcher-app)

```swift
// SPDX-License-Identifier: MIT
/// Brief description of the type.
final class PatcherEngine {
    // MARK: - Public API

    /// Applies the Wine module swap and re-signs the bundle.
    /// - Throws: `PatchError` with actionable message.
    func patch(source: URL, destination: URL) throws { ... }

    // MARK: - Private

    private func codesign(_ url: URL) throws { ... }
}
```json

**Standards:**
- Swift 5.9+ / SwiftPM
- `async`/`await` for I/O
- Structured errors (`enum PatchError: Error { case ... }`)
- DocC comments for public API
- `swift-format` style (4-space indent, 120 col)

### Patch Files (`patches/`)

- **Unified diff format** (`diff -u`)
- Each patch: single logical change, applies cleanly with `git apply`
- Header comment: origin, purpose, upstream reference
- LGPL-2.1-or-later header for Wine patches

```diff

# From: dw-proton commit b816be489 (dlls/kernel32/module.c)

# Purpose: int3 stub for KiUser*Dispatcher to defeat tpshell probe

# Guarded by __x86_64__ for Rosetta 2 x86_64 build

---
 a/dlls/kernel32/module.c
+++ b/dlls/kernel32/module.c
@@ -123,6 +123,24 @@ static FARPROC get_proc_address(HMODULE hModule, LPCSTR function)
+#ifdef __x86_64__
- if (needs_int3_hack() &&
- (strcmp(function, "KiUserApcDispatcher") == 0 ||
- strcmp(function, "KiUserCallbackDispatcher") == 0)) {
- FIXME("HACK: returning int3 stub instead of %s\n", function);
- return (FARPROC)&int3_stub;
- }
+#endif
```python

---

## Build & Release Processes

### Local Build (Full Pipeline)

```bash

# 1. Build patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver copy → /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# 3. Create bottle & install game

./scripts/create-bottle.sh

# Then install Gryphline launcher via CrossOver GUI

# 4. Run the game

./scripts/launch-endfield.sh
```bash

### Build Script Stages (`build-wine.sh`)

```bash
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download & git-init CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches (git apply)
./scripts/build-wine.sh configure  # 64-bit-only, arch -x86_64
./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

**Build Output:** `build/wine-build64/` — minimal 64-bit Wine tree

### Module Swap (`swap-into-crossover.sh`)

```bash

# Basic (uses stock CrossOver 26.3)

./scripts/swap-into-crossover.sh

# With GPTK4 (mount Apple's "Evaluation environment for Windows games 4.x" DMG first)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Skip GPTK, rebuild only modules

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```html

**What it does:**
1. Copies `/Applications/CrossOver.app` → staging
2. Backs up original modules (`.cxorig`)
3

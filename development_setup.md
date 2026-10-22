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

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for anti-cheat compatibility
- **Scripts** for building, deploying, and managing the patched environment
- **Documentation** for the complete engineering solution
- **FineWine Patcher.app** - A GUI tool for automated setup

### Key Technical Achievements

- Two novel Rosetta 2 CPU bug fixes in `signal_x86_64.c`
- Port of Linux `dw-proton` anti-cheat patches (17 `ntoskrnl.exe` backports)
- Surgical module swap architecture (only 3 Wine modules replaced)
- Graphics translation via DXMT/D3DMetal with DLSS/FSR support

### License Structure

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, README) | MIT |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| `stage2-dwproton/` patches | Retain upstream authors' rights (Dawn Winery) |
| Built artifacts (Patcher.app) | Bundle LGPL-2.1-or-later Wine modules + Apache-2.0 MoltenVK |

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
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Build Time** | ~10 min (M4 10-core) | 1.5–2.5h cold on 3-vCPU CI runner |

### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional but recommended

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

### Environment Configuration

```bash

# Set up build environment (from scripts/build-wine.sh)

export PATH="/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Verify bison version (must be ≥3.0, not system 2.3)

which bison  # Should be /opt/homebrew/bin/bison
bison --version
```bash

### Repository Setup

```bash

# Clone your fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive
```text

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── announce-discord-release.py
│   │   ├── generate-release-notes.py
│   │   ├── generate-wiki.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── validate-issue-version.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # Comprehensive documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── mod-injection/              # Modding research (XXMI/EFMI)
│   └── project-information/        # Engineering write-ups
├── patches/                        # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── stage1-macos/               # Rosetta 2 fixes
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   ├── stage2-dwproton/            # dw-proton ACE patches
│   │   ├── em-backports/           # 17 ntoskrnl.exe functions
│   │   ├── misc/                   # int3 hack, QPC timing, etc.
│   │   └── ace-core/               # ACE-CORE regression fixes
│   └── moltenvk/                   # MoltenVK patches
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   └── Models.swift
│   ├── Tests/
│   ├── Resources/
│   ├── Package.swift
│   └── README.md
├── scripts/                        # Build/deploy/launch scripts
│   ├── README.md
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Game launcher
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules
│   ├── apply-modules.sh            # Apply modules to app
│   ├── 01-capture-failure.sh       # Debug capture helper
│   ├── diagnose-vulkan.sh          # Vulkan diagnostics
│   ├── check-telemetry-privacy.py  # Privacy check
│   └── test-msync-waitall.py       # MSync test
├── tests/
│   └── test-msync-waitall.py
├── build/                          # Build artifacts (gitignored)
│   ├── wine-src/                   # Wine source tree
│   └── wine-build64/               # 64-bit build output
├── LICENSE                         # MIT for scripts/docs
├── CONTRIBUTING.md                 # Contribution guidelines
├── README.md                       # Project overview
└── .gitignore
```html

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```javascript

### Core Components

#### 1. Rosetta 2 Signal Handling Fixes (`patches/stage1-macos/`)

Located in `dlls/ntdll/unix/signal_x86_64.c`:

```c
// Fix 1: Skip multi-byte 0F 1F NOPs that Rosetta faults on
case 0x1F:  // 0F 1F /0 - multi-byte NOP
    decode_nop_length_and_advance_rip();
    return EXCEPTION_CONTINUE_EXECUTION;

// Fix 2: Correct privileged instruction classification
if (is_privileged_instr(faulting_rip)) {
    return EXCEPTION_PRIV_INSTRUCTION;  // Not EXCEPTION_ILLEGAL_INSTRUCTION
}
```python

#### 2. Anti-Cheat Patches (`patches/stage2-dwproton/`)

- **em-backports/**: 17 `ntoskrnl.exe` kernel functions
- **misc/**: int3 dispatcher spoof, QPC timing, WDF stubs
- **ace-core/**: 7 new imports + `DriverInit` return address fix + `lsass.exe` stub

#### 3. Surgical Module Swap

Only 3 modules replaced in CrossOver:
| Module | Path | Responsibility |
|--------|------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports |

#### 4. LC_RPATH Fix for D3DMetal

```bash

# Critical: ntdll.so must find cxcompatdb.so → libgnutls → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# File: scripts/example.sh

# Description: Brief description of what this script does

# Usage: ./scripts/example.sh [options]

set -euo pipefail  # Strict mode

# Constants

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Color output

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

# Logging functions

log_info()  { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# Main function

main() {
    local arg="${1:-}"

# Implementation

}

# Entry point

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```python

**Standards:**
- Use `set -euo pipefail` at top
- Prefer `readonly` for constants
- Functions for reusable logic
- Descriptive variable names
- Error messages to stderr
- Exit codes: 0=success, 1=general error, 2=usage error

### Python Scripts (`.github/scripts/`)

```python

# !/usr/bin/env python3

# -*- coding: utf-8 -*-

"""Module docstring describing purpose."""

from __future__ import annotations
import argparse
import sys
from pathlib import Path
from typing import Optional

def main(argv: Optional[list[str]] = None) -> int:
    """Main entry point."""
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("--verbose", "-v", action="store_true")
    args = parser.parse_args(argv)
    
# Implementation

    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

**Standards:**
- Type hints required (`from __future__ import annotations`)
- `argparse` for CLI
- Return exit codes from `main()`
- Pathlib for paths
- Docstrings for public functions

### Swift Code (`patcher-app/`)

```swift
// File: Sources/FineWinePatcher/Example.swift
// Description: Brief description

import Foundation

/// Type documentation
struct Example {
    let property: String
    
    /// Method documentation
    /// - Parameter input: Description
    /// - Returns: Description
    /// - Throws: Error description
    func method(input: String) throws -> String {
        // Implementation
        return input
    }
}
```json

**Standards:**
- Swift 5.9+ / SwiftPM
- Documentation comments for public API
- `async`/`await` for async operations
- `Result` or `throws` for error handling
- Value types preferred

### Patch Files (`patches/`)

```diff

# Patch header format

From: Author Name <author@example.com>
Date: YYYY-MM-DD
Subject: [PATCH] Brief description

---
 dlls/ntdll/unix/signal_x86_64.c | 45 ++++++++++++++++++++++++++++++++++++++-
 1 file changed, 44 insertions(+), 1 deletion(-)

diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index abc1234..def5678 100644
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,50 @@ static LONG WINAPI segv_handler(EXCEPTION_POINTERS *pep)
- /* Handle 0F 1F multi-byte NOPs that Rosetta 2 incorrectly faults on */
- if (code[0] == 0x0F && code[1] == 0x1F) {
- size_t len = decode_nop_length(code);
- context->Rip += len;
- return EXCEPTION_CONTINUE_EXECUTION;
- }
```html

**Standards:**
- One logical change per patch
- Descriptive subject line
- Author/date headers
- Context lines (3-5 lines)
- No whitespace errors (`git apply --check`)

---

## Build & Release Processes

### Building the Patched Wine

#### Full Build (Recommended)

```bash
./scripts/build-wine.sh all

# Steps: deps → fetch → apply → configure → build

```bash

#### Step-by-Step Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only build under Rosetta

./scripts/build-wine.sh configure

# 5. Build (parallel)

./scripts/build-wine.sh build
```bash

#### Build Configuration Details

```bash

# From scripts/build-wine.sh configure step

cd "$BUILDROOT/wine-build64"
CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
"$SRCROOT/configure" \
  --enable-win64 \
  --disable-tests \

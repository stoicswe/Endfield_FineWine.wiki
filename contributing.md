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
9. [Code Review Procedures](#code-review-procedures)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for anti-cheat compatibility
- **Build scripts** to compile patched Wine modules
- **Deployment scripts** to swap modules into CrossOver
- **GUI Patcher App** (Swift/SwiftUI) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 NOP-skip (`0F 1F` multi-byte NOPs) |
| **ACE Anti-Cheat** | `ntoskrnl.exe` backports (17 functions) + `KiUser*Dispatcher` int3 spoof |
| **Graphics** | DXMT (`-force-d3d11`) for D3D11→Metal translation |
| **Deployment** | Surgical 3-module swap (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) |

### License Structure

| Component | License |
|-----------|---------|
| Tooling, scripts, docs, patcher UI | **GPL-3.0-or-later** |
| Wine patches (`patches/`) | **LGPL-2.1-or-later** (Wine's license) |
| `stage2-dwproton/` patches | Upstream **dw-proton** authors' rights |
| Built artifacts | Bundle LGPL-2.1 (Wine modules) + Apache-2.0 (MoltenVK) |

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
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Time** | ~20–60 min | Build on 10-core M4; 1.5–2.5 h on 3-vCPU CI |

### Homebrew Dependencies

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (for Wine build)

brew install freetype gnutls molten-vk sdl2 gphoto2 gst-plugins-base krb5 sane-backends

# Optional: for DXVK (v21+)

brew install meson glslang
```bash

### Environment Variables

```bash
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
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

# Should output: 1 (when running under Rosetta)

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
├── docs/                           # Comprehensive documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   ├── mod-injection/              # Mod loading research
│   └── project-information/        # Engineering write-ups (00-17)
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md
│   └── x64/
│       ├── stage1-macos/           # Rosetta 2 fixes (novel)
│       └── stage2-dwproton/        # Ported from dw-proton
│           ├── em-backports/       # ntoskrnl.exe implementations
│           ├── misc-dw/            # int3 spoof, QPC timing, etc.
│           └── ace-core/           # ACE-CORE regression fixes
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   └── ...
│   ├── Tests/                      # Swift unit tests
│   ├── Resources/                  # Payload modules
│   ├── build-app.sh                # App build script
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Direct launch (unsupported)
│   ├── notproton-register.sh       # Steam/NotProton integration
│   ├── 01-capture-failure.sh       # Debug log capture
│   ├── build-moltenvk.sh           # MoltenVK build
│   ├── package.sh                  # Package modules
│   ├── apply-modules.sh            # Apply to CrossOver
│   └── lib/                        # Shared shell libraries
│       └── menu-helper.sh
├── tests/                          # Python test scripts
│   ├── test-msync-waitall.py
│   ├── verify-app-payload.py
│   └── check-telemetry-privacy.py
├── build/                          # Build output (gitignored)
│   ├── wine-src/                   # CrossOver Wine source
│   ├── wine-build64/               # 64-bit build tree
│   └── *.log                       # Build logs
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md
├── README.md
└── CHANGELOG.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                      CrossOver_Endfield_Patch.app               │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              Contents/SharedSupport/CrossOver/              │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │  │
│  │  │ lib/wine/    │  │ lib64/wine/  │  │ lib64/apple_gpt/ │  │  │
│  │  │ x86_64-unix/ │  │ x86_64-windows│ │ D3DMetal 4.0     │  │  │
│  │  │ ntdll.so*    │  │ kernel32.dll*│  │ (GPTK4 optional) │  │  │
│  │  └──────────────┘  │ ntoskrnl.exe*│  └──────────────────┘  │  │
│  │                    └──────────────┘                          │  │
│  │  * = Patched modules (3 total)                              │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Arknights Endfield Bottle                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  drive_c/                                                  │  │
│  │  ├── Program Files/GRYPHLINK/                              │  │
│  │  │   ├── Launcher.exe          (QtWebEngine/CEF UI)       │  │
│  │  │   └── games/Arknights Endfield/                         │  │
│  │  │       ├── Endfield.exe       (Unity IL2CPP, 64-bit)    │  │
│  │  │       ├── EndfieldBase.dll   (VMProtect/TenProtect)    │  │
│  │  │       ├── unityplayer.dll    (Unity engine)            │  │
│  │  │       └── GameAssembly.dll   (IL2CPP game logic)       │  │
│  │  └── windows/system32/                                     │  │
│  │      ├── d3d11.dll             (wined3d - not used)       │  │
│  │      └── ...                                                 │  │
│  └───────────────────────────────────────────────────────────┘  │
│  cxbottle.conf: CX_GRAPHICS_BACKEND=dxmt, WINEMSYNC=1          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Execution Flow                              │
│  Endfield.exe → EndfieldBase.dll (VMProtect)                   │
│       │                                                         │
│       ├── Rosetta Fix 1: Skip 0F 1F NOP faults                 │
│       ├── Rosetta Fix 2: mov cr3 → EXCEPTION_PRIV_INSTRUCTION  │
│       ├── kernel32.dll: KiUser*Dispatcher int3 spoof           │
│       ├── ntoskrnl.exe: 17 kernel backports                    │
│       ├── NtDelayExecution: QPC spin-loop timing               │
│       └── ACE-CORE: DriverInit return-address + lsass.exe      │
│                              │                                  │
│                              ▼                                  │
│  Unity Engine → -force-d3d11 → DXMT → Metal → Apple GPU        │
└─────────────────────────────────────────────────────────────────┘
```python

### Patched Modules Detail

| Module | Location | Responsibility | Patches Applied |
|--------|----------|----------------|-----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Signal handling, syscalls, timing | Stage 1 (2 Rosetta fixes) + Stage 2 (QPC timing) |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | Process/thread APIs | Stage 2 (int3 spoof for `KiUser*Dispatcher`) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | Kernel API emulation | Stage 2 (17 em-backports) + ACE-CORE (7 new imports) |

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# SPDX-License-Identifier: GPL-3.0-or-later

# File: scripts/example.sh

# Description: Brief description of what this script does

set -euo pipefail
IFS=$'\n\t'

# Constants at top

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Color output (respect NO_COLOR)

if [[ -t 1 && -z "${NO_COLOR:-}" ]]; then
    readonly RED='\033[0;31m'
    readonly GREEN='\033[0;32m'
    readonly YELLOW='\033[1;33m'
    readonly BLUE='\033[0;34m'
    readonly NC='\033[0m' # No Color
else
    readonly RED='' GREEN='' YELLOW='' BLUE='' NC=''
fi

# Logging functions

log_info()  { echo -e "${BLUE}[INFO]${NC}  $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC}  $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*"; }
log_ok()    { echo -e "${GREEN}[OK]${NC}    $*"; }

# Usage/help

usage() {
    cat <<EOF
Usage: $(basename "$0") [OPTIONS]

Description of what the script does.

Options:
    -h, --help          Show this help
    -v, --verbose       Verbose output
    --dry-run           Show what would be done
EOF
}

# Main function

main() {
    local verbose=0
    local dry_run=0

    while [[ $# -gt 0 ]]; do
        case $1 in
            -h|--help) usage; exit 0 ;;
            -v|--verbose) verbose=1 ;;
            --dry-run) dry_run=1 ;;
            *) log_error "Unknown option: $1"; usage; exit 1 ;;
        esac
        shift
    done

# Implementation here

}

# Run main if not sourced

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```python

**Key Standards:**
- `set -euo pipefail` at top
- `readonly` for constants
- Functions for repeated logic
- Proper argument parsing with `case`
- Color output respecting `NO_COLOR` and `NO_UI=1`
- Comprehensive `--help` output
- Log levels: INFO/WARN/ERROR/OK

### Python Scripts (`.github/scripts/`, `tests/`)

```python

# !/usr/bin/env python3

# -*- coding: utf-8 -*-

# SPDX-License-Identifier: GPL-3.0-or-later

"""Module docstring describing purpose."""

from __future__ import annotations

import argparse
import logging
import sys
from pathlib import Path
from typing import Optional

# Configure logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    datefmt="%H:%M:%S",
)
logger = logging.getLogger(__name__)

def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("-v", "--verbose", action="store_true")
    parser.add_argument("--dry-run", action="store_true")
    return parser.parse_args()

def main() -> int:
    args = parse_args()
    if args.verbose:
        logger.setLevel(logging.DEBUG)

    try:

# Implementation

        logger.info("Operation completed successfully")
        return 0
    except Exception as e:
        logger.exception("Operation failed: %s", e)
        return 1

if __name__ == "__main__":
    sys.exit

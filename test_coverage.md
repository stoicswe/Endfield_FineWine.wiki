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

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for anti-cheat compatibility
- **Build scripts** to compile patched Wine modules
- **Deployment scripts** to swap modules into CrossOver.app
- **GUI Patcher App** (Swift/SwiftUI) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| VMProtect/TenProtect protector | Rosetta 2 `0F 1F` NOP-skip in `signal_x86_64.c` |
| ACE Anti-Cheat kernel driver | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof |
| Graphics translation | DXMT (`-force-d3d11`) + optional GPTK4/D3DMetal 4 |
| Module deployment | Surgical swap of 3 Wine modules + `LC_RPATH` fix |

### License

- **Tooling, scripts, documentation, patcher UI**: GNU GPL-3.0-or-later
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **Stage2 dw-proton patches**: Retain upstream authors' rights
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
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Build Time** | ~10 min (M4 10-core) | 1.5–2.5h cold on 3-vCPU CI |

### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but these help)

brew install freetype gnutls molten-vk sdl2

# For patcher app development

brew install swiftlint  # Optional, for Swift code style
```bash

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/opt/bison/bin:$PATH"  # bison 3.0+ must be first
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$HOME/Endfield_FineWine/build"
export INSTALLROOT="$HOME/Endfield_FineWine/install"
```bash

### Verify Setup

```bash

# Check Rosetta 2

arch -x86_64 /usr/bin/true && echo "Rosetta 2 working"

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
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── notproton.md
│   └── project-information/        # Engineering write-ups (00-17)
├── mod-injection/                  # XXMI/EFMI mod research (separate sub-package)
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   ├── 08-patcher-integration-plan.md
│   └── README.md
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   └── ...
│   ├── Tests/
│   ├── Package.swift
│   ├── build-app.sh
│   └── README.md
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/           # Rosetta 2 fixes (our novel patches)
│   │   │   ├── 0001-ntdll-Add-0F-1F-NOP-skip.patch
│   │   │   └── 0002-ntdll-Privileged-instruction-fix.patch
│   │   ├── stage2-dwproton/        # Ported from dw-proton
│   │   │   ├── em-backports/       # 17 ntoskrnl.exe functions
│   │   │   ├── misc/               # int3 hack, NtDelayExecution QPC
│   │   │   └── ace-core/           # ACE-CORE regression fixes
│   │   └── moltenvk/               # Patched MoltenVK for Vulkan
│   └── README.md
├── scripts/                        # Build & deployment automation
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver.app
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Direct launch (unsupported)
│   ├── notproton-register.sh       # Steam/NotProton integration
│   ├── 01-capture-failure.sh       # Debug log capture
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules for distribution
│   ├── apply-modules.sh            # Apply modules to CrossOver
│   ├── diagnose-vulkan.sh          # Vulkan diagnostics
│   ├── lib/
│   │   └── menu-helper.sh          # Launcher helper script
│   └── README.md
├── tests/
│   └── test-msync-waitall.py       # MSync test
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md
├── README.md
└── .gitignore
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Source     │    │   Build      │    │   Deploy     │      │
│  │   Wine 11.0  │───▶│   (x86_64)   │───▶│   CrossOver  │      │
│  │   (CrossOver)│    │   Rosetta 2  │    │   26.3 Copy  │      │
│  └──────────────┘    └──────────────┘    └──────┬───────┘      │
│        │                    │                    │              │
│        ▼                    ▼                    ▼              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    PATCHES APPLIED                        │  │
│  │  • stage1-macos: Rosetta 2 NOP skip + priv instr fix     │  │
│  │  • stage2-dwproton: 17 ntoskrnl + int3 hack + QPC timing │  │
│  │  • ace-core: DriverInit return addr + lsass.exe stub     │  │
│  └──────────────────────────────────────────────────────────┘  │
│        │                    │                    │              │
│        ▼                    ▼                    ▼              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │  ntdll.so    │    │ kernel32.dll │    │ ntoskrnl.exe │      │
│  │  (signal,    │    │  (KiUser*    │    │  (17 kernel │      │
│  │   QPC wait)  │    │   Dispatcher)│    │   functions) │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│        │                    │                    │              │
│        └────────────────────┼────────────────────┘              │
│                             ▼                                   │
│                    ┌──────────────────┐                         │
│                    │ LC_RPATH Fix     │                         │
│                    │ @loader_path/    │                         │
│                    │ ../../../lib64   │                         │
│                    └────────┬─────────┘                         │
│                             ▼                                   │
│                    ┌──────────────────┐                         │
│                    │ CrossOver_       │                         │
│                    │ Endfield_Patch   │                         │
│                    │ .app (signed)    │                         │
│                    └────────┬─────────┘                         │
│                             ▼                                   │
│                    ┌──────────────────┐                         │
│                    │ Arknights        │                         │
│                    │ Endfield Bottle  │                         │
│                    │ (Win11, DXMT,    │                         │
│                    │  MSync, DLSS)    │                         │
│                    └────────┬─────────┘                         │
│                             ▼                                   │
│                    ┌──────────────────┐                         │
│                    │ Gryphline        │                         │
│                    │ Launcher → Game  │                         │
│                    │ (-force-d3d11)   │                         │
│                    └──────────────────┘                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```text

### Module Swap Details

| Module | Source Location | CrossOver Destination | Purpose |
|--------|-----------------|----------------------|---------|
| `ntdll.so` | `build/wine-build64/dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing |
| `kernel32.dll` | `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports |
| `wineserver` | `build/wine-build64/server/wineserver` | `bin/wineserver` + `CrossOver-Hosted Application/wineserver` | Token/Directory kernel objects |
| `lsass.exe` | `build/wine-build64/programs/lsass/lsass.exe` | `lib/wine/x86_64-windows/lsass.exe` | ACE-CORE process scan |
| `wineboot.exe` | `build/wine-build64/programs/wineboot/wineboot.exe` | `bin/wineboot.exe` | Starts lsass.exe |

---

## Coding Standards & Guidelines

### Shell Scripts (Bash)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4 -*-

# vim: set ft=sh ts=4 sw=4 et :

# 1. Use strict mode

set -euo pipefail
IFS=$'\n\t'

# 2. Functions over inline code

log_info() { printf '\033[32m[INFO]\033[0m %s\n' "$*"; }
log_error() { printf '\033[31m[ERROR]\033[0m %s\n' "$*" >&2; }
log_warn() { printf '\033[33m[WARN]\033[0m %s\n' "$*"; }

# 3. Descriptive variable names

CROSSOVER_APP_PATH="/Applications/CrossOver.app"
PATCHED_APP_PATH="/Applications/CrossOver_Endfield_Patch.app"
WINE_BUILD_DIR="${BUILDROOT}/wine-build64"

# 4. Error handling with context

die() {
    log_error "$*"
    exit 1
}

# 5. Use arrays for command building

configure_args=(
    --enable-win64
    --disable-tests
    --without-alsa
    --without-capi
)
./configure "${configure_args[@]}"

# 6. Document side effects

# swap_into_crossover() - Modifies /Applications/CrossOver_Endfield_Patch.app

# - Copies CrossOver.app

# - Swaps 3 Wine modules

# - Adds LC_RPATH to ntdll.so

# - Re-signs bundle ad-hoc

# - Verifies signature

```python

### Python Scripts

```python

# !/usr/bin/env python3

"""Module docstring describing purpose."""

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
    return parser.parse_args()

def setup_logging(verbosity: int) -> None:
    level = logging.WARNING
    if verbosity == 1:
        level = logging.INFO
    elif verbosity >= 2:
        level = logging.DEBUG
    logging.basicConfig(
        level=level,
        format="%(asctime)s %(levelname)s %(name)s: %(message)s",
        datefmt="%H:%M:%S",
    )

def main() -> int:
    args = parse

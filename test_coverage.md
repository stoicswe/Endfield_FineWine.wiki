# Endfield_FineWine — Development Documentation

> **Comprehensive development guide for the Endfield_FineWine project** — patches and tooling to run *Arknights: Endfield* on Apple Silicon macOS via a custom-patched CrossOver Wine.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build System & Processes](#build-system--processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Release Process](#release-process)
10. [Code Review Procedures](#code-review-procedures)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools & Links](#development-tools--links)

---

## Project Overview

### What is Endfield_FineWine?

Endfield_FineWine is a compatibility layer that enables **Arknights: Endfield** (a Unity IL2CPP game protected by VMProtect/TenProtect and ACE Anti-Cheat Expert) to run on **Apple Silicon macOS** through a custom-patched **CrossOver Wine** build.

### Key Achievements

- ✅ **VMProtect/TenProtect ("tpshell") protector** — bypassed via Rosetta 2 NOP fault fix
- ✅ **ACE Anti-Cheat kernel driver (`ACE-BASE.sys` → `ACE-CORE*.sys`)** — fully functional via `ntoskrnl.exe` backports and `DriverInit` return-address spoofing
- ✅ **Graphics via D3DMetal/DXMT** — 120 FPS on M4 Pro at max settings
- ✅ **First known working setup** — CodeWeavers rated "Installs, Will Not Run"

### Scope & Ethics

| Aspect | Policy |
|--------|--------|
| **Game ownership** | Required — you must own a licensed copy |
| **Anti-cheat** | **Not bypassed** — compatibility work only (like Valve's Proton) |
| **Game logic** | Unmodified — no in-game advantage |
| **DRM** | Not circumvented |
| **ToS risk** | Running in unsupported config may violate ToS — user assumes risk |
| **Affiliation** | None with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple |

### License

| Component | License |
|-----------|---------|
| Tooling, scripts, docs, patcher UI | **GPL-3.0-or-later** |
| Wine patches (`patches/`) | **LGPL-2.1-or-later** (Wine's license) |
| `stage2-dwproton/` patches | Upstream **dw-proton** authors' rights retained |
| Built artifacts (patcher app) | Bundles patched Wine (LGPL-2.1) + MoltenVK (Apache-2.0) |

---

## Development Environment Setup

### Hardware Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series) — **Intel not supported** |
| **RAM** | 16 GB minimum, 24 GB+ recommended |
| **Storage** | ~10 GB free (build tree + CrossOver copy) |
| **Cooling** | Active cooling required (MacBook Pro, Mac Studio, Mac mini) — **MacBook Air OFF-LIMITS** |

### Software Dependencies

```bash

# macOS version

macOS 15 (Sequoia) or newer — tested on 27.0 / 26.5

# Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# CrossOver (must be exactly 26.3 for ABI compatibility)

# Licensed copy from https://www.codeweavers.com/crossover

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Note: bison ≥3.0 must be first on PATH (system bison is 2.3)

export PATH="$(brew --prefix bison)/bin:$PATH"
```bash

### Repository Setup

```bash

# Clone your fork

git clone https://github.com/<your-username>/Endfield_FineWine.git
cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive
```bash

### Environment Variables

```bash

# Optional: force non-interactive UI in scripts

export NO_UI=1

# Optional: CrossOver path override

export CROSSOVER_APP="/Applications/CrossOver.app"

# Optional: GPTK4 mount point for graphics upgrade

export GPTK_DIR="/Volumes/<GPTK-volume>/redist/lib/external"
```html

---

## Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts (Python)
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & engineering documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── mod-injection/              # Modding research (XXMI/EFMI)
│   └── project-information/        # Engineering write-ups (00-15)
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md                   # Patch inventory & licensing
│   ├── stage1-macos/               # Rosetta 2 signal fixes (novel)
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   ├── stage2-dwproton/            # Ported dw-proton ACE patches
│   │   ├── em-backports/           # 17 ntoskrnl.exe functions
│   │   ├── misc/                   # int3 hack, NtDelayExecution QPC, etc.
│   │   └── ace-core/               # ACE-CORE regression fixes (7 new imports + DriverInit spoof + lsass.exe)
│   └── moltenvk/                   # MoltenVK patches for Vulkan fixes
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod-chain integration
│   │   └── Models.swift
│   ├── Tests/                      # Swift unit tests
│   ├── Resources/                  # Payload modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
│   ├── build-app.sh                # Build script
│   └── README.md
├── scripts/                        # Build/deploy/launch scripts (Bash)
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh            # Create & configure game bottle
│   ├── launch-endfield.sh          # Game launcher with debug options
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules for patcher
│   ├── apply-modules.sh            # Apply modules to CrossOver copy
│   ├── 01-capture-failure.sh       # Failure log capture helper
│   ├── diagnose-vulkan.sh          # Vulkan diagnostics
│   └── README.md
├── tests/                          # Test scripts
│   └── test-msync-waitall.py       # MSync stress test
├── build/                          # Build output (gitignored)
│   ├── wine-src/                   # CrossOver Wine source (fetched)
│   ├── wine-build64/               # 64-bit build tree
│   └── *.log                       # Per-step build logs
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md                 # Contribution guidelines
├── README.md                       # Project overview & quick start
└── .gitignore
```python

### Architecture Overview

```mermaid
flowchart TD
    subgraph Build["Build Pipeline"]
        Fetch["Fetch CrossOver 26.3 Wine Source"]
        Patch["Apply 24 Patches (git apply)"]
        Configure["Configure 64-bit-only (arch -x86_64)"]
        BuildWine["Build (make -j)"]
    end

    subgraph Deploy["Deploy to CrossOver"]
        CopyApp["Copy CrossOver.app → CrossOver_Endfield_Patch.app"]
        SwapModules["Swap 3 Patched Modules"]
        FixRpath["install_name_tool: add @loader_path/../../../lib64 to ntdll.so"]
        Resign["codesign --force --sign - --preserve-metadata=entitlements"]
    end

    subgraph Runtime["Runtime Architecture"]
        Game["Endfield.exe (Unity IL2CPP)"]
        Protector["EndfieldBase.dll (VMProtect/TenProtect)"]
        ACE["ACE Anti-Cheat (ACE-CORE*.sys)"]
        DXMT["DXMT (D3D11 → Metal)"]
        Metal["Apple GPU (Metal 3/4)"]
    end

    Build --> Deploy
    Deploy --> Runtime

    Protector -->|0F 1F NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: Deliver PRIV_INSTRUCTION"]
    Protector -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backports + 7 ACE-CORE imports"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution QPC spin"]
    Game -->|-force-d3d11| DXMT
    DXMT --> Metal
```python

### Core Components

| Component | Location | Responsibility |
|-----------|----------|----------------|
| **Rosetta Fix 1** | `patches/stage1-macos/` | Skip `0F 1F` multi-byte NOP faults in `signal_x86_64.c` |
| **Rosetta Fix 2** | `patches/stage1-macos/` | Fix `mov cr3` privileged instruction classification |
| **int3 Spoof** | `patches/stage2-dwproton/misc/` | `KiUser*Dispatcher` → `int3` stub in `kernel32.dll` |
| **ntoskrnl Backports** | `patches/stage2-dwproton/em-backports/` | 17 kernel functions for ACE-BASE |
| **ACE-CORE Fixes** | `patches/stage2-dwproton/ace-core/` | 7 new imports + `DriverInit` return-address spoof + `lsass.exe` stub |
| **Module Swap** | `scripts/swap-into-crossover.sh` | Surgical replacement of 3 Wine modules |
| **RPATH Fix** | `scripts/swap-into-crossover.sh` | `ntdll.so` → `@loader_path/../../../lib64` for `cxcompatdb.so` |
| **Graphics** | `docs/graphics-performance.md` | DXMT + `-force-d3d11` (recommended), D3DMetal, DXVK |

---

## Coding Standards & Guidelines

### General Principles

1. **Minimal, surgical changes** — Only patch what's necessary; prefer configuration over code changes
2. **Upstream-first** — Fixes that apply generally (Rosetta bugs) should be reported to CodeWeavers/Wine
3. **Auditability** — Every patch must be traceable to a source (dw-proton commit, Wine bug, RE finding)
4. **Licensing compliance** — Wine patches stay LGPL-2.1; tooling is GPL-3.0; never bundle proprietary code
5. **Cross-platform awareness** — Code runs on macOS (build) and targets x86_64 Wine under Rosetta

### Bash Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# vim: set ft=sh ts=4 sw=4 et :

# 1. Shebang: use /usr/bin/env bash for portability

# 2. Set strict mode

set -euo pipefail
IFS=$'\n\t'

# 3. Use functions for logical units

main() {
    local arg="${1:-}"
    case "${arg}" in
        deps|fetch|apply|configure|build|all)
            "step_${arg}"
            ;;
        *)
            usage
            exit 1
            ;;
    esac
}

# 4. Consistent logging

log_info()  { printf '\033[1;34m[INFO]\033[0m  %s\n' "$*"; }
log_warn()  { printf '\033[1;33m[WARN]\033[0m  %s\n' "$*" >&2; }
log_error() { printf '\033[1;31m[ERROR]\033[0m %s\n' "$*" >&2; }
log_step()  { printf '\n\033[1;36m==== %s ====\033[0m\n' "$*"; }

# 5. Progress UI (TTY) vs plain log (CI)

if [[ -t 1 && -z "${NO_UI:-}" ]]; then

# Render dashboard with progress bars

    render_dashboard() { ... }
else

# Plain logging for CI/piped output

    render_dashboard() { :; }
fi

# 6. Always write full logs to build/*.log

exec > >(tee -a "build/${STEP_NAME}.log") 2>&1
```python

### Python Scripts (`.github/scripts/`)

```python

# !/usr/bin/env python3

"""
Module docstring: one-line summary.

Longer description if needed.
"""

from __future__ import annotations

import argparse
import json
import logging
import subprocess
import sys
from pathlib import Path
from typing import Any

# 1. Type hints required (Python 3.10+)

# 2. Use pathlib, not os.path

# 3. Structured logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    datefmt="%H:%M:%S",
)
log = logging.getLogger(__name__)

# 4. Subprocess with proper error handling

def run(cmd: list[str], **kwargs: Any) -> subprocess.CompletedProcess:
    log.debug("Running: %s", " ".join(cmd))
    return subprocess.run(cmd, check=True, text=True, capture_output=True, **kwargs)

# 5. Main entry point

def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="...")
    parser.add_argument("--verbose", "-v", action="count", default=0)
    args = parser.parse_args(argv)

    if args.verbose >= 2:
        logging.getLogger().setLevel(logging.DEBUG)
    elif args.verbose == 1:
        logging.getLogger().setLevel(logging.INFO)

    try:

# ... implementation

        return 0
    except Exception as e:
        log.exception("Fatal error: %s", e)
        return 1

if __name__ == "__main__":
    sys.exit(main())
```text

### Swift Code (`patcher-app/`)

```swift
// 1. Swift 5.9+ / SwiftPM
// 2. Use structured concurrency

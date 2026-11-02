# Endfield_FineWine Development Documentation

> **Endfield_FineWine** — Compatibility patches and tooling to run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. This repository contains build scripts, deployment tooling, a Swift-based patcher GUI, Python automation scripts, and Wine patches that enable the game's VMProtect/TenProtect protector and ACE anti-cheat to operate under Rosetta 2.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build Process](#build-process)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#ci-cd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Release Process](#release-process)
10. [Code Review Procedures](#code-review-procedures)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools & Links](#development-tools--links)
13. [License & Legal](#license--legal)

---

## Project Overview

### What This Project Is

Endfield_FineWine is a set of **patches to CrossOver's Wine** (LGPL-2.1-or-later), plus **scripts and documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — developers and users bring their own licensed copies of each.

### What This Project Is Not

- Not a game client or game files
- Not an anti-cheat bypass or DRM circumvention tool
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

### Core Technical Achievements

- **Two novel Rosetta 2 signal-handling fixes** in `dlls/ntdll/unix/signal_x86_64.c`:
  - Skipping multi-byte `0F 1F` NOP exception loops (VMProtect/TenProtect compatibility)
  - Fixing privileged `mov cr3` opcode classification (ACE anti-VM check)
- **dw-proton anti-cheat port**: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, QPC timing loops
- **ACE-CORE regression fixes**: `DriverInit` return-address kernel bits, `lsass.exe` stub, MDL/section-view implementations
- **Surgical module swap**: Only 3 Wine modules swapped into CrossOver, with `@loader_path/../../../lib64` rpath injection

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is **not supported** |
| **RAM** | 16 GB minimum | 24 GB+ recommended for development |
| **Storage** | ~5 GB free | For build tree and artifacts |

### Software Requirements

| Component | Version | Installation |
|-----------|---------|--------------|
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **Git** | Latest | Via Xcode CLT or Homebrew |

### Initial Setup

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 5. Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** The project has no external runtime dependencies (`Dependencies: []`), but the build process requires the toolchain packages listed above.

### Verifying Your Environment

```bash

# Verify Rosetta 2 is installed

pgrep oahd > /dev/null && echo "Rosetta 2: active" || echo "Rosetta 2: NOT active"

# Verify CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Verify architecture

uname -m  # Should return arm64
sysctl -n machdep.cpu.brand_string
```text

---

## Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # Python automation scripts
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── generate-release-notes.py
│   │   └── ...
│   └── workflows/                  # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/                        # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/               # Rosetta 2 signal fixes
│   ├── stage2-dwproton/            # dw-proton ACE patches
│   │   └── ace-core/               # ACE-CORE regression fixes
│   └── README.md
├── scripts/                        # Shell build/deploy scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   └── 01-capture-failure.sh
├── tests/                          # Test suite
│   └── test-msync-waitall.py
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── docs/                           # User-facing documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── technical.md
├── project-information/            # Engineering write-ups & research
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-ace-core-regression.md
│   ├── 15-launcher-qtwebengine-crash.md
│   └── references.md
├── mod-injection/                  # XXMI/EFMI modding research
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```text

### Key Architectural Components

#### 1. Wine Patch Set (8 files, ~394 lines)

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | Custom (stage1-macos) | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC timing |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | Build fix | `SONAME_LIBVULKAN` fallback |

#### 2. Surgical Module Swap

Instead of replacing the entire CrossOver application, only **three core modules** are swapped:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### 3. Build Pipeline

```python
build-wine.sh all
    ├── deps       # Install Homebrew dependencies
    ├── fetch      # Download CrossOver 26.3 Wine source (~142 MB)
    ├── apply      # Apply all 24 patches
    ├── configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
    └── build      # make -j
```yaml

Then:
```python
swap-into-crossover.sh   # Deploy patched modules into CrossOver copy
create-bottle.sh         # Create game bottle with correct settings
```python

---

## Coding Standards & Guidelines

### Python Scripts (`.github/scripts/`)

All Python automation scripts follow these conventions:

```python

# !/usr/bin/env python3

"""Script description.

Detailed description of what this script does, its arguments,
and any side effects.
"""

import argparse
import logging
import sys
from pathlib import Path

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
logger = logging.getLogger(__name__)

def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--verbose", "-v", action="store_true")
    args = parser.parse_args()

    if args.verbose:
        logging.getLogger().setLevel(logging.DEBUG)

# Script logic here

    logger.info("Starting script execution")
    
    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

**Python Standards:**
- Python 3.8+
- Type hints where practical
- Docstrings on all public functions
- `logging` module instead of `print`
- `pathlib.Path` for path manipulation
- Argument parsing via `argparse`
- Exit codes: 0 for success, non-zero for failure

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

set -euo pipefail

# Script description

# Usage: ./script-name.sh [options]

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOG_LEVEL="${LOG_LEVEL:-info}"

log() {
    local level="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$level] $*"
}

main() {
    log "info" "Starting script execution"

# Script logic

    log "info" "Completed successfully"
}

main "$@"
```python

**Shell Standards:**
- `#!/usr/bin/env bash` shebang
- `set -euo pipefail` for error handling
- Lowercase variable names
- Quoted variable expansions
- Functions for reusable logic
- Logging with timestamps

### C Patches (`patches/`)

C patches follow Wine coding style:

```c
/* Patch description.
 *
- Detailed explanation of what this patch fixes and why.
 */

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    /* Implementation */
    return TRUE;
}

# endif

```python

**C Standards:**
- Wine coding style (4-space indentation, K&R braces)
- `#ifdef __x86_64__` guards for architecture-specific code
- Clear comments explaining the purpose and mechanism
- No architecture assumptions beyond x86_64

### Swift Code (`patcher-app/`)

Swift code follows Swift API Design Guidelines and uses Swift Package Manager.

---

## Build Process

### One-Shot Build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build patched Wine, deploy into CrossOver, create bottle

./scripts/build-wine.sh all          # 1. Build patched Wine
./scripts/swap-into-crossover.sh     # 2. Deploy into CrossOver copy
./scripts/create-bottle.sh           # 3. Create game bottle
```bash

### Step-by-Step Build

```bash

# Install dependencies

./scripts/build-wine.sh deps

# Download CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# Apply all patches

./scripts/build-wine.sh apply

# Configure (64-bit-only, under Rosetta)

./scripts/build-w

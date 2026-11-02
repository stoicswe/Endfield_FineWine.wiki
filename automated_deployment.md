# Development Guide

Endfield_FineWine — running **Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine.

---

## Table of Contents

1. [Prerequisites & Environment Setup](#1-prerequisites--environment-setup)
2. [Coding Standards & Guidelines](#2-coding-standards--guidelines)
3. [Project Structure & Architecture](#3-project-structure--architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging & Troubleshooting](#7-debugging--troubleshooting)
8. [Build & Release Processes](#8-build--release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools & Links](#10-development-tools--links)

---

## 1. Prerequisites & Environment Setup

### 1.1 Hardware & OS Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

### 1.2 Development Dependencies

```bash

# Toolchain

brew install bison meson pkg-config flex mingw-w64

# Runtime libs

brew install freetype gnutls molten-vk sdl2

# Build tools

brew install git make
```bash

> ⚠️ **The #1 documented failure: `bison`.** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old" — often *after* a multi-hour build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 1.3 Environment Setup

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 1.4 Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```python

---

## 2. Coding Standards & Guidelines

### 2.1 Language & Style

The project contains **Python** scripts (automation, CI/CD, tooling) and **C** patches (Wine modifications). Each follows the conventions of its ecosystem.

#### Python Scripts

- **Target:** Python 3.x (as available on macOS via Homebrew or system)
- **Style:** PEP 8 compliant; 4-space indentation
- **Naming:** `snake_case` for functions and variables; `PascalCase` for classes; `UPPER_CASE` for constants
- **Line length:** 100 characters maximum
- **Docstrings:** Required for all public functions and classes

```python

# Example: script structure convention

# !/usr/bin/env python3

"""
Brief description of what this script does.

Provides:
    main() - Entry point with argument parsing
"""

import argparse
import sys
from pathlib import Path

def main() -> int:
    """Main entry point for the script."""
    parser = argparse.ArgumentParser(description="...")
    parser.add_argument("--verbose", action="store_true")
    args = parser.parse_args()
    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

#### C Patches (Wine Modifications)

- **Style:** Match the surrounding Wine source conventions
- **Naming:** Use Wine's existing naming patterns (e.g., `handle_cet_nop`, `segv_handler`)
- **Comments:** Explain *why*, not *what*; mark patches with origin references
- **Portability:** Where applicable, guard architecture-specific code with `#ifdef __x86_64__`

```c
// Example: patch style for signal_x86_64.c

# ifdef __x86_64__

case TRAP_x86_PRIVINFLT:
    /* Rosetta 2 fix: privileged instruction check */
    if (is_privileged_instr(ctx))
        return handle_exception(EXCEPTION_PRIV_INSTRUCTION, ctx);
    break;

# endif

```text

### 2.2 Licensing

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE)
- **Patches (`patches/`):** remain **LGPL-2.1-or-later** (Wine's license)
- **`stage2-dwproton/` patches:** originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights

### 2.3 Commit Conventions

- Use conventional commit style: `type(scope): description`
- Types: `feat`, `fix`, `docs`, `chore`, `test`, `refactor`
- Example: `fix(ntdll): add 0F 1F NOP skip for Rosetta 2`

---

## 3. Project Structure & Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── patches/                          # Wine patches (LGPL)
│   ├── x64/
│   │   ├── stage1-macos/             # Our Rosetta 2 fixes
│   │   └── stage2-dwproton/          # dw-proton ACE patches
│   │       └── ace-core/             # ACE-CORE driver support
│   └── x64/moltenvk/                 # Patched MoltenVK
├── scripts/                          # Build, deploy, and utility scripts
│   ├── build-wine.sh                 # Build patched Wine
│   ├── swap-into-crossover.sh        # Deploy into CrossOver
│   ├── create-bottle.sh              # Create game bottle
│   ├── launch-endfield.sh            # Direct game launch
│   ├── notproton-register.sh         # Steam/NotProton integration
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package modules
│   ├── apply-modules.sh              # Apply modules to CrossOver
│   ├── 01-capture-failure.sh         # Failure log capture
│   └── lib/                          # Shared script libraries
│       └── menu-helper.sh
├── patcher-app/                      # FineWine Patcher.app GUI (Swift)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ModChain.swift
│   │   │   └── ContentView.swift
│   │   └── FineWinePatcherCLI/
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── docs/                             # User guides & engineering docs
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   └── project-information/           # Research archive (00-17)
├── mod-injection/                    # Modding research
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── .github/
│   ├── workflows/                    # CI/CD workflows
│   │   ├── build.yml
│   │   ├── nightly.yml
│   │   └── update-wiki.yml
│   └── scripts/                       # Wiki/release automation
│       ├── generate-wiki.py
│       ├── announce-discord-release.py
│       ├── validate-issue-version.py
│       ├── post-bluesky-thread.py
│       ├── update-issue-version-dropdowns.py
│       └── generate-release-notes.py
├── tests/
│   └── test-msync-waitall.py
├── LICENSE
├── README.md
├── CONTRIBUTING.md
└── Makefile (if applicable)
```html

### 3.2 Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.3 Module Swap Architecture

Only **three core modules** are swapped into CrossOver:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**Plus for ACE-CORE support:**
- `lsass.exe` — stub for ACE-CORE's process list scan
- `wineserver` — for token/directory kernel object support

### 3.4 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup. dyld resolves rpaths through the calling binary's `LC_RPATH`. Our minimal build's `ntdll.so` needs:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This ensures `libgnutls.30.dylib` (needed by `cxcompatdb.so`) is found, so D3DMetal initializes correctly.

---

## 4. Testing Procedures

### 4.1 Test Inventory

| Test File | Purpose |
|---|---|
| `tests/test-msync-waitall.py` | MSync wait-all behavior verification |

### 4.2 Running Tests

```bash

# Run the test suite

python3 -m pytest tests/ -v

# Run specific test

python3 -m pytest tests/test-msync-waitall.py -v
```python

### 4.3 Hardware Testing Protocol

Testing requires actual Apple Silicon hardware. The protocol:

1. **Build verification:** `./scripts/build-wine.sh all` must complete without errors
2. **Module swap verification:** `./scripts/swap-into-crossover.sh` must produce a valid `/Applications/CrossOver_Endfield_Patch.app`
3. **Bundle integrity:** `codesign --verify --deep --strict` must pass
4. **Game launch:** Start from Gryphline launcher with "Launch with DirectX 11"
5. **ACE verification:** No `KeBugCheckEx` in logs; game reaches login screen
6. **Graphics verification:** Game renders through D3DMetal/DXMT; no white screen

### 4.4 Log Capture for Testing

```bash

# Full debug log

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+seh,+ntoskrnl" \
  --wait-children --cx-app "$TARGET"

# Lightweight: only errors

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" \
  --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

### 4.5 Automated Failure Capture

```bash

# Capture a failure with the dedicated script

./scripts/01-capture-failure.sh
```python

This uses `CX_LOG` + `--wait-children` and captures both the CrossOver log and the macOS system log.

---

## 5. CI/CD Pipeline

### 5.1 Workflows

The repository has three GitHub Actions workflows:

| Workflow | Trigger | Purpose |
|---|---|---|
| `build.yml` | Push / Pull Request | Build patched Wine, run tests |
| `nightly.yml` | Schedule (daily) | Nightly build with latest patches |
| `update-wiki.yml` | Manual / Schedule | Generate wiki documentation from `docs/` |

### 5.2 Build Pipeline Stages

The CI pipeline follows these stages:

1. **Dependencies** — Install Homebrew dependencies
2. **Fetch** — Download CrossOver 26.3 Wine source
3. **Apply** — Apply all patches via `git apply`
4. **Configure** — 64-bit-only build under `arch -x86_64`
5. **Build** — `make -j` with parallel jobs
6. **Test** — Run test suite
7. **Package** — Create distributable artifacts

### 5.3 CI Environment

The CI runner is a 3-vCPU macOS runner. Build times:
- Cold build: **1.5–2.5 hours**
- Incremental build: significantly faster

### 5.4 Wiki Generation

```python

# .github/scripts/generate-wiki.py

# Generates project wiki from docs/ directory

```text

The wiki is generated from the `docs/` directory and published to the GitHub wiki.

### 5.5 Release Automation

Scripts in `.github/scripts/` automate:
- **Release notes generation** (`generate-release-notes.py`)
- **Discord announcements** (`announce-discord-release.py`)
- **Bluesky thread posting** (`post-bluesky-thread.py`)
- **Issue version dropdown updates** (`update-issue-version-dropdowns.py`)
- **Issue version validation** (`validate-issue-version.py`)

---

## 6. Contribution Guidelines

### 6.1 Getting Started

1. **Fork** the repository
2. **Clone** your fork
3. **Read** the [CONTRIBUTING.md](CONTRIBUTING.md) for detailed instructions
4. **Join** the community discussions

### 6.2 Reporting Issues

Before reporting, capture a failure log:

```bash
./scripts/01-capture-failure.sh
```bash

Include in your report:
- macOS version (`sw_vers`)
- CrossOver version (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`)
- The captured log
- Hardware details (`sysctl -n machdep.cpu.brand_string`)

### 6.3 Pull Request Process

1. Create a feature branch from `main`
2. Make your changes
3. Ensure all tests pass
4. Update documentation if needed
5. Open a PR with a clear description

### 6.4 Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and should be reported to **CodeWeavers** (with Bug 45083 as reference).

### 6.5 What Contributions Are Welcome

- Build/deploy script improvements
- Packaging (e.g., CXPatcher-style overlay)
- Testing on more chips/macOS versions
- Documentation improvements
- Bug fixes

---

## 7. Debugging & Troubleshooting

### 7.1 Common Failures

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Re-run:

```bash
./scripts/swap-into-crossover.sh

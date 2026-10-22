# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci--cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting Tips](#7-debugging-and-troubleshooting-tips)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Links to Development Tools](#10-links-to-development-tools)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on CI runner |

### 1.2 Software Dependencies

```bash

# Required toolchain

xcode-select --install              # Xcode Command Line Tools
brew install bison mingw-w64 meson pkg-config flex

# CrossOver (licensed)

# Download from https://www.codeweavers.com/crossover

# Must be version 26.3 specifically (Wine 11.0 ABI match)

# Optional: Apple Game Porting Toolkit 4

# Download from https://developer.apple.com/games/game-porting-toolkit/

```bash

### 1.3 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify toolchain

which bison    # Must NOT be /usr/bin/bison (need >= 3.0)
which clang    # From Xcode CLT
```python

### 1.4 Environment Variables

The build scripts honor these environment variables:

| Variable | Purpose |
|---|---|
| `NO_UI=1` | Force plain log output (for CI/piped output) |
| `GPTK_DIR` | Path to GPTK4 `redist/lib/external` for D3DMetal upgrade |
| `MVK_VER` | Pin MoltenVK version (default: 1.4.2) |
| `SKIP_GPTK=1` | Rebuild without GPTK, using stock D3DMetal 3.0 |
| `DEBUG=light` | Wine errors only during launch |
| `DEBUG=1` | Full CrossOver debug log |
| `CX_LOG` | Direct CrossOver log path |
| `WINEDEBUG` | Wine debug channels (note: CrossOver wrapper overwrites this) |

---

## 2. Coding Standards and Guidelines

### 2.1 Patch Development Conventions

All Wine patches live under `patches/` and follow strict conventions:

```text
patches/
├── stage1-macos/          # Our original Rosetta 2 fixes
│   └── 0001-signal_x86_64-0F1F-NOP-skip.patch
├── stage2-dwproton/       # Ported from dw-proton (Dawn Winery)
│   ├── 0001-em-backports/ # ntoskrnl.exe kernel backports
│   ├── 0002-misc-dw/      # int3 spoof, QPC timing, etc.
│   └── ace-core/          # ACE-CORE driver regression fixes
├── moltenvk/              # Patched MoltenVK for Vulkan renderer
└── README.md              # Full patch inventory + licensing
```html

**Patch naming convention:**
```html
<NNNN>-<short-description>.patch
```html
- `NNNN`: Sequence number (zero-padded, 4 digits)
- `<short-description>`: kebab-case, descriptive

### 2.2 Licensing Requirements

| Component | License | Restriction |
|---|---|---|
| `scripts/` and `docs/` | **MIT** | Free to reuse |
| `patches/` (Wine modifications) | **LGPL-2.1-or-later** | Cannot be relicensed as MIT |
| `stage2-dwproton/` | **Upstream dw-proton authors' rights** | Retain original attribution |
| `patcher-app/` payload | **LGPL-2.1-or-later** + **Apache-2.0** (MoltenVK) | See `patcher-app/README.md` |

### 2.3 Code Style for Shell Scripts

```bash

# !/usr/bin/env bash

set -euo pipefail

# Use descriptive variable names

CXR="${CROSSOVER_ROOT:-/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver}"

# Validate before acting

if [[ ! -d "$CXR" ]]; then
    echo "ERROR: CrossOver root not found at $CXR" >&2
    exit 1
fi

# Prefer mv+cp over in-place overwrite

mv "$target" "$target.cxorig"
cp "$source" "$target"

# Always verify after modification

codesign --force --sign - "$target"
```python

### 2.4 Python Script Conventions

Python scripts in `.github/scripts/` follow PEP 8 with type hints where practical:

```python

# !/usr/bin/env python3

"""Generate release notes from GitHub issues and PRs."""

from __future__ import annotations

import sys
from typing import NamedTuple

class ReleaseNote(NamedTuple):
    """A single release note entry."""

    issue_number: int
    title: str
    category: str

def main() -> int:
    """Entry point."""
    return 0

if __name__ == "__main__":
    sys.exit(main())
```bash

### 2.5 Swift Code Conventions (patcher-app/)

The `patcher-app/` uses SwiftPM with these conventions:

- Use `enum` for state machines (e.g., `ChainBackend`, `PatchStep`)
- Prefer `let` over `var` where possible
- Use `PatchError` for clean, actionable error reporting
- Mirror shell script steps in the app — the app is a GUI wrapper around the same logic

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD helper scripts (Python)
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
├── docs/                           # User-facing documentation
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── 14-performance-on-16gb-macs.md
├── mod-injection/                  # Modding research (documentation only)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                        # Wine patch inventory
│   ├── stage1-macos/
│   ├── stage2-dwproton/
│   │   ├── 0001-em-backports/
│   │   ├── 0002-misc-dw/
│   │   └── ace-core/
│   ├── moltenvk/
│   └── README.md
├── patcher-app/                    # FineWine Patcher.app (Swift GUI)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   ├── Tests/
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   ├── Resources/
│   └── README.md
├── project-information/            # Engineering research archive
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
├── scripts/                        # Build, deploy, and launch scripts
│   ├── build-wine.sh               # Build the patched Wine
│   ├── swap-into-crossover.sh      # Deploy into CrossOver
│   ├── create-bottle.sh            # Create the game bottle
│   ├── launch-endfield.sh          # Launch the game
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package release artifacts
│   ├── apply-modules.sh            # Apply swapped modules
│   ├── 01-capture-failure.sh       # Capture debug logs
│   └── README.md
├── tests/
│   └── test-msync-waitall.py       # MSync wait-all behavior test
└── README.md
```python

### 3.2 Architecture Overview

```mermaid
flowchart TD
    subgraph Build["Build Pipeline"]
        A[build-wine.sh] --> B[Fetch CrossOver 26.3 Source]
        B --> C[Apply Patches]
        C --> D[Configure --enable-win64]
        D --> E[Build Wine Modules]
    end

    subgraph Deploy["Deployment"]
        E --> F[swap-into-crossover.sh]
        F --> G[Copy CrossOver.app]
        G --> H[Swap 3 Core Modules]
        H --> I[Add LC_RPATH to ntdll.so]
        I --> J[Re-seal Bundle Ad-hoc]
        J --> K[CrossOver_Endfield_Patch.app]
    end

    subgraph Runtime["Runtime Architecture"]
        K --> L[Bottle: Arknights Endfield]
        L --> M[Endfield.exe Unity IL2CPP]
        M --> N[VMProtect/TenProtect Armor]
        N --> O[Rosetta Fix 1: 0F 1F NOP Skip]
        O --> P[ACE Anti-Cheat]
        P --> Q[Rosetta Fix 2: mov cr3 Classification]
        Q --> R[ntoskrnl.exe 17 Backports]
        R --> S[kiUser*Dispatcher int3 Spoof]
        S --> T[DXMT D3D11→Metal]
        T --> U[Apple Silicon GPU Metal]
    end
```javascript

### 3.3 The Three Swapped Modules

| Module | Path in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

Plus for ACE-CORE support: `lsass.exe` and patched `wineboot.exe`, and `wineserver` for kernel object routing.

### 3.4 Graphics Backend Selection

```sql
Endfield.exe (DirectX 11 via -force-d3d11)
       │
       ▼
  CX_GRAPHICS_BACKEND (per-bottle cxbottle.conf)
       │
       ├── d3dmetal  →  D3DMetal.framework → Metal 3/4
       ├── dxmt      →  DXMT d3d11.dll → Metal
       ├── dxvk      →  DXVK → Vulkan → MoltenVK → Metal
       └── wined3d   →  Wine builtin (fallback)
```text

---

## 4. Testing Procedures

### 4.1 Test Inventory

The project has tests: **True**. Known test files:

| Test File | What It Tests |
|---|---|
| `tests/test-msync-waitall.py` | MSync wait-all behavior under CrossOver |
| `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` | Mod chain apply/revert idempotence, byte-identical revert, CRLF preservation, backend parsing (9 tests) |

### 4.2 Running Tests

```bash

# Swift tests (patcher-app)

cd patcher-app
swift test

# Python tests

python -m pytest tests/ -v
```python

### 4.3 Manual Verification Checklist

Before each release, verify:

- [ ] `./scripts/build-wine.sh all` completes without errors
- [ ] `./scripts/swap-into-crossover.sh` produces a verifying bundle
- [ ] `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` passes
- [ ] Game launches past ACE to login screen on reference hardware (M4 Pro, 24 GB, macOS 27.0)
- [ ] `scripts/01-capture-failure.sh` produces a clean log on successful launch
- [ ] `patcher-app` builds and the Automated Setup flow works end-to-end

### 4.4 Hardware Test Matrix

| Configuration | macOS | CrossOver | Expected |
|---|---|---|---|
| M4 Pro (24 GB) | 27.0 | 26.3 | 120 FPS, max settings |
| M3 (24 GB) | 26.5 | 26.3 | 45–60 FPS |
| M4 (16 GB) | 27.0 | 26.2 | Playable, memory-limited |
| M3 base (8-core) | 27

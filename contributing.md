# Endfield_FineWine — Developer Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel Macs are not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 | Licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | Install with: `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **Git** | Latest | For cloning and patch management |

### Initial Setup Script

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config git make flex

# 5. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 6. Verify bison version (must be >= 3.0, not the system 2.3)

which bison

# Should NOT be /usr/bin/bison

```bash

### Environment Variables

```bash

# Build environment (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"  # or system clang for 64-bit-only builds
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

> **Note:** For 64-bit-only builds (which is all that's needed for Endfield), the standard toolchain works — no custom CrossOver clang required.

---

## Coding Standards and Guidelines

### General Principles

- **Wine patches** must remain **LGPL-2.1-or-later** compatible (they modify Wine, which is LGPL)
- **Project tooling, scripts, documentation, and patcher UI** are **GPL-3.0-or-later**
- **dw-proton stage-2 patches** retain their upstream authors' rights (see [patches/README.md](patches/README.md))
- All new code must be accompanied by tests where feasible

### C Code (Wine Patches)

```c
// Signal handling fixes in dlls/ntdll/unix/signal_x86_64.c
// Must preserve Wine's existing exception handling semantics

// Example: 0F 1F NOP skip (stage1-macos fix)
static BOOL handle_cet_nop(CONTEXT *context, BYTE *instr)
{
    // Decode multi-byte NOP length and advance RIP
    // Zero side effects — semantically exact
    switch (instr[0]) {
    case 0x0F:
        if (instr[1] == 0x1F) {
            // Decode ModRM, SIB, displacement
            context->Rip += 2 + ((instr[1] >> 3) & 0x7) + ...;
            return TRUE;
        }
        break;
    }
    return FALSE;
}
```python

**Guidelines for C patches:**
- Preserve Wine's existing API contracts and calling conventions
- Add `#ifdef __x86_64__` guards for x86_64-specific code
- Use Wine's existing helper macros and types
- Comment all architecture-specific behavior
- Tag patches with the original upstream commit/author for traceability

### Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail

# All build/deploy scripts must:

# - Use set -euo pipefail for fail-fast behavior

# - Write full logs to build/<step>.log

# - Support NO_UI=1 for CI/headless operation

# - Display progress dashboard in interactive mode

# - Capture failures with scripts/01-capture-failure.sh

```bash

### Swift Code (Patcher App)

Follow Apple's Swift API design guidelines:
- Use `async/await` for concurrency
- Prefer value types over reference types where appropriate
- Use `CryptoKit` for hashing (not CommonCrypto)
- Maintain parity with the shell script reference implementation

### Python Code

```python

# Tests and GitHub scripts follow PEP 8

# Use type hints for public functions

# All scripts must handle errors gracefully with informative messages

```javascript

### Naming Conventions

| Area | Convention |
|---|---|
| Patch files | `NNNN-<description>.patch` (zero-padded, descriptive) |
| Branches | `YYYY.MM.DD_<feature-description>` |
| Release tags | `v<MAJOR>.<MINOR>.<PATCH>` (e.g., `v1.2.3`) |
| Bottle names | `Arknights Endfield` (with space) |
| App identifiers | `com.codeweavers.CrossOvEF` (25 chars, matches stock length) |

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/              # CI/CD helper scripts
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── generate-release-notes.py
│   └── workflows/            # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/                  # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── x64/
│   │   ├── stage1-macos/     # Our Rosetta 2 fixes
│   │   └── stage2-dwproton/  # dw-proton ACE patches
│   │       └── ace-core/     # ACE-CORE driver fixes
│   └── ARM/
│       └── stage1-macos/     # ARM64EC fixes
├── patcher-app/              # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ModChain.swift
│   │   │   └── ContentView.swift
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   └── README.md
├── scripts/                  # Build, deploy, and utility scripts
│   ├── build-wine.sh         # deps → fetch → patch → configure → build
│   ├── swap-into-crossover.sh # Deploy into CrossOver copy
│   ├── create-bottle.sh      # Create game bottle
│   ├── launch-endfield.sh    # Direct game launch (unsupported)
│   ├── build-moltenvk.sh     # Build patched MoltenVK
│   ├── package.sh            # Package modules for distribution
│   ├── apply-modules.sh      # Apply modules to CrossOver
│   ├── notproton-register.sh # Register with NotProton/Steam
│   ├── 01-capture-failure.sh # Capture failure logs
│   └── lib/
│       └── menu-helper.sh    # Menu Helper launcher script
├── docs/                     # Full documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   ├── notproton.md
│   └── project-information/  # Engineering deep-dives (00-17)
├── mod-injection/            # Modding research (XXMI/EFMI)
│   ├── README.md
│   └── 01-*.md through 08-*.md
├── build/                    # Build artifacts (gitignored)
│   └── *.log                 # Step logs
├── patches/                  # Wine patch inventory
├── LICENSE                   # GPL-3.0 for tooling, LGPL for Wine patches
├── CONTRIBUTING.md
└── README.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                     Endfield_FineWine Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────────┐    ┌──────────────┐  │
│  │  Patcher.app │───▶│ CrossOver_Endfield│───▶│  Arknights   │  │
│  │   (Swift GUI)│    │   Patch.app       │    │  Endfield    │  │
│  └──────────────┘    └────────┬─────────┘    │  (Game)      │  │
│                               │               └──────────────┘  │
│               ┌───────────────┼───────────────┐               │
│               ▼               ▼               ▼               │
│         ┌──────────┐  ┌────────────┐  ┌──────────────┐        │
│         │ ntdll.so │  │ kernel32.dll│  │ntoskrnl.exe  │        │
│         │ (Rosetta │  │ (int3 spoof)│  │(17 backports)│        │
│          │  fixes)  │  │             │  │              │        │
│         └──────────┘  └────────────┘  └──────────────┘        │
│                               │                               │
│                               ▼                               │
│         ┌─────────────────────────────────────┐              │
│         │        CrossOver Wine 11.0          │              │
│         │  (x86_64 under Rosetta 2 → ARM64)   │              │
│         └─────────────────────────────────────┘              │
│                               │                               │
│                               ▼                               │
│         ┌─────────────────────────────────────┐              │
│         │        Graphics Backend             │              │
│         │  D3DMetal / DXMT / DXVK / MoltenVK  │              │
│         └─────────────────────────────────────┘              │
│                                                               │
└─────────────────────────────────────────────────────────────────┘
```bash

### Key Components

| Component | Purpose | Language |
|---|---|---|
| `build-wine.sh` | Build patched Wine from source | Bash |
| `swap-into-crossover.sh` | Deploy patched modules into CrossOver copy | Bash |
| `create-bottle.sh` | Create Windows 11 game bottle | Bash |
| `PatcherEngine.swift` | GUI patching engine (mirrors shell scripts) | Swift |
| `ModChain.swift` | EFMI mod-chain configuration | Swift |
| `patches/x64/stage1-macos/` | Rosetta 2 NOP and privileged instruction fixes | C |
| `patches/x64/stage2-dwproton/` | ACE anti-cheat patches (dw-proton port) | C |
| `patches/x64/stage2-dwproton/ace-core/` | ACE-CORE driver regression fixes | C |
| `.github/scripts/` | CI/CD helper scripts | Python |

### Module Swap Architecture

Only **three core modules** are surgically swapped into CrossOver:

| Module | Path in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ntoskrnl backported functions |

The `ntdll.so` requires an `LC_RPATH` injection (`@loader_path/../../../lib64`) so `cxcompatdb.so` can load `libgnutls.30.dylib` and apply the graphics backend per process.

---

## Testing Procedures

### Test Inventory

The project has tests: **True**

| Test File | Purpose | Framework |
|---|---|---|
| `tests/test-msync-waitall.py` | MSync wait-all behavior verification | Python unittest |
| `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` | Mod chain apply/revert/idempotence | Swift Testing |

### Running Tests

```bash

# Python tests

python -m pytest tests/ -v

# Swift tests (requires Xcode CLT)

cd patcher-app
swift test
```text

### Test Strategy

**Hardware testing requires:**
- Apple Silicon Mac (M-series)
- CrossOver 26.3 installed
- Licensed Arknights: Endfield

**Automated tests (CI):**
- Patch application verification (all 31 patches must apply cleanly)
- Build verification (ntoskrnl.exe, lsass.exe, wineboot.exe must compile)
- Module swap verification
- Code signing verification

**Manual testing checklist:**
- [ ] Fresh install: patch CrossOver → create bottle → install launcher → run game
- [ ] Direct launch (unsupported): `./scripts/launch-endfield.sh`
- [ ] NotProton integration: Steam → compatibility tool
- [ ] Mod chain (EFMI): XXMI launcher with `proxy_d3d11` configured
- [ ] Each graphics backend: D3DMetal, DXMT, DXVK
- [ ] GPTK4 upgrade path

### Failure Capture

```bash

# Capture a failure log for bug reports

./scripts/01-capture-failure.sh

# Or manually with specific debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+ntoskrnl,+module,+loaddll,+seh,+process" \
  --wait-children --cx-app "$TARGET"
```bash

### Known Test Artifacts

| Artifact | Location | Contents |
|---|---|---|
| Milestone 1 failure capture | `~/endfield-debug/20260714-152216/` | 76,837-line trace of the protector loop |
| Milestone 1b launcher capture | `~/endfield-debug/20260714-152928/` | Launcher path failure (1092 c0000005) |
| M4 Pro 16GB measurements | `docs/14-performance-on-16gb-macs.md` | Memory, GPU, swap data |
| M3 8-core measurements | `docs/performance.md` | GPU utilization, thermal data |

---

## CI/CD Pipeline

### GitHub Actions Workflows

Has CI/CD: **True**

| Workflow | Trigger | Purpose |
|---|---|---|
| `.github/workflows/build.yml` | Push / PR | Build and test patched Wine |
| `.github/workflows/nightly.yml` | Schedule (daily) | Nightly builds |
| `.github/workflows/update-wiki.yml` | Wiki push / manual | Generate wiki documentation |

### Build Pipeline Stages

```python
Push/PR → build.yml
  ├─ Stage 1: Install dependencies (Homebrew packages)
  ├─ Stage 2: Fetch CrossOver 26.3 Wine source (~142 MB)
  ├─ Stage 3: Apply all 31 patches (git apply)
  ├─ Stage 4: Configure (64-bit-only, under arch -x86_64)
  ├─ Stage 5: Build (make -j)
  ├─ Stage 6: Swap modules into CrossOver copy
  ├─ Stage 7: Code-sign and verify
  └

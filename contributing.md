# Endfield_FineWine — Developer Documentation

> **Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine. This document covers development environment setup, coding standards, architecture, testing, CI/CD, contribution guidelines, debugging, build/release processes, code review, and development tools.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci-cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools](#10-development-tools)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

### 1.2 Software Dependencies

#### Core Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

# Install if not present:

/bin/bash -c "$(curl -fsSL https://brew.sh)"

# Build dependencies (install via Homebrew)

brew install bison mingw-w64 meson pkg-config flex
```bash

#### Required Versions

| Tool | Version | Notes |
|---|---|---|
| **CrossOver** | **26.3** specifically | Licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Wine** | 11.0 (bundled with CrossOver 26.3) | The swapped modules must match the build's Wine 11.0 ABI |
| **bison** | ≥ 3.0 | Homebrew's bison must be ahead of macOS's system bison (2.3) on PATH |
| **Xcode CLT** | Latest | `xcode-select --install` |

### 1.3 Environment Configuration

```bash

# Set up the build environment (from scripts/build-wine.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Rosetta 2 context — all builds run under x86_64

arch -x86_64 bash
```bash

### 1.4 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify toolchain

which bison   # Must NOT be /usr/bin/bison
 clang --version
```text

---

## 2. Coding Standards and Guidelines

### 2.1 Language & Dialect

| Language | Standard | Notes |
|---|---|---|
| **C (Wine patches)** | C99 / GNU C11 | Wine codebase uses GNU extensions (`__attribute__`, `FASTCALL`, `naked` functions) |
| **Swift (Patcher app)** | Swift 5.7+ | `patcher-app/Sources/` |
| **Bash (scripts)** | POSIX shell with bash extensions | `scripts/*.sh` |
| **Python 3** | Python 3.9+ | `.github/scripts/*.py`, `tests/*.py` |

### 2.2 Patch Development Conventions

- **Patch format**: Unified diff (`git diff` / `git apply`). All patches live under `patches/`.
- **Patch naming**: `<category>/<sequence>-<description>.patch` — e.g., `stage1-macos/0001-nop-skip.patch`
- **Patch ordering**: Patches are applied in numeric order. The build script (`scripts/build-wine.sh`) applies them in the correct sequence:
  1. `stage2-dwproton/` — dw-proton ACE patches
  2. `stage2-dwproton/ace-core/` — ACE-CORE regression fixes
  3. `stage1-macos/` — Rosetta 2 signal handling fixes
- **Patch provenance**: Each patch must document its origin (upstream commit, dw-proton release, original author). See `patches/README.md`.

### 2.3 C Code Standards (Wine Patching)

```c
// Use Wine's existing conventions:
// - Prefer Wine helper macros (FIELD_OFFSET, CONTAINING_RECORD, etc.)
// - Use FIXME for known-incomplete work, ERR for fatal errors
// - Mark Rosetta-specific code with comments referencing Bug 45083
// - Guard x86_64-specific code with #ifdef __x86_64__

// Example — signal handler fix pattern:

# ifdef __x86_64__

static BOOL handle_cet_nop_except CONTEXT *context, EXCEPTION_RECORD *record)
{
    // 0F 1F multi-byte NOP skip
    case 0x1F:
        // decode modrm/SIB/displacement, advance RIP
        return TRUE;
}

# endif

```python

### 2.4 Scripting Conventions

- **Error handling**: Scripts must use `set -euo pipefail` where appropriate.
- **Idempotency**: Patch/re-patch operations must be idempotent (re-run produces same result).
- **Backup before modify**: Any file modification must create a `.cxorig` backup first.
- **Verification**: After modification, verify the result (hash check, file existence, codesign verify).

### 2.5 Documentation Standards

- **Confidence tags**: Inline `[confidence: high/medium/low]` on claims where it matters.
- **Verifier caution**: `⚠️ VERIFIER CAUTION` marks places where the fact-check downgraded, corrected, or refuted the original research finding.
- **macOS unknowns**: `⚠️ macOS unknown` marks claims where all primary evidence is Linux/Proton and macOS behaviour is inferred rather than measured.
- **Code blocks**: Use fenced code blocks with language tags. Use inline code for commands and identifiers.

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── README.md                      # Quick start & overview
├── LICENSE                        # MIT (docs/scripts), LGPL (patches)
├── CONTRIBUTING.md                # Contribution guidelines
├── docs/                          # User guides & engineering write-up
│   ├── installation.md            # Full setup guide
│   ├── troubleshooting.md         # Common failures & fixes
│   ├── performance.md             # Hardware specs & FPS targets
│   ├── technical.md               # Architecture deep-dive
│   ├── graphics-performance.md    # D3DMetal/DXMT/GPTK4
│   ├── project-information/       # Research archive (00-15)
│   └── mod-injection/             # XXMI/EFMI modding research
├── patches/                       # Wine patches (LGPL-2.1)
│   ├── README.md                  # Patch inventory & licensing
│   ├── stage1-macos/              # Rosetta 2 signal fixes (our original work)
│   ├── stage2-dwproton/           # dw-proton ACE patches
│   │   └── ace-core/              # ACE-CORE regression fixes
│   └── moltenvk/                  # Patched MoltenVK
├── scripts/                       # Build, deploy & utility scripts
│   ├── README.md                  # Script documentation
│   ├── build-wine.sh              # Build patched Wine (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh     # Deploy into CrossOver copy
│   ├── create-bottle.sh           # Create the game bottle
│   ├── launch-endfield.sh         # Launch the game directly
│   ├── make-launcher-app.sh       # Create double-clickable launcher
│   ├── build-moltenvk.sh          # Build patched MoltenVK
│   ├── package.sh                 # Create release artifacts
│   ├── apply-modules.sh           # Apply patched modules to CrossOver
│   └── 01-capture-failure.sh      # Capture debug logs for bug reports
├── patcher-app/                   # FineWine Patcher.app (Swift GUI)
│   ├── README.md                  # Patcher app documentation
│   ├── Sources/                   # Swift sources
│   └── Tests/                     # Swift unit tests
├── tests/                         # Python tests
│   └── test-msync-waitall.py      # MSync waitall test
└── .github/
    ├── workflows/                 # CI/CD workflows
    │   ├── build.yml              # Build workflow
    │   ├── nightly.yml            # Nightly build workflow
    │   └── update-wiki.yml        # Wiki documentation generator
    └── scripts/                   # CI helper scripts
        ├── generate-wiki.py      # Generate wiki from docs
        └── generate-release-notes.py  # Generate release notes
```yaml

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

### 3.3 The Three Patched Modules

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

> **Plus (for ACE-CORE):** `wineserver`, `lsass.exe`, `wineboot.exe` — five modules total.

### 3.4 The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

---

## 4. Testing Procedures

### 4.1 Test Inventory

| Test File | Purpose | Framework |
|---|---|---|
| `tests/test-msync-waitall.py` | MSync waitall behavior verification | Python unittest |
| `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` | Mod chain apply/revert idempotence, byte-identical revert, CRLF preservation | Swift Testing Framework |

### 4.2 Running Tests

```bash

# Python tests

python -m pytest tests/ -v

# Swift tests (patcher app)

cd patcher-app
swift test -v
```text

### 4.3 Test Philosophy

- **Idempotency tests**: Apply/re-apply must be a no-op on re-run; revert must be byte-identical.
- **Verification tests**: After any modification, verify the result (hash, file existence, codesign).
- **Cross-platform tests**: Where possible, tests should run on both macOS and Linux CI runners.
- **Hardware tests**: Critical ACE-related changes require hardware verification on Apple Silicon.

### 4.4 Manual Verification Checklist

Before releasing a new patch set:

- [ ] `git apply` all patches cleanly on a fresh CrossOver 26.3 Wine source tree
- [ ] `make` builds without errors (`make dlls/ntdll/all dlls/kernel32/all dlls/ntoskrnl.exe/all`)
- [ ] `scripts/swap-into-crossover.sh` completes without errors
- [ ] `codesign --verify --deep --strict` passes on the patched app
- [ ] Game launches past ACE on reference hardware (M4 Pro / M3)
- [ ] `WINEDEBUG=+ntoskrnl,+module,+loaddll` shows no `unimplemented function` warnings
- [ ] DX11 mode renders at expected FPS (see `docs/performance.md`)

---

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

| Workflow | Trigger | Purpose |
|---|---|---|
| `build.yml` | Push / Pull Request | Build patched Wine, run tests, verify patches apply cleanly |
| `nightly.yml` | Schedule (daily) | Nightly build with latest patches, publish artifacts to GitHub Releases |
| `update-wiki.yml` | Push to `docs/` | Generate and sync project wiki from `docs/` markdown |

### 5.2 Build Workflow (`build.yml`)

```yaml

# .github/workflows/build.yml (simplified)

name: Build
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config
      - name: Build patched Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: |
          python -m pytest tests/ -v
      - name: Verify patches apply
        run: |
          cd build/wine-src
          git apply --check ../../patches/stage1-macos/*.patch
          git apply --check ../../patches/stage2-dwproton/*.patch
```yaml

### 5.3 Nightly Workflow (`nightly.yml`)

```yaml

# .github/workflows/nightly.yml (simplified)

name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Build
        run: ./scripts/build-wine.sh all
      - name: Package
        run: ./scripts/package.sh
      - name: Publish nightly
        uses: softprops/action-gh-release@v1
        with:
          tag_name: nightly-${{ github.sha }}
          prerelease: true
          files: |
            FineWine-Patcher.app.zip
            Arknights.Endfield.app.zip
```bash

### 5.4 Wiki Generator (`update-wiki.yml`)

```yaml
name: Update Wiki
on:
  push:
    paths:
      - 'docs/**'
    branches: [main]

jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python .github/scripts/generate-wiki.py
      - uses: actions/github-script@v6
        with:
          script: |
            // Push generated wiki pages
```python

### 5.5 CI Environment

| Setting | Value |
|---|---|
| **Runner** | `macos-latest` (

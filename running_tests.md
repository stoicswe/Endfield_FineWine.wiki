# Endfield_FineWine Development Documentation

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
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** | M1/M2/M3/M4 chips |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 | |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` | Required for x86_64 Wine under ARM64 |
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) | Wine ABI must match |
| **Xcode CLT** | `xcode-select --install` | Command Line Tools |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) | Package manager |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 | |

### Dependencies (Homebrew)

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional build dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

### Build Toolchain Setup

```bash

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison

# Set up environment (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Building Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

**Important Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain
- **Minimal build:** No bundled fonts/TLS/graphics libs — we swap only 3 core modules into CrossOver
- **Patch set:** See `patches/README.md` for what each patch does

---

## Coding Standards and Guidelines

### Patch Format

All patches follow the Wine patch convention and are stored in `patches/x64/`:

```text
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,18 @@
 case 0x1F:
- /* decode multi-byte NOP length and skip */
- {
- // modrm, SIB, displacement decoding
- RIP += instruction_length;
- }
- break;
```css

### Naming Conventions

- **Patch files:** `XX-description.patch` where XX is a 4-digit number (0001, 0002, etc.)
- **Module files:** `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` (the three swapped modules)
- **Script files:** Lowercase with underscores (e.g., `build-wine.sh`, `swap-into-crossover.sh`)

### Code Style

- **Indentation:** 4 spaces (no tabs)
- **Line length:** Keep under 120 characters where possible
- **Comments:** Explain the "why", not just the "what"
- **Header guards:** Use `#pragma once` for new headers
- **Error handling:** Check return values; use `ERR` macro for Wine-specific errors

### Patch Application

```bash

# Apply patches to Wine source

cd build/wine-src
git apply --3way patches/x64/stage1-macos/0001-nop-skip.patch
git apply --3way patches/x64/stage2-dwproton/0001-int3-spoof.patch
```bash

### Verification

```bash

# Verify patches applied cleanly

git apply --check patches/x64/stage1-macos/*.patch

# Check for whitespace issues

git diff --stat
```text

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── docs/                    # User documentation
├── patches/               # Wine patch inventory
├── scripts/               # Build/swap/bottle/launch/capture scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── .github/               # CI/CD workflows
├── build/                 # Build output directory
├── LICENSE                # GNU GPL-3.0-or-later
└── README.md              # Quick start guide
```text

### Key Source Directories

```text
patches/
├── x64/
│   ├── stage1-macos/      # Rosetta 2 bug fixes (NOP skip + privileged instr)
│   ├── stage2-dwproton/   # dw-proton ACE patches
│   └── stage2-dwproton/ace-core/  # ACE-CORE driver fixes
├── ARM/                 # ARM64 CrossOver patches
└── README.md            # Patch licensing info

scripts/
├── build-wine.sh        # Wine build orchestrator
├── swap-into-crossover.sh  # Deploy patched modules into CrossOver
├── create-bottle.sh     # Create game bottle
├── launch-endfield.sh   # Launch script
├── 01-capture-failure.sh  # Failure capture helper
└── README.md            # Script documentation

patcher-app/
├── FineWinePatcher.xcproj  # SwiftPM project
├── Sources/
│   ├── FineWinePatcher/    # Main patcher logic
│   └── ModChain/           # Mod chain support
└── Tests/                # Unit tests
```text

### Core Architecture

The project implements a **surgical module swap** approach:

1. **Build minimal 64-bit Wine** from CrossOver 26.3 source
2. **Swap only 3 core modules** into CrossOver.app:
  - `ntdll.so` — Rosetta signal handling, NOP skip, QPC timing
  - `kernel32.dll` — `KiUser*Dispatcher` int3 spoof
  - `ntoskrnl.exe` — 17 emulated NT kernel functions

3. **Keep stock CrossOver** for all other libraries (graphics, audio, window management)

### Module Swap Architecture

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Translation Pipeline

```python
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ├──→ ACE Anti-Cheat (ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys)
    │
    ├──→ VMProtect/TenProtect protector (EndfieldBase.dll)
    │
    └──→ Graphics
        ├── DXMT (D3D11 → Metal) — Recommended
        ├── D3DMetal (GPTK) — Optional upgrade
        └── DXVK (D3D11 → Vulkan → MoltenVK)
```text

---

## Testing Procedures

### Test Infrastructure

The project includes comprehensive testing support:

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Launch with debug logging

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight logging (only error channels)

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

### Test Coverage

| Test Type | Coverage | Status |
|-----------|----------|--------|
| **Unit tests** | `patcher-app/Tests/` | 9 tests for ModChain |
| **Integration tests** | Manual play testing | ✅ Working to login screen |
| **Regression tests** | Compare against known baselines | ✅ Milestone 1 done |
| **Performance tests** | FPS, memory, thermal metrics | ✅ Documented in performance.md |

### Experiment Plan (from docs/06-experiment-plan.md)

Experiments are ordered cheapest-first, runtime/configuration changes only:

| Exp | Config | Result |
|-----|--------|--------|
| A1 | Install XXMI + EFMI in bottle | Not yet run |
| A2 | `WINEDEBUG=+loaddll` observation | Not yet run |
| B1 | `d3dcompiler_47=n,b` override | Not yet run |
| B2 | Add `d3d11` and `dxgi` overrides | Not yet run |
| C1 | Switch bottle backend to DXMT | Not yet run |
| L1–L5 | Load-ordering experiments | Not yet run |

### Success Criteria

- Game reaches login screen ✅
- ACE anti-cheat passes ✅
- Graphics render through D3DMetal/DXMT ✅
- No crashes during extended play ✅

---

## CI/CD Pipeline

### GitHub Workflows

The repository uses GitHub Actions for CI/CD:

```yaml

# .github/workflows/build.yml

name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Homebrew
        uses: Homebrew/actions/setup-homebrew@v2
      - name: Install dependencies
        run: brew install ...
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: ./scripts/test-suite.sh
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - ...build and test...
      - ...generate wiki documentation...
      - ...upload artifacts...
```yaml

### Workflow Triggers

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push/PR to main | Validate changes |
| `nightly.yml` | Daily cron | Continuous integration |
| `update-wiki.yml` | On wiki changes | Generate wiki docs |

### CI Checks

1. **Build validation** — Wine compiles without errors
2. **Patch application** — All patches apply cleanly
3. **Module swap** — CrossOver bundle verifies
4. **Test suite** — All unit tests pass
5. **Wiki generation** — Documentation updates successfully

### Artifact Management

- Build logs stored in `build/*.log`
- Debug captures in `~/endfield-debug/<timestamp>/`
- Wiki auto-generated from docs/
- Release artifacts signed and verified

---

## Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the roadmap** in `project-information/09-implementation-roadmap.md`
3. **Check current status** in `project-information/13-working-solution.md`
4. **Understand the failure** from `project-information/10-milestone-1-results.md`

### Contribution Workflow

```bash

# 1. Create a feature branch

git checkout -b feature/xxx

# 2. Make changes following coding standards

# 3. Run tests locally

./scripts/run-tests.sh

# 4. Commit with descriptive message

git commit -m "feat: add xxx support"

# 5. Push to your fork

git push origin feature/xxx

# 6. Open a Pull Request

# - Fill PR template

# - Link to related issues

# - Reference roadmap milestone

```text

### PR Requirements

- [ ] **Tests pass** locally and in CI
- [ ] **Documentation updated** if user-facing
- [ ] **Code follows project conventions**
- [ ] **No license violations** (patches remain LGPL-2.1-or-later)
- [ ] **Rebase against latest main** before merging
- [ ] **Squash commits** if requested

### Code of Conduct

- Be respectful and constructive
- Assume good faith
- Focus on the technical problem
- No harassment or discrimination
- Follow the project's ethical guidelines (compatibility work only, no DRM circumvention)

### Licensing

- **Original project tooling, scripts, documentation:** GNU GPL-3.0-or-later
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license)
- **dw-proton patches:** Retain upstream authors' rights
- **This repo

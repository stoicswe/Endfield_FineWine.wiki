# Endfield_FineWine Development Documentation

This document provides comprehensive development guidelines for the Endfield_FineWine project, which enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine build.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Build Process](#build-process)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#ci-cd-pipeline)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Release Process](#release-process)
11. [Code Review Procedures](#code-review-procedures)
12. [Development Tools and Resources](#development-tools-and-resources)

---

## Project Overview

Endfield_FineWine provides patches to CrossOver's Wine implementation to enable Arknights: Endfield to run on Apple Silicon Macs. The project focuses on:

- **Anti-cheat compatibility**: Patches to allow ACE (Anti-Cheat Expert) to function properly
- **Protector bypass**: Fixes for VMProtect/TenProtect anti-tamper measures
- **Graphics optimization**: Enabling proper DirectX 11 to Metal translation
- **Deployment automation**: Scripts to build, patch, and deploy the customized CrossOver

**Key Characteristics:**
- Built from Wine source (minimal 64-bit-only build)
- Deploys only 3 core modules into CrossOver: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`
- Does not redistribute CrossOver, Wine, or the game itself
- Licensed under MIT for scripts/documentation, LGPL-2.1-or-later for patches

---

## Development Environment Setup

### Prerequisites

| Requirement | Specification |
|-------------|---------------|
| **Hardware** | Apple Silicon (M-series) Mac; Intel not supported |
| **OS** | macOS 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically licensed version from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Development Tools** | Xcode Command Line Tools (`xcode-select --install`), Homebrew ([brew.sh](https://brew.sh)) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~10 min on 10-core M4, 1.5-2.5 hours on CI runners |

### Initial Setup

```bash

# Install prerequisites

xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config

# Clone repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Verification

Verify your environment meets requirements:
```bash

# Check architecture

uname -m  # Should show arm64

# Check macOS version

sw_vers -productVersion

# Verify Rosetta 2 is installed

pgrep oahd  # Should show Rosetta daemon running

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```python

---

## Project Structure

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/          # Python automation scripts
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/        # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/              # Wine patches (LGPL-2.1-or-later)
│   ├── README.md         # Patch licensing and attribution
│   ├── stage1-macos/     # Rosetta 2 fixes
│   ├── stage2-dwproton/  # dw-proton anti-cheat ports
│   └── ace-core/         # ACE-CORE regression fixes
├── scripts/              # Build, deployment, and utility scripts
│   ├── build-wine.sh     # Main build orchestrator
│   ├── swap-into-crossover.sh  # Module deployment
│   ├── create-bottle.sh  # Bottle creation and game setup
│   ├── launch-endfield.sh # Game launch script
│   ├── 01-capture-failure.sh # Debug logging helper
│   └── README.md         # Script documentation
├── tests/                # Test suite
│   └── test-msync-waitall.py
├── patcher-app/          # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   └── Tests/
├── docs/                 # User-facing documentation
│   ├── installation.md
│   ├── performance.md
│   ├── technical.md
│   └── troubleshooting.md
├── project-information/  # Deep technical research
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 12-stage1-protector-fault.md
│   └── 14-ace-core-regression.md
└── mod-injection/        # Mod injection research (XXMI/EFMI)
    ├── 01-xxmi-efmi-mod-loading.md
    ├── 07-load-ordering-and-chaining.md
    └── 08-patcher-integration-plan.md
```javascript

### Key Architectural Components

1. **Core Patches** (`patches/`):
  - Stage 1: Rosetta 2 signal handling fixes (`signal_x86_64.c`)
  - Stage 2: dw-proton anti-cheat ports (17 `ntoskrnl.exe` functions, `KiUser*Dispatcher` spoof, QPC timing)
  - ACE-CORE: Kernel image integrity fixes for newer ACE drivers

2. **Build System** (`scripts/`):
  - Minimal 64-bit-only Wine build (avoids `win32on64` complexity)
  - Surgical module swap (only 3 critical modules replaced)
  - Automatic re-signing and quarantine removal

3. **Deployment Tools**:
  - `FineWine Patcher.app`: GUI equivalent of build/deploy scripts
  - Launch aliases: Direct wine path to bypass launcher Chromium issues

---

## Coding Standards and Guidelines

### Shell Scripts (`scripts/`)

- **Shebang**: `#!/usr/bin/env bash` for portability
- **Error Handling**: `set -euo pipefail` where appropriate
- **Logging**: Informative echo statements with clear section headers
- **Idempotency**: Scripts designed to be safely re-runnable
- **Environment Variables**: UPPER_CASE with descriptive names
- **Path Handling**: Use absolute paths where possible, quote all variables

### Python Scripts (`.github/scripts/`)

- **Style**: Follow PEP 8 with 79-character line limit
- **Documentation**: Docstrings for all functions and classes
- **Error Handling**: Explicit exceptions with meaningful messages
- **Dependencies**: Minimal external dependencies (standard library preferred)
- **Testing**: Unit test coverage for core logic

### Swift Code (`patcher-app/`)

- **Style**: Follow Swift API Design Guidelines
- **Naming**: Descriptive, camelCase for variables/functions, PascalCase for types
- **Error Handling**: Proper use of `throws` and `do-try-catch`
- **UI**: Declarative SwiftUI with clear separation of concerns
- **Dependencies**: Minimal external packages, prefer Apple frameworks

### Documentation

- **Format**: Markdown with consistent heading hierarchy
- **Clarity**: Clear section separation with descriptive headers
- **Examples**: Code blocks with syntax highlighting where relevant
- **Links**: Relative links for internal documentation, absolute for external
- **Callouts**: Use blockquotes (`> [!NOTE]`, `> [!WARNING]`, etc.) for emphasis

---

## Build Process

### Full Build (Recommended)

```bash

# One-step build: deps -> fetch -> patch -> configure -> build

./scripts/build-wine.sh all
```bash

### Step-by-Step Build (For Debugging)

```bash

# 1. Install Homebrew dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# 3. Apply all patches

./scripts/build-wine.sh apply

# 4. Configure build (64-bit-only under Rosetta)

./scripts/build-wine.sh configure

# 5. Compile Wine

./scripts/build-wine.sh build
```yaml

### Build Output

- Location: `build/wine-build64/`
- Key artifacts:
  - `dlls/ntdll/ntdll.so`
  - `dlls/kernel32/x86_64-windows/kernel32.dll`
  - `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe`

### Build Notes

- **No `cx-llvm` required**: Endfield is 64-bit-only, so standard toolchain suffices
- **Minimal build**: Only essential components built (no bundled fonts/TLS/graphics libs)
- **Rosetta host**: Build runs under `arch -x86_64` to produce x86_64 binaries for Rosetta translation
- **Clean state**: Each step can be run independently; intermediate states preserved

---

## Testing Procedures

### Unit Tests

```bash

# Run the test suite

python3 tests/test-msync-waitall.py
```python

### Debug Logging

Endfield_FineWine provides multiple levels of debug logging:

```bash

# Light debugging (Wine errors only - safe for continuous use)

DEBUG=light ./scripts/launch-endfield.sh

# Full debugging (verbose CrossOver log - use temporarily)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all
```bash

### Failure Capture

For bug reporting, use the dedicated capture script:

```bash

# Capture comprehensive failure logs

./scripts/01-capture-failure.sh

# Customize capture directory

OUTDIR=~/my-debug-logs ./scripts/01-capture-failure.sh
```html

The capture script:
- Attaches to the CrossOver wine process
- Captures stdout/stderr with timestamps
- Includes process and module information
- Saves logs to `~/endfield-debug/<timestamp>/`

### Common Test Scenarios

1. **Basic Launch**: Verify game reaches login screen
2. **Graphics Backend**: Test DXMT (`-force-d3d11`) vs D3DMetal
3. **Mod Loading**: Verify EFMI mods load correctly with chain support
4. **Anti-cheat**: Confirm ACE services initialize without driver error 13
5. **Performance**: Monitor FPS and resource usage during gameplay

---

## CI/CD Pipeline

Endfield_FineWine uses GitHub Actions for continuous integration and delivery:

### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push to main, pull requests | Build patched Wine and create release artifacts |
| `nightly.yml` | Nightly schedule | Build from latest source for testing |
| `update-wiki.yml` | Push to main | Generate and update project wiki |

### Build Workflow (`build.yml`)

1. **Environment Setup**:
  - macOS-latest runner
  - Apple Silicon (M1) equivalent
  - Rosetta 2 enabled via build scripts

2. **Build Steps**:
  - Checkout repository
  - Install dependencies (Homebrew)
  - Run `./scripts/build-wine.sh all

# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Hardware** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | Licensed from CodeWeavers |
| **Xcode CLT** | `xcode-select --install` | Required for build tools |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | `brew.sh` |
| **Disk space** | ~5 GB for build tree | Build takes ~20-60 min |

### Required Tools Installation

```bash

# Install Homebrew dependencies

brew install bison gnutls mingw-w64 meson pkg-config \
  flex freetype sdl2 molten-vk

# Install Rosetta 2 (if not already)

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Initialize submodules if needed

git submodule update --init --recursive

# Verify build environment

which bison        # Must be ≥ 3.0 (brew install bison)
which clang        # Apple/clang or gcenx/wine/cx-llvm
which meson        # brew install meson
```text

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: Inline as `[confidence: high/medium/low]` on claims
- **macOS-specific unknowns**: Called out explicitly with `⚠️ VERIFIER CAUTION`
- **Code blocks**: Use triple backticks with appropriate language specifiers
- **Mermaid diagrams**: For architecture flows and decision trees
- **Version tracking**: All patches and scripts versioned in `patches/README.md`

### Shell Script Guidelines

```bash

# !/usr/bin/env bash

set -euo pipefail

# Required: error handling

trap 'echo "Error on line $LINENO" >&2' ERR

# Convention: use `arch -x86_64` for x86_64 builds under Rosetta

export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"

# Convention: verbose logging for debugging

log() {
    local level="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$level] $*" >> /tmp/endfield-build.log
}

# Convention: always backup before modifying

backup_file() {
    local src="$1"
    cp --no-preserve=all -a "$src" "${src}.bak.$(date +%Y%m%d%H%M%S)"
}
```python

### Python Script Guidelines

```python

# !/usr/bin/env python3

"""Example Python script following project conventions."""

import logging
import sys

# Project-standard logging setup

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(name)s: %(message)s',
    handlers=[logging.StreamHandler(sys.stdout)]
)
logger = logging.getLogger(__name__)

# Type hints for all function signatures

def configure_wine(bottle_path: str, backend: str) -> None:
    """Configure graphics backend for a CrossOver bottle."""
    ...

# Docstrings follow NumPy format

def build_wine() -> None:
    """Build patched Wine from source.
    
    Returns
    -------
    None
        Build artifacts placed in build/ directory.
    
    Raises
    ------
    RuntimeError
        If build dependencies are missing.
    """
    ...
```text

### Documentation Conventions

- **Mermaid diagrams** for architecture flows
- **Confidence tags** `[confidence: high/medium/low]` on claims
- **VERIFIER CAUTION** markers for adversarially fact-checked findings
- **Numbered references** to documentation sections (e.g., `[02]`, `[13]`)
- **Code examples** in language-specific blocks with explanations

## 3. Project Structure and Architecture

```text
Endfield_FineWine/
├── .github/                    # CI/CD workflows
├── docs/                       # Technical documentation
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
│   ├── graphics-performance.md
│   ├── installation.md
│   ├── troubleshooting.md
│   └── performance.md
├── patches/                    # Wine module patches (LGPL)
│   ├── stage1-macos/           # Rosetta 2 bug fixes
│   ├── stage2-dwproton/        # ACE anti-cheat patches
│   └── README.md               # Patch licensing info
├── scripts/                    # Build/deploy/launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── README.md
├── patcher-app/              # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── tests/                      # Test suite
│   └── test-msync-waitall.py
└── README.md                   # Project overview + quick start
```text

### Key Architecture Components

#### 1. Rosetta 2 Bug Fixes (Critical Path)

- **Fix 1**: Decode and skip multi-byte `0F 1F` NOP instructions in `signal_x86_64.c`
- **Fix 2**: Classify `mov cr3` as privileged instruction, deliver `EXCEPTION_PRIV_INSTRUCTION`
- Both fixes in `dlls/ntdll/unix/signal_x86_64.c`

#### 2. Anti-Cheat Port (dw-proton)

- 17 `ntoskrnl.exe` kernel backports
- `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
- `NtDelayExecution` QPC timing loops in `ntdll.so`
- Stage-2 `ace-core/` patches for late-2026 ACE-CORE driver

#### 3. Graphics Translation Pipeline

- **DXMT**: DirectX 11 → Metal (recommended backend)
- **D3DMetal**: DirectX 11/12 → Metal (GPTK-dependent)
- **DXVK**: DirectX → Vulkan → MoltenVK (fallback)
- CrossOver's `cxcompatdb.so` handles per-process backend selection

#### 4. Module Swap Architecture

Only 3 core modules swapped into CrossOver:
- `ntdll.so` - Rosetta fixes + QPC timing
- `kernel32.dll` - int3 dispatcher spoof
- `ntoskrnl.exe` - 17 emulated kernel functions

All other libraries remain stock CodeWeavers binaries.

## 4. Testing Procedures

### Test Suite

The project includes one primary test:

```python

# tests/test-msync-waitall.py

"""Test MSync waitall behavior under CrossOver Wine."""
import subprocess
import time

def test_msync_waitall():
    """Verify MSync synchronization works correctly."""

# ... test implementation

    pass
```python

### Testing Methodology

1. **Unit tests**: Script-level validation (e.g., `test-msync-waitall.py`)
2. **Integration tests**: Full build → swap → launch pipeline
3. **End-to-end tests**: Game launch and playability verification

### Test Commands

```bash

# Run the MSync test

python3 tests/test-msync-waitall.py

# Verify build artifacts

ls -la build/wine-build64/

# Test bottle creation

./scripts/create-bottle.sh
```bash

### Debug Logging

```bash

# Lightweight log (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# With debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children --cx-app "$TARGET"
```python

## 5. CI/CD Pipeline

### GitHub Actions Workflows

The project has three primary workflows:

```yaml

# .github/workflows/build.yml

name: Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up dependencies
        run: |
          brew install bison gnutls mingw-w64 meson
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Verify build
        run: |
          ls build/wine-build64/dlls/ntoskrnl.exe/
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly
on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily
jobs:
  nightly-build:
    runs-on: macos-latest
    steps:
      - ...same as build workflow
      - name: Run tests
        run: python3 tests/test-msync-waitall.py
```python

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki
on:
  push:
    branches: [main]
jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - ...build steps
      - name: Generate wiki
        run: ./scripts/generate-wiki.py
```python

### CI/CD Pipeline Stages

1. **Build**: Compile patched Wine from source
2. **Swap**: Deploy patched modules into CrossOver app bundle
3. **Test**: Run test suite + manual verification
4. **Deploy**: Generate release artifacts (patcher app, docs)
5. **Publish**: Upload to GitHub Releases

### Pipeline Verification

- All workflows must pass on `macos-latest` runner
- Build artifacts verified against checksums
- Test suite must achieve 100% pass rate before release

## 6. Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Create a feature branch**: `git checkout -b feature/short-description`
3. **Run existing tests**: `python3 tests/test-msync-waitall.py`
4. **Follow coding standards** from Section 2

### Development Workflow

```bash

# 1. Set up environment

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile Wine

# 2. Deploy patched Wine

./scripts/swap-into-crossover.sh  # Create patched CrossOver app

# 3. Create bottle and install game

./scripts/create-bottle.sh        # Create "Arknights Endfield" bottle

# Then install Gryphline launcher via CrossOver GUI

# 4. Test and iterate

./scripts/launch-endfield.sh      # Launch the game
```html

### Commit Message Convention

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semi-colons, etc.
- `refactor`: Code refactoring
- `test`: Adding missing tests
- `chore`: Updating build scripts, etc.

### Pull Request Process

1. **Open PR** against `main` branch
2. **Must pass CI**: All GitHub Actions green
3. **Require 2 approvals** from maintainers
4. **Squash and merge** only after all checks pass
5. **Tag release** after merge: `v1.2.3`

## 7. Debugging and Troubleshooting

### Common Issues and Solutions

| Issue | Symptom | Fix |
|-------|---------|-----|
| **Damaged bundle** | `CrossOver_Endfield_Patch is damaged` | Re-run `swap-into-crossover.sh` which re-seals the bundle |
| **ACE "driver error 13"** | Game won't launch past protector | Verify patched ntdll.so/kernel32.dll/ntoskrnl.exe loaded |
| **White/blank screen** | After game update | Re-select DirectX 11 in launcher settings |
| **Launcher crash** | Gryphline launcher closes immediately | Use direct `wine --cx-app` path instead of GUI Start |
| **Memory-pressure freeze** | 16 GB Mac, swap climbs past 6 GB | Quit background apps, lower texture quality |
| **DLSS black screen** | DXMT 0.80 with CrossOver 26.3 | Use TAAU or FSR3; DLSS needs NGX fix |

### Debug Logging Commands

```bash

# Capture full debug log

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  ./scripts/launch-endfield.sh

# Lightweight error log

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children --cx-app "$TARGET" > wine.log 2>&1

# With module loading tracing

WINEDEBUG=+loaddll ./scripts/launch-endfield.sh
```bash

### Instrumentation Points

```bash

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"

# GPU utilization

sysctl vm.swapusage

# Memory pressure

memory_pressure | tail -1

# IO Accelerator stats

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Shader compilation sampling

sample "$(pgrep -f 'Endfield\.exe' | head -1)" 5 1
```bash

## 8. Build and Release Processes

### Build Process

```bash

# Full build from scratch

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./

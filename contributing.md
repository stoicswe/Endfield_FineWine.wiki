# Endfield_FineWine Development Documentation

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools and Resources](#development-tools-and-resources)

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | Licensed from CodeWeavers |
| **Xcode CLT** | `xcode-select --install` | Command line tools |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon, `/opt/homebrew` |
| **Dependencies** | `bison` (≥3.0), `mingw-w64`, `meson`, `pkg-config`, `flex`, `git`, `make` | `brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config` |

### Cloning and Initial Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Install system dependencies

brew install freetype gnutls molten-vk sdl2

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license
```bash

### Building the Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Install build dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine under Rosetta
./scripts-build-wine.sh build      # make -j to build
```python

**Important Notes:**
- Build runs under `arch -x86_64 bash` (Rosetta host)
- No `cx-llvm`/`win32on64` needed - Endfield is 64-bit only
- Minimal build (no bundled fonts/TLS/graphics libs)
- Patch set and purposes: [patches/README.md](../patches/README.md)

### Deploying into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath for D3DMetal support

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

---

## Coding Standards and Guidelines

### Python Script Standards

All scripts in `.github/scripts/` follow these conventions:

```python

# !/usr/bin/env python3

"""Script description following project conventions."""

import sys
import subprocess
import os
from pathlib import Path

def main():
    """Entry point for script execution."""

# Parse arguments

# Execute steps

# Report status

    pass

if __name__ == "__main__":
    main()
```javascript

**Key conventions:**
- Docstrings for all functions
- Type hints where practical
- Error handling with descriptive messages
- Logging via `sys.stderr` for progress, `print()` for status
- Exit codes: 0 for success, non-zero for failures
- `--help` flag support where applicable

### Shell Script Standards

Scripts in `scripts/` follow POSIX-compliant shell with these patterns:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Global configuration

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Logging functions

log_info() { echo "[INFO] $*" >&2; }
log_error() { echo "[ERROR] $*" >&2; }

# Error handling

handle_error() {
    log_error "Failed at line $1: $2"
    exit 1
}
trap 'handle_error $LINENO "$BASH_COMMAND"' ERR
```python

**Key conventions:**
- `set -euo pipefail` at top
- `SCRIPT_DIR` and `PROJECT_ROOT` variables
- Descriptive error messages
- Progress bars with terminal UI when `NO_UI=1` not set
- Full logs written to `build/<step>.log`
- Piped output/CI gets plain log; set `NO_UI=1` to force it

### Patch File Conventions

Patches in `patches/` follow Wine patch format:

```text
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,14 @@
  case TRAP_0F1F:
- /* Decode multi-byte NOP length and skip */
- len = decode_nop_length(opcode);
- RIP += len;
- return;
```python

**Key conventions:**
- Clear commit messages in patch headers
- `#ifdef __x86_64__` guards where architecture-specific
- Comments explaining the "why" not just the "what"
- No trailing whitespace changes

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   └── scripts/              # Build/deploy/capture scripts
├── docs/                     # Comprehensive documentation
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
│   ├── graphics-performance.md
│   ├── installation.md
│   ├── notproton.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   └── ...
├── patches/                  # Wine patch set
│   ├── stage1-macos/         # Rosetta 2 bug fixes
│   ├── stage2-dwproton/      # dw-proton ACE patches
│   └── stage2-dwproton/ace-core/  # ACE-CORE regression fixes
├── scripts/                  # Build/deploy/capture scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   └── ...
├── patcher-app/              # FineWine Patcher.app (SwiftUI)
│   ├── Sources/
│   ├── Tests/
│   └── ...
├── LICENSE                   # GNU GPL-3.0-or-later
├── CONTRIBUTING.md           # Contribution guidelines
├── README.md                 # User-facing quick start
└── ...
```text

### Core Architecture

The project solves three independent compatibility layers:

1. **VMProtect/TenProtect Protector** (`EndfieldBase.dll`)
  - Fixed by Rosetta 2 signal handler patches in `dlls/ntdll/unix/signal_x86_64.c`
  - Two novel bug fixes: `0F 1F` NOP skip and `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`

2. **ACE Anti-Cheat Expert**
  - Ported from dw-proton (Dawn Winery) Linux patches
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing reimplementation

3. **Graphics Translation Pipeline**
  - DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` recommended
  - D3DMetal (GPTK4 optional upgrade)
  - Vulkan via patched MoltenVK
  - Four `d3d11.dll` implementations in CrossOver: wined3d, D3DMetal shim, DXMT, DXVK

### Module Swap Architecture

Instead of rebuilding entire CrossOver, the project:

1. Builds minimal 64-bit-only Wine from source
2. Swaps only 3 core modules into CrossOver copy:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (17 em-backports)
3. Injects `@loader_path/../../../lib64` rpath into `ntdll.so` for D3DMetal
4. Re-signs bundle with ad-hoc signature

**Module responsibilities:**
| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## Testing Procedures

### Test Structure

The project includes tests verified via `patcher-app/Tests/`:

```bash

# Run patcher app tests

cd patcher-app
swift test
```text

**Test coverage includes:**
- Mod chain integration tests (9 tests in `ModChainTests.swift`)
- Apply/re-apply idempotence
- Commented-example preservation
- User-chain replaced + restored
- No `[System]` error
- Byte-identical revert
- CRLF preserved
- Backend parsing

### Manual Testing Workflow

```bash

# Capture failure logs for debugging

./scripts/01-capture-failure.sh

# With debug channels

DEBUG=1 ./scripts/launch-endfield.sh    # Full CrossOver log
DEBUG=light ./scripts/launch-endfield.sh # Wine errors only

# Environment variable for logging

CX_LOG="$HOME/endfield-debug/cxlog.txt" ./scripts/launch-endfield.sh

# Common diagnostic commands

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

### Test Scenarios

| Scenario | Expected Outcome |
|----------|-----------------|
| Fresh install via Patcher.app | Game reaches login screen |
| DXMT + `-force-d3d11` backend | ~120 FPS on M4 Pro |
| GPTK4 + D3DMetal | 120 FPS, ~50% less RAM |
| Vulkan renderer | Works via patched MoltenVK |
| Launcher via GUI | Crashes (workaround: direct `wine` path) |
| Steam/NotProton integration | Register via `./scripts/notproton-register.sh` |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project has three primary workflows defined in `.github/workflows/`:

1. **`build.yml`** - Build and test patched Wine
  - Triggers on push to main branch
  - Runs on `macos-latest` runner
  - Executes `./scripts/build-wine.sh all`
  - Verifies build artifacts

2. **`nightly.yml`** - Nightly builds and updates
  - Runs daily at midnight
  - Updates wiki documentation
  - Checks for new CrossOver releases
  - Runs test suite

3. **`update-wiki.yml`** - Wiki documentation generation
  - Regenerates documentation from source
  - Validates markdown formatting
  - Checks for broken links

### CI Pipeline Steps

```yaml

# Simplified build.yml excerpt

name: Build and Test

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-wine

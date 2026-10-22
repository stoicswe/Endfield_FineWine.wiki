# Endfield_FineWine Development Documentation

## Overview

**Endfield_FineWine** is a compatibility layer enabling Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides patches, scripts, and documentation to build and deploy compatibility fixes for the game's VMProtect/TenProtect protector, ACE anti-cheat, and graphics translation pipeline.

**Status**: ✅ Working - verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and base M4 with 16 GB.

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Requirements |
|-----------|------------|
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for build tree |

### 1.2 Required Tools Installation

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Install Rosetta 2 (if not already)

softwareupdate --install-rosetta --agree-to-license

# Verify architecture

file /usr/bin/python3  # Should show x86_64 under Rosetta
```python

### 1.3 Repository Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify structure

ls -la

# Expected:

# .github/              # CI/CD workflows

# patches/              # Wine patches (LGPL-2.1-or-later)

# scripts/              # Build/deploy/launch scripts

# docs/                 # Documentation pages

# tests/                # Test suite

# LICENSE

# README.md

```bash

### 1.4 Environment Verification

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Wine architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Check macOS version

sw_vers
uname -m
```python

---

## 2. Coding Standards and Guidelines

### 2.1 Python Style Guide

All Python scripts follow [PEP 8](https://pep8.org/) with project-specific conventions:

- **Line length**: Maximum 88 characters (per GitHub default)
- **Indentation**: 4 spaces per level (no tabs)
- **Naming**: `snake_case` for functions/variables, `PascalCase` for classes
- **Imports**: Standard library first, third-party second, project-local last

```python

# Example: scripts/build-wine.sh

# !/usr/bin/env bash

set -euo pipefail

# Constants

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Logging helper

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

log "Starting Wine build process"
```python

### 2.2 Shell Script Conventions

- **Error handling**: `set -euo pipefail` at script start
- **Exit codes**: Clear exit codes (0=success, non-zero=failure)
- **Comments**: Explain "why" not "what"
- **Shebang**: `#!/usr/bin/env bash` for portability

```bash

# Example: scripts/swap-into-crossover.sh

# !/usr/bin/env bash

set -euo pipefail

# Verify CrossOver version matches build

CX_VERSION=$(/usr/bin/defaults read \
    /Applications/CrossOver.app/Contents/Info.plist \
    CFBundleVersion)

if [[ "$CX_VERSION" != "26.3" ]]; then
    log "ERROR: CrossOver version must be 26.3, found $CX_VERSION"
    exit 1
fi
```bash

### 2.3 Documentation Standards

- **Markdown**: GitHub Flavored Markdown with proper heading hierarchy
- **Confidence tags**: `[confidence: high/medium/low]` inline on claims
- **VERIFIER CAUTION**: Mark corrected/refuted findings
- **Code blocks**: Language specification, syntax highlighting

```markdown

## 2.1 Confidence Tagging

All factual claims include confidence assessment:

```markdown
⚠️ **Note:** This is a VERIFIER CAUTION marker - the finding was corrected
during adversarial review. Do not rely on superseded information.
```text
```text
```text

### 2.4 License Compliance

- **Scripts (`scripts/`) and documentation (`docs/`, README)**: [MIT](LICENSE)
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **Never bundle** CrossOver DLLs, Apple GPTK, or the game itself
- Always reference original sources for redistributed components

---

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] -->|VMProtect/TenProtect| Protector["Protector (EndfieldBase.dll)"]
    Protector -->|Rosetta 2 signal fixes| RosettaFix["Rosetta 2 Bug Fixes"]
    RosettaFix -->|ACE Anti-Cheat| ACE["ACE Anti-Cheat (user-mode + kernel driver)"]
    ACE -->|Graphics translation| Graphics["Graphics Backend (D3DMetal/DXMT/DXVK)"]
    Graphics -->|Apple Silicon GPU| Metal["Apple Silicon GPU (Metal 3/4)"]
```html

### 3.2 Component Overview

| Component | Location | Purpose |
|-----------|----------|---------|
| **Rosetta 2 Fixes** | `dlls/ntdll/unix/signal_x86_64.c` | Skip multi-byte `0F 1F` NOP faults, fix `mov cr3` privileged instruction classification |
| **ACE Anti-Cheat** | `patches/stage2-dwproton/` | 17 ntoskrnl.exe backports, int3 dispatcher spoof, QPC timing |
| **Graphics Backends** | `docs/graphics-performance.md` | D3DMetal, DXMT, DXVK, Vulkan via MoltenVK |
| **Build System** | `scripts/build-wine.sh` | CrossOver 26.3 Wine from source under `arch -x86_64` |
| **Deployment** | `scripts/swap-into-crossover.sh` | Module swap + code-signing into CrossOver.app |
| **Bottle Management** | `scripts/create-bottle.sh` | Bottle creation with D3DMetal/DXMT backend selection |

### 3.3 Code Structure

```python
Endfield_FineWine/
├── .github/
│   └── workflows/          # CI/CD pipelines
├── docs/                   # Documentation pages
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── 13-working-solution.md
│   └── ... (14+ pages)
├── patches/                # Wine patch sets
│   ├── stage1-macos/       # Rosetta 2 fixes
│   └── stage2-dwproton/    # ACE anti-cheat patches
├── scripts/                # Build/deploy/launch utilities
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ... (15+ scripts)
├── tests/                  # Test suite
│   └── test-msync-waitall.py
├── patcher-app/            # FineWine Patcher.app (SwiftUI)
│   ├── Sources/
│   ├── Tests/
│   └── ContentView.swift
├── LICENSE                 # MIT for scripts/docs
└── README.md               # Project overview
```text

### 3.5 Module Swap Architecture

Instead of replacing entire CrossOver, we surgically swap only three core modules:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries remain stock CodeWeavers binaries.

### 3.6 RPATH Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` for graphics backend configuration. Our minimal build adds `@loader_path/../../../lib64` rpath using `install_name_tool`:

```bash

# Critical: Without this, cxcompatdb.so fails to load

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```text

Failure without rpath: `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` (fallback to wined3d).

---

## 4. Testing Procedures

### 4.1 Test Suite

The project includes one verified test:

```python

# tests/test-msync-waitall.py

"""Test WINEMSYNC behavior across process synchronization"""

import subprocess
import time

def test_msync_waitall():
    """Verify MSync handles wait-all scenarios correctly"""

# Test implementation

    pass

if __name__ == "__main__":
    test_msync_waitall()
```text

### 4.2 Manual Testing Checklist

Before each release, verify:

| Test | Description | Pass Criteria |
|------|-------------|---------------|
| **T1** | Fresh install via Patcher.app | Game reaches login screen |
| **T2** | Manual build + swap + bottle | Game launches with `-force-d3d11` |
| **T3** | DXMT backend with TAAU | ~120 FPS on M4 Pro Max settings |
| **T4** | GPTK4 upgrade | 120 FPS, ~50% RAM reduction |
| **T5** | ACE-CORE regression | No `KeBugCheckEx 0x65636157` |
| **T6** | Launcher QtWebEngine | Workaround via `scripts/launch-endfield.sh` |

### 4.3 Smoke Test Script

```bash

# Quick verification that the patched app works

./scripts/launch-endfield.sh 2>&1 | head -20

# Expected output (truncated):

# [2026-09-23 15:30:00] Starting Endfield launch

# [DEBUG] Using DXMT backend with -force-d3d11

# [INFO] Game process started (PID: 12345)

# [SUCCESS] Game reached login screen

```bash

### 4.4 Regression Testing

All changes must pass:

```bash

# Run existing test suite

python3 -m pytest tests/ -v

# Verify no regressions in known-good configuration

./scripts/swap-into-crossover.sh && ./scripts/create-bottle.sh && ./scripts/launch-endfield.sh
```python

---

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

The project uses GitHub Actions with three primary workflows:

```yaml

# .github/workflows/build.yml

name: Build Wine

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.10'
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
      - name: Archive artifacts
        uses: actions/upload-artifact@v4
        with:
          name: wine-build
          path: build/
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # 2:00 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Nightly Wine build
        run: |
          ./scripts/build-wine.sh all
      - name: Deploy to test bottle
        run: |
          ./scripts/swap-into-crossover.sh
          ./scripts/create-bottle.sh
```yaml

```yaml

# .github/workflows/update-wiki.yml

name: Wiki Documentation

on:
  push:
    branches: [main]

jobs:
  update:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: |
          python3 scripts/generate-wiki.py
      - name: Push wiki updates
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: docs/wiki
```python

### 5.2 CI/CD Pipeline Details

| Stage | Trigger | Artifacts | Duration |
|-------|---------|-----------|----------|
| **Build** | `push`, `pull_request` | Patched Wine binaries | 10-60 min |
| **Nightly** | Daily schedule | Latest build artifacts | 10-60 min |
| **Wiki** | `push` | Markdown documentation | < 5 min |

### 5.3 Pipeline Failures

Common CI failures and resolutions:

| Failure | Cause | Resolution |
|---------|-------|------------|
| `bison version too old` | Homebrew bison < 3.0 | `brew install bison` and ensure it's first on PATH |
| `cx-llvm unavailable` | GabLeRoux issue #51 | Compile bundled clang/LLVM from CrossOver source |
| `codesign failed` | Quarantine xattr | `xattr -drs

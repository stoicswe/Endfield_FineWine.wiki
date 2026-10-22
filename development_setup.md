# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### Prerequisites

```bash

# System requirements

# - Apple Silicon Mac (M-series)

# - macOS 15 (Sequoia) or newer recommended

# - Rosetta 2 required for x86_64 Wine builds

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install)"

# Install dependencies

brew install bison flex mingw-w64 pkg-config git make

# Optional: Additional build tools

brew install gnutls freetype sdl2

# Verify architecture

uname -m  # Should be arm64e or arm64
```bash

### CrossOver Requirements

```bash

# Install CrossOver 26.3 specifically (required for Wine ABI matching)

# Download from: https://www.codeweavers.com/crossover

# Verify installation

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: wine-26.3 (or similar 26.x version)

# Check CrossOver Wine base version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```bash

### Project Cloning

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Set up upstream remote if needed for dw-proton patches

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git
```text

## 2. Coding Standards and Guidelines

### General Principles

- **Readability first**: Code should be clear and maintainable
- **Consistency**: Follow existing code patterns in the repository
- **Documentation**: All significant changes require documentation updates
- **Safety**: Critical operations (code-signing, bundle modification) must have safeguards

### Python Script Standards

```python

# Example: Script header pattern

"""
Script name: build-wine.sh
Description: Builds patched Wine from CrossOver source
Dependencies: Homebrew packages, CrossOver source tarball
Usage: ./scripts/build-wine.sh all
"""

import subprocess
import sys
import os
from pathlib import Path

def main():
    """Main entry point for Wine build script."""

# ... implementation

    pass

if __name__ == "__main__":
    main()
```python

### Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail

# Standard error handling

handle_error() {
    echo "Error on line $1: $2" >&2
    exit 1
}
trap 'handle_error $LINENO "$BASH_COMMAND"' ERR

# Logging convention

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

log "Starting Wine build process"
```python

### Documentation Conventions

- Use Markdown with proper heading hierarchy (H1-H6)
- Code blocks fenced with triple backticks
- Inline code with single backticks
- Tables for structured data
- Callout boxes for important notes (using `> [!IMPORTANT]` or `> ⚠️`)

## 3. Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── docs/                    # Documentation (generated from source docs)
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── technical.md
├── patches/               # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/      # Rosetta 2 bug fixes
│   ├── stage2-dwproton/   # ACE anti-cheat patches
│   └── README.md
├── scripts/               # Build/deploy/launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── README.md
├── patcher-app/           # FineWine Patcher.app (SwiftUI)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── mod-injection/         # Mod injection research sub-package
│   └── README.md
├── project-information/   # Engineering write-ups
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
│   └── references.md
├── .github/               # CI/CD configuration
│   └── workflows/
├── LICENSE
└── README.md
```bash

### Core Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"]
    Protector["VMProtect/TenProtect (tpshell)"]
    ACE["ACE Anti-Cheat"]
    Rosetta["Rosetta 2 (x86_64 → arm64)"]
    Wine["Patched Wine 11.0"]
    D3DMetal["Apple D3DMetal / GPTK"]
    DXMT["DXMT (D3D11→Metal)"]
    MoltenVK["MoltenVK (Vulkan→Metal)"]
    
    Game --> Protector
    Protector -->|NOP skip + Priv instr fix| Rosetta
    Rosetta -->|int3 spoof + ntoskrnl emulation| Wine
    Wine -->|D3DMetal| D3DMetal
    Wine -->|DXMT| DXMT
    Wine -->|MoltenVK| MoltenVK
    D3DMetal --> Metal["Apple Silicon GPU"]
    DXMT --> Metal
    MoltenVK --> Metal
```html

### Key Components

1. **Rosetta 2 Fixes** (`patches/stage1-macos/`):
  - Multi-byte `0F 1F` NOP skip
  - Privileged `mov cr3` instruction classification

2. **ACE Anti-Cheat Port** (`patches/stage2-dwproton/`):
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof
  - `NtDelayExecution` QPC timing fix

3. **Graphics Backends**:
  - D3DMetal (GPTK 3.0 bundled in CrossOver)
  - DXMT (3Shain/dxmt) - recommended
  - DXVK + MoltenVK (fallback)

4. **Module Swap Architecture**:
  - Only 3 Wine modules swapped: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`
  - `LC_RPATH` correction for `cxcompatdb.so` dependency
  - Code-signing re-seal after modifications

## 4. Testing Procedures

### Test Suite

```bash

# Run unit tests

cd Endfield_FineWine
pytest patcher-app/Tests/ -v

# Run specific test modules

python -m pytest patcher-app/Tests/FineWinePatcherTests/ -k "mod_chain"
```python

### Integration Tests

```bash

# Full end-to-end test (requires hardware)

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
./scripts/launch-endfield.sh

# Verify game reaches login screen

# Check for: "Login successful" in Player.log

# Verify: Graphics backend set correctly

```python

### Test Coverage

- **Unit tests**: Python scripts for build/deploy operations
- **Integration tests**: Full pipeline from build to launch
- **Regression tests**: Verify existing functionality after patches
- **Performance benchmarks**: FPS targets per hardware tier

### Test Commands Reference

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Debug logging levels

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log

# Verify build

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```python

## 5. CI/CD Pipeline

### GitHub Actions Workflows

```yaml

# .github/workflows/build.yml

name: Build

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config git make
      
      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
      
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
      
      - name: Create bottle
        run: |
          ./scripts/create-bottle.sh
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Nightly build and test
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh

# Run automated tests

          python -m pytest patcher-app/Tests/ -v
```python

### Pipeline Stages

1. **Build**: Compile patched Wine from source
2. **Deploy**: Swap modules into CrossOver bundle
3. **Test**: Run integration tests and capture logs
4. **Document**: Generate wiki documentation
5. **Release**: Package and distribute

### CI/CD Checks

- ✅ Wine build succeeds
- ✅ Module swap completes without errors
- ✅ Code-signing verification passes
- ✅ Bottle creation succeeds
- ✅ Game launches past login screen
- ✅ No regression in existing functionality

## 6. Contribution Guidelines

### Getting Started

1. **Fork the repository**
2. **Create a branch**: `git checkout -b feature/short-description`
3. **Make changes** following coding standards
4. **Run tests**: `./scripts/test-all.sh` (if available) or `pytest`
5. **Commit with clear messages**

### Branch Naming Conventions

```text
feature/xxx        # New feature
bugfix/xxx         # Bug fix
docs/xxx           # Documentation update
refactor/xxx       # Code refactoring
test/xxx           # Test additions
```html

### Commit Message Format

```html
<type>(<scope>): <description>

[optional body]

[optional footer]
```html

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```css
feat(module-swap): add --mod-chain flag to swap-into-crossover.sh

- Add optional MOD_CHAIN environment variable support
- Implement path/copy modes for DLL targeting
- Add verification and idempotency checks
```text

### Pull Request Process

1. **Fill PR template** with:
  - Description of changes
  - Testing performed
  - Screenshots (if UI changes)
  - Breaking changes noted

2. **Link issues**: Reference related issues with `Fixes #XXX`

3. **Address review comments** promptly

4. **Squash and merge** after approval

### Code of Conduct

- Be respectful and inclusive
- Assume good faith
- Focus on the technical problem
- Help others learn

## 7. Debugging and Troubleshooting Tips

### Common Issues and Solutions

```bash

# "CrossOver.app is version X, expected 26.3"

# Solution: Install CrossOver 26.3 specifically

# "CrossOver_Endfield_Patch is damaged and can't be opened"

# Solution: Re-run swap script which re-seals the bundle

# ACE "driver error 13"

# Solution: Verify Rosetta 2 fixes are applied

# Check: ntdll.so has both NOP skip and privileged instr fixes

# Clicking bottle program opens stock CrossOver

# Solution: Delete stock launchers, create from patched app

# Game runs but ACE reports STOPPED/1067

# Solution: This is often harmless - see troubleshooting.md §13.9

# Black screen on later launches

# Solution: Delete registry data via regedit

# HKCU\Software\Gryphline\Endfield and ...\sdk_data\

# White/blank screen (DX12 default)

# Solution: Force DirectX 11

# -force-d3d11 flag or "Launch with DirectX 11" in launcher

# DLSS turns scene black (stock DXMT 0.80)

# Solution: Use TAAU or FSR3, or DXMT with NGX fix

```bash

### Debug Logging Commands

```bash

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight: Wine errors only

DEBUG=light ./scripts/launch-endfield.sh

# With specific debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children --cx-app "Endfield.exe"

# Capture failure logs

./scripts/01-capture-failure.sh

# Check graphics backend

echo "CX_GRAPHICS_BACKEND: $CX_GRAPHICS_BACKEND"
cat "$BP/cxbottle.conf" | grep "CX_GRAPHICS_BACKEND"
```bash

### Instrumentation

```bash

# Monitor system resources

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-game CPU

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"

# Sample call stacks

sample "$(pgrep -f 'Endfield\.exe' | head -1)" 5 1
```bash

## 8. Build and Release Processes

### Build Process

```bash

# Full build from scratch

./scripts/build-wine.sh all

# Step-by-step (for troubleshooting)

./scripts/build-wine.sh deps       # Install build dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine under Rosetta
./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)

# Build notes:

# - No cx-llvm/win32on64 needed (Endfield is 64-bit only)

# - Minimal build (no bundled fonts/TLS/graphics libs)

# - Patch set: 2 Rosetta fixes + 17 ntoskrnl backports + int3 spoof + QPC fix

```bash

### Deployment Process

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment steps

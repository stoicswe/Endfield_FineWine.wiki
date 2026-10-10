# Endfield_FineWine - Development Documentation

## 1. Development Environment Setup

### Prerequisites

- **Operating System**: macOS 15 (Sequoia) or newer (tested on 27.0)
- **Hardware**: Apple Silicon (M-series) - Intel not supported
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: Version 26.3 (licensed from codeweavers.com)
- **Development Tools**: Xcode Command Line Tools, Homebrew

### Installation Steps

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
```bash

### Development Setup

```bash

# Clone the repository

git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh
```python

## 2. Coding Standards and Guidelines

### Python Scripts (Primary Codebase)

**File Structure:**
- `.github/scripts/` - All Python scripts
- `scripts/` - Shell scripts for build/deployment
- `docs/` - Documentation files
- `patches/` - Wine patches (LGPL-2.1-or-later)

**Code Style:**
```python

# PEP 8 compliant

import os
import sys
import argparse
from pathlib import Path

def main():
    """Main entry point for scripts."""
    parser = argparse.ArgumentParser(description='Endfield FineWine build scripts')
    parser.add_argument('--verbose', '-v', action='store_true', help='Enable verbose output')
    parser.add_argument('--dry-run', action='store_true', help='Simulate actions without making changes')
    
    args = parser.parse_args()
    
    if args.verbose:
        print("Verbose mode enabled")
    
# Implementation here

    return 0

if __name__ == "__main__":
    sys.exit(main())
```javascript

**Documentation Standards:**
- All scripts include docstrings
- Use type hints for function signatures
- Follow Google style docstrings
- Include error handling and logging

### Shell Scripts

**Style Guidelines:**
- Use `#!/usr/bash` shebang
- Include error handling (`set -e` for critical operations)
- Use functions for reusable code
- Document with comments explaining complex logic

```bash

# !/usr/bash

set -euo pipefail

# Function to log messages

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*"
}

# Function to check if a command exists

command_exists() {
    command -v "$1" >/dev/null 2>&1
}

# Main script logic

log "Starting Endfield FineWine deployment"
```text

## 3. Project Structure and Architecture

### Directory Structure

```text
Endfield_FineWine/
├── .github/
│   └── scripts/
│       ├── generate-wiki.py
│       └── generate-release-notes.py
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── 01-capture-failure.sh
├── docs/
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── troubleshooting.md
├── patches/
│   ├── stage1-macos/
│   └── stage2-dwproton/
├── patcher-app/
│   ├── README.md
│   └── Sources/
├── LICENSE
└── CONTRIBUTING.md
```text

### Architecture Overview

**Core Components:**

1. **Patched Wine**: Minimal 64-bit-only Wine build with:
  - Rosetta 2 signal handling fixes
  - ACE anti-cheat patches (dw-proton port)
  - Dynamic linker rpath corrections

2. **CrossOver Integration**: Surgical module swap of 3 core modules:
  - `ntdll.so` - Rosetta fixes + QPC timing
  - `kernel32.dll` - KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe` - 17 kernel backports

3. **Graphics Pipeline**: Support for multiple backends:
  - D3DMetal (default, GPTK4 recommended)
  - DXMT (DirectX 11 → Metal)
  - DXVK (DirectX → Vulkan → MoltenVK)

4. **Anti-Cheat System**: dw-proton patches for:
  - Kernel driver emulation
  - Timing sensitivity fixes
  - Environment detection spoofing

### Technical Architecture

```mermaid
flowchart TD
    Game["Endfield.exe"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```python

## 4. Testing Procedures

### Testing Status

**Current State**: Testing is **disabled** (`Has Tests: False`)

**Test Coverage**:
- No unit tests for Python scripts
- No integration tests for build process
- Manual testing only

### Test Scripts

**Failure Capture Script:**
```bash

# scripts/01-capture-failure.sh

# !/usr/bash

set -euo pipefail

# Capture failure logs for bug reports

DEBUG_LOG_DIR="$HOME/endfield-debug"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
LOG_DIR="$DEBUG_LOG_DIR/$TIMESTAMP"

mkdir -p "$LOG_DIR"

# Run with debug logging

CX_LOG="$LOG_DIR/cxlog.txt" \
./scripts/launch-endfield.sh --debugmsg "+loaddll,+seh,+process" --wait-children

echo "Debug logs saved to: $LOG_DIR"
```javascript

### Manual Testing Procedures

**Basic Functionality Test:**
```bash

# Test game launch

./scripts/launch-endfield.sh

# Test with debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Test with light debug

DEBUG=light ./scripts/launch-endfield.sh
```bash

**Graphics Backend Test:**
```bash

# Test DXMT backend

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# Test D3DMetal backend

CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh

# Test Vulkan backend (experimental)

CX_GRAPHICS_BACKEND=dxvk ./scripts/launch-endfield.sh -force-vulkan
```python

## 5. CI/CD Pipeline

### GitHub Actions Workflow

**Build Workflow (`.github/workflows/build.yml`):**
```yaml
name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-14  # macOS Sonoma (required for CrossOver 27)
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up environment
      run: |
        softwareupdate --install-rosetta --agree-to-license
        brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
    
    - name: Build patched Wine
      run: ./scripts/build-wine.sh all
    
    - name: Deploy to CrossOver
      run: ./scripts/swap-into-crossover.sh
    
    - name: Create bottle
      run: ./scripts/create-bottle.sh
    
    - name: Test launch
      run: ./scripts/launch-endfield.sh --debugmsg "+loaddll"
```yaml

**Nightly Workflow (`.github/workflows/nightly.yml`):**
```yaml
name: Nightly

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
    
  workflow_dispatch:

jobs:
  nightly-build:
    runs-on: macos-14
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Update and build
      run: |
        softwareupdate --install-rosetta --agree-to-license
        brew update
        brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
        ./scripts/build-wine.sh all
        ./scripts/swap-into-crossover.sh
        ./scripts/create-bottle.sh
```yaml

**Wiki Update Workflow (`.github/workflows/update-wiki.yml`):**
```yaml
name: Generate Wiki Documentation

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  update-wiki:
    runs-on: macos-14
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Generate Wiki
      run: |
        python3 .github/scripts/generate-wiki.py
        python3 .github/scripts/generate-release-notes.py
    
    - name: Commit and push
      run: |
        git config --local user.email "action@github.com"
        git config --local user.name "GitHub Action"
        git add docs/
        git commit -m "Update wiki documentation" || exit 0
        git push
```yaml

### CI/CD Features

**Automated Builds:**
- Daily builds with latest patches
- Nightly updates to dependencies
- Automatic wiki generation
- Cross-platform compatibility testing

**Quality Gates:**
- Build success verification
- Debug log capture on failure
- Documentation generation
- Version consistency checks

## 6. Contribution Guidelines

### Contributing to the Project

**Code Contributions:**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests (if applicable)
5. Submit a pull request

**Documentation Contributions:**
1. Fork the repository
2. Edit relevant documentation files in `docs/`
3. Submit a pull request

### Pull Request Process

```markdown

## Pull Request Checklist

- [ ] Code follows project coding standards
- [ ] Added/updated documentation
- [ ] Tests pass (if applicable)
- [ ] No breaking changes
- [ ] Updated CHANGELOG if necessary
- [ ] Added appropriate labels
- [ ] Reviewed by maintainer

## Pull Request Template

### Description

Brief description of changes.

### Changes Made

- List of modified files
- Description of new functionality
- Description of bug fixes

### Testing

- [ ] Manual testing performed
- [ ] Debug logs captured
- [ ] Cross-platform compatibility verified

### Impact

- [ ] Backward compatible
- [ ] Breaking changes documented
- [ ] Performance implications noted
```text

### Branching Strategy

**Main Branch:**
- Contains stable, tested code
- Always ready for production

**Feature Branches:**
- Created for each new feature or major fix
- Named `feature/<feature-name>`
- Merged via pull request

**Release Branches:**
- Created for each major release
- Named `release/<version>`

### Commit Message Guidelines

```bash

# Format: <type>(<scope>): <description>

# Examples:

feat: add new graphics backend support
fix: resolve ACE anti-cheat detection
docs: update installation instructions
chore: update dependencies
refactor: improve build script efficiency
```bash

## 7. Debugging and Troubleshooting Tips

### Common Issues and Solutions

**Issue: "CrossOver.app is version X, expected 26.3"**
```bash

# Solution: Install CrossOver 26.3

# The swap requires matching Wine ABI

```bash

**Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"**
```bash

# Solution: Re-run swap script

./scripts/swap-into-crossover.sh

# Or manually re-seal

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Issue: ACE "driver error 13"**
```bash

# Solution: Verify patched modules are loaded

# Ensure you're running CrossOver_Endfield_Patch.app, not stock CrossOver

```bash

### Debug Logging

**Enable Debug Logging:**
```bash

# Full debug logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Light debug logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Custom debug channels

./scripts/launch-endfield.sh --debugmsg "+loaddll,+seh,+process"
```bash

**Capture Failure Logs:**
```bash

# Capture detailed failure logs

./scripts/01-capture-failure.sh

# With specific debug channels

RELAY=1 WINEDEBUG="+seh,+virtual" ./scripts/01-capture-failure.sh
```bash

### Troubleshooting Scripts

**Check Graphics Backend:**
```bash

# Verify backend in bottle

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Test different backends

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh
CX_GRAPHICS_BACKEND=dxvk ./scripts/launch-endfield.sh
```bash

**Verify Module Swap:**
```bash

# Check if patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

## 8. Build and Release Processes

### Building from Source

**Complete Build Process:**
```bash

# 1. Clone repository

git clone <repo-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Build patched Wine

./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create bottle

./scripts/create-bottle.sh

# 5. Test

./scripts/launch-endfield.sh
```bash

**Build Script Options:**
```bash

# Build dependencies only

./scripts/build-wine.sh deps

# Download Wine source only

./scripts/build-wine.sh fetch

# Apply patches only

./scripts/build-wine.sh apply

# Configure build only

./scripts/build-wine.sh configure

# Build only (after configure)

./scripts/build-wine.sh build
```javascript

### Release Process

**Version Bumping:**
```bash

# Update version in package.json or similar

npm version patch  # or minor/major

# Update changelog

./scripts/generate-release-notes.py
```javascript

**Creating a Release:**
```bash

# Create release branch

git checkout -b release/v1.2.3

# Build and test

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Test thoroughly

./scripts/launch-endfield.sh

# Create Git tag

git tag v1.2.3
git push origin v1.2.3

# Create GitHub release

gh release create v1.2.3 --title "Version 1.2.3" --notes-file CHANGELOG.md
```text

### Build Artifacts

**Generated Files:**
- `build/wine-build64/` - Patched Wine build
- `CrossOver_Endfield_Patch.app/` - Patched CrossOver application
- `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/` - Game bottle
- `~/endfield-debug/` - Debug logs

**Distribution:**
- Release binaries include patched Wine modules
- Documentation in `docs/` folder
- Scripts for automated deployment
- Installation guides for end users

## 9. Code Review Procedures

### Pull Request Review Process

**Initial Review:**
1. **Code Quality**: Check for adherence to coding standards
2. **Functionality**: Verify changes work as intended
3. **Documentation**: Ensure documentation is updated
4. **Tests**: Run any existing tests

# Endfield_FineWine Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Build and Release Processes](#build-and-release-processes)
7. [Testing Procedures](#testing-procedures)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools](#development-tools)

## Overview

Endfield_FineWine is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides patches to handle VMProtect/TenProtect protection, ACE anti-cheat systems, and DirectX-to-Metal translation.

**Key Features:**
- Custom Wine patches for Rosetta 2 compatibility
- Anti-cheat compatibility through ntoskrnl backports
- DirectX 11 to Metal translation via D3DMetal
- Automated build and deployment scripts

## Development Environment Setup

### Hardware Requirements

- **Mac**: Apple Silicon (M-series); Intel not supported
- **macOS**: 15 (Sequoia) or newer (tested on 27.0 / 26.5)
- **Cooling**: MacBook Pro recommended (Air is OFF-LIMITS)

### Software Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison flex mingw-w64 meson pkg-config
brew install freetype gnutls molten-vk sdl2
```bash

### Rosetta 2 Setup

```bash

# Install Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license
```bash

### CrossOver Installation

1. Purchase and install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Verify installation:
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Make scripts executable

chmod +x scripts/*.sh
```text

## Project Structure and Architecture

### Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/
│   ├── installation.md
│   ├── performance.md
│   ├── troubleshooting.md
│   └── technical.md
├── patches/
│   ├── stage1-macos/          # Rosetta 2 fixes
│   ├── stage2-dwproton/       # ACE compatibility patches
│   └── moltenvk/              # Vulkan renderer patches
├── scripts/
│   ├── build-wine.sh          # Main build script
│   ├── swap-into-crossover.sh # Deployment script
│   ├── create-bottle.sh       # Bottle creation
│   ├── launch-endfield.sh     # Game launcher
│   └── capture-failure.sh     # Debug log capture
├── patcher-app/               # GUI application
└── README.md
```text

### Core Architecture Components

#### 1. Wine Patches (patches/)

- **Stage 1 (macOS)**: Rosetta 2 signal handling fixes
- **Stage 2 (dw-proton)**: ACE anti-cheat compatibility
- **MoltenVK**: Vulkan renderer improvements

#### 2. Build System (scripts/)

- `build-wine.sh`: Compiles patched Wine from source
- `swap-into-crossover.sh`: Deploys patches to CrossOver
- `create-bottle.sh`: Creates game bottle with optimal settings

#### 3. Deployment Architecture

```text
CrossOver.app (26.3)
├── Contents/SharedSupport/CrossOver/
│   ├── bin/                    # Wine binaries
│   ├── lib/wine/              # 32-bit libraries
│   ├── lib64/wine/            # 64-bit libraries
│   │   ├── x86_64-unix/       # Unix domain libraries
│   │   │   └── ntdll.so      # Patched with Rosetta fixes
│   │   └── x86_64-windows/    # Windows domain libraries
│   │       ├── kernel32.dll  # Patched with int3 spoof
│   │       └── ntoskrnl.exe  # Patched with em-backports
│   └── lib64/apple_gptk/      # D3DMetal framework
```bash

## Coding Standards and Guidelines

### Shell Script Standards

```bash

# !/bin/bash

# Always use bash shebang

set -euo pipefail  # Strict error handling

# Use descriptive variable names

BUILD_DIR="${BUILD_DIR:-$PWD/build}"
CROSSOVER_APP="/Applications/CrossOver.app"

# Document functions

# Function: build_wine

# Description: Compiles Wine with patches

# Arguments:

# $1 - build_type (deps|fetch|apply|configure|build)

build_wine() {
    local build_type="${1:-all}"

# Implementation

}
```python

### Python Script Standards

```python

# !/usr/bin/env python3

"""Generate wiki documentation from markdown files."""

import argparse
from pathlib import Path
from typing import List

def main() -> None:
    """Main entry point."""
    parser = argparse.ArgumentParser(description="Generate wiki")
    parser.add_argument("--input", type=Path, required=True)
    parser.add_argument("--output", type=Path, required=True)
    
    args = parser.parse_args()

# Implementation

if __name__ == "__main__":
    main()
```python

### General Guidelines

1. **Error Handling**: Always use `set -euo pipefail` in bash scripts
2. **Variable Quoting**: Quote all variable expansions
3. **Documentation**: Comment complex logic and functions
4. **Portability**: Use POSIX-compliant constructs where possible
5. **Security**: Validate inputs and avoid shell injection

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment.

### Workflows Overview

#### Build Workflow (.github/workflows/build.yml)

```yaml
name: Build
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 meson pkg-config
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: echo "No tests"
```yaml

#### Nightly Workflow (.github/workflows/nightly.yml)

```yaml
name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4
      - name: Build and package
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: nightly-build
          path: CrossOver_Endfield_Patch.app
```yaml

#### Wiki Update Workflow (.github/workflows/update-wiki.yml)

```yaml
name: Update Wiki
on:
  push:
    branches: [ main ]

jobs:
  update-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python .github/scripts/generate-wiki.py
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs
```python

### Pipeline Features

- **Automated Builds**: Triggered on push to main branch
- **Nightly Builds**: Daily automated builds for testing
- **Wiki Generation**: Automatic documentation updates
- **Artifact Storage**: Build outputs stored as GitHub artifacts

## Build and Release Processes

### Local Build Process

#### 1. Build Wine with Patches

```bash

# Full build process

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download source code
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile
```bash

#### 2. Deploy to CrossOver

```bash

# Automated deployment

./scripts/swap-into-crossover.sh

# Manual deployment (for auditing)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix rpath and re-sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### Release Process

#### 1. Create Release

```bash

# Tag the release

git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0

# Create GitHub release with patcher app

# Upload CrossOver_Endfield_Patch.app as release asset

```python

#### 2. Release Notes Generation

```bash

# Generate release notes automatically

python .github/scripts/generate-release-notes.py
```python

## Testing Procedures

**Note**: This project does not have automated tests (`Has Tests: False`).

### Manual Testing Checklist

#### Pre-Testing

- [ ] Verify CrossOver 26.3 installation
- [ ] Confirm Apple Silicon hardware
- [ ] Validate macOS version compatibility

#### Build Testing

- [ ] Run `./scripts/build-wine.sh deps` successfully
- [ ] Verify source fetch completes without errors
- [ ] Confirm all patches apply cleanly
- [ ] Validate build completes without errors

#### Deployment Testing

- [ ] Run `./scripts/swap-into-crossover.sh` successfully
- [ ] Verify CrossOver_Endfield_Patch.app is created
- [ ] Confirm app signature is valid:
```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```javascript

#### Game Testing

- [ ] Create bottle with `./scripts/create-bottle.sh`
- [ ] Install Gryphline launcher
- [ ] Launch game with DirectX 11 mode
- [ ] Verify login screen appears
- [ ] Test basic gameplay functionality

### Debug Log Capture

```bash

# Capture detailed logs for troubleshooting

CX_LOG=debug.log ./scripts/launch-endfield.sh

# Or with specific debug channels

CX_LOG=debug.log "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+seh,+module" \
  --wait-children "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Debugging and Troubleshooting

### Common Issues and Solutions

#### 1. CrossOver Version Mismatch

**Error**: "CrossOver.app is version X, expected 26.3"
**Solution**: Install CrossOver 26.3 specifically

#### 2. App Damaged Error

**Error**: "CrossOver_Endfield_Patch is damaged and can't be opened"
**Solution**:
```bash

# Re-seal the application

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### 3. ACE Driver Error 13

**Error**: ACE "driver error 13"
**Solution**: Verify patched modules are correctly swapped

#### 4. White/Blank Screen

**Error**: Game shows white screen
**Solution**: Launch with DirectX 11:
```bash
./scripts/launch-endfield.sh  # Uses -force-d3d11
```bash

#### 5. High Memory Usage

**Issue**: Performance issues on 16GB Macs
**Solution**: See [docs/performance.md](docs/performance.md) for optimization tips

### Debug Log Analysis

#### Key Log Patterns

```bash

# Look for successful backend loading

grep "set_graphics_backend" debug.log

# Check for Wine errors

grep "err:" debug.log

# Monitor module loading

grep "module:" debug.log
```bash

#### Capturing Failure Logs

```bash

# Use the provided script

./scripts/01-capture-failure.sh

# Or manually capture

CX_LOG=failure.log "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --wait-children "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Contribution Guidelines

### Getting Started

1. Fork the repository on GitHub
2. Clone your fork locally
3. Create a feature branch:
```bash
git checkout -b feature/my-feature
```bash

### Making Changes

1. Follow the coding standards outlined above
2. Update documentation if needed
3. Ensure all scripts are executable:
```bash
chmod +x scripts/*.sh
```bash

### Pull Request Process

1. Push your changes to your fork
2. Open a pull request against the main repository
3. Ensure CI checks pass
4. Address any review comments

### Code Style Requirements

- Shell scripts: Follow bash strict mode (`set -euo pipefail`)
- Python scripts: Use type hints and docstrings
- Documentation: Maintain markdown formatting consistency
- All changes must include appropriate comments

### Reporting Issues

When reporting issues, please include:
- Hardware specifications (Mac model, RAM)
- macOS version
- CrossOver version
- Detailed error messages
- Debug logs (use `./scripts/01-capture-failure.sh`)

## Code Review Procedures

### Review Checklist

#### General

- [ ] Code follows established standards
- [ ] Appropriate documentation added/updated
- [ ] No sensitive information exposed
- [ ] Security considerations addressed

#### Shell Scripts

- [ ] Uses `set -euo pipefail`
- [ ] Variables properly quoted
- [ ] Error handling implemented
- [ ] Functions documented

#### Python Scripts

- [ ] Type hints used appropriately
- [ ] Docstrings follow Google style
- [ ] Imports organized (stdlib first, then third-party)
- [ ] Main function pattern used

#### Documentation

- [ ] Markdown formatting correct
- [ ] Links are valid
- [ ] Code examples functional
- [ ] Technical accuracy verified

### Review Process

1. **Automated Checks**: CI pipeline validates builds
2. **Peer Review**: At least one other contributor reviews
3. **Documentation Review**: Technical accuracy verified
4. **Merge**: After approvals and CI success

### Review Tools

- GitHub pull request interface
- Code review comments for inline feedback
- Review checklists for consistency

## Development Tools

### Essential Tools

#### Version Control

- **Git**: Distributed version control
- **GitHub**: Repository hosting and collaboration

#### Build Tools

- **Homebrew**: Package management
- **Xcode Command Line Tools**: Compiler and build tools
- **Make**: Build automation

#### Development Environment

- **Visual Studio Code**: Recommended IDE with extensions:
  - Python
  - ShellCheck
  - Markdown All in One
  - GitLens

### Useful Commands

#### Git Workflow

```bash

# Sync with upstream

git fetch upstream
git merge upstream/main

# Rebase feature branch

git rebase main

# Squash commits

git rebase -i HEAD~n
```bash

#### Debugging Commands

```bash

# Check Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Monitor system resources

top -o cpu
vm_stat
```bash

#### Build Commands

```bash

# Clean build

rm -rf build/
./scripts/build-wine.sh all

# Rebuild specific stage

./scripts/build-wine.sh build
```text

### External Resources

#### Documentation

- [Wine Development Documentation](https://wiki.winehq.org/Developer_Guide)
- [CrossOver Advanced Settings](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)

#### Community

- [WineHQ Bug Tracker](https://bugs.winehq.org/)
- [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- [WineHQ Forums](https://forum.winehq.org/)

#### Reference Implementations

- [dw-proton](https://dawn.wine/dawn-winery/dwproton)

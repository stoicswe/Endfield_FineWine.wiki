# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project addresses the "Installs, Will Not Run" status that CodeWeavers assigned to the game by implementing anti-cheat compatibility fixes and graphics translation optimizations.

## Development Environment Setup

### System Requirements

```bash

# Minimum requirements

- Apple Silicon (M-series) Mac
- macOS 15 (Sequoia) or newer
- Rosetta 2 installed: softwareupdate --install-rosetta --agree-to-license
- CrossOver 26.3 (licensed from codeweavers.com)
- Xcode Command Line Tools: xcode-select --install
- Homebrew: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Recommended for development

- 16 GB+ RAM (24 GB+ for optimal performance)
- 50 GB+ disk space for build artifacts
- 10+ GB free space for Wine source and patches
```bash

### Installation Steps

```bash

# 1. Clone the repository

git clone <your-repo-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Install dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# 3. Set up environment variables

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# 4. Build the patched Wine

./scripts/build-wine.sh all  # ~20-60 minutes
```bash

### Development Tools

```bash

# Essential development tools

brew install git cmake make pkg-config clang++

# For debugging and analysis

brew install lldb python3 node

# For testing

brew install pytest pytest-asyncio
```python

## Coding Standards and Guidelines

### Python Standards

```python

# PEP 8 compliance

import os
import sys
import logging
from typing import Optional, Dict, Any

def main_function(param: str) -> bool:
    """Function docstring following Google style."""
    if not param:
        logging.error("Parameter validation failed")
        return False
    return True
```javascript

### C/C++ Standards

```c
// Use C11 standard

# define _POSIX_C_SOURCE 2011

# define _XOPEN_SOURCE 700

// Compiler warnings
gcc -Wall -Wextra -Werror -Wpedantic -Wshadow -Wformat=2 -Wconversion
```css

### Documentation Standards

- Use Markdown for all documentation
- Follow Google style for docstrings
- Include examples where applicable
- Maintain consistent heading hierarchy

## Project Structure and Architecture

```text
Endfield_FineWine/
├── patches/                    # Wine patches
│   ├── x64/                   # x86_64 patches
│   │   ├── stage1-macos/      # Rosetta 2 fixes
│   │   └── stage2-dwproton/   # dw-proton ACE patches
│   └── README.md
├── scripts/                    # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── docs/                       # Documentation
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── troubleshooting.md
├── mod-injection/             # Modding research
├── patcher-app/               # GUI patcher
├── .github/                   # GitHub workflows
├── tests/                     # Test suite
├── README.md
└── LICENSE
```javascript

### Key Components

#### 1. Wine Module Swap System

```bash

# Core functionality: swap 3 Wine modules into CrossOver

# ntdll.so: Rosetta fixes + NtDelayExecution QPC timing

# kernel32.dll: KiUser*Dispatcher int3 spoof

# ntoskrnl.exe: 17 ACE kernel backports

```bash

#### 2. Graphics Backend Architecture

```bash

# Four supported graphics backends

CX_GRAPHICS_BACKEND=d3dmetal    # DirectX 11/12 → Metal
CX_GRAPHICS_BACKEND=dxmt        # DirectX 11 → Metal (DXMT)
CX_GRAPHICS_BACKEND=dxvk        # DirectX 10/11 → Vulkan → MoltenVK
```javascript

#### 3. Anti-Cheat System

```bash

# dw-proton ACE patches (17 functions)

# Rosetta 2 signal handling fixes

# KiUser*Dispatcher int3 spoof

# NtDelayExecution QPC timing

```bash

## Testing Procedures

### Unit Testing

```bash

# Run unit tests

python -m pytest tests/ -v --cov=.

# Test specific modules

python -m pytest tests/test_msync_waitall.py -v
python -m pytest tests/test_verify_app_payload.py -v
```python

### Integration Testing

```bash

# Test build process

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build

# Test deployment

./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```bash

### Test Coverage

```bash

# Generate coverage report

coverage run -m pytest tests/
coverage report -m
coverage html
open htmlcov/index.html
```python

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml

# .github/workflows/build.yml

name: Build and Test
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up environment
        run: |
          brew install bison mingw-w64 meson pkg-config
          export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
          export CC="$(brew --prefix cx-llvm)/bin/clang"
          export CXX="${CC}++"
          export BISON="$(brew --prefix bison)/bin/bison"
          export MACOSX_DEPLOYMENT_TARGET=10.14
      
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      
      - name: Test build
        run: |
          ./scripts/swap-into-crossover.sh
          ./scripts/create-bottle.sh
      
      - name: Run tests
        run: python -m pytest tests/ -v
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-artifacts
          path: build/
```bash

### Nightly Builds

```bash

# scripts/nightly-build.sh

# !/bin/bash

set -e

# Build and deploy nightly version

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Create release notes

./scripts/generate-release-notes.sh

# Deploy to test environment

./scripts/deploy-to-test.sh
```bash

## Contribution Guidelines

### Branch Strategy

```bash

# Feature branches

feature/<feature-name>

# Bug fix branches

fix/<issue-number>

# Release branches

release/<version>
```html

### Pull Request Template

```markdown

## Pull Request Description

### Summary

Brief description of changes and their impact.

### Changes Made

- [ ] Added/Modified feature X
- [ ] Fixed bug Y
- [ ] Updated documentation
- [ ] Improved performance
- [ ] Added tests

### Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Performance benchmarks met

### Breaking Changes

- [ ] No breaking changes
- [ ] Documented breaking changes

### Related Issues

- Fixes: #<issue-number>
- Blocks: #<issue-number>

### Review Checklist

- [ ] Code follows project standards
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No linting errors
- [ ] Performance impact assessed
```bash

### Commit Message Guidelines

```bash

# Conventional Commits format

<type>[scope]: <description>

# Examples

feat(patches): add Rosetta 2 NOP handling fix
fix(technical): resolve ACE kernel backport conflicts
docs(installation): update build instructions for macOS Sequoia
perf(graphics): optimize DXMT shader compilation
```bash

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

```bash

# Solution: Ensure you're using CrossOver 26.3

# Check version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Install correct version

# Download from: https://www.codeweavers.com/crossover

```bash

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

```bash

# Solution: Re-seal the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: "ACE driver error 13"

```bash

# Solution: Verify patched modules are loaded

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### Debug Logging

```bash

# Enable comprehensive debug logging

export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
export WINEDEBUG="+seh,+loaddll,+module,+ntoskrnl,+process,+dxgi,+d3d,+d3d11,+wgl,+opengl,warn+all,fixme-all"

# Run with debug logging

./scripts/launch-endfield.sh --debugmsg "+seh,+loaddll,+module,+ntoskrnl,+process"
```bash

## Build and Release Processes

### Building from Source

```bash

# Full build process

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build

# Build and deploy

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```bash

### Release Process

```bash

# Create release

git tag -a v1.2.3 -m "Release v1.2.3"
git push origin v1.2.3

# Build release artifacts

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Create release notes

./scripts/generate-release-notes.sh > RELEASE_NOTES.md

# Upload to GitHub

gh release create v1.2.3 \
  --title "Version 1.2.3" \
  --notes-file RELEASE_NOTES.md \
  --attach build/wine-build64.tar.gz \
  --attach build/patched-app.zip
```bash

### Version Bumping

```bash

# Update version in multiple files

sed -i '' 's/VERSION = "1.2.2"/VERSION = "1.2.3"/g' setup.py
sed -i '' 's/version = "1.2.2"/version = "1.2.3"/g' pyproject.toml
sed -i '' 's/1.2.2/1.2.3/g' CHANGELOG.md
```text

## Code Review Procedures

### Pull Request Review Checklist

```markdown

## Code Review Checklist

### Code Quality

- [ ] Code follows project coding standards
- [ ] No linting errors
- [ ] Type hints present where appropriate
- [ ] Functions/methods have docstrings
- [ ] No dead code or unused imports

### Testing

- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Edge cases covered
- [ ] Performance benchmarks met
- [ ] Security vulnerabilities addressed

### Documentation

- [ ] Code documented with docstrings
- [ ] User-facing documentation updated
- [ ] API documentation generated
- [ ] Examples included where helpful

### Performance

- [ ] No performance regressions
- [ ] Memory usage optimized
- [ ] CPU usage within acceptable limits
- [ ] Benchmarks pass

### Compatibility

- [ ] Works with all supported macOS versions
- [ ] Compatible with all target Wine versions
- [ ] No breaking changes to public API
- [ ] Proper error handling
```bash

### Review Process

```bash

# Step 1: Initial review

# Check code quality, tests, documentation

# Step 2: Technical review

# Verify architecture decisions

# Check for security vulnerabilities

# Review performance impact

# Step 3: Integration testing

# Run full test suite

# Test in staging environment

# Verify compatibility

# Step 4: Final approval

# Address all reviewer comments

# Merge to main branch

# Update documentation

```bash

## Development Tools and Resources

### Essential Tools

```bash

# Version control

git (with GitHub CLI)
gh (GitHub CLI)

# Build tools

make
cmake
ninja

# Package management

Homebrew
Conda (for Python dependencies)

# Development environment

Docker (for isolated builds)
VS Code with Python extension
```python

### Useful Scripts

```bash

# Build and deployment

./scripts/build-wine.sh          # Build patched Wine
./scripts/swap-into-crossover.sh  # Deploy to CrossOver
./scripts/create-bottle.sh        # Create game bottle
./scripts/launch-endfield.sh      # Launch game with debugging

# Testing and debugging

./scripts/01-capture-failure.sh   # Capture failure logs
./scripts/notproton-register.sh   # Register in NotProton
./scripts/build-moltenvk.sh       # Build MoltenVK

# Maintenance

./scripts/update-issue-version-dropdowns.py  # Update issue version dropdowns
./scripts/validate-issue-version.py         # Validate issue version
```python

### Development Environment Setup

```bash

# Create development environment

python -m venv dev-env
source dev-env/bin/activate
pip install -r requirements-dev.txt

# Install project in development mode

pip install -e .

# Install pre-commit hooks

pre-commit install
```python

## Project-Specific Notes

### Key Files to Understand

1. **`scripts/build-wine.sh`** - Main build script
2. **`scripts/swap-into-crossover.sh`** - Deployment script
3. **`scripts/create-bottle.sh`** - Bottle creation script
4. **`docs/technical.md`** - Technical architecture documentation
5. **`docs/installation.md`** - Installation and setup guide

### Common Pitfalls

1. **Rosetta 2 Signal Handling**: The two Rosetta fixes are critical and must be applied correctly
2. **Code Signing**: Always re-seal the CrossOver bundle after modifications
3. **Graphics Backend Selection**: Choose the appropriate backend for your use case
4. **ACE Anti-Cheat**: The dw-proton patches are essential for game launch

### Getting Help

```bash

# For issues, include:

- macOS version
- CrossOver version
- Wine version
- Full debug logs
- Steps to reproduce

# Join the community:

# GitHub issues: https://github.com/stoicswe/Endfield_FineWine/issues

# Discord: (if available)

# Reddit: r/macgaming

```text

This documentation provides a comprehensive guide for developing, testing, and maintaining the Endfield_FineWine project. It covers all aspects from initial setup to deployment and ongoing maintenance, ensuring developers have the information they need to contribute effectively to this compatibility project.

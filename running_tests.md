# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat fixes, graphics translation, and Rosetta 2 bug fixes.

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting](#debugging-and-troubleshooting)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools and Resources](#development-tools-and-resources)
- [References](#references)

---

## Development Environment Setup

### Prerequisites

#### Hardware Requirements

- **Apple Silicon Mac** (M-series, not Intel)
- **24 GB+ Unified Memory** recommended for optimal performance
- **Actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) - MacBook Air is OFF-LIMITS

#### Software Requirements

```bash

# Required tools

brew install bison mingw-w64 meson pkg-config git make cmake

# Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

#### CrossOver Requirements

- **CrossOver 26.3** (licensed, from codeweavers.com)
- **macOS 15 (Sequoia)** or newer (tested on 27.0 / 26.5)

### Building the Patched Wine

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine
./scripts/build-wine.sh build      # Build Wine
```bash

#### Step 3: Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath and re-seal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Creating the Bottle and Installing the Game

#### Step 1: Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

#### Step 2: Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Keep default install location, log in, and let the launcher download the game

#### Step 3: Run the Game

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Coding Standards and Guidelines

### General Principles

#### Code Quality

- **Minimalist approach**: Build only what's necessary
- **Clear separation**: Anti-cheat fixes, graphics translation, and tooling are distinct concerns
- **Maintainability**: Code should be auditable and understandable

#### Documentation

- **Comprehensive**: All changes must be documented with clear explanations
- **Version tracking**: Document changes in `CHANGELOG.md` or similar
- **Comments**: Include comments for complex logic, especially for anti-cheat patches

### Language and Syntax

#### Shell Scripts

```bash

# Use bash explicitly

# !/usr/bin/env bash

# Error handling

set -euo pipefail

# Logging

exec > >(tee -a build.log) 2>&1

# Variable naming

# Use descriptive names, snake_case for variables

SCRIPT_NAME="Endfield_FineWine"
BUILD_DIR="${PWD}/build"
```python

#### Python Scripts (Patcher)

```python

# PEP 8 compliance

import os
import sys
from pathlib import Path

# Type hints

def apply_mod_chain(plan: ChainPlan) -> None:
    """Apply mod chain configuration to EFMI."""
    pass

# Error handling

try:

# Code

except Exception as e:
    print(f"Error: {e}")
    sys.exit(1)
```text

### Patch Application

#### Patch Format

```diff
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@
- if (is_cet_nop(opcode))
- if (is_cet_nop(opcode) || is_multi_byte_nop(opcode))
         skip_cet_nop();
- else if (is_multi_byte_nop(opcode))
- skip_multi_byte_nop();
```text

### Code Organization

#### Directory Structure

```text
Endfield_FineWine/
├── patches/                    # Wine patches (LGPL)
│   ├── stage1-macos/          # Rosetta 2 fixes
│   └── stage2-dwproton/        # dw-proton ACE patches
├── scripts/                    # Build and deployment scripts
├── patcher-app/                # GUI patcher (GPL-3.0)
├── docs/                       # Documentation
├── build/                      # Build artifacts
└── tests/                      # Test suite
```text

---

## Project Structure and Architecture

### Core Components

#### 1. Anti-Cheat System

- **Rosetta 2 Bug Fixes**: Two novel fixes for signal handling
- **dw-proton Port**: 17 ntoskrnl.exe kernel backports
- **ACE Anti-Cheat**: Kernel driver and user-mode components

#### 2. Graphics Translation

- **DXMT**: D3D11 → Metal translation layer
- **D3DMetal**: DirectX → Metal shim
- **DXVK**: DirectX → Vulkan → MoltenVK
- **GPTK4**: Apple's Game Porting Toolkit 4

#### 3. Build System

- **Minimal Wine Build**: 64-bit-only, no bundled fonts/TLS/graphics libs
- **Module Swap**: Surgical replacement of 3 core Wine modules
- **Code Signing**: Ad-hoc signing for macOS execution

### Technical Architecture

#### Module Swap Strategy

```mermaid
flowchart TD
    A[CrossOver.app] --> B[Patched Wine Modules]
    B --> C[ntdll.so] (Rosetta fixes + QPC timing)
    B --> D[kernel32.dll] (KiUser*Dispatcher int3 spoof)
    B --> E[ntoskrnl.exe] (17 kernel backports)
    
    A --> F[CrossOver Graphics Stack]
    F --> G[D3DMetal / DXMT / DXVK]
    F --> H[Apple Silicon GPU]
```html

#### Dependency Management

- **Homebrew**: All build dependencies via Homebrew
- **Git Submodules**: External dependencies (dw-proton, Wine)
- **No Bundled Libraries**: Relies on CrossOver's existing stack

### Key Design Decisions

#### Why Only 3 Modules Are Swapped

- **Minimal Impact**: Reduces risk and improves maintainability
- **Preserves Compatibility**: Other libraries remain stock CodeWeavers binaries
- **Clear Separation**: Anti-cheat fixes are isolated from graphics stack

#### Why Rosetta 2 Fixes Are Critical

- **VMProtect/TenProtect**: Uses multi-byte NOPs that Rosetta faults on
- **ACE Anti-Cheat**: Privileged instruction classification differs
- **General Compatibility**: Fixes affect any protected game on macOS

---

## Testing Procedures

### Test Suite Structure

#### Test Categories

```bash
tests/
├── test-msync-waitall.py          # MSync timing tests
├── test-anticheat-integration.py  # ACE integration tests
├── test-rosetta-fixes.py          # Rosetta 2 fix verification
└── test-graphics-backends.py      # Graphics backend compatibility
```bash

#### Test Execution

```bash

# Run all tests

./scripts/run-tests.sh

# Run specific test suite

./scripts/run-tests.sh test-anticheat

# Run with verbose output

./scripts/run-tests.sh --verbose --coverage
```javascript

### Test Coverage

#### Unit Tests

- **Module Swap**: Verify patched modules load correctly
- **Anti-Cheat**: Test ACE initialization and functionality
- **Graphics**: Test different backends (DXMT, D3DMetal, DXVK)

#### Integration Tests

- **Full Game Launch**: Verify Endfield launches past login
- **Graphics Rendering**: Test visual output quality
- **Performance**: Measure FPS and memory usage

#### Automated Testing

```yaml

# .github/workflows/test.yml

name: Endfield_FineWine Tests

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Environment
        run: |
          softwareupdate --install-rosetta --agree-to-license
          brew install bison mingw-w64 meson pkg-config
      - name: Build Patched Wine
        run: ./scripts/build-wine.sh all
      - name: Run Tests
        run: ./scripts/run-tests.sh
```yaml

### Test Results Reporting

#### Test Metrics

- **Pass/Fail Rate**: Overall test suite success rate
- **Performance**: FPS, memory usage, thermal behavior
- **Compatibility**: Backend-specific test results

#### Test Reporting

```bash

# Generate test report

./scripts/generate-test-report.sh --output test-results.md

# Upload to CI

./scripts/upload-test-results.sh s3://endfield-finewine/test-results/
```python

---

## CI/CD Pipeline

### Pipeline Overview

#### Build Stages

```yaml

# .github/workflows/build.yml

stages:
  - name: Test
    jobs:
      - test-unit
      - test-integration
      - test-performance
  
  - name: Build
    needs: test
    jobs:
      - build-wine
      - build-patcher
      - build-documentation
  
  - name: Deploy
    needs: build
    jobs:
      - deploy-staging
      - deploy-production
```text

#### CI/CD Tools

- **GitHub Actions**: Primary CI/CD platform
- **GitHub Pages**: Documentation hosting
- **AWS S3**: Artifact storage
- **Codecov**: Test coverage reporting

### Build Process

#### Build Matrix

```yaml
build:
  matrix:
    os: [macos-latest, ubuntu-latest]
    wine_version: [26.3, 27.0]
    backend: [dxmt, d3dmetal, dxvk]
    exclude:
      - os: ubuntu-latest
        backend: d3dmetal  # macOS-only backend
```yaml

#### Build Steps

```yaml
build-wine:
  runs-on: macos-latest
  steps:
    - checkout
    - setup-rosetta
    - install-homebrew
    - build-wine:
        script: ./scripts/build-wine.sh all
    - verify-build:
        script: ./scripts/verify-build.sh
    - upload-artifacts:
        path: build/wine-build64
```bash

### Deployment Strategy

#### Staging Environment

```bash

# Deploy to staging

./scripts/deploy.sh staging

# Run integration tests

./scripts/run-integration-tests.sh staging
```bash

#### Production Environment

```bash

# Deploy to production

./scripts/deploy.sh production

# Update documentation

./scripts/update-wiki.sh

# Notify team

./scripts/notify-team.sh "Endfield_FineWine deployed successfully"
```text

---

## Contribution Guidelines

### Contribution Process

#### Fork and Branch

```bash

# Fork the repository

git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine

# Create feature branch

git checkout -b feature/your-feature-name
```bash

#### Commit Standards

```bash

# Conventional Commits format

feat: add new graphics backend support
fix: resolve ACE anti-cheat initialization issue
docs: update installation instructions
test: add tests for Rosetta 2 fixes
```text

#### Pull Request Process

1. **Code Review**: All changes require at least one approval
2. **Testing**: All tests must pass before merge
3. **Documentation**: Update relevant documentation
4. **Security**: Review for security implications

### Code Review Checklist

#### Technical Review

- [ ] Code follows project coding standards
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] No security vulnerabilities introduced
- [ ] Performance impact assessed

#### Code Quality Review

- [ ] Functions are focused and single-purpose
- [ ] Error handling is robust
- [ ] Code is readable and maintainable
- [ ] Comments explain complex logic
- [ ] Variable names are descriptive

### Contribution Types

#### Bug Reports

```bash

# When reporting bugs, include:

- macOS version and CrossOver version
- Exact steps to reproduce
- Full debug logs (with sensitive info removed)
- System specifications (chip, memory, etc.)
```text

#### Feature Requests

- Clearly state the problem
- Provide use case and examples
- Consider existing alternatives
- Follow project's scope and ethics

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue 1: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Root Cause**: Broken code signature after module swap
**Solution**:
```bash

# Re-seal the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 2: "ACE driver error 13"

**Root Cause**: ntdll.so missing rpath for cxcompatdb.so
**Solution**:
```bash

# Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

#### Issue 3: White Screen After Game Update

**Root Cause**: Game reset to DirectX 12 (unsupported)
**Solution**:
```bash

# Force DirectX 11

./scripts/launch-endfield.sh -force-d3d11

# Or use launcher: "Launch with DirectX 11"

```bash

### Debugging Tools

#### Wine Debugging

```bash

# Enable comprehensive debugging

export WINEDEBUG=+all
export CX_LOG=true

# Launch with debug logging

./scripts/launch-endfield.sh --debugmsg err+all

# Capture full log

./scripts/01-capture-failure.sh
```bash

#### System Monitoring

```bash

# Monitor system resources

top -l 60 -o cpu -n 10
vm_stat
sysctl vm.swapusage
ioreg -r -d 1 -w 0 -c IOAccelerator
```bash

#### Log Analysis

```bash

# Search for specific errors

grep -i "error" ~/endfield-debug/*/cxlog.txt

# Check for ACE-related messages

grep -i "ace" ~/endfield-debug/*/cxlog.txt

# Monitor graphics backend

grep -i "graphics backend" ~/endfield-debug/*/cxlog.txt
```bash

### Troubleshooting Scripts

#### Debug Launch Script

```bash

# !/bin/bash

# debug-launch.sh -

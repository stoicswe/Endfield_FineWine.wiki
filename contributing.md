# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This documentation provides comprehensive guidance for developers working on this project.

## Development Environment Setup

### Prerequisites

#### macOS Development Environment

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install git cmake ninja pkg-config bison
brew install mingw-w64 meson

# Install Python and Node.js (for build scripts)

brew install python3 node
```python

#### CrossOver Installation

```bash

# Download and install licensed CrossOver 26.3

# Visit https://www.codeweavers.com/crossover to obtain a license

# Follow CodeWeavers installation instructions

```bash

#### Additional Tools

```bash

# Install Rust (for some build scripts)

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install Docker (optional, for CI/CD)

brew install docker
```bash

### Environment Configuration

#### Shell Configuration

```bash

# Add to ~/.zshrc or ~/.bash_profile

export CROSSOVER_PATH="/Applications/CrossOver.app"
export ENDFIELD_FINEWINE_ROOT="$HOME/Endfield_FineWine"
export WINE_BUILD_PATH="$ENDFIELD_FINEWINE_ROOT/build/wine-build64"

# Set up PATH

export PATH="$ENDFIELD_FINEWINE_ROOT/scripts:$PATH"
export PATH="$HOME/.cargo/bin:$PATH"
```bash

#### Environment Variables

```bash

# For build scripts

export BUILD_TYPE="release"
export ENABLE_TESTS="false"
export CROSSOVER_VERSION="26.3"

# For runtime

export CX_GRAPHICS_BACKEND="dxmt"
export CX_ACTIVE_GRAPHICS_BACKEND="dxmt"
export WINEDEBUG="err+all"
```python

## Coding Standards and Guidelines

### Python Standards (Primary Build Language)

#### Code Style

```python

# PEP 8 compliant

import os
import sys
from pathlib import Path

def build_wine():
    """Build the patched Wine compiler."""

# Implementation

    pass

def swap_into_crossover():
    """Deploy patched modules into CrossOver."""

# Implementation

    pass
```python

#### Documentation Standards

```python
"""
Module: scripts/build-wine.sh

Description: Build script for patched Wine compiler
Version: 1.0.0
Author: Endfield_FineWine Team
License: MIT
"""

def main():
    """Main entry point."""

# Implementation

    pass
```bash

### Shell Script Standards

#### Bash Configuration

```bash

# !/usr/bin/env bash

# scripts/build-wine.sh

set -euo pipefail
IFS=$'\n\t'

# Error handling

trap 'handle_error $?' "$BASH_SOURCE" "$LINENO" "$BASH_COMMAND" >&2' ERR
```bash

#### Logging Standards

```bash
log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

log_warning() {
    echo "[WARN] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}
```bash

### Code Documentation Standards

#### Markdown Documentation

```markdown

# Section Title

## Subsection Title

### Code Examples

```bash

# Command example

./scripts/build-wine.sh all

# Inline code `variable_name`

# Multi-line code block

```text

## Project Structure and Architecture

### Directory Structure

```text
Endfield_FineWine/
├── scripts/                    # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── README.md
├── patches/                    # Wine patches
│   ├── stage1-macos/
│   └── stage2-dwproton/
├── docs/                      # Documentation
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   └── performance.md
├── patcher-app/               # GUI patcher application
├── mod-injection/             # Mod loading research
├── .github/                   # GitHub workflows
│   ├── workflows/
│   │   ├── build.yml
│   │   ├── nightly.yml
│   │   └── update-wiki.yml
│   └── scripts/
│       ├── generate-wiki.py
│       └── generate-release-notes.py
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```text

### Architecture Overview

#### Core Components

1. **Patched Wine Compiler**
  - Minimal 64-bit-only Wine build
  - Rosetta 2 signal handling fixes
  - ACE anti-cheat patches (dw-proton port)

2. **CrossOver Integration**
  - Surgical module replacement (ntdll.so, kernel32.dll, ntoskrnl.exe)
  - Code signing and bundle sealing
  - Graphics backend configuration

3. **Build System**
  - Cross-platform build scripts
  - Dependency management
  - Automated testing and validation

#### Technical Architecture

```text
Apple Silicon macOS
├── Rosetta 2 (x86_64 → arm64)
├── CrossOver 26.3 (Wine 11.0)
│   ├── lib/wine/x86_64-unix/ntdll.so (patched)
│   ├── lib/wine/x86_64-windows/kernel32.dll (patched)
│   ├── lib/wine/x86_64-windows/ntoskrnl.exe (patched)
│   └── lib64/apple_gpt/ (GPTK4 payload)
├── Endfield_FineWine Wine Build
│   ├── dlls/ntdll/unix/signal_x86_64.c (Rosetta fixes)
│   ├── dlls/kernel32/module.c (int3 dispatcher spoof)
│   └── dlls/ntoskrnl.exe/ (17 em-backports)
├── Endfield.exe (Unity IL2CPP)
│   └── ACE anti-cheat services
└── Apple Silicon GPU (Metal 3/4)
```text

## Testing Procedures

### Testing Strategy

Although the project has `Has Tests: False`, we implement comprehensive testing through:

#### Automated Build Testing

```bash

# Build validation script

# !/bin/bash

set -euo pipefail

log_info "Validating build artifacts..."

# Check for required files

required_files=(
    "build/wine-build64/dlls/ntdll/ntdll.so"
    "build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll"
    "build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe"
)

for file in "${required_files[@]}"; do
    if [[ ! -f "$file" ]]; then
        log_error "Missing required file: $file"
        exit 1
    fi
done

log_info "Build validation passed"
```bash

#### Runtime Testing

```bash

# Test script for Endfield launch

# !/bin/bash

set -euo pipefail

test_launch() {
    local app_path="$1"
    local bottle_name="$2"
    
    log_info "Testing launch with $app_path..."
    
# Check if patched app exists

    if [[ ! -f "$app_path" ]]; then
        log_error "Patched app not found: $app_path"
        return 1
    fi
    
# Check if bottle exists

    local bottle_path="$HOME/Library/Application Support/CrossOver/Bottles/$bottle_name"
    if [[ ! -d "$bottle_path" ]]; then
        log_error "Bottle not found: $bottle_name"
        return 1
    fi
    
    log_info "Launch test passed"
}

# Usage

test_launch "/Applications/CrossOver_Endfield_Patch.app" "Arknights Endfield"
```yaml

### CI/CD Integration

#### GitHub Actions Workflow

```yaml

# .github/workflows/build.yml

name: Build and Test

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-14 # macOS Sonoma (required for CrossOver 27)
    strategy:
      matrix:
        arch: [x86_64]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up environment
      run: |
        export CROSSOVER_VERSION="26.3"
        export BUILD_TYPE="release"
    
    - name: Build Wine
      run: |
        ./scripts/build-wine.sh all
    
    - name: Validate build
      run: |
        ./scripts/validate-build.sh
    
    - name: Deploy to CrossOver
      run: |
        ./scripts/swap-into-crossover.sh
    
    - name: Create bottle
      run: |
        ./scripts/create-bottle.sh
    
    - name: Test installation
      run: |
        ./scripts/test-installation.sh
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v4
      with:
        name: endfield-finewine-build
        path: |
          build/
          CrossOver_Endfield_Patch.app/
```python

## CI/CD Pipeline

### Pipeline Stages

#### 1. Build Stage

```yaml
build_stage:
  stage: build
  script:
    - log_info "Starting build process..."
    - ./scripts/build-wine.sh all
    - log_info "Build completed successfully"
  artifacts:
    paths:
      - build/
    expire_in: 1 week
```yaml

#### 2. Test Stage

```yaml
test_stage:
  stage: test
  script:
    - log_info "Running tests..."
    - ./scripts/validate-build.sh
    - ./scripts/test-installation.sh
    - log_info "All tests passed"
  dependencies:
    - build_stage
```yaml

#### 3. Deploy Stage

```yaml
deploy_stage:
  stage: deploy
  script:
    - log_info "Deploying to CrossOver..."
    - ./scripts/swap-into-crossover.sh
    - log_info "Deployment completed"
  dependencies:
    - test_stage
  only:
    branch: main
```yaml

#### 4. Release Stage

```yaml
release_stage:
  stage: release
  script:
    - log_info "Creating release artifacts..."
    - ./scripts/create-release.sh
    - log_info "Release created successfully"
  dependencies:
    - deploy_stage
  only:
    branch: main
```yaml

### Nightly Builds

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly-build:
    runs-on: macos-14
    steps:
    - uses: actions/checkout@v4
    
    - name: Run nightly build
      run: |
        export BUILD_TYPE="nightly"
        ./scripts/build-wine.sh all
        ./scripts/swap-into-crossover.sh
        ./scripts/create-bottle.sh
    
    - name: Upload nightly artifacts
      uses: actions/upload-artifact@v4
      with:
        name: nightly-build
        path: |
          build/
          CrossOver_Endfield_Patch.app/
        retention-days: 7
```bash

## Contribution Guidelines

### Contributing Workflow

#### 1. Fork and Clone

```bash

# Fork the repository

# Clone your fork

git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine

# Set up remote

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git
```bash

#### 2. Branching Strategy

```bash

# Create feature branch

git checkout -b feature/your-feature-name

# Add Co-authored-by line to commits

git commit -am "Add feature X
Co-authored-by: Your Name <your.email@example.com>"
```bash

#### 3. Code Submission

```bash

# Push to feature branch

git push origin feature/your-feature-name

# Create Pull Request

# Follow project template and guidelines

```text

### Pull Request Template

```markdown

## Description

[Brief description of changes]

## Changes Made

- [ ] Added feature X
- [ ] Fixed bug Y
- [ ] Updated documentation
- [ ] Modified build scripts

## Testing

- [ ] Manual testing completed
- [ ] Build validation passed
- [ ] CrossOver integration verified

## Impact

- [ ] New functionality
- [ ] Bug fix
- [ ] Performance improvement
- [ ] Documentation update

## Related Issues

- Fixes: #123
- Related: #456
```text

### Code Review Process

#### Review Checklist

```markdown

## Code Review Checklist

### Code Quality

- [ ] Code follows project standards
- [ ] Proper error handling
- [ ] Adequate documentation
- [ ] No syntax errors

### Functionality

- [ ] All tests pass
- [ ] Build successful
- [ ] CrossOver integration works
- [ ] No regressions

### Security

- [ ] No sensitive data exposed
- [ ] Proper file permissions
- [ ] Safe input handling

### Performance

- [ ] No performance regressions
- [ ] Efficient resource usage
- [ ] Proper memory management
```bash

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue 1: Build Failures

```bash

# Debug build issues

./scripts/build-wine.sh all --verbose

# Check build logs

tail -f build/wine-build64/make.log

# Verify dependencies

brew list --versions bison mingw-w64 meson
```bash

#### Issue 2: CrossOver Integration Problems

```bash

# Check if patched app exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify module swap

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Check code signature

codesign -dv /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 3: Endfield Launch Failures

```bash

# Enable debug logging

export WINEDEBUG="err+all,+seh,+loaddll"
export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S).txt"

# Launch with debug

./scripts/launch-endfield.sh

# Check logs

tail -f "$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S).txt"
```bash

### Debugging Scripts

#### Build Debug Script

```bash

# !/bin/bash

# scripts/debug-build.sh

set -euo pipefail

log_info() {
    echo "[DEBUG] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

log_info "Starting build debug..."
log_info "Checking system requirements..."

# Check for required tools

command -v git || log_error "git not found"
command -v cmake || log_error "cmake not found"
command -v make || log_error "make not found"

# Check macOS version

macos_version=$(sw_vers -productVersion)
log_info "macOS version: $macos_version"

# Check Xcode CLT

if ! xcode-select -p >/dev/null 2>&1; then
    log_error "Xcode Command Line Tools not installed"
fi

log_info "Debug check completed"
```bash

#### Runtime Debug Script

```bash

# !/bin/bash

# scripts/debug-runtime.sh

set -euo pipefail

log_info() {
    echo "[RUNTIME] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

log_error() {
    echo "[RUNTIME-ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

APP_PATH="${1:-/Applications/CrossOver_Endfield_Patch.app}"
BOTTLE_NAME="${2:-Arknights Endfield}"

log_info "Starting runtime debug for $APP_PATH"
log_info "Target bottle: $BOTTLE_NAME"

# Check patched app

if [[ ! -d "$APP_PATH" ]]; then
    log_error "Patched app not found: $APP_PATH"
    exit 1
fi

# Check bottle

BOTTLE_PATH="$HOME/Library/Application Support/CrossOver/Bottles/$BOTTLE_NAME"
if [[ ! -d "$BOTTLE_PATH" ]]; then
    log_error "Bottle not found: $BOTTLE_NAME"
    exit 1
fi

# Check graphics backend

CX_BOTTLE_CONF="$BOTTLE_PATH/cxbottle.conf"
if [[ -f "$CX_BOTTLE_CONF" ]]; then
    CX_GRAPHICS_BACKEND=$(grep "CX_GRAPHICS_BACKEND" "$CX_BOTTLE_CONF" | cut -d'=' -f2 | tr -d ' "')
    log_info "Graphics backend: $CX_GRAPHICS_BACKEND"
else
    log_warning "cxbottle.conf not found"
fi

# Check for required modules

REQUIRED_MODULES=(
    "x86_64-unix/ntdll.so"
    "x86_64-windows/kernel32.dll"
    "x86_64-windows/ntoskrnl.exe"
)

for module in "${REQUIRED_MODULES[@]}"; do
    MODULE_PATH="$APP_PATH/Contents/SharedSupport/CrossOver/lib/wine/$module"
    if [[ -f "$MODULE_PATH" ]]; then
        log_info "Found module: $module"
    else
        log_error "Missing module: $module"
    fi
done

log_info "Runtime debug completed"
```bash

## Build and Release Processes

### Build Process

#### Local Build

```bash

# Complete local build process

# !/bin/bash

set -euo pipefail

log_info "Starting Endfield_FineWine build process..."

# Step 1: Build dependencies

log_info "Installing dependencies..."
./scripts/build-wine.sh deps

# Step 2: Fetch Wine source

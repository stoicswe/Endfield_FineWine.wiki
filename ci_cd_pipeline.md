# Endfield_FineWine - Development Documentation

## Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

### Key Features

- Patches CrossOver Wine for Apple Silicon compatibility
- Supports ACE anti-cheat services on macOS
- Optimizes DX11/Vulkan calls to Apple's D3DMetal
- Includes comprehensive build and deployment scripts
- Provides detailed technical documentation

---

## 1. Development Environment Setup

### Prerequisites

#### macOS Requirements

```bash

# Required system tools

xcode-select --install          # Xcode Command Line Tools
softwareupdate --install-rosetta --agree-to-license  # Rosetta 2 for x86_64 Wine

# Package manager (recommended)

# macOS includes Homebrew at /opt/homebrew on Apple Silicon

brew install git cmake make pkg-config bison
```bash

#### CrossOver Requirements

```bash

# Licensed CrossOver 26.3 (required for Wine ABI compatibility)

# Download from: https://www.codeweavers.com/crossover

# Must be installed at /Applications/CrossOver.app

```bash

#### Optional: GPTK4 (Highly Recommended)

```bash

# Apple's Game Porting Toolkit 4 for optimal performance

# Download from: https://developer.apple.com/games/game-porting-toolkit/

# Mount the "Evaluation environment for Windows games" DMG

```bash

### Installation Steps

#### Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Build Dependencies

```bash

# Build script handles all dependencies automatically

./scripts/build-wine.sh deps
```python

---

## 2. Coding Standards and Guidelines

### Python Style (Scripts in .github/scripts/)

#### PEP 8 Compliance

```python

# scripts/build-wine.sh

# !/usr/bin/env bash

set -euo pipefail

# Use consistent naming conventions

function build_dependencies() {
    echo "Building dependencies..."
}

function apply_patches() {
    echo "Applying patches..."
}

# Use descriptive variable names

readonly BUILD_DIR="${PWD}/build"
readonly WINE_SOURCE_DIR="${BUILD_DIR}/wine-src"
```python

#### Documentation Standards

```python
"""
scripts/build-wine.sh - Build CrossOver Wine with Endfield patches

This script builds a custom Wine distribution for running Arknights: Endfield
on Apple Silicon macOS. It handles dependency installation, source fetching,
patch application, configuration, and compilation.

Usage:
    ./scripts/build-wine.sh [deps|fetch|apply|configure|build|all]

The 'all' target performs the complete build process.
"""

def main():
    """Main build orchestration function."""

# Implementation here

```python

### Shell Script Standards

```bash

# scripts/swap-into-crossover.sh

# !/usr/bin/env bash

# Error handling

set -euo pipefail

# Logging function

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*"
}

# Usage function

usage() {
    cat << EOF
Usage: $0 [OPTIONS]

Options:
    --help          Show this help message
    --dry-run       Show what would be done without making changes
    --verbose       Enable verbose output
EOF
}
```text

---

## 3. Project Structure and Architecture

### Directory Structure

```yaml
Endfield_FineWine/
├── .github/
│   └── scripts/
│       ├── build-wine.sh              # Wine build automation
│       ├── swap-into-crossover.sh    # Module deployment
│       ├── create-bottle.sh          # Bottle configuration
│       ├── launch-endfield.sh        # Game launch wrapper
│       └── generate-wiki.py          # Documentation generator
├── scripts/
│   ├── build-wine.sh                  # Build orchestration
│   ├── swap-into-crossover.sh         # Module deployment
│   ├── create-bottle.sh               # Bottle setup
│   └── launch-endfield.sh             # Game launch
├── patches/
│   ├── stage1-macos/                  # Rosetta 2 fixes
│   └── stage2-dwproton/               # ACE anti-cheat patches
├── docs/
│   ├── README.md                      # User documentation
│   ├── installation.md                # Setup guide
│   ├── technical.md                   # Architecture details
│   └── performance.md                 # Performance analysis
├── patcher-app/
│   ├── README.md                      # GUI patcher documentation
│   └── Sources/                       # Swift application code
├── LICENSE
└── CONTRIBUTING.md
```text

### Architecture Overview

#### Core Components

1. **Patched Wine Modules**
  - `ntdll.so`: Rosetta 2 signal handling fixes
  - `kernel32.dll`: KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe`: 17 kernel backports

2. **Graphics Pipeline**
  - DXMT (D3D11 → Metal translation)
  - D3DMetal (DirectX → Metal)
  - Optional GPTK4 integration

3. **Build System**
  - Custom Wine build scripts
  - Module swapping automation
  - Code signing and verification

#### Technical Architecture

```mermaid
graph LR
    A[Game (Endfield.exe)] --> B[Unity Engine]
    B --> C[DirectX 11 (-force-d3d11)]
    C --> D[DXMT/D3DMetal]
    D --> E[Apple Silicon GPU]
    
    A --> F[ACE Anti-Cheat]
    F --> G[Kernel Driver (ACE-BASE.sys)]
    G --> H[Wine ntoskrnl.exe]
    
    A --> I[VMProtect/TenProtect]
    I --> J[Rosetta 2 Signal Handler]
    J --> K[Wine ntdll.so]
```html

---

## 4. Testing Procedures

### Current Status

**Testing: False** - The project currently does not include automated tests.

### Manual Testing Procedures

#### Basic Functionality Test

```bash

# Test patched CrossOver app

open /Applications/CrossOver_Endfield_Patch.app

# Verify game launches

# Expected: Login screen appears, no crashes

```bash

#### Graphics Backend Test

```bash

# Test DXMT backend

export CX_GRAPHICS_BACKEND=dxmt
./scripts/launch-endfield.sh

# Test D3DMetal backend

export CX_GRAPHICS_BACKEND=d3dmetal
./scripts/launch-endfield.sh
```bash

#### ACE Anti-Cheat Verification

```bash

# Check ACE components are loaded

./scripts/01-capture-failure.sh 2>&1 | grep -i "ACE\|anti-cheat"

# Expected: ACE components loaded successfully

```python

---

## 5. CI/CD Pipeline

### GitHub Actions Workflow

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build Endfield FineWine

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-latest
    strategy:
      matrix:
        arch: [x86_64]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up environment
      run: |
        sudo xcode-select -switch /Applications/Xcode.app
        softwareupdate --install-rosetta --agree-to-license
    
    - name: Build Wine
      run: |
        ./scripts/build-wine.sh all
      timeout-minutes: 120
    
    - name: Deploy to CrossOver
      run: |
        ./scripts/swap-into-crossover.sh
      env:
        DEST_APP: /Applications/CrossOver_Endfield_Patch.app
    
    - name: Create Bottle
      run: |
        ./scripts/create-bottle.sh
      env:
        BOTTLE_NAME: "Arknights Endfield"
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v4
      with:
        name: endfield-wine-build
        path: |
          build/
          /Applications/CrossOver_Endfield_Patch.app
```yaml

#### Nightly Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly-build:
    runs-on: macos-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Build and deploy
      run: |
        ./scripts/build-wine.sh all
        ./scripts/swap-into-crossover.sh
        ./scripts/create-bottle.sh
      env:
        DEST_APP: /Applications/CrossOver_Endfield_Patch.app
        BOTTLE_NAME: "Arknights Endfield"
```text

---

## 6. Contribution Guidelines

### Contribution Process

#### 1. Fork the Repository

```bash
git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2. Create Feature Branch

```bash
git checkout -b feature/your-feature-name
```bash

#### 3. Make Changes

- Follow existing code style
- Update documentation as needed
- Ensure code compiles on target platforms

#### 4. Commit Changes

```bash
git add .
git commit -m "Add your feature description

Co-authored-by: openhands <openhands@all-hands.dev>"
```bash

#### 5. Push and Create Pull Request

```bash
git push origin feature/your-feature-name

# Create PR on GitHub

```bash

### Commit Message Guidelines

```bash

# Feature branches

feat: add new Endfield compatibility option

# Bug fixes

fix: resolve Rosetta 2 NOP exception handling

# Documentation

docs: update installation instructions for macOS 14

# Code quality

style: format Python scripts according to PEP 8
chore: update dependency versions
```python

### Pull Request Checklist

- [ ] Code follows project coding standards
- [ ] Documentation updated
- [ ] No breaking changes
- [ ] Tests pass (if applicable)
- [ ] CI/CD pipeline passes
- [ ] Related issues referenced

---

## 7. Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue 1: CrossOver_Endfield_Patch is damaged

```bash

# Solution: Re-seal the bundle

./scripts/swap-into-crossover.sh

# Manual fix if needed

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 2: White Screen After Game Update

```bash

# Solution: Force DirectX 11 renderer

# Method 1: Using launcher

# Select "Launch with DirectX 11" in the dropdown next to Start

# Method 2: Using launch script

./scripts/launch-endfield.sh -force-d3d11

# Method 3: Direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Issue 3: Missing Dependencies

```bash

# Install required dependencies

brew install git cmake make pkg-config bison

# Verify installation

which git cmake make pkg-config bison
```bash

### Debug Logging

```bash

# Enable debug logging for troubleshooting

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Direct wine with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --debugmsg "err+all,+seh" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

### Troubleshooting Scripts

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Check system resources

top -l 1 -o mem -n 10 -stats command,mem
sysctl vm.swapusage
memory_pressure | tail -1

# Verify Wine modules

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```text

---

## 8. Build and Release Processes

### Build Process

#### Complete Build Script

```bash

# !/bin/bash

# build.sh - Complete build process

set -euo pipefail

echo "Starting Endfield_FineWine build process..."

# Step 1: Build dependencies

echo "Step 1: Building dependencies..."
./scripts/build-wine.sh deps

# Step 2: Fetch Wine source

echo "Step 2: Fetching Wine source..."
./scripts/build-wine.sh fetch

# Step 3: Apply patches

echo "Step 3: Applying patches..."
./scripts/build-wine.sh apply

# Step 4: Configure Wine

echo "Step 4: Configuring Wine..."
./scripts/build-wine.sh configure

# Step 5: Build Wine

echo "Step 5: Building Wine..."
./scripts/build-wine.sh build

# Step 6: Deploy to CrossOver

echo "Step 6: Deploying to CrossOver..."
./scripts/swap-into-crossover.sh

# Step 7: Create bottle

echo "Step 7: Creating bottle..."
./scripts/create-bottle.sh

echo "Build completed successfully!"
```bash

#### Build Options

```bash

# Build dependencies only

./scripts/build-wine.sh deps

# Fetch Wine source only

./scripts/build-wine.sh fetch

# Apply patches only

./scripts/build-wine.sh apply

# Configure Wine only

./scripts/build-wine.sh configure

# Build Wine only

./scripts/build-wine.sh build

# Complete build

./scripts/build-wine.sh all
```bash

### Release Process

#### Version Bumping

```bash

# Update version in multiple files

sed -i '' 's/VERSION = "[0-9]\+\.[0-9]\+\.[0-9]\+"/VERSION = "1.0.0"/' setup.py
sed -i '' 's/version = "[0-9]\+\.[0-9]\+\.[0-9]\+"/version = "1.0.0"/' pyproject.toml
```bash

#### Create Release

```bash

# Create git tag

git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0

# Create GitHub release

gh release create v1.0.0 \
  --title "Version 1.0.0" \
  --notes "Release notes for version 1.0.0"
```text

---

## 9. Code Review Procedures

### Code Review Checklist

#### Pull Request Review

```markdown

## Code Review Checklist

### ✅ Code Quality

- [ ] Code follows project coding standards
- [ ] No syntax errors or linting issues
- [ ] Appropriate variable and function naming
- [ ] Comments and documentation updated

### ✅ Functionality

- [ ] New features work as expected
- [ ] Existing functionality preserved
- [ ] Edge cases handled
- [ ] Error conditions tested

### ✅ Performance

- [ ] No performance regressions
- [ ] Memory usage optimized
- [ ] Efficient algorithms used

### ✅ Compatibility

- [ ] Works on target platforms
- [ ] Cross-platform compatibility maintained
- [ ] Dependencies properly managed

### ✅ Documentation

- [ ] Code documented
- [ ] User guides updated
- [ ] API documentation complete

### ✅ Security

- [ ] No security vulnerabilities introduced
- [ ] Input validation implemented
- [ ] Error handling secure
```javascript

### Review Process

1. **Initial Review**: Automated checks and basic code review
2. **Technical Review**: Deep technical analysis by maintainers
3. **Functional Review**: Testing and verification
4. **Final Approval**: Merge decision and deployment

### Review Comments Template

```markdown

## Code Review Comments

### ✅ Approved Changes

- [ ] Feature implementation
- [ ] Code quality improvements
- [ ] Documentation updates

### ⚠️ Changes Needed

- [ ] Fix linting issues
- [ ] Add missing tests
- [ ] Update documentation

### ❌ Rejected Changes

- [ ] Security concerns
- [ ] Breaking changes
- [ ] Performance regressions
```text

---

## 10. Development Tools

### Required Tools

#### Version Control

```bash

# Git configuration

git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# GitHub CLI (for releases)

brew install gh
gh auth login
```bash

#### Development Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Package managers

# macOS (built-in)

softwareupdate --install-rosetta --agree-to-license

# Homebrew (recommended)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Development tools

brew install git cmake make pkg-config bison
```python

#### Build Tools

```bash

# Python (for documentation generation)

brew install python3

# Node.js (for some build tools)

brew install node

# Docker (optional, for cross-platform builds)

brew install docker
```bash

### Development Environment Setup Script

```bash

# !/bin/bash

# setup-dev-env.sh - Setup development environment

set -euo pipefail

echo "Setting up Endfield_FineWine development environment..."

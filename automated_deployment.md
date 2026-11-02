# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project addresses three main challenges:
1. VMProtect/TenProtect anti-tamper protection
2. ACE (Anti-Cheat Expert) anti-cheat compatibility
3. Graphics translation pipeline (D3DMetal/DXMT/DXVK)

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

---

## Development Environment Setup

### Prerequisites

#### System Requirements

```bash

# macOS (required)

macOS 15 (Sequoia) or newer - tested on 27.0 and 26.5

# Hardware

Apple Silicon (M-series) - Intel not supported
Minimum 16 GB RAM recommended
Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini)

# Software

- Xcode Command Line Tools: `xcode-select --install`
- Homebrew: `https://brew.sh`
- Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`
- CrossOver 26.3 (licensed from codeweavers.com)
```bash

#### Development Tools Installation

```bash

# Install Homebrew packages

brew install git wget cmake make pkg-config bison
brew install mingw-w64 meson

# Install CrossOver's patched clang (if needed)

brew tap gcenx/wine
brew install cx-llvm

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Environment Configuration

```bash

# Set up environment variables

export PATH="$HOME/opt/homebrew/bin:$PATH"
export CC="$(brew --prefix)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14

# Create build directory

mkdir -p build
cd build
```bash

### Development Workflow

#### Initial Setup Script

```bash

# !/bin/bash

# setup-dev.sh - One-time development environment setup

set -euo pipefail

echo "=== Endfield_FineWine Development Environment Setup ==="

# Check macOS version

if [[ $(sw_vers -productVersion) == 10.* ]]; then
    echo "❌ ERROR: macOS 10.x is not supported. Please upgrade to macOS 15+."
    exit 1
fi

# Check for Rosetta

if ! arch -x86_64 true 2>/dev/null; then
    echo "❌ ERROR: Rosetta 2 is not installed or enabled."
    echo "Please install Rosetta: softwareupdate --install-rosetta --agree-to-license"
    exit 1
fi

# Check for Homebrew

if ! command -v brew >/dev/null 2>&1; then
    echo "❌ ERROR: Homebrew is not installed."
    echo "Please install Homebrew: https://brew.sh"
    exit 1
fi

# Install dependencies

echo "📦 Installing development dependencies..."
brew install git wget cmake make pkg-config bison mingw-w64 meson

# Check for required tools

echo "🔍 Checking development tools..."
command -v clang >/dev/null || { echo "❌ ERROR: clang not found"; exit 1; }
command -v make >/dev/null || { echo "❌ ERROR: make not found"; exit 1; }
command -v git >/dev/null || { echo "❌ ERROR: git not found"; exit 1; }

# Clone repository if not exists

if [ ! -d "Endfield_FineWine" ]; then
    echo "📥 Cloning repository..."
    git clone <your-fork-url> Endfield_FineWine
    cd Endfield_FineWine
else
    cd Endfield_FineWine
    echo "✅ Repository already exists"
fi

echo "✅ Development environment setup complete!"
echo "Next steps:"
echo "1. cd Endfield_FineWine"
echo "2. ./scripts/build-wine.sh all  # Build the patched Wine"
echo "3. ./scripts/swap-into-crossover.sh  # Deploy into CrossOver"
```python

---

## Coding Standards and Guidelines

### Code Style

#### Python Scripts

```python

# PEP 8 compliance

import os
import sys
from pathlib import Path

def example_function(param1: str, param2: int = 0) -> bool:
    """
    Example function following PEP 8 standards.
    
    Args:
        param1: First parameter description
        param2: Second parameter description (default: 0)
    
    Returns:
        bool: Function result
    
    Raises:
        ValueError: If parameters are invalid
    """
    if not isinstance(param1, str):
        raise ValueError("param1 must be a string")
    
    return len(param1) > param2
```bash

#### Shell Scripts

```bash

# !/usr/bin/env bash

# scripts/example.sh - Shell script following best practices

set -euo pipefail
IFS=$'\n' # Make line splitting consistent

# Use absolute paths

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/../.." && pwd)"

# Logging function

log() {
    local level="$1"
    shift
    local message="$*"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$level] $message"
}

# Error handling

error_exit() {
    log "ERROR" "$*"
    exit 1
}

# Main script

main() {
    local config_file="${PROJECT_ROOT}/config.ini"
    
    if [ ! -f "$config_file" ]; then
        error_exit "Configuration file not found: $config_file"
    fi
    
    log "INFO" "Script started successfully"

# Script logic here

}

main "$@"
```bash

### Documentation Standards

#### Markdown Documentation

```markdown

# Document Title

## Section Heading

### Subsection Heading

Content paragraph with **bold** and *italic* text.

#### Code Blocks

```bash

# Command example

git clone <repository-url> project-name
cd project-name
./scripts/build-wine.sh all
```bash

#### Tables

| Component | Purpose | Status |
|-----------|---------|--------|
| ntdll.so | Rosetta fixes + ACE timing | ✅ Working |
| kernel32.dll | KiUserDispatcher spoof | ✅ Working |
| ntoskrnl.exe | ACE kernel backports | ✅ Working |

#### Lists

- **Unordered list**:
  - Item 1
  - Item 2
  - Item 3

- **Ordered list**:
  1. First item
  2. Second item
  3. Third item

#### Links and References

- [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- [Documentation](https://endfield-finewine.web.app)
- [Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

### Commit Message Guidelines

```bash

# Example commit messages

git commit -m "feat: add Rosetta 2 NOP handling for VMProtect compatibility"

git commit -m "fix: resolve ACE kernel driver timing issues with NtDelayExecution"

git commit -m "docs: update installation instructions for macOS 27"

git commit -m "test: add unit tests for signal handling fixes"

git commit -m "refactor: clean up build scripts and improve error handling"
```text

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── docs/                    # Documentation
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── troubleshooting.md
├── scripts/                 # Development scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── patches/                 # Wine patches
│   ├── x64/
│   │   ├── stage1-macos/
│   │   └── stage2-dwproton/
│   └── README.md
├── patcher-app/             # GUI patcher
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   └── PatcherEngine.swift
│   └── README.md
├── .github/                 # CI/CD configuration
│   ├── workflows/
│   │   ├── build.yml
│   │   └── nightly.yml
│   └── scripts/
│       └── generate-wiki.py
├── tests/                   # Test suite
│   └── test-msync-waitall.py
└── README.md                # Project documentation
```text

### Architecture Overview

#### Core Components

1. **Patched Wine Modules**
  - `ntdll.so`: Rosetta 2 signal handling fixes
  - `kernel32.dll`: KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe`: ACE kernel service stubs

2. **Build System**
  - Custom Wine build with minimal dependencies
  - Cross-platform compilation scripts
  - Automated testing and validation

3. **Integration Layer**
  - CrossOver app bundle manipulation
  - Code signing and entitlements management
  - Bottle creation and configuration

#### Technical Architecture

```mermaid
graph TD
    A[Game Process] --> B(Wine x86_64 under Rosetta 2)
    B --> C[Patched ntdll.so]
    B --> D[Patched kernel32.dll]
    B --> E[Patched ntoskrnl.exe]
    C --> F[Rosetta Signal Fixes]
    D --> G[KiUser*Dispatcher Spoof]
    E --> H[ACE Kernel Backports]
    B --> I[Graphics Backend]
    I --> J[D3DMetal/DXMT/DXVK]
    J --> K[Apple Silicon GPU]
```javascript

### Key Design Decisions

#### Why Surgical Module Swapping?

Instead of rebuilding the entire CrossOver app, we swap only three critical modules:

1. **Minimal Impact**: Preserves all other CrossOver functionality
2. **Maintainability**: Easier to debug and update individual components
3. **Compatibility**: Works with existing CrossOver features (GPTK, MoltenVK, etc.)

#### Why x86_64-Only Build?

- Endfield is 64-bit only
- Rosetta 2 handles x86_64→arm64 translation
- Future-proofs against native arm64 CrossOver changes

---

## Testing Procedures

### Test Suite Structure

#### Unit Tests

```python

# tests/test_msync_waitall.py

import unittest
import time
import threading
from unittest.mock import patch, MagicMock

class TestMSyncWaitAll(unittest.TestCase):
    """Test MSync waitall functionality."""
    
    def setUp(self):
        """Set up test fixtures."""
        self.test_file = "/tmp/test_msync_file"
        Path(self.test_file).touch()
    
    def tearDown(self):
        """Clean up test fixtures."""
        if Path(self.test_file).exists():
            Path(self.test_file).unlink()
    
    def test_file_writing(self):
        """Test basic file writing functionality."""
        with open(self.test_file, 'w') as f:
            f.write("test data")
        
        self.assertTrue(Path(self.test_file).exists())
        self.assertEqual(Path(self.test_file).read_text(), "test data")
    
    def test_concurrent_access(self):
        """Test concurrent file access."""
        def write_data(thread_id):
            with open(self.test_file, 'a') as f:
                f.write(f"data from thread {thread_id}\\n")
        
        threads = []
        for i in range(5):
            thread = threading.Thread(target=write_data, args=(i,))
            threads.append(thread)
            thread.start()
        
        for thread in threads:
            thread.join()
        
        content = Path(self.test_file).read_text()
        self.assertIn("data from thread 0", content)
        self.assertIn("data from thread 4", content)
```bash

#### Integration Tests

```bash

# !/bin/bash

# scripts/run-tests.sh

set -euo pipefail

echo "🧪 Running Endfield_FineWine tests..."

# Build the patched Wine if not already built

if [ ! -d "build/wine-build64" ]; then
    echo "📦 Building patched Wine..."
    ./scripts/build-wine.sh all
fi

# Run unit tests

echo "📝 Running unit tests..."
python3 -m pytest tests/ -v

# Run integration tests

echo "🔬 Running integration tests..."
./scripts/test-integration.sh

echo "✅ All tests completed!"
```bash

### Test Coverage

#### Coverage Requirements

```bash

# .coveragerc

[run]
source = scripts/
omit =
    */tests/*
    */patcher-app/*
    */build/*

[report]
exclude_lines =
    pragma: no cover
    def __repr__
    raise AssertionError
    raise NotImplementedError
```python

#### Test Reporting

```yaml

# .github/workflows/test.yml

name: Test Suite

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: macos-latest
    strategy:
      matrix:
        python-version: [3.9, 3.10, 3.11]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v3
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Install dependencies
      run: |
        python3 -m pip install --upgrade pip
        pip3 install -r requirements.txt
    
    - name: Run unit tests
      run: |
        python3 -m pytest tests/ --cov=scripts/ --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
        flags: unittests
```python

---

## CI/CD Pipeline

### GitHub Actions Workflow

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build and Test

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-14 # Latest macOS with Apple Silicon
    strategy:
      matrix:
        include:
          - arch: x86_64
            target: wine-build64
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
      with:
        fetch-depth: 0
    
    - name: Set up environment
      run: |
        sudo chown -R $(whoami) $HOME
        export PATH="$HOME/opt/homebrew/bin:$PATH"
        arch -x86_64 bash -c "export CC=\$(brew --prefix)/bin/clang && export CXX=\$(brew --prefix)/bin/clang++ && ./scripts/build-wine.sh deps"
    
    - name: Build Wine
      run: |
        arch -x86_64 bash -c "./scripts/build-wine.sh all"
    
    - name: Test build artifacts
      run: |
        arch -x86_64 bash -c "./scripts/test-build.sh"
    
    - name: Upload build artifacts
      uses: actions/upload-artifact@v3
      with:
        name: wine-build-${{ matrix.arch }}
        path: build/
        retention-days: 7
    
    - name: Generate documentation
      run: |
        python3 scripts/generate-docs.py
    
    - name: Upload documentation
      uses: actions/upload-pages-artifact@v3
      with:
        path: docs/
```yaml

#### Nightly Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Run at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly-build:
    runs-on: macos-14
    steps:
    - name: Checkout
      uses: actions/checkout@v3
    
    - name: Set up environment
      run: |
        sudo chown -R $(whoami) $HOME
        export PATH="$HOME/opt/homebrew/bin:$PATH"
    
    - name: Build with latest dependencies
      run: |
        arch -x86_64 bash -c "./scripts/build-wine.sh all"
    
    - name: Deploy to staging
      run: |
        arch -x86_64 bash -c "./scripts/deploy-staging.sh"
    
    - name: Run integration tests
      run: |
        arch -x86_64 bash -c "./scripts/test-integration.sh"
    
    - name: Notify on failure
      if: failure()
      uses: actions/github-script@v6
      with:
        script: |
          github.rest.api.createIssue({
            owner: context.repo.owner,
            repo: context.repo.repo,
            title: `Nightly Build Failed - ${new Date().toISOString()}`,
            body: 'The nightly build failed. Please check the workflow logs for details.',
            labels: ['build', 'nightly', 'failed']
          })
```python

### Deployment Pipeline

#### Staging Environment

```bash

# !/bin/bash

# scripts/deploy-staging.sh

set -euo pipefail

echo "🚀 Deploying to staging environment..."

# Validate build artifacts

if [ ! -f "build/wine-build64/dlls/ntdll/ntdll.so" ]; then
    echo "❌ ERROR: Patched ntdll.so not found"
    exit 1
fi

# Deploy to staging server

echo "📦 Deploying to staging..."
scp

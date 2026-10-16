# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This documentation provides comprehensive guidance for developers working on this project.

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools and Resources](#development-tools-and-resources)

---

## Development Environment Setup

### Prerequisites

#### System Requirements

```bash

# macOS 15 (Sequoia) or newer

# Apple Silicon (M-series) - Intel not supported

# Rosetta 2 installed

# Xcode Command Line Tools

# Homebrew (recommended)

```bash

#### Installation Steps

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install git wget cmake make pkg-config bison
brew install mingw-w64 meson

# Verify installation

git --version
cmake --version
make --version
```bash

### Development Environment Configuration

#### Environment Variables

```bash

# Set up development environment

export ENDFIELD_FINEWINE_ROOT="$HOME/Endfield_FineWine"
export WINE_BUILD_DIR="$ENDFIELD_FINEWINE_ROOT/build"
export CROSSOVER_PATH="/Applications/CrossOver.app"

# Development mode

export ENDFIELD_DEV_MODE=1
export WINEDEBUG="+all,+seh,+module,+ntoskrnl"
```bash

#### Shell Configuration

```bash

# Add to ~/.zshrc or ~/.bash_profile

echo 'export ENDFIELD_FINEWINE_ROOT="$HOME/Endfield_FineWine"' >> ~/.zshrc
echo 'export PATH="$ENDFIELD_FINEWINE_ROOT/scripts:$PATH"' >> ~/.zshrc
echo 'source "$ENDFIELD_FINEWINE_ROOT/scripts/dev-env.sh"' >> ~/.zshrc

# Reload shell

source ~/.zshrc
```python

---

## Coding Standards and Guidelines

### Code Style

#### Python Scripts

```python

# PEP 8 compliant

import os
import sys
from pathlib import Path

def example_function(param1: str, param2: int = 0) -> bool:
    """Example function with type hints and docstring.
    
    Args:
        param1: First parameter description
        param2: Second parameter with default value
        
    Returns:
        Boolean indicating success
        
    Raises:
        ValueError: If parameters are invalid
    """
    if not param1 or param2 < 0:
        raise ValueError("Invalid parameters")
    
    return True
```bash

#### Shell Scripts

```bash

# !/usr/bin/env bash

# Use bash 4+ features

set -euo pipefail

# Function with proper documentation

function build_wine() {
    local target="$1"
    local jobs=$(sysctl -n hw.ncpu)
    
    echo "Building Wine for $target with $jobs jobs"
    
# Error handling

    if ! ./configure --enable-win64 --with-vulkan; then
        echo "Configuration failed"
        exit 1
    fi
    
# Build

    make -j"$jobs"
}

# Usage example

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    build_wine "${1:-all}"
fi
```bash

### Documentation Standards

#### Markdown Documentation

```markdown

# Document Title

## Section Header

### Subsection Header

Content here...

- **Bold text** for important concepts
- *Italic text* for emphasis
- `code` for inline code
- Multi-line code blocks:

```bash
command --option value
```python

#### Code Comments

```python
"""
Module docstring with overview and usage examples.

Key features:
- Feature 1
- Feature 2
- Feature 3
"""

def complex_function(data: dict, options: list = None) -> dict:
    """Process complex data with error handling.
    
    This function demonstrates proper error handling and type checking.
    
    Args:
        data: Input dictionary to process
        options: Optional list of processing options
        
    Returns:
        Processed dictionary with results
        
    Raises:
        TypeError: If input types are invalid
        ValueError: If input values are out of range
    """
    try:

# Validate input

        if not isinstance(data, dict):
            raise TypeError("data must be a dictionary")
            
        if options is not None and not isinstance(options, list):
            raise TypeError("options must be a list")
            
# Process data

        result = {}
        for key, value in data.items():
            if isinstance(value, (int, float)) and value > 0:
                result[key] = value * 2
            else:
                result[key] = value
                
        return result
        
    except Exception as e:

# Log error and re-raise

        print(f"Error processing data: {e}")
        raise
```text

---

## Project Structure and Architecture

### Directory Structure

```text
Endfield_FineWine/
├── docs/                    # Documentation
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   └── ... (other docs)
├── scripts/                 # Development scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ... (other scripts)
├── patches/                 # Wine patches
│   ├── stage1-macos/
│   ├── stage2-dwproton/
│   └── ... (patch directories)
├── tests/                   # Test suite
│   ├── test-msync-waitall.py
│   └── ... (test files)
├── .github/                # GitHub workflows
│   ├── workflows/
│   │   ├── build.yml
│   │   ├── nightly.yml
│   │   └── update-wiki.yml
│   └── scripts/            # Wiki generation scripts
├── .gitignore
├── LICENSE
├── README.md
└── ... (other project files)
```bash

### Core Components

#### Build System

```bash

# Main build script

./scripts/build-wine.sh [all|deps|fetch|apply|configure|build]

# Build dependencies

./scripts/build-wine.sh deps

# Fetch Wine source

./scripts/build-wine.sh fetch

# Apply patches

./scripts/build-wine.sh apply

# Configure build

./scripts/build-wine.sh configure

# Build Wine

./scripts/build-wine.sh build
```bash

#### Module Swapping

```bash

# Deploy into CrossOver

./scripts/swap-into-crossover.sh [options]

# Create bottle

./scripts/create-bottle.sh [options]

# Launch game

./scripts/launch-endfield.sh [options]
```text

### Architecture Overview

#### Key Components

1. **Patched Wine Build**
  - Minimal 64-bit-only Wine
  - Custom patches for ACE anti-cheat
  - Rosetta 2 compatibility fixes

2. **Module Swapping**
  - Surgical replacement of 3 core Wine modules
  - Maintains CrossOver's proprietary components
  - Preserves licensing compliance

3. **Graphics Backend Support**
  - D3DMetal (default)
  - DXMT (DirectX 11 → Metal)
  - DXVK (DirectX → Vulkan → MoltenVK)

4. **Anti-Cheat Compatibility**
  - dw-proton patch port
  - Rosetta 2 signal handling fixes
  - ACE kernel driver emulation

---

## Testing Procedures

### Test Suite Structure

#### Test Files

```python

# tests/test-msync-waitall.py

"""
Test MSync waitall functionality.
Tests the synchronization primitives used by ACE.
"""

import unittest
import subprocess
import time
import os

class TestMSyncWaitall(unittest.TestCase):
    """Test MSync waitall functionality."""
    
    def setUp(self):
        """Set up test environment."""
        self.test_script = os.path.join(
            os.path.dirname(__file__),
            'scripts', 'test-msync.sh'
        )
    
    def test_msync_basic(self):
        """Test basic MSync functionality."""
        result = subprocess.run(
            [self.test_script, 'basic'],
            capture_output=True,
            text=True
        )
        self.assertEqual(result.returncode, 0)
    
    def test_msync_timeout(self):
        """Test MSync timeout handling."""
        result = subprocess.run(
            [self.test_script, 'timeout'],
            capture_output=True,
            text=True
        )
        self.assertNotEqual(result.returncode, 0)
    
    def test_msync_concurrent(self):
        """Test concurrent MSync operations."""
        result = subprocess.run(
            [self.test_script, 'concurrent'],
            capture_output=True,
            text=True
        )
        self.assertEqual(result.returncode, 0)

if __name__ == '__main__':
    unittest.main()
```bash

### Testing Workflow

#### Running Tests

```bash

# Run all tests

python -m pytest tests/ -v

# Run specific test

python -m pytest tests/test-msync-waitall.py -v

# Run tests with coverage

python -m pytest tests/ --cov=. --cov-report=html

# Run tests in debug mode

ENDFIELD_DEV_MODE=1 python -m pytest tests/ -v -s
```python

#### Test Capture Script

```bash

# !/usr/bin/env bash

# scripts/capture-test.sh

set -euo pipefail

TEST_NAME="${1:-test}"
LOG_DIR="${2:-logs}"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
LOG_FILE="$LOG_DIR/${TEST_NAME}-${TIMESTAMP}.log"

echo "Capturing test: $TEST_NAME"
echo "Log file: $LOG_FILE"

# Create log directory

mkdir -p "$LOG_DIR"

# Run test with logging

ENDFIELD_DEV_MODE=1 python -m pytest "tests/test-${TEST_NAME}.py" \
    -v \
    --tb=short \
    --log-cli \
    --log-cli-level=INFO \
    --capture=no \
    > "$LOG_FILE" 2>&1

echo "Test completed. Log saved to: $LOG_FILE"
```python

---

## CI/CD Pipeline

### GitHub Actions Workflow

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-latest
    strategy:
      matrix:
        arch: [x86_64]
        include:
          - arch: x86_64
            target: wine64
    
    steps:
    - name: Checkout
      uses: actions/checkout@v4
      with:
        fetch-depth: 1
    
    - name: Set up environment
      run: |
        softwareupdate --install-rosetta --agree-to-license
        export ENDFIELD_FINEWINE_ROOT="$GITHUB_WORKSPACE"
        export WINE_BUILD_DIR="$GITHUB_WORKSPACE/build"
    
    - name: Install dependencies
      run: |
        brew install git wget cmake make pkg-config bison mingw-w64 meson
    
    - name: Build Wine
      run: |
        ./scripts/build-wine.sh all
      env:
        ENDFIELD_DEV_MODE: "1"
    
    - name: Test build
      run: |
        ./scripts/test-build.sh
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v4
      with:
        name: wine-build-${{ matrix.arch }}-${{ github.run_number }}
        path: |
          build/wine-build64/
          build/wine32on64/
        retention-days: 7
```bash

#### Nightly Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Run daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly-build:
    runs-on: macos-latest
    
    steps:
    - name: Checkout
      uses: actions/checkout@v4
      with:
        fetch-depth: 1
    
    - name: Set up environment
      run: |
        softwareupdate --install-rosetta --agree-to-license
        export ENDFIELD_FINEWINE_ROOT="$GITHUB_WORKSPACE"
    
    - name: Build with latest patches
      run: |
        ./scripts/build-wine.sh all
        ./scripts/swap-into-crossover.sh
      env:
        ENDFIELD_DEV_MODE: "1"
        UPDATE: "1"
    
    - name: Run tests
      run: |
        python -m pytest tests/ -v
      env:
        ENDFIELD_DEV_MODE: "1"
    
    - name: Create release artifacts
      run: |
        ./scripts/create-release.sh
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```bash

### Testing Workflow

```yaml
name: Testing

on:
  pull_request:
    types: [opened, synchronize, reopened]
  push:
    branches: [main]

jobs:
  test:
    runs-on: macos-latest
    
    steps:
    - name: Checkout
      uses: actions/checkout@v4
    
    - name: Set up environment
      run: |
        softwareupdate --install-rosetta --agree-to-license
    
    - name: Install dependencies
      run: |
        brew install git python3
    
    - name: Run tests
      run: |
        python -m pytest tests/ -v --cov=. --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
        flags: unittests
        name: codecov-umbrella
```text

---

## Contribution Guidelines

### Contribution Process

#### 1. Fork the Repository

```bash

# Fork the repository on GitHub

# Clone your fork

git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2. Create a Feature Branch

```bash

# Create and switch to a new branch

git checkout -b feature/your-feature-name

# Add your changes

git add .
git commit -m "Add your feature description"

# Push to your fork

git push origin feature/your-feature-name
```sql

#### 3. Submit a Pull Request

1. Push your changes to your forked repository
2. Navigate to the original repository on GitHub
3. Click on "Pull requests"
4. Click "New pull request"
5. Select your branch as the source
6. Describe your changes in the pull request template

### Commit Message Guidelines

#### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

#### Commit Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code refactoring
- **test**: Adding tests
- **chore**: Maintenance tasks

#### Examples

```bash

# Add new feature

git commit -m "feat(rosetta): fix multi-byte NOP exception handling"

# Fix bug

git commit -m "fix(ace): resolve kernel driver initialization failure"

# Update documentation

git commit -m "docs(architecture): update component diagrams"

# Code style changes

git commit -m "style(code): apply prettier formatting"

# Refactoring

git commit -m "refactor(ntoskrnl): simplify guarded mutex implementation"

# Add tests

git commit -m "test(msync): add concurrent waitall tests"

# Chore

git commit -m "chore(deps): update dependency versions"
```text

### Pull Request Template

```markdown

## Description

Brief description of the changes and their purpose.

## Changes Made

- List of changes made in this pull request
- Include file paths and specific modifications

## Testing

- [ ] All existing tests pass
- [ ] New tests added
- [ ] Manual testing performed
- [ ] Performance impact assessed

## Breaking Changes

- [ ] No breaking changes
- [ ] Breaking changes documented

## Related Issues

- Fixes: #issue-number
- Related: #other-issue-number

## Review Checklist

- [ ] Code follows project coding standards
- [ ] Documentation updated
- [ ] Tests pass
- [ ] No linting errors
- [ ] Performance acceptable
```text

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue: Build Fails with "bison version too old"

```bash

# Error: Your bison version is too old

# Solution: Install newer bison via Homebrew

brew uninstall bison
brew install bison

# Add to PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
```bash

#### Issue: CrossOver Not Found

```bash

# Check CrossOver installation

ls -la /Applications/CrossOver.app

# Install if needed

brew install --cask crossover

# Set path

export CROSSOVER_PATH="/Applications/CrossOver.app"
```bash

#### Issue: Wine Build Fails

```bash

# Check build logs

cat build.log | grep -A 10 "error:"

# Common solutions

# 1. Ensure all dependencies are installed

# 2. Check available disk space

df -h .

# 3. Try clean build

rm -rf build
./

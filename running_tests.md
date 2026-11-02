# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This documentation provides comprehensive guidance for developers working on this project.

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
- [Development Tools](#development-tools)

---

## Development Environment Setup

### Prerequisites

#### System Requirements

```bash

# macOS (Apple Silicon)

- macOS 15 (Sequoia) or newer
- Rosetta 2 installed: softwareupdate --install-rosetta --agree-to-license
- Xcode Command Line Tools: xcode-select --install
- Homebrew: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required tools

brew install git cmake meson pkg-config bison mingw-w64
```bash

#### CrossOver Installation

```bash

# Download licensed CrossOver 26.3 from CodeWeavers

# Install to /Applications/CrossOver.app

```bash

#### Development Environment Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Set up development environment

mkdir -p ~/dev/Endfield_FineWine
cd ~/dev/Endfield_FineWine

# Install dependencies

brew install git cmake meson pkg-config bison mingw-w64

# Verify setup

git --version
cmake --version
meson --version
```bash

### Development Workflow

#### Branch Management

```bash

# Create feature branch

git checkout -b feature/your-feature-name

# Push to remote

git push origin feature/your-feature-name

# Create pull request

git checkout main
git pull origin main
```bash

#### Environment Configuration

```bash

# Set up environment variables

export CX_ROOT="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
export WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

# Development tools

export DEBUG=1
export NO_UI=0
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

def example_function(param_name: str) -> bool:
    """Example function with type hints.
    
    Args:
        param_name: Description of parameter
        
    Returns:
        True if successful, False otherwise
    """
    if not param_name:
        return False
    return True

# Use double quotes for strings

message = "This is a message"

# Use 4 spaces for indentation

if condition:
    do_something()
    do_another_thing()
```bash

#### Shell Scripts

```bash

# !/usr/bin/env bash

# Use double quotes for strings

message="This is a message"

# Use 4 spaces for indentation

if [ condition ]; then
    do_something
    do_another_thing
fi

# Use -e for error handling

set -e
```text

### Documentation Standards

#### Markdown Documentation

```markdown

# Document Title

## Section Header

### Subsection Header

- Use clear, descriptive language
- Include code examples where helpful
- Follow consistent formatting
- Use tables for comparative information
- Include links to related documentation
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
├── scripts/                 # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── patches/                 # Wine patches
│   ├── x64/
│   │   ├── stage1-macos/
│   │   └── stage2-dwproton/
│   └── README.md
├── patcher-app/             # GUI patcher application
├── .github/                # GitHub workflows
│   ├── workflows/
│   └── scripts/
├── build/                  # Build artifacts
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```bash

### Key Components

#### Build System

```bash

# Main build script

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

#### Module Swapping

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# Create game bottle

./scripts/create-bottle.sh
```bash

#### Testing Framework

```bash

# Run tests

./scripts/test-endfield.sh

# Capture failures

./scripts/01-capture-failure.sh
```text

---

## Testing Procedures

### Test Suite Structure

#### Unit Tests

```python

# tests/test-msync-waitall.py

import unittest
from unittest.mock import patch, MagicMock

class TestMSyncWaitAll(unittest.TestCase):
    def setUp(self):
        self.mock_ntdll = MagicMock()
        
    def test_ntdelayexecution_timing(self):
        """Test NtDelayExecution timing implementation"""
        with patch('dlls.ntdll.ntdll.so', self.mock_ntdll):
            result = self.mock_ntdll.NtDelayExecution()
            self.assertIsNotNone(result)
            
    def test_rosetta_nop_skip(self):
        """Test Rosetta 2 NOP instruction skipping"""
        with patch('dlls.ntdll.signal_x86_64.handle_cet_nop') as mock_handler:
            mock_handler.return_value = True
            result = self.mock_ntdll.handle_cet_nop(0x0F1FC1)
            self.assertTrue(result)
```bash

#### Integration Tests

```bash

# !/bin/bash

# scripts/test-endfield.sh

set -e

echo "Running Endfield integration tests..."

# Test 1: Build patched Wine

echo "Step 1: Building patched Wine..."
./scripts/build-wine.sh all

# Test 2: Deploy to CrossOver

echo "Step 2: Deploying to CrossOver..."
./scripts/swap-into-crossover.sh

# Test 3: Create bottle

echo "Step 3: Creating bottle..."
./scripts/create-bottle.sh

# Test 4: Verify installation

echo "Step 4: Verifying installation..."
if [ -f "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/Player.log" ]; then
    echo "✅ Installation successful"
else
    echo "❌ Installation failed"
    exit 1
fi

echo "All tests passed!"
```python

### Test Coverage

#### Code Coverage Configuration

```python

# .coveragerc

[run]
source = .
omit =
    */tests/*
    */scripts/*
    */build/*

[report]
exclude_lines =
    pragma: no cover
    def __repr__
    raise AssertionError
    raise NotImplementedError
```python

#### Test Reporting

```bash

# Generate coverage report

coverage run --source=. -m pytest tests/
coverage report -m
coverage html
open htmlcov/index.html
```python

---

## CI/CD Pipeline

### GitHub Actions Workflow

#### Main Workflow (`.github/workflows/build.yml`)

```yaml
name: Build and Test

on:
  push:
    branches: [ main, develop ]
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
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install -r requirements-dev.txt
    
    - name: Run tests
      run: |
        pytest tests/
        ./scripts/test-endfield.sh
    
    - name: Build Wine
      run: |
        ./scripts/build-wine.sh all
    
    - name: Deploy to CrossOver
      run: |
        ./scripts/swap-into-crossover.sh
    
    - name: Create bottle
      run: |
        ./scripts/create-bottle.sh
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v3
      with:
        name: build-artifacts
        path: |
          build/
          *.log
```yaml

#### Nightly Build (`.github/workflows/nightly.yml`)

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
    - uses: actions/checkout@v3
    
    - name: Set up environment
      run: |
        softwareupdate --install-rosetta --agree-to-license
        ./scripts/build-wine.sh all
    
    - name: Deploy to CrossOver
      run: |
        ./scripts/swap-into-crossover.sh
    
    - name: Create bottle
      run: |
        ./scripts/create-bottle.sh
    
    - name: Upload nightly build
      uses: actions/upload-artifact@v3
      with:
        name: nightly-build
        path: |
          /Applications/CrossOver_Endfield_Patch.app
          build/
```text

---

## Contribution Guidelines

### Contributing to the Project

#### Code Contributions

```markdown

## How to Contribute

### 1. Fork the Repository

1. Go to https://github.com/stoicswe/Endfield_FineWine
2. Click the "Fork" button in the top-right corner
3. Clone your forked repository:
   git clone https://github.com/your-username/Endfield_FineWine.git
   cd Endfield_FineWine

### 2. Set Up Your Development Environment

1. Follow the Development Environment Setup section
2. Create a feature branch:
   git checkout -b feature/your-feature-name

### 3. Make Your Changes

1. Implement your feature or fix
2. Follow the coding standards
3. Add tests for new functionality
4. Update documentation if needed

### 4. Submit Your Changes

1. Commit your changes:
   git add .
   git commit -m "Add your commit message"
   
2. Push to your branch:
   git push origin feature/your-feature-name

3. Open a Pull Request:
  - Go to https://github.com/stoicswe/Endfield_FineWine
  - Click on "Pull requests"
  - Click "New pull request"
  - Select your branch as the base
  - Add a descriptive title and description
  - Click "Create pull request"

### 5. Code Review Process

1. Wait for reviewers to provide feedback
2. Address any comments or changes requested
3. Update your branch and commit again
4. Once approved, your changes will be merged
```text

#### Pull Request Template

```markdown

## Pull Request Description

### Summary

Brief description of the changes.

### Changes Made

- [ ] Added new feature
- [ ] Fixed bug
- [ ] Updated documentation
- [ ] Improved performance
- [ ] Other changes

### Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Documentation updated

### Breaking Changes

- [ ] No breaking changes
- [ ] Breaking changes to API
- [ ] Breaking changes to behavior

### Related Issues

- Fixes: #123
- Related: #456

### Reviewer Notes

- [ ] Ready for review
- [ ] Needs additional testing
- [ ] Requires documentation updates
```text

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue 1: CrossOver Version Mismatch

```bash

# Problem: "CrossOver.app is version X, expected 26.3"

# Solution: Ensure CrossOver 26.3 is installed

# Check version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Install correct version if needed

brew install --cask crossover
```bash

#### Issue 2: Missing Dependencies

```bash

# Problem: "bison: command not found"

# Solution: Install required dependencies

brew install bison

# Ensure it's first in PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
```bash

#### Issue 3: Build Failures

```bash

# Problem: "configure: error: bison 2.3 is too old"

# Solution: Install newer bison

brew install bison

# Verify version

bison --version
```bash

### Debugging Scripts

#### Debug Logging Setup

```bash

# Enable debug logging for Wine

export DEBUG=1
export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"

# Run with debug output

./scripts/launch-endfield.sh

# Check debug logs

tail -f "$HOME/endfield-debug/*/cxlog.txt"
```bash

#### Failure Capture Script

```bash

# Capture detailed failure information

./scripts/01-capture-failure.sh

# Usage with specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh
```bash

### Troubleshooting Commands

#### Check System Status

```bash

# Check Wine processes

ps aux | grep wine

# Check CrossOver status

ls -la /Applications/CrossOver*.app

# Check bottle status

ls -la ~/Library/Application\ Support/CrossOver/Bottles/
```bash

#### Verify Installation

```bash

# Check if game files exist

find ~/Library/Application\ Support/CrossOver/Bottles/ -name "Endfield.exe" -type f

# Check for logs

find ~/Library/Application\ Support/CrossOver/Bottles/ -name "*.log" -type f
```text

---

## Build and Release Processes

### Building the Project

#### Local Build

```bash

# Full build (all steps)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build

# Quick build (if already built)

./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```bash

#### Building for Release

```bash

# Create release build

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh --release
./scripts/create-bottle.sh --release

# Create distribution package

./scripts/package.sh --output Endfield_FineWine_v1.2.3.dmg
```bash

### Release Process

#### Pre-Release Checklist

```bash

# Verify all tests pass

./scripts/test-endfield.sh

# Check for any warnings

grep -r "WARNING\|ERROR" build/*.log

# Verify documentation

find docs/ -name "*.md" -exec grep -l "TODO\|FIXME\|XXX" {} \;

# Check for large files

find . -name "*.dylib" -o -name "*.so" -o -name "*.exe" | xargs ls -lh | sort -hr
```bash

#### Release Creation

```bash

# Create release tag

git tag v1.2.3
git push origin v1.2.3

# Create GitHub release

gh release create v1.2.3 \
  --title "Version 1.2.3" \
  --notes-file CHANGELOG.md \
  --draft

# Upload assets

gh release upload v1.2.3 \
  build/CrossOver_Endfield_Patch.app \
  build/wine-build64.tar.gz \
  docs/Endfield_FineWine_Documentation.pdf
```text

---

## Code Review Procedures

### Code Review Checklist

#### Pull Request Review

```markdown

## Code Review Checklist

### 1. Code Quality

- [ ] Code follows project coding standards
- [ ] Appropriate use of type hints
- [ ] Clear and descriptive variable names
- [ ] Proper error handling
- [ ] No syntax errors or linting issues

### 2. Testing

- [ ] Unit tests added for new functionality
- [ ] Integration tests pass
- [ ] Edge cases covered
- [ ] Performance considerations addressed

### 3. Documentation

- [ ] Code comments added where necessary
- [ ] Documentation updated
- [ ] Examples provided where helpful

### 4. Security

- [ ] No hardcoded credentials
- [ ] Proper input validation
- [ ] Error messages don't leak sensitive information

### 5. Performance

- [ ] No unnecessary computations
- [ ] Efficient memory usage
- [ ] Appropriate use of caching

### 6. Compatibility

- [ ] Works with all supported platforms
- [ ] Backward compatibility maintained
- [ ] No breaking changes
```bash

#### Review Process

```bash

# Request review

gh pr create --title "Feature: Description" --body "Description..."

# Add reviewers

gh pr edit --add-reviewer reviewer-username

# Check review status

gh pr status

# Merge after approval (if configured)

gh pr merge --auto --squash
```yaml

---

## Development Tools

### Essential Tools

#### IDE/Editor Configuration

```json
// .vscode/settings.json
{
    "python.pythonPath": "/usr/local/bin/python3",
    "editor.formatOnSave": true,
    "editor.tabSize": 4,
    "editor.insertSpaces": true,
    "files.exclude": {

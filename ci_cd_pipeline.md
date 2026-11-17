# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project addresses the previous "Installs, Will Not Run" status by implementing anti-cheat compatibility patches and graphics translation layers.

## Development Environment Setup

### Prerequisites

```bash

# Required software

brew install git cmake meson pkg-config bison flex wget

# Xcode Command Line Tools

xcode-select --install

# Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license
```bash

### Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Build Dependencies

```bash

# Install Homebrew dependencies

brew bundle install # if Brewfile exists
brew install mingw-w64

# Set up build environment

export CC=clang
export CXX=clang++
export BISON=$(brew --prefix bison)/bin/bison
export MACOSX_DEPLOYMENT_TARGET=11.0
```python

## Coding Standards and Guidelines

### Python Code Style

```python

# PEP 8 compliant

import os
import sys
from typing import Optional, List, Dict

def example_function(param: str) -> Optional[str]:
    """
    Example function following PEP 8 standards.
    
    Args:
        param: Input parameter description
        
    Returns:
        Processed result or None if error occurs
    """
    try:

# Code logic here

        return processed_value
    except Exception as e:

# Error handling

        print(f"Error: {e}")
        return None
```bash

### Shell Script Standards

```bash

# !/usr/bin/env bash

# Shell script with proper error handling and logging

set -euo pipefail  # Strict mode

# Function definitions

function log_message() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

# Main execution

main() {
    log_message "Starting process..."

# Implementation

}
```javascript

### Documentation Standards

- Use Markdown for all documentation
- Include docstrings for all public functions
- Follow existing project documentation structure
- Maintain consistent heading hierarchy (H1, H2, H3)

## Project Structure and Architecture

```text
Endfield_FineWine/
├── patches/                    # Wine patches
│   ├── x64/                   # x86_64 patches
│   │   ├── stage1-macos/      # Rosetta fixes
│   │   └── stage2-dwproton/   # ACE anti-cheat patches
│   └── README.md
├── scripts/                    # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   └── create-bottle.sh
├── docs/                       # Documentation
│   ├── installation.md
│   ├── technical.md
│   └── performance.md
├── patcher-app/                # GUI patcher application
│   ├── Sources/
│   └── Resources/
├── .github/                    # GitHub workflows
│   └── workflows/
└── LICENSE
```text

### Key Components

#### 1. Patched Wine Modules

- `ntdll.so`: Rosetta 2 signal handling fixes
- `kernel32.dll`: KiUser*Dispatcher int3 spoof
- `ntoskrnl.exe`: 17 kernel backports for ACE

#### 2. Build System

- Custom build scripts for Wine compilation
- Module swapping into CrossOver
- Code signing and verification

#### 3. Graphics Backend Support

- D3DMetal (Apple Game Porting Toolkit)
- DXMT (DirectX to Metal translation)
- DXVK (DirectX to Vulkan translation)
- MoltenVK (Vulkan to Metal translation)

## Testing Procedures

### Unit Tests

```bash

# Run unit tests for the project

./scripts/test-unit.sh

# Run integration tests

./scripts/test-integration.sh
```python

### Test Coverage

```python

# Example test file structure

import pytest
from unittest.mock import Mock, patch

class TestEndfieldFineWine:
    """Test class for Endfield_FineWine functionality."""
    
    def setup_method(self):
        """Setup before each test."""
        self.test_data = {
            'game_path': '/path/to/Endfield.exe',
            'bottle_name': 'Arknights Endfield'
        }
    
    def test_ace_patch_loading(self):
        """Test that ACE patches are properly loaded."""

# Implementation

        pass
    
    def test_graphics_backend_selection(self):
        """Test graphics backend selection."""

# Implementation

        pass
    
    def test_rosetta_fixes(self):
        """Test Rosetta 2 bug fixes."""

# Implementation

        pass
```bash

### Test Reporting

```bash

# Generate test reports

./scripts/generate-test-report.sh --output reports/test-results.html

# Run tests with coverage

./scripts/run-tests-with-coverage.sh
```python

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml

# .github/workflows/build.yml

name: Build and Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: macos-14  # Latest macOS with Apple Silicon
    strategy:
      matrix:
        python-version: [3.9, 3.10, 3.11]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install -r requirements-dev.txt
    
    - name: Run tests
      run: |
        pytest tests/
        ./scripts/test-integration.sh
    
    - name: Build documentation
      run: |
        mkdocs build --site-dir docs/site
    
    - name: Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: test-results-${{ matrix.python-version }}
        path: reports/
```python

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
    - uses: actions/checkout@v3
    
    - name: Build patched Wine
      run: |
        ./scripts/build-wine.sh all
    
    - name: Deploy to test environment
      run: |
        ./scripts/deploy-to-test.sh
    
    - name: Run integration tests
      run: |
        ./scripts/test-integration.sh --environment=test
```bash

## Contribution Guidelines

### Code Contribution Process

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make your changes**
4. **Commit with conventional commits**
   ```bash
   git add .
   git commit -m "feat: add new feature for X"
```bash
5. **Push to your branch**
   ```bash
   git push origin feature/your-feature-name
```bash
6. **Create a pull request**

### Commit Message Guidelines

```bash

# Conventional commit format

<type>[optional scope]: <description>

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Code style changes
- refactor: Code refactoring
- perf: Performance improvements
- test: Test additions or modifications
- chore: Maintenance tasks
- ci: CI/CD changes
```text

### Pull Request Template

```markdown

## Description

Brief description of the changes and their purpose.

## Changes Made

- List of files modified
- Description of changes

## Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Documentation updated

## Impact

- Description of how this affects the project
- Any breaking changes

## Checklist

- [ ] Code follows project standards
- [ ] Tests added or updated
- [ ] Documentation updated
- [ ] No linting errors
```bash

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
```bash

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Petch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: ACE "driver error 13"

**Solution:**
```bash

# Verify patched modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

#### Issue: Graphics backend not working

**Solution:**
```bash

# Check backend configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### Debugging Scripts

```bash

# Capture detailed debug logs

./scripts/01-capture-failure.sh --debugmsg "err+all,+seh,+loaddll"

# Check specific components

./scripts/check-ace-status.sh
./scripts/verify-graphics-backend.sh
```bash

## Build and Release Processes

### Building the Patched Wine

```bash

# Full build process

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Dependencies
./scripts/build-wine.sh fetch     # Source code
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Build Wine
```bash

### Building the GUI Patcher

```bash

# Build the FineWine Patcher app

./scripts/build-patcher.sh

# Run tests for the patcher

./scripts/test-patcher.sh
```bash

### Release Process

```bash

# Create a new release

./scripts/create-release.sh --version 1.2.3 --notes "Release notes here"

# Verify the release

./scripts/verify-release.sh --version 1.2.3
```text

## Code Review Procedures

### Pre-merge Checklist

```markdown

## Code Review Checklist

### Code Quality

- [ ] Code follows project standards
- [ ] No linting errors
- [ ] Type hints present where appropriate
- [ ] Docstrings updated
- [ ] No TODO comments in production code

### Testing

- [ ] All unit tests pass
- [ ] Integration tests pass
- [ ] Edge cases covered
- [ ] Performance tests pass

### Documentation

- [ ] Documentation updated
- [ ] Examples updated
- [ ] API documentation updated

### Security

- [ ] No sensitive information exposed
- [ ] Dependencies are up-to-date
- [ ] Security vulnerabilities addressed

### Compatibility

- [ ] Works with all supported macOS versions
- [ ] Compatible with all required CrossOver versions
- [ ] No breaking changes
```text

### Review Process

1. **Initial Review**: Automated checks for linting, type checking, and basic tests
2. **Code Review**: Human reviewer examines code quality, logic, and adherence to standards
3. **Testing Review**: Verify all tests pass and coverage is adequate
4. **Documentation Review**: Ensure documentation is complete and accurate
5. **Final Approval**: Merge after all reviews are complete

## Development Tools and Resources

### Essential Tools

```bash

# Development environment setup

brew install git cmake meson pkg-config bison flex wget

# Python environment

pip install -r requirements.txt
pip install -r requirements-dev.txt

# Wine development tools

brew install mingw-w64
```python

### Key Scripts and Their Purposes

| Script | Purpose |
|--------|---------|
| `scripts/build-wine.sh` | Builds the patched Wine |
| `scripts/swap-into-crossover.sh` | Deploys patched modules into CrossOver |
| `scripts/create-bottle.sh` | Creates the game bottle |
| `scripts/launch-endfield.sh` | Launches the game for testing |
| `scripts/01-capture-failure.sh` | Captures detailed failure logs |
| `scripts/test-unit.sh` | Runs unit tests |
| `scripts/test-integration.sh` | Runs integration tests |

### Documentation Tools

```bash

# Generate documentation

mkdocs build --site-dir docs/site

# Serve documentation locally

mkdocs serve
```bash

### Version Control

```bash

# Git configuration

git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Create feature branch

git checkout -b feature/your-feature-name

# Commit changes

git add .
git commit -m "feat: add new feature for X"

# Push to remote

git push origin feature/your-feature-name
```python

### Continuous Integration

```yaml

# GitHub Actions configuration

name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: macos-14
    strategy:
      matrix:
        python-version: [3.9, 3.10, 3.11]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up environment
      run: |
        ./scripts/setup-environment.sh
    
    - name: Run tests
      run: |
        ./scripts/test-unit.sh
        ./scripts/test-integration.sh
    
    - name: Build documentation
      run: |
        mkdocs build --site-dir docs/site
```text

This comprehensive documentation provides all the necessary information for developers to work on the Endfield_FineWine project, from setting up the development environment to contributing code and maintaining the project.

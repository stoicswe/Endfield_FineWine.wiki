# Endfield_FineWine Development Documentation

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
10. [Development Tools](#development-tools)

---

## Development Environment Setup

### System Requirements

- **Mac**: Apple Silicon (M-series); Intel not supported
- **macOS**: 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode CLT / Homebrew**: `xcode-select --install` · [brew.sh](https://brew.sh)

### Dependencies Installation

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config flex
```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify the build environment

./scripts/build-wine.sh deps
```python

---

## Coding Standards and Guidelines

### Python Code Standards

- Follow PEP 8 style guide
- Use type hints for function signatures
- Write docstrings for all public functions and classes
- Maximum line length: 100 characters

### Shell Script Standards

- Use `#!/usr/bin/env bash` shebang
- Enable strict mode: `set -euo pipefail`
- Quote all variables and command substitutions
- Use functions for reusable code blocks

### Code Organization

- Keep functions small and focused (max 50 lines)
- Use meaningful variable names
- Comment complex logic sections
- Follow existing project conventions

### Example Python Style

```python

# !/usr/bin/env python3

"""Module description with brief summary."""

import os
from typing import List, Optional

def example_function(param: str, items: List[str]) -> Optional[str]:
    """
    Brief description of what the function does.
    
    Args:
        param: Description of param.
        items: Description of items list.
        
    Returns:
        Description of return value or None.
    """
    if not items:
        return None
    
    result = f"{param}: {', '.join(items)}"
    return result
```python

### Example Shell Script Style

```bash

# !/usr/bin/env bash

set -euo pipefail

# Constants

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly LOG_FILE="${SCRIPT_DIR}/build.log"

# Functions

log_message() {
    local message="$1"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] ${message}" | tee -a "${LOG_FILE}"
}

# Main execution

main() {
    log_message "Starting build process"

# Implementation here

}

# Entry point

main "$@"
```bash

---

## Project Structure and Architecture

### High-Level Architecture

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/           # GitHub Actions helper scripts
│   └── workflows/         # CI/CD pipeline definitions
├── patches/               # Wine patches for CrossOver
│   ├── stage1-macos/      # Rosetta 2 bug fixes
│   └── stage2-dwproton/   # ACE anti-cheat patches
├── patcher-app/           # GUI patcher application
├── scripts/               # Build and deployment scripts
├── tests/                 # Test suite
├── docs/                  # Technical documentation
└── project-information/   # Research and planning documents
```javascript

### Core Components

#### 1. Wine Patches (`patches/`)

- **Stage 1 (macOS)**: Fixes for Rosetta 2 signal handling
  - `signal_x86_64.c`: Multi-byte NOP skip and privileged instruction fixes
- **Stage 2 (dw-proton)**: ACE anti-cheat compatibility
  - `ntoskrnl.exe` backports: 17 kernel function implementations
  - `kernel32.dll`: KiUser*Dispatcher int3 spoof
  - `ntdll.so`: NtDelayExecution QPC timing

#### 2. Build Scripts (`scripts/`)

- `build-wine.sh`: Compiles patched Wine from source
- `swap-into-crossover.sh`: Deploys patches into CrossOver
- `create-bottle.sh`: Creates game bottle with optimal settings
- `launch-endfield.sh`: Launches the game with proper configuration

#### 3. Patcher Application (`patcher-app/`)

- Swift-based GUI for applying patches
- Automated setup and configuration
- Cross-platform compatibility layer

---

## Testing Procedures

### Test Suite Structure

```bash

# Run all tests

pytest tests/

# Run specific test file

pytest tests/test-msync-waitall.py -v

# Run with coverage

pytest --cov=. tests/
```python

### Test Categories

#### Unit Tests

Located in `tests/` directory:
```python

# Example test structure

import unittest
from unittest.mock import patch, MagicMock

class TestBuildWine(unittest.TestCase):
    """Test cases for Wine build functionality."""
    
    def setUp(self):
        """Set up test fixtures."""
        self.test_dir = "/tmp/test_build"
        
    def test_build_dependencies(self):
        """Test that build dependencies are correctly identified."""

# Test implementation

        pass
        
    @patch('subprocess.run')
    def test_build_command_execution(self, mock_run):
        """Test that build commands are executed correctly."""
        mock_run.return_value = MagicMock(returncode=0)

# Test implementation

        pass

if __name__ == '__main__':
    unittest.main()
```bash

#### Integration Tests

Test the complete workflow:
```bash

# Integration test script

# !/usr/bin/env bash

set -euo pipefail

# Test build process

echo "Testing build process..."
./scripts/build-wine.sh all

# Test patch application

echo "Testing patch application..."
./scripts/swap-into-crossover.sh

# Verify installation

echo "Verifying installation..."
test -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine"

echo "All integration tests passed!"
```bash

#### Manual Testing Procedures

1. **Build Verification**
   ```bash

# Verify Wine builds successfully

   ./scripts/build-wine.sh build
   
# Check for required modules

   ls -la build/wine-build64/dlls/ntdll/ntdll.so
   ls -la build/wine-build64/dlls/kernel32/kernel32.dll
   ls -la build/wine-build64/dlls/ntoskrnl.exe/ntoskrnl.exe
```bash

2. **Patch Deployment Verification**
   ```bash

# Verify patched CrossOver

   ./scripts/swap-into-crossover.sh
   
# Check bundle integrity

   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

3. **Game Launch Testing**
   ```bash

# Test game launch

   ./scripts/create-bottle.sh
   ./scripts/launch-endfield.sh
   
# Verify ACE initialization

# Check for absence of error messages in logs

```python

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build Wine

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    strategy:
      matrix:
        config: [debug, release]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Install dependencies
      run: |
        brew install bison mingw-w64 meson pkg-config flex
        
    - name: Build Wine
      run: ./scripts/build-wine.sh all
      
    - name: Upload artifacts
      uses: actions/upload-artifact@v3
      with:
        name: wine-build-${{ matrix.config }}
        path: build/wine-build64/
```bash

#### Nightly Build Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup environment
      run: |
        brew install bison mingw-w64 meson pkg-config flex
        softwareupdate --install-rosetta --agree-to-license
        
    - name: Nightly build
      run: |
        ./scripts/build-wine.sh all
        ./scripts/swap-into-crossover.sh
        
    - name: Test build
      run: |

# Basic smoke tests

        test -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine"
        
    - name: Upload artifacts
      uses: actions/upload-artifact@v3
      with:
        name: nightly-build
        path: |
          build/
          /Applications/CrossOver_Endfield_Patch.app
```yaml

#### Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

```yaml
name: Update Wiki

on:
  push:
    branches: [ main ]
    paths:
      - 'docs/**'
      - 'project-information/**'

jobs:
  update-wiki:
    runs-on: macos-latest
    
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0
        
    - name: Generate wiki
      run: |
        python3 .github/scripts/generate-wiki.py
        
    - name: Deploy wiki
      run: |

# Wiki deployment logic

        echo "Wiki updated successfully"
```python

### Pipeline Configuration

#### Environment Variables

```bash

# Build configuration

BUILD_TYPE=release
NO_UI=1  # For CI environments

# CrossOver configuration

CROSSOVER_VERSION=26.3
GPTK_DIR="/Volumes/GPTK4/redist/lib/external"

# Test configuration

TEST_TIMEOUT=3600
DEBUG_LEVEL=light
```yaml

#### Artifact Management

- Build artifacts stored in `build/` directory
- Logs written to `build/*.log`
- Patched application at `/Applications/CrossOver_Endfield_Patch.app`

---

## Contribution Guidelines

### Getting Started

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Endfield_FineWine.git
   cd Endfield_FineWine
```bash
3. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
```javascript

### Making Changes

1. **Code Changes**
  - Follow the coding standards outlined above
  - Write tests for new functionality
  - Update documentation as needed

2. **Patch Changes**
  - All patches must be in `patches/` directory
  - Include clear commit messages explaining the fix
  - Reference related issues in commit messages

### Pull Request Process

1. Ensure all tests pass:
   ```bash
   pytest tests/
```bash
2. Update documentation if needed
3. Submit pull request with clear description
4. Address review feedback promptly

### Commit Message Format

```text
type(scope): brief description

Detailed explanation of changes.
Reference to related issues.

Fixes #123
```css

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code formatting, whitespace
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### 1. Build Failures

```bash

# Enable verbose output

NO_UI=1 ./scripts/build-wine.sh all

# Check specific build step

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build

# Review build logs

cat build/build.log
```bash

#### 2. Patch Application Failures

```bash

# Verify patch compatibility

git apply --check patches/stage1-macos/*.patch

# Apply patches manually to debug

git apply patches/stage1-macos/0001-0F-1F-NOP-skip.patch
```bash

#### 3. CrossOver Bundle Issues

```bash

# Verify bundle integrity

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Remove quarantine attributes

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# Re-sign bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Debugging Tools

#### Wine Debug Logging

```bash

# Enable specific debug channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh

# Capture full debug output

DEBUG=1 ./scripts/launch-endfield.sh > debug.log 2>&1

# Filter specific errors

WINEDEBUG=err+all ./scripts/launch-endfield.sh | grep -i error
```bash

#### System-Level Debugging

```bash

# Monitor system resources

top -pid $(pgrep -f Endfield)
vm_stat
ioreg -r -d 1 -w 0 -c IOAccelerator

# Check for crashes

log show --predicate 'eventMessage contains "Endfield"' --last 1h
```text

### Troubleshooting Checklist

1. **Verify Environment**
  - [ ] macOS version compatible
  - [ ] Rosetta 2 installed
  - [ ] CrossOver 26.3 licensed
  - [ ] Dependencies installed

2. **Check Build Artifacts**
  - [ ] Wine compiled successfully
  - [ ] Patches applied cleanly
  - [ ] Modules present in build directory

3. **Validate Deployment**
  - [ ] CrossOver bundle signed
  - [ ] No quarantine attributes
  - [ ] Bundle integrity verified

4. **Test Game Launch**
  - [ ] Bottle created with correct settings
  - [ ] Game installed properly
  - [ ] Launch script executes without errors

---

## Build and Release Processes

### Build Process

#### Development Build

```bash

# Full development build

./scripts/build-wine.sh all

# Incremental build (after changes)

./scripts/build-wine.sh build

# Clean build

rm -rf build/
./scripts/build-wine.sh all
```bash

#### Release Build

```bash

# Create release artifacts

./scripts/package.sh

# Verify package integrity

codesign --verify --deep --strict FineWine\ Patcher.app
```bash

### Release Process

1. **Version Bumping**
   ```bash

# Update version in relevant files

# Create git tag

   git tag -a v1.2.3 -m "Release version 1.2.3"
   git push origin v1.2.3
```bash

2. **Build Release Artifacts**
   ```bash

# Build release version

   NO_UI=1 ./scripts/build-wine.sh all
   
# Package for distribution

   ./scripts/package.sh
```text

3. **Create GitHub Release**
  - Upload release artifacts
  - Write release notes
  - Publish release

### Release Checklist

- [ ] All tests pass
- [ ] Documentation updated
- [ ] Version number bumped
- [ ] Changelog updated
- [ ] Release notes written
- [ ] Artifacts packaged and verified
- [ ] GitHub release published

---

## Code Review Procedures

### Review Checklist

#### Code Quality

- [ ] Code follows established standards
- [ ] Proper error handling implemented
- [ ] Variable names are descriptive
- [ ] Functions are appropriately sized
- [ ] Comments explain complex logic

#### Security

- [ ] No hardcoded credentials
- [ ] Input validation present where needed
- [ ] File operations use secure methods
- [ ] No unnecessary privileges

#### Performance

- [ ] Efficient algorithms used
- [ ] No unnecessary loops or operations
- [ ] Memory usage optimized
- [ ] Caching implemented where appropriate

#### Testing

- [ ] New code covered by tests
- [ ] Tests pass locally
- [ ] Edge cases considered
- [ ] Test names are descriptive

### Review Process

1. **Submit Pull Request**
  - Include detailed description of changes
  - Reference related issues
  - Add screenshots if UI changes

2. **Automated Checks**
  - CI pipeline runs automatically
  - All checks must pass
  - Code coverage maintained

3. **Manual Review**
  - Assigned reviewer examines code
  - Feedback provided within 24 hours
  - Changes requested if needed

4. **Approval and Merge**
  - All reviewers approve
  - CI checks pass
  - Changes merged to target branch

### Review Tools

#### GitHub Pull Request Template

```markdown

## Description

Brief description of changes

## Related Issues

Fixes #123

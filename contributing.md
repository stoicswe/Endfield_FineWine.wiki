# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat support and graphics optimization.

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

- **macOS**: 15 (Sequoia) or newer (tested on 27.0)
- **Hardware**: Apple Silicon (M-series) - Intel not supported
- **Storage**: ~5 GB for build tree
- **Time**: ~10-60 minutes for build (varies by CPU cores)

#### Required Software

```bash

# Install Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies

brew install git wget cmake make pkg-config bison
```python

### Python Environment Setup

The project uses Python for its build and documentation scripts:

```bash

# Create and activate virtual environment

python3 -m venv endfield_env
source endfield_env/bin/activate

# Install Python dependencies

pip install --upgrade pip
pip install -r requirements.txt
```python

### CrossOver Installation

1. Download and install licensed CrossOver from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Verify installation:
```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/MacOS/crossover --version

# Should output version 26.3 or later

```bash

### Development Directory Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules if any

git submodule update --init --recursive

# Set up development environment

./scripts/setup-dev.sh
```python

---

## Coding Standards and Guidelines

### Python Standards

#### Code Style

- **Line length**: Maximum 100 characters
- **Indentation**: 4 spaces (no tabs)
- **Naming conventions**:
  - Functions: `snake_case`
  - Classes: `PascalCase`
  - Variables: `snake_case`
  - Constants: `UPPER_SNAKE_CASE`

#### Documentation

- Use docstrings for all public functions/classes
- Follow Google style docstrings
- Include type hints
- Document parameters, return values, and exceptions

#### Example

```python
def build_wine(
    build_type: str = "all",
    parallel_jobs: int = None,
    use_cache: bool = True
) -> bool:
    """
    Build the patched Wine from source.
    
    Args:
        build_type: Type of build ('all', 'deps', 'fetch', 'apply', 'configure', 'build')
        parallel_jobs: Number of parallel jobs for make (default: CPU count)
        use_cache: Whether to use cached dependencies
        
    Returns:
        bool: True if build succeeded, False otherwise
        
    Raises:
        RuntimeError: If build fails
        FileNotFoundError: If required tools are missing
    """
```python

### Shell Script Standards

#### Bash Script Guidelines

- Use `#!/usr/bin/env bash` shebang
- Set `set -euo pipefail` at the beginning (with exceptions)
- Use functions for reusable code
- Include error handling and logging
- Use descriptive variable names

#### Example

```bash

# !/usr/bin/env bash

set -euo pipefail

# Logging function

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*" >&2
}

# Error handling

error_exit() {
    log "ERROR: $*"
    exit 1
}

# Main script

main() {
    log "Starting build process..."

# Script logic here

}

main "$@"
```bash

### Code Organization

#### Directory Structure

```python
Endfield_FineWine/
├── .github/
│   └── scripts/              # GitHub Actions and scripts
├── scripts/                  # Build and deployment scripts
├── patches/                  # Wine patches
├── docs/                     # Documentation
├── src/                      # Source code (if any)
├── tests/                    # Test files (currently empty)
├── requirements.txt         # Python dependencies
├── LICENSE                  # Project license
└── README.md                # Project documentation
```python

---

## Project Structure and Architecture

### Core Components

#### 1. Build System (`scripts/`)

The build system handles:
- Dependency installation
- Wine source fetching
- Patch application
- Configuration and compilation
- Module swapping into CrossOver

#### 2. Patching System (`patches/`)

Contains patches for:
- **Stage 1**: macOS-specific fixes (Rosetta 2 bugs)
- **Stage 2**: dw-proton anti-cheat patches
- **Stage 3**: Graphics and compatibility patches

#### 3. Deployment Scripts

Automated deployment to CrossOver:
- Module swapping
- Code signing
- Quarantine handling
- Bottle creation

#### 4. Launch Scripts

Game launch utilities:
- Debug logging
- Graphics backend selection
- Process management

### Architecture Overview

```sql
Apple Silicon macOS
├── Rosetta 2 (x86_64 translation)
├── CrossOver Wine (patched)
│   ├── ntdll.so (Rosetta fixes + QPC timing)
│   ├── kernel32.dll (KiUser*Dispatcher spoof)
│   └── ntoskrnl.exe (17 kernel backports)
├── D3DMetal / DXMT / DXVK (graphics backend)
├── Apple Game Porting Toolkit (optional)
└── Arknights: Endfield (Unity IL2CPP game)
```javascript

### Key Technical Components

#### Anti-Cheat Support

- **VMProtect/TenProtect armor**: Handles protector layer
- **ACE anti-cheat**: dw-proton patches for kernel functions
- **Rosetta 2 fixes**: Multi-byte NOP handling, privileged instruction classification

#### Graphics Pipeline

- **DirectX 11 path**: `-force-d3d11` flag for DXMT
- **Backend selection**: D3DMetal, DXMT, DXVK via `CX_GRAPHICS_BACKEND`
- **Optional GPTK4**: Apple's Game Porting Toolkit 4 for enhanced performance

#### Module Swapping

- **Surgical replacement**: Only 3 core Wine modules swapped
- **RPATH injection**: Ensures proper library loading
- **Code signing**: Maintains bundle integrity

---

## Testing Procedures

### Current Status

**Has Tests: False** - The project currently does not include automated tests.

### Manual Testing Approach

#### Basic Functionality Tests

```bash

# Test patched CrossOver app

open /Applications/CrossOver_Endfield_Patch.app

# Verify game launches

# Expected: Login screen appears

# Test graphics backends

# 1. D3DMetal (default)

# 2. DXMT with -force-d3d11

# 3. DXVK (experimental)

# Test anti-cheat functionality

# Expected: ACE loads without "driver error 13"

```javascript

#### Performance Testing

```bash

# Monitor system resources during gameplay

top -l 1 -o cpu -n 10 -stats command,mem

# Check memory usage

vm_stat

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization %"
```bash

#### Debug Logging

```bash

# Enable debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Wine-specific debug

WINEDEBUG=+loaddll,+seh ./scripts/launch-endfield.sh
```bash

### Test Capture Scripts

The project includes failure capture scripts:
```bash

# Capture game failures

./scripts/01-capture-failure.sh

# This captures logs for bug reporting

```python

---

## CI/CD Pipeline

### GitHub Actions Configuration

#### Workflow Files

The project uses GitHub Actions for CI/CD:

**Build Workflow (`.github/workflows/build.yml`)**
```yaml
name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    strategy:
      matrix:
        arch: [x86_64]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up environment
      run: |
        softwareupdate --install-rosetta --agree-to-license
        ./scripts/setup-dev.sh
    
    - name: Build Wine
      run: |
        ./scripts/build-wine.sh all
    
    - name: Test build
      run: |
        ./scripts/test-build.sh
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v3
      with:
        name: wine-build-${{ matrix.arch }}
        path: build/
```bash

**Nightly Workflow (`.github/workflows/nightly.yml`)**
```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC

jobs:
  nightly-build:
    runs-on: macos-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Build with latest dependencies
      run: |
        ./scripts/build-wine.sh all --nightly
    
    - name: Deploy to test bottle
      run: |
        ./scripts/deploy-test.sh
```python

#### Pipeline Stages

1. **Dependency Installation**: Homebrew, Xcode CLT, Rosetta
2. **Source Fetching**: Download CrossOver Wine source
3. **Patch Application**: Apply all 24 patches
4. **Configuration**: Set up build environment
5. **Compilation**: Build Wine with optimizations
6. **Testing**: Basic functionality verification
7. **Deployment**: Swap modules into CrossOver
8. **Validation**: Verify game launches

### Deployment Workflow

#### Automated Deployment

```bash

# Full deployment pipeline

./scripts/build-wine.sh all          # 1. Build patched Wine
./scripts/swap-into-crossover.sh     # 2. Deploy into CrossOver
./scripts/create-bottle.sh           # 3. Create game bottle
./scripts/launch-endfield.sh         # 4. Test launch
```bash

#### Manual Deployment

```bash

# Step-by-step deployment

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Build Wine

./scripts/swap-into-crossover.sh   # Deploy modules

./scripts/create-bottle.sh         # Create bottle
```text

---

## Contribution Guidelines

### Getting Started

#### Fork and Clone

```bash

# Fork the repository

# Then clone with your fork

git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Setting Up Your Branch

```bash

# Create feature branch

git checkout -b feature/your-feature-name

# Add your changes

git add .

# Commit with conventional commit message

git commit -m "feat: add new feature for Endfield compatibility"

# Push to your fork

git push origin feature/your-feature-name
```javascript

### Code Contribution Process

#### 1. Feature Development

- Create a new branch from `main`
- Implement your changes
- Follow existing code patterns and conventions
- Add documentation for new functionality

#### 2. Testing

- Test your changes manually
- Ensure existing functionality still works
- Update documentation if needed

#### 3. Pull Request

- Create a pull request against `stoicswe/Endfield_FineWine:main`
- Provide detailed description of changes
- Include screenshots or logs if helpful
- Request review from project maintainers

### Commit Message Conventions

```bash

# Feature

git commit -m "feat: add new graphics backend option"

# Bug Fix

git commit -m "fix: resolve ACE driver error 13 on macOS"

# Documentation

git commit -m "docs: update installation instructions for new macOS version"

# Refactoring

git commit -m "refactor: improve build script modularity"

# Chore (non-functional changes)

git commit -m "chore: update dependencies and lock files"
```javascript

### Branching Strategy

- **Main**: Production-ready code
- **Development**: Current work-in-progress
- **Feature branches**: Specific features or bug fixes
- **Hotfix branches**: Urgent bug fixes

### Code Review Process

#### Pull Request Checklist

- [ ] Code follows project coding standards
- [ ] Documentation updated
- [ ] Tests pass (if applicable)
- [ ] No linting errors
- [ ] Compatible with all supported macOS versions
- [ ] License headers present

#### Review Comments

- **Technical**: Code correctness, architecture decisions
- **Style**: Formatting, naming conventions, documentation
- **Performance**: Efficiency, resource usage
- **Compatibility**: Cross-platform support, macOS-specific considerations

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

**Problem**: The swap needs a matching Wine ABI.
**Solution**: Install CrossOver 26.3 specifically.

```bash

# Verify CrossOver version

/Applications/CrossOver.app/Contents/MacOS/crossover --version

# If wrong version, reinstall CrossOver 26.3

```bash

#### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem**: The patched bundle's signature seal is missing or broken.
**Solution**: Re-run the swap script or re-seal manually.

```bash

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 3: ACE "driver error 13"

**Problem**: The patched ntdll.so/ntoskrnl.exe aren't loading.
**Solution**: Verify swap paths and launch the patched app.

```bash

# Check if patched app is being used

open /Applications/CrossOver_Endfield_Patch.app

# NOT the stock CrossOver app

```bash

#### Issue 4: Launcher opens inconsistently, then crashes

**Problem**: Rosetta/ACE timing path interacting with MSync.
**Solution**: Force-quit leftover Wine processes and re-apply bottle with MSync disabled.

```bash

# Disable MSync for the bottle

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Debug Logging Setup

#### Enable Comprehensive Logging

```bash

# Set up debug logging

export DEBUG=1
export WINEDEBUG=+loaddll,+seh,+ntoskrnl

# Launch with logging

./scripts/launch-endfield.sh

# Check logs

ls -la ~/endfield-debug/
cat ~/endfield-debug/*/cxlog.txt | head -100
```bash

#### Wine-Specific Debug Channels

```bash

# Process loading

WINEDEBUG=+loaddll

# Exception handling

WINEDEBUG=+seh

# Kernel32 module

WINEDEBUG=+kernel32

# ntdll module

WINEDEBUG=+ntdll
```bash

### Troubleshooting Scripts

#### Failure Capture

```bash

# Capture detailed failure information

./scripts/01-capture-failure.sh

# This captures:

# - System information

# - Wine logs

# - Game output

# - Stack traces

```bash

#### Environment Diagnosis

```bash

# Check system information

./scripts/diagnose-system.sh

# Check CrossOver setup

./scripts/diagnose-crossover.sh

# Check bottle configuration

./scripts/diagnose-bottle.sh
```bash

### Log Analysis

#### Common Log Patterns

```bash

# Look for error patterns

grep -i "error\|failed\|crash\|exception" ~/endfield-debug/*/cxlog.txt

# Check for module loading issues

grep -i "loaddll" ~/endfield-debug/*/cxlog.txt

# Check for ACE-related issues

grep -i "ace\|anticheat\|driver error" ~/endfield-debug/*/cxlog.txt
```text

---

## Build and Release Processes

### Building the Patched Wine

#### Automated Build

```bash

# Full build (all dependencies, source, patches, compilation)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Build Wine
```bash

#### Build Options

```bash

# Build with specific options

./scripts/build-wine.sh build \
  --parallel-jobs 8 \
  --use-cache \
  --verbose

# Clean build (remove cache)

./scripts/build-wine.sh clean
```python

### Deployment Process

#### Automated Deployment

```bash

# Full deployment pipeline

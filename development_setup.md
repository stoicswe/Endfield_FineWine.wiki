# Endfield_FineWine Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Build and Release Processes](#build-and-release-processes)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides patches for the game's anti-cheat system (ACE), VMProtect/TenProtect protector, and graphics translation pipeline.

**Key Features:**
- Custom Wine patches for ACE anti-cheat compatibility
- Rosetta 2 CPU bug fixes
- Graphics backend optimization (D3DMetal, DXMT)
- Automated build and deployment scripts

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **RAM** | 16 GB minimum (24 GB recommended) |
| **Storage** | ~5 GB for build tree |

### Software Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config flex
```javascript

### CrossOver Setup

1. Purchase and install **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Ensure the installation is licensed and functional
3. Verify Wine version:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: wine-11.0

```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify build environment

./scripts/build-wine.sh deps
```text

---

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── patches/                    # Wine patches (LGPL)
│   ├── stage1-macos/          # Rosetta 2 bug fixes
│   ├── stage2-dwproton/       # ACE anti-cheat patches
│   └── moltenvk/              # Vulkan-to-Metal patches
├── scripts/                   # Build and deployment scripts
│   ├── build-wine.sh          # Main build script
│   ├── swap-into-crossover.sh # Deploy patches to CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   └── launch-endfield.sh     # Launch game with optimizations
├── patcher-app/               # GUI patcher application
├── tests/                     # Test suite
├── docs/                      # Documentation
└── .github/                   # GitHub workflows and scripts
```html

### Architecture Overview

```mermaid
graph TD
    A[Endfield.exe] --> B[VMProtect/TenProtect]
    B --> C[Rosetta 2 Fixes]
    C --> D[ACE Anti-Cheat]
    D --> E[ntoskrnl.exe Backports]
    A --> F[Unity Engine]
    F --> G[Graphics Backend]
    G --> H[D3DMetal/DXMT/MoltenVK]
    H --> I[Apple Silicon GPU]
```html

### Core Components

1. **Stage 1 Patches** (`patches/stage1-macos/`)
  - Rosetta 2 NOP handling fix
  - Privileged instruction classification fix
  - QPC timing adjustments

2. **Stage 2 Patches** (`patches/stage2-dwproton/`)
  - `ntoskrnl.exe` kernel function backports
  - `KiUser*Dispatcher` int3 spoofing
  - `NtDelayExecution` QPC implementation

3. **Graphics Patches** (`patches/moltenvk/`)
  - Vulkan pipeline cache fixes
  - MoltenVK compatibility updates

---

## Coding Standards and Guidelines

### Python Scripts

```python

# Example: Proper error handling and logging

import logging
import sys
from pathlib import Path

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

def main():
    try:

# Implementation here

        pass
    except FileNotFoundError as e:
        logger.error(f"Required file not found: {e}")
        sys.exit(1)
    except Exception as e:
        logger.exception(f"Unexpected error: {e}")
        sys.exit(1)

if __name__ == "__main__":
    main()
```python

### Shell Scripts

```bash

# !/bin/bash

set -euo pipefail

# Use descriptive variable names

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly LOG_FILE="${SCRIPT_DIR}/build.log"

# Function with proper error handling

build_wine() {
    local build_type="${1:-debug}"
    
    if ! command -v clang &> /dev/null; then
        echo "ERROR: clang not found" >&2
        return 1
    fi
    
# Build process here

    make -j"$(sysctl -n hw.ncpu)" 2>&1 | tee -a "${LOG_FILE}"
}

# Main execution

main() {
    build_wine "${BUILD_TYPE:-release}"
}

main "$@"
```bash

### General Guidelines

1. **Error Handling**: Always check return codes and handle errors gracefully
2. **Logging**: Use appropriate log levels (DEBUG, INFO, WARNING, ERROR)
3. **Documentation**: Comment complex logic and document public APIs
4. **Security**: Never hardcode credentials or sensitive information
5. **Performance**: Use efficient algorithms and avoid unnecessary operations

---

## Testing Procedures

### Unit Tests

Run the test suite:

```bash

# Run all tests

python -m pytest tests/ -v

# Run specific test

python -m pytest tests/test-msync-waitall.py -v

# Run with coverage

python -m pytest tests/ --cov=. --cov-report=html
```python

### Integration Tests

```bash

# Test Wine build process

./scripts/build-wine.sh all --dry-run

# Test patch application

./scripts/build-wine.sh apply --verify

# Test CrossOver swap

./scripts/swap-into-crossover.sh --dry-run
```bash

### Manual Testing

1. **Build Verification**:
   ```bash
   ./scripts/build-wine.sh all
   ./scripts/swap-into-crossover.sh
```bash

2. **Game Launch Test**:
   ```bash
   ./scripts/create-bottle.sh
   ./scripts/launch-endfield.sh
```bash

3. **Performance Testing**:
   ```bash

# Monitor system resources during gameplay

   top -pid $(pgrep -f Endfield)
   iostat -c 1
```bash

### Test Matrix

| Test Type | Environment | Frequency |
|-----------|---------------|-----------|
| Unit Tests | Development | Every commit |
| Integration | CI/CD | Every PR |
| Build Verification | Local | Before release |
| Game Launch | Local | Before release |
| Performance | Local | Release cycle |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses three main workflows:

1. **Build Workflow** (`.github/workflows/build.yml`)
  - Triggers: Push to main, Pull requests
  - Jobs: Build Wine, Apply patches, Verify build

2. **Nightly Build** (`.github/workflows/nightly.yml`)
  - Triggers: Daily at midnight UTC
  - Jobs: Full build with latest changes

3. **Wiki Update** (`.github/workflows/update-wiki.yml`)
  - Triggers: Push to main
  - Jobs: Generate documentation from source

### Workflow Configuration

```yaml

# .github/workflows/build.yml

name: Build
on: [push, pull_request]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: wine-build
          path: build/wine-build64/
```text

### Artifact Management

- **Build artifacts**: Stored as GitHub releases
- **Documentation**: Auto-generated from source comments
- **Test results**: Published as workflow artifacts

---

## Build and Release Processes

### Build Process

```bash

# Full build process

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile
```bash

### Release Process

1. **Version Bump**:
   ```bash

# Update version in scripts

   sed -i '' 's/VERSION=.*/VERSION=1.2.4/' scripts/build-wine.sh
```bash

2. **Build Release**:
   ```bash
   ./scripts/build-wine.sh all
   ./scripts/swap-into-crossover.sh
```bash

3. **Create Release**:
   ```bash

# Create patcher app

   ./patcher-app/build-app.sh
   
# Package release

   tar -czf Endfield_FineWine-1.2.4.tar.gz \
       CrossOver_Endfield_Patch.app \
       scripts/ \
       patches/
```bash

4. **Publish**:
   ```bash

# Create GitHub release

   gh release create v1.2.4 \
       --title "Endfield FineWine v1.2.4" \
       --notes "Release notes here" \
       Endfield_FineWine-1.2.4.tar.gz
```bash

### Build Configuration

Environment variables for customization:

```bash

# Build options

export NO_UI=1              # Disable UI elements
export BUILD_TYPE=release   # Build type
export JOBS=$(sysctl -n hw.ncpu)  # Parallel jobs

# GPTK integration

export GPTK_DIR="/path/to/gptk"

# Debug builds

export DEBUG=1
```text

---

## Debugging and Troubleshooting

### Common Issues

#### 1. CrossOver Damaged Error

```bash

# Solution: Re-seal the application

codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app
```bash

#### 2. ACE Driver Error 13

```bash

# Verify patched modules are loaded

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Check logs

tail -f ~/Library/Logs/CrossOver/*.log
```bash

#### 3. White Screen After Game Update

```bash

# Force DirectX 11 mode

./scripts/launch-endfield.sh --d3d11

# Or set in game settings

# Graphics → Renderer → DirectX 11

```bash

### Debugging Tools

#### Log Collection Script

```bash

# !/bin/bash

# scripts/01-capture-failure.sh

DEBUG_DIR="${HOME}/endfield-debug/$(date +%Y%m%d-%H%M%S)"
mkdir -p "${DEBUG_DIR}"

CX_LOG="${DEBUG_DIR}/cxlog.txt" \
DEBUG=1 \
./scripts/launch-endfield.sh 2>&1 | tee "${DEBUG_DIR}/stderr.log"

echo "Debug logs saved to: ${DEBUG_DIR}"
```bash

#### Wine Debug Channels

```bash

# Enable specific debug channels

export WINEDEBUG="+ntoskrnl,+module,+loaddll,+seh,+process"

# Run with debug output

./scripts/launch-endfield.sh
```bash

#### System Profiling

```bash

# Monitor system resources

top -pid $(pgrep -f Endfield)
iostat -c 1
vm_stat 1

# Check thermal throttling

sudo powermetrics --samplers smc | grep -i "thermal"
```bash

### Troubleshooting Checklist

1. **Verify CrossOver version**: Must be 26.3
2. **Check patcher app signature**: Should verify successfully
3. **Confirm bottle configuration**: DXMT/D3DMetal backend set correctly
4. **Validate game installation**: Launcher and game files present
5. **Review system logs**: Check for errors in Console.app

---

## Contribution Guidelines

### Getting Started

1. Fork the repository on GitHub
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Endfield_FineWine.git
   cd Endfield_FineWine
```javascript
3. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
```javascript

### Making Changes

1. **Follow the coding standards** documented above
2. **Write tests** for new functionality
3. **Update documentation** if needed
4. **Commit with clear messages**:
```javascript
   feat: Add support for new graphics backend
   
  - Implement DXMT v0.81 compatibility
  - Update launch script to handle new flags
  - Add tests for backend switching
```python

### Pull Request Process

1. Ensure all tests pass:
   ```bash
   python -m pytest tests/
```python

2. Update the CHANGELOG.md if applicable

3. Submit PR with description of changes

4. Address review feedback

### Code Review Checklist

- [ ] Code follows established patterns
- [ ] Tests included and passing
- [ ] Documentation updated
- [ ] No hardcoded credentials or secrets
- [ ] Performance considerations addressed
- [ ] Security implications reviewed

---

## Code Review Procedures

### Review Process

1. **Automated Checks**: CI runs tests and linting
2. **Peer Review**: At least one reviewer from core team
3. **Security Review**: For changes affecting security-sensitive areas
4. **Merge**: After approval and CI success

### Review Criteria

#### Correctness

- Logic is sound and handles edge cases
- No regressions introduced
- Tests cover new functionality

#### Performance

- No unnecessary resource usage
- Efficient algorithms used
- Memory management appropriate

#### Security

- No injection vulnerabilities
- Proper input validation
- Secure handling of sensitive data

#### Maintainability

- Clear, readable code
- Appropriate comments and documentation
- Consistent with project style

### Review Tools

```bash

# Pre-commit hooks

pre-commit run --all-files

# Code quality checks

flake8 scripts/
pylint scripts/

# Security scanning

bandit -r scripts/
```text

---

## Development Tools

### Essential Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Xcode** | Development environment | `xcode-select --install` |
| **Homebrew** | Package management | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Git** | Version control | Included with Xcode |
| **Python 3** | Scripting and testing | `brew install python3` |

### Build Tools

```bash

# Required build tools

brew install bison mingw-w64 meson pkg-config flex

# Optional tools

brew install cmake ninja
```bash

### Development Environment

```bash

# Set up development environment

export PATH="/usr/local/bin:$PATH"
export CC=clang
export CXX=clang++

# Verify setup

clang --version
python3 --version
```python

### IDE Recommendations

1. **Visual Studio Code** - Lightweight, extensible
2. **Xcode** - Native macOS development
3. **PyCharm** - Python development

### Useful Commands

```bash

# Build with verbose output

./scripts/build-wine.sh all VERBOSE=1

# Clean build artifacts

rm -rf build/

# Run specific test

python -m pytest tests/test-msync-waitall.py::test_basic_functionality -v

# Generate documentation

make docs
```python

---

## Additional Resources

- **Project Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **GitHub Repository**: [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases Page**: [Latest releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Documentation**: [Full docs](docs/)
- **Community**: Discord server (link in README)

---

*This documentation is maintained as part of the project. Please contribute improvements through pull requests.*

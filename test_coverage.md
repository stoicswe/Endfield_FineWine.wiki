# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project solves three major compatibility challenges:
1. **VMProtect/TenProtect protector layer** (tpshell)
2. **ACE (Anti-Cheat Expert) anti-cheat**
3. **Graphics translation pipeline** (D3DMetal/DXMT/MoltenVK)

The project follows the same compatibility research philosophy as Valve's Proton on Linux, focusing on cosmetic rendering adjustments rather than game logic modifications.

## Development Environment Setup

### Prerequisites

#### macOS Requirements

- **Apple Silicon (M-series)** - Intel not supported
- **macOS 15 (Sequoia)** or newer - tested on 27.0 and 26.5
- **Rosetta 2** - required for x86_64 Wine builds
- **CrossOver 26.3** - licensed from codeweavers.com
- **Xcode Command Line Tools** - `xcode-select --install`
- **Homebrew** - [brew.sh](https://brew.sh)

#### Development Tools

```bash

# Core development tools

brew install git cmake make pkg-config bison@3.0 mingw-w64 meson

# CrossOver Wine build dependencies

brew install freetype gnutls molten-vk sdl2

# Optional: For ARM64 builds

brew install llvm
```bash

### Environment Configuration

#### Git Configuration

```bash

# Set up git for this project

git config --global user.name "Endfield_FineWine Developer"
git config --global user.email "dev@endfield-finewine.web.app"

# Configure git to handle line endings properly

git config --global core.autocrlf input
git config --global core.eol lf
```bash

#### Shell Environment

```bash

# Add project scripts to PATH

export PATH="$HOME/Endfield_FineWine/scripts:$PATH"

# Set up build directories

export BUILD_ROOT="$HOME/Endfield_FineWine/build"
export INSTALL_ROOT="$BUILD_ROOT/install"

# CrossOver environment variables

export CX_ROOT="$HOME/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
```python

## Coding Standards and Guidelines

### Code Style

#### Python Scripts (Primary Development Language)

```python

# PEP 8 compliance

import os
import sys
from pathlib import Path

def main():
    """Entry point for scripts."""
    try:

# Clear error handling

        result = perform_operation()
        return result
    except Exception as e:
        log_error(f"Operation failed: {e}")
        sys.exit(1)

def perform_operation():
    """Core operation logic."""

# Use descriptive variable names

    config_path = Path.home() / ".config"

# Use f-strings for readability

    log_message = f"Processing {config_path}"
    return process_data(config_path)

# Type hints for better IDE support

def process_data(path: Path) -> dict:
    """Process data from given path."""
    return {"status": "success", "path": str(path)}
```python

#### Shell Scripts

```bash

# Bash scripts follow POSIX standards

# !/usrappan/bash

# Error handling

set -euo pipefail

# Descriptive variable names

readonly APP_PATH="/Applications/CrossOver_Endfield_Patch.app"
readonly BUILD_DIR="$PWD/build"

# Logging function

log() {
    echo "[$(date '+%Y-%m-%d %H:%21:%S')] $*" | tee -a "$BUILD_DIR/build.log"
}

# Main execution

main() {
    log "Starting build process..."
    if [[ ! -d "$APP_PATH" ]]; then
        log "Error: CrossOver patch app not found"
        exit 1
    fi

# ... rest of script

}

main "$@"
```bash

### Documentation Standards

#### Code Comments

- Use Javadoc-style comments for public APIs
- Document complex algorithms with inline comments
- Include TODO and FIXME markers for incomplete work
- Follow existing docstring patterns in the codebase

#### Commit Messages

```bash

# Conventional Commits format

feat: add Rosetta 2 NOP handling for VMProtect
fix: resolve ACE kernel driver import issues
docs: update installation guide with new build steps
```python

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── scripts/                    # Development and deployment scripts
│   ├── build-wine.sh          # Build CrossOver Wine from source
│   ├── swap-into-crossover.sh # Deploy patched Wine into CrossOver
│   ├── create-bottle.sh       # Create CrossOver bottle for Endfield
│   ├── launch-endfield.sh     # Launch script for testing
│   └── ...                    # Other utility scripts
│
├── patches/                   # Wine patches (LGPL-2.1)
│   ├── x64/                  # x86_64 patches
│   │   ├── stage1-macos/      # macOS-specific fixes
│   │   └── stage2-dwproton/   # dw-proton ACE patches
│   └── README.md             # Patch documentation
│
├── docs/                      # User documentation
│   ├── installation.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── ...                    # Other documentation
│
├── mod-injection/             # Modding research (GPL-3.0)
│   ├── README.md
│   └── ...                    # Mod loading investigation
│
├── patcher-app/               # GUI patcher (GPL-3.0)
│   ├── Sources/               # Swift code
│   └── ...                    # macOS app bundle
│
├── project-information/       # Engineering research (GPL-3.0)
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   └── ...                    # Investigation logs
│
├── LICENSE                    # GPL-3.0-or-later
├── README.md                  # Quick start guide
└── ...                        # Other project files
```text

### Technical Architecture

#### Core Components

1. **Patched Wine Modules**
  - `ntdll.so` - Rosetta 2 signal handling fixes + NtDelayExecution QPC timing
  - `kernel32.dll` - KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe` - 17 ACE kernel service stubs

2. **Graphics Backend System**
  - **D3DMetal** - DirectX 11/12 → Metal (Apple's Game Porting Toolkit)
  - **DXMT** - DirectX 11 → Metal (CrossOver's D3D11-to-Metal translation)
  - **DXVK** - DirectX 10/11 → Vulkan → MoltenVK (fallback)
  - **MoltenVK** - Vulkan → Metal layer

3. **Anti-Cheat Pipeline**
  - Stage 1: VMProtect/TenProtect exception handling (Rosetta 2 fixes)
  - Stage 2: ACE kernel driver compatibility (dw-proton port)
  - Stage 3: Graphics translation (D3DMetal/DXMT)

#### Build Process Overview

```mermaid
flowchart TD
    A[Start: CrossOver 26.3 Source] --> B[Build Minimal Wine (x86_64)]
    B --> C[Apply Patches]
    C --> D[Configure with --enable-win64]
    D --> E[Build Wine Modules]
    E --> F[Swap into CrossOver Copy]
    F --> G[Re-sign Bundle]
    G --> H[Create Bottle]
    H --> I[Install Gryphline Launcher]
    I --> J[Run Game (ACE + Graphics)]
```bash

## Testing Procedures

### Test Suite Structure

#### Automated Testing

```bash

# Run all tests

./scripts/test-all.sh

# Run specific test categories

./scripts/test-unit.sh      # Unit tests
./scripts/test-integration.sh  # Integration tests
./scripts/test-performance.sh   # Performance tests
```python

#### Test Coverage

```python

# Example test file structure

# tests/test-msync-waitall.py

def test_msync_timing():
    """Test MSync timing behavior."""

# Test that MSync works correctly

    pass

def test_graphics_backend():
    """Test different graphics backends."""

# Test D3DMetal, DXMT, DXVK backends

    pass

def test_ace_compatibility():
    """Test ACE anti-cheat compatibility."""

# Test that ACE loads and works

    pass
```python

### Testing Strategy

#### Unit Tests

- **Purpose**: Verify individual components work correctly
- **Location**: `tests/` directory
- **Framework**: Python unittest
- **Coverage**: Core functionality, edge cases

#### Integration Tests

- **Purpose**: Verify the whole system works together
- **Location**: `scripts/test-integration.sh`
- **Scenarios**: Bottle creation, module swapping, game launch

#### Performance Tests

- **Purpose**: Verify performance characteristics
- **Location**: `scripts/test-performance.sh`
- **Metrics**: FPS, memory usage, CPU utilization

## CI/CD Pipeline

### GitHub Actions Workflow

#### Build Workflow

```yaml

# .github/workflows/build.yml

name: Endfield FineWine Build

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-14 # Latest macOS with Apple Silicon
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
      
    - name: Set up environment
      run: |
        export PATH="$HOME/Endfield_FineWine/scripts:$PATH"
        brew install git cmake make pkg-config
        
    - name: Build Wine
      run: ./scripts/build-wine.sh all
      
    - name: Test build
      run: ./scripts/test-unit.sh
      
    - name: Create bottle
      run: ./scripts/create-bottle.sh
      
    - name: Test game launch
      run: ./scripts/launch-endfield.sh
      
    - name: Upload artifacts
      uses: actions/upload-artifact@v2
      with:
        path: build/
```yaml

#### Nightly Builds

```yaml

# .github/workflows/nightly.yml

name: Endfield FineWine Nightly

on:
  schedule:
    - cron: '0 2 * * *'  # Run at 2 AM UTC daily
  workflow_dispatch:

jobs:
  nightly-build:
    runs-on: macos-14
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
      
    - name: Build with latest dependencies
      run: ./scripts/build-wine.sh all
      
    - name: Create release artifacts
      run: ./scripts/package.sh
      
    - name: Upload to release
      uses: actions/upload-release-asset@v1
      with:
        upload_url: ${{ github.release_url }}
        asset_path: build/
```bash

### Testing Workflow

```yaml

# .github/workflows/test.yml

name: Endfield FineWine Tests

on:
  push:
    branches: [test/*]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: macos-14
    
    strategy:
      matrix:
        test-type: [unit, integration, performance]
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
      
    - name: Set up environment
      run: |
        export PATH="$HOME/Endfield_FineWine/scripts:$PATH"
        
    - name: Run tests
      run: |
        case "${{ matrix.test-type }}" in
          unit)
            ./scripts/test-unit.sh
            ;;
          integration)
            ./scripts/test-integration.sh
            ;;
          performance)
            ./scripts/test-performance.sh
            ;;
        esac
```bash

## Contribution Guidelines

### Contributing Code

#### Pull Request Process

```bash

# 1. Fork the repository

# 2. Create your feature branch

git checkout -b feature/your-feature-name

# 3. Make your changes

# 4. Commit your changes

git add .
git commit -m "feat: add your feature description"

# 5. Push to your branch

git push origin feature/your-feature-name

# 6. Create a pull request

# (Use GitHub UI or the web interface)

```html

#### Commit Message Guidelines

- Use [Conventional commits](https://conventionalcommits.org/)
- Prefix with `feat:`, `fix:`, `docs:`, `style:`, etc.
- Keep messages concise and actionable

#### Code Review Process

```bash

# Review checklist

# [ ] Code follows project standards

# [ ] Tests pass

# [ ] Documentation updated

# [ ] No breaking changes

# [ ] License headers present

```yaml

### Branching Strategy

```yaml

# Git flow strategy

main:        # Production-ready releases
feature/     # Feature development
hotfix/      # Urgent bug fixes only
develop:     # Daily integration
```bash

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Install correct version

brew install --cask crossover  # Or download from codeweavers.com
```bash

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
```bash

# Re-seal the patched bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Petch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: "ACE driver error 13"

**Solution:**
```bash

# Verify patched modules are loaded

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### Debugging Scripts

#### Debug Game Launch

```bash

# Launch with debug logging

export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all,+seh,+loaddll" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Or use the debug script

./scripts/launch-endfield.sh DEBUG=1
```bash

#### Capture Failure Logs

```bash

# Capture detailed failure information

./scripts/01-capture-failure.sh --debugmsg "err+all,+seh,+process,+module"
```bash

## Build and Release Processes

### Building from Source

#### Full Build Process

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Wait for completion (can take 20-60 minutes)

# Check build progress

tail -f build/*.log

# Verify build artifacts

ls -la build/wine-build64/dlls/ntdll/ntdll.so
```bash

#### Incremental Build

```bash

# Build specific components

./scripts/build-wine.sh deps      # Dependencies
./scripts/build-wine.sh fetch     # Source code
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Build binaries
```bash

### Deployment Process

#### Deploy to CrossOver

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh

# Install the game

# (Follow the GUI instructions or use wine command)

```bash

#### Release Process

```bash

# Package the release

./scripts/package.sh

# Create release notes

./scripts/generate-release-notes.sh

# Upload to GitHub releases

gh release create v1.2.3 \
  --title "Endfield FineWine v1.2.3" \
  --notes-file RELEASE_NOTES.md \
  --draft \
  build/
```text

## Code Review Procedures

### Pull Request Review Checklist

#### Technical Review

- [ ] Code follows project coding standards
- [ ] Appropriate error handling and edge cases covered
- [ ] Dependencies and imports are correctly managed
- [ ] Performance implications considered
- [ ] Security considerations addressed

#### Testing Review

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Performance benchmarks met
- [ ] No regressions introduced

#### Documentation Review

- [ ] Code comments are clear and helpful
- [ ] API documentation is complete
- [ ] Examples and usage instructions are accurate

### Code Review Tools

#### Static Analysis

```bash

# Run code quality checks

./scripts/analyze-code.sh

# Check for security vulnerabilities

./scripts/security-scan.sh

# Verify code formatting

./scripts/format-code.sh
```yaml

#### Continuous Integration

```yaml

# .github/workflows/code-quality.yml

name: Code Quality Check

on:
  pull_request:
    branches: [main]

jobs:
  code-quality:
    runs-on: macos-14

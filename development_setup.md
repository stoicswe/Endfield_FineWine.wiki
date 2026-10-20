# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat support and graphics optimization.

## Development Environment Setup

### Prerequisites

```bash

# Required system tools

xcode-select --install                    # Xcode Command Line Tools
brew install git wget cmake make pkg-config

# Project-specific dependencies

brew install mingw-w64 bison flex

# Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license
```bash

### Clone and Setup

```bash

# Clone the repository

git clone <repository-url> Endfield_FineWine
cd Endfield_FineWine

# Configure git for development

git config user.name "Developer Name"
git config user.email "developer@example.com"
git config pull.rebase false
```bash

### Build Environment

```bash

# Set up build environment

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="$(brew --prefix gcc)/bin/gcc-13"
export CXX="$(brew --prefix gcc)/bin/g++-13"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=11.0
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```python

## Coding Standards and Guidelines

### Code Style

#### Python Scripts

- **Indentation**: 4 spaces (PEP 8)
- **Line length**: Maximum 100 characters
- **Docstrings**: Google style format
- **Naming**: snake_case for functions and variables

```python
def build_wine():
    """Build the patched Wine from source."""

# Implementation

    pass

def swap_into_crossover():
    """Deploy patched Wine into CrossOver."""

# Implementation

    pass
```python

#### Shell Scripts

- **Shebang**: `#!/usr/bin/env bash`
- **Indentation**: 4 spaces
- **Quoting**: Use single quotes for static strings, double quotes for variable expansion
- **Error handling**: Set `set -euo pipefail`

```bash

# !/usr/bin/env bash

set -euo pipefail

function build_wine() {
    local build_dir="$BUILDROOT/wine64"
    mkdir -p "$build_dir"
    
# Build commands

    cd "$build_dir"
    ../configure --enable-win64 --with-vulkan
    make -j$(sysctl -n hw.ncpu)
}
```javascript

### Documentation Standards

- Use Markdown for all documentation
- Follow heading hierarchy (H1 → H6)
- Include code examples with syntax highlighting
- Document public APIs and functions
- Maintain consistent terminology throughout

### Commit Message Guidelines

```bash

# Format: <type>(<scope>): <subject>

# Examples:

feat: add support for DXMT backend
fix: resolve protector fault on macOS
docs: update installation instructions
refactor: clean up build scripts
```text

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── scripts/                    # Development and deployment scripts
│   ├── build-wine.sh          # Build the patched Wine
│   ├── swap-into-crossover.sh # Deploy into CrossOver
│   ├── create-bottle.sh       # Create the game bottle
│   ├── launch-endfield.sh     # Launch the game
│   └── README.md             # Scripts documentation
├── patches/                   # Wine patches (LGPL)
│   ├── stage1-macos/          # Rosetta 2 fixes
│   └── stage2-dwproton/       # dw-proton ACE patches
├── docs/                      # Documentation
│   ├── README.md              # Main documentation
│   ├── installation.md        # Installation guide
│   ├── technical.md          # Technical architecture
│   └── ...                   # Other documentation files
├── .github/                  # GitHub workflows
│   └── workflows/            # CI/CD pipelines
├── mod-injection/            # Modding research
│   └── README.md            # Mod injection documentation
└── project-information/      # Project information
    └── README.md            # Project details
```python

### Architecture Overview

#### Core Components

1. **Patched Wine**: Minimal 64-bit Wine build with custom patches
2. **CrossOver Integration**: Surgical module replacement into CrossOver
3. **ACE Anti-Cheat Support**: dw-proton patches for kernel compatibility
4. **Graphics Backend**: D3DMetal/DXMT/DXVK support for rendering
5. **Protector Armor**: Rosetta 2 signal handling fixes for VMProtect/TenProtect

#### Key Technologies

- **Rosetta 2**: x86_64 → arm64 translation
- **Wine**: x86_64 build under Rosetta
- **CrossOver**: macOS Wine distribution
- **D3DMetal**: Apple's DirectX-to-Metal translation
- **DXMT**: D3D11 → Metal translation layer
- **MoltenVK**: Vulkan → Metal translation

### Module Swap Architecture

The project uses a surgical approach, replacing only three critical modules:

```bash

# Modules replaced in CrossOver

- lib/wine/x86_64-unix/ntdll.so      # Rosetta fixes + QPC timing
- lib/wine/x86_64-windows/kernel32.dll # KiUser*Dispatcher int3 spoof
- lib/wine/x86_64-windows/ntoskrnl.exe # 17 ntoskrnl.exe backports
```python

## Testing Procedures

### Test Structure

#### Unit Tests

```python

# tests/test_msync_waitall.py

import unittest

class TestMSyncWaitall(unittest.TestCase):
    def test_basic_functionality(self):
        """Test basic MSync wait functionality."""
        pass
    
    def test_error_handling(self):
        """Test error handling scenarios."""
        pass
```python

#### Integration Tests

```bash

# tests/run-integration.sh

# !/usr/bin/env bash

set -euo pipefail

# Test build process

./scripts/build-wine.sh all

# Test module swap

./scripts/swap-into-crossover.sh

# Test bottle creation

./scripts/create-bottle.sh

# Test game launch

./scripts/launch-endfield.sh
```python

### Test Coverage

- **Build tests**: Verify Wine compilation and patching
- **Integration tests**: Full pipeline from build to launch
- **Performance tests**: Measure FPS and memory usage
- **Compatibility tests**: Test on different macOS versions

### Test Execution

```bash

# Run all tests

./scripts/test-all.sh

# Run specific test suite

python -m pytest tests/
./scripts/test-integration.sh

# Capture test logs

./scripts/capture-test-logs.sh
```python

## CI/CD Pipeline

### GitHub Workflows

#### Build Workflow

```yaml

# .github/workflows/build.yml

name: Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup environment
        run: |
          softwareupdate --install-rosetta --agree-to-license
          brew install gcc bison flex mingw-w64 pkg-config
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Test build
        run: ./scripts/test-build.sh
```yaml

#### Nightly Workflow

```yaml

# .github/workflows/nightly.yml

name: Nightly Build
on:
  schedule:
    - cron: '0 2 * * *'  # Run daily at 2 AM UTC

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build nightly
        run: ./scripts/build-wine.sh all
      - name: Deploy to releases
        run: ./scripts/deploy-nightly.sh
```yaml

#### Documentation Workflow

```yaml

# .github/workflows/update-wiki.yml

name: Generate Wiki Documentation
on:
  push:
    branches: [main]
    paths: ['docs/', 'README.md']

jobs:
  generate-wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Generate documentation
        run: ./scripts/generate-wiki.py
      - name: Update wiki
        uses: actions/upload-artifact@v3
        with:
          name: wiki
          path: wiki/
```python

### Pipeline Stages

1. **Source Validation**: Code style checks, linting
2. **Build**: Compile Wine with patches
3. **Testing**: Unit and integration tests
4. **Packaging**: Create distributable artifacts
5. **Deployment**: Update releases and documentation

## Contribution Guidelines

### Forking and Branching

```bash

# Create a feature branch

git checkout -b feature/your-feature-name

# Keep branches focused and descriptive

# Examples:

# feature/ace-core-fix

# fix/protector-fault

# docs/technical-architecture

# refactor/build-scripts

```text

### Pull Request Process

1. **Ensure tests pass** locally
2. **Update documentation** as needed
3. **Create descriptive PR title and body**
4. **Request review from maintainers**
5. **Address feedback and iterate**

### Code Review Standards

- **Focus on**: Functionality, security, performance, documentation
- **Check for**: Code style compliance, test coverage, edge cases
- **Require**: Clear commit messages, proper formatting

### Merging Policy

- **Main branch**: Always stable and tested
- **Feature branches**: Merge after thorough review
- **Hotfixes**: Use separate branches for urgent fixes

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Install correct version

# Download CrossOver 26.3 from codeweavers.com

```bash

#### Issue: "CrossOver_Endfield_Patch is damaged"

**Solution:**
```bash

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: ACE "driver error 13"

**Solution:**
```bash

# Verify patched app is running

ps aux | grep "CrossOver_Endfield_Patch"

# Check logs

cat ~/Library/Logs/CrossOver/CrossOver.log | grep -i ace
```bash

### Debugging Scripts

#### Debug Logging

```bash

# Enable comprehensive debug logging

CX_LOG=1 ./scripts/launch-endfield.sh

# Lightweight debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Capture failure logs

./scripts/01-capture-failure.sh
```javascript

#### Debug Functions

```bash

# Debug helper functions

debug_log() {
    local message="$1"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] DEBUG: $message" >> debug.log
}

debug_capture() {
    local component="$1"
    local level="$2"
    export WINEDEBUG="+$component,$level"
}
```bash

### Troubleshooting Checklist

1. **Verify CrossOver version** (must be 26.3)
2. **Check app signature** (re-seal if damaged)
3. **Validate bottle settings** (graphics backend, MSync)
4. **Review debug logs** for error patterns
5. **Test with minimal settings** (disable GPTK4, use DXMT)
6. **Isolate issue** (direct launch vs. launcher)

## Build and Release Processes

### Build Process

#### Local Build

```bash

# Full build (all dependencies + Wine + patches)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```yaml

#### Build Scripts

- **`scripts/build-wine.sh`**: Main build orchestrator
- **`scripts/swap-into-crossover.sh`**: Deploy patched Wine
- **`scripts/create-bottle.sh`**: Configure game bottle
- **`scripts/package.sh`**: Create distributable artifacts

### Release Process

#### Version Management

```bash

# Semantic versioning

# MAJOR.MINOR.PATCH

# Examples:

# 1.0.0 - Initial release

# 1.1.0 - New features

# 1.1.1 - Bug fixes

# 2.0.0 - Breaking changes

```text

#### Release Checklist

1. **Update version** in `scripts/version.txt`
2. **Run full test suite**
3. **Create release notes**
4. **Build distributables**
5. **Upload to GitHub releases**
6. **Update documentation**
7. **Notify users**

### Distribution

#### Artifact Structure

```text
releases/
├── FineWine_1.2.3/
│   ├── CrossOver_Endfield_Patch.app/
│   ├── Arknights_Endfield.app/
│   ├── FineWine_Patcher.app/
│   ├── README.md
│   ├── LICENSE
│   └── docs/
```text

#### Package Contents

- **Core components**: Patched Wine, GPTK4 (optional)
- **Launchers**: Double-clickable apps for launcher and direct game launch
- **Documentation**: Installation guides, troubleshooting
- **Scripts**: Development and deployment tools

## Code Review Procedures

### Review Process

1. **Initial Review**: Check for basic functionality and code quality
2. **Technical Review**: Verify architecture and implementation details
3. **Performance Review**: Assess impact on game performance
4. **Documentation Review**: Ensure adequate documentation

### Review Checklist

#### Code Quality

- [ ] Follows project coding standards
- [ ] Includes adequate comments and documentation
- [ ] Has comprehensive test coverage
- [ ] Uses appropriate error handling
- [ ] Follows naming conventions

#### Architecture

- [ ] Aligns with project architecture
- [ ] Integrates properly with existing components
- [ ] Maintains security and performance requirements
- [ ] Uses appropriate design patterns

#### Testing

- [ ] Passes all existing tests
- [ ] Includes new test cases for changes
- [ ] Covers edge cases and error conditions
- [ ] Has performance benchmarks

### Review Tools

```bash

# Code style checking

./scripts/check-style.sh

# Test suite

./scripts/run-tests.sh

# Performance profiling

./scripts/profile-performance.sh
```bash

## Development Tools

### Essential Tools

#### Build Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Package manager

brew install gcc bison flex mingw-w64 pkg-config

# Version control

brew install git

# Archive tools

brew install zip unzip
```bash

#### Development Tools

```bash

# Text editors

brew install vim atom sublime-text

# Terminal multiplexers

brew install tmux

# Git clients

brew install gitk git-gui

# File viewers

brew install jq tree
```javascript

### IDE Support

#### VS Code Extensions

```json
// .vscode/extensions.json
{
    "recommendations": [
        "ms-vscode.cpptools",
        "llvm-vs-code-extensions.vscode-clangd",
        "github.vscode-github-actions",
        "shardul44646.laravel-blade-snippets"
    ]
}
```yaml

#### CLion Configuration

```xml
<!-- .idea/cmake.xml -->
<component name="CMake">
    <option name="CMakeBuildType" value="Release" />
    <option name="CMakeGenerateOnStartup" value="true" />
</component>
```bash

### Debugging Tools

#### macOS Developer Tools

```bash

# System log viewer

console

# Network utility

networksetup -getinfo "Wi-Fi"

# Process viewer

top -o cpu -n 10
ps -M -p $(pgrep -f "Endfield.exe")
```bash

#### Wine-Specific Tools

```bash

# Wine configuration

winecfg

# Wine debugger

winedbg

# Wine server

wineserver -k
```bash

### Performance Monitoring

#### System Monitoring

```bash

# CPU and memory usage

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization"

# Network activity

netstat -an | grep "ESTABLISHED"
```bash

#### Game-Specific Monitoring

```bash

# Game process monitoring

./scripts/monitor-game.sh

# Memory usage tracking

./scripts/track-memory.sh

# FPS monitoring

./scripts/monitor-fps.sh
```text

## Conclusion

This documentation provides a comprehensive guide for developing and maintaining the Endfield_FineWine project. It covers all aspects from environment setup through code review, ensuring consistent quality and maintainability. The project follows best practices for open-source development, with clear processes for testing, building, and contributing.

The key to success lies in following the established procedures, maintaining code quality, and ensuring thorough testing at each stage of development.

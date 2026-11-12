# Endfield_FineWine - Development Documentation

## Overview

**Endfield_FineWine** is a compatibility project that enables *Arknights: Endfield* to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides necessary compatibility edits to bring the game to a near-native macOS gaming experience, primarily focusing on anti-cheat compatibility and graphics translation.

**Key Technologies**: Wine, CrossOver, Apple Silicon, Rosetta 2, D3DMetal, DXMT, MoltenVK

**Status**: ✅ Working (tested on M4 Pro, M3, 16GB Macs)

---

## 1. Development Environment Setup

### Prerequisites

#### Hardware Requirements

```bash

# Minimum requirements

- Apple Silicon Mac (M-series)
- 16 GB+ RAM recommended
- Actively cooled machine (MacBook Air OFF-LIMITS)

# Recommended setup

- Apple M4 Pro (24 cores, 32 GB+) - optimal
- M3 Pro/M4 Max (24 GB+) - good
- M3 (8-core) - playable with limitations
```bash

#### Software Requirements

```bash

# macOS

- macOS 15 (Sequoia) or newer
- Rosetta 2 installed: softwareupdate --install-rosetta --agree-to-license

# Development Tools

- Xcode Command Line Tools: xcode-select --install
- Homebrew: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# CrossOver

- CrossOver 26.3 (licensed) from codeweavers.com
- CrossOver 27 Preview ARM (optional, experimental)

# Git and Build Tools

- Git 2.3+ (for cloning and building)
- make, clang, llvm
```bash

### Environment Setup Script

```bash

# !/bin/bash

# setup-dev-env.sh - Setup development environment for Endfield_FineWine

set -e

echo "🔧 Setting up Endfield_FineWine development environment..."

# Check macOS version

if [[ $(sw_vers -productVersion) < "15.0" ]]; then
    echo "❌ macOS 15+ required. Current version: $(sw_vers -productVersion)"
    exit 1
fi

# Install Rosetta 2 if not present

if ! command -v rosed &> /dev/null; then
    echo "📥 Installing Rosetta 2..."
    softwareupdate --install-rosetta --agree-to-license
fi

# Install Homebrew if not present

if ! command -v brew &> /dev/null; then
    echo "📥 Installing Homebrew..."
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi

# Install dependencies

echo "📦 Installing dependencies..."
brew install git make clang llvm bison mingw-w64 pkg-config freetype gnutls molten-vk sdl2

# Verify installations

echo "✅ Verifying installations..."
command -v git && echo "✅ Git installed"
command -v make && echo "✅ Make installed"
command -v clang && echo "✅ Clang installed"
command -v brew && echo "✅ Homebrew installed"

echo "🎉 Development environment setup complete!"
```python

---

## 2. Coding Standards and Guidelines

### Code Style

#### Python Scripts

```python

# scripts/build-wine.sh

# !/bin/bash

# Use bash 4+ features

set -euo pipefail

# Indentation: 4 spaces (no tabs)

# Line length: 80-100 characters

# Variable naming: snake_case for variables, UPPER_CASE for constants

# Example function

function build_wine() {
    local build_dir="$1"
    local target="$2"
    
    echo "Building Wine in $build_dir for $target"
    
# Use local variables when possible

    local make_jobs=$(sysctl -n hw.ncpu)
    make -j"$make_jobs" "$target"
}
```bash

#### Shell Scripts

```bash

# !/usr/bin/env bash

# Shell scripts follow POSIX standards

# Use 'set -euo pipefail' for error handling

# Use 'local' for function variables

# Use '[[ condition ]]' for comparisons

```javascript

### Documentation Standards

#### Markdown Documentation

```markdown

# Document Title

## Overview

Brief description here.

## Requirements

- Use proper heading hierarchy (H1, H2, H3, etc.)
- Maintain consistent formatting
- Include code examples where relevant

## Code Examples

```bash

# Code blocks use syntax highlighting

# Indentation: 4 spaces

# Use descriptive variable names

```bash

### Commit Message Guidelines

```bash

# Conventional Commits format

feat: add new feature
fix: fix a bug
docs: documentation only changes
style: formatting, no code change
refactor: refactoring
test: adding tests, no code change
chore: maintenance tasks
```css

---

## 3. Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── docs/              # Documentation
│   ├── README.md     # Main documentation
│   ├── installation.md
│   ├── technical.md
│   └── ... (all documentation files)
├── scripts/           # Development scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── ... (all scripts)
├── patches/           # Wine patches
│   ├── x64/          # x86_64 patches
│   ├── ARM/          # ARM patches
│   └── ... (patch files)
├── build/             # Build artifacts
├── .github/           # GitHub workflows
│   ├── workflows/
│   └── ... (CI/CD configuration)
├── .gitignore         # Git ignore patterns
└── LICENSE            # Project license
```bash

### Key Components

#### 1. Wine Building (`scripts/build-wine.sh`)

```bash

# Build CrossOver's Wine from source

# Applies patches, configures, and compiles

# Supports both x86_64 and ARM builds

```bash

#### 2. Module Swapping (`scripts/swap-into-crossover.sh`)

```bash

# Deploy custom Wine modules into CrossOver

# Maintains compatibility with existing CrossOver structure

# Handles code signing and verification

```bash

#### 3. Bottle Creation (`scripts/create-bottle.sh`)

```bash

# Creates CrossOver bottle for Endfield

# Configures graphics backend, MSync, and upscaling

# Sets up Gryphline launcher integration

```yaml

---

## 4. Testing Procedures

### Test Suite Structure

#### Unit Tests

```bash

# tests/

├── test-msync-waitall.py      # MSync functionality tests
├── test-module-swapping.py   # Module swapping tests
└── ... (other unit tests)
```javascript

#### Integration Tests

```bash

# tests/integration/

├── test_full_setup.sh        # Complete setup verification
├── test_graphics_backend.sh  # Graphics backend testing
└── test_ace_compatibility.sh  # ACE compatibility tests
```bash

### Test Execution

#### Running Tests

```bash

# Run all tests

./scripts/run-tests.sh

# Run specific test suite

./scripts/run-tests.sh unit
./scripts/run-tests.sh integration

# Run tests with verbose output

./scripts/run-tests.sh --verbose --coverage
```bash

#### Test Coverage

```bash

# Generate test coverage report

./scripts/generate-coverage.sh

# Upload to CI for analysis

./scripts/upload-coverage.sh
```python

---

## 5. CI/CD Pipeline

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
    runs-on: macos-14 # macOS Sequoia
    strategy:
      matrix:
        arch: [x86_64, arm64]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup Environment
      run: ./scripts/setup-dev-env.sh
    
    - name: Build Wine
      run: ./scripts/build-wine.sh all
    
    - name: Run Tests
      run: ./scripts/run-tests.sh
    
    - name: Upload Coverage
      run: ./scripts/upload-coverage.sh
      if: success()
```yaml

#### Nightly Builds (`.github/workflows/nightly.yml`)

```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly-build:
    runs-on: macos-14
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup Environment
      run: ./scripts/setup-dev-env.sh
    
    - name: Build Nightly
      run: ./scripts/build-wine.sh nightly
    
    - name: Create Release
      run: ./scripts/create-release.sh
```text

---

## 6. Contribution Guidelines

### Contribution Process

#### 1. Fork the Repository

```bash

# Fork the repository on GitHub

# Clone your fork

git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2. Create Feature Branch

```bash

# Create and switch to a new branch

git checkout -b feature/your-feature-name
```javascript

#### 3. Make Changes

```bash

# Follow the contribution guidelines

# Write tests for new functionality

# Update documentation

# Ensure code quality

```bash

#### 4. Submit Pull Request

```bash

# Commit changes with descriptive message

git add .
git commit -m "feat: add new feature

Co-authored-by: Your Name <your.email@example.com>"

# Push to your branch

git push origin feature/your-feature-name

# Create Pull Request

# Follow the PR template

```text

### Code Review Process

#### Review Checklist

- [ ] Code follows project coding standards
- [ ] Tests added or updated
- [ ] Documentation updated
- [ ] No breaking changes
- [ ] CI/CD pipeline passes
- [ ] License headers present

#### Review Comments

```markdown

## Review Comments Template

### ✅ Approved

- [ ] Code quality meets standards
- [ ] Tests pass
- [ ] Documentation complete
- [ ] No regressions

### 🔧 Changes Requested

- [ ] Fix code style issues
- [ ] Add missing tests
- [ ] Update documentation
- [ ] Resolve linting errors

### ❌ Rejected

- [ ] Significant changes required
- [ ] Fails CI/CD pipeline
- [ ] Incomplete documentation
```python

---

## 7. Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

```bash

# Solution: Install CrossOver 26.3

# The swap requires a matching Wine ABI

```bash

#### Issue 2: "CrossOver_Endfield_Patch is damaged"

```bash

# Solution: Re-run the patcher

# The bundle signature may be corrupted

```bash

#### Issue 3: "ACE driver error 13"

```bash

# Solution: Check that all three patched modules are loaded

# Verify ntdll.so, kernel32.dll, and ntoskrnl.exe are present

```bash

### Debug Logging

#### Enable Detailed Logging

```bash

# Enable CrossOver debug logging

export CX_LOG=1
export WINEDEBUG=+seh,+loaddll,+module,+process

# Run the game with debug logging

./scripts/launch-endfield.sh --debug
```bash

#### Capture Failure Logs

```bash

# Use the failure capture script

./scripts/01-capture-failure.sh

# Or manually

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all -- /path/to/game
```bash

### Troubleshooting Commands

```bash

# Check system status

./scripts/check-system.sh

# Verify bottle configuration

./scripts/verify-bottle.sh

# Test graphics backend

./scripts/test-graphics-backend.sh

# Check for memory issues

./scripts/check-memory-usage.sh
```text

---

## 8. Build and Release Processes

### Build Process

#### Clean Build

```bash

# Clean previous builds

./scripts/clean-build.sh

# Build from scratch

./scripts/build-wine.sh all

# Build with specific options

./scripts/build-wine.sh --target=x86_64 --patches=stage1,stage2
```bash

#### Build Variants

```bash

# Standard build

./scripts/build-wine.sh standard

# Debug build

./scripts/build-we.sh debug

# Release build

./scripts/build-wine.sh release
```bash

### Release Process

#### Pre-Release Checks

```bash

# Verify all components

./scripts/verify-release.sh

# Run final tests

./scripts/final-tests.sh

# Generate release notes

./scripts/generate-release-notes.sh
```bash

#### Creating Release

```bash

# Create release archive

./scripts/create-release-archive.sh

# Upload to GitHub releases

./scripts/upload-release.sh

# Update version in package.json

./scripts/update-version.sh
```javascript

---

## 9. Code Review Procedures

### Pull Request Review

#### Review Checklist

```markdown

## Pull Request Review Checklist

### Code Quality

- [ ] Follows project coding standards
- [ ] Proper error handling
- [ ] Adequate comments and documentation
- [ ] No security vulnerabilities

### Testing

- [ ] All tests pass
- [ ] New tests added for new functionality
- [ ] No regressions introduced
- [ ] Test coverage maintained

### Documentation

- [ ] Updated relevant documentation
- [ ] Added examples where needed
- [ ] Corrected any outdated information

### Compatibility

- [ ] Works with existing codebase
- [ ] Maintains backward compatibility
- [ ] Follows project conventions
```text

### Code Review Comments Template

```markdown

## Code Review Comments

### ✅ Approved Changes

- [ ] Feature implementation complete
- [ ] Tests passing
- [ ] Documentation updated
- [ ] No breaking changes

### 🔧 Changes Requested

- [ ] Fix linting issues
- [ ] Add missing edge case tests
- [ ] Update variable naming
- [ ] Improve error messages

### ❌ Changes Rejected

- [ ] Significant scope creep
- [ ] Fails CI/CD requirements
- [ ] Incomplete testing
- [ ] Poor documentation
```text

---

## 10. Development Tools and Links

### Essential Tools

#### Development Tools

```bash

# Required tools

- Xcode Command Line Tools
- Homebrew (package manager)
- Git (version control)
- make (build automation)
- clang/llvm (compiler)

# Optional but recommended

- jq (JSON parsing)
- curl/wget (network access)
- python3 (scripting)
- node/npm (some scripts)
```python

### Useful Scripts

#### Quick Reference

```bash

# Environment setup

./scripts/setup-dev-env.sh

# Build Wine

./scripts/build-wine.sh

# Swap modules

./ scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Run tests

./scripts/run-tests.sh

# Capture failures

./scripts/01-capture-failure.sh
```bash

### Documentation Generation

```bash

# Generate project documentation

./scripts/generate-wiki.py

# Update documentation

./scripts/update-wiki.py
```yaml

### Project Resources

#### GitHub Actions

- **Build Workflow**: `.github/workflows/build.yml`
- **Nightly Workflow**: `.github/workflows/nightly.yml`
- **Wiki Updates**: `.github/workflows/update-wiki.yml`

#### Documentation

- **Main Wiki**: Generated from markdown files
- **Technical Details**: `docs/technical.md`
- **Performance Guide**: `docs/performance.md`
- **Installation Guide**: `docs/installation.md`

#### Scripts Directory

- **Build Scripts**: `scripts/build-wine.sh`, `scripts/swap-into-c
- **Testing**: `scripts/run-tests.sh`, `scripts/01-capture-failure.sh`
- **Utilities**: `scripts/check-system.sh`, `scripts/verify-bottle.sh`

#### Patch Directory

- **Wine Patches**: `patches/x64/` (x86_64), `patches/ARM/` (ARM)
- **Patch Documentation**: `patches/README.md`

### Additional Resources

#### Community Resources

- **Discord**: Endfield community
- **Reddit**: r/macgaming - Endfield discussions
- **GitHub**: Issues and discussions

#### Support

- **Troubleshooting**: `docs/troubleshooting.md`
- **Common Issues**: `docs/common-issues.md`
- **Debug Logging**: `docs/debug-logging.md`

---

## Conclusion

This documentation provides comprehensive guidance for developing, testing, and maintaining the Endfield_FineWine project. It covers everything from initial setup to advanced debugging, with clear standards and procedures for code quality, testing, and contributions.

The project follows best practices for open-source development, with clear documentation, thorough testing, and a structured approach to contributions. The development environment is well-defined, and the build process is automated through scripts that ensure consistency and reliability.

**Key takeaways:**
1. **Development Environment**: Requires Apple Silicon Mac with macOS 15+, Rosetta 2, and specific software dependencies
2. **Code Standards**: Follows consistent formatting, error handling, and documentation practices
3. **Testing**: Comprehensive test suite with unit, integration, and end-to-end testing
4. **CI/CD**: Automated GitHub Actions workflows for build, test, and release processes
5. **Contributions**: Clear process for forks, feature branches, and pull requests
6. **Debugging**: Detailed troubleshooting guides and logging mechanisms
7. **Build/Release**: Automated build scripts and release processes
8. **Code Review**: Structured review process with clear criteria
9. **Tools**: Comprehensive list of development tools and scripts

This documentation serves as a complete reference for developers working on the Endfield_FineWine project, ensuring consistency and quality across all development activities.

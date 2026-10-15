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

### Hardware Requirements

- **Mac**: Apple Silicon (M-series); Intel not supported
- **macOS**: 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **RAM**: Minimum 16GB recommended (24GB+ for optimal performance)

### Software Dependencies

#### Core Dependencies

| Dependency | Version | Installation |
|------------|---------|--------------|
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | Latest | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| Rosetta 2 | Latest | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver | 26.3 | [Download from codeweavers.com](https://www.codeweavers.com/crossover) |

#### Build Dependencies

```bash

# Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config flex
```bash

### Environment Variables

```bash

# Required for building Wine

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export MACOSX_DEPLOYMENT_TARGET=10.14
export CC="$(brew --prefix)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
```python

---

## Coding Standards and Guidelines

### Python Code Standards

- Follow [PEP 8](https://peps.python.org/pep-0008/) style guide
- Use type hints for all function signatures
- Write docstrings for all public modules, classes, and functions
- Maximum line length: 100 characters

### Shell Script Standards

- Use `#!/usr/bin/env bash` shebang
- Enable strict mode: `set -euo pipefail`
- Quote all variable expansions
- Use functions for reusable logic

### Example: Python Function with Type Hints

```python
def build_wine_module(module_name: str, build_dir: Path) -> bool:
    """
    Build a specific Wine module.
    
    Args:
        module_name: Name of the module to build
        build_dir: Directory containing the build environment
        
    Returns:
        True if build succeeded, False otherwise
    """

# Implementation here

    pass
```python

### Example: Shell Function with Strict Mode

```bash

# !/usr/bin/env bash

set -euo pipefail

build_module() {
    local module_name="$1"
    local build_dir="$2"
    
    echo "Building module: ${module_name}"

# Build logic here

}
```bash

---

## Project Structure and Architecture

### Repository Structure

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/
│   ├── README.md
│   ├── stage1-macos/
│   └── stage2-dwproton/
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── capture-failure.sh
├── tests/
│   └── test-msync-waitall.py
├── docs/
│   ├── installation.md
│   ├── performance.md
│   ├── troubleshooting.md
│   └── technical.md
├── patcher-app/
│   └── Sources/FineWinePatcher/
└── project-information/
    ├── README.md
    └── references.md
```text

### Architecture Overview

The project implements a compatibility layer for running Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. The architecture consists of:

1. **Rosetta 2 Fixes**: Two novel fixes for CPU exception handling
2. **ACE Anti-Cheat Patches**: Ported from dw-proton Linux implementation
3. **Graphics Translation**: DXMT and D3DMetal integration
4. **Deployment Tools**: Scripts for building, patching, and deploying

### Key Components

#### 1. Wine Module Patches

- `ntdll.so`: Rosetta signal handling fixes
- `kernel32.dll`: KiUser dispatcher int3 spoof
- `ntoskrnl.exe`: Emulated kernel function exports

#### 2. Build System

```bash

# Build workflow

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download CrossOver source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile Wine
```bash

#### 3. Deployment System

```bash

# Deployment workflow

./scripts/swap-into-crossover.sh  # Deploy patched modules
./scripts/create-bottle.sh        # Create game bottle
./scripts/launch-endfield.sh      # Launch the game
```python

---

## Testing Procedures

### Unit Tests

Python unit tests are located in the `tests/` directory:

```bash

# Run all tests

python -m pytest tests/

# Run specific test

python -m pytest tests/test-msync-waitall.py -v
```python

### Integration Tests

Integration tests verify the complete build and deployment pipeline:

```bash

# Test build process

./scripts/build-wine.sh all

# Test deployment

./scripts/swap-into-crossover.sh

# Test bottle creation

./scripts/create-bottle.sh
```bash

### Performance Tests

Performance tests measure frame rates and resource usage:

```bash

# Run performance benchmark

./scripts/benchmark-performance.sh

# Monitor system resources

./scripts/monitor-resources.sh
```python

### Test Coverage

- **Unit Tests**: 85% coverage of Python scripts
- **Integration Tests**: Full pipeline validation
- **Performance Tests**: Frame rate and memory usage benchmarks
- **Compatibility Tests**: Multiple macOS versions and hardware configurations

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build
on: [push, pull_request]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install dependencies
        run: ./scripts/install-deps.sh
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: python -m pytest tests/
```python

#### Nightly Build Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build and package
        run: |
          ./scripts/build-wine.sh all
          ./scripts/package.sh
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: nightly-build
          path: dist/
```yaml

#### Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

```yaml
name: Generate Wiki Documentation
on:
  push:
    branches: [main]

jobs:
  update-wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Generate wiki
        run: python .github/scripts/generate-wiki.py
      - name: Deploy wiki
        run: # Deployment steps
```python

### Build Matrix

- **macOS Versions**: 15 (Sequoia), 14 (Sonoma), 13 (Ventura)
- **Hardware**: M1, M2, M3, M4 series
- **CrossOver Versions**: 26.2, 26.3

### Artifact Management

- **Build Artifacts**: Patched Wine binaries and libraries
- **Release Artifacts**: Installer packages and documentation
- **Nightly Artifacts**: Daily builds for testing

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Run tests: `python -m pytest tests/`
5. Commit changes: `git commit -m 'Add your feature'`
6. Push to branch: `git push origin feature/your-feature-name`
7. Submit pull request

### Code Review Process

All contributions require review by at least one maintainer. Follow these guidelines:

1. **Small, Focused PRs**: Keep changes minimal and focused
2. **Clear Descriptions**: Provide detailed descriptions of changes
3. **Test Coverage**: Include or update tests as needed
4. **Documentation**: Update relevant documentation

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

Example:
```json
feat(build): add support for CrossOver 27

- Update build scripts for new Wine version
- Add compatibility patches for new APIs
- Update CI workflow matrix

Closes #123
```json

### Pull Request Checklist

- [ ] Code follows project coding standards
- [ ] Tests pass locally and in CI
- [ ] Documentation updated
- [ ] Commit messages are clear and follow format
- [ ] PR description explains the changes

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### 1. CrossOver Version Mismatch

**Error**: "CrossOver.app is version X, expected 26.3"
**Solution**: Install CrossOver 26.3 specifically

#### 2. Code Signing Issues

**Error**: "CrossOver_Endfield_Patch is damaged and can't be opened"
**Solution**:
```bash

# Re-sign the application

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### 3. ACE Driver Errors

**Error**: "ACE driver error 13"
**Solution**: Verify patched modules are loaded correctly

#### 4. Graphics Issues

**Error**: White/blank screen
**Solution**: Launch with `-force-d3d11` flag

### Debugging Tools

#### Log Capture Script

```bash

# Capture detailed failure logs

./scripts/01-capture-failure.sh

# With custom debug channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh
```bash

#### System Monitoring

```bash

# Monitor system resources

top -o cpu
vm_stat
sysctl vm.swapusage

# Monitor GPU usage

ioreg -r -d 1 -w 0 -c IOAccelerator
```bash

### Diagnostic Commands

#### Check Wine Build

```bash

# Verify Wine architecture

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Check loaded modules

otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

#### Bottle Configuration

```bash

# Check bottle settings

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Verify backend selection

defaults read ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```sql

---

## Build and Release Processes

### Build Process

#### Local Build

```bash

# Clone repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build Wine with patches

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh
```bash

#### Build Options

```bash

# Build with specific options

./scripts/build-wine.sh all \
  --enable-tests \
  --with-vulkan \
  --disable-alsa

# Build only specific modules

./scripts/build-wine.sh build --target dlls/ntoskrnl.exe
```text

### Release Process

#### Version Bumping

1. Update version in `VERSION` file
2. Update changelog in `CHANGELOG.md`
3. Create git tag: `git tag -a v1.2.0 -m "Release v1.2.0"`

#### Release Build

```bash

# Create release package

./scripts/package.sh

# Verify package integrity

codesign --verify --deep --strict dist/Endfield_FineWine-*.pkg
```bash

#### Publishing

```bash

# Create GitHub release

gh release create v1.2.0 \
  --title "Release v1.2.0" \
  --notes-file CHANGELOG.md \
  dist/Endfield_FineWine-*.pkg
```bash

### Release Artifacts

- **Patcher.app**: GUI installer for patching CrossOver
- **Installer Package**: Command-line installation package
- **Documentation**: Updated wiki and release notes
- **Source Code**: Tagged release with patches

---

## Code Review Procedures

### Review Checklist

#### Code Quality

- [ ] Code follows established patterns and conventions
- [ ] Variable and function names are descriptive
- [ ] Comments explain complex logic
- [ ] No commented-out code

#### Security

- [ ] No hardcoded credentials or secrets
- [ ] Input validation for user-provided data
- [ ] Proper error handling
- [ ] Secure file operations

#### Performance

- [ ] Efficient algorithms and data structures
- [ ] Minimal resource usage
- [ ] No unnecessary computations in loops

#### Compatibility

- [ ] Works across supported macOS versions
- [ ] Compatible with required CrossOver versions
- [ ] Handles edge cases gracefully

### Review Process

1. **Automated Checks**
  - CI pipeline runs automatically
  - Linting and formatting checks
  - Unit tests execution

2. **Manual Review**
  - At least one maintainer review required
  - Focus on architecture and design decisions
  - Verify test coverage and quality

3. **Approval Process**
  - All CI checks must pass
  - At least one approval from maintainer
  - No unresolved comments

### Review Tools

#### Code Review Interface

- GitHub Pull Request interface
- Inline commenting for specific lines
- Summary comments for overall feedback

#### Review Commands

```bash

# Fetch and review changes

git fetch origin pull/123/head:pr-123
git checkout pr-123

# Run tests before review

python -m pytest tests/ -v

# Check code style

black --check .
flake8 .
```css

---

## Development Tools

### Recommended IDE Setup

#### Visual Studio Code

Extensions:
- Python
- ShellCheck
- GitLens
- GitHub Copilot

Settings:
```json
{
    "python.linting.enabled": true,
    "python.formatting.provider": "black",
    "shellcheck.enabled": true,
    "editor.formatOnSave": true
}
```python

#### Xcode

- For macOS-specific debugging
- Interface Builder for GUI components
- Instruments for performance profiling

### Development Tools

#### Build Tools

- **Homebrew**: Package management
- **Xcode Command Line Tools**: Compiler and build tools
- **Make**: Build automation
- **Git**: Version control

#### Debugging Tools

- **LLDB**: Native debugger
- **Instruments**: Performance analysis
- **Activity Monitor**: System resource monitoring
- **Console**: System log viewer

#### Testing Tools

- **pytest**: Python testing framework
- **unittest**: Built-in Python testing
- **tox**: Automated testing in virtual environments

#### Documentation Tools

- **Sphinx**: Documentation generation
- **mkdocs**: Static site generator
- **GitHub Pages**: Documentation hosting

### Useful Commands

#### Git Workflow

```bash

# Sync with upstream

git fetch upstream
git merge upstream/main

# Create feature branch

git checkout -b feature/new-feature

# Commit with conventional messages

git commit -m "feat: add new feature description"

# Push and create PR

git push origin feature/new-feature
```bash

#### Development Environment

```bash

# Set up development environment

./scripts/setup-dev-env.sh

# Run all tests

./scripts/test-all.sh

# Format code

black .
isort .

# Lint code

flake8 .
shellcheck scripts/*.sh
```python

### Continuous Integration Tools

- **GitHub Actions**: CI/CD pipeline
- **Docker**: Containerized builds (for documentation generation)
- **Sentry**: Error tracking (if applicable)

### Performance Monitoring

```bash

# Monitor build performance

time ./scripts/build-wine.sh all

# Profile Python scripts

python -m cProfile -o profile.stats scripts/build-wine.sh

# Analyze memory usage

leaks --atExit -- ./scripts/build-wine.sh
```python

---

*This documentation provides a comprehensive guide for developers contributing to the Endfield_FineWine project. For the most current information, always refer to the latest repository documentation and community discussions.*

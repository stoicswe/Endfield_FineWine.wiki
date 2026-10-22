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

- **Mac**: Apple Silicon (M-series) - Intel is not supported
- **macOS**: 15 (Sequoia) or newer (tested on macOS 27.0 / 26.5)
- **CrossOver**: Version 26.3 specifically
- **Disk Space**: ~5 GB for build tree
- **Build Time**: ~10 min on 10-core M4, longer on fewer cores

### Software Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config flex
```bash

### Rosetta 2 Setup

```bash

# Install Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license
```bash

### Cloning the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```python

---

## Coding Standards and Guidelines

### Python Code Standards

- Follow PEP 8 style guidelines
- Use meaningful variable and function names
- Include docstrings for all functions and classes
- Maintain consistent indentation (4 spaces)

### Shell Script Standards

- Use `#!/bin/bash` shebang
- Include error handling with `set -e` where appropriate
- Add comments explaining complex logic
- Use functions to organize code

### Example Python Style

```python
def build_wine_module(module_name: str) -> bool:
    """
    Build a specific Wine module.
    
    Args:
        module_name: Name of the module to build
        
    Returns:
        True if build successful, False otherwise
    """
    try:
        subprocess.run(
            ["make", f"dlls/{module_name}/all"],
            check=True
        )
        return True
    except subprocess.CalledProcessError:
        return False
```bash

### Example Shell Script Style

```bash

# !/bin/bash

set -e

# Function to check prerequisites

check_prerequisites() {
    local missing_deps=()
    
    for dep in bison mingw-w64 meson; do
        if ! command -v "$dep" &> /dev/null; then
            missing_deps+=("$dep")
        fi
    done
    
    if [ ${#missing_deps[@]} -ne 0 ]; then
        echo "Missing dependencies: ${missing_deps[*]}"
        exit 1
    fi
}
```bash

---

## Project Structure and Architecture

### Repository Structure

```text
Endfield_FineWine/
├── patches/                    # Wine patches
│   ├── stage1-macos/          # macOS-specific fixes
│   ├── stage2-dwproton/       # ACE anti-cheat patches
│   └── moltenvk/              # Vulkan-to-Metal layer patches
├── scripts/                   # Build and deployment scripts
│   ├── build-wine.sh         # Main build script
│   ├── swap-into-crossover.sh # Deploy patches to CrossOver
│   ├── create-bottle.sh      # Create game bottle
│   └── launch-endfield.sh    # Launch game with proper settings
├── patcher-app/               # GUI patcher application
├── docs/                      # Technical documentation
├── tests/                     # Test files
└── .github/                   # GitHub workflows and scripts
```text

### Architecture Overview

The project follows a three-stage architecture:

1. **Stage 1 - Protector Fix**: Fixes Rosetta 2 bugs that cause VMProtect/TenProtect to fail
2. **Stage 2 - ACE Patches**: Ports Linux dw-proton patches for anti-cheat compatibility
3. **Graphics Layer**: Integrates D3DMetal/DXMT for DirectX-to-Metal translation

### Key Components

#### Wine Patches

- `patches/stage1-macos/`: Fixes for Rosetta 2 signal handling
- `patches/stage2-dwproton/`: Anti-cheat compatibility patches
- `patches/moltenvk/`: Vulkan rendering improvements

#### Build System

- `scripts/build-wine.sh`: Compiles patched Wine from source
- `scripts/swap-into-crossover.sh`: Deploys patches to CrossOver bundle
- `scripts/create-bottle.sh`: Sets up Windows bottle with correct settings

---

## Testing Procedures

### Unit Tests

```bash

# Run Python unit tests

python -m pytest tests/

# Run specific test

python -m pytest tests/test-msync-waitall.py -v
```python

### Integration Tests

```bash

# Test Wine build

./scripts/build-wine.sh build

# Test patch application

./scripts/swap-into-crossover.sh --dry-run

# Test bottle creation

./scripts/create-bottle.sh --test
```text

### Manual Testing Checklist

1. ✅ Verify CrossOver version compatibility (26.3)
2. ✅ Test game launch with DirectX 11
3. ✅ Verify anti-cheat passes (no driver errors)
4. ✅ Check graphics rendering quality
5. ✅ Test performance with various settings
6. ✅ Validate save game persistence

### Test Matrix

| Component | Test Type | Frequency |
|-----------|-----------|-----------|
| Wine Build | Automated | Every commit |
| Patch Application | Automated | Every commit |
| Game Launch | Manual | Before releases |
| Graphics Rendering | Manual | Before releases |
| Performance | Manual | Before releases |

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build Workflow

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
      - name: Run tests
        run: python -m pytest tests/
```python

#### Nightly Build

```yaml

# .github/workflows/nightly.yml

name: Nightly
on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM UTC

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build and package
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: nightly-build
          path: CrossOver_Endfield_Patch.app
```yaml

#### Wiki Update

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki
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

### Release Process

1. Create git tag: `git tag -a v1.2.3 -m "Release version 1.2.3"`
2. Push tag: `git push origin v1.2.3`
3. CI automatically builds and creates GitHub Release
4. Update documentation with release notes

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Run tests: `python -m pytest tests/`
5. Commit changes: `git commit -m "Add feature description"`
6. Push to branch: `git push origin feature-name`
7. Create Pull Request

### Code Review Process

- All PRs require at least one approval
- Code must pass all CI checks
- Follow established coding standards
- Include tests for new functionality
- Update documentation as needed

### Commit Message Format

```javascript
<type>(<scope>): <subject>

<body>

<footer>
```yaml

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```yaml
feat(build): add support for CrossOver 27

- Update Wine build configuration
- Add new patch for Rosetta 2 fixes
- Update CI workflow for new version

Closes #123
```yaml

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver_Endfield_Patch is damaged"

```bash

# Solution: Re-sign the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: "ACE driver error 13"

```bash

# Check if patched modules are loaded

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

#### Issue: Black screen after game update

```bash

# Reset renderer to DirectX 11

# In Gryphline launcher: Launch → "Launch with DirectX 11"

# Or add flag: -force-d3d11

```bash

### Debug Logging

```bash

# Enable debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Capture detailed failure log

./scripts/01-capture-failure.sh

# Check specific Wine debug channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh
```bash

### Diagnostic Commands

```bash

# Check system resources

sysctl vm.swapusage
memory_pressure | tail -1

# Monitor GPU usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check game process threads

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Build and Release Processes

### Development Build

```bash

# Full development build

./scripts/build-wine.sh all

# Deploy to test location

./scripts/swap-into-crossover.sh --test

# Create test bottle

./scripts/create-bottle.sh --test
```bash

### Release Build

```bash

# 1. Update version in scripts

sed -i '' 's/VERSION=.*/VERSION=1.2.3/' scripts/build-wine.sh

# 2. Build release version

./scripts/build-wine.sh all

# 3. Package for distribution

./scripts/package.sh

# 4. Create GitHub release

git tag -a v1.2.3 -m "Release version 1.2.3"
git push origin v1.2.3
```text

### Version Numbering

Follow Semantic Versioning:
- MAJOR: Breaking changes
- MINOR: New features
- PATCH: Bug fixes

### Release Checklist

- [ ] Update CHANGELOG.md
- [ ] Verify all tests pass
- [ ] Test on target hardware
- [ ] Update documentation
- [ ] Create GitHub release
- [ ] Announce on Discord/Reddit

---

## Code Review Procedures

### Review Checklist

1. **Code Quality**
  - [ ] Follows coding standards
  - [ ] Proper error handling
  - [ ] Adequate comments
  - [ ] No code smells

2. **Functionality**
  - [ ] Solves the stated problem
  - [ ] Handles edge cases
  - [ ] Includes tests
  - [ ] Documentation updated

3. **Security**
  - [ ] No hardcoded credentials
  - [ ] Input validation
  - [ ] Proper permissions

4. **Performance**
  - [ ] Efficient algorithms
  - [ ] No unnecessary operations
  - [ ] Resource cleanup

### Review Process

1. Assign reviewer based on expertise
2. Reviewer checks all items in checklist
3. Author addresses feedback
4. Approval requires all checks pass
5. Merge by maintainer

---

## Development Tools

### Essential Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| [Homebrew](https://brew.sh) | Package management | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| [Xcode](https://developer.apple.com/xcode/) | IDE and tools | App Store |
| [Visual Studio Code](https://code.visualstudio.com/) | Code editor | `brew install --cask visual-studio-code` |
| [Git](https://git-scm.com/) | Version control | `brew install git` |

### Development Utilities

```bash

# Install additional development tools

brew install --cask github
brew install --cask docker
brew install --cask postman

# Python tools

pip3 install black flake8 pytest

# Shell enhancements

brew install tmux htop
```python

### Debugging Tools

- **Activity Monitor**: System performance monitoring
- **Console**: System logs and diagnostics
- **Instruments**: Performance analysis
- **LLDB**: Debugger for native code

### Recommended VS Code Extensions

- Python
- ShellCheck
- GitLens
- Docker
- Remote - SSH

---

*This documentation provides a comprehensive guide for developers contributing to Endfield_FineWine. Always refer to the latest project documentation and follow established community practices.*

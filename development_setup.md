# Endfield_FineWine — Development Documentation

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

## 1. Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Installation |
|-------------|-----------------|--------------|
| **macOS** | 15.0 (Sequoia) | System update |
| **Hardware** | Apple Silicon (M-series) | Required |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **CrossOver** | 26.3 | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |

### Installing Dependencies

```bash

# Install Homebrew dependencies

brew install bison flex pkg-config git make

# Install build dependencies for Wine

brew install mingw-w64 meson ninja

# Verify installation

bison --version  # Must be >= 3.0
```bash

### Cloning the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules if any

git submodule update --init --recursive
```bash

### Setting Up the Build Environment

```bash

# Set up environment variables

export PATH="/opt/homebrew/bin:$PATH"
export MACOSX_DEPLOYMENT_TARGET=15.0

# Verify Rosetta is available

arch -x86_64 uname -m  # Should output: i386
```python

---

## 2. Coding Standards and Guidelines

### Python Scripts

- **Style**: Follow [PEP 8](https://peps.python.org/pep-0008/)
- **Linting**: Use `flake8` for linting
- **Type hints**: Required for all function signatures
- **Documentation**: Docstrings for all modules and functions

```python

# Example: Good Python style

def apply_patches(source_dir: str, patch_dir: str) -> bool:
    """Apply all patches in patch_dir to source_dir.
    
    Args:
        source_dir: Path to the Wine source directory
        patch_dir: Path to the directory containing patches
        
    Returns:
        True if all patches applied successfully, False otherwise
    """

# Implementation here

```python

### Shell Scripts

- **Style**: Follow [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- **Error handling**: Use `set -euo pipefail`
- **Variables**: Use `UPPER_SNAKE_CASE` for environment variables
- **Functions**: Use `lower_snake_case` for function names

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example: Good shell script style

apply_patch() {
    local patch_file="$1"
    local source_dir="$2"
    
    git -C "$source_dir" apply "$patch_file" || {
        echo "Failed to apply patch: $patch_file" >&2
        return 1
    }
}
```bash

### Swift Code (Patcher App)

- **Style**: Follow [Swift API Design Guidelines](https://www.swift.org/documentation/swift/swift_api_design_guidelines/)
- **Documentation**: Use doc comments for all public APIs
- **Error handling**: Use Swift's `Result` type or `throw`

---

## 3. Project Structure and Architecture

### Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml          # CI build workflow
│   │   ├── nightly.yml        # Nightly builds
│   │   └── update-wiki.yml    # Wiki documentation generation
│   └── scripts/
│       ├── generate-wiki.py   # Wiki documentation generator
│       └── generate-release-notes.py  # Release notes generator
├── docs/
│   ├── project-information/   # Technical documentation
│   ├── mod-injection/         # Mod injection research
│   ├── installation.md        # Installation guide
│   ├── troubleshooting.md     # Troubleshooting guide
│   └── performance.md         # Performance documentation
├── patches/
│   ├── stage1-macos/          # macOS-specific Rosetta fixes
│   ├── stage2-dwproton/       # Anti-cheat patches from dw-proton
│   └── README.md              # Patch documentation
├── scripts/
│   ├── build-wine.sh          # Wine build script
│   ├── swap-into-crossover.sh # Deploy patches to CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch game script
│   ├── make-launcher-app.sh   # Create launcher app
│   └── 01-capture-failure.sh  # Failure capture script
├── patcher-app/
│   ├── Sources/               # Swift source code
│   ├── Tests/                 # Unit tests
│   └── build-app.sh           # Build script for patcher app
├── tests/
│   └── test-msync-waitall.py  # MSync waitall test
└── LICENSE                    # License file
```bash

### Architecture Overview

The project consists of three main components:

1. **Wine Patches**: Modifications to CrossOver's Wine to fix Rosetta 2 bugs and port anti-cheat patches from dw-proton
2. **Build Scripts**: Shell scripts that build, deploy, and configure the patched Wine
3. **Patcher App**: A GUI application (Swift) that automates the patching process

### Key Components

#### Wine Patches

- **Stage 1 (macOS-specific)**: Fixes for Rosetta 2 signal handling bugs
  - `0F 1F` NOP instruction fault handling
  - Privileged instruction (`mov cr3`) classification fix
  
- **Stage 2 (dw-proton)**: Anti-cheat compatibility patches
  - `ntoskrnl.exe` function backports
  - `KiUser*Dispatcher` int3 spoof
  - `NtDelayExecution` QPC timing fix

#### Build System

```bash

# Build process overview

./scripts/build-wine.sh all          # Build patched Wine
./scripts/swap-into-crossover.sh     # Deploy to CrossOver
./scripts/create-bottle.sh           # Create game bottle
```text

---

## 4. Testing Procedures

### Test Suite

The project includes automated tests located in `tests/`:

```bash

# Run all tests

python -m pytest tests/

# Run specific test

python tests/test-msync-waitall.py
```python

### Manual Testing Checklist

Before submitting changes, verify:

1. **Build Verification**
   ```bash

# Verify patches apply cleanly

   ./scripts/build-wine.sh apply
   
# Verify build succeeds

   ./scripts/build-wine.sh build
```bash

2. **Deployment Verification**
   ```bash

# Verify swap succeeds

   ./scripts/swap-into-crossover.sh
   
# Verify code signing

   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```javascript

3. **Functional Testing**
  - Launch the game through the patched CrossOver
  - Verify ACE anti-cheat initializes correctly
  - Verify graphics rendering works (DX11 mode)
  - Test with mods (if applicable)

### Test Coverage

| Component | Test Type | Coverage |
|-----------|-----------|----------|
| Build scripts | Integration | ✅ |
| Patch application | Unit | ✅ |
| Code signing | Integration | ✅ |
| MSync functionality | Unit | ✅ |
| Patcher app | Unit | ✅ |

---

## 5. CI/CD Pipeline

### GitHub Actions Workflows

The project uses three main workflows:

#### Build Workflow (`build.yml`)

```yaml

# Triggers on push to main and pull requests

# Builds Wine and runs tests

name: Build
on: [push, pull_request]
```yaml

#### Nightly Workflow (`nightly.yml`)

```yaml

# Runs nightly builds

# Creates nightly releases

name: Nightly
on:
  schedule:
    - cron: '0 0 * * *'
```yaml

#### Wiki Update Workflow (`update-wiki.yml`)

```yaml

# Updates documentation wiki

# Runs on documentation changes

name: Generate Wiki Documentation
```python

### CI Pipeline Stages

1. **Build Stage**
  - Install dependencies
  - Build patched Wine
  - Run unit tests

2. **Test Stage**
  - Verify patch application
  - Run integration tests
  - Validate code signing

3. **Release Stage** (on tagged commits)
  - Package release artifacts
  - Generate release notes
  - Publish to GitHub Releases

### Running CI Locally

```bash

# Install act for local CI testing

brew install act

# Run build workflow locally

act -j build

# Run with specific event

act push --event-path .github/workflows/build.yml
```yaml

---

## 6. Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Run tests: `python -m pytest tests/`
5. Commit with clear messages
6. Push to your fork
7. Open a Pull Request

### Branch Naming Convention

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Test improvements

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Example:
```html
fix(build): resolve Wine build failure on macOS 27

The build was failing due to missing bison dependency. Added
bison to the Homebrew dependencies list and updated the build
script to check for it before proceeding.

Fixes #123
```text

### Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Add changelog entry if applicable
4. Request review from maintainers
5. Address review feedback

### Code of Conduct

- Be respectful and constructive
- Provide clear explanations for changes
- Follow the existing code style
- Test your changes thoroughly

---

## 7. Debugging and Troubleshooting

### Common Issues

#### Build Failures

```bash

# Check bison version

bison --version

# If bison is too old, install via Homebrew

brew install bison
echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
```bash

#### Patch Application Failures

```bash

# Check if patches apply cleanly

./scripts/build-wine.sh apply --check

# If a patch fails, check the patch file

git apply --check patches/stage1-macos/0001-example.patch
```bash

#### Code Signing Issues

```bash

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# If verification fails, re-sign

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Debug Logging

```bash

# Capture full debug logs

DEBUG=1 ./scripts/launch-endfield.sh

# Capture specific Wine channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+ntoskrnl,+module,+loaddll" \
  --wait-children --cx-app "$TARGET"
```bash

### Troubleshooting Commands

```bash

# Check Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check bottle configuration

cat "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# List running Wine processes

ps aux | grep -i wine
```bash

---

## 8. Build and Release Processes

### Building from Source

```bash

# Full build process

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Build Wine
```yaml

### Creating a Release

Releases are created automatically through GitHub Actions:

1. Tag a commit: `git tag v1.2.3`
2. Push the tag: `git push origin v1.2.3`
3. The release workflow will:
  - Build all artifacts
  - Generate release notes
  - Create a GitHub Release

### Release Artifacts

Each release includes:

- `Endfield_FineWine-vX.Y.Z.zip` - Patched Wine modules
- `Arknights.Endfield.app.zip` - Launcher alias
- `FineWine_Patcher.app.zip` - GUI patcher application
- `patches.zip` - All patch files
- `CHANGELOG.md` - Release notes

### Versioning Scheme

The project follows [Semantic Versioning](https://semver.org/):

- `MAJOR` - Incompatible API changes
- `MINOR` - New functionality in a backward-compatible manner
- `PATCH` - Backward-compatible bug fixes

---

## 9. Code Review Procedures

### Review Checklist

Before approving a PR, reviewers should verify:

#### Code Quality

- [ ] Code follows project style guidelines
- [ ] No unnecessary complexity
- [ ] Proper error handling
- [ ] Adequate comments and documentation

#### Testing

- [ ] All existing tests pass
- [ ] New functionality is tested
- [ ] Edge cases are considered
- [ ] Manual testing performed (if applicable)

#### Security

- [ ] No hardcoded credentials
- [ ] Input validation present
- [ ] No unsafe operations

#### Compatibility

- [ ] Changes work on all supported macOS versions
- [ ] CrossOver version compatibility maintained
- [ ] No breaking changes to existing workflows

### Review Process

1. **Automated checks** run first (CI pipeline)
2. **Peer review** by at least one maintainer
3. **Testing** on reference hardware
4. **Merge** after approval and CI passes

### Review Tools

```bash

# Run linter locally

flake8 scripts/ tests/

# Run tests

python -m pytest tests/ -v

# Check code formatting

black --check scripts/ tests/
```python

---

## 10. Development Tools

### Essential Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Xcode** | IDE and build tools | App Store |
| **Homebrew** | Package manager | [brew.sh](https://brew.sh) |
| **Git** | Version control | `brew install git` |
| **Visual Studio Code** | Code editor | [code.visualstudio.com](https://code.visualstudio.com) |

### Recommended VS Code Extensions

```json
{
    "recommendations": [
        "ms-python.python",
        "ms-python.flake8",
        "ms-vscode.shell-format",
        "swiftlang.swift",
        "github.vscode-pull-request-github"
    ]
}
```python

### Useful Commands

```bash

# Format Python code

black scripts/ tests/

# Lint Python code

flake8 scripts/ tests/

# Run tests with coverage

python -m pytest tests/ --cov=scripts/

# Generate documentation

python .github/scripts/generate-wiki.py
```python

### Debugging Tools

| Tool | Purpose |
|------|---------|
| **Wine Debugger** | Debug Wine applications |
| **macOS Console** | View system logs |
| **Activity Monitor** | Monitor process resources |
| **Terminal** | Run build and test commands |

### Performance Monitoring

```bash

# Monitor system resources

top -o mem

# Monitor swap usage

sysctl vm.swapusage

# Monitor memory pressure

memory_pressure

# Monitor GPU usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```text

---

## Additional Resources

- [Project README](../README.md)
- [Installation Guide](installation.md)
- [Troubleshooting Guide](troubleshooting.md)
- [Technical Documentation](technical.md)
- [Performance Guide](performance.md)

### External Links

- [CrossOver](https://www.codeweavers.com/crossover)
- [WineHQ](https://www.winehq.org/)
- [dw-proton](https://dawn.wine/)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [DXMT](https://github.com/3Shain/dxmt)

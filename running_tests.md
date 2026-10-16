# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Build and Release Processes](#build-and-release-processes)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project consists of:

- **Wine patches** for Rosetta 2 compatibility and ACE anti-cheat support
- **Build scripts** for compiling patched Wine and deploying it into CrossOver
- **GUI patcher application** (SwiftUI) for end-user deployment
- **Documentation** covering the technical architecture and user guides

### Key Components

| Component | Language/Technology | Purpose |
|-----------|-------------------|---------|
| Wine patches | C (Wine source) | Rosetta 2 fixes, ACE anti-cheat patches |
| Build scripts | Bash | Compile and deploy patched Wine |
| Patcher app | Swift/SwiftUI | GUI for end-user deployment |
| Wiki generator | Python | Generate documentation from source |
| Release notes | Python | Generate changelog from commits |
| Tests | Python | Validate MSync wait-all behavior |

---

## Development Environment Setup

### Prerequisites

#### Hardware Requirements

- **Mac**: Apple Silicon (M-series) — Intel is not supported
- **macOS**: 15 (Sequoia) or newer (tested on 27.0 / 26.5)
- **Disk Space**: ~5 GB for the build tree
- **Memory**: 16 GB minimum (24 GB+ recommended)

#### Software Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required tools

brew install bison mingw-w64 meson pkg-config git make
```bash

#### CrossOver Installation

- **CrossOver 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover)
- Required for building and testing the patched Wine

#### Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Environment Variables

The build system uses several environment variables for configuration:

```bash

# CrossOver installation path (default: /Applications/CrossOver.app)

export CX_APP="/Applications/CrossOver.app"

# GPTK directory (optional, for D3DMetal upgrades)

export GPTK_DIR="/Volumes/Game Porting Toolkit/redist/lib/external"

# Build directory

export BUILD_ROOT="$PWD/build"

# Destination for patched CrossOver

export DEST_APP="/Applications/CrossOver_Endfield_Patch.app"
```bash

### Setting Up the Development Environment

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install Python dependencies (for scripts and tests)

pip3 install -r requirements.txt

# Verify the build environment

./scripts/build-wine.sh deps
```python

---

## Project Structure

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
├── patches/
│   ├── stage1-macos/          # macOS-specific Rosetta 2 fixes
│   ├── stage2-dwproton/       # Anti-cheat patches from dw-proton
│   └── README.md              # Patch documentation and licensing
├── scripts/
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy patches into CrossOver
│   ├── create-bottle.sh       # Create CrossOver bottle
│   ├── launch-endfield.sh     # Launch the game
│   ├── make-launcher-app.sh   # Create double-clickable launcher
│   ├── 01-capture-failure.sh  # Capture failure logs
│   └── README.md              # Script documentation
├── patcher-app/
│   ├── Sources/FineWinePatcher/  # SwiftUI application
│   ├── Tests/FineWinePatcherTests/  # App tests
│   └── README.md              # Patcher app documentation
├── tests/
│   └── test-msync-waitall.py  # MSync wait-all test
├── docs/
│   ├── installation.md        # Installation guide
│   ├── troubleshooting.md     # Troubleshooting guide
│   ├── technical.md           # Technical architecture
│   ├── performance.md         # Performance documentation
│   ├── project-information/   # Research and implementation docs
│   └── mod-injection/         # Mod injection research
├── LICENSE                    # MIT license for scripts/docs
└── README.md                  # Project overview
```text

### Key Directories

#### `patches/`

Contains all Wine patches organized by stage:
- **stage1-macos/**: Rosetta 2 signal handling fixes (NOP skipping, privileged instruction handling)
- **stage2-dwproton/**: Anti-cheat patches ported from dw-proton (ntoskrnl backports, int3 spoof, QPC timing)

#### `scripts/`

Bash scripts for the complete build and deployment workflow:
- `build-wine.sh`: Fetches, patches, configures, and builds Wine
- `swap-into-crossover.sh`: Deploys patched modules into CrossOver
- `create-bottle.sh`: Creates the game bottle with proper settings
- `launch-endfield.sh`: Launches the game with proper arguments

#### `patcher-app/`

SwiftUI application providing a GUI for end-users:
- Built with Swift Package Manager
- Mirrors the shell script workflow
- Handles code signing and bundle management

#### `docs/`

Comprehensive documentation including:
- User guides (installation, troubleshooting)
- Technical deep-dives (architecture, patches)
- Research documents (milestone reports, experiments)

---

## Coding Standards and Guidelines

### Shell Scripts

1. **Use `set -euo pipefail`** at the top of every script for robust error handling
2. **Quote all variables** to prevent word splitting and glob expansion
3. **Use descriptive variable names** with clear prefixes:
   ```bash

# Good

   CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
   WINE_BUILD_DIR="$BUILD_ROOT/wine-build64"
   
# Avoid

   x="/path/to/something"
```python
4. **Document complex logic** with comments explaining the "why"
5. **Use functions** to organize code and improve readability
6. **Validate inputs** at the beginning of scripts

### Python Scripts

1. **Follow PEP 8** style guide
2. **Use type hints** for function signatures
3. **Include docstrings** for all functions and modules
4. **Handle errors gracefully** with try/except blocks
5. **Use `pathlib`** for path operations instead of `os.path`

### Swift Code (Patcher App)

1. **Follow Swift API Design Guidelines**
2. **Use SwiftUI conventions** for UI code
3. **Separate business logic** from UI code
4. **Use meaningful names** for types and functions

### Patch Files

1. **Keep patches minimal** — only change what's necessary
2. **Include clear commit messages** explaining the purpose
3. **Reference upstream sources** when porting patches
4. **Test patches apply cleanly** before committing

---

## Testing Procedures

### Test Suite

The project includes tests for critical functionality:

```bash

# Run all tests

python3 -m pytest tests/

# Run specific test

python3 tests/test-msync-waitall.py
```python

### Test: MSync Wait-All Behavior

The `test-msync-waitall.py` test validates that the MSync implementation correctly handles wait-all operations, which is critical for the game's timing-sensitive anti-cheat checks.

```python

# Example test structure

def test_msync_wait_all_handles_multiple_objects():
    """Verify MSync can wait on multiple objects simultaneously."""

# Setup

    objects = create_test_objects(count=5)
    
# Execute

    result = msync_wait_all(objects, timeout=1000)
    
# Assert

    assert result == WAIT_OBJECT_0
```bash

### Manual Testing Procedures

#### Build Verification

```bash

# 1. Build Wine

./scripts/build-wine.sh all

# 2. Verify build output

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

# 3. Deploy to CrossOver

./scripts/swap-into-crossover.sh

# 4. Verify deployment

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### Game Launch Testing

```bash

# 1. Create bottle

./scripts/create-bottle.sh

# 2. Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# 3. Verify ACE loads correctly

# Check logs for: "ACE-BASE.sys" loaded, no "driver error 13"

```python

### CI Testing

The CI pipeline runs automated tests on every push:

```yaml

# .github/workflows/build.yml

name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: python3 -m pytest tests/
      - name: Build Wine
        run: ./scripts/build-wine.sh all
```python

---

## CI/CD Pipeline

### Workflows

The project uses GitHub Actions for continuous integration and deployment:

#### 1. Build Workflow (`build.yml`)

- **Trigger**: Push to main branch, pull requests
- **Actions**:
  - Install dependencies
  - Run test suite
  - Build patched Wine
  - Verify build artifacts
  - Code sign and verify

#### 2. Nightly Workflow (`nightly.yml`)

- **Trigger**: Daily at 2 AM UTC
- **Actions**:
  - Build from latest source
  - Run extended tests
  - Generate nightly release artifacts
  - Upload to GitHub Releases

#### 3. Wiki Update Workflow (`update-wiki.yml`)

- **Trigger**: Push to main branch
- **Actions**:
  - Generate wiki documentation from source
  - Update GitHub wiki pages

### CI Configuration

```yaml

# Example CI configuration

name: Build
on: [push, pull_request]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config
          softwareupdate --install-rosetta --agree-to-license
      
      - name: Run tests
        run: python3 -m pytest tests/
      
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      
      - name: Verify build
        run: |
          test -f build/wine-build64/dlls/ntdll/ntdll.so
          test -f build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
```text

### Release Process

1. **Tag creation**: Create a git tag for the release
2. **CI build**: The nightly workflow builds the release artifacts
3. **Manual verification**: Verify the build works on test hardware
4. **Release publication**: Publish to GitHub Releases with changelog

---

## Build and Release Processes

### Building Wine

The build process is managed by `scripts/build-wine.sh`:

```bash

# Full build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install Homebrew dependencies
./scripts/build-wine.sh fetch     # Download CrossOver Wine source
./scripts/build-wine.sh apply     # Apply all patches
./scripts/build-wine.sh configure # Configure the build
./scripts/build-wine.sh build     # Compile Wine
```bash

### Build Configuration

The build uses these key configuration options:

```bash

# 64-bit only build (no win32on64 needed for Endfield)

./configure --enable-win64 \
    --with-vulkan \
    --disable-tests \
    --without-alsa --without-capi --without-dbus \
    --without-inotify --without-oss --without-pulse \
    --without-udev --without-usb --without-v4l2 \
    --without-gsm --without-quicktime --without-x
```bash

### Deploying to CrossOver

```bash

# Deploy patches into CrossOver

./scripts/swap-into-crossover.sh

# With GPTK4 support

GPTK_DIR="/path/to/gptk/external" ./scripts/swap-into-crossover.sh

# Verify deployment

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Creating the Bottle

```bash

# Create the game bottle with proper settings

./scripts/create-bottle.sh

# With custom settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Release Packaging

Releases are packaged using the patcher app:

```bash

# Build the patcher app

cd patcher-app
swift build -c release

# The app bundles:

# - Patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)

# - MoltenVK (Apache-2.0)

# - Launcher scripts

```text

---

## Code Review Procedures

### Pull Request Process

1. **Create a pull request** with a clear description of changes
2. **Link to relevant issues** in the PR description
3. **Ensure CI passes** — all workflows must succeed
4. **Request review** from project maintainers
5. **Address feedback** promptly

### Review Checklist

#### For Code Changes

- [ ] Code follows project style guidelines
- [ ] Tests are included or updated
- [ ] Documentation is updated
- [ ] Changes are minimal and focused
- [ ] Error handling is appropriate
- [ ] Security implications considered

#### For Patch Files

- [ ] Patches apply cleanly to the target Wine version
- [ ] Patches are minimal and well-documented
- [ ] Upstream sources are properly credited
- [ ] Licensing is correct (LGPL for Wine patches)

#### For Scripts

- [ ] Scripts handle errors gracefully (`set -euo pipefail`)
- [ ] Variables are properly quoted
- [ ] Scripts are idempotent where possible
- [ ] Documentation is included

### Review Standards

- **At least one approval** from a maintainer is required
- **Security-sensitive changes** require additional review
- **Large changes** should be broken into smaller PRs
- **Breaking changes** must be clearly documented

---

## Debugging and Troubleshooting

### Common Build Issues

#### Missing Dependencies

```bash

# Error: "bison: command not found"

brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"

# Error: "mingw-w64 not found"

brew install mingw-w64
```bash

#### Code Signing Issues

```bash

# "CrossOver_Endfield_Patch is damaged"

# Click Cancel (not Move to Trash), then:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### Build Failures

```bash

# Clean build

rm -rf build/
./scripts/build-wine.sh all

# Build with verbose output

./scripts/build-wine.sh build VERBOSE=1
```bash

### Debugging the Game

#### Capturing Logs

```bash

# Light debug logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+ntoskrnl,+module,+loaddll" \
  --wait-children --cx-app "$TARGET"
```bash

#### Common Game Issues

| Issue | Solution |
|-------|----------|
| White/blank screen | Ensure game is set to DirectX 11 mode (`-force-d3d11`) |
| ACE driver error 13 | Verify patched modules are loaded correctly |
| Launcher crashes | Use `Arknights Endfield.app` instead of CrossOver GUI |
| Black screen with DLSS | Use TAAU or FSR3 with stock DXMT 0.80 |

### Debugging Tools

#### Wine Debug Channels

```bash

# Useful debug channels

+ntoskrnl    # Kernel emulation
+module      # Module loading
+loaddll     # DLL loading
+seh         # Exception handling
+process     # Process management
+virtual     # Memory management
```bash

#### macOS Tools

```bash

# Monitor system resources

memory_pressure
vm_stat
sysctl vm.swapusage

# Monitor GPU

ioreg -r -d 1 -w 0 -c IOAccelerator

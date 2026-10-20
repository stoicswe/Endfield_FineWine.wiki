# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project addresses three main challenges:
1. VMProtect/TenProtect anti-tamper detection
2. ACE (Anti-Cheat Expert) anti-cheat execution
3. Graphics translation from DirectX to Metal

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting](#debugging-and-troubleshooting)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools](#development-tools)

---

## Development Environment Setup

### Prerequisites

#### System Requirements

```bash

# macOS

- macOS 15 (Sequoia) or newer (tested on 27.0)
- Apple Silicon (M-series) - Intel not supported
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- Xcode Command Line Tools (`xcode-select --install`)

# Development Tools

- Git (latest)
- Homebrew (`brew.sh`)
- Python 3.9+
- Node.js (for patcher app)
- Rust (for some patches)
```python

#### Installation Steps

```bash

# Clone the repository

git clone <repository-url> Endfield_FineWine
cd Endfield_FineWine

# Install Homebrew dependencies

brew install git python3 node@18 rust

# Install project dependencies

pip3 install -r requirements.txt
npm install --prefix patcher-app
```python

### Environment Configuration

#### Environment Variables

Create a `.env` file in the project root:

```bash

# Development environment

export CROSSOVER_VERSION="26.3"
export WINE_ARCH="x86_64"
export MACOS_DEPLOYMENT_TARGET="15.0"
export BUILD_ROOT="$PWD/build"
export INSTALL_ROOT="$PWD/install"

# For patcher app

export NODE_ENV="development"
export ELECTRON_DISABLE_SECURITY_WARNINGS="1"
```bash

#### Shell Configuration

Add to `~/.zshrc` or `~/.bash_profile`:

```bash

# Add project to PATH

export PATH="$PATH:$PWD/scripts"
export PATH="$PATH:$PWD/patcher-app/bin"

# Rosetta 2 environment

export ROSETTA_ADVERTISE_AVX=1
```python

---

## Coding Standards and Guidelines

### Python Standards

#### Code Style

- **Line length**: 88 characters (Black default)
- **Indentation**: 4 spaces
- **Imports**: Use isort ordering
- **Docstrings**: Google style with type hints

#### Example

```python
def process_ace_patches(
    patch_dir: str,
    output_dir: str,
    verbose: bool = False
) -> dict[str, Any]:
    """
    Process ACE patches for macOS compatibility.
    
    Args:
        patch_dir: Directory containing ACE patches
        output_dir: Output directory for processed patches
        verbose: Enable verbose logging
        
    Returns:
        Dictionary with processing statistics
        
    Raises:
        FileNotFoundError: If patch directory doesn't exist
        PermissionError: If output directory is not writable
    """

# Implementation

```bash

### Shell Script Standards

#### Script Structure

```bash

# !/usr/bin/env bash

# Configuration

set -euo pipefail
IFS=$'\n\t'

# Constants

readonly SCRIPT_NAME="$(basename "${BASH_SOURCE[0]}")"
readonly LOG_FILE="${LOG_FILE:-/tmp/${SCRIPT_NAME}.log}"

# Functions

log() {
    local level="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$level] $*" | tee -a "$LOG_FILE"
}

error_exit() {
    log "ERROR" "$*"
    exit 1
}

# Main execution

main() {

# Script logic

}

# Execute main function

main "$@"
```javascript

### Swift Standards (Patcher App)

#### Code Style

- Use SwiftLint for linting
- Follow Swift naming conventions (camelCase for variables/functions, PascalCase for types)
- Use proper access control (private, fileprivate, internal, public)

#### Example

```swift
class PatcherEngine {
    private let configuration: Configuration
    internal var state: EngineState
    
    func applyPatches(source: URL, destination: URL) async throws {
        log.info("Applying patches from \(source.path) to \(destination.path)")
        
        do {
            try validateSource(source)
            try createDestination(destination)
            try copyAndApplyPatches(source: source, destination: destination)
            try reSealBundle(destination)
            log.success("Patches applied successfully")
        } catch {
            log.error("Failed to apply patches: \(error)")
            throw PatchError.applicationFailed(error)
        }
    }
    
    private func validateSource(_ source: URL) throws {
        guard source.exists && source.isDirectory else {
            throw PatchError.invalidSource
        }
    }
}
```text

---

## Project Structure and Architecture

### Directory Structure

```text
Endfield_FineWine/
├── scripts/                    # Build and deployment scripts
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy into CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch game with DX11
│   └── ...                    # Other utilities
│
├── patches/                    # Wine patches (LGPL)
│   ├── stage1-macos/          # Rosetta 2 fixes
│   ├── stage2-dwproton/       # ACE patches
│   └── ...                    # Other patches
│
├── patcher-app/                # GUI patcher (MIT)
│   ├── Sources/
│   ├── Tests/
│   └── Package.swift
│
├── docs/                       # Documentation (MIT)
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   └── ...                    # Other docs
│
├── .github/                    # GitHub workflows
│   ├── workflows/
│   │   ├── build.yml
│   │   ├── nightly.yml
│   │   └── update-wiki.yml
│   └── scripts/                # GitHub Actions scripts
│
├── tests/                      # Test suite
│   ├── test-msync-waitall.py
│   └── ...                    # Other tests
│
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
└── ...                        # Other config files
```javascript

### Architecture Overview

#### Core Components

1. **Patched Wine Modules**
  - `ntdll.so`: Rosetta 2 signal handling fixes
  - `kernel32.dll`: ACE dispatcher spoofing
  - `ntoskrnl.exe`: 17 NT kernel function backports

2. **Graphics Backend System**
  - D3DMetal (Apple's Game Porting Toolkit)
  - DXMT (DirectX to Metal translation)
  - DXVK + MoltenVK (Vulkan path)

3. **Anti-Cheat System**
  - VMProtect/TenProtect exception handling
  - ACE kernel driver compatibility
  - Timing synchronization (QPC)

4. **Build System**
  - Custom Wine build with surgical module replacement
  - Code signing and SIP handling
  - Bottle creation and game installation

### Key Design Decisions

#### Surgical Module Replacement

Instead of rebuilding the entire CrossOver app, the project swaps only three core Wine modules:
- Maintains compatibility with CodeWeavers' proprietary components
- Reduces build complexity and risk
- Preserves all other CrossOver functionality

#### Rosetta 2 Compatibility

Two novel Rosetta 2 bug fixes:
1. Multi-byte NOP (`0F 1F`) exception handling
2. Privileged instruction (`mov cr3`) classification

#### Graphics Translation Strategy

- Primary path: DXMT with `-force-d3d11` flag
- Alternative: D3DMetal with GPTK4 for best performance
- Experimental: Vulkan via MoltenVK

---

## Testing Procedures

### Test Suite Structure

#### Unit Tests

```bash

# Run Python unit tests

pytest tests/

# Run Swift unit tests

swift test --package-path patcher-app
```bash

#### Integration Tests

```bash

# Test build process

./scripts/build-wine.sh --test

# Test module swap

./scripts/swap-into-crossover.sh --test

# Test bottle creation

./scripts/create-bottle.sh --test
```python

### Test Coverage

#### Python Tests

- Test ACE patch application
- Test module swapping logic
- Test bottle configuration
- Test graphics backend selection

#### Swift Tests (Patcher App)

- Test patch validation
- Test code signing
- Test bundle sealing
- Test error handling

### Test Execution

#### Local Testing

```bash

# Install test dependencies

pip3 install pytest pytest-asyncio
swift package resolve --skip-plugin-update

# Run all tests

pytest tests/ -v
swift test --package-path patcher-app -v
```yaml

#### CI Testing

```yaml

# .github/workflows/test.yml

name: Test Suite
on: [push, pull_request]

jobs:
  test:
    runs-on: macos-latest
    strategy:
      matrix:
        python-version: [3.9, 3.10, 3.11]
    
    steps:
    - uses: actions/checkout@v3
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Install dependencies
      run: |
        pip3 install -r requirements.txt
        pip3 install pytest pytest-asyncio
    
    - name: Run Python tests
      run: pytest tests/ -v
    
    - name: Run Swift tests
      run: |
        cd patcher-app
        swift test --package-path Sources
```python

---

## CI/CD Pipeline

### Workflow Overview

#### Build Pipeline

```yaml

# .github/workflows/build.yml

name: Build Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # Nightly builds

jobs:
  build:
    runs-on: macos-latest
    strategy:
      matrix:
        include:
          - os: macos-latest
            target: x86_64
          - os: macos-14
            target: arm64
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up environment
      run: |
        export CROSSOVER_VERSION="26.3"
        export WINE_ARCH="x86_64"
        export MACOS_DEPLOYMENT_TARGET="15.0"
    
    - name: Build Wine
      run: |
        ./scripts/build-wine.sh all
      timeout-minutes: 120
    
    - name: Test build
      run: |
        ./scripts/build-wine.sh --test
    
    - name: Upload artifacts
      uses: actions/upload-artifact@v3
      with:
        name: wine-build-${{ matrix.target }}
        path: build/
```python

#### Nightly Pipeline

```yaml

# .github/workflows/nightly.yml

name: Nightly Builds
on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM UTC

jobs:
  nightly-build:
    runs-on: macos-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Build with latest dependencies
      run: |
        ./scripts/build-wine.sh all --nightly
    
    - name: Deploy to staging
      run: |
        ./scripts/deploy.sh staging
    
    - name: Run integration tests
      run: |
        ./scripts/test.sh integration
```python

#### Documentation Pipeline

```yaml

# .github/workflows/update-wiki.yml

name: Generate Wiki Documentation
on:
  push:
    branches: [main]
  schedule:
    - cron: '0 1 * * *'  # Daily at 1 AM

jobs:
  generate-docs:
    runs-on: macos-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Generate documentation
      run: |
        ./scripts/generate-docs.sh
    
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: docs/
```bash

---

## Contribution Guidelines

### Contribution Process

#### Step 1: Fork and Clone

```bash

# Fork the repository

# Clone with depth for faster initial checkout

git clone --depth 1 https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Create Feature Branch

```bash

# Create and switch to feature branch

git checkout -b feature/your-feature-name
```python

#### Step 3: Install Dependencies

```bash

# Install project dependencies

pip3 install -r requirements.txt
brew install dependencies-listed-in-README
```python

#### Step 4: Make Changes

Follow the coding standards and guidelines outlined above.

#### Step 5: Test Changes

```bash

# Run tests

pytest tests/
swift test --package-path patcher-app
```bash

#### Step 6: Commit Changes

```bash

# Stage changes

git add .

# Commit with descriptive message

git commit -m "feat: add your feature description

Co-authored-by: your-github-username <your-email@example.com>"
```bash

#### Step 7: Push and Create Pull Request

```bash

# Push to feature branch

git push origin feature/your-feature-name

# Create pull request

# Follow GitHub's PR template

```html

### Commit Message Guidelines

#### Conventional Commits Format

```html
<type>[optional scope]: <description>

[optional body]

[optional footer]
```html

#### Commit Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks
- `ci`: CI/CD changes

#### Examples

```bash
git commit -m "feat: add Rosetta 2 NOP handling for VMProtect"
git commit -m "fix: resolve ACE driver error 13 on macOS"
git commit -m "docs: update installation instructions for macOS 15"
git commit -m "style: format Python code with Black"
git commit -m "test: add unit tests for patch application logic"
```python

### Pull Request Guidelines

#### PR Description Template

```markdown

## Summary

Brief description of changes (1-2 sentences)

## What This Changes

- List of modified files
- Key functionality changes
- Testing performed

## Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing performed
- [ ] Performance impact assessed

## Breaking Changes

- None
- List any breaking changes if applicable

## Related Issues

- Closes #123
- Related to #456
```text

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Install correct version

brew install --cask crossover  # Or download from codeweavers.com
```bash

#### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
```bash

# Re-seal the bundle

cd /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements .
codesign --verify --deep --strict .
```bash

#### Issue 3: ACE "driver error 13"

**Solution:**
```bash

# Verify patched modules are loaded

WINEDEBUG=+ntoskrnl,+module ./scripts/launch-endfield.sh

# Check if ntdll.so has rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/.../ntdll.so | grep -A5 LC_RPATH
```bash

### Debugging Scripts

#### Debug Logging Script

```bash

# !/bin/bash

# debug-endfield.sh

set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOG_DIR="$SCRIPT_DIR/logs"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
LOG_FILE="$LOG_DIR/endfield_debug_$TIMESTAMP.log"

mkdir -p "$LOG_DIR"

# Function to log messages

log() {
    local level="$1"
    shift
    echo "[$TIMESTAMP] [$level] $*" | tee -a "$LOG_FILE"
}

# Function to capture system state

capture_system_state() {
    log "INFO" "=== System State Capture ==="
    
# macOS version

    sw_vers
    
# Hardware info

    sysctl -n machdep.cpu.brand_string
    sysctl -n hw.ncpu
    
# Memory info

    vm_stat
    sysctl vm.swapusage
    
# CrossOver info

    if [ -d "/Applications/CrossOver.app" ]; then
        defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
    fi
    
# Wine info

    if command -v wine &> /dev/null; then
        wine --version
    fi
}

# Function to capture game logs

capture_game_logs() {
    local bottle_name="$1"
    local game_dir="$HOME/Library/Application Support/CrossOver/Bottles/$bottle_name/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield"
    
    log "INFO" "=== Game Logs Capture ==

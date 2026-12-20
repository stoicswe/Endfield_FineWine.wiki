# FineWine Development Documentation

## Project Overview

FineWine is a compatibility layer for running Windows games on Apple Silicon Macs. The project consists of two main components:

- **FineWine (standalone)**: A menu bar app with its own Wine runtime built from this repository
- **FineWine Patcher**: Patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS

### Quick Facts

- **Project Name**: FineWine
- **Primary Goal**: Run Windows games (specifically Arknights: Endfield) on Apple Silicon Macs
- **Has Tests**: True
- **Has CI/CD**: True
- **Code Structure**: Python scripts, test files, and extensive documentation
- **Dependencies**: Project-specific, managed through build scripts
- **Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Development Environment Setup

### Prerequisites

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2

# Install Xcode Command Line Tools

xcode-select --install

# Set up environment variables (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Build Scripts

The project provides several build scripts:

```bash

# Build CrossOver Wine from source

./scripts/build-wine.sh all

# Build FineWine runtime

./scripts/build-finewine-runtime.sh package

# Build DXMT (Direct3D 11 → Metal)

./scripts/build-dxmt.sh

# Build KosmicKrisp (Vulkan driver)

./scripts/build-kosmickrisp.sh all

# Build MoltenVK

./scripts/build-moltenvk.sh
```text

### Development Environment

- **Primary Platform**: Apple Silicon Mac (M-series chips)
- **OS Requirements**: macOS 15 (Sequoia) or newer for patched CrossOver, macOS 26 or newer for FineWine standalone
- **Architecture**: Apple Silicon (arm64) with Rosetta 2 for x86_64 Wine builds
- **Toolchain**: Homebrew packages, Xcode CLT clang, `gcenx/wine/cx-llvm` bottle or self-compiled LLVM

---

## Coding Standards and Guidelines

### General Conventions

1. **Commenting**: All code changes must include clear comments explaining the purpose and mechanism
2. **Naming Conventions**:
  - Shell scripts: `snake_case`
  - Swift files: `PascalCase` for types, `camelCase` for variables
  - C/C++: `snake_case` for functions, `camelCase` for variables
  - JSON/YAML: Lowercase with underscores

3. **Error Handling**:
  - Use `set -e` in shell scripts for fail-fast behavior
  - Provide meaningful error messages
  - Never silently ignore failures

4. **Documentation Requirements**:
  - All new patches must include documentation in `patches/README.md`
  - Scripts must have usage information via `--help` flag
  - Runtime changes must update `runtime.json` format version when applicable

5. **Code Quality**:
  - Run `scripts/test-finewine-runtime.sh` to verify changes
  - Ensure all builds compile cleanly with no warnings
  - Maintain backward compatibility where possible

### Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail

# Usage information

usage() {
    echo "Usage: $0 [options]"
    echo ""
    echo "Options:"
    echo "  --help    Show this help message"
    echo "  --verbose Enable verbose output"
    exit 1
}

# Parse arguments

while [[ $# -gt 0 ]]; do
    case "$1" in
        --help|-h) usage ;;
        --verbose) VERBOSE=1 ;;
        *) echo "Unknown option: $1" ; usage ;;
    esac
    shift
done
```bash

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/                    # GitHub Actions workflows
├── docs/                       # User documentation
├── patches/                    # Wine patches and modifications
├── scripts/                    # Build, deploy, and test scripts
├── test/                       # Test programs and utilities
├── patcher-app/                # FineWine Patcher GUI application
├── finewine-app/               # FineWine standalone app source
├── project-information/        # Engineering notes and research
└── README.md                   # Project overview and quick starts
```text

### Key Component Directories

#### `scripts/` - Build and Deploy Scripts

| Script | Purpose |
|--------|---------|
| `build-wine.sh` | Build CrossOver Wine from source |
| `swap-into-crossover.sh` | Deploy patched modules into CrossOver copy |
| `create-bottle.sh` | Create Wine bottle for game installation |
| `launch-endfield.sh` | Launch Arknights: Endfield |
| `notproton-register.sh` | Register FineWine with NotProton |
| `capture-failure.sh` | Capture failure logs for debugging |

#### `patches/` - Wine Modifications

- `stage1-macos/` - Rosetta 2 signal fixes
- `stage2-dwproton/` - ACE anti-cheat patches
- `dxmt/` - Direct3D 11 → Metal translation layer
- `moltenvk/` - Vulkan → Metal translation
- `kosmickrisp/` - Second Vulkan driver
- `ARM/` - ARM64 Wine patches

#### `project-information/` - Engineering Notes

Numbered notes (00-61) documenting the development history, research, and fixes in order of work performed.

#### `patcher-app/` - FineWine Patcher GUI

- `PatcherEngine.swift` - Core patching logic
- `ModChain.swift` - Mod framework support
- `ContentView.swift` - Main UI window

#### `finewine-app/` - FineWine Standalone App

- `Sources/FineWineCore/` - Core runtime and prefix management
- `Sources/FineWine/` - Application logic
- `Tests/` - Unit and integration tests

### Architecture Overview

FineWine uses a layered architecture:

```text
┌─────────────────────────────────────────────────────────────┐
│                    macOS Application Layer                    │
│  FineWine.app / CrossOver_Endfield_Patch.app                 │
├─────────────────────────────────────────────────────────────┤
│                 Wine Runtime Layer                            │
│  - FEX (x64 emulation/translation)                          │
│  - DXMT (D3D11 → Metal)                                     │
│  - MoltenVK / KosmicKrisp (Vulkan → Metal)                  │
│  - D3DMetal (DirectX → Metal)                               │
├─────────────────────────────────────────────────────────────┤
│                 Windows API Emulation                         │
│  - ntdll.so (system calls, signals)                         │
│  - kernel32.dll (Windows APIs)                              │
│  - ntoskrnl.exe (kernel emulation)                          │
│  - winemac.drv (macOS integration)                          │
├─────────────────────────────────────────────────────────────┤
│                 Windows Games                                 │
│  - Arknights: Endfield                                      │
│  - Other Windows programs                                   │
└─────────────────────────────────────────────────────────────┘
```yaml

### Key Design Decisions

1. **64-bit-only Wine build**: Arknights: Endfield is 64-bit only, so the build uses standard toolchain without `win32on64` compiler
2. **Minimal Wine build**: Only swapped modules are used; CrossOver provides remaining libraries
3. **Rosetta 2 signal fixes**: Two critical fixes for how Rosetta 2 handles x86_64 instructions
4. **Module swapping**: Instead of rebuilding entire CrossOver, only changed modules are swapped
5. **Per-bottle configuration**: Each game prefix has its own configuration via `cxbottle.conf`

---

## Testing Procedures

### Test Suite

The project includes comprehensive testing via `scripts/test-finewine-runtime.sh`:

```bash

# Run the full test suite

./scripts/test-finewine-runtime.sh
```javascript

### Test Categories

1. **Microbenchmarks**: Performance measurements of FEX, Wine, and D3D layers
2. **Functional Tests**: Verify specific features work correctly
3. **Integration Tests**: End-to-end testing with actual games
4. **Regression Tests**: Ensure changes don't break existing functionality

### Sample Test Output

```javascript
$ ./scripts/test-finewine-runtime.sh
Running tests... (this may take several minutes)

✓ Test 1: FEX integer performance - PASSED
✓ Test 2: MSync synchronization - PASSED
✓ Test 3: DXMT Direct3D 11 - PASSED
✗ Test 4: Vulkan device creation - FAILED (expected on some configs)
✓ Test 5: KosmicKrisp driver load - PASSED
✓ Test 6: Game loader bundle - PASSED
...
Overall: 141 passed, 13 failed (expected failures on this config)
```yaml

### Testing Guidelines

1. **Always test with MSync on** - it's the default and provides better synchronization
2. **Test both ARM64 and x64 under FEX** - most programs run through the emulator
3. **Test with different graphics backends** - DXMT, D3DMetal, DXVK, and Vulkan/MoltenVK
4. **Test memory footprint** - Endfield has known memory growth issues
5. **Test with and without debugger** - some checks behave differently with `WINEDEBUG`

### Known Test Limitations

- Some tests require Accessibility permission for terminal-based tests
- Certain GPU-dependent tests may fail on specific hardware configurations
- Some 32-bit program tests were broken by Wine 12.0-rc1 rebase and need fixing

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses several GitHub Actions workflows:

```yaml

# .github/workflows/build-finewine-full.yml

name: Build FineWine Full

on:
  push:
    branches: [main, release/*]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
      - name: Install dependencies
        run: |
          brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
      - name: Build runtime
        run: |
          ./scripts/build-finewine-full.sh all
      - name: Verify build
        run: |
          ./scripts/test-finewine-runtime.sh
```python

### CI Pipeline Stages

1. **Build**: Compile Wine, DXMT, KosmicKrisp, and other components
2. **Test**: Run `scripts/test-finewine-runtime.sh` suite
3. **Package**: Create release artifacts and runtimes
4. **Verify**: Check build integrity and component compatibility
5. **Publish**: Upload release assets to GitHub Releases

### CI Configuration

Key secrets required for CI:

| Secret | Description |
|--------|-------------|
| `MACOS_SIGNING_CERTIFICATE` | Developer ID Application certificate p12 |
| `MACOS_SIGNING_CERTIFICATE_PASSWORD` | Certificate password |
| `NOTARY_KEY` | App Store Connect auth key p8 |
| `NOTARY_KEY_ID` | Key identifier |
| `NOTARY_ISSUER` | Key issuer ID |

### Release Workflow

```yaml

# Simplified release workflow

name: Release FineWine

on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up signing

# ... setup signing secrets

      - name: Build runtime
        run: ./scripts/build-finewine-full.sh runtime
      - name: Build app
        run: ./scripts/build-finewine.sh app
      - name: Sign and notarize
        run: |
          CODESIGN_ID="Developer ID Application" \
          NOTARIZE=1 \
          NOTARY_PROFILE=finewine-notary \
          ./scripts/build-finewine-full.sh
      - name: Upload artifacts
        uses: actions/upload-release-asset@v1
        with:
          name: FineWine-v${{ github.ref_name }}.zip
          path: /path/to/artifact.zip
```bash

---

## Contribution Guidelines

### How to Contribute

1. **Fork the repository** and create a branch from `main`
2. **Follow the coding standards** outlined in this documentation
3. **Write tests** for new features or bug fixes
4. **Update documentation** as needed
5. **Submit a pull request** with clear description of changes

### Pull Request Process

1. **Title**: Use concise, descriptive title following convention
  - `feat: add new feature`
  - `fix: resolve bug`
  - `docs: update documentation`
  - `refactor: improve code structure`

2. **Description**: Include:
  - What problem this solves
  - How the fix works
  - Any trade-offs or known limitations
  - Testing performed

3. **Review Requirements**:
  - All CI checks must pass
  - Code must

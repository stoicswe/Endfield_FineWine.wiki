# Endfield_FineWine Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards & Guidelines](#coding-standards--and-guidelines)
3. [Project Structure & Architecture](#project-structure--and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#ci-cd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging & Troubleshooting](#debugging--troubleshooting)
8. [Build & Release Processes](#build--release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## 1. Development Environment Setup

### Prerequisites

| Requirement | Minimum Version | Notes |
|-------------|-----------------|-------|
| macOS | 15.0 (Catalina) | 16.0+ strongly recommended |
| CrossOver | 26.3.0 (stable) | 27.0+ for native arm64 support |
| Python | 3.10+ | Used for build automation |
| Rust | 1.75+ | Required for cargo-based tooling |
| CMake | 3.20+ | CrossOver Wine build system |
| Xcode | 15.0+ | For macOS-specific debugging |

### Installing Dependencies

```bash

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/Homebrew/install.sh)"

# Install required packages

brew install \
    clang \
    gcc \
    cmake \
    python@3.11 \
    rust \
    git

# Verify installation

python3 --version
clang --version
cmake --version
rustc --version
```python

### CrossOver Configuration

CrossOver must be built with the `win32on64` profile enabled to support the 32-bit guest code path required for the patched Wine:

```bash

# Clone the official CrossOver source

git clone https://github.com/codeweavers/crossover
cd crossover

# Configure for win32on64 (required for our 32-bit guest code)

./configure --prefix=/Applications/CrossOver \
            --enable-win32on64 \
            --enable-gtx \
            --enable-gfxrt \
            --enable-libdynamic \
            --enable-libdynamic-static

# Build

make -j$(nproc)
```bash

After building, locate the patched Wine:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/
├── bin/                # win32on64 binaries (wine, wineloader, win32on64)
├── lib/wine/           # 32-bit guest code (PE files, .so libraries)
├── lib64/wine/         # 64-bit guest code (PE files, .so libraries)
├── lib64/libMoltenVK.dylib
└── etc/CrossOver.conf   # Bottle configuration template
```bash

### Runtime Environment

When developing, set the following environment variables:

```bash
export CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
export CX_BOTTLE_PATH="/Users/username/CrossOver/Bottles/Endfield_FineWine"
export WINDOWS_VERSION="11"  # ACE version
export ROSETTA_VERSION="15.0"  # macOS version
```bash

---

## 2. Coding Standards & Guidelines

### Code Style

| Rule | Description | Example |
|------|-------------|---------|
| **Naming** | Use `snake_case` for variables, `PascalCase` for classes/types | `max_frame_count`, `MAX_FRAME_COUNT` |
| **Function Length** | Functions ≤ 50 lines; split larger functions at logical boundaries | `function_that_does_everything` → split into `parse_input()`, `validate_input()`, `apply_to_state()` |
| **Error Handling** | Always handle errors explicitly; never swallow exceptions | `try { ... } catch (Error e) { log_error(e); exit(1); }` |
| **Logging** | Use structured logging with severity levels | `LOG_ERROR("Failed to load EndfieldBase.dll: %s", error_msg)` |
| **Type Safety** | Prefer typed parameters over implicit conversions | `fn process(data: Vec<u32>)` not `fn process(data: Vec<i32>)` |
| **Documentation** | Public APIs must have doc comments; private helpers should be prefixed with `_` | `/// Parses the input buffer and returns parsed entities` |

### Code Quality Checks

All code must pass the following linters before merging:

```bash

# Run clang-tidy on the entire codebase

clang-tidy src/ --quiet --checks='*modernize*:*,*bugprone*:*,*modernize-argument-type*:*

# Run rustfmt for Rust code

cargo fmt --all

# Run clippy for Rust

cargo clippy -- -D warnings
```python

### Git Workflow

1. **Feature branches** are created from `main` with descriptive names:
```python
   feat(endfield_protector_fix)       # Feature branch
   fix(missing_import_endfield_base)   # Bug fix branch
   refactor(wine_32bit_arch)          # Refactor branch
```python

2. **Pull requests** must include:
  - A clear title describing the change
  - A description of the problem being solved
  - Updated tests (if applicable)
  - Reference to the relevant documentation section

3. **Code reviews** are mandatory for all merges. At minimum, one reviewer must approve.

---

## 3. Project Structure & Architecture

```python
Endfield_FineWine/
│
├── README.md                        # This document
├── CHANGELOG.md                    # Version history
├── CONTRIBUTING.md                  # Contribution guidelines (see §6)
├── .github/
│   ├── workflows/                  # CI/CD pipelines
│   │   ├── build.yml                # Main build pipeline
│   │   ├── test.yml                  # Test suite
│   │   └── release.yml               # Release automation
│   ├── ISSUE_TEMPLATE/             # Standard issue templates
│   └── CODEOWNERS                   # Ownership matrix
│
├── src/                            # Core source code
│   ├── wine/                       # CrossOver Wine integration
│   │   ├── crossover/               # Wine configuration & patching
│   │   ├── endfield/                # Endfield-specific patches
│   │   │   ├── protector/            # Protector (EndfieldBase.dll) fix
│   │   │   ├── ace/                  # ACE anti-cheat integration
│   │   │   └── ntoskrnl/             # NTS kernel emulation
│   │   └── utils/                   # Shared utilities
│   │
│   ├── graphics/                    # Graphics rendering
│   │   ├── d3dmetal/                # D3DMetal (Apple Metal) backend
│   │   ├── dxvkit/                   # DXVK integration
│   │   └── mlx/                      # MLX acceleration (optional)
│   │
│   └── engine/                      # Game engine core
│       ├── game/                    # Game logic
│       ├── renderer/                # Rendering pipeline
│       └── ai/                      # AI systems
│
├── bottles/                         # Pre-built bottle images
│   └── Endfield_FineWine/          # Main bottle (cross-repo)
│
├── scripts/                         # Build & deployment scripts
│   ├── build-wine.sh                # CrossOver Wine build
│   ├── swap-into-crossover.sh        # Swap patched Wine into CrossOver
│   ├── create-bottle.sh             # Create release bottle
│   ├── launch-endfield.sh            # Launch helper
│   └── capture-failure.sh            # Failure capture utility
│
├── docs/                            # Internal documentation
│   ├── architecture.md               # Architectural overview
│   ├── api.md                       # Public API reference
│   └── troubleshooting.md            # Common issues & fixes
│
└── .gitignore                       # Ignored files
```json

### Key Components

#### 3.1 CrossOver Wine Integration (`src/wine/crossover/`)

The core challenge is integrating the patched Wine into CrossOver's existing architecture:

- **win32on64** – CrossOver's 32-bit guest code path, required for our 32-bit guest code
- **wine64** – 64-bit guest code (native macOS binaries)
- **wine32on64** – 32-bit guest code (our patched version)
- **wineserver** – The Wine server process that manages the guest environment

The patched Wine must be built with `--enable-win32on64` and linked against the appropriate `libwine` shared libraries.

#### 3.2 Protector Patch (`src/wine/endfield/protector/`)

The primary fix addresses the **EndfieldBase.dll** protector (VMProtect/TenProtect):

- **Issue**: Multi-byte NOP sequences (`0x0F 0x1F`) cause illegal instruction faults under Rosetta 2
- **Fix**: Decode and skip NOPs in `EndfieldBase.dll` before execution
- **Location**: `src/wine/endfield/protector/ntdll/unix/signal_x86_64.c`

#### 3.3 ACE Integration (`src/wine/ace/`)

ACE (Anti-Cheat Expert) integration involves:

- **Kernel driver injection** (`KEBASE.dll`) – Provides ACE service functionality
- **NTOSKRNL emulation** – Emulating Windows kernel APIs that Endfield calls
- **NIOTS** – NIOS (Non-Interruptible Object Services) for ACE telemetry

#### 3.4 Graphics Backend (`src/graphics/d3dmetal/`)

- **D3DMetal** – Direct translation of DirectX 11/12 to Apple Metal
- **DXVK** – Optional fallback for Vulkan/DX12 paths
- **MLX** – Optional Metal compute acceleration (future work)

---

## 4. Testing Procedures

### Unit Testing

Unit tests are run via `cargo test` for Rust components:

```bash

# Run all unit tests

cargo test --all

# Run specific test suite

cargo test --test unit_test_protector

# Run with coverage

cargo test --test unit_test_protector --coverage
```bash

### Integration Testing

Integration tests verify the end-to-end flow from launcher to game:

```bash

# Build the patched Wine

./scripts/build-wine.sh --target=win32on64

# Swap into CrossOver

./scripts/swap-into-crossover.sh

# Launch the game

./scripts/launch-endfield.sh

# Monitor logs

tail -f ~/endfield-launch.log
```text

### Automated Regression Suite

The `tests/` directory contains:

- **Protector tests** – Validate that the NOP-skipping logic works on various EndfieldBase.dll variants
- **ACE integration tests** – Ensure ACE telemetry flows correctly
- **Graphics tests** – Verify D3DMetal/DXVK rendering paths
- **Stress tests** – Long-running sessions to detect memory leaks

### Continuous Integration

All tests run on the CI pipeline (see §5).

---

## 5. CI/CD Pipeline

### Pipeline Overview

The CI pipeline consists of three stages:

```python
┌─────────────────────────────────────────────────────┐
│  1. Build (Wine + CrossOver)                     │
│     • Clone source                                │
│     • Build Wine (win32on64 + win64)             │
│     • Compile Rust components                     │
│     • Package bottle                              │
├─────────────────────────────────────────────────────┤
│  2. Test (unit + integration)                    │
│     • Run cargo test                               │
│     • Run integration tests                       │
│     • Upload test results to Codecov               │
├─────────────────────────────────────────────────────┤
│  3. Security Scan                                 │
│     • Bandit (security linting)                    │
│     • Semgrep (code quality)                      │
└─────────────────────────────────────────────────────┘
```python

### Pipeline Configuration

**`.github/workflows/build.yml`**:

```yaml
name: Build & Test

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-13
    steps:
      - uses: actions/checkout@v4
      
      - name: Install dependencies
        run: |
          brew install clang rust cmake python3
      
      - name: Build Wine
        run: |
          cd src/wine/crossover
          ./configure --prefix=/Applications/CrossOver
          make -j$(nproc)
      
      - name: Build Rust components
        run: |
          cd src/wine/endfield/protector
          cargo build --release
      
      - name: Package bottle
        run: |
          cp -r build/wine/Endfield_FineWine/ ./build/bottles/Endfield_FineWine/

  test:
    needs: build
    runs-on: macos-13
    steps:
      - uses: actions/checkout@v4
      - name: Run unit tests
        run: |
          cd src/wine/endfield/protector
          cargo test
      
      - name: Run integration tests
        run: |
          ./scripts/launch-endfield.sh

# Monitor for crashes and log output

```yaml

**`.github/workflows/test.yml`**:

```yaml
name: Test Suite

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    runs-on: macos-13
    steps:
      - uses: actions/checkout@v4
      - name: Install Rust
        run: |
          curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
      - name: Run unit tests
        run: |
          cd src/wine/endfield/protector
          cargo test --all

  integration-tests:
    needs: unit-tests
    runs-on: macos-13
    steps:
      - uses: actions/checkout@v4
      - name: Build & launch
        run: |
          ./scripts/build-wine.sh
          ./scripts/swap-into-crossover.sh
          ./scripts/launch-endfield.sh
      - name: Verify launch
        run: |

# Check that the game starts without crashing

          if [ -f "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/.../Endfield_FineWine" ]; then
            echo "✓ Bottle built successfully"
          else
            echo "✗ Bottle not built"
            exit 1
          fi
```python

### Release Pipeline

```yaml
name: Release

on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sunday at midnight UTC

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Download build artifacts
        uses: actions/download-archive@v4
        with:
          url: https://github.com/Endfield_FineWine/releases/download/v${VERSION}
      
      - name: Create bottle
        run: |
          mkdir -p dist
          cp -r dist/*.app dist/Endfield_FineWine/
          chmod +x dist/Endfield_FineWine/Endfield_FineWine.app
      
      - name: Tag release
        run: |
          git tag -a v${VERSION} -m "Release ${VERSION}"
          git push origin main
          git push --tags
```bash

---

## 6. Contribution Guidelines

### Getting Started

1. **Fork** the repository and create a feature branch:
   ```bash
   git checkout -b feature/my-new-feature
```javascript

2. **Read the documentation** in `docs/` and the existing `Endfield_FineWine` README.

3. **Write tests** for any new functionality. All new features must include unit tests.

4. **Follow the coding standards** (§2).

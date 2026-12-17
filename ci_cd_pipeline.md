# FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

| Requirement | Details |
|-------------|---------|
| **OS** | Apple Silicon Mac (M-series) running macOS 15 (Sequoia) or newer |
| **Xcode** | Command Line Tools: `xcode-select --install` |
| **Homebrew** | Install from [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Python** | 3.8+ (for build scripts) |
| **Rust** | For FEX and some components |
| **Git** | For version control and fetching sources |

### 1.2 Recommended Toolchain

```bash

# Install Homebrew dependencies

brew install bison flex gcc pkg-config ccache

# Install build dependencies

brew install mingw-w64  # For cross-compilation
brew install llvm       # For FEX and DXMT builds

# Set up environment variables

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="$(brew --prefix llvm)/bin/clang"
export CXX="$(brew --prefix llvm)/bin/clang++"
export BISON="$(brew --prefix bison)/bin/bison"

# CrossOver source setup

export CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
```bash

### 1.3 Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules if needed

git submodule update --init --recursive

# Verify build environment

./scripts/build-wine.sh deps
```css

## 2. Coding Standards and Guidelines

### 2.1 General Principles

- **Readability First**: Code should be clear and maintainable. Complex logic requires thorough comments.
- **Consistency**: Follow existing code patterns in the repository. When in doubt, match the style of surrounding code.
- **Minimalism**: The project deliberately minimizes dependencies and bundled libraries. Only include what's necessary.
- **Safety**: Code-signing and bundle integrity are critical. Follow signing procedures exactly.

### 2.2 Python Style Guidelines

```python

# Good practice from the codebase

def build_wine():
    """Build CrossOver Wine from source."""

# Step 1: Install dependencies

# Step 2: Fetch source

# Step 3: Apply patches

# Step 4: Configure build

# Step 5: Compile

    pass
```javascript

- Use type hints where beneficial
- Follow PEP 8 with 79-character line length when possible
- Docstrings for all public functions
- Meaningful variable names (avoid single-character names except in loops)

### 2.3 Shell Script Guidelines

```bash

# !/usr/bin/env bash

set -euo pipefail  # Strict error handling

# Good practice examples from scripts/

CX_ROOT="/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"

# Always quote variables

"$CX_ROOT/bin/wine" --bottle "Arknights Endfield" ...

# Use set -euo pipefail for error handling

# Handle errors gracefully with informative messages

```python

- Use `set -euo pipefail` for strict error handling
- Quote all variable expansions
- Provide clear error messages
- Document script purpose at top

### 2.4 Documentation Standards

- Markdown format with clear heading hierarchy
- Code blocks with syntax highlighting
- Tables for configuration options
- Cross-references between documents
- Status badges for experimental features

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── finewine-app/          # Standalone menu bar app
│   ├── Sources/
│   ├── Resources/
│   └── Tests/
├── patcher-app/           # CrossOver patcher GUI
│   ├── Sources/
│   ├── Resources/
│   └── Tests/
├── scripts/               # Build and deployment scripts
│   ├── build-wine.sh      # Main build script
│   ├── swap-into-crossover.sh  # Deploy modules
│   ├── create-bottle.sh   # Bottle creation
│   └── test-finewine-runtime.sh  # Test suite
├── patches/               # Wine patches
│   ├── x64/               # x86_64 patches
│   └── ARM/               # ARM patches
├── project-information/   # Engineering notes (00-60)
│   └── README.md
├── runtime-extras/        # Steam bridge and helpers
│   └── steam-bridge/
├── mod-injection/         # Mod injection research
│   └── README.md
└── docs/                  # Generated documentation
```text

### 3.2 Key Components

| Component | Purpose | Location |
|-----------|---------|----------|
| **Wine Build** | Custom Wine for Apple Silicon | `scripts/build-wine.sh` |
| **Module Swap** | Replace CrossOver modules with patched versions | `scripts/swap-into-crossover.sh` |
| **Bottle Creator** | Create Wine prefixes for games | `scripts/create-bottle.sh` |
| **Launcher** | Start games from patched CrossOver | `patcher-app/` |
| **Runtime** | FineWine's Wine runtime for standalone app | `finewine-app/` |
| **Steam Bridge** | Enable Steam Play compatibility | `runtime-extras/steam-bridge/` |

### 3.3 Architecture Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    FineWine Ecosystem                       │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────────────┐  ┌─────────────┐ │
│  │ FineWine App│  │ FineWine Patcher    │  │ CrossOver   │ │
│  │ (standalone) │  │ (CrossOver patcher) │  │ (base app)  │ │
│  └──────┬──────┘  └───────┬─────────────┘  └──────┬──────┘ │
│          │                   │                    │           │
│  ┌─────┴─────┐  ┌──────────┴─────────┐  ┌──────┴─────┐ │
│  │ Wine      │  │ Patched Wine       │  │ Stock Wine │ │
│  │ Runtime   │  │ (x86_64 under Rosetta│ │ (unmodified)│ │
│  │ (ARM64EC) │  │  + custom modules) │  └──────────────┘ │
│  └──────┬──────┘  └──────────────────┘  └──────┬──────┘ │
│          │                    │                    │           │
│  ┌──────▼──────┐  ┌──────────▼─────────┐  ┌───────▼─────┐ │
│  │ Prefixes    │  │ Bottles             │  │ Games       │ │
│  │ (Windows env)│  │ (Wine environments)│  │ (Endfield) │ │
│  └─────────────┘  └──────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
```text

### 3.4 Module Swap Mechanism

The project uses a surgical module swap approach instead of rebuilding the entire CrossOver:

1. Build minimal 64-bit-only Wine from CrossOver 26.3 source
2. Apply 53 patches targeting specific modules
3. Swap only changed modules into CrossOver copy
4. Re-sign and seal the bundle

**Patched modules include:**
- `ntdll.so` - Rosetta 2 signal fixes
- `kernel32.dll` - int3 dispatcher spoof
- `ntoskrnl.exe` - ACE anti-cheat backports
- `wineserver` - ACE-CORE support
- Graphics-related modules (D3DMetal, DXMT)

## 4. Testing Procedures

### 4.1 Test Suite

The project includes comprehensive testing:

```bash

# Run the full test suite

./scripts/test-finewine-runtime.sh

# Specific test categories

# - x64 programs under FEX

# - ARM64 native programs

# - 32-bit programs

# - CJK text support

# - Shader compilation

# - Memory management

# - Game-specific tests

```text

### 4.2 Test Coverage Areas

| Category | Description | Test Script |
|----------|-------------|-------------|
| **FEX Emulation** | x64/32-bit translation accuracy | `tests/runtime/x64-stress.c` |
| **Memory Management** | Commit-on-use, zero pages | `tests/runtime/scan-memory.c` |
| **Shader Compilation** | Metal shader compilation tracking | `tests/runtime/shader-activity.c` |
| **Graphics Backends** | DXMT, D3DMetal, DXVK, MoltenVK | `tests/runtime/d3d11-clear.c` |
| **Performance** | Benchmarks and frame timing | `scripts/bench-finewine-runtime.sh` |
| **Hang Detection** | Frozen program analysis | `scripts/capture-hang.sh` |
| **Input Methods** | CJK input handling | `tests/runtime/ime-keys.c` |

### 4.3 Adding New Tests

```bash

# Add a test to the suite

# 1. Create test file in tests/runtime/

# 2. Add test function name to scripts/test-finewine-runtime.sh

# 3. Ensure test passes with existing runtime

# 4. Run: ./scripts/test-finewine-runtime.sh

# Example test structure

def test_d3d11_clear():
    """Test Direct3D 11 clear through DXMT."""

# Setup prefix

# Run game

# Verify clear operation

    assert success
```python

### 4.4 Test Infrastructure

- **`scripts/test-finewine-runtime.sh`**: Main test runner
- **`tests/runtime/`**: Test programs and utilities
- **`finewine-app/Tests/`**: Unit tests for the app
- **Coverage**: ARM64, x64, and 32-bit program testing

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

The project uses multiple CI workflows:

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
        with:
          python-version: '3.9'
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
      - name: Build FineWine
        run: |
          ./scripts/build-finewine.sh app
      - name: Sign and Notarize
        run: |
          CODESIGN_ID="Developer ID Application" \
          NOTARIZE=1 \
          NOTARY_PROFILE=finewine-notary \
          ./finewine-app/scripts/notarize-app.sh
```text

### 5.2 Workflow Secrets

| Secret | Purpose |
|--------|---------|
| `MACOS_SIGNING_CERTIFICATE` | Developer ID Application certificate p12 |
| `MACOS_SIGNING_CERTIFICATE_PASSWORD` | Certificate password |
| `NOTARY_KEY` | Notary auth key |
| `NOTARY_KEY_ID` | Notary key ID |
| `NOTARY_ISSUER` | Notary issuer ID |

### 5.3 Release Process

1. **Build**: `./scripts/build-finewine.sh app`
2. **Test**: `./scripts/test-finewine-runtime.sh`
3. **Sign**: Apply Developer ID signature
4. **Notarize**: Submit to Apple for review
5. **Publish**: Upload to GitHub Releases
6. **Update**: Update release notes and documentation

### 5.4 Continuous Integration Checks

- Build succeeds on macOS-latest
- All test categories pass
- Code signature verification
- Notarization status
- Archive integrity checks
- Dependency version validation

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a branch**: `git checkout -b feature/short-description`
3. **Make changes** following coding standards
4. **Run tests**: `./scripts/test-finewine-runtime.sh`
5. **Commit changes**: `git commit -m "feat: short description"`
6. **Push**: `git push origin feature/short-description`
7. **Create Pull Request**

### 6.2 Contribution Workflow

```bash

# Typical contribution cycle

git fetch upstream
git checkout main
git pull upstream main
git checkout -b feature/awesome-feature

# Make changes

# ...

# Test locally

./scripts/test-finewine-runtime.sh

# Commit

git add .
git commit -m "feat: add awesome feature"

# Push and PR

git push origin feature/awesome-feature

# Create PR on GitHub

```json

### 6.3 Areas Needing Contribution

| Area | Priority | Description |
|------|----------|-------------|
| **Graphics Backends** | High | DXMT, D3DMetal, DXVK, MoltenVK, KosmicKrisp |
| **Anti-Cheat Patches** | Critical | ACE driver support, ntoskrnl exports |
| **Performance Optimizations** | Medium | Memory management, FEX patches |
| **Documentation** | Medium | User guides, API docs |
| **Testing** | High | New game support, platform testing |
| **Build System** | Medium | CI improvements, toolchain updates |

### 6.4 Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- Accept constructive criticism
- Follow project conventions
- Report issues appropriately

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Issues and Solutions

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-sign with: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| Game crashes at launch | Missing ntoskrnl exports | Ensure em-backports patches applied |
| White/blank screen | Game defaults to DX12 | Force DX11: `-force

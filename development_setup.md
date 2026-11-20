# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **OS** | macOS 15 (Sequoia) or newer | Apple Silicon (M-series) required |
| **Xcode** | CLT installed | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` | Apple Silicon version recommended |
| **Python** | 3.9+ | For script operations |
| **Disk space** | ~5 GB minimum | Build tree + dependencies |

### 1.2 Required Homebrew Packages

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies (may be pulled in)

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

### 1.3 Environment Configuration

```bash

# Path setup (add to ~/.zshrc or ~/.bash_profile)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"

# Build environment variables

export CC="$(brew --prefix cx-llvm)/bin/clang"  # If cx-llvm available
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14

# Wine build specific

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 1.4 Initial Setup Verification

```bash

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```python

## 2. Coding Standards and Guidelines

### 2.1 Python Style

Follow [PEP 8](https://pep8.org/) with these project-specific additions:

- **Line length**: Maximum 120 characters
- **Imports**: Standard library first, third-party second, project-local last
- **Type hints**: Use type hints for all function signatures
- **Docstrings**: Google style format for all public modules

```python

# Example from project scripts

def build_wine(
    deps: bool = True,
    fetch: bool = True,
    apply: bool = True,
    configure: bool = True,
    build: bool = True,
) -> None:
    """Build CrossOver Wine from source.
    
    Args:
        deps: Install build dependencies
        fetch: Download CrossOver source
        apply: Apply patches
        configure: Configure Wine build
        build: Compile Wine
    """
    ...
```python

### 2.2 Shell Scripting Conventions

- **Shebang**: `#!/usr/bin/env bash` with `set -euo pipefail`
- **Error handling**: Check exit codes explicitly
- **Quoting**: Always quote variables to prevent word splitting
- **Comments**: Explain *why*, not *what*

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example from scripts/swap-into-crossover.sh

APP="${1:-/Applications/CrossOver_Endfield_Patch.app}"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Verify patched app exists

if [ ! -d "$APP" ]; then
    echo "Error: Patched CrossOver app not found at $APP" >&2
    exit 1
fi
```bash

### 2.3 Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`

**Example**:
```css
feat(swap): add rpath patch for ntdll.so

Add @loader_path/../../../lib64 rpath to patched ntdll.so to ensure
cxcompatdb.so can locate libgnutls.30.dylib for D3DMetal initialization.

Fixes: D3DMetal initialization failure when swapping modules into CrossOver.
```text

### 2.4 Documentation Standards

- All new features must have documentation updates
- Use markdown with proper heading hierarchy (H1-H6)
- Code blocks fenced with triple backticks
- Inline code with single backticks
- Tables for complex data structures

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```python
Endfield_FineWine/
├── .github/                    # GitHub Actions and automation
│   ├── workflows/              # CI/CD pipelines
│   └── scripts/                # GitHub Action scripts
├── docs/                       # User-facing documentation
│   ├── installation.md         # Setup and deployment
│   ├── troubleshooting.md      # Common issues and fixes
│   ├── graphics-performance.md # Backend selection
│   └── ...                     # Other user guides
├── project-information/        # Engineering write-ups
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-ace-core-regression.md
│   ├── 15-launcher-qtwebengine-crash.md
│   ├── 16-launcher-black-margin.md
│   ├── 17-arm-logo-freeze.md
│   ├── 18-d3dmetal-glue-mismatch.md
│   ├── 19-arm-wine-11.21.md
│   ├── 20-finewine-runtime-spike.md
│   ├── 21-metal4-and-ray-tracing.md
│   ├── 22-performance.md
│   ├── 23-behaving-like-a-mac-game.md
│   ├── 24-steam-stand-in-for-hoyoverse.md
│   ├── 25-32-bit-programs-and-installers.md
│   ├── 26-chinese-japanese-and-korean-text.md
│   ├── 27-prefixes-on-external-drives.md
│   ├── 28-moving-prefixes-and-snapshots.md
│   ├── 29-performance-analysis.md
│   └── 30-emulator-memory-on-macos.md
├── patches/                    # Wine patches (LGPL licensed)
│   ├── x64/                    # x86_64 patches
│   │   ├── stage1-macos/       # Rosetta 2 fixes
│   │   └── stage2-dwproton/    # dw-proton ACE patches
│   └── ARM/                    # ARM64 patches
├── scripts/                    # Build and deployment scripts
│   ├── build-wine.sh           # Main build orchestrator
│   ├── swap-into-crossover.sh # Deploy patched Wine
│   ├── create-bottle.sh        # Bottle creation
│   ├── launch-endfield.sh      # Game launch
│   ├── 01-capture-failure.sh   # Failure capture
│   └── lib/                    # Shared library functions
├── patcher-app/                # FineWine Patcher (SwiftUI app)
│   ├── PatcherEngine.swift     # Core patching logic
│   ├── ContentView.swift       # UI definition
│   └── Sources/                # Swift source files
├── .github/workflows/          # CI/CD workflows
├── tests/                      # Test suite
│   ├── test-msync-waitall.py   # MSync tests
│   ├── runtime/                # Runtime tests
│   └── ...                     # Other test files
├── .gitignore
├── CONTRIBUTING.md             # Contribution guidelines
├── README.md                   # Project overview
└── LICENSE                     # Project license
```text

### 3.2 Key Components

| Component | Purpose | Location |
|-----------|---------|----------|
| **Wine Build** | Custom CrossOver Wine with patches | `scripts/build-wine.sh` |
| **Module Swap** | Replace 3 core Wine modules | `scripts/swap-into-crossover.sh` |
| **Bottle Creator** | Create game bottle | `scripts/create-bottle.sh` |
| **Game Launcher** | Launch Arknights: Endfield | `scripts/launch-endfield.sh` |
| **Patcher App** | GUI for end-users | `patcher-app/` |
| **ACE Patches** | Anti-cheat Expert patches | `patches/x64/stage2-dwproton/` |
| **Rosetta Fixes** | Two Rosetta 2 signal handling fixes | `patches/x64/stage1-macos/` |
| **Graphics Backends** | D3DMetal, DXMT, DXVK support | `patches/runtime/` |

### 3.3 Script Organization

**Build Scripts** (`scripts/`):
- `build-wine.sh` - Orchestrates full build process
- `swap-into-crossover.sh` - Deploys patched Wine into CrossOver
- `create-bottle.sh` - Creates game bottle with settings
- `launch-endfield.sh` - Launches the game
- `01-capture-failure.sh` - Captures failure logs for debugging

**Patcher App** (`patcher-app/`):
- `PatcherEngine.swift` - Core Swift logic for patching
- `ContentView.swift` - Main UI window
- `ModChain.swift` - Mod chain support (EFMI integration)
- Various SwiftPM targets for building

## 4. Testing Procedures

### 4.1 Test Types

| Test Type | Description | Command |
|-----------|-------------|---------|
| **Unit Tests** | Individual function validation | `swift test` (patcher-app) |
| **Integration Tests** | End-to-end workflows | `scripts/test-finewine-runtime.sh` |
| **Performance Benchmarks** | FPS and resource measurements | `scripts/bench-finewine-runtime.sh` |
| **Failure Capture** | Log collection for debugging | `scripts/01-capture-failure.sh` |

### 4.2 Running Tests

```bash

# Patcher app unit tests

cd patcher-app
swift test

# Runtime tests

cd Endfield_FineWine
./scripts/test-finewine-runtime.sh

# Performance benchmarks

./scripts/bench-finewine-runtime.sh
```python

### 4.3 Test Coverage

The project maintains test coverage for:
- MSync synchronization behavior (`test-msync-waitall.py`)
- Runtime functionality (`tests/runtime/`)
- Mod injection scenarios
- Build pipeline validation

### 4.4 Test Infrastructure

- **XCTest** for Swift unit tests
- **Python pytest** for script testing
- **Shell test scripts** for build validation
- **Automated CI** via GitHub Actions

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| **build.yml** | Push to main | Build Wine from source |
| **nightly.yml** | Daily schedule | Nightly builds and testing |
| **update-wiki.yml** | Push to main | Generate wiki documentation |

### 5.2 Build Pipeline

```yaml

# .github/workflows/build.yml (simplified)

name: Build Wine

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Homebrew

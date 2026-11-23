# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

- **macOS 15 (Sequoia) or newer** recommended; tested on macOS 27.0 and 26.5
- **Apple Silicon Mac** (M-series chips)
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew**: `/opt/homebrew` on Apple Silicon

### 1.2 Required Tools

```bash

# Install dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify installation

which bison        # Must NOT be /usr/bin/bison (version 2.3)
which clang        # Should be from cx-llvm
which wine         # CrossOver's wine binary
```bash

### 1.3 Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive

# Set up environment variables (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### 1.4 Build Environment Verification

```bash

# Verify CrossOver version and Wine base

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Verify architecture (must be x86_64 for dw-proton patches)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# Verify macOS hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```python

> **Note:** The DIY FOSS build produces x86_64 (Intel) Wine binaries that run under Rosetta 2 — it is NOT a native arm64 Wine. This is intentional because the dw-proton int3 hack is `#ifdef __x86_64__` and compiles only in x86_64 builds.

## 2. Coding Standards and Guidelines

### 2.1 Python Style (PEP 8)

- Use 4-space indentation (no tabs)
- Maximum line length: 88 characters (Black format)
- Docstrings for all modules, classes, and functions
- Type hints for function signatures where practical

```python
def build_wine(steps: list[str]) -> None:
    """Build CrossOver Wine from source.
    
    Args:
        steps: List of build steps to execute
    """
    for step in steps:

# ... implementation

```python

### 2.2 Shell Script Conventions

- Use `#!/usr/bin/env bash` shebang
- Quote all variable expansions
- Exit on error: `set -euo pipefail`
- Comment complex logic extensively
- Use lowercase variable names with underscores

```bash

# !/usr/bin/env bash

set -euo pipefail

# Build Wine from source

build_wine() {
    local steps=("$@")
    
    for step in "${steps[@]}"; do
        case "$step" in
            deps)

# Install build dependencies

                ;;
            fetch)

# Download Wine source

                ;;
            apply)

# Apply patches

                ;;
            configure)

# Configure Wine build

                ;;
            build)

# Compile Wine

                ;;
        esac
    done
}
```text

### 2.3 Documentation Standards

- Use markdown with clear heading hierarchy (H1-H6)
- Code blocks with syntax highlighting
- Tables for structured data
- Cross-references to other documentation

### 2.4 Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```html
feat(wine): add Rosetta 2 signal handling fix

Implement the 0F 1F NOP-skip and privileged instruction fix in
dlls/ntdll/unix/signal_x86_64.c to resolve VMProtect/TenProtect
protector faults under Rosetta 2.

Co-authored-by: Developer Name <email@example.com>
```yaml

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```yaml
Endfield_FineWine/
├── .github/                    # CI/CD configuration
├── docs/                       # User-facing documentation
├── patches/                    # Wine patches (LGPL licensed)
├── project-information/        # Engineering write-ups
├── scripts/                    # Build/deploy/capture scripts
├── patcher-app/                # FineWine Patcher.app (SwiftPM)
├── mod-injection/              # XXMI/EFMI mod injection research
├── tests/                      # Test suite
├── .github/workflows/          # GitHub Actions workflows
└── README.md                   # Project overview
```text

### 3.2 Key Directories

| Directory | Purpose |
|-----------|---------|
| `scripts/` | Build, deploy, and capture scripts |
| `patches/` | Wine patch inventory (anti-cheat, Rosetta fixes) |
| `project-information/` | Research documentation and analysis |
| `scripts/lib/` | Shared library scripts |
| `patcher-app/` | GUI application source |
| `mod-injection/` | Mod injection research |
| `tests/` | Test suite directory |

### 3.3 Component Overview

**FineWine (standalone)** - A menu bar app managing Wine prefixes:
- `finewine-app/` - The standalone application
- Built from repository's Wine patches
- Runs x64 code through FEX translator
- Supports 32-bit Windows programs

**FineWine Patcher** - Patches CrossOver for Endfield:
- `patcher-app/` - GUI application
- `scripts/` - Shell scripts for deployment
- Patches CrossOver 26.3 with anti-cheat fixes
- Creates patched CrossOver copy at `/Applications/CrossOver_Endfield_Patch.app`

**Wine Patches** (in `patches/x64/`):
- `stage1-macos/` - Rosetta 2 signal handling fixes
- `stage2-dwproton/` - dw-proton anti-cheat patches
- `runtime/` - Runtime configuration patches

### 3.4 Architecture Diagram

```yaml
┌─────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine                        │
├─────────────────────┬─────────────────────┬───────────────┤
│  finewine-app/      │  patcher-app/       │  scripts/     │
│  (standalone)       │  (CrossOver patch)  │  (build/deploy)│
├─────────────────────┼─────────────────────┼───────────────┤
│  Wine Runtime       │  CrossOver Patch    │  Module Swap  │
│  (FEX + DXMT/MoltenVK)│ (ntdll/kernel32/ntos)│ (into CrossOver)│
├─────────────────────┼─────────────────────┼───────────────┤
│  Graphics Backends  │  Anti-Cheat         │  Performance  │
│  (D3DMetal/DXMT/DXVK)│  (ACE patches)      │  Tuning       │
└─────────────────────┴─────────────────────┴───────────────┘
```text

## 4. Testing Procedures

### 4.1 Test Structure

```text
tests/
├── runtime/              # Runtime tests
├── test-finewine-runtime.sh  # Main test script
├── x64-stress.c          # x64 stress test
├── code-map-race.c       # Code map race test
├── thread-churn.c        # Thread churn test
└── ...                   # Individual test programs
```bash

### 4.2 Running Tests

```bash

# Run the full test suite

./scripts/test-finewine-runtime.sh

# Run specific test categories

# Memory tracing

FINEWINE_MEMORY_TRACE=1 ./scripts/test-finewine-runtime.sh

# Metal HUD toggle

METAL_HUD=1 ./scripts/test-finewine-runtime.sh

# Zero pages experiment

FINEWINE_ZERO_PAGES=1 ./scripts/test-finewine-runtime.sh
```text

### 4.3 Test Coverage Expectations

- **12 core checks** in `scripts/test-finewine-runtime.sh`
- All checks must pass on the current runtime
- New patches must not break existing tests
- Performance benchmarks documented in `project-information/22-performance.md`

### 4.4 Test-Driven Development

- New features require corresponding tests
- Tests must be runnable on macOS Apple Silicon
- Test results documented in issue tracking

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

```yaml

# .github/workflows/build.yml

name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
      - name: Verify build
        run: |
          ./scripts/test-finewine-runtime.sh
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Nightly build
        run: |
          ./scripts/build-wine.sh all
          ./scripts/test-finewine-runtime.sh
      - name: Generate wiki docs
        run: |
          ./scripts/update-wiki.yml
```yaml

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki

on:
  push:
    branches: [ main ]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run wiki generator
        run: |
          ./scripts/update-wiki.sh
```python

### 5.2 CI/CD Pipeline Stages

1. **Build** - Compile Wine from source with patches
2. **Test** - Run test suite against built runtime
3. **Deploy** - Create patched CrossOver app
4. **Wiki** - Generate/update documentation wiki
5. **Release** - Package and publish release

### 5.3 Pipeline Requirements

- All pipelines run on macOS-latest runners
- Requires Apple Silicon hardware (emulated or physical)
- Artifacts stored for 90 days
- Failure notifications to project maintainers

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/short-description`
3. **Make changes** following coding standards
4. **Run tests**: `./scripts/test-finewine-runtime.sh`
5. **Commit changes** with proper commit message format
6. **Push to your fork**
7. **Submit a Pull Request**

### 6.2 Pull Request Process

- PRs must address a single concern or feature
- All CI checks must pass
- Code review required from at least one maintainer
- Documentation updates for user-visible changes
- Squash and merge preferred

### 6.3 Branch Naming Conventions

```text
feature/short-description    # New features
fix/issue-number             # Bug fixes
docs/documentation           # Documentation changes
refactor/description         # Code refactoring
test/description             # Test additions
```javascript

### 6.4 Contribution Requirements

- No breaking changes to existing functionality
- All new features must include tests
- Documentation must be updated for user-visible changes
- Follow existing code style and conventions
- respect the LGPL license for Wine patches

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Issues

| Issue | Solution |
|-------|----------|
| "CrossOver.app is damaged" | Re-run `./scripts/swap-into-crossover.sh` to re-seal bundle |
| White screen on launch | Set graphics backend to DX11 via launcher dropdown |
| Error 1114 (missing dll) | Restore stock DLLs, don't overwrite with apple_gptk copies |
| ACE driver error 13 | Ensure all three module patches are applied |
| Launcher crashes immediately | Use direct `wine` path, not GUI Start button |

### 7.2 Log Capture

```bash

# Full CrossOver log with debug channels

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+process,+module,+loaddll,+seh,+relay" \

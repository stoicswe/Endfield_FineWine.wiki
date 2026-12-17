# FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Core build tools

xcode-select --install

# Python dependencies (for scripts)

pip install -r requirements.txt  # if applicable

# Verify environment

which clang++
which make
which git
```bash

### 1.2 Project-Specific Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules if needed

git submodule update --init --recursive

# Set up Python environment (if using project scripts)

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```python

### 1.3 CrossOver Build Dependencies

The project builds custom Wine modules. Required dependencies:

```bash

# From project documentation (project-information/04-building-crossover-wine.md)

brew install bison gnutls freetype molten-vk sdl2

# Critical: bison version must be >= 3.0

which bison  # must NOT be /usr/bin/bison

# Set up PATH for CrossOver builds

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```python

## 2. Coding Standards and Guidelines

### 2.1 Python Style (project-information/ scripts/)

- Follow [PEP 8](https://pep8.org/) with 79-character line length
- Use type hints for function signatures
- Docstrings for all public functions (Google style)
- Maximum 3 levels of nesting for if/else blocks
- Maximum 80 characters per line for readability

```python

# Example from scripts/ directory

def build_wine_all() -> None:
    """Build all Wine modules with patches applied."""
    deps()
    fetch()
    apply()
    configure()
    build()
```python

### 2.2 Shell Script Guidelines

- Use `set -euo pipefail` at script start
- Quote all variable expansions
- Use `#!/usr/bin/env bash` shebang
- Exit on first error with clear messages
- Validate inputs before processing

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example from scripts/build-wine.sh

build_wine() {
    local step="${1:-all}"
    
    case "$step" in
        deps)    install_dependencies ;;
        fetch)   download_source ;;
        apply)   apply_patches ;;
        configure) configure_wine ;;
        build)   make_wine ;;
        all)     install_dependencies && download_source && apply_patches && configure_wine && make_wine ;;
        *)       echo "Unknown step: $step"; exit 1 ;;
    esac
}
```javascript

### 2.3 C/C++ Code Standards

- Use `clang-format` with project-specific config
- Follow [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- Maximum 100 characters per line
- Use `//` for single-line comments, `/* */` for blocks
- Document all exported functions

### 2.4 Documentation Conventions

- All markdown files follow this structure
- Code blocks use triple backticks with language specification
- Inline code uses single backticks
- Cross-references use relative paths (e.g., `[project-information/01](project-information/01-ace-anticheat-and-endfield.md)`)
- Status notes use the convention: `> [!NOTE] Status (2026-12-10): ...`

## 3. Project Structure and Architecture

### 3.1 Top-Level Directory Layout

```yaml
Endfield_FineWine/
├── .github/                    # CI/CD configuration
├── docs/                       # Generated documentation
├── patches/                    # Wine patches and modifications
├── project-information/        # Engineering write-ups (00-59)
├── scripts/                    # Build, deploy, and test scripts
├── patcher-app/              # FineWine Patcher GUI application
├── finewine-app/             # FineWine standalone app source
├── runtime-extras/           # Steam bridge and other extras
├── tests/                      # Test programs and utilities
├── CONTRIBUTING.md           # Contribution guidelines
├── README.md                 # Project overview and quick starts
└── scripts/                  # Root-level scripts
```text

### 3.2 Key Directory Descriptions

| Directory | Purpose |
|-----------|---------|
| `patches/` | Wine module patches (stage1-macos, stage2-dwproton, etc.) |
| `project-information/` | Engineering notes documenting the fix development |
| `scripts/` | Build, deploy, bottle creation, and test scripts |
| `patcher-app/` | FineWine Patcher GUI application (Swift) |
| `finewine-app/` | FineWine standalone menu bar app (Swift) |
| `runtime-extras/` | Steam bridge and runtime support files |
| `tests/` | Test programs for runtime validation |

### 3.3 Code Structure Highlights

From the code structure provided:

```python

# Python scripts in scripts/ directory

patcher-app/scripts/verify-app-payload.py
patcher-app/scripts/check-telemetry-privacy.py
tests/test-msync-waitall.py
tests/runtime/make-icons.py
scripts/lib/fex-pkg_resources.py
scripts/lib/glib-pyshim/distutils/__init__.py
scripts/lib/glib-pyshim/distutils/version.py
.github/scripts/update-issue-version-dropdowns.py
.github/scripts/validate-issue-version.py
.github/scripts/announce-discord-release.py
```text

### 3.4 Architecture Overview

FineWine consists of two main components:

1. **FineWine (standalone)**: A menu bar app with its own Wine runtime
  - Uses FEX (Fast Emulator for X86) for x64 code translation
  - Built-in Wine 12 runtime with custom patches
  - Supports many Windows games beyond just Endfield

2. **FineWine Patcher**: Patches CrossOver for Arknights: Endfield
  - Requires licensed CrossOver 26.3
  - Patches Wine modules for ACE anti-cheat compatibility
  - Supports only Arknights: Endfield

The project's Wine runtime is built from source with custom patches:
- Rosetta 2 signal handling fixes (NOP skip, privileged instructions)
- Anti-cheat port from dw-proton
- Graphics backend selection (DXMT, D3DMetal, DXVK)
- Module swapping into CrossOver copies

## 4. Testing Procedures

### 4.1 Test Suite Structure

```bash

# Run the full test suite

./scripts/test-finewine-runtime.sh

# Individual test categories

# x64 programs under FEX

./scripts/test-finewine-runtime.sh x64

# ARM64 native programs

./scripts/test-finewine-runtime.sh arm64

# 32-bit program tests

./scripts/test-finewine-runtime.sh 32bit

# Specific test programs

./scripts/test-finewine-runtime.sh d3d11-clear
./scripts/test-finewine-runtime.sh vulkan-device
./scripts/test-finewine-runtime.sh shader-overlay
```text

### 4.2 Test Programs

Key test programs in `tests/` directory:

| Test Program | Purpose |
|--------------|---------|
| `tests/runtime/d3d11-clear.c` | Direct3D 11 clear test through DXMT |
| `tests/runtime/vulkan-device.c` | Vulkan device creation test |
| `tests/runtime/shader-overlay.c` | MetalFX shader compilation overlay |
| `tests/runtime/wheel.c` | Wheel event testing |
| `tests/runtime/file-dialogs.c` | File panel testing |
| `tests/runtime/hang-target.c` | Hang snapshot testing |
| `tests/runtime/steam-probe.c` | Steam stand-in probe |

### 4.3 Test Execution

```bash

# Run specific test with verbose output

FINEWINE_TEST_VERBOSE=1 ./scripts/test-finewine-runtime.sh d3d11-clear

# Run with memory logging

FINEWINE_MEMORY_TRACE=1 ./scripts/test-finewine-runtime.sh endfield

# Run specific test categories

./scripts/test-finewine-runtime.sh --category graphics
./scripts/test-finewine-runtime.sh --category performance
```text

### 4.4 Test Coverage

The test suite covers:
- Graphics backends (DXMT, D3DMetal, DXVK, MoltenVK, KosmicKrisp)
- Memory management and emulator behavior
- Shader compilation and overlay
- File dialogs and input methods
- Hang detection and snapshot capabilities
- Steam integration and Steam stand-in
- 32-bit and 64-bit program compatibility

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

The project uses GitHub Actions for CI/CD. Key workflows:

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
          python-version: '3.10'
      - name: Install dependencies
        run: |
          brew install bison gnutls freetype molten-vk sdl2
      - name: Build runtime
        run: |
          ./scripts/build-finewine.sh app
      - name: Package release
        run: |
          ./scripts/build-finewine-full.yml
```yaml

### 5.2 CI Secrets

Required repository secrets for CI:

| Secret | Description |
|--------|-------------|
| `MACOS_SIGNING_CERTIFICATE` | Developer ID Application certificate (p12 base64 encoded) |
| `MACOS_SIGNING_CERTIFICATE_PASSWORD` | Certificate password |
| `NOTARY_KEY` | App Store Connect notary key (AuthKey_.p8) |
| `NOTARY_KEY_ID` | Notary key ID |
| `NOTARY_ISSUER` | Notary issuer ID |

### 5.3 Build Pipeline Steps

1. **Dependency installation**: Install Homebrew packages
2. **Source fetching**: Download CrossOver 26.3 source
3. **Patch application**: Apply Wine patches from `patches/` directory
4. **Wine build**: Compile custom Wine with FEX and DXMT
5. **Runtime packaging**: Package into FineWine.app
6. **Code signing**: Sign with Developer ID certificate
7. **Notarization**: Submit to Apple for notarization
8. **Release publishing**: Upload to GitHub Releases

### 5.4 Nightly and Beta Workflows

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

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
          CODESIGN_ID="Developer ID Application" \
          NOTARIZE=1 \
          NOTARY_PROFILE=finewine-notary \
          scripts/build-finewine.sh app
```text

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make changes** following coding standards
4. **Run tests**: `./scripts/test-finewine-runtime.sh`
5. **Commit changes**: `git commit -m 'Add some feature'`
6. **Push to branch**: `git push origin feature/amazing-feature`
7. **Open a Pull Request**

### 6.2 Contribution Workflow

```bash

# Typical contribution flow

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git
git fetch upstream
git checkout main
git pull upstream main

# Create feature branch

git checkout -b feature/anti-cheat-patch

# Make changes and test

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/test-finewine-runtime.sh

# Commit and push

git add .
git commit -m "Fix ACE-CORE driver issue"
git push origin feature/anti-cheat-patch

# Open PR against main branch

```text

### 6.3 Areas Needing Contributions

Based on project status:

| Area | Status | Contribution needed |
|------|--------|---------------------|
| ARM64 Wine support | Experimental | Port patches, test on Apple Silicon |
| Graphics backends | In progress | DXMT/D3DMetal/DXVK/KosmicKrisp improvements |
| CI/CD pipeline | Active | Add more test coverage, improve signing |
| Documentation | Good | Expand guides, update status notes |
| Test coverage | Moderate | Add game-specific tests |

### 6.3 Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No harassment or discrimination
- Follow project's coding standards
- Credit upstream contributors where due

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| `CrossOver_Endfield_Patch is damaged` | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| Black screen on game launch | Use `-force-d3d11` flag or select DirectX 11 in launcher |
| ACE "driver error 13" | Ensure Rosetta 2 is installed and patched ntdll.so |
| Memory pressure freeze | Quit background apps, cap frame rate at 60 FPS |
| Launcher crash (QtWebEngine) | Use `wine --cx-app` direct path instead of GUI Start |

### 7.2 Debug Logging

```bash

# Capture full failure log

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+loaddll,+seh,+relay" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > ~/endfield-debug/launch.log 2>&1

# Lightweight log

"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

### 7.3 Diagnostic Commands

```bash

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game thread CPU

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"

# Metal HUD

# Patcher: Tools → Metal HUD…

# Script: METAL_HUD=1 ./scripts/create-bottle.sh

```text

### 7.4 Common Error Codes

| Error | Meaning | Fix |
|-------|---------|-----|
| `0xe0000008` | Chromium

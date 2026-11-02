# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Links to Development Tools](#links-to-development-tools)

---

## Development Environment Setup

### Hardware Requirements

- **Apple Silicon Mac** (M1/M2/M3/M4 series) - Intel not supported
- **macOS 15 (Sequoia) or newer** - tested on macOS 27.0 and 26.5
- **24 GB RAM recommended** - 16 GB machines can run but are memory-constrained

### Software Requirements

```bash

# Rosetta 2 (required for x86_64 Wine under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Note: cx-llvm bottle may be unavailable (issue #51); may need to compile bundled clang/LLVM from source

```bash

### Directory Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Key directories

├── docs/              # Technical documentation
├── patches/           # Wine patches (LGPL-2.1-or-later)
├── scripts/           # Build/deploy/launch scripts
├── patcher-app/       # FineWine Patcher.app (SwiftPM GUI)
├── .github/           # CI/CD workflows
└── README.md          # Quick start guide
```bash

### Initial Setup Verification

```bash

# Verify CrossOver 26.3 is installed

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check Rosetta 2 is active

sysctl -n machdep.cpu.brand_string

# Verify Homebrew dependencies

brew list bison flex mingw-w64 pkg-config
```yaml

---

## Coding Standards and Guidelines

### General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims where they matter
- **VERIFIER CAUTION** marks adversarial fact-check downgrades/corrections/refutations
- **macOS unknown** marks claims where primary evidence is Linux/Proton and macOS behavior is inferred
- All code must maintain compatibility with CrossOver 26.3 / Wine 11.0 ABI

### Shell Script Guidelines (`scripts/`)

- Use `set -euo pipefail` for error handling
- All log output goes to `build/<step>.log`; piped/CI output gets plain log
- Set `NO_UI=1` to force plain output for CI
- Use `arch -x86_64 bash` for x86_64 builds under Rosetta 2
- Prefer `git apply` with verification over `patch` command

### Python Script Guidelines (if applicable)

- Follow PEP 8 with 79-character line length
- Use type hints where practical
- Document all functions with docstrings

### Swift Guidelines (patcher-app/)

- Follow Swift API Design Guidelines
- Use `enum` for state machines rather than boolean flags
- Document all public APIs
- Keep UI logic separate from business logic

### Patch Documentation (`patches/`)

- Each patch must have `README.md` explaining origin and licensing
- LGPL-2.1-or-later for Wine modifications
- dw-proton patches retain upstream authors' rights
- Document what each patch fixes and any known limitations

### Documentation Conventions

- Use markdown tables for configuration options
- Code blocks use triple backticks with appropriate language specifiers
- Numbered steps for procedures
- Mermaid diagrams for architecture flows where appropriate

---

## Project Structure and Architecture

### High-Level Architecture

```text
Endfield_FineWine/
├── 🍷 CrossOver Wine (x86_64 under Rosetta 2)
├── 🛡️ Patched Modules (3 core DLLs)
├── 📦 GPTK4/D3DMetal (optional upgrade)
├── 🎮 Game: Arknights: Endfield
└── 📚 Documentation & Scripts
```text

### Core Components

#### 1. Wine Patching System

- **3 core modules swapped** into CrossOver:
  - `ntdll.so` - Rosetta 2 signal fixes + QPC timing
  - `kernel32.dll` - `KiUser*Dispatcher` int3 spoof
  - `ntoskrnl.exe` - 17 `ntoskrnl.exe` em-backports

- **Build process** (`scripts/build-wine.sh`):
  ```bash
  ./scripts/build-wine.sh all          # Full build: deps → fetch → patch → configure → build

# Or step by step:

  ./scripts/build-wine.sh deps       # Homebrew dependencies
  ./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
  ./scripts/build-wine.sh apply      # Apply 24 patches
  ./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
  ./scripts/build-wine.sh build      # make -j
```yaml

#### 2. Module Swap and Deployment

- **`scripts/swap-into-crossover.sh`** deploys patched Wine into CrossOver copy
- Replaces 3 modules, patches bundle identifier, re-signs bundle
- Critical: `@loader_path/../../../lib64` rpath on `ntdll.so` for D3DMetal initialization

#### 3. Graphics Backend System

Three backend options with different performance characteristics:

| Backend | Flag | Rendering | Mods (EFMI) | Performance |
|---------|------|-----------|-------------|-------------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow |

#### 4. Anti-Cheat Architecture

- **Stage 1** (Protector): VMProtect/TenProtect "tpshell" in `EndfieldBase.dll`
  - Fixed by 2 Rosetta 2 bug fixes in `dlls/ntdll/unix/signal_x86_64.c`
  - `0F 1F` NOP-skip + privileged instruction (`mov cr3`) → `PRIV_INSTRUCTION` delivery
- **Stage 2** (ACE): Anti-Cheat Expert kernel driver + user-mode components
  - Ported from dw-proton (Dawn Winery) project
  - 17 `ntoskrnl.exe` backports + int3 dispatcher spoof + QPC timing

### Key Technical Decisions

#### Rosetta 2 Bug Fixes (`signal_x86_64.c`)

1. **NOP skip**: When illegal instruction fault on `0x0F 0x1F`, decode instruction length and increment `RIP` past it
2. **Privileged instruction**: Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, call `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`

#### rpath Critical Fix

```bash

# Without this, cxcompatdb.so silently fails, falling back to wined3d

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

#### Graphics Backend Selection

```bash

# Set bottle backend via cxbottle.conf or environment

CX_GRAPHICS_BACKEND=dxmt ./scripts/create-bottle.sh

# Or per-launch flag

./scripts/launch-endfield.sh -force-d3d11
```text

---

## Testing Procedures

### Test Coverage

The project has `Has Tests: True` per project metadata. Tests are located in:
- `tests/test-msync-waitall.py` - MSync timing tests
- Various test scripts in `scripts/`

### Test Execution

#### Unit Tests

```bash

# Run MSync waitall test

python3 tests/test-msync-waitall.py
```python

#### Integration Tests

The project includes end-to-end verification through the build/deploy pipeline:

```bash

# Full build and deploy test

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Launch game and verify login screen reachable

```text

#### Manual Verification Checklist

- [ ] Game launches past VMProtect protector
- [ ] ACE anti-cheat passes (no driver-error-13)
- [ ] Graphics renders through correct backend
- [ ] Login screen reachable
- [ ] Performance targets met (FPS, memory usage)

### Debug Logging

```bash

# Light debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# With debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children --cx-app "Target.exe"
```bash

### Test Artifacts

- `build/*.log` - Full logs from each build step
- `~/endfield-debug/<timestamp>/` - Debug captures
- `cxlog.txt` - CrossOver process logs

---

## CI/CD Pipeline

### Workflow Overview

The project has `Has CI/CD: True` with the following GitHub Actions:

#### Build Workflow (`.github/workflows/build.yml`)

- CrossOver Wine build and module patching
- Runs on macOS-latest runners
- Produces patched Wine artifacts
- Piped output gets plain log; set `NO_UI=1` to force it

#### Nightly Workflow (`.github/workflows/nightly.yml`)

- Nightly build and test runs
- Ensures build pipeline remains functional
- Triggers on schedule (typically daily)

#### Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

- Generates wiki documentation from docs/
- Runs on changes to documentation files
- Updates the project website

### CI Configuration

```yaml

# .github/workflows/build.yml (excerpt)

name: Build FineWine

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install Dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
          softwareupdate --install-rosetta --agree-to-license
          
      - name: Build Patched Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
          
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
          
      - name: Create Bottle
        run: |
          ./scripts/create-bottle.sh
```python

### Local CI Simulation

```bash

# Simulate CI pipeline locally

export NO_UI=1          # Force plain log output
./scripts/build-wine.sh all 2>&1 | tee build/build.log

# Verify build artifacts

ls build/*.log
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Failure Capture

```bash

# Capture failure for issue reporting

./scripts/01-capture-failure.sh

# Outputs to ~/endfield-debug/<timestamp>/

```html

---

## Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the roadmap** in `docs/09-implementation-roadmap.md`
3. **Complete milestone 1** (capture real failure signature) before compiling
4. **Run experiments** in order (A1→A2→B1→B2→C1) before code changes

### Branch Naming Conventions

```text
feature/xxx-description    # New feature
fix/xxx-description        # Bug fix
docs/xxx-description       # Documentation update
refactor/xxx-description   # Code refactoring
```html

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`

### Pull Request Process

1. **Open draft PR** for discussion before finalizing
2. **Must pass CI** (build + test workflows)
3. **Require 2 approvals** from maintainers
4. **Squash and merge** only after all checks pass

### Code of Conduct

- Be respectful and inclusive
- Assume good faith in discussions
- Focus on technical problems, not personal attacks
- Follow the project's coding standards

### Deprecation Policy

- Deprecated features get 3-month deprecation period
- Documentation updated before removal
- Migration guide provided for breaking changes

---

## Debugging and Troubleshooting Tips

### Common Issues and Solutions

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

```bash

# Fix: Re-seal the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

#### "White/blank screen after game update"

- **Cause**: Game reset renderer to DirectX 12
- **Fix**: Set renderer to DirectX 11 via launcher dropdown or `-force-d3d11` flag
- **Never** overwrite `d3d11/d3d12/dxgi.dll` with apple_gptk copies (breaks unityplayer.dll init, error 1114)

#### "Black window when starting Endfield.exe directly"

- **Not supported**: Direct launches can stop at black window on recent builds
- **Workaround**: Use Gryphline launcher with "Launch with DirectX 11"

#### "ACE 'driver error 13'"

- **Cause**: Patched ntdll.so/ntoskrnl.exe not loading
- **Fix**: Verify you launched the *patched* app, not stock CrossOver
- Run: `./scripts/notproton-register.sh` to verify modules

#### "Game

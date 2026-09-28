# Endfield_FineWine Development Documentation

## Overview

**Endfield_FineWine** is a compatibility layer project that enables running Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. This documentation provides comprehensive guidance for developers contributing to the project, covering environment setup, coding standards, architecture, build processes, and contribution guidelines.

> **Status (2026-09-23): ✅ Working** - Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

---

## 1. Development Environment Setup

### Hardware Requirements

- **Mac**: Apple Silicon (M-series); Intel not supported
- **macOS**: 15 (Sequoia) or newer recommended; tested on 27.0 / 26.5
- **Memory**: 16 GB minimum, 24 GB+ recommended for playable performance

### Software Requirements

| Component | Version/Requirement |
|-----------|---------------------|
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed from CodeWeavers) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Git** | For cloning the repository |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies (may be pulled in)

brew install gphoto2 gst-plugins-base krb5 sane-backends
```text

### Directory Structure

```text
Endfield_FineWine/
├── .github/              # CI/CD workflows
├── docs/                 # Documentation (this directory)
├── patches/              # Wine patches (LGPL-2.1-or-later)
├── scripts/              # Build/deploy/launch scripts
├── patcher-app/          # FineWine Patcher.app (SwiftPM)
├── LICENSE               # MIT for scripts/docs, LGPL for patches
└── README.md             # User-facing quick start
```bash

### Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Environment Verification

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Rosetta 2 is installed

softwareupdate --list-rosetta2

# Check macOS version

sw_vers -productVersion

# Verify architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```python

---

## 2. Coding Standards and Guidelines

### General Conventions

- **Shell scripts**: Use POSIX-compliant syntax where possible; avoid bash-isms
- **Python scripts**: Follow PEP 8; use type hints for new code
- **Markdown**: Follow the project's existing style (see existing docs)
- **Comments**: Document non-obvious decisions; use `# ⚠️` for verifier cautions

### Script Conventions

All scripts in `scripts/` follow these patterns:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Global variables

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

# Logging helper

log() {
    echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')] $*" >&2
}
```python

### Error Handling

- Use `set -euo pipefail` at the top of scripts
- Validate inputs before processing
- Provide clear error messages with troubleshooting guidance
- Exit with non-zero status on failures

### Naming Conventions

- **Scripts**: `kebab-case` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- **Variables**: `snake_case`
- **Constants**: `UPPER_SNAKE_CASE`
- **Patch files**: Descriptive names with version indicators

### Documentation Standards

- Use `[confidence: high/medium/low]` inline on claims
- Mark verifier cautions with `⚠️ VERIFIER CAUTION`
- Reference related docs using cross-links (e.g., `[02](02-dwproton-ace-patches.md)`)
- Use mermaid diagrams for architecture illustrations where appropriate

---

## 3. Project Structure and Architecture

### High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    Armor["Protector Armor (VMProtect / TenProtect)"]
    ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    RosettaFix1["Rosetta Fix 1: 0F 1F NOP skip"]
    RosettaFix2["Rosetta Fix 2: Privileged instr → PRIV_INSTRUCTION"]
    Spoof["kernel32.dll int3 dispatcher spoof"]
    Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    QPC["ntdll.so NtDelayExecution QPC timing"]
    D3DMetal["Apple D3DMetal (DX→Metal)"]
    Metal["Apple Silicon GPU (Metal 3/4)"]
    
    Game --> Armor
    Armor --> RosettaFix1
    RosettaFix1 --> ACE
    ACE --> RosettaFix2
    Armor --> Spoof
    ACE --> Ntoskrnl
    ACE --> QPC
    Game --> Unity["Unity Engine Renderer"]
    Unity --> D3DMetal
    D3DMetal --> Metal
```html

### Core Components

#### 1. **Rosetta 2 Signal Fixes** (`patches/stage1-macos/`)

- Fix #1: Decode and skip multi-byte `0F 1F` NOP faults that Rosetta 2 incorrectly raises as illegal instructions
- Fix #2: Deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` for privileged `mov reg, cr3` instructions

#### 2. **dw-proton ACE Patches** (`patches/stage2-dwproton/`)

- int3-stub spoof for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`
- `ntoskrnl.exe` em-backports (17 kernel function implementations)
- `NtDelayExecution` reimplementation via QPC

#### 3. **Module Swap Architecture**

Instead of rebuilding the entire CrossOver app, the project:
- Builds a minimal 64-bit-only Wine from source
- Swaps only **3 core modules** into CrossOver:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (em-backports)
- Keeps all other libraries (graphics, audio, window management) as stock CodeWeavers binaries

#### 4. **Graphics Pipeline**

- **Primary**: DirectX 11 → D3DMetal → Metal (recommended)
- **Experimental**: Vulkan → MoltenVK (requires patched MoltenVK 1.4.2+)
- **Avoided**: DirectX 12 (vkd3d shader compilation failures → white screen)

#### 5. **RPATH Dependency**

Critical: `ntdll.so` must carry `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → `libgnutls.30.dylib` loading, which enables D3DMetal backend selection.

### Key Files and Directories

| Directory | Purpose |
|-----------|---------|
| `scripts/` | Build, swap, bottle creation, launch, and capture scripts |
| `patches/stage1-macos/` | Rosetta 2 signal handler fixes |
| `patches/stage2-dwproton/` | dw-proton ACE patches |
| `docs/` | Technical documentation and research write-ups |
| `.github/workflows/` | CI/CD pipelines |
| `patcher-app/` | GUI-based FineWine Patcher |
| `build/` | Build output directory (generated) |

### CI/CD Pipeline

The project uses GitHub Actions with the following workflows (defined in `.github/workflows/`):

1. **build.yml** - Builds patched Wine from source
2. **nightly.yml** - Nightly builds and testing
3. **update-wiki.yml** - Generates wiki documentation

Each workflow runs on `macos-latest` and includes steps for:
- Setting up the build environment
- Running the build scripts
- Verifying the patched app
- Publishing artifacts

### Architecture Decisions Documented

- **Why x86_64 under Rosetta 2**: The dw-proton int3 hack is `#ifdef __x86_64__`; a native arm64 CrossOver would not include it
- **Why minimal module swap**: Avoids rebuilding proprietary CrossOver components (D3DMetal, fonts, TLS)
- **Why DirectX 11**: DX12 fails via vkd3d; Vulkan needs newer MoltenVK; DX11 routes directly to D3DMetal

---

## 4. CI/CD Pipeline

### Workflow Overview

The project uses three GitHub Actions workflows:

#### 1. `build.yml` - Patched Wine Build

```yaml
name: Build Patched Wine

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      
      - name: Set up Homebrew
        uses: Homebrew/actions/setup-homebrew@master
      
      - name: Install dependencies
        run: |
          brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
      
      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
      
      - name: Verify build
        run: |

# Check build artifacts

          ls -la build/
```javascript

#### 2. `nightly.yml` - Nightly Builds

Runs daily on the main branch, triggers:
- Wine build
- Module swap into CrossOver
- Basic functionality test

#### 3. `update-wiki.yml` - Documentation Generation

- Runs on each push to main
- Generates wiki from markdown docs
- Updates performance benchmarks
- Syncs release notes

### CI/CD Pipeline Steps (General)

1. **Environment Setup**: Install Homebrew, dependencies
2. **Source Fetch**: Download CrossOver Wine source tarball
3. **Patch Application**: Apply all 24+ patches
4. **Configuration**: `./configure` under `arch -x86_64` (Rosetta host)
5. **Build**: `make -j$(sysctl -n hw.ncpu)`
6. **Deployment**: Swap modules into CrossOver copy
7. **Code Signing**: Ad-hoc re-sign the bundle
8. **Verification**: `codesign --verify --deep --strict`
9. **Artifact Publishing**: Upload build logs, release notes

### Local CI Equivalent

Developers can replicate the CI pipeline locally:

```bash

# Install dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Build Wine

./scripts/build-wine.sh all

# Swap into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh
```text

---

## 5. Contribution Guidelines

### How to Contribute

1. **Fork the repository** and create a branch from `main`
2. **Follow the coding standards** in Section 2
3. **Run the existing test suite** (if applicable; currently `Has Tests: False`)
4. **Submit a Pull Request** with a clear description

### Development Workflow

```bash

# 1. Create a feature branch

git checkout -b feature/your-feature-name

# 2. Make your changes

# - Follow coding standards

# - Add/update documentation as needed

# - Include tests if applicable

# 3. Test your changes locally

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# 4. Commit with descriptive message

git commit -m "feat: add descriptive commit message

- Bullet point 1
- Bullet point 2"

# 5. Push to your fork

git push origin feature/your-feature-name

# 6. Open a Pull Request

# - Fill the PR template

# - Reference any related issues

# - Include screenshots/videos if relevant

```javascript

### PR Requirements

- [ ] Code follows existing style conventions
- [ ] Documentation updated if user-facing behavior changes
- [ ] No existing functionality broken
- [ ] Commit messages follow conventional commits format
- [ ] Related issues referenced in PR description

### Branch Protection Rules

- Main branch requires PR approval
- All CI checks must pass
- No direct pushes to main without maintainer approval

---

## 6. Debugging and Troubleshooting Tips

### Common Issues and Solutions

#### 1. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause**: Bundle seal broken or quarantine xattr present
**Solution**:
```bash

#

# Endfield_FineWine Development Documentation

> **Note**: This documentation covers the development aspects of the Endfield_FineWine project. For user-facing installation and usage guides, see [`installation.md`](installation.md) and [`troubleshooting.md`](troubleshooting.md).

---

## Project Overview

Endfield_FineWine provides compatibility patches to enable **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine build. The project focuses on:

- Patching Wine to bypass VMProtect/TenProtect protector checks
- Implementing ACE (Anti-Cheat Expert) compatibility via dw-proton backports
- Enabling proper graphics translation via Apple's D3DMetal
- Providing build/deployment scripts for end-users

**Key characteristics**:
- Language: Primarily Bash scripts with some Swift (Patcher.app)
- License: MIT for scripts/docs, LGPL-2.1-or-later for Wine patches
- Target: Apple Silicon Macs (M-series) running macOS 15+
- Dependencies: Homebrew packages (bison, mingw-w64, etc.)
- CI/CD: GitHub Actions for builds, nightly testing, and wiki generation

---

## Development Environment Setup

### Prerequisites

| Requirement | Specification | Installation Command |
|-------------|---------------|----------------------|
| **Mac** | Apple Silicon (M-series) | N/A (hardware requirement) |
| **macOS** | 15 (Sequoia) or newer | `sw_vers` |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | [CodeWeavers Store](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Command Line Tools | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Disk Space** | ~5 GB for build tree | N/A |
| **Build Time** | ~10-150 mins (depends on hardware) | N/A |

### Required Homebrew Packages

```bash
brew install bison mingw-w64 meson pkg-config flex
brew install freetype gnutls molten-vk sdl2  # Runtime libs
```bash

> **⚠️ Critical Note**: Homebrew's `bison` must be **≥ 3.0** and placed **ahead of system bison** (2.3) in your PATH. Verify with:
> ```bash
> which bison  # Should NOT return /usr/bin/bison
> ```

### Environment Variables

The build process expects these environment variables (set automatically in scripts):

```bash
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
export CC="$(brew --prefix cx-llvm)/bin/clang"  # If using cx-llvm
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14  # Avoids linker errors
```bash

---

## Project Structure and Architecture

### Directory Layout

```python
Endfield_FineWine/
├── .github/                 # GitHub workflows and scripts
│   ├── scripts/             # Wiki and release note generators
│   └── workflows/           # CI/CD pipelines
├── docs/                    # Technical documentation
│   ├── performance.md       # Hardware specs and benchmarks
│   ├── technical.md         # Deep technical architecture
│   ├── troubleshooting.md   # User issue resolution
│   └── [00-14]*.md          # Research phase documentation
├── patches/                 # Wine patch sets (LGPL-2.1-or-later)
│   ├── stage1-macos/        # Rosetta 2 fixes (NOP skip, priv instr)
│   ├── stage2-dwproton/     # ACE compatibility patches
│   └── moltenvk/            # Experimental Vulkan fixes
├── scripts/                 # Build/deployment/utility scripts
│   ├── build-wine.sh        # Wine build orchestrator
│   ├── swap-into-crossover.sh # Module deployment
│   ├── create-bottle.sh     # Bottle creation
│   ├── launch-endfield.sh   # Game launcher
│   └── 01-capture-failure.sh # Debug log capture
├── patcher-app/             # FineWine Patcher.app (SwiftPM)
└── README.md                # Project overview (user-facing)
```html

### Core Architecture Components

```mermaid
graph TD
    A[Endfield.exe] --> B[VMProtect/TenProtect Protector]
    B -->|0F 1F NOPs| C[Rosetta Fix 1: NOP Skip]
    C --> D[ACE Anti-Cheat]
    D -->|mov cr3 probe| E[Rosetta Fix 2: Priv Instr Handling]
    D --> F[KiUser*Dispatcher Spoof]
    D --> G[Ntoskrnl.exe Backports]
    D --> H[NtDelayExecution QPC Timing]
    A --> I[Unity Engine Renderer]
    I -->|DirectX 11| J[D3DMetal Translation]
    J --> K[Apple Silicon GPU]
```html

#### Key Technical Innovations

1. **Rosetta 2 Signal Handling Fixes** (`dlls/ntdll/unix/signal_x86_64.c`):
  - **NOP Skip**: Decodes and skips multi-byte `0F 1F` NOPs that Rosetta incorrectly faults on
  - **Privileged Instruction Handling**: Uses `is_privileged_instr()` to deliver correct `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3`

2. **ACE Compatibility Port** (from dw-proton):
  - **KiUser*Dispatcher int3 Spoof**: Returns `int3` stubs to defeat environment probing
  - **Ntoskrnl.exe Backports**: 17 kernel function implementations/stubs
  - **NtDelayExecution QPC**: High-resolution timing via `QueryPerformanceCounter`

3. **Surgical Module Swap**:
  - Only 3 Wine modules swapped into CrossOver:
    - `x86_64-unix/ntdll.so` (Rosetta fixes + timing)
    - `x86_64-windows/kernel32.dll` (dispatcher spoof)
    - `x86_64-windows/ntoskrnl.exe` (kernel backports)
  - Preserves CrossOver's graphics stack (D3DMetal/DXMT) and other libraries

4. **Graphics Pipeline**:
  - DirectX 11 → D3DMetal → Metal (recommended path)
  - Experimental Vulkan path via MoltenVK 1.4.2+
  - `LC_RPATH` injection for `cxcompatdb.so` dependency

---

## Coding Standards and Guidelines

### Bash Scripting Conventions

All scripts in `scripts/` follow these standards:

```bash

# Shebang with Rosetta enforcement

# !/usr/bin/env arch -x86_64 bash

# Strict error handling

set -euo pipefail
IFS=$'\n\t'

# Variable safety

[[ -z "${VAR:-}" ]] && { echo "ERROR: VAR not set"; exit 1; }

# Logging conventions

info() { echo "[INFO] $*"; }
warn() { echo "[WARN] $*" >&2; }
error() { echo "[ERROR] $*" >&2; exit 1; }

# Function documentation

# @description: Brief purpose

# @param $1: First parameter description

# @returns: Return value description

function_name() {
    local param1="$1"

# Implementation

}
```bash

### Documentation Standards

- All technical documentation in `docs/` uses Markdown
- Confidence levels tagged inline: `[confidence: high/medium/low]`
- Verifier cautions marked: `⚠️ VERIFIER CAUTION`
- Code blocks specify language for syntax highlighting
- Links use relative paths where possible (`[docs/technical.md](docs/technical.md)`)

### Patch Submission Guidelines

Patches in `patches/` must:
1. Include origin attribution in filename (e.g., `0001-rosetta-nop-skip.diff`)
2. Contain only necessary changes (no whitespace/formatting unrelated to fix)
3. Apply cleanly to target Wine version (`git apply --check`)
4. Be accompanied by explanation in `patches/README.md`
5. Maintain LGPL-2.1-or-later compatibility (cannot be relicensed as MIT)

---

## Build Process

### Full Build Workflow

```bash

# 1. Clone repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Build patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create game bottle

./scripts/create-bottle.sh

# 5. Launch game (via launcher recommended)

open /Applications/CrossOver_Endfield_Patch.app

# In Gryphline launcher: Start ▼ → "Launch with DirectX 11"

```yaml

### Step-by-Step Build Options

| Script | Purpose | When to Use |
|--------|---------|-------------|
| `./scripts/build-wine.sh deps` | Install Homebrew dependencies | First-time setup or after brew updates |
| `./scripts/build-wine.sh fetch` | Download CrossOver 26.3 source | When source needs refresh |
| `./scripts/build-wine.sh apply` | Apply all 24 patches | After source fetch |
| `./scripts/build-wine.sh configure` | Configure 64-bit-only Wine build | Before compilation |
| `./scripts/build-wine.sh build` | Compile Wine with `make -j` | After configuration |
| `./scripts/build-wine.sh clean` | Remove build artifacts | Before rebuild |

### Build Verification

After building, verify module integrity:

```bash

# Check ntdll.so has correct rpath

otool -l build/wine-build64/dlls/ntdll/ntdll.so | grep -A2 -B2 LC_RPATH

# Should show: @loader_path/../../../lib64

# Verify module exports

nm build/wine-build64/dlls/ntdll/ntdll.so | grep -E "wine_get_version|NtDelayExecution"
```python

---

## CI/CD Pipeline

The project uses GitHub Actions for automated builds and documentation generation:

### Workflow Files (`.github/workflows/`)

| Workflow | Trigger | Purpose | Status Badge |
|----------|---------|---------|--------------|
| [`build.yml`](.github/workflows/build.yml) | Push to `main`, `release/*` | Builds patched Wine for latest macOS | ![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg) |
| [`nightly.yml`](.github/workflows/nightly.yml) | Daily at 02:00 UTC | Tests build on latest macOS preview | ![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg) |
| [`update-wiki.yml`](.github/workflows/update-wiki.yml) | Push to `main` | Generates project wiki from `docs/` | ![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg) |

### Build Workflow Details (`build.yml`)

```yaml
name: build
on:
  push:
    branches: [main]
    paths: ['scripts/**', 'patches/**', '.github/workflows/build.yml']
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-15
    env:
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config flex
          brew install freetype gnutls molten-vk sdl2
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Create release asset
        run: |
          mkdir -p release
          cp -r build/CrossOver_Endfield_Patch.app release/
          zip -r Endfield_FineWine-${{ github.sha }}.zip release/
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: patched-crossover
          path: Endfield_FineWine-${{ github.sha }}.zip
```bash

### Nightly Workflow Details (`nightly.yml`)

```yaml
name: nightly
on:
  schedule:
    - cron: '0 2 * * *'  # Daily 02:00 UTC
  workflow_dispatch:

jobs:
  test:
    runs-on: macos-15
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: brew install bison mingw-w64 meson pkg-config flex freetype gnutls molten-vk sdl2
      - name: Build and test
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh

# Basic verification - launches winecfg to confirm swap worked

          "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" --bottle test winecfg
```yaml

### Wiki Generation Workflow (`update-wiki.yml`)

```yaml
name: Update Wiki Documentation
on:
  push:
    branches: [main]
    paths: ['docs/**']

jobs:
  build-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - name: Install dependencies
        run: pip install mkdocs mkdocs-material
      - name: Build wiki
        run: |
          mkdir -p wiki
          cp -r docs/* wiki/
          mkdocs build --site-dir wiki/html
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./wiki/html
```python

---

## Testing Procedures

> **⚠️ Important**: This project **does not include automated test suites** (`Has Tests: False` in project metadata).

### Validation Methods

Instead of automated tests, validation relies on:

1. **Manual Verification Steps**:
  - After build: Launch `winecfg` from patched CrossOver to confirm module swap
  - After bottle creation: Verify bottle settings show `D3DMetal` backend and `MSync` enabled
  - After launch: Confirm game reaches login screen with `using d3dmetal as the graphics backend` in logs

2. **Log Analysis**:
  - Capture debug logs with `DEBUG=light ./scripts/launch-endfield.sh`
  - Verify absence of:
    - `driver error 13` (ACE failure)
    - `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268` (protector fault)
    - `Cannot load DXIL conversion library` (DX

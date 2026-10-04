# Endfield_FineWine Development Documentation

## Project Overview

Endfield_FineWine is a compatibility project that enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine build. The project provides patches to Wine that address Rosetta 2 translation issues and port anti-cheat functionality from Linux's dw-proton project, allowing the game's ACE anti-cheat to function properly on macOS.

**Key Characteristics:**
- **No automated tests** (Has Tests: False)
- **CI/CD pipeline** (Has CI/CD: True)
- **Primary language**: Python (for build/deployment scripts)
- **License**: MIT for scripts/documentation, LGPL-2.1-or-later for Wine patches
- **Target platform**: Apple Silicon Macs (M-series) running macOS 15+ with Rosetta 2

## Development Environment Setup

### Prerequisites

| Requirement | Specification | Installation Command |
|-------------|---------------|----------------------|
| **Mac** | Apple Silicon (M-series); Intel not supported | N/A |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 | `sw_vers` |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) | Manual installation |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) | `xcode-select --install` && `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 | N/A |

### Initial Setup

```bash

# Install prerequisites

xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config

# Enable Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install licensed CrossOver 26.3 from CodeWeavers website

# (Manual download and installation required)

```bash

### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify setup

ls -la

# Should see: README.md, docs/, scripts/, patches/, project-information/, .github/

```python

## Project Structure and Architecture

### Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # Python scripts for CI/CD (wiki/release notes generation)
│   └── workflows/            # GitHub Actions workflows
├── docs/                     # User-facing documentation
│   ├── installation.md       # Detailed setup instructions
│   ├── performance.md        # Hardware specs and performance data
│   ├── troubleshooting.md    # Common issues and solutions
│   ├── technical.md          # Deep technical architecture explanation
│   └── graphics-performance.md # Graphics backend details
├── mod-injection/            # Research on mod loading (XXMI/EFMI)
├── patches/                  # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/         # Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/      # Anti-cheat patches from dw-proton
│   └── moltenvk/             # MoltenVK patches for Vulkan renderer
├── project-information/      # Detailed technical research documentation
├── scripts/                  # Core build/deployment scripts (Python)
│   ├── build-wine.sh         # Main build script
│   ├── swap-into-crossover.sh # Deployment script
│   ├── create-bottle.sh      # Bottle creation script
│   └── launch-endfield.sh    # Game launch helper
├── patcher-app/              # GUI version of the patcher (Swift)
└── README.md                 # Project overview and quick start
```text

### Core Components

1. **Wine Patches** (`patches/`)
  - Stage 1: Rosetta 2 signal handling fixes (`signal_x86_64.c`)
  - Stage 2: dw-proton anti-cheat patches (`ntoskrnl.exe`, `kernel32.dll`)
  - MoltenVK patches for Vulkan renderer support

2. **Build & Deployment Scripts** (`scripts/`)
  - `build-wine.sh`: Fetches, patches, builds Wine from source
  - `swap-into-crossover.sh`: Deploys patched Wine into CrossOver bundle
  - `create-bottle.sh`: Creates and configures the game bottle
  - `launch-endfield.sh`: Launcher helper with debug logging options

3. **Technical Architecture**
  - **Rosetta 2 Fixes**: Two novel signal handling fixes in `ntdll.so`
  - **Anti-Cheat Port**: 17 `ntoskrnl.exe` backports + dispatcher spoof + QPC timing
  - **Module Swap**: Only 3 core Wine modules swapped into CrossOver
  - **Graphics Pipeline**: Direct DX11 → Metal via D3DMetal (recommended)

### Key Technical Details

#### Rosetta 2 Signal Handling Fixes

Located in `patches/stage1-macos/dlls/ntdll/unix/signal_x86_64.c`:
1. **NOP Instruction Fix**: Decodes and skips multi-byte `0F 1F` NOPs that cause illegal instruction faults under Rosetta 2
2. **Privileged Instruction Fix**: Delivers `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

#### Anti-Cheat Components

From `patches/stage2-dwproton/`:
- **ntoskrnl.exe**: 17 kernel function backports/stubs
- **kernel32.dll**: `KiUser*Dispatcher` int3 spoof to defeat tpshell hooks
- **ntdll.so**: `NtDelayExecution` via QPC high-resolution timing loops

#### Graphics Architecture

- **Recommended Path**: DirectX 11 → D3DMetal → Metal (stable, supports DLSS via MetalFX)
- **Experimental Path**: Vulkan → MoltenVK → Metal (requires newer MoltenVK)
- **Not Recommended**: DirectX 12 → vkd3d → Vulkan → Metal (shader compilation fails)

## Coding Standards and Guidelines

### Python Scripts (`scripts/` and `.github/scripts/`)

Based on the existing codebase:

1. **Shell Scripts** (`*.sh`)
  - Use `#!/usr/bin/env bash` shebang
  - Include `set -euo pipefail` for error handling
  - Use descriptive variable names (UPPER_SNAKE_CASE for constants)
  - Include comments explaining non-obvious logic
  - Validate inputs and environment early
  - Use `[[ ]]` for conditionals (bash-specific features)
  - Prefer `$(command)` over backticks for command substitution

2. **Python Scripts** (`.github/scripts/*.py`)
  - Follow PEP 8 style guide
  - Use 4-space indentation
  - Include module-level docstrings
  - Use type hints where beneficial
  - Handle exceptions explicitly
  - Use `if __name__ == "__main__":` for executable scripts
  - Prefer `pathlib` for path manipulation
  - Use logging instead of print statements for non-trivial scripts

### Documentation Standards

1. **Markdown Files**
  - Use `#` for main title, `##` for sections, `###` for subsections
  - Include code fences with language specifiers (```bash, ```python)
  - Use tables for structured data
  - Link to related documents using relative paths
  - Include emojis sparingly for visual scanning (⚠️, ✅, 📝)
  - Keep line lengths under 100 characters where possible

2. **Commit Messages**
  - Use imperative mood ("Add feature" not "Added feature")
  - Keep subject line under 50 characters
  - Include blank line between subject and body
  - Wrap body at 72 characters
  - Reference issues/PRs when applicable (`fixes #123`)

### Licensing Guidelines

1. **Scripts and Documentation** (`scripts/`, `docs/`, `README.md`)
  - MIT License (see [LICENSE](LICENSE))
  - Header comment: `# Copyright (c) [year] [author]. Licensed under MIT.`

2. **Wine Patches** (`patches/`)
  - LGPL-2.1-or-later (inherited from Wine)
  - Cannot be relicensed as MIT
  - Header comment should indicate LGPL origin
  - dw-proton patches retain upstream authors' rights

## Testing Procedures

**This project does not include automated tests** (Has Tests: False).

### Manual Verification Process

1. **Build Verification**
  - After `./scripts/build-wine.sh all`, verify:
    - Build completes without errors
    - Patched modules exist in `build/wine-build64/`
    - `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` have expected sizes

2. **Deployment Verification**
  - After `./scripts/swap-into-crossover.sh`, verify:
    - `/Applications/CrossOver_Endfield_Patch.app` exists
    - `codesign --verify --deep --strict` passes
    - Patched modules have correct install_name_tool rpath

3. **Runtime Verification**
  - Launch game via Gryphline launcher with "Launch with DirectX 11"
  - Verify:
    - Game reaches login screen
    - No "driver error 13" from ACE
    - Graphics backend shows as D3DMetal in logs
    - No immediate crashes or white screens

4. **Regression Checks**
  - After any change, verify:
    - Original CrossOver.app remains unaffected
    - Bottle creation still works
    - Launch helper scripts function correctly
    - No new warnings in build/deployment output

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and delivery. Three workflows are defined in `.github/workflows/`:

### 1. Build Workflow (build.yml)

- **Trigger**: Push to main branch, pull requests
- **Jobs**:
  - `setup`: Install dependencies (Homebrew packages)
  - `build`: Run `./scripts/build-wine.sh all`
  - `test`: Basic verification of build output
  - `artifact`: Upload build artifacts (when applicable)
- **Purpose**: Ensure the build process works consistently

### 2. Nightly Workflow (nightly.yml)

- **Trigger**: Schedule (daily)
- **Jobs**:
  - Same as build workflow but runs on schedule
  - May include additional verification steps
- **Purpose**: Catch regressions due to upstream changes

### 3. Wiki Update Workflow (update-wiki.yml)

- **Trigger**: Push to main branch
- **Jobs**:
  - `generate-wiki`: Run `.github/scripts/generate-wiki.py`
  - `commit-wiki`: Commit generated wiki to repository
- **Purpose**: Keep project documentation synchronized with source

### Workflow Details

```yaml

# Example snippet from build.yml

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
      - uses: actions/checkout@v4
      
      - name: Setup Homebrew
        run: |
          /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
          echo "$HOME/homebrew/bin" >> $GITHUB_PATH
      
      - name: Install dependencies
        run: brew install bison mingw-w64 meson pkg-config
      
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      
      - name: Verify build
        run: |
          test -f build/wine-build64/dlls/ntdll/ntdll.so
          test -f build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
          test -f build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```text

### Artifacts and Releases

- **Build Artifacts**: Patched Wine modules are not distributed due to licensing
- **Release Process**:
  - Tag releases manually (e.g., `v1.0.0`)
  - GitHub Releases page hosts the `FineWine Patcher.app`
  - Release notes generated by `.github/scripts/generate-release-notes.py`
  - Patcher app bundles patched Wine modules (LGPL) and MoltenVK (Apache-2.0)

## Contribution Guidelines

### How to Contribute

1. **Fork the Repository**
  - Create your fork on GitHub
  - Clone locally: `git clone https://github.com/<your-username>/Endfield_FineWine.git`

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
```bash

3. **Make Changes**
  - Follow coding standards outlined above
  - Update documentation as needed
  - Test changes manually (see Testing Procedures)

4. **Submit a Pull Request**
  - Push your branch: `git push origin feature/your-feature-name`
  - Open PR against `main` branch
  - Include clear description of changes
  - Reference any related issues

### What We're Looking For

- **Build/Deployment Improvements**: Make scripts more robust or faster
- **Documentation Updates**: Clarify instructions, add new troubleshooting tips
- **Platform Support**: Testing on newer Mac chips/macOS versions
- **Bug Fixes**: Address issues in build/deployment process
- **Performance Optimizations**: Improve build times or runtime performance

### What We're Not Looking For

- **Game Modifications**: This project does not modify game files
- **Anti-Cheat Bypassing**: Patches only enable legitimate anti-cheat function
- **Redistribution of Proprietary Software**: Do not include CrossOver, Wine, or game files
- **DRM Circumvention Tools**: This is compatibility work only

### Code Review Process

1. **Automatic Checks**
  - CI/CD pipeline runs on all PRs
  - Must pass build verification
  - No severe warnings in output

2. **Manual Review**
  - At least one maintainer reviews changes
  - Checks for adherence to coding standards
  - Verifies documentation is updated
  - Ensures no licensing violations

3. **Merge Criteria**
  - All CI checks pass
  - No outstanding concerns from reviewers
  - Changes align with project goals
  - Documentation is complete and accurate

## Debugging and Troubleshooting Tips

### Common Build Issues

| Symptom | Solution |
|---------|----------|
| `bison: command not found` | Install bison ≥3.0: `brew install bison` and ensure `/opt/homebrew/bin` is before `/usr/bin` in PATH |
| `mingw-w64: command not found`

# Endfield_FineWine — Development Documentation

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools](#development-tools)

---

## Development Environment Setup

### Hardware Requirements

| Requirement | Specification |
|------------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Memory** | 16 GB minimum; 24 GB recommended for optimal performance |

### Software Dependencies

```bash

# Rosetta 2 (required for x86_64 Wine under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```bash

### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Initialize submodules if needed

git submodule update --init --recursive

# Verify the build environment

./scripts/build-wine.sh deps  # Install Homebrew dependencies
```text

### CrossOver Requirements

- **CrossOver 26.3** specifically (licensed from CodeWeavers)
- Must match the Wine ABI version built by this project
- Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover)

---

## Coding Standards and Guidelines

### Python Script Conventions

All scripts in `.github/scripts/` follow these conventions:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Exit on error, undefined variables, and pipe failures

# Use strict mode for robust error handling

# Standard logging pattern

log_info() {
    echo "[INFO] $1" >&2
}

log_error() {
    echo "[ERROR] $1" >&2
    exit 1
}
```python

### Shell Script Guidelines

1. **Error Handling**: Always use `set -euo pipefail`; check exit codes explicitly
2. **Idempotency**: Scripts should be safe to re-run without adverse effects
3. **Documentation**: Include usage comments and `--help` support where applicable
4. **Path Handling**: Use absolute paths or resolve relative to script location
5. **Environment Variables**: Document all required env vars in script headers

### Python Script Specifics

The repository contains these Python scripts:
- `.github/scripts/generate-wiki.py`
- `.github/scripts/generate-release-notes.py`
- `tests/test-msync-waitall.py`

**Style guidelines:**
- Follow PEP 8 with 79-character line length
- Use type hints where beneficial
- Include docstrings for all functions
- Use f-strings for string formatting
- Handle exceptions gracefully with meaningful error messages

### Documentation Standards

- All markdown files follow the project's convention of `[confidence: high/medium/low]` tags
- Use `⚠️` for warnings and important notes
- Maintain consistent heading hierarchy (ATX style, `# ` for top-level)
- Code blocks use triple backticks with appropriate language specification
- Inline code uses single backticks

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   └── scripts/
│       ├── generate-wiki.py
│       ├── generate-release-notes.py
│       └── test-msync-waitall.py
├── docs/
│   ├── technical.md
│   ├── performance.md
│   ├── installation.md
│   ├── troubleshooting.md
│   └── ... (additional research docs)
├── patches/
│   ├── stage1-macos/          # Rosetta 2 bug fixes
│   └── stage2-dwproton/       # ACE anti-cheat patches
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ... (additional deployment scripts)
├── patcher-app/              # FineWine Patcher.app (SwiftPM)
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```text

### Core Architecture

The project implements a **custom-patched CrossOver Wine** that enables Arknights: Endfield to run on Apple Silicon macOS. Key components:

1. **Rosetta 2 Bug Fixes** (2 novel discoveries):
  - `0F 1F` multi-byte NOP exception loop skipping
  - Privileged `mov cr3` opcode classification fix

2. **Anti-Cheat Port** (from dw-proton/Dawn Winery):
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof
  - High-resolution QPC timing loops

3. **Surgical Module Swap**:
  - Only 3 Wine modules swapped (ntdll.so, kernel32.dll, ntoskrnl.exe)
  - All other libraries remain stock CodeWeavers binaries
  - `LC_RPATH` corrections for D3DMetal initialization

4. **Graphics Translation Pipeline**:
  - DXMT (`-force-d3d11`) — D3D11→Metal translation
  - D3DMetal — Apple's Game Porting Toolkit backend
  - DXVK + MoltenVK — Vulkan→Metal path (experimental)

### Module Swap Architecture

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Backend Selection

CrossOver 26 exposes five per-bottle backends:
- `Auto` | `DXMT` | `D3DMetal` | `DXVK` | `Wine (wined3d)`

Key configuration keys (`cxbottle.conf`):
- `CX_GRAPHICS_BACKEND` — primary backend selector
- `DXMT_ENABLE_NVEXT` — DLSS enable flag
- `WINEMSYNC` — Mach-semaphore sync toggle
- `D3DM_ENABLE_METALFX` — MetalFX DLSS toggle

---

## Testing Procedures

### Test Suite

The project includes these test scripts:

```bash

# Run the msync waitall test

./scripts/test-msync-waitall.py

# Expected: validates Mach semaphore synchronization behavior

# Under: CrossOver bottle with MSync enabled

```bash

### Manual Testing Protocol

1. **Build Validation**:
   ```bash
   ./scripts/build-wine.sh all

# Verify: successful Wine build under arch -x86_64

```bash

2. **Deployment Validation**:
   ```bash
   ./scripts/swap-into-crossover.sh

# Verify: patched app launches without signature errors

```bash

3. **Bottle Creation**:
   ```bash
   ./scripts/create-bottle.sh

# Verify: "Arknights Endfield" bottle created with correct settings

```bash

4. **Game Launch**:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app

# Or: ./scripts/launch-endfield.sh

# Verify: Game reaches login screen, renders through D3DMetal

```python

### Test Coverage

- **Unit Tests**: Python scripts in `.github/scripts/`
- **Integration Tests**: Full build → swap → bottle → launch pipeline
- **Performance Tests**: FPS targets per hardware tier (see `performance.md`)
- **Thermal Tests**: Temperature monitoring under sustained load

### Known Test Scenarios

| Scenario | Expected Outcome |
|----------|-----------------|
| M4 Pro, 24 GB, Max Settings | ~120 FPS with DXMT + `-force-d3d11` |
| M3 / macOS 26.5 | ~60 FPS with D3DMetal fallback |
| Base M1/M2/M3 / 16 GB | ~45–60 FPS with medium/low settings |
| MacBook Air | ❌ Not recommended (no active cooling) |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project has three active workflows visible in the README badges:

1. **Build Workflow** (`build.yml`):
  - Triggers on push to main branch
  - Builds patched Wine from source
  - Runs on `macos-latest` runner
  - Artifacts: built Wine binaries

2. **Nightly Workflow** (`nightly.yml`):
  - Daily builds of latest patches
  - Tests nightly builds against current CrossOver
  - Generates release notes

3. **Wiki Documentation Workflow** (`update-wiki.yml`):
  - Regenerates wiki from docs/
  - Publishes to GitHub Pages
  - Keeps documentation in sync with code

### CI Pipeline Stages

```yaml

# Simplified .github/workflows/build.yml structure

name: Build

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Dependencies
        run: ./scripts/build-wine.sh deps
      - name: Fetch CrossOver Source
        run: ./scripts/build-wine.sh fetch
      - name: Apply Patches
        run: ./scripts/build-wine.sh apply
      - name: Configure Build
        run: ./scripts/build-wine.sh configure
      - name: Build Wine
        run: ./scripts/build-wine.sh build
      - name: Verify Build
        run: ./scripts/verify-build.sh
```yaml

### Nightly Build Process

1. Triggered at 02:00 UTC daily
2. Pulls latest patch set from `patches/` directory
3. Builds Wine with current patch set
4. Runs basic smoke test (Wine --version)
5. Publishes build artifacts as workflow artifacts
6. Updates wiki documentation if changes detected

### Release Process

1. **Branch**: Create `release/x.x.x` branch from `main`
2. **Tag**: `git tag vx.x.x && git push origin vx.x.x`
3. **CI**: Workflows run on tag push
4. **Artifacts**:
  - `FineWine Patcher.app` bundle
  - Patched Wine binaries
  - Release notes (`generate-release-notes.py`)
5. **Publish**: Create GitHub Release with attached artifacts

### CI/CD Configuration

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 02:00 UTC
  workflow_dispatch:  # Allow manual trigger

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Environment
        run: |
          softwareupdate --install-rosetta --agree-to-license
          brew update
      - name: Build
        run: |
          ./scripts/build-wine.sh all
      - name: Test
        run: |
          ./scripts/swap-into-crossover.sh

# Basic launch test

      - name: Publish Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: nightly-build
          path: /Applications/CrossOver_Endfield_Patch.app
```text

---

## Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the existing documentation** in `docs/` and `project-information/`
3. **Set up development environment** as described in `Development Environment Setup`
4. **Run the build pipeline** to verify your environment works

### Branch Workflow

```bash

# Standard contribution workflow

git checkout -b feature/short-description

# ... make changes ...

git commit -m "feat: concise description of change"
git push origin feature/short-description

# Open Pull Request

# - Fill PR template

# - Link to any related issues

# - Ensure CI passes

# - Get review from maintainers

```html

### Commit Message Convention

```html
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```html

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semi colons, etc.
- `refactor`: Code refactoring
- `test`: Adding missing tests
- `chore`: Updating build scripts, etc.

### Pull Request Requirements

1. **Scope**: Changes must be focused and single-purpose
2. **Tests**: Add or update tests for new functionality
3. **Documentation**: Update relevant docs for user-visible changes
4. **CI**: All CI checks must pass
5. **No Rebase**: Squash commits if requested, but don't rebase public branches
6. **Respond to Feedback**: Address reviewer comments promptly

### Code of Conduct

- Be respectful and inclusive
- Assume good faith in discussions
- Focus on the code/technical merits, not personal attacks
- Follow the project's code of conduct (see `CONTRIBUTING.md`)

---

## Debugging and Troubleshooting Tips

### Common Failures and Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Version mismatch | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle |
| **"ACE "driver error 13""** | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths and that you launched the *patched* app |
| **Launcher crashes immediately** | QtWebEngine renderer failure | Use `scripts/launch-endfield.sh` or direct `wine --cx-app` path |
| **White/blank screen after game update** | Renderer reset to Vulkan/DX12 | Re-select DirectX 11 via launcher dropdown or `-force-d3d11` |
| **Black screen on later launches** | Corrupted registry data | Delete `HKCU\\Software\\Gryphline\\Endfield` via CrossOver → Run Command →

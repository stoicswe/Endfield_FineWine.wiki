# Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Build Process](#build-process)
6. [Testing](#testing)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Release Process](#release-process)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Code Review Procedures](#code-review-procedures)
12. [Development Tools and Resources](#development-tools-and-resources)

---

## Overview

Endfield_FineWine is a project that provides patches and tooling to run **Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine. The project combines low-level Rosetta 2 bug fixes, ports of the dw-proton anti-cheat compatibility patches, and a suite of automation scripts and a Swift-based patcher application.

This document is intended for developers and contributors. It covers environment setup, build instructions, testing, CI/CD, and contribution workflows.

---

## Development Environment Setup

### Hardware & OS Requirements

- **Mac with Apple Silicon** (M1/M2/M3/M4/M5 series). Intel Macs are **not** supported.
- **macOS 15 (Sequoia) or newer** (tested on macOS 26.5 and 27.0).
- **Rosetta 2** must be installed (required for running x86_64 Wine under translation):
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash

### Required Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Xcode Command Line Tools** | C compiler, linker, and other low-level utilities | `xcode-select --install` |
| **Homebrew** | Package manager for macOS | Follow instructions at [brew.sh](https://brew.sh) |
| **Git** | Version control | Included with Xcode CLT or via Homebrew |
| **CrossOver 26.3** | The base Wine environment (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) | Purchase/download |
| **Apple Game Porting Toolkit 4** (optional) | For improved D3DMetal performance | Download from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/) |

### Homebrew Dependencies

The build process requires several libraries and tools. Install them with Homebrew:

```bash

# Build tools

brew install bison meson pkg-config mingw-w64 flex

# Wine dependencies

brew install freetype gnutls molten-vk sdl2

# Additional tools (may be needed for scripts)

brew install git
```bash

> **Note:** `bison` version must be ≥ 3.0 and ahead of the system bison (2.3). Homebrew's bison satisfies this.

### Environment Configuration

The build scripts expect certain environment variables. The main entry point `scripts/build-wine.sh` sets up the environment internally, but for manual steps you may need:

```bash
export PATH="/opt/homebrew/bin:$PATH"
export HOMEBREW_PREFIX="/opt/homebrew"
```bash

### CrossOver Installation

- Install **CrossOver 26.3** from CodeWeavers. The patched modules must match the Wine 11.0 ABI.
- The build scripts will copy and patch a **clone** of `/Applications/CrossOver.app`, leaving the original untouched.

---

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/          # Utility scripts for issues, releases, wiki
│   └── workflows/        # CI/CD workflows
├── build/                # Build artifacts and logs
├── docs/                 # User-facing documentation
├── patches/              # Wine patch series (LGPL)
├── patcher-app/          # FineWine Patcher.app (Swift)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── scripts/              # Build, swap, bottle, launch scripts
├── tests/                # Python tests
├── mod-injection/        # Modding research sub-package
├── project-information/  # Engineering research docs
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```python

### High-Level Architecture

The project follows a **three-stage pipeline**:

1. **Build patched Wine** – Compiles a minimal 64-bit Wine (x86_64, under Rosetta 2) from CrossOver 26.3 source, applying a series of patches:
  - **Rosetta 2 signal handling fixes** (`patches/x64/stage1-macos/`)
  - **dw-proton anti-cheat ports** (`patches/x64/stage2-dwproton/`)
  - **ACE-CORE driver compatibility** (`patches/x64/stage2-dwproton/ace-core/`)

2. **Swap modules into CrossOver** – Copies only three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a clone of CrossOver.app, along with additional support files (lsass.exe, wineserver, nsi.dll). The bundle is re-signed ad-hoc and sealed.

3. **Create bottle and install game** – Creates a Windows 11 64-bit bottle with the correct graphics backend (D3DMetal/DXMT), MSync, and upscaling settings. The game is installed via the Gryphline launcher.

```mermaid
flowchart TD
    A[Build patched Wine] --> B[Swap into CrossOver]
    B --> C[Create bottle & install game]
    C --> D[Launch Endfield.exe]
```bash

### Key Components

| Component | Language | Purpose |
|-----------|----------|---------|
| `scripts/build-wine.sh` | Bash | Orchestrates the full Wine build |
| `scripts/swap-into-crossover.sh` | Bash | Deploys patched modules into CrossOver |
| `scripts/create-bottle.sh` | Bash | Configures a game bottle |
| `patcher-app/` | Swift | GUI for patching, bottle creation, mod chaining |
| `patches/` | Diff files | Wine patch series (LGPL-2.1) |
| `.github/workflows/` | YAML | CI/CD pipelines |

---

## Coding Standards and Guidelines

### General Principles

- **Readability first.** Code should be self-documenting with clear variable names and concise comments explaining *why*, not *what*.
- **Consistent formatting.** Follow the existing style of each language:
  - **Shell scripts:** Use `set -euo pipefail`, double-quote variables, and follow the style of `scripts/*.sh`.
  - **Python:** Follow PEP 8 (line length 100, docstrings for public functions). Existing scripts in `.github/scripts/` and `patcher-app/scripts/` are the reference.
  - **Swift:** Use Swift's API design guidelines (concise but clear). The `patcher-app/Sources/` tree is the reference.
- **Idempotency:** Build and patching scripts must be safe to re-run. State is tracked via backups (`.cxorig`) and marker files.
- **Error handling:** Scripts should fail fast with actionable error messages. Use `set -e` and explicit `exit 1` on critical failures.

### Patch Guidelines

- All Wine patches must apply cleanly against the target Wine version (currently CrossOver 26.3 / Wine 11.0).
- Patches should be split into logical files with descriptive names (e.g., `0001-rosetta-nop-skip.patch`).
- Include a `patches/README.md` documenting each patch's purpose and provenance (LGPL vs. GPL).

### Testing Conventions

- Unit tests should be written in the same language as the code they test (Python tests in `tests/`, Swift tests in `patcher-app/Tests/`).
- Tests must be runnable with a single command (e.g., `python -m pytest tests/`, `swift test --package-path patcher-app`).
- Integration tests that require a full CrossOver build should be marked with a tag (e.g., `@pytest.mark.integration`) and skipped by default.

---

## Build Process

### Building the Patched Wine

The primary build script is `scripts/build-wine.sh`. It supports several sub-commands:

```bash

# Full build (deps -> fetch -> apply -> configure -> build)

./scripts/build-wine.sh all

# Individual steps

./scripts/build-wine.sh deps         # Install Homebrew dependencies
./scripts/build-wine.sh fetch        # Download CrossOver 26.3 source
./scripts/build-wine.sh apply        # Apply all patches
./scripts/build-wine.sh configure    # Configure the build (64-bit only)
./scripts/build-wine.sh build        # Compile (make -j)
```python

The script renders a live dashboard in the terminal. For CI/CD or piped output, set `NO_UI=1` to get plain logs. Full logs are always written to `build/<step>.log`.

**Estimated build time:** ~20–60 minutes on a 10-core M4; longer on fewer cores.

### Swapping into CrossOver

After a successful build, deploy the patched modules:

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` to a staging folder.
2. Swaps the three core modules (plus optional support files).
3. Adds the required `LC_RPATH` to `ntdll.so`.
4. Re-seals the bundle with an ad-hoc signature.
5. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`.

Optional flags:
```bash

# Include GPTK4 / D3DMetal 4 upgrade

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh

# Apply mod-chain support for EFMI

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

### Creating a Bottle

Once the patched app exists, create the game bottle:

```bash
./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle named "Arknights Endfield" with D3DMetal, DLSS (MetalFX), and MSync enabled. To update an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

### Building the Patcher App (Swift)

The patcher application is built with Swift Package Manager:

```bash
cd patcher-app
swift build
```bash

For release:

```bash
swift build -c release
```python

---

## Testing

### Unit Tests

**Python tests** (in `tests/`):

```bash
python -m pytest tests/ -v
```python

**Swift tests** (for the patcher app):

```bash
cd patcher-app
swift test
```bash

The Swift test suite includes:
- Mod chain apply/revert idempotency tests
- Backend parsing tests
- CRLF preservation tests

### Integration Tests

Integration tests require a full build environment. They are typically run manually or in CI:

```bash

# Run the Wine build and verify it produces expected modules

./scripts/build-wine.sh all && ./scripts/verify-build.sh

# Swap and verify the patched app launches a trivial program

./scripts/swap-into-crossover.sh && ./scripts/verify-patched-app.sh
```text

### Manual Testing

For end-to-end verification, follow the user guide in `docs/installation.md`. The key acceptance criteria:
- Patched CrossOver launches without "damaged app" errors.
- Game bottle creates successfully.
- Endfield.exe reaches the login screen.

---

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration. Workflows are defined in `.github/workflows/`.

### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push / PR | Builds patched Wine, runs unit tests, uploads artifacts |
| `nightly.yml` | Schedule (daily) | Nightly build with latest patches, publishes pre-release |
| `update-wiki.yml` | Push

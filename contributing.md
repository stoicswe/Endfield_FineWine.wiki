# Endfield_FineWine Development Documentation

## Overview

Endfield_FineWine is a project that enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine implementation. The project provides patches to Wine that address compatibility issues with the game's VMProtect/TenProtect protector and ACE anti-cheat system, allowing the game to run via Apple's D3DMetal graphics backend.

**Important Notes:**
- This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game
- Users must bring their own licensed copies of each component
- The project focuses on providing patches, scripts, and documentation to build and deploy the necessary modifications

## Development Environment Setup

### System Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 and 26.5 |
| **Rosetta 2** | Required | Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2** specifically | Licensed version from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Required | Install via: `xcode-select --install` |
| **Homebrew** | Required | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For the build tree |
| **Build Time** | ~20-60 min | On a 10-core M4; longer on fewer cores |

### Required Dependencies (Homebrew)

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libs

brew install freetype gnutls molten-vk sdl2

# Additional workflow dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

> **⚠️ Critical Note on bison:** Homebrew's `bison` must be **≥ 3.0** and placed ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### Environment Setup

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14  # Avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

## Project Structure and Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   └── workflows/              # CI/CD workflows
│       ├── build.yml           # Build Wine and create patches
│       ├── nightly.yml         # Nightly builds
│       └── update-wiki.yml     # Generate documentation wiki
├── docs/                       # Documentation files
│   ├── installation.md         # Setup and installation guide
│   ├── troubleshooting.md      # Common issues and solutions
│   ├── graphics-performance.md # Graphics backend guidance
│   ├── 13-working-solution.md  # Technical details of the working solution
│   └── ...                     # Other technical documentation
├── patches/                    # Wine patches
│   ├── stage1-macos/           # Rosetta 2-specific fixes
│   └── stage2-dwproton/        # dw-proton ACE compatibility patches
├── scripts/                    # Build and deployment scripts
│   ├── build-wine.sh           # Build patched Wine
│   ├── swap-into-crossover.sh  # Deploy patches into CrossOver
│   ├── create-bottle.sh        # Create game bottle
│   └── launch-endfield.sh      # Launch the game with proper settings
└── README.md                   # Quick start guide
```yaml

### Architecture Overview

Endfield_FineWine follows a modular approach to solving compatibility issues:

1. **Patch Generation**: Custom Wine patches addressing specific compatibility issues
2. **Build Process**: Compiling a modified Wine from CrossOver source
3. **Deployment**: Swapping patched modules into a CrossOver application bundle
4. **Configuration**: Setting up the game bottle with appropriate graphics settings
5. **Execution**: Launching the game through the patched CrossOver instance

#### Key Architectural Components

1. **Wine Patches**:
  - Stage 1 (macOS-specific): Fixes Rosetta 2 translation issues
  - Stage 2 (dw-proton): Addresses ACE anti-cheat compatibility

2. **CrossOver Integration**:
  - Minimal Wine build (64-bit only, as Endfield is 64-bit exclusive)
  - Surgical swap of only 3 critical modules:
    - `x86_64-unix/ntdll.so` (Rosetta signal fixes + NtDelayExecution)
    - `x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
    - `x86_64-windows/ntoskrnl.exe` (ACE kernel API em-backports)

3. **Graphics Backend**:
  - Utilizes CrossOver's bundled D3DMetal (or optional GPTK4)
  - Requires game to run in DirectX 11 mode for compatibility

4. **Bottle Configuration**:
  - Windows 11 64-bit bottle
  - D3DMetal backend enabled
  - DLSS and MSync enabled for optimal performance

## Coding Standards and Guidelines

### Patch Development Standards

1. **Patch Format**:
  - All patches must be in Git format (`git apply` compatible)
  - Include clear commit messages explaining the problem and solution
  - Follow Wine's coding style guidelines

2. **Platform-Specific Code**:
  - Use `#ifdef __x86_64__` guards for x86_64-specific code
  - Avoid architecture-specific assumptions where possible
  - Document any Rosetta 2-specific behaviors

3. **Error Handling**:
  - Implement proper error checking for system calls
  - Log debug information when appropriate (controlled via debug flags)
  - Handle edge cases in instruction decoding (e.g., NOP length calculation)

4. **Performance Considerations**:
  - Minimize overhead in hot paths (e.g., exception handlers)
  - Avoid unnecessary system calls in timing-sensitive code
  - Consider impact of Rosetta 2 translation on performance-critical code

### Scripting Guidelines

1. **Shell Scripts**:
  - Use `#!/usr/bin/env bash` shebang
  - Include `set -euo pipefail` for robust error handling
  - Document all parameters and return values
  - Use meaningful variable names
  - Include error handling for common failure modes

2. **Python Scripts** (`.github/scripts/generate-wiki.py`):
  - Follow PEP 8 style guidelines
  - Include type hints where beneficial
  - Handle file I/O errors gracefully
  - Use logging instead of print statements for debugging

### Documentation Standards

1. **Markdown Format**:
  - Use consistent heading hierarchy (H1, H2, H3, etc.)
  - Include code blocks with appropriate syntax highlighting
  - Use tables for structured data
  - Add warnings and notes using blockquotes or admonitions

2. **Technical Documentation**:
  - Clearly separate user-facing guides from developer documentation
  - Include confidence levels for technical claims (`[confidence: high/medium/low]`)
  - Mark unverified claims with appropriate cautions (`⚠️ VERIFIER CAUTION`)
  - Provide reproduction steps for issues and solutions

## CI/CD Pipeline

Endfield_FineWine uses GitHub Actions for continuous integration and delivery. The pipeline consists of three workflows:

### 1. Build Workflow (`.github/workflows/build.yml`)

**Purpose**: Build the patched Wine and create release artifacts

**Triggers**:
- Push to main branch
- Pull request to main branch
- Manual dispatch

**Jobs**:
1. **Setup**: Checkout repository, set up macOS environment
2. **Dependencies**: Install required Homebrew packages
3. **Build Wine**: Execute `./scripts/build-wine.sh all`
4. **Artifacts**: Upload built Wine binaries as workflow artifacts
5. **Release**: Create GitHub release with patcher application (if on tag)

### 2. Nightly Workflow (`.github/workflows/nightly.yml`)

**Purpose**: Create nightly builds for testing latest changes

**Triggers**:
- Daily schedule (00:00 UTC)
- Weekly schedule

**Jobs**:
Similar to build workflow but:
- Uses latest CrossOver source (if available)
- Creates pre-release artifacts labeled as "nightly"
- Does not create official GitHub releases

### 3. Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

**Purpose**: Automatically generate and update project documentation wiki

**Triggers**:
- Push to docs/ directory
- Manual dispatch

**Jobs**:
1. **Setup**: Checkout repository
2. **Generate Wiki**: Run `.github/scripts/generate-wiki.py`
3. **Update Wiki**: Push generated documentation to project wiki branch

### Workflow Details

All workflows run on:
- `macos-latest` (currently macOS 14 or newer)
- Apple Silicon runners (when available) or Intel with Rosetta 2

**Environment Variables**:
- `GPTK_DIR`: Optional path to Game Porting Toolkit for D3DMetal upgrades
- `SKIP_GPTK`: Set to 1 to use stock D3DMetal instead of GPTK
- `DEBUG`: Set to 1 for verbose build logging

**Artifacts**:
- Built Wine binaries (`wine64`, `wine32on64` if applicable)
- Patcher application (FineWine Patcher.app)
- Build logs and documentation

## Contribution Guidelines

### How to Contribute

1. **Fork the Repository**
  - Create your own fork of Endfield_FineWine
  - Clone your fork locally: `git clone <your-fork-url> Endfield_FineWine`

2. **Create a Feature Branch**
  - `git checkout -b feature/your-feature-name`
  - Use descriptive branch names (fix/, feature/, docs/, etc.)

3. **Make Changes**
  - Follow coding standards outlined above
  - Update documentation as needed
  - Test your changes thoroughly

4. **Submit a Pull Request**
  - Push your branch: `git push origin feature/your-feature-name`
  - Open a PR against the main branch
  - Include clear description of changes and motivation
  - Reference any related issues

### Contribution Types

#### Code Contributions

- **Patches**: Improve existing Wine patches or add new ones

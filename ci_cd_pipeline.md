# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Project Structure and Architecture](#project-structure-and-architecture)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#ci-cd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools Links](#development-tools-links)

---

## Development Environment Setup

To set up a development environment for Endfield_FineWine, you'll need the following:

### System Requirements

- **Hardware**: Apple Silicon (M-series) Mac - Intel Macs are **not supported**
- **Operating System**: macOS 15 (Sequoia) or newer (tested on 27.0 / 26.5)
- **Rosetta 2**: Required for running x86_64 Wine under translation
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash

### Required Software

- **CrossOver**: Version 26.3 specifically (licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Development Tools**:
  - Xcode Command Line Tools: `xcode-select --install`
  - Homebrew: [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`)
- **Disk Space**: ~5 GB for the build tree
- **Build Time**: ~10 minutes on a 10-core M4, longer on fewer cores (1.5–2.5 hours on the 3-vCPU CI runner)

### Homebrew Dependencies

Install these via Homebrew for the build toolchain:
```bash

# Toolchain dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries (optional but recommended)

brew install freetype gnutls molten-vk sdl2
```bash

> **Note**: The `bison` version must be ≥ 3.0 and placed ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### Initial Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```python

---

## Project Structure and Architecture

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/          # Python helper scripts (generate-wiki.py, generate-release-notes.py)
│   └── workflows/        # GitHub Actions CI/CD workflows
├── docs/                 # Comprehensive technical documentation
├── patches/              # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/     # Rosetta 2 signal handling fixes
│   └── stage2-dwproton/  # dw-proton anti-cheat patches
├── scripts/              # Build and deployment scripts
│   ├── build-wine.sh     # Wine build orchestration
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── 01-capture-failure.sh
├── patcher-app/          # GUI application (SwiftPM)
├── README.md             # Quick start guide
├── LICENSE               # MIT (scripts/docs), LGPL-2.1-or-later (patches)
└── CONTRIBUTING.md       # Contribution guidelines
```javascript

### Key Architectural Components

1. **Minimal Wine Build**: 64-bit-only Wine built with standard toolchain (no `win32on64` needed as Endfield is 64-bit only)
2. **Surgical Module Swap**: Only 3 core modules are swapped into CrossOver:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (17 kernel function backports)
3. **Dynamic Linking**: `@loader_path/../../../lib64` rpath injected into `ntdll.so` for D3DMetal compatibility
4. **Graphics Pipeline**: Direct DirectX 11 → Metal via Apple's D3DMetal (GPTK)

---

## Coding Standards and Guidelines

### Shell Scripts

- Use `#!/usr/bin/env bash` shebang
- Follow Google Shell Style Guide principles:
  - Indentation: 2 spaces
  - Line length: 80 characters (soft limit)
  - Meaningful variable names
  - Error handling with `set -euo pipefail` where appropriate
- Example from `scripts/build-wine.sh`:
  ```bash

# !/usr/bin/env bash

  set -euo pipefail
  
  usage() {
    echo "Usage: $0 {deps|fetch|apply|configure|build|all}"
    exit 1
  }
```python

### Python Scripts (.github/scripts/)

- Follow PEP 8 where applicable
- Use type hints for function signatures
- Include module-level docstrings
- Example structure:
  ```python
  """Generate wiki documentation from source files.
  
  This script converts markdown documentation files to GitHub wiki format.
  """
  
  import os
  import sys
  from pathlib import Path
  
  def main() -> int:

# Implementation

      return 0
  
  if __name__ == "__main__":
      sys.exit(main())
```text

### Documentation

- Use markdown with clear heading hierarchy (`#` for main sections, `##` for subsections, etc.)
- Include code examples with appropriate syntax highlighting
- Use `[confidence: high/medium/low]` tags for technical claims (as seen in subsystem docs)
- Mark uncertain information with `⚠️ VERIFIER CAUTION` notes

### Patch Files (Wine Modifications)

- Maintain LGPL-2.1-or-later compatibility
- Include clear commit-style messages in patch headers
- Follow Wine coding style:
  - 4-space indentation
  - K&R brace style
  - Meaningful comments for non-obvious logic
- Example from patches:
  ```c
  /* Rosetta 2 fix: Skip multi-byte 0F 1F NOPs that fault incorrectly */
  case 0x1F: {
      /* Decode NOP length and advance RIP */
      /* ... */
      break;
  }
```python

---

## Testing Procedures

**Important**: This project **does not maintain an automated test suite**.

- **Has Tests**: False (explicitly stated in project information)
- Validation is performed through:
  1. **Manual testing** of the build and deployment process
  2. **CI pipeline verification** (builds and basic functionality checks)
  3. **User-reported issues** and community feedback
  4. **Regression testing** against known working configurations

When contributing changes, please:
1. Test your changes manually following the [Build and Release Processes](#build-and-release-processes)
2. Verify basic functionality: build succeeds, modules swap correctly, CrossOver launches
3. Check for regressions in related functionality
4. Update documentation as needed

---

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment, with three main workflows:

### 1. Build Workflow (`.github/workflows/build.yml`)

- **Trigger**: On push to main branch, pull requests, and manual dispatch
- **Jobs**:
  - `setup`: Installs dependencies (Homebrew packages)
  - `build-wine`: Builds the patched Wine using `scripts/build-wine.sh all`
  - `verify-swap`: Tests the module swap process into a CrossOver copy
  - `upload-artifact`: Stores build artifacts for inspection
- **Runs on**: `macos-latest` (GitHub Actions macOS runner)
- **Purpose**: Validates that the build process completes successfully and the patched Wine can be integrated

### 2. Nightly Workflow (`.github/workflows/nightly.yml`)

- **Trigger**: On a schedule (daily)
- **Jobs**: Similar to build workflow but runs against latest source
- **Purpose**: Catches regressions from upstream changes in dependencies or macOS updates

### 3. Wiki Generation Workflow (`.github/workflows/update-wiki.yml`)

- **Trigger**: On push to main branch
- **Job**:
  - `generate-wiki`: Runs `.github/scripts/generate-wiki.py` to convert markdown docs to GitHub wiki format
  - `commit-wiki`: Commits generated wiki pages back to the repository
- **Purpose**: Keeps the project wiki synchronized with the source documentation

### Workflow Characteristics

- All workflows require Rosetta 2 environment (inherent in macOS runners)
- Builds use the standard Homebrew toolchain (no custom LLVM unless `cx-llvm` is available)
- Artifacts are retained for 30 days for debugging purposes
- Failed workflows block merges to main branch via branch protection rules

---

## Contribution Guidelines

Contributions are welcome! Please follow these guidelines:

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Ensure your changes follow the [Coding Standards](#coding-standards-and-guidelines)
5. Update documentation as needed
6. Submit a Pull Request

### What We're Looking For

- **Build/Deploy Script Improvements**: Enhancements to `scripts/` for better reliability or usability
- **Packaging Innovations**: CXPatcher-style overlays or

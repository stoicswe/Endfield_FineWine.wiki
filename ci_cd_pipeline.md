# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci-cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting Tips](#7-debugging-and-troubleshooting-tips)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Links to Development Tools](#10-links-to-development-tools)

---

## 1. Development Environment Setup

### System Requirements

- **Mac**: Apple Silicon (M-series) required; Intel Macs not supported
- **macOS**: Version 15 (Sequoia) or newer; tested on 27.0 and 26.5
- **Rosetta 2**: Required for x86_64 translation (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: Version 26.3 specifically (licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Development Tools**:
  - Xcode Command Line Tools (`xcode-select --install`)
  - Homebrew ([brew.sh](https://brew.sh))

### Disk and Time Requirements

- ~5 GB disk space for build tree
- Build time: ~10 minutes on 10-core M4, 1.5-2.5 hours on CI runner (3 vCPU)

### Dependencies (Homebrew)

```bash

# Toolchain dependencies

brew install bison mingw-w64 meson pkg-config

# Runtime libraries (optional but recommended)

brew install freetype gnutls molten-vk sdl2
```bash

### Setup Instructions

1. Install Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

2. Install Homebrew (if not present):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

3. Install required Homebrew packages:
   ```bash
   brew install bison mingw-w64 meson pkg-config
```bash

4. Install Xcode Command Line Tools:
   ```bash
   xcode-select --install
```bash

5. Purchase and install CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover)

6. Clone the repository:
   ```bash
   git clone <your-fork-url> Endfield_FineWine
   cd Endfield_FineWine
```bash

---

## 2. Coding Standards and Guidelines

### Language-Specific Standards

- **Shell Scripts** (`.sh` files):
  - Use `#!/usr/bin/env bash` shebang
  - Follow [Google Shell Style Guide](https://google.github.io/styleguide/shell.xml)
  - Use `set -euo pipefail` for robust error handling
  - Quote all variable expansions
  - Use `[[ ]]` for conditionals instead of `[ ]`

- **Python Scripts** (`.py` files):
  - Follow [PEP 8](https://peps.python.org/pep-0008/) style guide
  - Use 4-space indentation
  - Limit lines to 79 characters
  - Use descriptive variable and function names
  - Include docstrings for all public functions
  - Use type hints where beneficial

- **Swift Code** (in `patcher-app/`):
  - Follow [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
  - Use 2-space indentation
  - Prefer structs over classes when appropriate
  - Use `guard` statements for early exits
  - Mark overridden methods with `@override`

### General Practices

- All scripts should be POSIX-compliant where possible
- Error handling should be explicit and informative
- Logging should use consistent formats
- Temporary files should be cleaned up appropriately
- Security considerations: avoid hardcoded secrets, validate inputs

### Documentation Standards

- All public functions and complex logic should be documented
- README files should exist for major components
- Changelogs should be maintained for user-facing changes
- Technical documentation should be kept in `docs/` directory

---

## 3. Project Structure and Architecture

### Directory Structure

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/          # Automation scripts (wiki/release notes generation)
│   └── workflows/        # GitHub Actions CI/CD workflows
├── docs/                 # User-facing documentation
├── mod-injection/        # Research on mod loader integration
├── patches/              # Wine patches (LGPL-2.1-or-later)
├── project-information/  # Technical deep-dives and research notes
├── scripts/              # Build, deploy, and utility scripts
├── tests/                # Test suite
├── patcher-app/          # FineWine P

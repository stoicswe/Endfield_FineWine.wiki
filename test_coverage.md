# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Build and Release Processes](#build-and-release-processes)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools](#development-tools)

---

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides patches to Wine's source code, build scripts, and deployment tooling to overcome anti-cheat and graphics translation challenges.

### Key Components

- **Patches**: Wine source modifications (LGPL-2.1) for Rosetta 2 compatibility and ACE anti-cheat support
- **Scripts**: Build, deployment, and launch automation
- **Patcher App**: GUI tool for applying patches without command-line knowledge
- **Documentation**: Comprehensive technical write-ups and user guides

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |

### Installing Dependencies

```bash

# Install Homebrew dependencies

brew install bison flex pkg-config git make

# Install build dependencies for Wine

brew install mingw-w64 meson gnutls freetype sdl2

# Install optional dependencies for MoltenVK builds

brew install molten-vk
```bash

### Cloning the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Setting Up the Build Environment

```bash

# Install Wine build dependencies

./scripts/build-wine.sh deps

# Verify the environment

./scripts/build-wine.sh check-env
```text

---

## Project Structure

```yaml
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml          # CI build workflow
│   │   ├── nightly.yml        # Nightly builds
│   │   └── update-wiki.yml    # Wiki documentation generation
│   └── scripts/
│       ├── generate-wiki.py   # Wiki generation script
│       └── generate-release-notes.py
├── patches/
│   ├── stage1-macos/          # Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/       # Anti-cheat patches from dw-proton
│   └── README.md              # Patch documentation
├── scripts/
│   ├── build-wine.sh          # Wine build automation
│   ├── swap-into-crossover.sh # Deploy patches to CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch game with proper flags
│   ├── make-launcher-app.sh   # Create double-clickable launcher
│   ├── check-telemetry-privacy.py
│   └── README.md
├── patcher-app/
│   ├── Sources/FineWinePatcher/
│   ├── Tests/FineWinePatcherTests/
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── docs/
│   ├── installation.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── project-information/
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── ...
│       └── references.md
├── LICENSE
└── README.md
```text

### Architecture Overview

The project follows a layered architecture:

1. **Patches Layer**: Wine source modifications that fix Rosetta 2 bugs and implement ACE anti-cheat compatibility
2. **Build Layer**: Scripts that compile patched Wine and deploy it into CrossOver
3. **Deployment Layer**: Tools that create the patched CrossOver application and game bottle
4. **User Interface Layer**: GUI patcher app and launcher aliases for end-user convenience

---

## Coding Standards and Guidelines

### Shell Scripts

- Use `#!/usr/bin/env bash` shebang
- Enable strict mode: `set -euo pipefail`
- Use 4-space indentation
- Quote all variable expansions
- Use `[[ ]]` for conditionals instead of `[ ]`
- Document functions with comments

```bash

# !/usr/bin/env bash

set -euo pipefail

# Function to build Wine with specified options

# Args:

# $1 - build target (all, deps, fetch, apply, configure, build)

build_wine() {
    local target="${1:-all}"
    echo "Building Wine target: $target"

# Implementation here

}
```python

### Python Scripts

- Follow PEP 8 style guide
- Use type hints for function signatures
- Include docstrings for all functions
- Use `argparse` for command-line interfaces

```python

# !/usr/bin/env python3

"""Generate wiki documentation from markdown files."""

import argparse
from pathlib import Path
from typing import List

def generate_wiki(pages: List[Path], output_dir: Path) -> None:
    """Generate wiki pages from markdown source files.
    
    Args:
        pages: List of markdown files to process
        output_dir: Directory to write generated wiki pages
    """

# Implementation here

    pass

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Generate wiki documentation")
    parser.add_argument("pages", nargs="+", type=Path, help="Markdown files to process")
    parser.add_argument("-o", "--output", type=Path, default=Path("wiki"), help="Output directory")
    args = parser.parse_args()
    
    generate_wiki(args.pages, args.output)
```javascript

### Swift Code (Patcher App)

- Follow Swift API Design Guidelines
- Use meaningful variable and function names
- Include documentation comments for public APIs
- Use `guard` statements for early returns

```swift
/// Manages the Wine module patching process
struct PatcherEngine {
    /// Applies patches to the CrossOver Wine installation
    /// - Parameter source: Path to the source CrossOver application
    /// - Parameter destination: Path to write the patched application
    /// - Throws: `PatchError` if patching fails
    func applyPatches(source: URL, destination: URL) throws {
        guard FileManager.default.fileExists(atPath: source.path) else {
            throw PatchError.sourceNotFound
        }
        // Implementation here
    }
}
```text

---

## Testing Procedures

### Test Suite Structure

The project includes tests in the `tests/` directory:

```bash
tests/
└── test-msync-waitall.py
```python

### Running Tests

```bash

# Run all tests

python3 -m pytest tests/

# Run specific test

python3 tests/test-msync-waitall.py

# Run with verbose output

python3 -m pytest tests/ -v
```python

### Test Categories

1. **Unit Tests**: Individual function and module tests
2. **Integration Tests**: End-to-end workflow tests
3. **Regression Tests**: Tests for previously fixed issues

### Writing New Tests

```python
import unittest
from unittest.mock import patch, MagicMock

class TestBuildWine(unittest.TestCase):
    """Tests for the Wine build script."""
    
    def test_build_all_target(self):
        """Test building all Wine targets."""

# Arrange

# Act

# Assert

        pass
    
    def test_invalid_target_raises_error(self):
        """Test that invalid build targets raise errors."""
        with self.assertRaises(ValueError):

# Call with invalid target

            pass

if __name__ == "__main__":
    unittest.main()
```python

### CI Testing

The CI pipeline runs tests automatically on every push and pull request. See the [CI/CD Pipeline](#cicd-pipeline) section for details.

---

## CI/CD Pipeline

### Workflows

The project uses GitHub Actions with three main workflows:

#### 1. Build Workflow (`build.yml`)

```yaml
name: Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - name: Install dependencies
        run: |
          brew install bison flex pkg-config git make
      - name: Run tests
        run: python3 -m pytest tests/
      - name: Build Wine
        run: ./scripts/build-wine.sh all
```python

#### 2. Nightly Workflow (`nightly.yml`)

Builds and publishes nightly releases with the latest patches.

#### 3. Wiki Update Workflow (`update-wiki.yml`)

Generates and updates the project wiki from documentation files.

### Badges

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```bash

---

## Build and Release Processes

### Building Wine

```bash

# Full build (dependencies, fetch, patch, configure, build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download CrossOver Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile Wine
```bash

### Deploying to CrossOver

```bash

# Deploy patches to a copy of CrossOver

./scripts/swap-into-crossover.sh

# With GPTK4 support

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh
```text

### Creating Releases

Releases are managed through GitHub Releases. The release process includes:

1. Building the patched Wine
2. Creating the patcher app
3. Packaging all components
4. Generating release notes

```bash

# Generate release notes

python3 .github/scripts/generate-release-notes.py
```python

### Release Artifacts

Each release includes:

- `Endfield_FineWine-vX.Y.Z.zip` — Patched CrossOver application
- `Arknights.Endfield.app.zip` — Double-clickable launcher
- `patches.zip` — Wine patch files
- `CHANGELOG.md` — Release notes

---

## Code Review Procedures

### Pull Request Requirements

1. **Description**: Clear description of changes and motivation
2. **Tests**: New tests for added functionality
3. **Documentation**: Updated documentation if needed
4. **Linting**: Code passes all linting checks

### Review Checklist

- [ ] Code follows project coding standards
- [ ] Tests are included and passing
- [ ] Documentation is updated
- [ ] No sensitive information exposed
- [ ] Changes are minimal and focused
- [ ] Backward compatibility maintained

### Review Process

1. Submit pull request with clear description
2. Automated CI checks run (tests, linting)
3. Code review by maintainers
4. Address feedback and make changes
5. Approval and merge

---

## Debugging and Troubleshooting

### Common Issues

#### Build Failures

```bash

# Check environment

./scripts/build-wine.sh check-env

# Clean build

./scripts/build-wine.sh clean
./scripts/build-wine.sh all
```bash

#### CrossOver Integration Issues

```bash

# Verify patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Re-seal if needed

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Game Launch Issues

```bash

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging

DEBUG=1 ./scripts/launch-endfield.sh
```text

### Log Locations

- **Wine logs**: Captured via `CX_LOG` environment variable
- **Game logs**: `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/`
- **System logs**: Use Console.app or `log stream`

### Debugging Tools

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Monitor system resources

sysctl vm.swapusage
memory_pressure
ioreg -r -d 1 -w 0 -c IOAccelerator
```text

---

## Contribution Guidelines

### Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run tests: `python3 -m pytest tests/`
5. Commit with clear messages
6. Push to your fork
7. Open a pull request

### Branch Naming Convention

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Test additions or modifications

### Commit Message Format

```css
type(scope): brief description

Detailed explanation of changes if needed.

Fixes #123
```css

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Code of Conduct

Be respectful and constructive in all interactions. Harassment or discrimination of any kind will not be tolerated.

---

## Development Tools

### Required Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| [Git](https://git-scm.com/) | Version control | `brew install git` |
| [Xcode CLT](https://developer.apple.com/xcode/) | Compiler toolchain | `xcode-select --install` |
| [Homebrew](https://brew.sh) | Package manager | See website |
| [CrossOver](https://www.codeweavers.com/crossover) | Wine environment | Paid license required |

### Recommended Tools

| Tool | Purpose |
|------|---------|
| [Visual Studio Code](https://code.visualstudio.com/) | Code editing with extensions |
| [SwiftLint](https://github.com/realm/SwiftLint) | Swift code linting |
| [ShellCheck](https://www.shellcheck.net/) | Shell script linting |
| [pytest](https://docs.pytest.org/) | Python testing framework |

### VS Code Extensions

Recommended extensions for development:

```json
{
    "recommendations": [
        "ms-vscode.cpptools",
        "ms-python.python",
        "swiftlang.swift",
        "timonwong.shellcheck",
        "github.vscode-pull-request-github"
    ]
}
```bash

### Useful Commands

```bash

# Format Swift code

swift-format format -i Sources/

# Lint shell scripts

shellcheck scripts/*.sh

# Run Swift tests

swift test

# Generate documentation

python3 .github/scripts/generate-wiki.py
```python

---

## License

This project is licensed under the MIT License for scripts and documentation. Wine patches are licensed under LGPL-2.1-or-later. See [LICENSE](LICENSE) for details.

## Contributing

We welcome contributions! Please read our [contribution guidelines](#contribution-guidelines) to get started.

## Support

- **Issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Documentation**: [Project Wiki](https://github.com/stoicswe/Endfield_FineWine/wiki)
- **Community**: Join discussions in GitHub Issues or the project Discord

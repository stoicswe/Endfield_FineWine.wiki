# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools](#10-development-tools)

---

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4, longer on fewer cores |

### 1.2 Installing Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison flex mingw-w64 meson pkg-config git make
```bash

### 1.3 Cloning the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 1.4 Development Workflow

```bash

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh

# Launch the game for testing

./scripts/launch-endfield.sh
```text

### 1.5 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NO_UI` | Disable terminal dashboard, use plain logs | `0` |
| `DEBUG` | Enable debug logging (`light` or `1`) | unset |
| `GPTK_DIR` | Path to mounted GPTK4 DMG for D3DMetal replacement | unset |
| `MVK_VER` | MoltenVK version to use | `1.4.2` |
| `MOD_CHAIN` | Enable mod chain support (EFMI) | `0` |
| `MOD_BOTTLE` | Bottle name for mod chain | `Arknights Endfield` |

---

## 2. Coding Standards and Guidelines

### 2.1 General Principles

- **Clarity over cleverness**: Code should be readable and maintainable
- **Document assumptions**: Especially for Wine/CrossOver integration points
- **Minimal changes**: Only modify what's necessary for the fix
- **Preserve upstream behavior**: Don't break existing functionality

### 2.2 Shell Script Standards

All shell scripts in `scripts/` follow these conventions:

```bash

# !/usr/bin/env bash

set -euo pipefail  # Exit on error, undefined vars, pipe failures

# Use descriptive variable names

DEST_APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$DEST_APP/Contents/SharedSupport/CrossOver"

# Color output for status messages

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

# Logging function

log_info() { echo -e "${GREEN}[INFO]${NC} $1"; }
log_warn() { echo -e "${YELLOW}[WARN]${NC} $1"; }
log_error() { echo -e "${RED}[ERROR]${NC} $1"; }
```python

### 2.3 Python Script Standards

Python scripts in `.github/scripts/` follow PEP 8:

```python

# !/usr/bin/env python3

"""Module docstring describing the script's purpose."""

import logging
from pathlib import Path

logger = logging.getLogger(__name__)

def main() -> None:
    """Main entry point."""
    pass

if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    main()
```yaml

### 2.4 Wine Patch Standards

- Patches must apply cleanly to the target Wine version
- Include descriptive commit messages
- Follow Wine's coding style (K&R braces, 4-space indentation)
- Document the purpose and expected behavior in patch comments

### 2.5 Swift Standards (Patcher App)

The `patcher-app/` directory contains Swift code following Swift API Design Guidelines:

```swift
// Use descriptive names
struct ChainPlan {
    let bottle: URL
    let backend: ChainBackend
    let targetPathInBottle: String
}

// Document complex logic
/// Resolves the graphics backend DLL path for the mod chain.
/// - Parameter backend: The active CrossOver graphics backend
/// - Returns: The in-bottle path to the backend's d3d11.dll
func resolveChainTarget(backend: ChainBackend) -> String? {
    // Implementation
}
```html

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/           # CI/CD helper scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/         # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                  # User and developer documentation
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   ├── mod-injection/     # Modding research
│   └── project-information/ # Engineering deep-dives
├── patches/               # Wine patches (LGPL-2.1)
│   ├── stage1-macos/      # Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/   # Anti-cheat patches from dw-proton
│   ├── moltenvk/          # Patched MoltenVK
│   └── README.md
├── scripts/               # Build and deployment scripts
│   ├── build-wine.sh      # Build patched Wine
│   ├── swap-into-crossover.sh  # Deploy into CrossOver
│   ├── create-bottle.sh   # Create game bottle
│   ├── launch-endfield.sh # Launch the game
│   ├── 01-capture-failure.sh  # Failure capture helper
│   └── README.md
├── patcher-app/           # FineWine Patcher.app (GUI)
│   ├── Sources/
│   ├── Tests/
│   ├── Package.swift
│   └── README.md
├── tests/                 # Test suite
│   └── test-msync-waitall.py
├── LICENSE
└── README.md
```html

### 3.2 Architecture Overview

The project follows a layered architecture:

```mermaid
flowchart TD
    subgraph "User Layer"
        A[Endfield.exe] --> B[VMProtect/TenProtect Armor]
        B --> C[ACE Anti-Cheat]
        A --> D[Unity IL2CPP Engine]
    end

    subgraph "Rosetta 2 Layer"
        B --> E[Rosetta Fix 1: NOP Skip]
        C --> F[Rosetta Fix 2: Privileged Instruction]
    end

    subgraph "Wine Layer"
        C --> G[ntoskrnl.exe Backports]
        C --> H[KiUser Dispatcher Spoof]
        C --> I[NtDelayExecution QPC]
    end

    subgraph "CrossOver Layer"
        D --> J[DXMT/D3DMetal/DXVK]
        J --> K[Apple Silicon GPU]
    end
```html

### 3.3 Key Components

#### 3.3.1 Stage 1: Rosetta 2 Signal Handling Fixes

Located in `patches/stage1-macos/`, these fix two Rosetta 2 bugs:

1. **NOP Fault Fix**: Multi-byte `0F 1F` NOPs erroneously raise illegal-instruction faults
2. **Privileged Instruction Fix**: `mov reg, cr3` mis-classified as invalid opcode instead of `#GP`

#### 3.3.2 Stage 2: Anti-Cheat Patches (from dw-proton)

Located in `patches/stage2-dwproton/`, ported from the Dawn Winery project:

- 17 `ntoskrnl.exe` kernel function backports
- `KiUser*Dispatcher` int3 spoof for tpshell workaround
- `NtDelayExecution` QPC timing fix

#### 3.3.3 Graphics Translation

- **DXMT**: DirectX 11 → Metal (recommended)
- **D3DMetal**: DirectX 11/12 → Metal (GPTK)
- **DXVK**: DirectX → Vulkan → Metal (MoltenVK)

#### 3.3.4 Patcher App

A Swift-based GUI (`patcher-app/`) that mirrors the shell scripts:

- `PatcherEngine.swift`: Core patching logic
- `ContentView.swift`: User interface
- `ModChain.swift`: Mod injection support

---

## 4. Testing Procedures

### 4.1 Test Suite

The project includes tests in `tests/`:

```bash

# Run the test suite

python3 tests/test-msync-waitall.py
```python

### 4.2 Test Categories

#### 4.2.1 Unit Tests

Located in `patcher-app/Tests/`:

```bash

# Run Swift tests

cd patcher-app
swift test
```python

Test coverage includes:
- Mod chain apply/revert operations
- Backend detection and configuration
- File integrity verification

#### 4.2.2 Integration Tests

Integration tests verify the full pipeline:

```bash

# Build and deploy

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

#### 4.2.3 Manual Testing

Before submitting changes, verify:

1. **Build succeeds** without errors
2. **Patched app verifies** with `codesign --verify`
3. **Game launches** past the protector stage
4. **ACE passes** without driver errors
5. **Graphics render** correctly in DX11 mode
6. **Performance** meets expected FPS targets

### 4.3 Test Data

Test artifacts are stored in `~/endfield-debug/`:

```bash

# Capture a failure log

DEBUG=1 ./scripts/launch-endfield.sh

# View logs

ls ~/endfield-debug/*/

# cxlog.txt - CrossOver log

# wine.log - Wine debug output

# inventory.txt - System information

```yaml

### 4.4 CI Testing

GitHub Actions runs tests on every push:

```yaml

# .github/workflows/build.yml

name: Build
on: [push, pull_request]
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Run tests
        run: swift test
```python

---

## 5. CI/CD Pipeline

### 5.1 Workflows

The project uses three GitHub Actions workflows:

| Workflow | Purpose | Trigger |
|----------|---------|---------|
| `build.yml` | Build and test on push/PR | `push`, `pull_request` |
| `nightly.yml` | Nightly builds with latest patches | Schedule (daily) |
| `update-wiki.yml` | Generate documentation wiki | On release |

### 5.2 Build Pipeline

```mermaid
flowchart LR
    A[Checkout Code] --> B[Install Dependencies]
    B --> C[Build Wine]
    C --> D[Run Tests]
    D --> E[Package Artifacts]
    E --> F[Upload Release]
```html

### 5.3 CI Scripts

Located in `.github/scripts/`:

| Script | Purpose |
|--------|---------|
| `post-bluesky-thread.py` | Post release announcements to Bluesky |
| `validate-issue-version.py` | Validate issue version labels |
| `generate-wiki.py` | Generate wiki documentation from docs/ |
| `update-issue-version-dropdowns.py` | Update issue template dropdowns |
| `announce-discord-release.py` | Announce releases on Discord |
| `generate-release-notes.py` | Generate release notes from commits |

### 5.4 Nightly Builds

Nightly builds are available from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

---

## 6. Contribution Guidelines

### 6.1 Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run tests: `swift test` and `python3 tests/test-msync-waitall.py`
5. Submit a pull request

### 6.2 Pull Request Process

1. Ensure all tests pass
2. Update documentation if needed
3. Follow the coding standards
4. Get at least one approval from maintainers
5. Ensure CI checks pass

### 6.3 Code Review Checklist

- [ ] Code follows project style guidelines
- [ ] Tests added/updated for new functionality
- [ ] Documentation updated
- [ ] No breaking changes to existing APIs
- [ ] All CI checks pass

### 6.4 Reporting Issues

When reporting issues, include:

1. macOS version and hardware
2. CrossOver version
3. FineWine version
4. Steps to reproduce
5. Relevant logs from `~/endfield-debug/`

Use the issue templates provided in the repository.

### 6.5 License Compliance

- **Scripts and documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights
- Do not bundle proprietary components (CrossOver, Wine, GPTK, game)

---

## 7. Debugging and Troubleshooting

### 7.1 Common Issues

#### 7.1.1 "CrossOver.app is version X, expected 26.3"

The swap requires a matching Wine ABI. Install CrossOver 26.3.

#### 7.1.2 "CrossOver_Endfield_Patch is damaged"

The patched bundle's signature seal is missing or broken:

```bash

# Re-seal the app

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

#### 7.1.3 ACE "driver error 13"

Verify the swap paths and that you launched the patched app.

#### 7.1.4 White/Blank Screen

The game shipped an update that reset its renderer to DirectX 12:

```bash

# Force DirectX 11

./scripts/launch-endfield.sh  # Uses -force-d3d11 by default
```bash

### 7.2 Debug Logging

```bash

# Light debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom Wine debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all,+ntoskrnl,+module,+loaddll \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 7.3 Failure Capture

```bash

# Capture a failure log

./scripts/01-capture-failure.sh

# View the log

cat ~/endfield-debug/latest/cxlog.txt
```bash

### 7.4 Performance Debugging

```bash

# Check memory pressure

memory_pressure | tail -1

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check swap usage

sysctl vm

# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## Development Environment Setup

### Prerequisites

Endfield_FineWine targets Apple Silicon Macs running macOS 15 (Sequoia) or newer. The development environment requires specific tooling for building patched Wine and managing the project.

#### Hardware Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Disk Space** | ~5 GB for the build tree |
| **RAM** | 16 GB minimum; 24 GB+ recommended |

#### Software Dependencies

```bash

# Rosetta 2 (required for x86_64 Wine under translation)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

# Install from https://brew.sh

# Build dependencies via Homebrew

brew install bison          # Must be ≥3.0 (newer than macOS system bison 2.3)
brew install mingw-w64
brew install meson
brew install pkg-config
brew install git
brew install flex
brew install molten-vk      # Vulkan/MoltenVK support
brew install gnutls         # TLS support for ntdll rpath
brew install freetype       # Font rendering
brew install sdl2           # SDL support
```text

#### CrossOver Requirements

- **CrossOver 26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI)
- Licensed CrossOver install from [codeweavers.com](https://www.codeweavers.com/crossover)
- The build targets the CrossOver 26.3 source tarball (~142 MB)

#### Version Control

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Ensure all submodules and dependencies are fetched

git submodule update --init --recursive
```python

#### IDE and Editor Recommendations

- **VS Code** with extensions:
  - Markdown All Prettier (for documentation)
  - ShellCheck (for shell scripts)
  - Swift (for patcher-app development)
  - Python (for GitHub scripts)
- **Xcode** for patcher-app development (SwiftUI)
- **Terminal** (or iTerm2) for build and deployment commands

#### Environment Variables

The build scripts respect several environment variables. Set them in your shell profile or pass them inline:

```bash

# Build configuration

export NO_UI=1              # Disable terminal UI dashboard (for CI/piped output)
export GPTK_DIR=            # Path to GPTK4 redist/lib/external (optional)
export MVK_VER=             # MoltenVK version (default: latest)

# Mod chain configuration (optional)

export MOD_CHAIN=0          # Opt-in mod chain step
export MOD_BOTTLE=          # Bottle name for mod chain
export MOD_APP=             # Patched app path for mod chain
```bash

---

## Coding Standards and Guidelines

### Shell Scripts

All shell scripts in `scripts/` follow these conventions:

- **Shebang**: `#!/usr/bin/env bash` with `set -euo pipefail`
- **Quoting**: Always quote variable expansions to prevent word splitting
- **Functions**: Use descriptive lowercase function names with `::` separator for namespaced functions
- **Error handling**: Check return codes; use `trap` for cleanup
- **Logging**: Use `log_step`, `log_info`, `log_warn`, `log_error` functions
- **Color output**: Use `--no-color` flag or `NO_UI=1` for non-interactive environments

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example script structure

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

log_step() { echo -e "\033[1;34m==>\033[0m $*"; }
log_info() { echo -e "\033[1;32m[INFO]\033[0m $*"; }
log_warn() { echo -e "\033[1;33m[WARN]\033[0m $*"; }
log_error() { echo -e "\033[1;31m[ERROR]\033[0m $*"; }

main() {
    log_step "Starting build process"

# ... implementation

}

main "$@"
```python

### Python Scripts

Python scripts in `.github/scripts/` follow PEP 8 with these additions:

- **Shebang**: `#!/usr/bin/env python3`
- **Type hints**: Use for all public functions
- **Docstrings**: Google-style docstrings
- **Error handling**: Custom exception classes for domain errors
- **Logging**: Use `logging` module, not `print()`

```python

# !/usr/bin/env python3

"""Example script for GitHub Actions."""

import argparse
import logging
import sys
from pathlib import Path
from typing import Optional

logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(name)s - %(levelname)s - %(message)s")
logger = logging.getLogger(__name__)

class PatchError(Exception):
    """Custom error for patching failures."""
    pass

def validate_version(version: str) -> bool:
    """Validate that a version string is semver-compatible.
    
    Args:
        version: Version string to validate.
        
    Returns:
        True if valid, False otherwise.
    """

# ... implementation

    pass

def main() -> None:
    """Main entry point."""
    parser = argparse.ArgumentParser(description="Generate release notes")
    parser.add_argument("--version", type=str, required=True, help="Version tag")
    args = parser.parse_args()
    
    if not validate_version(args.version):
        logger.error(f"Invalid version: {args.version}")
        sys.exit(1)

if __name__ == "__main__":
    main()
```javascript

### Swift (Patcher App)

The `patcher-app/` uses SwiftPM with these conventions:

- **Naming**: PascalCase for types, camelCase for variables/functions
- **Error handling**: Custom `PatchError` enum with associated values
- **Concurrency**: Swift Concurrency (`async/await`, `Task`)
- **Documentation**: Doc comments for all public APIs

```swift
import Foundation

/// Errors that can occur during patching operations.
enum PatchError: Error, LocalizedError {
    case bundleNotFound(String)
    case codeSigningFailed(String)
    case moduleSwapFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .bundleNotFound(let path):
            return "Bundle not found at path: \(path)"
        case .codeSigningFailed(let reason):
            return "Code signing failed: \(reason)"
        case .moduleSwapFailed(let module):
            return "Failed to swap module: \(module)"
        }
    }
}

/// Engine for applying patches to CrossOver bundles.
final class PatcherEngine {
    private let sourceApp: URL
    private let destinationApp: URL
    
    init(sourceApp: URL, destinationApp: URL) {
        self.sourceApp = sourceApp
        self.destinationApp = destinationApp
    }
    
    /// Applies all patches to create the patched CrossOver app.
    func patch() async throws {
        // ... implementation
    }
}
```text

### Patches (Wine Modifications)

Wine patches in `patches/` follow these conventions:

- **Naming**: `{category}/{sequence}-{description}.patch`
- **Format**: Unified diff (`git diff` format)
- **Comments**: Explain the purpose and origin of each change
- **Licensing**: Retain original license headers; add FineWine attribution for new work

### Documentation

- **Format**: Markdown with GitHub-flavored extensions
- **Headings**: Use `#`, `##`, `###` hierarchy (never skip levels)
- **Code blocks**: Specify language for syntax highlighting
- **Confidence tags**: `[confidence: high/medium/low]` on technical claims
- **Warnings**: Use `> [!IMPORTANT]` and `> [!WARNING]` callout blocks

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # GitHub Actions helper scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # CI/CD workflow definitions
├── docs/                           # User-facing and technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   └── project-information/         # Engineering research archive
├── mod-injection/                   # Modding research (documentation only)
├── patches/                         # Wine patches (LGPL-2.1)
│   ├── stage1-macos/                # Rosetta 2 bug fixes
│   ├── stage2-dwproton/             # dw-proton ACE patches
│   ├── moltenvk/                    # Patched MoltenVK
│   └── README.md
├── patcher-app/                     # FineWine Patcher.app (SwiftUI GUI)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   ├── Tests/
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   └── README.md
├── scripts/                         # Build, deploy, and utility scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── build-moltenvk.sh
│   ├── package.sh
│   ├── apply-modules.sh
│   ├── 01-capture-failure.sh
│   └── README.md
├── tests/                           # Test files
│   └── test-msync-waitall.py
├── build/                           # Build output directory (gitignored)
└── README.md
```html

### Architecture Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS by combining multiple layers of compatibility work:

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Key Components

#### 1. Patched Wine Modules

Three core modules are swapped into CrossOver:

| Module | Location | Purpose |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### 2. Rosetta 2 Bug Fixes

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c`:

- **Multi-byte NOP skip**: Decodes `0F 1F` NOPs and advances RIP past them, preventing false illegal-instruction faults
- **Privileged instruction classification**: Detects `mov reg, cr3` and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior

#### 3. Graphics Translation

- **DXMT** (`-force-d3d11`): D3D11 → Metal direct translation (recommended)
- **D3DMetal**: GPTK/D3DMetal backend (fallback)
- **DXVK + MoltenVK**: Vulkan-based path (alternative)

#### 4. Build Pipeline

```python
Deps → Fetch → Patch → Configure → Build → Swap → Sign → Deploy
```python

---

## Testing Procedures

### Test Types

Endfield_FineWine includes multiple testing approaches:

#### Unit Tests

Located in `tests/` and `patcher-app/Tests/`:

```bash

# Run Python tests

python3 -m pytest tests/ -v

# Run Swift tests (patcher app)

cd patcher-app && swift test
```python

#### Integration Tests

Manual integration testing follows documented procedures:

1. **Build verification**: Confirm patched Wine compiles and modules swap correctly
2. **Bottle creation**: Verify bottle settings apply (backend, MSync, DLSS)
3. **Game launch**: Confirm Endfield.exe launches past ACE and renders
4. **Graphics validation**: Verify DX11/Vulkan rendering with various backends

#### Test Scripts

| Script | Purpose |
|---|---|
| `tests/test-msync-waitall.py` | MSync wait-all behavior testing |
| `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` | Mod chain apply/revert testing |
| `scripts/01-capture-failure.sh` | Failure log capture for bug reports |

### Testing Best Practices

- Always test on a **fresh bottle** to avoid state contamination
- Use `WINEDEBUG=+loaddll,+seh,+ntoskrnl` for diagnostic logging
- Capture both CrossOver logs (`CX_LOG`) and macOS system logs
- Test with both direct `Endfield.exe` launch and Gryphline launcher paths
- Verify code signing before first launch (`codesign --verify --deep --strict`)

### Known Test Configurations

| Test Scenario | Expected Result |
|---|---|
| Stock CrossOver 26.3 + Endfield | Protector loop / fails to launch |
| Patched CrossOver + DX11 + D3DMetal | Launches to login screen |
| Patched CrossOver + DX11 + DXMT | 120 FPS on M4 Pro max settings |
| Patched CrossOver + Vulkan + MoltenVK | Playable (with caveats) |
| EFMI mod chain + DXMT | Mods load (experimental) |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The repository includes these CI/CD workflows:

#### Build Workflow (`.github/workflows/build.yml`)

Triggers on push and pull request:

```yaml
name: build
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
        with:
          fetch-depth: 0
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config
      - name: Build patched Wine
        run: |
          ./scripts/build-wine.sh all
```yaml

#### Nightly Workflow (`.github/workflows/nightly.yml`)

Scheduled nightly builds with artifact retention:

```yaml
name: nightly
on:

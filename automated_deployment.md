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

#### Required Hardware and Software

| Component | Requirement |
|-----------|-------------|
| Mac | Apple Silicon (M-series); Intel not supported |
| macOS | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| Rosetta 2 | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| CrossOver | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| Xcode CLT | `xcode-select --install` |
| Homebrew | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| Disk Space | ~5 GB for the build tree |

#### Toolchain Installation

```bash

# 1. Install Rosetta 2 (required for x86_64 Wine under Rosetta)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config git make flex

# 5. Verify bison version (must be >= 3.0, ahead of macOS system bison 2.3)

which bison        # Must NOT be /usr/bin/bison
bison --version
```bash

#### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Configure git for the project

git config user.name "Your Name"
git config user.email "your.email@example.com"

# Install pre-commit hooks (if available)

./scripts/install-hooks.sh  # if exists
```bash

#### Environment Variables

```bash

# Set up the build environment

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix bison)/bin/bison"  # Ensure correct bison
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

#### IDE and Editor Configuration

The project follows standard macOS development conventions. Recommended editors:

- **VS Code** with extensions:
  - Swift (for patcher-app development)
  - ShellScript (for scripts/)
  - Markdown All or similar for documentation
  - GitLens for git integration
- **Xcode** for Swift development (patcher-app/)
- **Terminal.app** or **iTerm2** for shell-based build and deployment workflows

---

## Coding Standards and Guidelines

### General Principles

Endfield_FineWine follows a multi-language codebase with distinct conventions per component. The project prioritizes:

1. **Reproducibility** — All build and deployment steps must be scripted and idempotent
2. **Auditability** — Manual deployment paths must be documented and verifiable
3. **Licensing Compliance** — Wine patches remain LGPL-2.1; scripts and docs are MIT
4. **Safety** — Patches must not bundle redistributed proprietary software

### Shell Script Standards (`scripts/`)

All shell scripts must:

- Use `#!/usr/bin/env bash` shebang
- Set `set -euo pipefail` for strict error handling
- Use `./scripts/` relative paths for cross-script references
- Validate inputs with clear error messages
- Support `--help` flags where user-facing
- Log progress with timestamped `echo` statements
- Clean up temporary files on exit (via `trap`)

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example: Script with proper error handling

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

cleanup() {
  local exit_code=$?

# Cleanup logic

  exit $exit_code
}
trap cleanup EXIT

log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

die() {
  log "ERROR: $*" >&2
  exit 1
}
```bash

### Swift Standards (`patcher-app/`)

The patcher app follows SwiftPM conventions:

- Use `SwiftUI` for UI components
- Structured concurrency with `async/await`
- `PatchError` custom error types for clean failure reporting
- Unit tests in `patcher-app/Tests/`
- Property wrappers for state management

```swift
// Example: Error handling pattern
enum PatchError: Error, LocalizedError {
    case missingDependency(String)
    case codeSigningFailed(String)
    case moduleSwapFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .missingDependency(let msg):
            return "Missing dependency: \(msg)"
        case .codeSigningFailed(let msg):
            return "Code signing failed: \(msg)"
        case .moduleSwapFailed(let msg):
            return "Module swap failed: \(msg)"
        }
    }
}
```python

### Python Standards

Python scripts (CI/CD, utility scripts) follow PEP 8 with:

- Type hints for all public functions
- Docstrings using Google style
- `if __name__ == "__main__"` guard for executable scripts
- Virtual environment usage for dependencies

```python

# !/usr/bin/env python3

"""Example Python script with proper structure."""

from __future__ import annotations

import argparse
import sys
from pathlib import Path
from typing import Optional

def main() -> None:
    """Main entry point."""
    parser = argparse.ArgumentParser(description="Example script")
    parser.add_argument("--verbose", action="store_true")
    args = parser.parse_args()
    
    if args.verbose:
        print("Running in verbose mode")

if __name__ == "__main__":
    main()
```text

### Wine Patch Standards

Wine patches (in `patches/`) must:

- Include clear commit messages describing the fix
- Reference upstream issues or dw-proton provenance
- Preserve existing code structure where possible
- Add comments explaining non-obvious changes
- Be applicable via `git apply` with minimal conflicts

### Documentation Standards

- Markdown format with proper heading hierarchy
- Code blocks with language specifiers
- Confidence tags inline: `[confidence: high/medium/low]`
- Verification status markers: `[CONFIRMED]`, `[HYPOTHESIS]`, `[VERIFIER CAUTION]`
- Tables for structured data

---

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD helper scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── generate-wiki.py
│   │   ├── generate-release-notes.py
│   │   └── validate-issue-version.py
│   └── workflows/                  # GitHub Actions workflows
├── docs/                           # User-facing documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   └── project-information/        # Engineering research docs
├── mod-injection/                  # Modding research sub-package
├── patches/                        # Wine patch inventory
│   ├── stage1-macos/               # Rosetta 2 bug fixes
│   ├── stage2-dwproton/            # dw-proton anti-cheat ports
│   │   └── ace-core/               # ACE-CORE driver support
│   └── moltenvk/                   # Patched MoltenVK
├── patcher-app/                    # FineWine Patcher.app (SwiftUI GUI)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── ModChain.swift
│   │       └── PatcherEngine.swift
│   └── Tests/
├── scripts/                        # Build, deploy, and utility scripts
│   ├── build-wine.sh               # Build patched Wine
│   ├── swap-into-crossover.sh      # Deploy into CrossOver
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Launch the game
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules
│   ├── apply-modules.sh            # Apply modules to CrossOver
│   ├── 01-capture-failure.sh       # Capture failure logs
│   └── check-telemetry-privacy.py
├── tests/                          # Test suite
│   └── test-msync-waitall.py
├── LICENSE                         # MIT for scripts/docs; LGPL for patches
├── README.md                       # Main project README
├── CONTRIBUTING.md                 # Contribution guidelines
└── patcher-app/README.md           # Patcher app documentation
```html

### Architecture Overview

Endfield_FineWine is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The architecture consists of several interconnected components:

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect Armor"]
    Armor -->|0F 1F NOP faults| RosettaFix1["Rosetta Fix 1: NOP Skip"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hook| Spoof["int3 Dispatcher Spoof"]
    ACE -->|Kernel routines| Ntoskrnl["17 ntoskrnl Backports"]
    ACE -->|Timing checks| QPC["QPC Timing Loop"]
    Game --> Unity["Unity IL2CPP Renderer"]
    Unity -->|"DX11 (-force-d3d11)"| DXMT["DXMT D3D11→Metal"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```html

### Key Components

#### 1. Wine Patching Layer (`patches/`)

**Stage 1 — macOS Rosetta Fixes** (`patches/stage1-macos/`):

Two novel bug fixes in `dlls/ntdll/unix/signal_x86_64.c`:

- **`0F 1F` NOP Skip**: Rosetta 2 erroneously raises illegal-instruction faults on multi-byte NOPs (`0F 1F C1` = `nop ecx`). VMProtect emits these by the hundreds of thousands. The fix decodes the NOP length and advances RIP past it.
- **Privileged Instruction Classification**: ACE's kernel driver reads `mov rbx, cr3` as an anti-VM probe. On x86 this causes `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it generates an invalid-opcode fault instead. The fix inspects the faulting opcode and delivers the correct exception code.

**Stage 2 — dw-proton Anti-Cheat Ports** (`patches/stage2-dwproton/`):

- **17 `ntoskrnl.exe` kernel backports**: Implements missing NT kernel functions ACE's driver requires (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, etc.)
- **`KiUser*Dispatcher` int3 spoof**: Returns a naked `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`, defeating tpshell's dispatcher hooking.
- **QPC timing loops**: Replaces relative waits with high-resolution `QueryPerformanceCounter` spin loops.
- **ACE-CORE support** (`patches/stage2-dwproton/ace-core/`): Additional patches for the hardened ACE-CORE driver, including `DriverInit` return-address kernel-bit fixup and `lsass.exe` stub.

#### 2. Module Swap Architecture

Rather than replacing the entire CrossOver app, only three core modules are swapped:

| Module | Location | Responsibility |
|--------|----------|---------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing, `cxcompatdb.so` rpath |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

The `ntdll.so` requires an additional `LC_RPATH` injection (`@loader_path/../../../lib64`) so that `cxcompatdb.so` can dynamically load its graphics backend dependencies.

#### 3. Graphics Translation Pipeline

| Backend | Flag | Translation | Performance |
|---------|------|-------------|-------------|
| **DXMT** | `-force-d3d11` | D3D11 → Metal directly | Best (120 FPS) |
| **D3DMetal** | `-force-d3d11` | D3D11 → D3DMetal → Metal | Good |
| **DXVK** | `-force-d3d11` | D3D11 → Vulkan → MoltenVK | Slower |
| **Vulkan** | `-force-vulkan` | Vulkan → MoltenVK | Smooth, half GPU memory |

#### 4. Patcher Application (`patcher-app/`)

A SwiftUI GUI that mirrors the shell scripts' functionality:

- **Create Patched Copy…**: Produces the patched CrossOver app
- **Automated Setup…**: Full fresh install from selected CrossOver
- Optional GPTK4/D3DMetal installation
- Bottle creation and configuration
- Mod chain support for EFMI/XXMI

---

## Testing Procedures

### Test Types

Endfield_FineWine employs multiple testing strategies:

#### 1. Unit Tests

Located in `tests/` and `patcher-app/Tests/`:

```bash

# Run Python tests

python -m pytest tests/

# Run Swift tests

cd patcher-app && swift test
```python

Current test coverage includes:

- `test-msync-waitall.py`: Tests MSync wait-all behavior
- `ModChainTests.swift`: 9 tests covering mod chain apply/revert/idempotence

#### 2. Integration Testing

Manual integration testing follows a structured protocol:

1. **Build verification**: `./scripts/build-wine.sh all` must complete without errors
2. **Swap verification**: `./scripts/swap-into-crossover.sh` produces a valid, code-signed app
3. **Bottle creation**: `./scripts/create-bottle.sh` creates a Windows 11 64-bit bottle
4. **Game launch**: Game must reach the login screen without ACE errors

#### 3. Hardware Testing Matrix

| macOS Version | CrossOver Version | Chip | Status |
|--------------|-------------------|------|--------|
| 27.0 | 26.3.0 | M4 Pro (12-core, 24 GB) | ✅ Verified |
| 26.5 | 26.3.0 | M3 (8-core, 24 GB) | ✅ Verified |
| 27.0 | 26.3.0 | M4 (16 GB) | ⚠️ Memory-limited |

#### 4. Regression Testing

Game updates can introduce ACE changes. Testing protocol:

```bash

# Capture baseline

./scripts/01-capture-failure.sh

# After game update, verify

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh
```text

#### 5. Test-Driven Development for Patches

Each Wine patch should include:

- A clear problem statement
- The root cause analysis
- The fix rationale
- Verification steps
- Potential side effects

### Test Execution Commands

```bash

# Full build and test pipeline

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Capture failure logs for regression analysis

DEBUG=1 ./scripts/01-capture-failure.sh

# Run game with

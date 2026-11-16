# Endfield_FineWine — Development Documentation

> Comprehensive guide for developers contributing to the Endfield_FineWine project: patches that enable **Arknights: Endfield** to run on Apple Silicon macOS via a custom-patched CrossOver Wine.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Code Review Procedures](#code-review-procedures)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Debugging & Troubleshooting](#debugging--troubleshooting)
11. [Development Tools & Resources](#development-tools--resources)

---

## Project Overview

Endfield_FineWine provides compatibility patches for CrossOver's Wine to run **Arknights: Endfield** on Apple Silicon Macs. The project combines:

- **Wine patches** (LGPL-2.1) — Rosetta 2 signal fixes, dw-proton anti-cheat ports
- **Build & deployment scripts** (GPL-3.0) — automating the patching pipeline
- **FineWine Patcher.app** (GPL-3.0) — a Swift GUI for one-click patching
- **Research documentation** — full engineering write-ups

**Key facts:**
- Target: Apple Silicon (M-series), macOS 15+
- Base: CrossOver 26.3 (Wine 11.0)
- Architecture: x86_64 Wine under Rosetta 2
- Graphics: D3DMetal / DXMT / MoltenVK

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| macOS | 15 (Sequoia) or newer | Tested on 26.5 / 27.0 |
| Architecture | Apple Silicon (arm64) | Intel Macs not supported |
| Rosetta 2 | Installed | `softwareupdate --install-rosetta --agree-to-license` |
| Xcode CLT | Latest | `xcode-select --install` |
| Homebrew | Latest | [brew.sh](https://brew.sh) |
| CrossOver | 26.3 | Licensed copy from CodeWeavers |
| Git | Latest | For cloning and patch management |

### Initial Setup

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison flex mingw-w64 meson pkg-config \
  freetype gnutls molten-vk sdl2 \
  git make

# 5. Verify bison version (must be >= 3.0, ahead of system bison)

which bison        # Must NOT be /usr/bin/bison
bison --version

# 6. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 7. Configure git for patch series

git config core.autocrlf input    # Preserve line endings in patches
```bash

### Development Tools Installation

```bash

# Swift toolchain (for patcher-app development)

# Already included with Xcode CLT; verify:

swift --version

# Additional tools

brew install swiftlint          # Swift linting
brew install shellcheck         # Shell script linting
brew install yamllint           # YAML validation
```bash

### IDE & Editor Setup

- **VS Code** with extensions:
  - `swift-language` (Swift)
  - `shellcheck` (bash)
  - `GitLens`
  - `Docker`
- **Xcode** for Swift development (patcher-app)
- **Terminal**: iTerm2 or Terminal.app (Note: AI coding agents may attach `com.apple.provenance` xattr — see [Troubleshooting](#debugging--troubleshooting))

---

## Project Structure & Architecture

### Directory Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                  # CI/CD helper scripts
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/                # GitHub Actions workflows
├── docs/                         # User-facing & technical documentation
├── mod-injection/                # Modding research (XXMI/EFMI)
├── patches/                      # Wine patch series (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/         # Rosetta 2 signal fixes
│   │   └── stage2-dwproton/      # dw-proton anti-cheat ports
│   └── README.md                 # Patch inventory & licensing
├── patcher-app/                  # FineWine Patcher.app (Swift)
│   ├── Sources/                  # Swift source code
│   │   ├── FineWinePatcher/      # Main app logic
│   │   └── FineWineCore/         # Core patching engine
│   ├── Tests/                    # Swift unit tests
│   └── README.md
├── scripts/                      # Build, deploy & utility scripts
│   ├── build-wine.sh             # Wine build orchestrator
│   ├── swap-into-crossover.sh    # Module swap into CrossOver
│   ├── create-bottle.sh          # Bottle creation
│   ├── launch-endfield.sh        # Game launcher
│   ├── build-moltenvk.sh         # MoltenVK build
│   ├── build-finewine-runtime.sh # Runtime build
│   ├── build-fex.sh              # FEX build
│   ├── build-dxmt.sh             # DXMT build
│   ├── 01-capture-failure.sh     # Failure log capture
│   └── lib/                      # Shared script libraries
├── tests/                        # Python tests
│   └── test-msync-waitall.py
└── README.md                     # Project overview & quick start
```python

### Architecture Overview

```mermaid
flowchart TD
    Dev["Developer<br/>macOS 15+ / Apple Silicon"]
    
    Dev --> Build["scripts/build-wine.sh<br/>Build patched Wine 11.0"]
    Build --> Patch["git apply patches/<br/>24 Wine patches"]
    Patch --> Swap["scripts/swap-into-crossover.sh<br/>Swap 3 modules into CrossOver"]
    
    Swap --> Bottle["scripts/create-bottle.sh<br/>Create Win11 bottle"]
    Bottle --> Game["Gryphline Launcher<br/>Install & run Endfield"]
    
    Game --> ACE["ACE Anti-Cheat<br/>✅ Passes"]
    ACE --> Render["DXMT / D3DMetal<br/>D3D11 → Metal"]
    Render --> GPU["Apple Silicon GPU<br/>Metal 3/4"]
    
    subgraph Patcher["FineWine Patcher.app"]
        P1["PatcherEngine.swift"]
        P2["ModChain.swift"]
        P3["ArmNtdllFix.swift"]
        P4["D3DMetalRepair.swift"]
    end
    
    Dev -.-> Patcher
```html

### Module Swap Architecture

Only **three Wine modules** are surgically replaced in the CrossOver bundle:

| Module | Path | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

---

## Coding Standards & Guidelines

### Shell Scripts (bash)

All build, deploy, and utility scripts use **POSIX-compliant bash** with strict error handling.

#### Script Template

```bash

# !/usr/bin/env bash

set -euo pipefail

# Guard against sourcing

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
  main "$@"
fi

main() {
  local step="$1"
  case "$step" in
    deps) install_deps ;;
    fetch) fetch_source ;;
    apply) apply_patches ;;
    configure) configure_build ;;
    build) compile_wine ;;
    *) echo "Unknown step: $step" >&2; exit 1 ;;
  esac
}

main "$@"
```python

#### Conventions

| Rule | Description |
|---|---|
| `set -euo pipefail` | Exit on error, undefined vars, pipe failures |
| `NO_UI=1` | Force plain output for CI/pipes |
| Logging | Use `log_step`, `log_info`, `log_warn`, `log_error` from `scripts/lib/ui.sh` |
| Progress | Use `scripts/lib/progress.sh` for progress bars |
| Paths | Always use absolute paths or resolve via `$(cd "$(dirname "$0")" && pwd)` |
| Temp files | Use `mktemp -d` and `trap cleanup EXIT` |
| Colors | `RED`, `GREEN`, `YELLOW`, `BLUE`, `NC` from `scripts/lib/colors.sh` |

#### Example: Build Step

```bash
build_wine() {
  local build_dir="$1"
  log_step "Building Wine (this takes ~20-60 min)"
  
  cd "$build_dir"
  
# Show live dashboard

  if [[ "${NO_UI:-0}" != "1" ]]; then
    ui_start_step "Compiling Wine"
    ui_show_progress 0 100
  fi
  
  make -j"$(sysctl -n hw.ncpu)" 2>&1 | tee "build/wine-build.log" || {
    log_error "Build failed — see build/wine-build.log"
    return 1
  }
  
  ui_show_progress 100 100
  log_info "Build complete"
}
```text

### Swift (Patcher App)

The `patcher-app/` uses SwiftPM with strict Swift standards.

#### Conventions

| Rule | Description |
|---|---|
| Swift version | Swift 5.9+ |
| Formatting | `swiftformat` with `.swiftformat` config |
| Naming | `lowerCamelCase` for variables/functions, `PascalCase` for types |
| Error handling | Custom `PatchError` enum with actionable messages |
| Memory | Use `weak self` in closures; avoid retain cycles |
| Testing | XCTest with `swift test` |

#### Example: Patch Step

```swift
struct PatchStep {
    let name: String
    let action: () throws -> Void
    let verify: () throws -> Void
}

final class PatcherEngine {
    func patch(source: URL, destination: URL) throws {
        let steps: [PatchStep] = [
            PatchStep(
                name: "Staging mod (EFMI) chain support",
                action: { [weak self] in try self?.applyModChain(plan: plan) },
                verify: { [weak self] in try self?.verifyModChain(plan: plan) }
            )
        ]
        
        for step in steps {
            logStep(step.name)
            try step.action()
            try step.verify()
        }
    }
}
```python

### Python (CI/CD Scripts)

CI/CD helper scripts use **Python 3.10+** with type hints.

#### Conventions

| Rule | Description |
|---|---|
| Python | 3.10+ |
| Style | PEP 8, `black` formatting |
| Typing | `from __future__ import annotations`, full type hints |
| Testing | `pytest` |

#### Example: Issue Validator

```python

# !/usr/bin/env python3

"""Validate issue version dropdowns."""

from __future__ import annotations

import argparse
import sys
from pathlib import Path
from typing import Sequence

SUPPORTED_VERSIONS = {"1.0", "1.1", "1.2", "1.3"}

def validate_version(version: str) -> bool:
    """Check if version is supported."""
    return version in SUPPORTED_VERSIONS

def main(argv: Sequence[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Validate issue version")
    parser.add_argument("version", help="Version to validate")
    args = parser.parse_args(argv)
    
    if not validate_version(args.version):
        print(f"Error: {args.version} not in {SUPPORTED_VERSIONS}", file=sys.stderr)
        return 1
    
    print(f"Version {args.version} is valid")
    return 0

if __name__ == "__main__":
    sys.exit(main())
```text

### Wine Patches

Wine patches follow the **upstream Wine patch format** with clear commit messages.

#### Patch Conventions

| Rule | Description |
|---|---|
| Format | Unified diff (`git diff` / `git apply`) |
| Context | 3 lines of context minimum |
| Commit message | `<area>: <description>\n\n<explanation>` |
| Arch guards | `#ifdef __x86_64__` for x86_64-specific code |
| Licensing | Keep LGPL-2.1 patches in `patches/`, GPL-3.0 in `scripts/` |

#### Example Patch Header

```diff
diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index abc123..def456 100644
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -1234,6 +1234,22 @@ static int handle_cet_nop(void *addr)
     case 0x1E: /* CET shadow stack NOP */
         /* ... existing code ... */
- case 0x1F: /* Multi-byte NOP (VMProtect) */
- /* Rosetta 2 faults on 0F 1F; decode and skip */
- ...
```text

---

## Build & Release Processes

### Building the Patched Wine

#### One-Shot Build

```bash

# Build everything: deps -> fetch -> patch -> configure -> build

./scripts/build-wine.sh all
```bash

#### Step-by-Step

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches

./scripts/build-wine.sh apply

# 4. Configure (64-bit-only, under Rosetta)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```python

#### Build Options

```bash

# Force plain output (CI/pipes)

NO_UI=1 ./scripts/build-wine.sh all

# Skip dependency check

SKIP_DEPS=1 ./scripts/build-wine.sh fetch

# Use specific Wine tag

WINE_TAG=wine-11.0 ./scripts/build-wine.sh fetch
```bash

### Swapping into CrossOver

```bash

# Automated swap (recommended)

./

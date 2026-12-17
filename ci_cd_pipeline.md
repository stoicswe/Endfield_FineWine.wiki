# FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build System](#build-system)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Release Process](#release-process)
12. [Development Tools & Resources](#development-tools--resources)

---

## Project Overview

FineWine is a compatibility layer for running Windows games on Apple Silicon Macs. It consists of two main projects:

| Component | Description | Target |
|-----------|-------------|--------|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (ARM64 + FEX) | Many games, macOS 26+, no CrossOver/Rosetta 2 |
| **FineWine Patcher** | Patches CrossOver 26.3 for Arknights: Endfield + ACE anti-cheat | Endfield only, macOS 15+, requires licensed CrossOver |

### Key Technologies

- **Wine 12** (native ARM64) with FineWine patches
- **FEX** — x86_64/32-bit emulation on ARM64 (no Rosetta 2)
- **DXMT** — Direct3D 10/11 → Metal translation
- **KosmicKrisp / MoltenVK** — Vulkan → Metal
- **vkd3d-proton** — Direct3D 12 → Vulkan
- **MSync** — Mach semaphore-based synchronization

---

## Development Environment Setup

### Prerequisites

| Tool | Version | Installation |
|------|---------|--------------|
| macOS | 26+ (FineWine), 15+ (Patcher) | System update |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | Latest (ARM64, `/opt/homebrew`) | [brew.sh](https://brew.sh) |
| Git | Latest | `brew install git` |
| Python | 3.10+ | `brew install python` |
| Rust | Latest stable | `brew install rust` |

### Build Dependencies

```bash

# Core build tools

brew install bison mingw-w64 pkgconf ccache meson ninja

# Graphics stack dependencies

brew install freetype gnutls molten-vk sdl2

# For FEX/DXMT builds

brew install llvm@17  # or specific version per finewine-sources.lock
```bash

### Repository Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules if any

git submodule update --init --recursive
```bash

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
export MACOSX_DEPLOYMENT_TARGET=15.0  # or 26.0 for FineWine standalone
export CC=clang
export CXX=clang++
```bash

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/           # CI/CD helper scripts
│   └── workflows/         # GitHub Actions workflows
├── docs/                  # Documentation (this file + user guides)
│   ├── project-information/  # Engineering write-ups (00-59)
│   └── images/
├── finewine-app/          # FineWine standalone macOS app (Swift)
│   ├── Sources/
│   │   ├── FineWineCore/     # Core logic (prefixes, runtime, settings)
│   │   ├── FineWine/         # UI, menu bar, windows
│   │   └── FineWinePatcher/  # Patcher integration
│   ├── Resources/
│   │   ├── Entitlements/
│   │   └── Localizable.strings
│   ├── Tests/
│   └── scripts/
├── patcher-app/           # FineWine Patcher macOS app (Swift)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   └── Resources/
├── patches/               # Wine/FEX/DXMT/MoltenVK/KosmicKrisp patches
│   ├── x64/               # x86_64 (Rosetta) patches
│   │   ├── stage1-macos/     # Rosetta signal fixes
│   │   └── stage2-dwproton/  # Anti-cheat patches from dw-proton
│   ├── ARM/               # ARM64 (CrossOver ARM) patches
│   ├── runtime/           # FineWine runtime patches
│   ├── fex/               # FEX emulator patches
│   ├── dxmt/              # DXMT patches
│   ├── moltenvk/          # MoltenVK patches
│   ├── kosmickrisp/       # KosmicKrisp patches
│   ├── vkd3d-proton/      # vkd3d-proton patches
│   ├── dxvk/              # DXVK patches
│   ├── mtld3d/            # mtld3d patches
│   └── gldirect/          # GLDirect patches
├── scripts/               # Build, deploy, test scripts
│   ├── lib/               # Shared libraries
│   ├── build-*.sh         # Component build scripts
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── test-finewine-runtime.sh
│   └── capture-hang.sh
├── runtime-extras/        # Additional runtime components
│   ├── steam-bridge/      # Steam compatibility
│   ├── notification-helper/
│   └── dialog-answerer/
├── tests/                 # Test programs
│   └── runtime/
├── build/                 # Build output (gitignored)
├── finewine-sources.lock  # Pinned dependency versions
├── CONTRIBUTING.md
└── README.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                        FineWine App                              │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │ Menu Bar    │  │ Prefix Manager│  │ Runtime Manager        │ │
│  │ Shortcuts   │  │ (bottles)     │  │ (Wine + FEX + DXMT...) │ │
│  └─────────────┘  └──────────────┘  └────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      FineWine Runtime                            │
│  ┌──────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────────┐  │
│  │ Wine 12  │ │ FEX    │ │ DXMT   │ │ MoltenVK│ │ vkd3d-proton│  │
│  │ (ARM64)  │ │ (x64)  │ │ (D3D11)│ │ (Vulkan)│ │ (D3D12)    │  │
│  └──────────┘ └────────┘ └────────┘ └────────┘ └────────────┘  │
│  ┌──────────┐ ┌────────┐ ┌────────┐ ┌────────┐                  │
│  │ KosmicKrisp│ │ mtld3d │ │ GLDirect│ │ MSync  │                  │
│  │ (Vulkan)  │ │ (D3D9) │ │ (OpenGL)│ │ (Sync) │                  │
│  └──────────┘ └────────┘ └────────┘ └────────┘                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Windows Game Process                          │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ Game (x64/ARM64/32-bit) → FEX/Wine → Metal → Apple GPU     │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```text

### FineWine Patcher Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                      FineWine Patcher                            │
│  ┌──────────────┐  ┌─────────────────┐  ┌────────────────────┐  │
│  │ CrossOver    │  │ Wine Module     │  │ Bottle Creator     │  │
│  │ Copy Manager │  │ Swapper         │  │ (Arknights Endfield)│  │
│  └──────────────┘  └─────────────────┘  └────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              Patched CrossOver (CrossOver_Endfield_Patch.app)   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ Stock CrossOver 26.3 + Patched Modules:                    │ │
│  │ • ntdll.so (Rosetta fixes + QPC timing)                    │ │
│  │ • kernel32.dll (KiUser*Dispatcher int3 spoof)              │ │
│  │ • ntoskrnl.exe (NT kernel backports + ACE-CORE support)    │ │
│  │ • lsass.exe, wineboot.exe, wineserver, rundll32.exe        │ │
│  │ • winemac.so, winemac.drv, dwmapi.dll (launcher fixes)     │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```json

---

## Coding Standards & Guidelines

### Swift (finewine-app, patcher-app)

```swift
// File: FineWineCore/Runtime.swift
// ✅ Good: Clear naming, documentation, proper error handling

/// Represents a Wine runtime that FineWine can use to create prefixes.
public struct Runtime: Identifiable, Codable, Hashable, Sendable {
    public let id: String
    public let name: String
    public let version: String
    public let wineVersion: String
    public let architecture: String
    public let graphics: GraphicsBackends?
    public let capabilities: [Capability]
    // ...
    
    /// Validates the runtime structure and returns any errors.
    public func validate() throws {
        guard !id.isEmpty else { throw ValidationError.missingID }
        guard FileManager.default.fileExists(atPath: loaderURL.path) else {
            throw ValidationError.missingLoader
        }
        // ...
    }
}

// ❌ Avoid: Force unwrapping, unclear names, missing documentation
func badExample(_ x: String?) {
    let y = x!  // Crash risk
    print(y)
}
```javascript

**Swift Guidelines:**
- Use `public`/`internal`/`private` explicitly
- Prefer `struct` over `class` for value types
- Use `async`/`await` for concurrency
- Document all public APIs with `///`
- Handle errors with `throws`/`Result`, never force-unwrap
- Use `@Sendable` for closures crossing concurrency boundaries
- Follow [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)

### Shell Scripts (scripts/)

```bash

# !/usr/bin/env bash

# File: scripts/build-wine.sh

# ✅ Good: Strict mode, clear functions, error handling

set -euo pipefail
IFS=$'\n\t'

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly BUILD_DIR="${BUILD_DIR:-${SCRIPT_DIR}/../build}"

# Color output

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m'

log_info()  { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# Functions do one thing

fetch_wine_source() {
    local version="${CX_VER:-26.3.0}"
    local url="https://media.codeweavers.com/pub/crossover/source/crossover-sources-${version}.tar.gz"

# ...

}

# Main entry point

main() {
    local command="${1:-all}"
    case "$command" in
        deps)    install_deps ;;
        fetch)   fetch_wine_source ;;
        apply)   apply_patches ;;
        configure) configure_wine ;;
        build)   build_wine ;;
        all)     install_deps && fetch_wine_source && apply_patches && configure_wine && build_wine ;;
        *)       log_error "Unknown command: $command"; exit 1 ;;
    esac
}

main "$@"
```python

**Shell Guidelines:**
- Always `set -euo pipefail`
- Use `readonly` for constants
- Functions should be small and single-purpose
- Quote all variables (`"$var"`)
- Use `shellcheck` (CI enforces this)
- Log with consistent prefixes: `[INFO]`, `[WARN]`, `[ERROR]`

### Python (scripts/lib/, .github/scripts/)

```python

# File: scripts/lib/fex-pkg_resources.py

# ✅ Good: Type hints, docstrings, error handling

from __future__ import annotations
import subprocess
from pathlib import Path
from typing import Optional

def run_command(
    cmd: list[str],
    cwd: Optional[Path] = None,
    env: Optional[dict[str, str]] = None,
    capture: bool = True,
) -> subprocess.CompletedProcess:
    """Run a command with consistent error handling."""
    result = subprocess.run(
        cmd,
        cwd=cwd,
        env={**os.environ, **(env or {})},
        capture_output=capture,
        text=True,
        check=False,
    )
    if result.returncode != 0:
        raise RuntimeError(f"Command failed: {' '.join(cmd)}\n{result.stderr}")
    return result
```python

**Python Guidelines:**
- Python 3.10+ with type hints
- Use `pathlib` over `os.path`
- Follow PEP 8 (enforced by `ruff` in CI)
- Docstrings for all public functions (Google style)

### Patch Files (patches/)

```diff

# File: patches/x64/stage1-macos/0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch

# ✅ Good: Clear subject, proper context, minimal changes

From: FineWine <finewine@example.com>
Subject: [PATCH] macOS: Rosetta 2 signal fixes for NOP and privileged instructions

Rosetta 2 faults on multi-byte NOPs (0F 1F) and mis-classifies
privileged instructions (mov cr3) as illegal opcode instead of
privileged instruction exception.

Fix both in the signal handler's TRAP_x86_PRIVINFLT case.

Signed-off-by: FineWine Bot <bot@finewine.example.com>
---
 dlls/ntdll/unix/signal_x86_64.c | 45 ++++++++++++++++++++++++++++++++++++---
 1 file changed, 42 insertions(+), 3 deletions(-)

diff --git a/dlls/ntdll/unix

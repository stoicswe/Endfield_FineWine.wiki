# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build System](#build-system)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Release Process](#release-process)
10. [Code Review Procedures](#code-review-procedures)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for anti-cheat compatibility
- **Build scripts** to compile patched Wine modules
- **Deployment scripts** to swap modules into CrossOver.app
- **GUI Patcher app** (Swift/SwiftUI) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

- Two novel **Rosetta 2 bug fixes** in `signal_x86_64.c` (NOP skip + privileged instruction handling)
- Port of **dw-proton's ACE anti-cheat patches** (17 ntoskrnl.exe backports, int3 dispatcher spoof, QPC timing)
- **Surgical module swap** architecture (only 3 Wine modules replaced)
- **DXMT + `-force-d3d11`** graphics path for optimal performance

### License

- **Tooling, scripts, documentation, patcher UI**: GNU GPL-3.0-or-later
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **Built artifacts**: Bundle patched Wine modules (LGPL-2.1) + MoltenVK (Apache-2.0)

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac Hardware** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Time** | ~10 min (M4 10-core) | 1.5–2.5h cold on 3-vCPU CI runner |

### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but these help)

brew install freetype gnutls molten-vk sdl2

# Optional: for MoltenVK patching

brew install cmake ninja python3
```python

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/opt/bison/bin:$PATH"  # bison 3.0+ must be first
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$HOME/Endfield_FineWine/build"
export INSTALLROOT="$HOME/Endfield_FineWine/install"
```bash

### Verify Setup

```bash

# Check Rosetta 2

arch -x86_64 /usr/bin/arch  # Should output "i386"

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Must be 26.3.x

# Check toolchain

bison --version  # Must be 3.0+
clang --version  # Apple clang 15+
mingw64-gcc --version
meson --version
```text

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── notproton.md
│   └── project-information/        # Engineering write-ups (00-17)
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   └── ...
│   ├── Tests/
│   ├── Resources/
│   ├── build-app.sh
│   └── README.md
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/           # Rosetta 2 fixes (2 patches)
│   │   ├── stage2-dwproton/        # dw-proton ACE patches
│   │   │   ├── em-backports/       # 17 ntoskrnl.exe functions
│   │   │   ├── misc/               # int3 hack, NtDelayExecution QPC
│   │   │   └── ace-core/           # ACE-CORE regression fixes
│   │   └── moltenvk/               # MoltenVK patches
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Module deployment
│   ├── create-bottle.sh            # Bottle creation
│   ├── launch-endfield.sh          # Game launch (reference)
│   ├── notproton-register.sh       # Steam/NotProton integration
│   ├── 01-capture-failure.sh       # Debug capture
│   ├── build-moltenvk.sh
│   ├── package.sh
│   ├── apply-modules.sh
│   └── lib/                        # Shared shell functions
│       ├── menu-helper.sh
│       └── common.sh
├── tests/
│   └── test-msync-waitall.py       # MSync test
├── mod-injection/                  # XXMI/EFMI mod research (separate)
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md
├── README.md
└── .gitignore
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield.exe (Unity IL2CPP)                  │
├─────────────────────────────────────────────────────────────────┤
│  VMProtect/TenProtect (EndfieldBase.dll)                        │
│       │                                                         │
│       ▼                                                         │
│  Rosetta Fix 1: 0F 1F NOP skip (signal_x86_64.c)               │
│  Rosetta Fix 2: mov cr3 → PRIV_INSTRUCTION (signal_x86_64.c)   │
│       │                                                         │
│       ▼                                                         │
│  ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)                 │
│       │                                                         │
│       ├─► kernel32.dll: KiUser*Dispatcher int3 spoof           │
│       ├─► ntdll.so: NtDelayExecution QPC timing                │
│       └─► ntoskrnl.exe: 17 backported kernel functions         │
│       │                                                         │
│       ▼                                                         │
│  Unity Engine Renderer                                          │
│       │                                                         │
│       ├─► -force-d3d11 → DXMT (D3D11→Metal)  ← RECOMMENDED     │
│       ├─► -force-metal → D3DMetal (GPTK4)                       │
│       └─► -force-vulkan → MoltenVK (patched 1.4.2)             │
│       │                                                         │
│       ▼                                                         │
│  Apple Silicon GPU (Metal 3/4)                                  │
└─────────────────────────────────────────────────────────────────┘
```text

### Module Swap Architecture

Only **3 Wine modules** are swapped into CrossOver:

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 NT kernel backports |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Shell Scripts (Bash)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# File: scripts/example.sh

# Description: Brief description

# Usage: ./scripts/example.sh [options]

set -euo pipefail
IFS=$'\n\t'

# Constants

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

# Colors (only if TTY)

if [[ -t 1 ]]; then
    readonly RED='\033[0;31m'
    readonly GREEN='\033[0;32m'
    readonly YELLOW='\033[1;33m'
    readonly NC='\033[0m'
else
    readonly RED='' GREEN='' YELLOW='' NC=''
fi

# Logging functions

log_info()  { echo -e "${GREEN}[INFO]${NC}  $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC}  $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*"; }
log_debug() { [[ "${DEBUG:-0}" == "1" ]] && echo -e "[DEBUG] $*"; }

# Error handling

cleanup() {
    local exit_code=$?

# Cleanup logic

    exit $exit_code
}
trap cleanup EXIT INT TERM

# Main function

main() {

# Parse arguments

# Validate prerequisites

# Execute steps

}

main "$@"
```python

**Standards:**
- `set -euo pipefail` at top
- Use `readonly` for constants
- Functions for repeated logic
- Structured logging (INFO/WARN/ERROR/DEBUG)
- Trap EXIT for cleanup
- No global mutable state
- ShellCheck clean (`shellcheck scripts/*.sh`)

### Swift (Patcher App)

```swift
// File: Sources/FineWinePatcher/Example.swift
// Description: Brief description

import Foundation
import OSLog

/// Brief type description
public struct Example: Sendable {
    // MARK: - Properties
    
    private let logger = Logger(subsystem: "com.stoicswe.FineWinePatcher", category: "Example")
    
    // MARK: - Public API
    
    /// Performs the operation
    /// - Parameter input: Description
    /// - Returns: Result description
    /// - Throws: PatchError on failure
    public func perform(_ input: String) throws -> String {
        logger.info("Starting operation with input: \(input, privacy: .public)")
        
        // Implementation
        let result = try process(input)
        
        logger.info("Operation completed successfully")
        return result
    }
    
    // MARK: - Private
    
    private func process(_ input: String) throws -> String {
        // Private implementation
    }
}
```html

**Standards:**
- Swift 5.9+ / Swift 6 language mode
- `Sendable` conformance for concurrency
- Structured logging with `OSLog` (privacy-aware)
- Comprehensive doc comments (///)
- Error handling with typed `PatchError` enum
- No force unwrapping (`!`) without justification
- Async/await for I/O operations

### C/C++ (Wine Patches)

```c
/* File: dlls/ntdll/unix/signal_x86_64.c
- Description: Rosetta 2 signal handling fixes
- License: LGPL-2.1-or-later
 */

# include "ntdll.h"

# include <wine/debug.h>

WINE_DEFAULT_DEBUG_CHANNEL(ntdll);

/* Skip multi-byte 0F 1F NOP instructions that Rosetta faults on */
static BOOL handle_rosetta_nop(CONTEXT *context, const BYTE *code)
{
    /* 0F 1F /0 - multi-byte NOP (modrm = 00-xxx-xxx) */
    if (code[0] == 0x0F && code[1] == 0x1F) {
        UINT len = 2;  /* 0F 1F */
        
        /* ModR/M byte */
        BYTE modrm = code[2];
        len++;
        
        /* SIB byte if mod != 3 and rm == 4 */
        if ((modrm & 0xC7) == 0x04) {
            len++;  /* SIB */
            
            /* 32-bit displacement if SIB.base == 5 and mod == 0 */
            if ((code[3] & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) {
                len += 4;
            }
        }
        /* 32-bit displacement if mod == 0 and rm == 5 */
        else if ((modrm & 0xC7) == 0x05 && (modrm & 0xC0) == 0x00) {
            len += 4;
        }
        /* 8/32-bit displacement for mod == 1/2 */
        else if ((modrm & 0xC0) == 0x40) {
            len += 1;
        }
        else if ((modrm & 0xC0) == 0x80) {
            len += 4;
        }
        
        context->Rip += len;
        return TRUE;
    }
    return FALSE;
}

/* Deliver PRIV_INSTRUCTION for privileged instructions on Rosetta */
static DWORD rosetta_exception_code(EXCEPTION_RECORD *record, CONTEXT *context)
{
    if (record->ExceptionCode == EXCEPTION_ILLEGAL_INSTRUCTION) {
        const BYTE *code = (const BYTE *)context->Rip;
        
        /* Check for privileged instructions using Wine's helper */
        if (is_privileged_instr(code)) {
            return EXCEPTION_PRIV_INSTRUCTION;
        }
    }
    return record->ExceptionCode;
}
```javascript

**Standards:**
- Follow Wine's coding style (Linux kernel style)
- `WINE_DEFAULT_DEBUG_CHANNEL` for logging
- Static functions for encapsulation
- Comprehensive comments for non-obvious logic
- No C++ features in C files
- Proper error codes (NTSTATUS)

### Python (CI Scripts)

```python

# !/usr/bin/env python3

# -*- coding: utf-8 -*-

"""Brief description.

Usage: python3 script.py [options]
"""

import argparse
import logging
import sys
from pathlib import Path
from typing import Optional

# Configure logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    datefmt="%H:%M:%S"
)
logger =

# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for anti-cheat compatibility
- **Build scripts** for compiling patched Wine modules
- **Deployment scripts** for surgical module replacement in CrossOver
- **GUI Patcher App** (Swift/SwiftUI) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 NOP-skip fix (`0F 1F` multi-byte NOPs) |
| **ACE Anti-Cheat** | `ntoskrnl.exe` backports (17 functions) + `KiUser*Dispatcher` int3 spoof |
| **Graphics** | DXMT + `-force-d3d11` for D3D11→Metal translation |
| **Deployment** | Surgical swap of 3 Wine modules into CrossOver.app |

### License

- **Tooling, scripts, documentation, patcher UI**: GNU GPL-3.0-or-later
- **Wine patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights
- **Built artifacts**: Bundle patched Wine (LGPL-2.1) + MoltenVK (Apache-2.0)

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Time** | ~20-60 min | Build on M4 Pro; 1.5-2.5h on CI |

### Required Homebrew Packages

```bash

# Build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime dependencies (for Wine)

brew install freetype gnutls molten-vk sdl2 gphoto2 gst-plugins-base krb5 sane-backends

# Optional: for DXVK (v21+)

brew install meson glslang
```bash

### Environment Variables

```bash

# Required for 64-bit build under Rosetta

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Verify bison Version

```bash

# CRITICAL: Must be ≥ 3.0 and ahead of system bison (2.3)

which bison          # Must NOT be /usr/bin/bison
bison --version      # Should show 3.x or higher
```text

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   ├── mod-injection/              # Modding research (XXMI/EFMI)
│   └── project-information/        # Engineering write-ups
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   └── Models.swift
│   ├── Tests/
│   ├── Resources/
│   ├── Package.swift
│   └── README.md
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── stage1-macos/               # Rosetta 2 fixes (novel)
│   │   └── 0001-ntdll-signal-x86_64-Rosetta-NOP-skip-and-privileged-instruction.patch
│   ├── stage2-dwproton/            # Ported from dw-proton
│   │   ├── em-backports/           # 17 ntoskrnl.exe functions
│   │   ├── misc/                   # int3 hack, QPC timing, etc.
│   │   └── ace-core/               # ACE-CORE regression fixes
│   ├── moltenvk/                   # MoltenVK patches
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Module deployment
│   ├── create-bottle.sh            # Bottle creation & config
│   ├── launch-endfield.sh          # Game launcher
│   ├── build-moltenvk.sh           # MoltenVK build
│   ├── package.sh                  # Artifact packaging
│   ├── apply-modules.sh            # Module application
│   ├── notproton-register.sh       # NotProton integration
│   ├── 01-capture-failure.sh       # Debug capture
│   └── README.md
├── tests/
│   └── test-msync-waitall.py       # MSync test
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md
└── README.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Source     │    │   Build      │    │   Deploy     │      │
│  │   Wine 11.0  │───▶│   (x86_64)   │───▶│   CrossOver  │      │
│  │   (CrossOver)│    │   Rosetta 2  │    │   26.3 Copy  │      │
│  └──────────────┘    └──────────────┘    └──────┬───────┘      │
│        │                    │                    │              │
│        ▼                    ▼                    ▼              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    PATCH SET (24 patches)                 │  │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐  │  │
│  │  │ Stage 1     │ │ Stage 2     │ │ ACE-CORE (new)      │  │  │
│  │  │ (macOS)     │ │ (dw-proton) │ │ (Oct 2026)          │  │  │
│  │  │ • NOP skip  │ │ • 17 em-    │ │ • DriverInit return │  │  │
│  │  │ • mov cr3   │ │   backports │ │   address fix       │  │  │
│  │  │   fix       │ │ • int3 hack │ │ • lsass.exe stub    │  │  │
│  │  │             │ │ • QPC timing│ │ • MDL/section fixes │  │  │
│  │  └─────────────┘ └─────────────┘ └─────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              SURGICAL MODULE SWAP (3 modules)             │  │
│  │  • lib/wine/x86_64-unix/ntdll.so          (Rosetta fixes) │  │
│  │  • lib/wine/x86_64-windows/kernel32.dll   (int3 spoof)    │  │
│  │  • lib/wine/x86_64-windows/ntoskrnl.exe   (em-backports)  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    RUNTIME STACK                          │  │
│  │  Endfield.exe (Unity IL2CPP)                              │  │
│  │       │                                                   │  │
│  │       ▼                                                   │  │
│  │  VMProtect/TenProtect (tpshell) ──▶ Rosetta NOP fix      │  │
│  │       │                                                   │  │
│  │       ▼                                                   │  │
│  │  ACE Anti-Cheat ──▶ ntoskrnl backports + int3 spoof      │  │
│  │       │                                                   │  │
│  │       ▼                                                   │  │
│  │  Unity Engine ──▶ DXMT (-force-d3d11) ──▶ Metal/GPU      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Key Modules

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 backported NT kernel functions |

---

## Coding Standards & Guidelines

### Shell Scripts (Bash)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 2 -*-

# Strict mode

set -euo pipefail
IFS=$'\n\t'

# Constants at top

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

# Color output (respect NO_COLOR)

if [[ -t 1 && -z "${NO_COLOR:-}" ]]; then
    readonly RED='\033[0;31m'
    readonly GREEN='\033[0;32m'
    readonly YELLOW='\033[1;33m'
    readonly BLUE='\033[0;34m'
    readonly NC='\033[0m'
else
    readonly RED='' GREEN='' YELLOW='' BLUE='' NC=''
fi

# Logging functions

log_info()  { echo -e "${BLUE}[INFO]${NC}  $*"; }
log_ok()    { echo -e "${GREEN}[OK]${NC}    $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC}  $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*"; }

# Progress UI (disabled in CI/pipe)

if [[ -t 1 && -z "${NO_UI:-}" && -z "${CI:-}" ]]; then

# Use ANSI escape codes for live dashboard

    enable_ui=true
else
    enable_ui=false
fi
```python

**Guidelines:**
- Use `set -euo pipefail` in all scripts
- Prefer `readonly` for constants
- Functions for repeated logic
- Respect `NO_COLOR`, `NO_UI`, `CI` environment variables
- Full logs always written to `build/<step>.log`
- UI dashboard only on interactive TTY

### Swift (Patcher App)

```swift
// File: Sources/FineWinePatcher/PatcherEngine.swift
// Follows Swift API Design Guidelines

import Foundation
import CryptoKit

/// Errors that can occur during patching
enum PatchError: LocalizedError, Equatable {
    case sourceNotFound(String)
    case destinationExists(String)
    case codesignFailed(String)
    case verificationFailed(String)
    case unsupportedCrossOverVersion(String)
    
    var errorDescription: String? {
        switch self {
        case .sourceNotFound(let path):
            return "CrossOver.app not found at \(path)"
        case .destinationExists(let path):
            return "Destination already exists: \(path)"
        case .codesignFailed(let details):
            return "Code signing failed: \(details)"
        case .verificationFailed(let details):
            return "Bundle verification failed: \(details)"
        case .unsupportedCrossOverVersion(let version):
            return "Unsupported CrossOver version: \(version). Requires 26.3."
        }
    }
}

/// Core patching engine - stateless, testable
final class PatcherEngine {
    private let fileManager: FileManager
    private let processRunner: ProcessRunner
    
    init(fileManager: FileManager = .default,
         processRunner: ProcessRunner = SystemProcessRunner()) {
        self.fileManager = fileManager
        self.processRunner = processRunner
    }
    
    /// Apply patches to CrossOver
    func patch(source: URL, destination: URL, options: PatchOptions) async throws {
        // Implementation...
    }
}
```json

**Guidelines:**
- Follow [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
- Use `async/await` for async operations
- Protocol-oriented for testability (`ProcessRunner` protocol)
- Comprehensive error types with `LocalizedError`
- Document public APIs with `///` comments

### Patch Files (Wine)

```c
/*
- Patch format: Unified diff with context
- File: patches/stage1-macos/0001-ntdll-signal-x86_64-Rosetta-NOP-skip-and-privileged-instruction.patch
 */

diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index abcdef1..1234567 100644
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,28 @@ static LONG WINAPI segv_handler(PEXCEPTION_POINTER

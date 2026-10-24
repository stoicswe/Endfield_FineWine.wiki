# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging & Troubleshooting](#debugging--troubleshooting)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for anti-cheat compatibility
- **Build scripts** to compile patched Wine modules
- **Deployment scripts** to swap modules into CrossOver.app
- **Bottle creation** and game installation automation
- **GUI Patcher** (FineWine Patcher.app) for end-users

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 NOP fault fix (`0F 1F` multi-byte NOP skip) |
| **ACE Anti-Cheat** | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof + QPC timing |
| **Graphics** | DXMT (`-force-d3d11`) + D3DMetal/GPTK4 for 120 FPS on M4 Pro |
| **Deployment** | Surgical 3-module swap (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) |

### License

- **Tooling, scripts, documentation, patcher UI**: GNU GPL-3.0-or-later
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **Built artifacts**: Bundle patched Wine modules (LGPL-2.1) + MoltenVK (Apache-2.0)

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

### Homebrew Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but build needs headers)

brew install freetype gnutls molten-vk sdl2

# Optional: for DXVK/Vulkan development

brew install glslang vulkan-headers vulkan-loader
```bash

### Environment Variables

```bash

# Required for 64-bit-only build under Rosetta

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Force x86_64 build (Rosetta)

export ARCH_FLAGS="-arch x86_64"
```bash

### Verify Setup

```bash

# Check Rosetta 2

arch -x86_64 /usr/bin/arch

# Should output: i386

# Check bison version (must be ≥3.0, not system 2.3)

which bison

# Should be: /opt/homebrew/bin/bison

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Should be: 26.3.0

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
│   └── workflows/                  # GitHub Actions
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & developer documentation
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── graphics-performance.md
│   ├── technical.md
│   └── project-information/        # Engineering deep-dives
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── 03-crossover-wine-architecture.md
│       ├── 04-building-crossover-wine.md
│       ├── 05-swapping-into-crossover.md
│       ├── 06-graphics-and-gptk.md
│       ├── 07-rosetta-and-windows-spoofing.md
│       ├── 08-risks-unknowns-open-questions.md
│       ├── 09-implementation-roadmap.md
│       ├── 10-milestone-1-results.md
│       ├── 11-linux-vs-macos-comparison.md
│       ├── 12-stage1-protector-fault.md
│       ├── 13-working-solution.md
│       ├── 14-ace-core-regression.md
│       ├── 15-launcher-qtwebengine-crash.md
│       └── references.md
├── mod-injection/                  # Modding research (XXMI/EFMI)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── stage1-macos/               # Rosetta 2 fixes (novel)
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   ├── stage2-dwproton/            # Ported from dw-proton
│   │   ├── em-backports/           # 17 ntoskrnl.exe functions
│   │   ├── misc/                   # int3 hack, NtDelayExecution QPC
│   │   └── ace-core/               # ACE-CORE regression fixes
│   └── moltenvk/                   # MoltenVK patches for Vulkan
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── README.md
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   └── Models.swift
│   ├── Tests/
│   └── Package.swift
├── scripts/                        # Build & deployment automation
│   ├── README.md
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver.app
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Launch game with args
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules for distribution
│   ├── apply-modules.sh            # Apply modules to CrossOver
│   ├── 01-capture-failure.sh       # Debug log capture
│   ├── diagnose-vulkan.sh          # Vulkan diagnostics
│   ├── check-telemetry-privacy.py  # Privacy audit
│   ├── validate-issue-version.py   # Issue validation
│   └── test-msync-waitall.py       # MSync test
├── tests/                          # Test scripts
│   └── test-msync-waitall.py
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md                 # Contribution guidelines
└── README.md                       # Project overview
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                     Endfield.exe (Unity IL2CPP)                 │
├─────────────────────────────────────────────────────────────────┤
│  Protector (VMProtect/TenProtect) → EndfieldBase.dll           │
│         │                                                       │
│         ▼                                                       │
│  ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)                 │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Patched CrossOver Wine Modules             │   │
│  │  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐  │   │
│  │  │ ntdll.so    │  │ kernel32.dll │  │ ntoskrnl.exe   │  │   │
│  │  │ • NOP skip  │  │ • int3 spoof │  │ • 17 backports │  │   │
│  │  │ • QPC wait  │  │              │  │ • ACE-CORE fix │  │   │
│  │  │ • cr3 fix   │  │              │  │ • lsass stub   │  │   │
│  │  └─────────────┘  └──────────────┘  └────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                       │
│         ▼                                                       │
│  Graphics Backend: DXMT (-force-d3d11) → Metal                  │
│         │                    (or D3DMetal / DXVK)               │
│         ▼                                                       │
│  Apple Silicon GPU (Metal 3/4)                                  │
└─────────────────────────────────────────────────────────────────┘
```text

### Module Swap Architecture

Only **3 modules** are swapped into CrossOver; everything else remains stock:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions + ACE-CORE fixes |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# SPDX-License-Identifier: GPL-3.0-or-later

# Description: Brief description of script purpose

# Usage: script-name [options] <args>

set -euo pipefail
IFS=$'\n\t'

# Color output (respect NO_COLOR)

if [[ -t 1 && -z "${NO_COLOR:-}" ]]; then
    RED='\033[0;31m' GREEN='\033[0;32m' YELLOW='\033[1;33m' BLUE='\033[0;34m' NC='\033[0m'
else
    RED='' GREEN='' YELLOW='' BLUE='' NC=''
fi

# Logging functions

log_info()  { echo -e "${BLUE}[INFO]${NC}  $*"; }
log_ok()    { echo -e "${GREEN}[OK]${NC}    $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC}  $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*"; }

# UI mode detection (for CI vs interactive)

if [[ -t 1 && -z "${NO_UI:-}" ]]; then
    UI_MODE=1
else
    UI_MODE=0
fi

# Always write full logs

LOG_DIR="${BUILDROOT:-$PWD/build}/logs"
mkdir -p "$LOG_DIR"
exec > >(tee -a "$LOG_DIR/$(basename "$0" .sh).log") 2>&1
```python

**Standards:**
- `set -euo pipefail` at top
- Functions for repeated logic
- Respect `NO_UI=1` for CI (plain logs)
- Full logs always written to `build/<step>.log`
- Progress bars/checklists in interactive mode
- Environment variable overrides for all configurable paths

### Swift Code (`patcher-app/`)

```swift
// SPDX-License-Identifier: GPL-3.0-or-later
// FineWinePatcher - Module.swift
// Description: Brief description

import Foundation
import CryptoKit

// MARK: - Error Types
enum PatchError: LocalizedError, Equatable {
    case missingCrossOver(String)
    case codesignFailed(String)
    case moduleNotFound(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .missingCrossOver(let path): return "CrossOver not found at \(path)"
        case .codesignFailed(let msg): return "Code signing failed: \(msg)"
        case .moduleNotFound(let name): return "Required module not found: \(name)"
        case .verificationFailed(let msg): return "Verification failed: \(msg)"
        }
    }
}

// MARK: - Async Operations
extension Process {
    @discardableResult
    static func run(_ executable: String, _ args: String...,
                    env: [String: String] = [:]) async throws -> String {
        let process = Process()
        process.executableURL = URL(fileURLWithPath: executable)
        process.arguments = args
        process.environment = ProcessInfo.processInfo.environment.merging(env) { _, new in new }
        
        let outputPipe = Pipe()
        process.standardOutput = outputPipe
        process.standardError = outputPipe
        
        try process.run()
        process.waitUntilExit()
        
        let data = outputPipe.fileHandleForReading.readDataToEndOfFile()
        let output = String(data: data, encoding: .utf8) ?? ""
        
        guard process.terminationStatus == 0 else {
            throw PatchError.codesignFailed("Exit \(process.terminationStatus):

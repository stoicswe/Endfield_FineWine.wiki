# Endfield_FineWine — Development Documentation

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

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Wine patches** for Rosetta 2 signal handling and ACE anti-cheat compatibility
- **Build & deployment scripts** for creating a patched CrossOver application
- **GUI patcher application** (FineWine Patcher.app) for end-user installation
- **Documentation** covering graphics backends, performance tuning, and troubleshooting

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 `0F 1F` NOP fault fix in `signal_x86_64.c` |
| **ACE Anti-Cheat** | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof + QPC timing |
| **Graphics** | DXMT (`-force-d3d11`) + D3DMetal/GPTK4 for Metal translation |
| **Deployment** | Surgical 3-module swap into CrossOver 26.3 with ad-hoc re-signing |

### License

- **Project tooling, scripts, documentation, patcher UI**: GNU GPL-3.0-or-later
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
| **Build Time** | ~10 min (M4 10-core) | 1.5–2.5 h cold on 3-vCPU CI runner |

### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but these help)

brew install freetype gnutls molten-vk sdl2

# Optional: for MoltenVK patching

brew install cmake python3
```python

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$HOME/Endfield_FineWine/build"
export INSTALLROOT="$HOME/Endfield_FineWine/install"
```bash

### Verify Setup

```bash

# Check Rosetta 2

arch -x86_64 /usr/bin/true && echo "Rosetta 2 working"

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Should output: 26.3.0

# Check Homebrew bison

which bison

# Should be: /opt/homebrew/opt/bison/bin/bison (NOT /usr/bin/bison)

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
│   └── workflows/                  # GitHub Actions workflows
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
│   └── project-information/        # Engineering deep-dives (15+ docs)
├── mod-injection/                  # XXMI/EFMI modding research (separate sub-package)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   └── ...
│   ├── Tests/
│   ├── Package.swift
│   ├── build-app.sh
│   └── README.md
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── stage1-macos/               # Rosetta 2 fixes (our novel patches)
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip.patch
│   ├── stage2-dwproton/            # Ported from dw-proton
│   │   ├── em-backports/           # 17 ntoskrnl.exe functions
│   │   ├── misc/                   # int3 hack, NtDelayExecution QPC
│   │   └── ace-core/               # ACE-CORE regression fixes (7 patches)
│   └── moltenvk/                   # MoltenVK patches (ported from mary-ext)
├── scripts/                        # Build & deployment automation
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy patched modules to CrossOver
│   ├── create-bottle.sh            # Create & configure game bottle
│   ├── launch-endfield.sh          # Game launcher with debug options
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules for distribution
│   ├── apply-modules.sh            # Apply modules to CrossOver copy
│   ├── notproton-register.sh       # NotProton/Steam integration
│   ├── 01-capture-failure.sh       # Failure capture for debugging
│   ├── diagnose-vulkan.sh          # Vulkan diagnostics
│   └── README.md
├── tests/
│   └── test-msync-waitall.py       # MSync test
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md
├── README.md
└── .gitignore
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                     Endfield_FineWine Architecture              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │   Source     │    │   Build      │    │   Deployment     │  │
│  │   CrossOver  │───▶│   Wine       │───▶│   swap-into-     │  │
│  │   Wine 11.0  │    │   (x86_64)   │    │   crossover.sh   │  │
│  └──────────────┘    └──────────────┘    └────────┬─────────┘  │
│         │                    │                    │            │
│         │         ┌──────────┴──────────┐        │            │
│         │         │   Apply Patches     │        │            │
│         │         │  • stage1-macos     │        │            │
│         │         │  • stage2-dwproton  │        │            │
│         │         │  • ace-core         │        │            │
│         │         └─────────────────────┘        │            │
│         │                                        ▼            │
│         │    ┌──────────────────────────────────────────┐    │
│         │    │     CrossOver_Endfield_Patch.app         │    │
│         │    │  /Applications/CrossOver_Endfield_Patch.app│   │
│         │    │  • lib/wine/x86_64-unix/ntdll.so         │    │
│         │    │  • lib/wine/x86_64-windows/kernel32.dll  │    │
│         │    │  • lib/wine/x86_64-windows/ntoskrnl.exe  │    │
│         │    │  • (optional) GPTK4 D3DMetal 4.0         │    │
│         │    │  • (optional) Patched MoltenVK 1.4.2     │    │
│         │    └──────────────────────────────────────────┘    │
│         │                                        │            │
│         ▼                                        ▼            │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                    Runtime                                │ │
│  │  Endfield.exe ──▶ VMProtect ──▶ ACE ──▶ Unity IL2CPP    │ │
│  │       │            │           │           │             │ │
│  │       ▼            ▼           ▼           ▼             │ │
│  │  0F 1F NOP    mov cr3     ntoskrnl    DXMT/D3DMetal      │ │
│  │  skip fix     PRIV_INSTR  backports   → Metal            │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Patched Modules

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions + ACE-CORE fixes |

---

## Coding Standards & Guidelines

### General Principles

1. **Minimal, Surgical Changes** — Only patch what's necessary; prefer 3-module swap over full Wine rebuild
2. **Upstream Compatibility** — Patches should be upstreamable to Wine/CodeWeavers where possible
3. **Auditability** — Every change must be traceable to a specific issue or requirement
4. **No Bundled Proprietary Code** — Never bundle CrossOver, GPTK, or game files
5. **License Compliance** — Wine patches remain LGPL-2.1; tooling is GPL-3.0

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# vim: set ft=sh ts=4 sw=4 et :

# 1. Use strict mode

set -euo pipefail
IFS=$'\n\t'

# 2. Descriptive variable names

CROSSOVER_APP="/Applications/CrossOver.app"
PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"
WINE_BUILD_DIR="${BUILDROOT}/wine-build64"

# 3. Functions for reusable logic

log_info() { printf '\033[1;34m[INFO]\033[0m %s\n' "$*"; }
log_error() { printf '\033[1;31m[ERROR]\033[0m %s\n' "$*" >&2; }
die() { log_error "$*"; exit 1; }

# 4. Validate prerequisites early

require_command() { command -v "$1" >/dev/null 2>&1 || die "Missing: $1"; }

# 5. Use --wait-children for CrossOver wine calls

# CrossOver's wine wrapper overwrites WINEDEBUG; use --debugmsg instead

```python

### Swift Code (`patcher-app/`)

```swift
// FineWinePatcher/PatcherEngine.swift
// Follows Swift API Design Guidelines

import Foundation
import UniformTypeIdentifiers

/// Errors that can occur during patching
enum PatchError: LocalizedError, Equatable {
    case sourceNotFound(String)
    case codesignFailed(String)
    case verificationFailed(String)
    case unsupportedCrossOverVersion(String)
    
    var errorDescription: String? {
        switch self {
        case .sourceNotFound(let path): return "CrossOver not found at \(path)"
        case .codesignFailed(let msg): return "Code signing failed: \(msg)"
        case .verificationFailed(let msg): return "Bundle verification failed: \(msg)"
        case .unsupportedCrossOverVersion(let v): return "Unsupported CrossOver version: \(v)"
        }
    }
}

/// Core patching engine - stateless, testable
final class PatcherEngine {
    private let fileManager: FileManager
    private let processRunner: ProcessRunning
    
    init(fileManager: FileManager = .default, processRunner: ProcessRunning = ProcessRunner()) {
        self.fileManager = fileManager
        self.processRunner = processRunner
    }
    
    /// Apply patches to create patched CrossOver app
    func createPatchedApp(from source: URL, to destination: URL, options: PatchOptions) async throws {
        // Implementation...
    }
}
```text

### Patch Files (`patches/`)

```diff

# Patch format: unified diff with context

# File: patches/stage1-macos/0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip.patch

From: FineWine Team <finewine@endfield-finewine.web.app>
Subject: [PATCH] ntdll: Add 0F 1F multi-byte NOP skip for Rosetta 2

Rosetta 2 incorrectly faults on multi-byte 0F 1F NOP instructions
emitted by VMProtect/TenProtect. Extend handle_cet_nop to decode
and skip these instructions.

Signed-off-by: FineWine Team <finewine@endfield-finewine.web.app>
---
 dlls/ntdll/unix/signal_x86_64.c | 42 ++++++++++++++++++++++++++++++++++++++
 1 file changed, 42 insertions(+)

diff --git a/dlls/ntdll/unix/signal_x86_6

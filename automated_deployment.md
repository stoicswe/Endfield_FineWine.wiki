# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Code Review Procedures](#code-review-procedures)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's (LGPL) Wine for anti-cheat compatibility
- **Scripts** to build, deploy, and manage the patched environment
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

- Two novel **Rosetta 2 CPU bug fixes** in `signal_x86_64.c`
- Port of **dw-proton** anti-cheat patches (17 `ntoskrnl.exe` backports)
- Surgical module swap architecture (only 3 Wine modules replaced)
- **DXMT + `-force-d3d11`** graphics pipeline delivering 120 FPS on M4 Pro

### Scope & Ethics

- **No anti-cheat bypass** — adjusts CrossOver env to allow ACE to run uninterrupted
- **No game logic modification** — pure compatibility work (like Valve's Proton)
- **User brings own licenses** — CrossOver, GPTK, and the game
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel **not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **RAM** | 16 GB minimum; 24 GB+ recommended for development |
| **Disk** | ~5 GB for build tree |

### Software Dependencies

```bash

# Required tools

xcode-select --install                    # Xcode Command Line Tools
/bin/bash -c "$(curl -fsSL https://brew.sh/install.sh)"  # Homebrew (Apple Silicon: /opt/homebrew)

# Build dependencies (installed via build script)

brew install bison mingw-w64 meson pkg-config git make flex

# CrossOver 26.3 (licensed) from https://www.codeweavers.com/crossover

# Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

### Repository Setup

```bash

# Clone your fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify structure

ls -la

# Should see: scripts/, patches/, docs/, patcher-app/, .github/

```bash

### Environment Variables

```bash

# Optional: Point to GPTK4 DMG for graphics upgrade

export GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external"

# Debug logging levels

export DEBUG=light      # Wine errors only (cheap)
export DEBUG=1          # Full CrossOver log (heavy)
```text

---

## Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine CI builds
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki updates
├── docs/                             # User & engineering documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/          # Research & implementation logs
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
│       └── references.md
├── mod-injection/                    # Modding research (XXMI/EFMI)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── stage1-macos/                 # Rosetta 2 fixes (our novel patches)
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   └── stage2-dwproton/              # Ported from dw-proton (Dawn Winery)
│       ├── 0001-kernel32-module-Add-int3-stub-for-KiUser-Dispatchers.patch
│       ├── 0002-ntdll-sync-NtDelayExecution-QPC-timing.patch
│       └── ntoskrnl/                 # 17 kernel function backports
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── README.md
│   ├── Package.swift
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ContentView.swift         # SwiftUI interface
│   │   ├── ModChain.swift            # EFMI mod chain support
│   │   └── Models.swift
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── scripts/                          # Build & deployment automation
│   ├── README.md
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Deploy patched modules to CrossOver
│   ├── create-bottle.sh              # Create game bottle with settings
│   ├── launch-endfield.sh            # Launch game with correct flags
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package artifacts
│   ├── apply-modules.sh              # Apply modules to CrossOver
│   ├── 01-capture-failure.sh         # Debug log capture
│   └── diagnose-vulkan.sh            # Vulkan diagnostics
└── LICENSE                           # MIT (scripts/docs) / LGPL-2.1 (patches)
```text

### Core Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                    CrossOver_Endfield_Patch.app                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              Contents/SharedSupport/CrossOver/            │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐  │  │
│  │  │ lib/wine/   │  │ lib64/wine/ │  │ lib64/apple_gpt/ │  │  │
│  │  │             │  │             │  │                  │  │  │
│  │  │ x86_64-     │  │ x86_64-     │  │ D3DMetal.framework│  │
│  │  │ unix/       │  │ windows/    │  │ libd3dshared.dylib│  │
│  │  │ ntdll.so*   │  │ kernel32.dll*│  │ (GPTK4 optional) │  │
│  │  │             │  │ ntoskrnl.exe*│  │                  │  │
│  │  └─────────────┘  └─────────────┘  └──────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Bottle: "Arknights Endfield"               │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  drive_c/                                                 │  │
│  │  ├── Program Files/GRYPHLINK/                             │  │
│  │  │   └── games/Arknights Endfield/Endfield.exe           │  │
│  │  └── users/crossover/AppData/LocalLow/Gryphline/Endfield/ │  │
│  └───────────────────────────────────────────────────────────┘  │
│  cxbottle.conf: CX_GRAPHICS_BACKEND=dxmt, DXMT_ENABLE_NVEXT=1  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Runtime Execution Flow                      │
│  Endfield.exe (Unity IL2CPP)                                    │
│       │                                                         │
│       ▼                                                         │
│  VMProtect/TenProtect (tpshell) ──► Rosetta Fix 1: 0F 1F NOP   │
│       │                                                         │
│       ▼                                                         │
│  ACE Anti-Cheat ──► Rosetta Fix 2: mov cr3 → PRIV_INSTRUCTION  │
│       │                                                         │
│       ├──► kernel32.dll: KiUser*Dispatcher int3 spoof          │
│       ├──► ntoskrnl.exe: 17 backported kernel functions        │
│       └──► ntdll.so: NtDelayExecution QPC timing               │
│       │                                                         │
│       ▼                                                         │
│  Unity Engine ──► -force-d3d11 ──► DXMT ──► Metal (GPU)        │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Patched Modules (Only 3 Swapped)

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Critical Technical Details

#### Rosetta 2 Bug Fixes (`patches/stage1-macos/`)

1. **Multi-byte NOP (`0F 1F`) fault** — VMProtect emits thousands; Rosetta raises illegal-instruction fault. Fix: decode instruction length and skip.
2. **Privileged instruction (`mov cr3`) mis-classification** — ACE reads CR3 as anti-VM probe. Rosetta delivers invalid-opcode instead of `#GP`. Fix: detect privileged instruction and deliver `EXCEPTION_PRIV_INSTRUCTION`.

#### dw-proton Port (`patches/stage2-dwproton/`)

- **17 `ntoskrnl.exe` backports**: Guarded mutex, process/thread metadata, token/security, bug check callbacks, memory tracking
- **`KiUser*Dispatcher` int3 spoof**: Defeats tpshell's dispatcher hooking
- **`NtDelayExecution` QPC timing**: High-resolution spin loops for ACE timing checks

#### Dynamic Linker Fix

`ntdll.so` must load `cxcompatdb.so` (graphics backend selector) which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our build injects:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so
```bash

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# Strict mode

set -euo pipefail
IFS=$'\n\t'

# Use functions for modularity

main() {
    local arg="${1:-}"
    case "$arg" in
        deps|fetch|apply|configure|build|all)
            "cmd_$arg"
            ;;
        *)
            usage
            exit 1
            ;;
    esac
}

# Descriptive variable names

readonly BUILD_ROOT="${PWD}/build"
readonly WINE_SRC="${BUILD_ROOT}/wine-src"
readonly WINE_BUILD64="${BUILD_ROOT}/wine-build64"

# Error handling with context

die() {
    echo "ERROR: $*" >&2
    exit 1
}

# Logging

log_info() { echo "[INFO] $*"; }
log_warn() { echo "[WARN] $*" >&2; }
log_error() { echo "[ERROR] $*" >&2; }
```python

### Swift Code (`patcher-app/`)

```swift
// Swift 5.9+, SwiftPM package
// Follows Swift API Design Guidelines

import Foundation
import CryptoKit

// MARK: - Error Types
enum PatchError: LocalizedError, Equatable {
    case sourceNotFound(String)
    case codesignFailed(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .sourceNotFound(let path): return "Source not found: \(path)"
        case .codesignFailed(let msg): return "Code signing failed: \(msg)"
        case .verificationFailed(let msg): return "Verification failed: \(msg)"
        }
    }
}

// MARK: - Models
struct PayloadModule: Codable, Hashable {
    let name: String
    let sourceSubpath: String
    let destSubpath: String
    let description: String
}

// MARK: - Engine
final class PatcherEngine {
    private let fileManager = FileManager.default
    
    func patch(source: URL, destination: URL) throws {
        // 1. Validate inputs
        // 2. Stage in temp directory
        // 3. Apply module swaps
        // 4. Handle GPTK4 if provided
        // 5. Re-seal bundle
        // 6. Verify signature
        // 7. Move to destination
    }
}
```text

### Patch Files (`patches/`)

- **Format**: Unified diff (`git apply` compatible)
- **Naming**: `NNNN-description.patch` (sequential, descriptive)
- **Headers**: Include `Subject`, `Author`, `Date`, `Description`
- **Licensing**: LGPL-2.1-or-later (Wine's license) — **cannot relicense to MIT**

```diff
Subject: [PATCH 1/2] ntdll: Add 0F 1F NOP skip and privileged instruction fix
Author: stoicswe
Date: 2026-07-14

Description: Fix two Rosetta 2 bugs affecting VMProtect/TenProtect protectors
 and ACE anti-cheat on Apple Silicon.

 1. Ros

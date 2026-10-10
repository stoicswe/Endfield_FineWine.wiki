# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging & Troubleshooting](#debugging--troubleshooting)
10. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables running *Arknights: Endfield* on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for anti-cheat compatibility
- **Scripts** to build, deploy, and manage the patched environment
- **Documentation** for the complete engineering solution
- **FineWine Patcher.app** (GUI) for non-developer installation

### Key Technical Achievements

- **Two novel Rosetta 2 bug fixes** in `signal_x86_64.c`:
  1. Multi-byte `0F 1F` NOP exception loop skip
  2. Privileged `mov cr3` opcode classification fix
- **dw-proton anti-cheat port**: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, QPC timing loops
- **Surgical module swap**: Only 3 Wine modules replaced (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- **Graphics optimization**: DXMT + `-force-d3d11` + GPTK4 → 120 FPS, ~50% RAM reduction

### Scope & Ethics

- **Compatibility work only** (like Valve's Proton) — no in-game advantage, no modified game logic, no DRM circumvention
- Running in unsupported configuration may violate game ToS — user assumes risk
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **RAM** | 16 GB minimum (24 GB+ recommended for development) |
| **Storage** | ~10 GB free (5 GB build tree + artifacts) |

### Software Dependencies

```bash

# macOS version

macOS 15 (Sequoia) or newer — tested on 27.0 / 26.5

# Required tools

xcode-select --install                    # Xcode Command Line Tools
/bin/bash -c "$(curl -fsSL https://brew.sh/install.sh)"  # Homebrew (Apple Silicon: /opt/homebrew)

# Homebrew packages

brew install bison mingw-w64 meson pkg-config git make flex

# CrossOver (licensed, version-specific)

# Download CrossOver 26.3 from https://www.codeweavers.com/crossover

# Rosetta 2 (required for x86_64 Wine under ARM64)

softwareupdate --install-rosetta --agree-to-license
```bash

### Environment Variables

```bash

# Build configuration

export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Compiler (uses system clang for 64-bit-only build)

export CC=clang
export CXX=clang++
export BISON="$(brew --prefix bison)/bin/bison"

# PATH ordering critical: Homebrew bison (3.x) must precede system bison (2.3)

export PATH="$(brew --prefix bison)/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
```bash

### Verify Environment

```bash

# Check bison version (must be ≥ 3.0, not /usr/bin/bison)

which bison && bison --version

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Should show: Mach-O 64-bit executable x86_64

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
│       ├── build.yml                 # Wine build CI
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki updates
├── docs/                             # User & engineering documentation
│   ├── installation.md               # Complete setup guide
│   ├── graphics-performance.md       # Backend selection, GPTK4
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── performance.md                # Hardware specs & benchmarks
│   ├── technical.md                  # Deep technical architecture
│   ├── 13-working-solution.md        # The complete solution
│   ├── 14-performance-on-16gb-macs.md # 16 GB Mac measurements
│   └── project-information/          # Research phase archive (00-14)
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Rosetta 2 signal fixes (2 patches)
│   └── stage2-dwproton/              # dw-proton ACE patches (22 patches)
├── scripts/                          # Build & deployment automation
│   ├── README.md                     # Script documentation
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Module swap + code-signing
│   ├── create-bottle.sh              # Bottle creation & config
│   ├── launch-endfield.sh            # Game launcher with debug options
│   ├── build-moltenvk.sh             # Patched MoltenVK build
│   ├── package.sh                    # Artifact packaging
│   ├── apply-modules.sh              # Module application helper
│   └── 01-capture-failure.sh         # Debug log capture
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── README.md                     # App documentation & licensing
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ContentView.swift         # SwiftUI interface
│   │   ├── ModChain.swift            # EFMI mod chain support
│   │   └── Models/                   # Data models
│   ├── Tests/                        # Unit tests (9 tests for ModChain)
│   └── Package.swift                 # SwiftPM manifest
├── LICENSE                           # MIT (scripts/docs), LGPL-2.1 (patches)
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Project overview & quick start
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Source     │    │   Build      │    │   Deploy     │      │
│  │   Wine 11.0  │───▶│  64-bit only │───▶│  CrossOver   │      │
│  │   (Crossover)│    │  (arch -x86_64)│   │  26.3 copy   │      │
│  └──────────────┘    └──────────────┘    └──────┬───────┘      │
│        │                    │                    │              │
│        ▼                    ▼                    ▼              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    PATCH LAYERS                           │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  Stage 1 (macOS): Rosetta 2 signal fixes                 │  │
│  │  • 0F 1F NOP skip in signal_x86_64.c                     │  │
│  │  • mov cr3 → EXCEPTION_PRIV_INSTRUCTION                  │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  Stage 2 (dw-proton): ACE anti-cheat patches             │  │
│  │  • 17 ntoskrnl.exe backports                             │  │
│  │  • KiUser*Dispatcher int3 spoof (kernel32.dll)           │  │
│  │  • NtDelayExecution QPC timing (ntdll.so)                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              SURGICAL MODULE SWAP (3 modules)             │  │
│  ├──────────────────────┬──────────────────────┬─────────────┤  │
│  │ ntdll.so             │ kernel32.dll         │ ntoskrnl.exe│  │
│  │ (signal fixes, QPC)  │ (int3 spoof)         │ (17 backports)│
│  └──────────────────────┴──────────────────────┴─────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              GRAPHICS PIPELINE (DXMT + GPTK4)             │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  Endfield.exe (-force-d3d11)                             │  │
│  │       │                                                   │  │
│  │       ▼                                                   │  │
│  │  DXMT (D3D11 → Metal)                                    │  │
│  │       │                                                   │  │
│  │       ▼                                                   │  │
│  │  Metal Framework / Apple Silicon GPU                     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```text

### Key Components

#### 1. Patched Wine Modules (3 files)

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### 2. Graphics Backends

| Backend | Use Case | Performance |
|---------|----------|-------------|
| **DXMT** (recommended) | DirectX 11 via `-force-d3d11` | ⭐ Best: 120 FPS, 8-12 GB RAM |
| **D3DMetal** | DirectX 11/12 → Metal | 🔶 Slower: ~60 FPS, ~16 GB RAM |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | 🔴 Slow: shader stutter, no DLSS |
| **Vulkan** (experimental) | Native Vulkan via MoltenVK 1.4.2+ | Smooth but GPU hang risk |

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# Strict mode

set -euo pipefail
IFS=$'\n\t'

# Constants at top

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Functions before main logic

log_info() { echo "[INFO] $*" >&2; }
log_error() { echo "[ERROR] $*" >&2; }
die() { log_error "$*"; exit 1; }

# Main function

main() {

# Implementation

}

# Entry point

main "$@"
```javascript

**Standards:**
- Use `shellcheck` clean code (`shellcheck scripts/*.sh`)
- Prefer `printf` over `echo` for portability
- Quote all variables: `"$VAR"` not `$VAR`
- Use `readonly` for constants
- Functions: lowercase_with_underscores
- Error messages to stderr, output to stdout

### Swift Code (`patcher-app/`)

```swift
// File header
//
//  ModuleName.swift
//  FineWinePatcher
//
//  Created by [Author] on [Date].
//  Copyright © 2024 Endfield_FineWine. All rights reserved.
//

import Foundation
import CryptoKit

// MARK: - Types

/// Brief description of the type.
public struct TypeName: Sendable {
    // Properties
    public let property: Type
    
    // Initializer
    public init(property: Type) {
        self.property = property
    }
}

// MARK: - Extensions

extension TypeName: CustomStringConvertible {
    public var description: String { "TypeName(\(property))" }
}
```json

**Standards:**
- Swift 5.9+ / SwiftPM
- `Sendable` conformance for concurrency
- Documentation comments for public API
- `CryptoKit` for hashing (no external deps)
- Error handling via typed `enum Error: Swift.Error`
- Tests in `Tests/` mirroring source structure

### Patch Files (`patches/`)

- **Unified diff format** (`diff -u`)
- Each patch: single logical change
- Header comments explaining purpose and origin
- Stage 1 patches: `stage1-macos/0001-*.patch`, `0002-*.patch`
- Stage 2 patches: `stage2-dwproton/0001-*.patch` through `0022-*.patch`
- Apply with `git apply --check` before committing

### Documentation (`docs/`)

- **Heading hierarchy**: `#` → `##` → `###` (no skipping levels)
- **Code blocks**: language specified (`bash`, `swift`, `ini`, `mermaid`)
- **Confidence tags**: `[confidence: high/medium/low]` on technical claims
- **Verifier cautions**: `⚠️ VERIFIER CAUTION` for corrected findings
- **Cross-references**: Relative links to other docs

---

## Build & Release Processes

### Building Patched Wine

#### One-Command Build

```bash
cd Endfield_FineWine
./scripts/build-wine.sh all

# Steps: deps → fetch → apply → configure → build (~20-60 min on M4)

```bash

#### Step-by-Step Build

```bash

# 1. Install build dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified clean apply)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only build under Rosetta

./scripts/build-wine.sh configure

# 5. Build with all cores

./scripts/build-wine.sh build
```bash

#### Build Configuration Details

```bash

# Configure flags (from scripts/build-wine.sh)

../wine-src/configure \
    --enable-win64

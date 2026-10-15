# Endfield_FineWine — Development Documentation

## Table of Contents

- [Project Overview](#project-overview)
- [Development Environment Setup](#development-environment-setup)
- [Project Structure & Architecture](#project-structure--architecture)
- [Coding Standards & Guidelines](#coding-standards--guidelines)
- [Build & Release Processes](#build--release-processes)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
- [Contribution Guidelines](#contribution-guidelines)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** provides patches to CrossOver's Wine to run **Arknights: Endfield** on Apple Silicon macOS. The project:

- Patches Wine's `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` to fix Rosetta 2 signal handling and implement ACE anti-cheat compatibility
- Builds a minimal 64-bit-only Wine and surgically swaps 3 modules into CrossOver
- Includes scripts for building, deploying, bottle creation, and launching
- Provides a GUI patcher app (`FineWine Patcher.app`) for non-developer users

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 `0F 1F` NOP fault skip in `signal_x86_64.c` |
| **ACE Anti-Cheat** | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof + QPC timing |
| **Graphics** | DXMT (`-force-d3d11`) for D3D11→Metal; GPTK4 optional for D3DMetal |
| **Deployment** | Surgical 3-module swap + ad-hoc re-sign + `LC_RPATH` fix for `cxcompatdb.so` |

### License

- **Scripts & Documentation**: MIT
- **Patches** (modifications to Wine): LGPL-2.1-or-later
- **dw-proton patches**: Retain upstream authors' rights

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Hardware** | Apple Silicon (M-series) | Intel Macs not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB | Build tree + artifacts |
| **Time** | ~20–60 min build | ~10 min on M4 Pro 10-core |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime dependencies (CrossOver provides most, but build needs these)

brew install freetype gnutls molten-vk sdl2

# Optional: for MoltenVK patching

brew install cmake ninja python3
```python

### Environment Variables

```bash
export PATH="/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

> **Critical**: `bison` **must** be ≥ 3.0 and **ahead of system bison (2.3) on PATH**. Verify with `which bison` — must NOT be `/usr/bin/bison`.

### Clone & Initial Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive
```text

---

## Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes automation
│   └── workflows/
│       ├── build.yml                 # Wine build CI
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki sync
├── docs/                             # User & engineering documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── mod-injection/                # Modding research (XXMI/EFMI)
│   └── project-information/          # Deep-dive research docs (00-15)
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Rosetta 2 signal fixes (2 patches)
│   ├── stage2-dwproton/              # dw-proton ACE patches (ported)
│   │   ├── em-backports/             # 17 ntoskrnl.exe functions
│   │   ├── misc/                     # int3 hack, NtDelayExecution QPC
│   │   └── ace-core/                 # ACE-CORE regression fixes (14 patches)
│   └── moltenvk/                     # Patched MoltenVK (optional)
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ContentView.swift         # SwiftUI interface
│   │   ├── ModChain.swift            # EFMI mod-chain support
│   │   └── PayloadModule.swift       # Module definitions
│   ├── Tests/
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift   # 9 tests for mod-chain logic
│   ├── build-app.sh                  # Build script
│   └── README.md                     # App docs & licensing
├── scripts/                          # Build/deploy/launch automation
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Deploy patched modules to CrossOver
│   ├── create-bottle.sh              # Create & configure game bottle
│   ├── launch-endfield.sh            # Launch game with DX11
│   ├── make-launcher-app.sh          # Create double-clickable .app alias
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package modules for distribution
│   ├── apply-modules.sh              # Apply modules to CrossOver copy
│   ├── 01-capture-failure.sh         # Debug log capture
│   └── README.md                     # Script documentation
├── tests/
│   └── test-msync-waitall.py         # MSync test
├── build/                            # Build output (gitignored)
│   ├── wine-src/                     # CrossOver Wine source (fetched)
│   └── wine-build64/                 # 64-bit build tree
├── LICENSE                           # MIT (scripts/docs)
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Project overview & quick start
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                     CrossOver_Endfield_Patch.app                │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ CrossOver Bundle (CodeWeavers signed, re-sealed ad-hoc)   │  │
│  │  Contents/SharedSupport/CrossOver/                        │  │
│  │  ├── bin/wine, wineserver, wineloader                     │  │
│  │  ├── lib/wine/          ← 32-bit PE + .so (stock)         │  │
│  │  ├── lib64/wine/        ← 64-bit PE + .so (stock)         │  │
│  │  │   ├── x86_64-unix/ntdll.so        ← PATCHED (stage 1)  │  │
│  │  │   ├── x86_64-windows/kernel32.dll ← PATCHED (stage 2)  │  │
│  │  │   └── x86_64-windows/ntoskrnl.exe ← PATCHED (stage 2)  │  │
│  │  └── lib64/apple_gptk/  ← GPTK4 D3DMetal (optional)       │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Bottle: "Arknights Endfield"                 │
│  ~/Library/Application Support/CrossOver/Bottles/...            │
│  ├── cxbottle.conf  (CX_GRAPHICS_BACKEND=dxmt, WINEMSYNC=1)    │
│  ├── drive_c/                                                   │
│  │   ├── Program Files/GRYPHLINK/...                            │
│  │   └── users/crossover/AppData/LocalLow/Gryphline/Endfield/   │
│  └── dosdevices/z: → /                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Arknights Endfield.app                     │
│  Double-clickable launcher → wine --cx-app Launcher.exe         │
│  (Bypasses CrossOver GUI's QtWebEngine crash)                   │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Patch Categories

| Stage | Location | Purpose |
|-------|----------|---------|
| **Stage 1** | `patches/stage1-macos/` | Rosetta 2 fixes: `0F 1F` NOP skip + `mov cr3` → `PRIV_INSTRUCTION` |
| **Stage 2** | `patches/stage2-dwproton/em-backports/` | 17 `ntoskrnl.exe` kernel function implementations |
| **Stage 2** | `patches/stage2-dwproton/misc/` | `KiUser*Dispatcher` int3 spoof + `NtDelayExecution` QPC timing |
| **ACE-CORE** | `patches/stage2-dwproton/ace-core/` | 14 patches for late-2026 ACE-CORE driver (DriverInit return address + lsass.exe) |

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# SPDX-License-Identifier: MIT

# Copyright (c) 2024-2026 Endfield_FineWine contributors

set -euo pipefail
IFS=$'\n\t'

# Use functions for reusable logic

# Prefer explicit over implicit

# Quote all variables

# Use local variables in functions

# Exit codes: 0=success, 1=general error, 2=usage, 3=dependency missing

```python

**Standards:**
- **Shebang**: `#!/usr/bin/env bash` (not `/bin/bash`)
- **Strict mode**: `set -euo pipefail` at top
- **Naming**: `kebab-case` for scripts, `snake_case` for functions/variables
- **Logging**: Use `log_info()`, `log_warn()`, `log_error()` helpers
- **Error handling**: Check return codes; use `trap` for cleanup
- **Portability**: Target bash 3.2+ (macOS default); avoid bash 4+ features

### Swift Code (`patcher-app/`)

```swift
// SPDX-License-Identifier: MIT
// Copyright (c) 2024-2026 Endfield_FineWine contributors

import Foundation
import CryptoKit

// MARK: - Type Definitions
enum PatchError: LocalizedError { ... }

struct ChainPlan { ... }

// MARK: - Implementation
final class PatcherEngine {
    func applyModChain(plan: ChainPlan) throws { ... }
}
```python

**Standards:**
- **Swift 5.9+**, targeting macOS 14+
- **SwiftPM** for package management
- **Async/await** for I/O operations
- **Structured concurrency** with `TaskGroup` where applicable
- **Error handling**: Typed throws (`PatchError`), `Result` for fallible sync ops
- **Testing**: `swift test` — 9 tests for `ModChain` logic
- **Formatting**: `swift format` (default style)

### Patch Files (`patches/`)

- **Format**: Unified diff (`git diff` output)
- **Naming**: `NNNN-description.patch` (4-digit sequence)
- **Headers**: Each patch must have a clear commit message
- **Licensing**: LGPL-2.1-or-later header in `patches/README.md`
- **Upstream tracking**: Reference dw-proton commit SHAs in patch headers

```diff

# Example patch header

From: Author Name <author@example.com>
Date: 2026-09-15
Subject: [PATCH 1/3] ntdll: skip 0F 1F multi-byte NOPs on Rosetta 2

---
 dlls/ntdll/unix/signal_x86_64.c | 42 ++++++++++++++++++++++++++++++++++++++
 1 file changed, 42 insertions(+)
```bash

---

## Build & Release Processes

### Local Build (Development)

```bash

# Full build pipeline (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (for debugging)

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (git apply)
./scripts/build-wine.sh configure  # Configure 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

### Build Script Details (`scripts/build-wine.sh`)

```bash

# Key build configuration

WINE_VERSION="26.3"
WINE_SOURCE_URL="https://media.codeweavers.com/pub/crossover/source/crossover-sources-${WINE_VERSION}.tar.gz"
BUILD_DIR="build/wine-build64"
SOURCE_DIR="build/wine-src"

# Configure flags (64-bit only, no win32on64 needed)

CONFIGURE_FLAGS=(
    --enable-win64
    --disable-tests
    --without-alsa --without-capi --without-dbus
    --without-inotify --without-oss --without-pulse
    --without-udev --without-usb --without-v4l2
    --without-gsm --without-quicktime --without-x
    --with-vulkan
)
```bash

### Deploy to CrossOver

```bash

# Scripted (recommended) — creates CrossOver_Endfield_Patch.app + launcher alias

./scripts/swap-into-crossover.sh

# With GPTK4 (mount GPTK DMG first)

GPTK_DIR="/Volumes/<GPTK>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Manual deployment (see installation.md for full steps)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# ... swap 3 modules, fix rpath, re-sign ...

```bash

### Create Game Bottle

```bash

# Creates "Arknights Endfield" bottle (Win11, dxmt, MSync, DLSS)

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync if launcher crashes

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

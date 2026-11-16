# Endfield_FineWine — Development Documentation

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

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for ACE anti-cheat compatibility
- **Build scripts** to compile patched Wine from source
- **Deployment scripts** to swap modules into CrossOver.app
- **GUI Patcher** (FineWine Patcher.app) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| VMProtect/TenProtect protector | Rosetta 2 `0F 1F` NOP fault fix in `signal_x86_64.c` |
| ACE anti-cheat kernel driver | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof |
| ACE-CORE driver (2026) | `DriverInit` return-address kernel bits + `lsass.exe` stub |
| Graphics translation | DXMT (D3D11→Metal) with `-force-d3d11` |
| Module deployment | Surgical swap of 3 modules + `LC_RPATH` fix for D3DMetal |

### License

- **Tooling, scripts, documentation, patcher UI**: GNU GPL-3.0-or-later
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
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
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Disk space** | ~5 GB | For build tree |
| **Time** | ~20–60 min | Build on M4 Pro; 1.5–2.5h on CI |

### Homebrew Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional (for DXMT/MoltenVK builds)

brew install glslang vulkan-headers vulkan-loader
```bash

### Environment Variables

```bash
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### Verify Setup

```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Should output: 26.3.0

# Verify Wine architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Should output: Mach-O 64-bit executable x86_64

# Check Rosetta 2

sysctl -n sysctl.proc_translated

# Should output: 1 (when running under Rosetta)

```text

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/           # CI/CD automation scripts
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/         # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                  # Comprehensive documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   ├── mod-injection/     # Modding research
│   └── project-information/  # Engineering write-ups (00-25)
├── patches/               # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── x64/
│   │   ├── stage1-macos/  # Rosetta 2 fixes (novel)
│   │   ├── stage2-dwproton/  # dw-proton ACE patches
│   │   │   ├── em-backports/
│   │   │   ├── misc-dw/
│   │   │   └── ace-core/  # ACE-CORE regression fix
│   │   └── moltenvk/      # MoltenVK patches
│   └── ARM/               # CrossOver ARM patches
├── patcher-app/           # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ContentView.swift
│   │   │   ├── ModChain.swift
│   │   │   └── ...
│   │   └── FineWinePatcherTests/
│   ├── Resources/
│   ├── Package.swift
│   └── README.md
├── scripts/               # Build & deployment scripts
│   ├── lib/               # Shared libraries
│   │   ├── menu-helper.sh
│   │   └── fex-pkg_resources.py
│   ├── build-wine.sh      # Main build orchestrator
│   ├── swap-into-crossover.sh  # Deploy to CrossOver
│   ├── create-bottle.sh   # Create game bottle
│   ├── launch-endfield.sh # Direct launch (unsupported)
│   ├── build-moltenvk.sh  # Build patched MoltenVK
│   ├── build-fex.sh       # Build FEX for x64 translation
│   ├── build-dxmt.sh      # Build DXMT
│   ├── notproton-register.sh  # Steam/NotProton integration
│   ├── 01-capture-failure.sh  # Debug capture
│   ├── diagnose-vulkan.sh
│   └── README.md
├── tests/                 # Test scripts
│   ├── test-msync-waitall.py
│   └── runtime/           # FineWine runtime tests
├── build/                 # Build output (gitignored)
│   ├── wine-src/          # Wine source tree
│   ├── wine-build64/      # 64-bit build
│   └── *.log              # Build logs
├── LICENSE                # GPL-3.0-or-later
├── CONTRIBUTING.md
├── README.md
└── .gitignore
```python

### Architecture Overview

```mermaid
flowchart TD
    subgraph Build["Build Pipeline"]
        Fetch["Fetch CrossOver 26.3 Wine Source"]
        Apply["Apply 24 Patches"]
        Configure["Configure (64-bit only, arch -x86_64)"]
        BuildWine["Build Wine (make -j)"]
    end

    subgraph Deploy["Deployment"]
        CopyApp["Copy CrossOver.app"]
        SwapModules["Swap 3 Patched Modules"]
        FixRpath["Fix ntdll.so LC_RPATH"]
        Resign["Re-seal Bundle (ad-hoc)"]
    end

    subgraph Runtime["Runtime (Patched CrossOver)"]
        Ntdll["ntdll.so\n- Rosetta NOP skip\n- Privileged instr fix\n- QPC timing"]
        Kernel32["kernel32.dll\n- KiUser*Dispatcher int3 spoof"]
        Ntoskrnl["ntoskrnl.exe\n- 17 kernel backports\n- ACE-CORE fixes"]
        D3DMetal["D3DMetal / DXMT\n- Graphics translation"]
    end

    Fetch --> Apply --> Configure --> BuildWine
    BuildWine --> CopyApp --> SwapModules --> FixRpath --> Resign
    SwapModules --> Ntdll & Kernel32 & Ntoskrnl
    Resign --> Runtime
```javascript

### Patched Modules

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions + ACE-CORE |

---

## Coding Standards & Guidelines

### General Principles

1. **Minimal, surgical changes** — Only patch what's necessary for Endfield compatibility
2. **Upstream-first** — Prefer upstreaming fixes to Wine/CodeWeavers when possible
3. **Auditability** — All patches must be reviewable; no binary blobs in source
4. **Licensing compliance** — Wine patches stay LGPL-2.1; tooling is GPL-3.0
5. **No game modification** — This is compatibility work, not game hacking

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# Required: set -euo pipefail at top

set -euo pipefail

# Use functions for reusable logic

log_info() { echo "[INFO] $*"; }
log_error() { echo "[ERROR] $*" >&2; }
die() { log_error "$*"; exit 1; }

# Prefer explicit paths over relative

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

# Document all environment variables

# MOD_CHAIN=1          # Enable mod chain step

# MOD_BOTTLE="name"    # Target bottle

# MOD_CHAIN_MODE="path|copy"

```python

**Standards:**
- `shellcheck` clean (run `shellcheck scripts/*.sh`)
- POSIX-compatible where possible; bashisms documented
- All user-facing messages in English
- Progress output to stderr; data output to stdout
- `NO_UI=1` forces plain log output (for CI)

### Python Scripts (`.github/scripts/`, `scripts/lib/`)

```python

# !/usr/bin/env python3

"""Module docstring describing purpose."""

from __future__ import annotations
import argparse
import sys
from pathlib import Path
from typing import Optional

def main() -> int:
    parser = argparse.ArgumentParser(description="...")
    parser.add_argument("--option", help="...")
    args = parser.parse_args()
    
# Implementation

    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

**Standards:**
- Type hints required (`mypy --strict` clean)
- `ruff` for linting (`ruff check .`)
- Minimum Python 3.11
- No external dependencies beyond stdlib where possible

### Swift (patcher-app)

```swift
// FineWinePatcher/ModChain.swift
// Copyright © 2024 Endfield_FineWine. GPL-3.0-or-later.

import Foundation
import CryptoKit

/// Represents a graphics backend that can be chained.
enum ChainBackend: String, CaseIterable {
    case d3dmetal, dxmt, dxvk, none
    
    var crossoverSubpath: String {
        switch self {
        case .d3dmetal: "lib64/apple_gptk/wine/x86_64-windows/d3d11.dll"
        case .dxmt:     "lib/dxmt/x86_64-windows/d3d11.dll"
        case .dxvk:     "lib/dxvk/x86_64-windows/d3d11.dll"
        case .none:     ""
        }
    }
}
```json

**Standards:**
- Swift 5.9+ / SwiftPM
- `swiftlint` configuration in repo
- Comprehensive unit tests (`swift test`)
- Documentation comments for public API
- No force-unwrapping without justification

### Patch Files (`patches/`)

```diff

# patches/x64/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip.patch

From: Author <email@example.com>
Date: 2026-07-14
Subject: [PATCH] ntdll: Add 0F 1F multi-byte NOP skip for Rosetta 2

Rosetta 2 incorrectly faults on 0F 1F NOPs emitted by VMProtect.
Decode the instruction length and advance RIP past it.

Signed-off-by: Author <email@example.com>
---
 dlls/ntdll/unix/signal_x86_64.c | 45 ++++++++++++++++++++++++++++++++
 1 file changed, 45 insertions(+)

diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index abcdef1..1234567 100644
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,51 @@ static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context)
- case 0x1F:  /* 0F 1F: multi-byte NOP */
- {
- /* Decode modrm, SIB, displacement to find instruction length */
- BYTE modrm = *rip;
- ...
- context->Rip += instr_len;
- return TRUE;
- }
```html

**Standards:**
- One logical change per patch
- `git apply --check` must pass
- Signed-off-by required
- Upstream Wine commit style
- Conflicts resolved against CrossOver 26.3 Wine 11.0 base

---

## Build & Release Processes

### Local Build

```bash

# 1. Clone repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Build patched Wine (all steps)

./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create bottle & install game

./scripts/create-bottle.sh

# Then install Gryphline launcher via CrossOver GUI

# 5. Run game

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: "Launch with DirectX 11"

```bash

### Build Script Steps

```bash

# Individual steps for debugging

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # Compile (make -j)

# Optional: Build patched MoltenVK

./scripts/build-moltenvk.sh all

# Optional: Build FEX for x64 translation

./scripts/build-fex.sh all

# Optional: Build DXMT

./scripts/build-dxmt.sh all
```text

### Build Output

```text
build/
├── wine-src/              # Patched Wine source

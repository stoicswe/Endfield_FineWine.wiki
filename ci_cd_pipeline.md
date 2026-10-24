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

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for anti-cheat compatibility
- **Scripts** for building, deploying, and managing the patched environment
- **Documentation** covering the engineering process and technical architecture
- **GUI Patcher** (`FineWine Patcher.app`) for end-user deployment

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 NOP-skip fix (`0F 1F` multi-byte NOPs) |
| **ACE Anti-Cheat** | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof |
| **Graphics** | DXMT (`-force-d3d11`) + optional GPTK4/D3DMetal 4 |
| **Deployment** | Surgical 3-module swap into CrossOver 26.3 |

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
| **Time** | ~20–60 min | Build on M4 Pro; 1.5–2.5h on CI |

### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but these help)

brew install freetype gnutls molten-vk sdl2

# Optional: for DXVK/Vulkan work

brew install glslang
```bash

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"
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

# Should show: Mach-O 64-bit executable x86_64

# Check Rosetta 2

sysctl -n machdep.cpu.brand_string

# Should show Apple Silicon brand string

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
├── docs/                           # User & engineering documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── mod-injection/              # Modding research (XXMI/EFMI)
│   └── project-information/        # Engineering write-ups (00-15)
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── stage1-macos/               # Rosetta 2 fixes (novel)
│   │   └── 0001-signal-x86_64-Add-0F-1F-NOP-skip.patch
│   │   └── 0002-signal-x86_64-Privileged-instr-to-PRIV_INSTRUCTION.patch
│   ├── stage2-dwproton/            # Ported from dw-proton
│   │   ├── em-backports/           # 17 ntoskrnl.exe functions
│   │   ├── misc-dw/                # int3 hack, QPC timing, etc.
│   │   └── ace-core/               # ACE-CORE regression fixes
│   └── moltenvk/                   # MoltenVK patches
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   ├── ModChain.swift
│   │   └── PayloadModule.swift
│   ├── Tests/
│   ├── Package.swift
│   ├── build-app.sh
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy to CrossOver
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Launch game with args
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules for patcher
│   ├── apply-modules.sh            # Apply modules to app
│   ├── 01-capture-failure.sh       # Debug log capture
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
│                    Endfield_FineWine Architecture               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐     │
│  │   Source     │    │   Build      │    │   Deploy     │     │
│  │   CrossOver  │───▶│   Patched    │───▶│   CrossOver  │     │
│  │   Wine 11.0  │    │   Wine       │    │   Copy       │     │
│  └──────────────┘    └──────────────┘    └──────────────┘     │
│         │                   │                   │               │
│         ▼                   ▼                   ▼               │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐     │
│  │ 24 Patches   │    │  64-bit only │    │ 3 Modules    │     │
│  │ (stage1 +    │    │  Minimal     │    │ Swapped:     │     │
│  │  stage2)     │    │  Build       │    │ • ntdll.so   │     │
│  └──────────────┘    └──────────────┘    │ • kernel32.dll│     │
│                                           │ • ntoskrnl.exe│     │
│                                           └──────────────┘     │
│                                                   │             │
│                                                   ▼             │
│                                           ┌──────────────┐     │
│                                           │   Bottle     │     │
│                                           │ "Arknights   │     │
│                                           │  Endfield"   │     │
│                                           │ Win11 64-bit │     │
│                                           │ D3DMetal/DXMT│     │
│                                           └──────────────┘     │
│                                                   │             │
│                                                   ▼             │
│                                           ┌──────────────┐     │
│                                           │   Game       │     │
│                                           │  Endfield.exe│     │
│                                           │  -force-d3d11│     │
│                                           └──────────────┘     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Core Modules Swapped

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Pipeline

```python
Endfield.exe (Unity IL2CPP, DirectX 11 via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11→Metal translation layer)
       │ (Thin, direct DX11 → Metal API mapping)
       ▼
Metal Framework / Apple Silicon GPU
```bash

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# 1. Use strict mode

set -euo pipefail

# 2. Use descriptive variable names

CROSSOVER_APP="/Applications/CrossOver.app"
PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"
BUILD_DIR="$PWD/build/wine-build64"

# 3. Functions for reusable logic

log_info() { echo "[INFO] $*"; }
log_error() { echo "[ERROR] $*" >&2; }
die() { log_error "$*"; exit 1; }

# 4. Validate inputs early

[[ -d "$CROSSOVER_APP" ]] || die "CrossOver not found at $CROSSOVER_APP"

# 5. Use arrays for commands

codesign_cmd=(codesign --force --sign - --preserve-metadata=entitlements)
"${codesign_cmd[@]}" "$PATCHED_APP"

# 6. Cleanup on exit

cleanup() { rm -rf "$TMPDIR"; }
trap cleanup EXIT
```python

### Python Scripts (`.github/scripts/`)

```python

# !/usr/bin/env python3

"""Module docstring describing purpose."""

from __future__ import annotations
import argparse
import json
import sys
from pathlib import Path
from typing import Optional

def main() -> int:
    parser = argparse.ArgumentParser(description="Script description")
    parser.add_argument("--input", type=Path, required=True)
    parser.add_argument("--verbose", action="store_true")
    args = parser.parse_args()

    if not args.input.exists():
        print(f"Error: {args.input} not found", file=sys.stderr)
        return 1

# Implementation

    return 0

if __name__ == "__main__":
    sys.exit(main())
```python

### Swift Code (`patcher-app/`)

```swift
// FineWinePatcher/PatcherEngine.swift
import Foundation

/// Errors that can occur during patching.
enum PatchError: LocalizedError {
    case crossOverNotFound
    case codesignFailed(String)
    case verificationFailed(String)

    var errorDescription: String? {
        switch self {
        case .crossOverNotFound:
            return "CrossOver.app not found in /Applications"
        case .codesignFailed(let msg):
            return "Code signing failed: \(msg)"
        case .verificationFailed(let msg):
            return "Bundle verification failed: \(msg)"
        }
    }
}

/// Main patching engine.
final class PatcherEngine {
    let sourceApp: URL
    let destinationApp: URL

    init(sourceApp: URL, destinationApp: URL) {
        self.sourceApp = sourceApp
        self.destinationApp = destinationApp
    }

    func patch() throws {
        // Implementation with proper error handling
    }
}
```text

### Patch Files (`patches/`)

```diff

# Patch format: unified diff with context

# File: patches/stage1-macos/0001-signal-x86_64-Add-0F-1F-NOP-skip.patch

From: FineWine Project <finewine@example.com>
Subject: [PATCH 1/2] ntdll: Skip 0F 1F multi-byte NOPs on Rosetta 2

Rosetta 2 erroneously raises EXC_BAD_INSTRUCTION on certain
multi-byte NOP forms (0F 1F /0). VMProtect emits these pervasively.
Decode the instruction length and advance RIP past it.

Signed-off-by: FineWine Contributor <contributor@example.com>
---
 dlls/ntdll/unix/signal_x86_64.c | 42 ++++++++++++++++++++++++++++++++++++++
 1 file changed, 42 insertions(+)

diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index abcdef1..1234567 100644
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,48 @@ static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context)
     }

- /* Handle 0F 1F multi-byte NOPs (VMProtect/TenProtect) */
- if (opcode[0] == 0x0F && opcode[1] == 0x1F) {
- unsigned int len = 2;
- unsigned char modrm = opcode[2];
- if ((modrm & 0xC7) == 0x00) { /* Mod=00, Reg=000 */
- if ((modrm & 0x07) == 0x04) { /* SIB present */
- len++;
- unsigned char sib = opcode[3];
- if ((sib & 0x07) == 0x05) len += 4; /* disp32 */
- } else if ((modrm & 0x07) == 0x05) { /* disp32 */
- len += 4;
- }
- }
- context->Rip += len;
- return TRUE;
- }
+
     return FALSE;
 }
```css

### Documentation Standards

- **Headings**: Use ATX style (`#`, `##`, `###`)
- **Code blocks**: Always specify language
- **Confidence tags**: `[confidence: high/medium/low]` for claims
- **Verifier cautions**: `⚠️ VERIFIER CAUTION` for corrected findings
- **Cross-references**: Use relative links to other docs

---

## Build & Release Processes

### Building the Patched Wine

#### One-Command Build

```bash

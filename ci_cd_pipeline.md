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

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for anti-cheat compatibility
- **Scripts** to build, deploy, and manage the patched environment
- **Documentation** covering the engineering work behind the solution
- **FineWine Patcher.app** — a GUI tool for non-developers

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 NOP fault fix (`0F 1F` multi-byte NOP skip) |
| **ACE Anti-Cheat** | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof + QPC timing |
| **Graphics** | DXMT (`-force-d3d11`) for D3D11→Metal translation |
| **Deployment** | Surgical 3-module swap into CrossOver 26.3 |

### License Summary

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, `README.md`) | MIT |
| Wine Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| `stage2-dwproton/` patches | Upstream dw-proton authors' rights retained |
| Built artifacts (Patcher.app) | Bundles LGPL Wine modules + Apache-2.0 MoltenVK |

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Hardware** | Apple Silicon (M-series) | Intel Macs **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB | For build tree |
| **GPTK4** | Optional | For D3DMetal 4 upgrade |

### Required Homebrew Packages

```bash

# Build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime dependencies (CrossOver provides most, but these help)

brew install freetype gnutls molten-vk sdl2

# Verify bison is first on PATH (system bison 2.3 is too old)

which bison  # Must be /opt/homebrew/bin/bison, NOT /usr/bin/bison
```bash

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
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine build CI
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki auto-update
├── docs/                             # User & engineering documentation
│   ├── installation.md               # Complete setup guide
│   ├── graphics-performance.md       # Backend selection & GPTK4
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── performance.md                # Hardware specs & FPS targets
│   ├── technical.md                  # Deep architectural dive
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/          # Research phase archive (00-14)
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Rosetta 2 signal fixes
│   │   └── 0001-rosetta-nop-skip-and-priv-instr-fix.patch
│   └── stage2-dwproton/              # Ported from dw-proton
│       ├── 0001-ntoskrnl-em-backports.patch
│       ├── 0002-int3-dispatcher-spoof.patch
│       ├── 0003-ntdelayexecution-qpc.patch
│       └── ... (17 total patches)
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ContentView.swift         # SwiftUI interface
│   │   ├── ModChain.swift            # EFMI mod chain support
│   │   └── Models.swift              # Data models
│   ├── Tests/
│   │   └── ModChainTests.swift       # Unit tests
│   ├── Package.swift                 # SwiftPM manifest
│   └── README.md                     # App-specific docs
├── scripts/                          # Build & deployment automation
│   ├── README.md                     # Script inventory
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Deploy to CrossOver copy
│   ├── create-bottle.sh              # Bottle creation & config
│   ├── launch-endfield.sh            # Game launcher with debug
│   ├── build-moltenvk.sh             # Patched MoltenVK build
│   ├── package.sh                    # Artifact packaging
│   ├── apply-modules.sh              # Module application helper
│   └── 01-capture-failure.sh         # Debug log capture
├── LICENSE                           # MIT for scripts/docs
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Project overview & quick start
```text

### Architecture Overview

```bash
┌─────────────────────────────────────────────────────────────────┐
│                    CrossOver_Endfield_Patch.app                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              CrossOver Wine (Patched, Wine 11.0)          │  │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐  │  │
│  │  │  ntdll.so   │ │ kernel32.dll│ │    ntoskrnl.exe     │  │  │
│  │  │  (Rosetta   │ │ (int3 spoof │ │  (17 kernel        │  │  │
│  │  │   fixes)    │ │  for tpshell)│ │   backports)       │  │  │
│  │  └─────────────┘ └─────────────┘ └─────────────────────┘  │  │
│  │         │              │                    │              │  │
│  │         └──────────────┼────────────────────┘              │  │
│  │                        ▼                                   │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │           cxcompatdb.so (backend selector)          │  │  │
│  │  │  Requires @loader_path/../../../lib64 rpath in ntdll│  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                  Graphics Backends                         │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │  │
│  │  │ DXMT     │  │ D3DMetal │  │ DXVK     │  │ WineD3D  │   │  │
│  │  │ (D3D11→  │  │ (GPTK4,  │  │ (D3D11→  │  │ (fallback)│   │  │
│  │  │  Metal)  │  │  DX12→M4)│  │  Vulkan) │  │          │   │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Arknights Endfield Bottle                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  GRYPHLINK Launcher → Endfield.exe (-force-d3d11)         │  │
│  │  ACE: ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys     │  │
│  │  Protector: EndfieldBase.dll (VMProtect/TenProtect)       │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Patched Modules Detail

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# vim: set ft=sh ts=2 sw=2 et :

# 1. Use strict mode

set -euo pipefail
IFS=$'\n\t'

# 2. Descriptive function names

build_wine_stage() {
    local stage="$1"
    case "$stage" in
        deps|fetch|apply|configure|build|all)

# Implementation

            ;;
        *)
            die "Unknown stage: $stage"
            ;;
    esac
}

# 3. Error handling with context

die() {
    echo "ERROR: $*" >&2
    exit 1
}

# 4. Logging functions

log_info()  { echo "[INFO]  $*"; }
log_warn()  { echo "[WARN]  $*" >&2; }
log_error() { echo "[ERROR] $*" >&2; }

# 5. Use local variables in functions

# 6. Quote all variable expansions

# 7. Prefer [[ ]] over [ ]

# 8. Document complex logic with comments

```json

### Swift Code (`patcher-app/`)

```swift
// 1. Use Swift 5.9+ features
// 2. Follow Swift API Design Guidelines
// 3. Use structured concurrency (async/await)
// 4. Prefer value types (struct) over classes
// 5. Use Result<T, Error> for fallible operations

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

// 6. Document public APIs with DocC comments
/// Applies the mod chain configuration to the EFMI d3dx.ini
/// - Parameter plan: The resolved chain plan containing all paths and settings
/// - Throws: PatchError if the operation fails
func applyModChain(plan: ChainPlan) async throws {
    // Implementation
}

// 7. Use CryptoKit for hashing (not external deps)
import CryptoKit
let hash = SHA256.hash(data: data).compactMap { String(format: "%02x", $0) }.joined()
```python

### Patch Files (`patches/`)

- **Format**: Unified diff (`diff -u`)
- **Context lines**: Minimum 3 lines
- **One logical change per patch file**
- **Descriptive commit messages** in patch headers
- **Preserve LGPL-2.1-or-later licensing** — cannot relicense to MIT

```diff

# Example patch header

From: Author Name <author@example.com>
Date: 2026-09-15
Subject: [PATCH] ntdll: Fix Rosetta 2 multi-byte NOP fault

---
 dlls/ntdll/unix/signal_x86_64.c | 45 ++++++++++++++++++++++++++++++++++
 1 file changed, 45 insertions(+)

diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index abc123..def456 100644
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,51 @@ static LONG handle_cet_nop(PCONTEXT context, const BYTE *code)
- case 0x1F:  /* Multi-byte NOP (0F 1F /0) */
- {
- /* Decode modrm, SIB, and displacement to find instruction length */
- const BYTE modrm = code[2];
- size_t len = 3;
- if ((modrm & 0xC7) == 0x04) { /* SIB byte present */
- const BYTE sib = code[3];
- len = 4;
- if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) {
- len = 8; /* disp32 */
- }
- } else if ((modrm & 0xC7) == 0x05 && (modrm & 0xC0) == 0x00) {
- len = 7; /* disp32, no SIB */
- }
- context->Rip += len;
- return EXCEPTION_CONTINUE_EXECUTION;
- }
```html

---

## Build & Release Processes

### Building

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

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Two novel Rosetta 2 signal-handling fixes** in `signal_x86_64.c`
- **Port of dw-proton anti-cheat patches** (17 ntoskrnl.exe backports, KiUser*Dispatcher int3 spoof, QPC timing)
- **Surgical module swap architecture** (only 3 Wine modules replaced)
- **Graphics translation pipeline** via DXMT/D3DMetal
- **Automated patcher application** (FineWine Patcher.app)

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| VMProtect/TenProtect NOP faults | Decode & skip `0F 1F` multi-byte NOPs in Rosetta signal handler |
| ACE `mov cr3` privileged probe | Deliver `EXCEPTION_PRIV_INSTRUCTION` via `is_privileged_instr()` |
| ACE kernel API surface | 17 `ntoskrnl.exe` backports + `KiUser*Dispatcher` int3 spoof |
| Timing sensitivity | `NtDelayExecution` via QPC spin loops |
| D3DMetal loading | `LC_RPATH` injection (`@loader_path/../../../lib64`) into `ntdll.so` |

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
| **Build Time** | ~10 min (M4 10-core) | 1.5–2.5h cold on 3-vCPU CI |

### Initial Setup

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode CLT

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# 5. Verify bison version (must be ≥3.0 and first on PATH)

which bison  # Should be /opt/homebrew/bin/bison, NOT /usr/bin/bison
bison --version

# 6. Clone repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Environment Variables

```bash

# Optional: Force non-interactive UI (for CI/SSH)

export NO_UI=1

# Optional: Custom build directory

export BUILD_DIR="$PWD/build"

# Optional: CrossOver version pinning

export CROSSOVER_VERSION="26.3"
```bash

---

## Project Structure & Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # Documentation (this file + user guides)
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   ├── mod-injection/
│   └── project-information/
├── patches/                        # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── x64/
│   │   ├── stage1-macos/           # Rosetta 2 fixes (our novel patches)
│   │   ├── stage2-dwproton/        # dw-proton ACE patches
│   │   │   ├── em-backports/       # 17 ntoskrnl.exe functions
│   │   │   ├── misc/               # int3 spoof, QPC timing, etc.
│   │   │   └── ace-core/           # ACE-CORE regression fixes
│   │   └── moltenvk/               # MoltenVK patches
│   └── ARM/                        # CrossOver ARM patches
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   ├── ChainBackend.swift      # Backend detection
│   │   └── ...
│   ├── Tests/
│   ├── Resources/
│   ├── build-app.sh
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── lib/
│   │   ├── fex-pkg_resources.py
│   │   └── menu-helper.sh
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Deploy patched modules to CrossOver
│   ├── create-bottle.sh            # Create & configure game bottle
│   ├── launch-endfield.sh          # Direct game launch (reference)
│   ├── notproton-register.sh       # NotProton/Steam integration
│   ├── 01-capture-failure.sh       # Failure capture for debugging
│   ├── build-moltenvk.sh
│   ├── build-fex.sh
│   ├── build-dxmt.sh
│   ├── build-finewine-runtime.sh
│   ├── bench-finewine-runtime.sh
│   └── test-finewine-runtime.sh
├── tests/                          # Test scripts
│   ├── test-msync-waitall.py
│   └── runtime/
├── LICENSE                         # GPL-3.0-or-later (tooling)
├── CONTRIBUTING.md
├── README.md
└── build/                          # Build artifacts (gitignored)
    ├── wine-src/                   # CrossOver Wine source
    ├── wine-build64/               # 64-bit build output
    ├── *.log                       # Per-step build logs
    └── CrossOver_patched.app/      # Staged patched app
```python

### Architecture Overview

```mermaid
flowchart TD
    subgraph Build["Build Pipeline"]
        Fetch["Fetch CrossOver 26.3 Wine Source"]
        Patch["Apply 24 Patches\n(stage1-macos + stage2-dwproton)"]
        Configure["Configure 64-bit-only\n(arch -x86_64)"]
        BuildWine["Build Wine\n(make -j)"]
    end

    subgraph Deploy["Deployment"]
        Swap["swap-into-crossover.sh\n• Copy CrossOver.app\n• Swap 3 modules\n• Inject LC_RPATH\n• Re-seal bundle"]
        Bottle["create-bottle.sh\n• Win11 64-bit bottle\n• D3DMetal + DLSS + MSync"]
        Launch["FineWine Patcher.app\n• Automated Setup GUI"]
    end

    subgraph Runtime["Runtime Architecture"]
        PatchedApp["/Applications/CrossOver_Endfield_Patch.app"]
        NTDLL["ntdll.so\n• Rosetta NOP skip\n• mov cr3 → PRIV_INSTR\n• QPC NtDelayExecution"]
        Kernel32["kernel32.dll\n• KiUser*Dispatcher int3 spoof"]
        Ntoskrnl["ntoskrnl.exe\n• 17 kernel backports\n• ACE-CORE fixes"]
        DXMT["DXMT Backend\n• D3D11 → Metal\n• -force-d3d11"]
        Game["Arknights: Endfield\n• Unity IL2CPP\n• ACE Anti-Cheat"]
    end

    Fetch --> Patch --> Configure --> BuildWine
    BuildWine --> Swap --> Bottle
    Swap --> PatchedApp
    PatchedApp --> NTDLL & Kernel32 & Ntoskrnl
    Game --> DXMT --> Metal["Apple Silicon GPU"]
    NTDLL -.->|dlopen| CXCompat["cxcompatdb.so\n• Backend selection\n• libgnutls.30.dylib"]
```sql

### Module Swap Architecture

Only **3 core modules** are swapped into CrossOver:

| Module | Source Location | Destination | Responsibility |
|--------|----------------|-------------|----------------|
| `ntdll.so` | `build/wine-build64/dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, signal handling, QPC timing |
| `kernel32.dll` | `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports + ACE-CORE fixes |

**Critical**: `ntdll.so` requires `LC_RPATH` injection:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash
This enables `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Patch Development (C Code)

#### Style Requirements

- **Follow Wine's coding style** (see `wine/README` in source)
- **Indentation**: Tabs (8 spaces), no trailing whitespace
- **Line length**: ≤ 120 characters
- **Braces**: K&R style for functions, Allman for control structures
- **Comments**: Explain *why*, not *what*; reference issue numbers

#### Patch Structure

```c
/* patches/x64/stage1-macos/0001-ntdll-skip-0f1f-nops.patch */

# include "ntdll/unix/signal_x86_64.c"

/*
- Fix Rosetta 2 fault on multi-byte NOP (0F 1F)
- VMProtect emits these pervasively; Rosetta raises EXC_BAD_INSTRUCTION
- WineHQ Bug 45083 reference
 */
static BOOL handle_0f1f_nop(THREAD_CONTEXT *ctx, DWORD *rip)
{
    BYTE *code = (BYTE *)*rip;
    if (code[0] == 0x0F && code[1] == 0x1F) {
        /* Decode modrm + optional SIB + displacement */
        int len = decode_0f1f_length(code);
        *rip += len;
        return TRUE;
    }
    return FALSE;
}
```python

#### Architecture Guards

```c
/* x86_64-only patches (int3 spoof, CET NOP handling) */

# ifdef __x86_64__

static void int3_stub(void) { asm("int3\n\tint3\n\tint3\n\tint3"); }

# endif

/* Portable C for ntoskrnl backports */
NTSTATUS NTAPI KeAcquireGuardedMutex(PKGUARDED_MUTEX mutex) { ... }
```json

#### Licensing Headers

```c
/*
- This file is part of Wine.
 *
- Wine is free software; you can redistribute it and/or modify
- it under the terms of the GNU Lesser General Public License
- as published by the Free Software Foundation; either version 2.1
- of the License, or (at your option) any later version.
 */
```yaml

### Swift Code (patcher-app)

#### Style

- **Swift 5.9+**, SwiftPM package
- **SwiftLint** configuration in `.swiftlint.yml` (if present)
- **Async/await** for all I/O operations
- **Structured concurrency** with `TaskGroup` for parallel steps

#### Error Handling

```swift
enum PatchError: LocalizedError {
    case moduleNotFound(String)
    case codeSignFailure(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .moduleNotFound(let name): return "Patched module not found: \(name)"
        case .codeSignFailure(let msg): return "Code signing failed: \(msg)"
        case .verificationFailed(let msg): return "Bundle verification failed: \(msg)"
        }
    }
}
```python

#### Logging

```swift
// Use os_log for structured logging
import os.log
private let logger = Logger(subsystem: "com.finewine.patcher", category: "engine")

logger.info("Swapping module: \(moduleName)")
logger.error("Failed to apply patch: \(error.localizedDescription)")
```python

### Shell Scripts

#### Standards

- **POSIX sh compatible** (use `#!/bin/bash` only when bashisms needed)
- **`set -euo pipefail`** at top of every script
- **Functions** for reusable logic
- **Color output** only when TTY detected (`[ -t 1 ]`)

```bash

# !/bin/bash

set -euo pipefail

# UI detection

if [ -t 1 ] && [ -z "${NO_UI:-}" ]; then
    USE_TUI=1
else
    USE_TUI=0
fi

# Reusable logging

log_step() { printf "\033[1;34m==>\033[0m %s\n" "$*"; }
log_ok()   { printf "\033[1;32m✓\033[0m %s\n" "$*"; }
log_err()  { printf "\033[1;31m✗\033[0m %s\n" "$*" >&2; }
```python

### Python Scripts (CI/CD)

- **Python 3.10+**
- **Type hints** required
- **`pyproject.toml`** for dependencies
- **Structured logging** with `logging` module

---

## Build System

### Build Orchestration: `scripts/build-wine.sh`

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download & git-init CrossOver 26.3 source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only configure under arch -x86_64
./scripts/build-wine.sh build      # Parallel make
```bash

#### Build Configuration

```bash

# build-wine.sh key variables

CROSSOVER_VERSION="26.3"
WINE_SOURCE_URL="https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz"
BUILD_ROOT="$PWD/build"
SRC_DIR="$

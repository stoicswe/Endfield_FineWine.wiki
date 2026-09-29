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

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for VMProtect/TenProtect and ACE anti-cheat compatibility
- **Build scripts** to compile patched Wine from source
- **Deployment scripts** to surgically swap patched modules into CrossOver
- **Bottle creation** and game installation automation
- **FineWine Patcher.app** (SwiftPM) for GUI-based deployment

### Key Technical Achievements

- **Two novel Rosetta 2 bug fixes** in `signal_x86_64.c`:
  1. Multi-byte `0F 1F` NOP exception loop skip
  2. Privileged `mov cr3` opcode classification fix
- **dw-proton anti-cheat port**: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, QPC timing loops
- **Surgical module swap**: Only 3 Wine modules replaced (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with dynamic linker `LC_RPATH` injection for D3DMetal

### License Structure

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, `README.md`) | MIT |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| Stage 2 dw-proton patches | Retain upstream authors' rights |
| Built artifacts (Patcher.app) | Bundle LGPL-2.1-or-later (Wine modules) + Apache-2.0 (MoltenVK) |

---

## Development Environment Setup

### Hardware & OS Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree |

### Required Homebrew Packages

```bash

# Toolchain dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but build needs headers)

brew install freetype gnutls molten-vk sdl2

# Optional: for Vulkan development

brew install vulkan-headers vulkan-loader glslang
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

# Check bison version (must be ≥3.0, not system 2.3)

which bison          # Should be /opt/homebrew/bin/bison
bison --version      # Should show 3.x

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should show wine-11.0 (CrossOver 26.3)

# Verify Rosetta 2

arch -x86_64 /bin/echo "Rosetta works"
```text

---

## Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py       # Wiki documentation generator
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml              # Wine CI build
│       ├── nightly.yml            # Nightly builds
│       └── update-wiki.yml        # Wiki sync
├── docs/                          # All documentation (see index below)
├── patches/
│   ├── README.md                  # Patch inventory & licensing
│   ├── stage1-macos/              # Our Rosetta 2 fixes (2 patches)
│   │   └── 0001-signal_x86_64-nop-skip.patch
│   │   └── 0002-signal_x86_64-priv-instr.patch
│   ├── stage2-dwproton/           # Ported dw-proton patches (17+ patches)
│   │   ├── ntoskrnl-em-backports/
│   │   ├── kernel32-int3-spoof/
│   │   └── ntdll-qpc-timing/
│   └── moltenvk/                  # MoltenVK patches for Vulkan
├── scripts/
│   ├── README.md                  # Script documentation
│   ├── build-wine.sh              # Main build orchestrator
│   ├── swap-into-crossover.sh     # Module swap + codesign
│   ├── create-bottle.sh           # Bottle creation & config
│   ├── launch-endfield.sh         # Game launcher with debug options
│   ├── 01-capture-failure.sh      # Failure log capture
│   ├── build-moltenvk.sh          # MoltenVK build
│   ├── package.sh                 # Artifact packaging
│   └── apply-modules.sh           # Module application helper
├── patcher-app/                   # FineWine Patcher.app (SwiftPM)
│   ├── README.md
│   ├── Package.swift
│   └── Sources/
│       ├── PatcherEngine.swift    # Core swap logic
│       └── ContentView.swift      # SwiftUI interface
├── build/                         # Build output (gitignored)
│   ├── wine-src/                  # CrossOver Wine source
│   └── wine-build64/              # 64-bit build tree
├── LICENSE                        # MIT for scripts/docs
├── CONTRIBUTING.md
└── README.md                      # Quick start guide
```text

### Documentation Index (`docs/`)

| Document | Purpose |
|----------|---------|
| `installation.md` | Complete user guide: build, deploy, bottle, install, run |
| `graphics-performance.md` | Graphics backends, GPTK4, DX11 requirement, Vulkan experimental |
| `troubleshooting.md` | Common failures: damaged bundle, white screen, error 1114, etc. |
| `performance.md` | Hardware specs, FPS targets, thermal behavior |
| `14-performance-on-16gb-macs.md` | Measured memory/CPU/GPU on 16 GB Macs |
| `technical.md` | **Architecture deep dive** (this doc's detailed version) |
| `13-working-solution.md` | The working solution: patches, deploy, lessons learned |
| `10-milestone-1-results.md` | Actual failure signature captured on stock CrossOver |
| `12-stage1-protector-fault.md` | Stage 1 investigation: Rosetta NOP fault root cause |
| `01-ace-anticheat-and-endfield.md` | ACE internals & Endfield specifics |
| `02-dwproton-ace-patches.md` | Patch-level inventory of dw-proton fix |
| `03-crossover-wine-architecture.md` | CrossOver Wine on macOS: win32on64, Rosetta, bundle layout |
| `04-building-crossover-wine.md` | Building CrossOver Wine from source |
| `05-swapping-into-crossover.md` | Module swap, codesigning, SIP, quarantine |
| `06-graphics-and-gptk.md` | GPTK4/D3DMetal/DXMT/DXVK, Endfield renderers |
| `07-rosetta-and-windows-spoofing.md` | Rosetta detection surface & Wine/OS spoofing |
| `08-risks-unknowns-open-questions.md` | Risk register & contradictions |
| `09-implementation-roadmap.md` | Historical de-risking plan (milestones 0-7) |
| `11-linux-vs-macos-comparison.md` | Linux vs macOS failure log comparison |
| `references.md` | Consolidated source references |

### Core Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                    CrossOver_Endfield_Patch.app                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              Contents/SharedSupport/CrossOver/            │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐  │  │
│  │  │ lib/wine/   │  │ lib64/wine/ │  │ lib64/apple_gpt/ │  │  │
│  │  │ x86_64-unix │  │ x86_64-win  │  │ D3DMetal 3.0/4.0 │  │  │
│  │  │ ntdll.so ◄──┼──┤ kernel32.dll│  │ (GPTK payload)   │  │  │
│  │  │             │  │ ntoskrnl.exe│  │                  │  │  │
│  │  └─────────────┘  └─────────────┘  └──────────────────┘  │  │
│  │         ▲               ▲                    ▲            │  │
│  │         │               │                    │            │  │
│  │  ┌──────┴──────┐ ┌──────┴──────┐    ┌────────┴────────┐  │  │
│  │  │  PATCHED    │ │  PATCHED    │    │  STOCK CX       │  │  │
│  │  │  MODULES    │ │  MODULES    │    │  (fonts, TLS,   │  │  │
│  │  │  (3 files)  │ │  (3 files)  │    │   audio, etc.)  │  │  │
│  │  └─────────────┘ └─────────────┘    └─────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Arknights Endfield Bottle                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  drive_c/                                                 │  │
│  │  ├── Program Files/GRYPHLINK/                             │  │
│  │  │   └── games/Arknights Endfield/Endfield.exe           │  │
│  │  └── users/crossover/AppData/LocalLow/Gryphline/Endfield/ │  │
│  │       └── vulkan_pso_cache.bin (Vulkan pipeline cache)   │  │
│  └───────────────────────────────────────────────────────────┘  │
│  cxbottle.conf: CX_GRAPHICS_BACKEND=d3dmetal, WINEMSYNC=1,     │
│                 D3DM_ENABLE_METALFX=1, DXMT_ENABLE_NVEXT=1     │
└─────────────────────────────────────────────────────────────────┘
```python

### Patched Modules Detail

| Module | Location | Contains |
|--------|----------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta NOP skip, `mov cr3` fix, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUserApcDispatcher`/`KiUserCallbackDispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports for ACE |

---

## Coding Standards & Guidelines

### Patch Development Standards

#### 1. Patch Format

- **Unified diff format** with 3 lines context: `diff -u`
- **One logical change per patch file**
- **Descriptive commit messages** following conventional commits:
```html
  <type>(<scope>): <subject>
  
  <body>
  
  Fixes: #<issue>
```yaml

#### 2. C Code Standards (Wine Patches)

```c
/* File header: include Wine's standard copyright */

# include "config.h"

# include "wine/debug.h"

WINE_DEFAULT_DEBUG_CHANNEL(ntdll);

/* Function naming: lowercase_with_underscores */
static BOOL needs_int3_hack(void)
{
    /* Static cache for performance */
    static volatile int cache = -1;
    
    /* Wide character string handling for process names */
    const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    
    /* Early return pattern */
    if (cache != -1) return cache;
    
    /* ... implementation ... */
    
    cache = ret;
    return ret;
}

/* Naked assembly stubs for x86_64 only */

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\n\tint3\n\tint3\n\tint3\n\t");
}

# endif

```python

#### 3. Architecture Guards

```c
/* CRITICAL: All x86_64-specific code must be guarded */

# ifdef __x86_64__

/* int3 hack, CET NOP handling, etc. */

# endif

/* Portable C for ntoskrnl backports - NO arch guards */
```html

#### 4. Signal Handler Modifications (`signal_x86_64.c`)

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case: */
/* Handle 0F 1F multi-byte NOPs */
case 0x1F:
    if (handle_cet_nop(context, rip, &length)) {
        context->Rip += length;
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    break;

/* Handle privileged instructions on Rosetta */
if (is_privileged_instr(rip)) {
    return EXCEPTION_PRIV_INSTRUCTION;  /* Match Linux behavior */
}
```bash

### Shell Script Standards (`scripts/`)

```bash

# !/usr/bin/env bash

# SPDX-License-Identifier: MIT

# Description: Brief one-line description

set -euo pipefail  # Strict mode

# Constants at top

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"
readonly BUILD_DIR="$PROJECT_ROOT/build"

# Color output

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

log_info()  { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# Functions before main logic

usage() {
    cat <<EOF
Usage: $(basename "$0") [OPTIONS]
Options:
  -h, --help     Show this help
  -v, --verbose  Verbose output
EOF
}

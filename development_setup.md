# Endfield_FineWine — Development Documentation

## Table of Contents

- [Project Overview](#project-overview)
- [Development Environment Setup](#development-environment-setup)
- [Project Structure & Architecture](#project-structure--architecture)
- [Coding Standards & Guidelines](#coding-standards--guidelines)
- [Build & Release Processes](#build--release-processes)
- [CI/CD Pipeline](#cicd-pipeline)
- [Code Review Procedures](#code-review-procedures)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
- [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables **Arknights: Endfield** to run on Apple Silicon macOS. The project patches Wine's x86_64 build (running under Rosetta 2) to overcome:

1. **VMProtect/TenProtect ("tpshell") protector** — `EndfieldBase.dll` anti-tamper layer
2. **ACE (Anti-Cheat Expert) anti-cheat** — kernel driver `ACE-BASE.sys` + user-mode components
3. **Graphics translation** — DirectX 11 → Apple D3DMetal pipeline

### Key Technical Achievements

- **Two novel Rosetta 2 bug fixes** in `signal_x86_64.c`:
  - Multi-byte `0F 1F` NOP fault handling
  - Privileged `mov cr3` instruction classification
- **Port of dw-proton's 17 `ntoskrnl.exe` kernel backports**
- **`KiUser*Dispatcher` int3 spoof** in `kernel32.dll`
- **QPC-based `NtDelayExecution` timing fix** in `ntdll.so`
- **Surgical module swap** — only 3 Wine modules replaced in CrossOver

### License Structure

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, `README.md`) | MIT |
| Wine Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| Stage 2 dw-proton patches | Retain upstream authors' rights |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later (Wine modules) + Apache-2.0 (MoltenVK) |

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac Hardware** | Apple Silicon (M-series) | Intel Macs not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Game** | Licensed copy | Arknights: Endfield via Gryphline launcher |

### Homebrew Dependencies

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config git

# Runtime libraries (CrossOver provides most, but build needs headers)

brew install freetype gnutls molten-vk sdl2

# Optional: for Vulkan/MoltenVK development

brew install vulkan-headers vulkan-loader glslang
```bash

### Critical: Bison Version

```bash

# System bison is 2.3 (too old). Homebrew bison ≥3.0 must be first on PATH

export PATH="$(brew --prefix bison)/bin:$PATH"
which bison  # Must NOT be /usr/bin/bison
```bash

### Environment Variables

```bash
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
│   │   └── generate-release-notes.py # Release notes automation
│   └── workflows/
│       ├── build.yml                 # Wine CI build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki sync
├── docs/                             # All documentation (see index below)
├── patches/
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Novel Rosetta 2 fixes (our work)
│   │   └── 0001-rosetta-nop-and-priv-instr-fix.patch
│   ├── stage2-dwproton/              # Ported dw-proton patches
│   │   ├── 0001-em-backports-ntoskrnl.patch
│   │   ├── 0002-int3-dispatcher-spoof.patch
│   │   ├── 0003-ntdelayexecution-qpc.patch
│   │   └── 0004-wdfldr-stubs.patch
│   └── moltenvk/                     # MoltenVK patches (experimental)
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── README.md
│   ├── Package.swift
│   └── Sources/
│       ├── PatcherEngine.swift       # Core swap + codesign logic
│       └── ContentView.swift         # SwiftUI interface
├── scripts/
│   ├── README.md                     # Script inventory
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Deploy patched modules to CrossOver
│   ├── create-bottle.sh              # Create/configure game bottle
│   ├── launch-endfield.sh            # Launch game with debug options
│   ├── 01-capture-failure.sh         # Failure log capture
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package modules
│   └── apply-modules.sh              # Apply packaged modules
├── LICENSE                           # MIT (scripts/docs)
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Quick start (root)
```text

### Documentation Index (`docs/`)

| Document | Purpose |
|----------|---------|
| `README.md` | Documentation hub & navigation |
| `installation.md` | Complete user installation guide |
| `graphics-performance.md` | Graphics backends, GPTK4, DX11 requirement |
| `troubleshooting.md` | Common failures & fixes |
| `performance.md` | Hardware specs & real-world FPS |
| `technical.md` | **Architecture deep dive** (this doc's sibling) |
| `13-working-solution.md` | The complete working solution |
| `10-milestone-1-results.md` | Actual failure signature capture |
| `12-stage1-protector-fault.md` | Stage 1 investigation & root cause |
| `01-ace-anticheat-and-endfield.md` | ACE internals & Endfield specifics |
| `02-dwproton-ace-patches.md` | Patch-level inventory of dw-proton fix |
| `03-crossover-wine-architecture.md` | CrossOver Wine on macOS architecture |
| `04-building-crossover-wine.md` | Building Wine from source |
| `05-swapping-into-crossover.md` | Module swap, codesigning, SIP |
| `06-graphics-and-gptk.md` | Graphics backends deep dive |
| `07-rosetta-and-windows-spoofing.md` | Rosetta detection & Wine hiding |
| `08-risks-unknowns-open-questions.md` | Risk register & contradictions |
| `09-implementation-roadmap.md` | Historical de-risking plan |
| `11-linux-vs-macos-comparison.md` | Linux vs macOS failure comparison |
| `14-performance-on-16gb-macs.md` | Measured 16 GB Mac performance |
| `references.md` | Consolidated source list |

### Architecture Overview

```json
┌─────────────────────────────────────────────────────────────────┐
│                    CrossOver_Endfield_Patch.app                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              CrossOver Wine (x86_64, Rosetta 2)           │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐  │  │
│  │  │  ntdll.so   │  │ kernel32.dll│  │  ntoskrnl.exe    │  │  │
│  │  │  (PATCHED)  │  │  (PATCHED)  │  │   (PATCHED)      │  │  │
│  │  │  • NOP skip │  │  • int3     │  │  • 17 backports  │  │  │
│  │  │  • CR3 fix  │  │    spoof    │  │  • Ke/Ps/Mm APIs │  │  │
│  │  │  • QPC wait │  │             │  │                  │  │  │
│  │  └──────┬──────┘  └──────┬──────┘  └────────┬─────────┘  │  │
│  │         │                │                   │            │  │
│  │         └────────────────┴───────────────────┘            │  │
│  │                          │                                 │  │
│  │         ┌────────────────▼───────────────────┐             │  │
│  │         │      Stock CrossOver Modules       │             │  │
│  │         │  • D3DMetal / DXMT / DXVK          │             │  │
│  │         │  • MoltenVK (lib64/)               │             │  │
│  │         │  • Fonts, TLS, Audio, GStreamer    │             │  │
│  │         │  • winemac.drv (Cocoa/Metal GUI)   │             │  │
│  │         └────────────────────────────────────┘             │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Arknights: Endfield                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Endfield.exe │  │EndfieldBase. │  │   ACE Components     │  │
│  │ (Unity IL2CPP)│ │   dll (VMProtect)│ │ ACE-Base64.dll     │  │
│  │  -force-d3d11│  │  • 0F 1F NOPs │  │ ACE-Service64.exe    │  │
│  └──────┬───────┘  └──────┬───────┘  │ ACE-Setup64.exe      │  │
│         │                 │          │ ACE-BASE.sys (kernel)│  │
│         └────────┬────────┘          └──────────────────────┘  │
│                  ▼                                              │
│         ┌──────────────────┐                                    │
│         │  D3DMetal (GPTK) │  DirectX 11 → Metal 3/4           │
│         └──────────────────┘                                    │
└─────────────────────────────────────────────────────────────────┘
```css

---

## Coding Standards & Guidelines

### Patch Development (Wine C Code)

#### Style Requirements

- Follow **Wine's coding style** (based on Linux kernel style)
- Use **tabs for indentation** (8 columns)
- Maximum line length: **100 columns**
- Braces on same line for functions, new line for control structures

```c
/* Good: Wine style */
static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1)
    {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        /* ... */
    }
    return cache;
}

/* Bad: inconsistent style */
static BOOL needs_int3_hack() {
    if (cache == -1) {
```python

#### Architecture Guards

```c
/* The int3 hack ONLY compiles on x86_64 */

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\n\tint3\n\tint3\n\tint3");
}

# endif

```text

#### Error Handling

- Use Wine's `ERR()`, `WARN()`, `FIXME()`, `TRACE()` macros
- Return appropriate `NTSTATUS` / `HRESULT` / `BOOL` values
- Never silently ignore errors in security-sensitive paths

#### Testing Patches Locally

```bash

# Apply single patch for testing

cd build/wine-src
git apply ../../patches/stage1-macos/0001-rosetta-nop-and-priv-instr-fix.patch

# Build just the affected module

make -C dlls/ntdll/unix -j$(sysctl -n hw.ncpu)
```python

### Shell Scripts (`scripts/`)

#### Standards

- **POSIX sh compatible** (use `#!/bin/sh`, not `#!/bin/bash`)
- `set -euo pipefail` at top of every script
- Functions for reusable logic
- Descriptive variable names (UPPER_SNAKE for constants)

```sh

# !/bin/sh

set -euo pipefail

CX_ROOT="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BUILD_DIR="${PWD}/build/wine-build64"

swap_module() {
    local src="$1"
    local dst="$2"
    local backup="${dst}.cxorig"
    
    mv "$dst" "$backup"
    cp "$src" "$dst"
    codesign --force --sign - "$dst"
}
```bash

#### CrossOver Wrapper Quirks

```sh

# CrossOver's bin/wine is a Perl wrapper that OVERWRITES WINEDEBUG

# Use --debugmsg instead of exporting WINEDEBUG

"$CX_ROOT/bin/wine" --bottle "Arknights Endfield" \
    --debugmsg "+seh,+unwind,+process" \
    --wait-children --cx-app "C:/path/to/Endfield.exe"

# For full CrossOver log (heavy):

CX_LOG="$OUTDIR/cxlog.txt" "$CX_ROOT/bin/wine" --bottle ... --debugmsg "+all" ...
```bash

### Swift Code (`patcher-app/`)

- **Swift 5.9+**, SwiftPM package
- Follow Swift API Design Guidelines
- Use `async/await` for file operations
- Proper error handling with `do/catch`
- Ad-hoc codesigning via `codesign` CLI wrapper

---

## Build & Release Processes

### Building Patched Wine

#### Full Build (One Command)

```bash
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

# Runs: arch -x86_64 ./configure --enable-win64 --disable-tests ...

# 5. Build (parallel)

./scripts/build-wine.sh build

# make -j$(sys

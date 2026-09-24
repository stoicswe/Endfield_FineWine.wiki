# Endfield_FineWine — Development Documentation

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

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for ACE anti-cheat compatibility
- **Scripts** to build, deploy, and manage the patched environment
- **Documentation** covering the engineering process and user guides

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| VMProtect/TenProtect | Rosetta 2 NOP-skip (`0F 1F` multi-byte NOPs) + privileged instruction fix (`mov cr3`) |
| ACE Anti-Cheat | `ntoskrnl.exe` em-backports (17 functions) + `KiUser*Dispatcher` int3 spoof + QPC timing |
| Graphics | DirectX 11 → D3DMetal (Apple's Game Porting Toolkit) |
| Deployment | Surgical module swap into CrossOver 26.3 + ad-hoc re-signing |

### License Structure

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, `README.md`) | MIT |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later (Wine modules) + Apache-2.0 (MoltenVK) |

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
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |

### Build Dependencies (via Homebrew)

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional: for DXVK (v21+)

brew install glslang
```bash

> ⚠️ **Critical**: `bison` must be ≥ 3.0 and **ahead of system bison (2.3) on PATH**. Verify with `which bison` — must NOT be `/usr/bin/bison`.

### Environment Variables

```bash
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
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

# Verify scripts are executable

chmod +x scripts/*.sh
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
│       └── update-wiki.yml           # Wiki auto-update
├── docs/                             # User & engineering documentation
│   ├── installation.md               # User guide: build → deploy → run
│   ├── graphics-performance.md       # Graphics backends, GPTK4, settings
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── 14-performance-on-16gb-macs.md # Measured performance data
│   ├── 13-working-solution.md        # ✅ The working solution (start here)
│   ├── 12-stage1-protector-fault.md  # Stage 1: EndfieldBase.dll fault
│   ├── 11-linux-vs-macos-comparison.md # Linux vs macOS failure analysis
│   ├── 10-milestone-1-results.md     # Real failure signature capture
│   ├── 09-implementation-roadmap.md  # Historical roadmap
│   ├── 08-risks-unknowns-open-questions.md # Risk register
│   ├── 07-rosetta-and-windows-spoofing.md # Rosetta detection & spoofing
│   ├── 06-graphics-and-gptk.md       # Graphics backends deep-dive
│   ├── 05-swapping-into-crossover.md # Module swap & code-signing
│   ├── 04-building-crossover-wine.md # Building Wine from source
│   ├── 03-crossover-wine-architecture.md # CrossOver Wine internals
│   ├── 02-dwproton-ace-patches.md    # dw-proton patch inventory
│   ├── 01-ace-anticheat-and-endfield.md # ACE & Endfield specifics
│   ├── 00-EXECUTIVE-SUMMARY.md       # Pre-work summary
│   └── references.md                 # Consolidated source list
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Our Rosetta 2 fixes (2 patches)
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   └── stage2-dwproton/              # Ported dw-proton patches (22 patches)
│       ├── em-backports/             # ntoskrnl.exe implementations (18)
│       └── misc-dw/                  # int3 hack, QPC timing, WDF stubs, etc.
├── scripts/                          # Build/deploy/launch automation (MIT)
│   ├── README.md                     # Script reference
│   ├── build-wine.sh                 # Build patched Wine (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh        # Deploy into CrossOver copy
│   ├── create-bottle.sh              # Create & configure game bottle
│   ├── launch-endfield.sh            # Launch game with DX11 + debug logging
│   └── 01-capture-failure.sh         # Failure log capture for bug reports
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── README.md                     # GUI patcher documentation
│   ├── Package.swift
│   └── Sources/
├── CONTRIBUTING.md                   # Contribution guidelines
├── LICENSE                           # MIT license (scripts/docs)
└── README.md                         # Quick start (project root)
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                        macOS (Apple Silicon)                     │
├─────────────────────────────────────────────────────────────────┤
│  CrossOver_Endfield_Patch.app (patched copy of CrossOver 26.3)  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Wine (x86_64, built under Rosetta 2)                     │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌───────────────────┐  │  │
│  │  │ ntdll.so    │  │ kernel32.dll│  │ ntoskrnl.exe      │  │  │
│  │  │ (patched)   │  │ (patched)   │  │ (patched)         │  │  │
│  │  │ • NOP skip  │  │ • int3 hack │  │ • 17 em-backports │  │  │
│  │  │ • CR3 fix   │  │             │  │                   │  │  │
│  │  │ • QPC wait  │  │             │  │                   │  │  │
│  │  └─────────────┘  └─────────────┘  └───────────────────┘  │  │
│  │         │               │                  │               │  │
│  │         └───────────────┼──────────────────┘               │  │
│  │                         ▼                                  │  │
│  │  ┌─────────────────────────────────────────────────────┐   │  │
│  │  │ CrossOver Provided (unchanged)                      │   │  │
│  │  │ • D3DMetal 3.0 / 4.0 (GPTK) → Metal                 │   │  │
│  │  │ • DXMT, DXVK, MoltenVK                              │   │  │
│  │  │ • Fonts, TLS, gstreamer, etc.                       │   │  │
│  │  │ • wineserver, wineloader                            │   │  │
│  │  └─────────────────────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Bottle: "Arknights Endfield" (Win11 64-bit)              │  │
│  │  • CX_GRAPHICS_BACKEND=d3dmetal                           │  │
│  │  • D3DM_ENABLE_METALFX=1 (DLSS via MetalFX)               │  │
│  │  • WINEMSYNC=1 (Mach semaphore sync)                      │  │
│  │  • Gryphline Launcher → Endfield.exe -force-d3d11         │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```python

### Key Architectural Decisions

| Decision | Rationale |
|----------|-----------|
| **64-bit-only Wine build** | Endfield is 64-bit only; avoids `win32on64`/`cx-llvm` requirement |
| **Surgical module swap** | Only 3 patched modules swapped; CrossOver provides graphics/libs |
| **x86_64 under Rosetta 2** | Required for `#ifdef __x86_64__` int3 hack; native arm64 would lose it |
| **Ad-hoc re-signing** | Preserves CodeWeavers signatures on nested binaries; avoids library validation issues |

---

## Coding Standards & Guidelines

### Patch Development

#### Patch Format

- **Unified diff format** (`git diff` output)
- **One logical change per patch file**
- **Descriptive commit messages** following conventional commits

#### Patch Categories

| Category | Location | License | Guidelines |
|----------|----------|---------|------------|
| Stage 1 (macOS-specific) | `patches/stage1-macos/` | LGPL-2.1-or-later | Minimal, targeted fixes for Rosetta 2 behavior |
| Stage 2 (dw-proton ports) | `patches/stage2-dwproton/` | LGPL-2.1-or-later | Faithful ports; preserve upstream authorship |

#### Stage 1 Patch Requirements

```c
// Example: NOP skip in signal_x86_64.c
case 0x1F:  // 0F 1F /0 = multi-byte NOP
    // Decode modrm + optional SIB + displacement
    // Advance RIP past instruction (no side effects)
    rip += decode_nop_length(rip);
    return EXCEPTION_CONTINUE_EXECUTION;
```python

#### Stage 2 Patch Requirements

- Port from `dawn-winery/wine-dwproton` `base` branch
- Resolve conflicts against CrossOver's `winecx` tree
- Preserve `#ifdef __x86_64__` guards where present
- Document any behavioral differences from upstream

### Script Development (Bash)

#### Style Guide

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 2 -*-

# vim: ft=sh sw=2 ts=2 et

set -euo pipefail
IFS=$'\n\t'

# Use functions for modularity

main() {
    local arg="${1:-}"
    case "${arg}" in
        deps|fetch|apply|configure|build|all)
            "cmd_${arg}"
            ;;
        *)
            usage
            exit 1
            ;;
    esac
}

# Descriptive function names

cmd_build() {
    log "Building Wine..."
    make -j"$(sysctl -n hw.ncpu)" -C "${BUILDROOT}/wine-build64"
}

# Consistent logging

log() { printf '\033[1;32m[%s]\033[0m %s\n' "$(date -u +%H:%M:%S)" "$*"; }
warn() { printf '\033[1;33m[WARN]\033[0m %s\n' "$*" >&2; }
err() { printf '\033[1;31m[ERROR]\033[0m %s\n' "$*" >&2; }
```bash

#### Requirements

- **POSIX-compliant** where possible; bash 3.2+ features OK (macOS default)
- **No external dependencies** beyond what's in `build-wine.sh deps`
- **Idempotent** — safe to re-run
- **Verbose by default** — user should see what's happening

### Swift Development (Patcher App)

- **Swift 5.9+**, SwiftPM
- **SwiftUI** for UI
- Follow [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
- Minimum deployment: macOS 14 (Sonoma)

### Documentation Standards

- **Markdown** with proper heading hierarchy (`#` → `##` → `###`)
- **Confidence tags** on claims: `[confidence: high/medium/low]`
- **⚠️ VERIFIER CAUTION** for corrected/refuted findings
- **Code blocks** with language annotations
- **Tables** for structured data
- **Cross-references** using relative links: `[text](doc.md#section)`

---

## Build & Release Processes

### Building the Patched Wine

#### One-Command Build

```bash
./scripts/build-wine.sh all

# ~20-60 min on M-series; ~1.5-2.5h on 3-vCPU CI runner

```bash

#### Step-by-Step Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified clean apply)

./scripts/build-wine.sh apply

# 4. Configure (64-bit only, under Rosetta)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```yaml

#### Build Output

```text
build/
├── wine-src/

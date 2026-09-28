# Endfield_FineWine — Developer Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Build and Release Processes](#build-and-release-processes)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
10. [Development Tools and Resources](#development-tools-and-resources)

---

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's (LGPL) Wine
- **Scripts** and **documentation** to build and deploy them
- A **GUI patcher application** (`FineWine Patcher.app`) for non-technical users

### Key Technical Details

| Property | Value |
|---|---|
| Primary Language | C (Wine patches), Python (build scripts), Swift (GUI app) |
| Target Platform | Apple Silicon (M-series), macOS 15+ |
| Base Dependency | CrossOver 26.3 (Wine 11.0) |
| License | MIT (scripts/docs), LGPL-2.1 (Wine patches) |
| CI/CD | GitHub Actions |
| Tests | Not implemented |

### What This Project Does NOT Do

- Does **not** bypass anticheat — adjusts the crossover environment to allow Endfield's anticheat services to run uninterrupted
- Does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself
- Does **not** provide in-game advantages or modify game logic

---

## Development Environment Setup

### Prerequisites

#### Hardware

- **Apple Silicon Mac** (M-series: M1/M2/M3/M4 or Pro/Max/Ultra variants)
- **Intel Macs are not supported** — Rosetta 2 translation is required
- Minimum **16 GB unified memory** (24 GB+ recommended for comfortable development)
- Minimum **5 GB free disk space** for the build tree

#### Software Dependencies

```bash

# 1. Rosetta 2 (required — the patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon default: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Required Homebrew packages

brew install bison          # ≥ 3.0 required (system bison is 2.3)
brew install mingw-w64
brew install meson
brew install pkg-config
brew install flex
brew install git

# 5. CrossOver 26.3 (licensed, from codeweavers.com)

# Required for module swapping and testing

```bash

#### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Configure git for the submodule-based patch workflow

git submodule update --init --recursive
```bash

### Build Environment Configuration

The build system requires specific environment variables for cross-compilation targeting the x86_64 Wine under Rosetta 2:

```bash

# Set up the build environment (sourced before building)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Ensure we're building under Rosetta 2 (x86_64)

# The build scripts handle this via: arch -x86_64 bash

```bash

### IDE and Editor Recommendations

- **VS Code** with the following extensions:
  - C/C++ (Microsoft)
  - GitLens
  - Markdown All in One
  - ShellCheck
- **Xcode** for the Swift GUI app development (`patcher-app/`)
- **Terminal** (or iTerm2) with Rosetta 2 transparency for x86_64 commands

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── README.md                      # Quick-start guide
├── LICENSE                        # MIT for scripts/docs, LGPL for patches
├── CONTRIBUTING.md                # Contribution guidelines
├── docs/                          # Comprehensive documentation
│   ├── README.md                  # Documentation index
│   ├── installation.md            # User installation guide
│   ├── graphics-performance.md    # Graphics backend guide
│   ├── troubleshooting.md         # Common failures & fixes
│   ├── performance.md             # Hardware benchmarks
│   ├── technical.md               # Deep technical architecture
│   ├── references.md              # Consolidated source list
│   ├── 00-EXECUTIVE-SUMMARY.md    # Research-phase summary (historical)
│   ├── 01-ace-anticheat-and-endfield.md   # ACE anti-cheat analysis
│   ├── 02-dwproton-ace-patches.md        # dw-proton patch inventory
│   ├── 03-crossover-wine-architecture.md # CrossOver Wine internals
│   ├── 04-building-crossover-wine.md      # Build from source guide
│   ├── 05-swapping-into-crossover.md      # Module swap + code-signing
│   ├── 06-graphics-and-gptk.md            # Graphics backends
│   ├── 07-rosetta-and-windows-spoofing.md # Rosetta detection surface
│   ├── 08-risks-unknowns-open-questions.md # Risk register
│   ├── 09-implementation-roadmap.md        # Milestone plan (historical)
│   ├── 10-milestone-1-results.md           # Failure signature capture
│   ├── 11-linux-vs-macos-comparison.md     # Cross-platform comparison
│   ├── 12-stage1-protector-fault.md        # Stage-1 fault investigation
│   ├── 13-working-solution.md              # The working solution
│   └── 14-performance-on-16gb-macs.md      # Memory-constrained performance
├── patches/                       # Wine patch inventory
│   ├── README.md                  # Patch licensing and provenance
│   ├── stage1-macos/              # Our original Rosetta 2 fixes
│   └── stage2-dwproton/           # dw-proton anti-cheat patches
├── scripts/                       # Build, deploy, and utility scripts
│   ├── README.md                  # Script documentation
│   ├── build-wine.sh              # Build the patched Wine
│   ├── swap-into-crossover.sh     # Deploy into CrossOver
│   ├── create-bottle.sh           # Create the game bottle
│   ├── launch-endfield.sh         # Launch the game
│   ├── build-moltenvk.sh          # Build patched MoltenVK
│   ├── package.sh                 # Package the patcher app
│   ├── apply-modules.sh           # Apply module patches
│   └── 01-capture-failure.sh      # Failure log capture helper
├── patcher-app/                   # FineWine Patcher.app (Swift)
│   ├── README.md                  # Patcher app documentation
│   └── Sources/                   # Swift source files
├── .github/
│   ├── workflows/
│   │   ├── build.yml              # Wine CI build
│   │   ├── nightly.yml            # Nightly build
│   │   └── update-wiki.yml        # Wiki documentation generator
│   └── scripts/
│       ├── generate-wiki.py       # Wiki generation script
│       └── generate-release-notes.py # Release notes generator
└── build/                         # Build output (gitignored)
```yaml

### Technical Architecture

The solution operates across four layers:

```json
┌─────────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                             │
│  Arknights: Endfield.exe (Unity IL2CPP, 64-bit)                 │
│  └─ Gryphline Launcher (CEF/Chromium UI)                        │
└──────────────────────┬──────────────────────────────────────────┘
                       │ Windows API Calls
┌──────────────────────▼──────────────────────────────────────────┐
│                    WINE LAYER (patched)                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ ntdll.so — Rosetta 2 signal fixes + QPC timing           │  │
│  │   • 0F 1F multi-byte NOP skip                           │  │
│  │   • Privileged instruction (mov cr3) classification fix  │  │
│  │   • NtDelayExecution QPC-based relative waits            │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ kernel32.dll — KiUser*Dispatcher int3 spoof             │  │
│  │   • Returns int3 stub for KiUserApcDispatcher           │  │
│  │   • Returns int3 stub for KiUserCallbackDispatcher      │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ ntoskrnl.exe — 17 kernel backports                      │  │
│  │   • KeAcquireGuardedMutex, KeReleaseGuardedMutex        │  │
│  │   • PsGetProcessSessionId, PsGetProcessImageFileName    │  │
│  │   • PsReferencePrimaryToken, MmGetPhysicalMemoryRanges  │  │
│  │   • ... and 11 more                                      │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│                   CROSSOVER LAYER                                │
│  └─ cxcompatdb.so — Graphics backend selection per process      │
│     (loads @rpath/../../../lib64 → libgnutls → D3DMetal)       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│                   GRAPHICS LAYER                                  │
│  DirectX 11 → D3DMetal (GPTK 3.0/4.0) → Metal → Apple Silicon GPU│
│  (DirectX 12 via vkd3d; Vulkan via MoltenVK 1.4.2+)            │
└─────────────────────────────────────────────────────────────────┘
```text

### The Two Rosetta 2 Bug Fixes (Original Discoveries)

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c`:

**Fix 1: Multi-byte NOP (`0F 1F`) handling**

```c
// In handle_cet_nop(), add a case for 0x1F:
case 0x1F:
{
    // Decode multi-byte NOP length: modrm + optional SIB + displacement
    BYTE modrm = instr[2];
    BYTE len = 3;  // 0F 1F + modrm minimum
    
    if ((modrm & 0xC7) == 0x04) {  // SIB byte present
        len++;
        if ((modrm & 0x07) == 0x05) len += 4;  // disp32
    } else if ((modrm & 0xC7) == 0x05) len += 4;  // disp32
    
    context->Rdx += len;  // Advance RIP past the NOP
    return TRUE;
}
```html

**Fix 2: Privileged instruction classification**

```c
// In segv_handler(), before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (is_privileged_instr(instr, len)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION (matching Linux behavior)
    return handle_exception(context, EXCEPTION_PRIV_INSTRUCTION,
                           EXC_BAD_INSTRUCTION, info);
}
```text

### Module Swap Architecture

Only **three modules** are surgically swapped into CrossOver:

| Module | CrossOver Path | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta fixes + NtDelayExecution QPC |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ntoskrnl em-backports |

The `ntdll.so` requires an additional `LC_RPATH` injection:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
    /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

This ensures `cxcompatdb.so` can resolve `libgnutls.30.dylib` at runtime, which enables D3DMetal backend selection.

---

## Coding Standards and Guidelines

### Patch Development Standards

#### Patch Format

All Wine patches must:
- Apply cleanly against the CrossOver 26.3 Wine 11.0 source tree
- Use unified diff format with proper path prefixes
- Include a descriptive commit message referencing the upstream origin
- Be self-contained (no external dependencies beyond Wine itself)

```bash

# Example patch application

cd build/wine-src
git apply --verbose ../patches/stage1-macos/0001-nop-skip-0f1f.patch
git apply --verbose ../patches/stage2-dwproton/0001-int3-dispatcher-spoof.patch
```python

#### C Code Standards

- Follow the existing Wine coding style (K&R braces, 4-space indentation, `/* */` comments)
- Guard architecture-specific code with appropriate preprocessor directives:
  ```c

# ifdef __x86_64__

  // x86_64-specific code (e.g., int3 stub)

# endif
  
# ifdef __aarch64__

  // ARM64-specific code (e.g., brk #0 equivalent)

# endif

```python
- Use Wine's existing helper functions where available
- Mark TODO items with `/* TODO: */` comments
- Avoid introducing new compiler warnings

#### Script Standards (Bash)

- Use `#!/usr/bin/env bash` shebang
- Set `set -euo pipefail` at the top of each script
- Quote all variable expansions
- Use `$(command)` for command substitution (not backticks)
- Validate inputs and provide clear error messages
- Use `readonly` for constants

```bash

# !/usr/bin/env bash

set -euo pipefail

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >&2
}

die() {
    log "ERROR: $*"
    exit 1
}
```bash

#### Swift Standards (Patcher App)

- Follow Apple's Swift API design guidelines
- Use `SwiftUI` for UI components
- Prefer `let` over `var` where possible
- Use guard statements for early exits
- Document public APIs with `///` comments

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Patch files | `NNNN-description.patch` | `0001-nop-skip-0f1f.patch` |
| Branches | `feature/description` or `fix/description` | `feature/rosetta-nop-fix` |
| Commits | imperative mood, ≤ 72 chars | `Add 0F 1F NOP skip to handle_cet_nop` |
| Functions | camelCase | `handle_cet_nop`, `needs_int3_hack` |
| Constants | UPPER_SNAKE_CASE | `MAX_BUILD_JOBS`, `CROSSOVER_VERSION` |
| Files | kebab-case | `build-wine.sh`, `swap-into-crossover.sh` |

### Documentation Standards

- Write documentation in Markdown
- Use `[confidence: high/medium/low]` tags for claims
- Mark corrections with `⚠️ VERIFIER CAUTION` blocks
- Include code examples with syntax highlighting
- Provide source references for technical claims

---

## Build and Release Processes

### Building the Patched Wine

#### One-Shot Build

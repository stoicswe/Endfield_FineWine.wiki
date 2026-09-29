# Endfield_FineWine — Developer Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Debugging & Troubleshooting](#debugging--troubleshooting)
8. [Code Review Procedures](#code-review-procedures)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Development Tools & Links](#development-tools--links)

---

## Project Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a **custom-patched CrossOver Wine**. The project ports the Linux **dw-proton** anti-cheat patches and introduces two novel **Rosetta 2 signal-handling fixes** to defeat the game's VMProtect/TenProtect protector and ACE (Anti-Cheat Expert) anti-cheat.

> **Scope:** This is compatibility work — equivalent category to Valve's Proton on Linux. It does **not** bypass anticheat, modify game logic, or circumvent DRM. You must own a licensed copy of the game, CrossOver, and Apple's Game Porting Toolkit.

**Key components:**

| Component | Description |
|---|---|
| `patches/` | Wine patches (LGPL-2.1) — Rosetta fixes + dw-proton ports |
| `scripts/` | Shell scripts for building, swapping, bottling, and launching |
| `patcher-app/` | SwiftPM GUI application (FineWine Patcher.app) |
| `docs/` | Full engineering write-up and user guides |
| `.github/workflows/` | GitHub Actions CI/CD pipelines |

---

## Development Environment Setup

### Hardware & Software Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel Macs are **not** supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required — the patched Wine is x86_64. Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner |

### Toolchain Installation

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies via Homebrew

brew install bison          # Must be ≥ 3.0 and ahead of macOS system bison (2.3)
brew install mingw-w64
brew install meson
brew install pkg-config
brew install git
brew install flex
brew install molten-vk      # For Vulkan/MoltenVK support
brew install gnutls
brew install freetype
brew install sdl2
```bash

> ⚠️ **Critical:** Homebrew's `bison` must be ≥ 3.0 and appear **before** macOS's system `bison` (2.3) on `PATH`, or configure dies with "Your bison version is too old." Verify with `which bison` — it must **not** be `/usr/bin/bison`.

### Environment Configuration

The build scripts expect the following environment setup:

```bash

# Verify toolchain

which bison              # Must NOT be /usr/bin/bison
clang --version          # Should be Xcode CLT clang
brew --prefix            # Should be /opt/homebrew on Apple Silicon

# Set up PATH for builds

export PATH="/opt/homebrew/bin:$PATH"
export BISON="$(brew --prefix bison)/bin/bison"
```bash

### Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Fetch submodules (dw-proton patches, MoltenVK)

git submodule update --init --recursive
```text

---

## Project Structure & Architecture

### Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator (Python)
│   │   └── generate-release-notes.py  # Release notes automation (Python)
│   └── workflows/
│       ├── build.yml                 # Wine CI build pipeline
│       ├── nightly.yml               # Nightly build pipeline
│       └── update-wiki.yml           # Wiki documentation update
├── patches/
│   ├── stage1-macos/                 # Our Rosetta 2 signal fixes
│   │   └── signal_x86_64.c           # 0F 1F NOP-skip + privileged instr fix
│   ├── stage2-dwproton/              # dw-proton ACE patches
│   │   ├── misc/                     # int3 spoof, NtDelayExecution QPC
│   │   └── em-backports/             # ntoskrnl.exe kernel backports
│   └── moltenvk/                     # Patched MoltenVK for Vulkan renderer
├── scripts/
│   ├── build-wine.sh                 # Build patched Wine (deps → fetch → patch → configure → build)
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver
│   ├── create-bottle.sh              # Create the "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Launch the game with proper args
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package the patcher app
│   ├── apply-modules.sh              # Apply module patches
│   └── 01-capture-failure.sh         # Failure log capture helper
├── patcher-app/
│   ├── README.md                     # FineWine Patcher.app documentation
│   ├── Package.swift                 # SwiftPM manifest
│   └── Sources/
│       └── PatcherEngine.swift       # GUI patching engine
├── docs/
│   ├── installation.md               # User installation guide
│   ├── technical.md                  # Technical architecture deep-dive
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── graphics-performance.md       # Graphics backend & GPTK4
│   ├── performance.md                # Hardware specs & FPS targets
│   ├── 00-EXECUTIVE-SUMMARY.md       # Research-phase summary (historical)
│   ├── 01-ace-anticheat-and-endfield.md  # ACE internals
│   ├── 02-dwproton-ace-patches.md    # Patch-level inventory
│   ├── 03-crossover-wine-architecture.md  # CrossOver Wine architecture
│   ├── 04-building-crossover-wine.md     # Build from source
│   ├── 05-swapping-into-crossover.md      # Swap + code-signing
│   ├── 06-graphics-and-gptk.md            # Graphics backends
│   ├── 07-rosetta-and-windows-spoofing.md # Rosetta detection surface
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   └── 14-performance-on-16gb-macs.md
├── LICENSE                           # MIT for scripts/docs; LGPL for patches
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Project README
```text

### Technical Architecture

The solution operates at three layers:

```bash
┌─────────────────────────────────────────────────────────┐
│                   GAME LAYER                              │
│  Endfield.exe (Unity IL2CPP, 64-bit)                     │
│  └── EndfieldBase.dll (VMProtect/TenProtect "tpshell")   │
│  └── ACE Anti-Cheat (ACE-BASE.sys, ACE-Service64.exe)    │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                 WINE LAYER                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │ ntdll.so (x86_64-unix)                           │    │
│  │  • Rosetta Fix 1: 0F 1F multi-byte NOP skip      │    │
│  │  • Rosetta Fix 2: privileged instr → PRIV_INSTR   │    │
│  │  • NtDelayExecution QPC timing                    │    │
│  │  • @loader_path/../../../lib64 rpath              │    │
│  └──────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────┐    │
│  │ kernel32.dll (x86_64-windows)                    │    │
│  │  • KiUser*Dispatcher int3 spoof (tpshell)        │    │
│  └──────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────┐    │
│  │ ntoskrnl.exe (x86_64-windows)                   │    │
│  │  • 17 em-backported NT kernel functions          │    │
│  └──────────────────────────────────────────────────┘    │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              GRAPHICS LAYER                               │
│  DirectX 11 → D3DMetal (GPTK 3.0 / 4.0) → Metal         │
│  (Optional) Vulkan → MoltenVK 1.4.2+ → Metal            │
│  (Optional) GPTK4 upgrade: D3DMetal 3.0 → 4.0           │
└──────────────────────────────────────────────────────────┘
```text

### The Two Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case):

**Fix 1 — `0F 1F` NOP Skip:**
VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch). Rosetta 2 raises an illegal-instruction fault on them. The existing `handle_cet_nop` had no `0F 1F` case. The fix decodes the NOP length and advances `RIP` past it.

**Fix 2 — Privileged Instruction Classification:**
ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it arrives as an *invalid-opcode* fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix calls `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` on the Rosetta path.

### The dw-proton Patch Families

| Family | Files | Purpose |
|---|---|---|
| **em-backports** | `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | 17 NT kernel function implementations/stubs ACE's driver calls |
| **int3 spoof** | `dlls/kernel32/module.c` | Returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` |
| **QPC timing** | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` via `QueryPerformanceCounter` busy-select |
| **wdfldr stubs** | `dlls/ntoskrnl.exe/` | Windows Driver Framework loader stubs |

---

## Coding Standards & Guidelines

### Source Languages

| Language | Used In | Conventions |
|---|---|---|
| **C** | Wine patches, build scripts | Follow existing Wine coding style (K&R braces, `/* */` comments) |
| **Shell (bash)** | `scripts/*.sh` | `#!/usr/bin/env bash`, `set -euo pipefail`, use `./scripts/` prefix |
| **Swift** | `patcher-app/` | SwiftPM, modern Swift, `@MainActor` for UI |
| **Python 3** | `.github/scripts/*.py` | PEP 8, type hints where practical |

### C Coding Standards (Wine Patches)

All C patches must conform to the existing Wine tree style:

```c
/* Use Wine's existing comment style */
/* This is a one-line comment */

/* Multi-line comments use this style
- with asterisks aligned */
```python

**Key rules for patch files:**

1. **Minimal diffs** — patches should be surgical. Never reformat surrounding code.
2. **Arch guards** — use `#ifdef __x86_64__` for x86_64-specific code (as the int3 spoof does).
3. **Naming** — follow the target file's conventions. Wine uses `snake_case` for functions.
4. **Error handling** — use Wine's existing patterns (`ERR`, `WARN`, `FIXME`, `TRACE` macros).
5. **No new dependencies** — patches must not introduce external library requirements.

### Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail

# Use functions for reusable logic

setup_environment() {
    export PATH="/opt/homebrew/bin:$PATH"
    export BISON="$(brew --prefix bison)/bin/bison"
}

# Validate prerequisites before doing work

check_prerequisites() {
    local -a missing=()
    command -v bison >/dev/null 2>&1 || missing+=("bison")
    command -v clang >/dev/null 2>&1 || missing+=("clang")
    [[ ${#missing[@]} -eq 0 ]] || die "Missing: ${missing[*]}"
}

die() {
    echo "ERROR: $*" >&2
    exit 1
}
```python

**Conventions:**

- Always use `set -euo pipefail`
- Quote all variable expansions: `"$VAR"` not `$VAR`
- Use `local` for function-scoped variables
- Prefer `$(command)` over backticks
- Document every script with a header comment block

### Swift Standards (patcher-app)

- Target macOS 15+ (Sequoia)
- Use SwiftPM (`Package.swift`)
- Prefer `async/await` over completion handlers
- Use `@MainActor` for UI updates
- Follow Apple's API design guidelines (descriptive names, no abbreviations)

### Python Standards (CI scripts)

```python

# !/usr/bin/env python3

"""Generate wiki documentation from markdown sources."""

from __future__ import annotations

import argparse
import sys
from pathlib import Path

def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Generate wiki documentation")
    parser.add_argument("--docs-dir", type=Path, default=Path("docs"))
    return parser.parse_args()

def main() -> int:
    args = parse_args()

# ... implementation

    return 0

if __name__ == "__main__":
    sys.exit(main

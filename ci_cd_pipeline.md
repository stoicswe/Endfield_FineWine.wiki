```markdown

# Endfield_FineWine — Development Documentation

> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon via custom-patched CrossOver Wine
> **Status:** ✅ Working (verified on Apple M4 Pro / M3 / base M4, macOS 26.5–27.0, CrossOver 26.3)
> **License:** Scripts & docs → MIT · Patches → LGPL-2.1-or-later (Wine) · dw-proton patches retain upstream authors' rights

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging & Troubleshooting](#7-debugging--troubleshooting)
8. [Build & Release Processes](#8-build--release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools & Links](#10-development-tools--links)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, 1.5–2.5 h cold on a 3-vCPU CI runner |

### 1.2 Toolchain Installation

```bash

# 1. Install Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Install build dependencies

./scripts/build-wine.sh deps

# This installs via Homebrew: bison (≥3.0), mingw-w64, meson, pkg-config,

# freetype, gnutls, molten-vk, sdl2, flex, and other runtime libs.

# 4. Verify toolchain

which bison          # Must NOT be /usr/bin/bison (system bison is 2.3)
bison --version      # Must be ≥3.0
xcode-select --print-path
```bash

### 1.3 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify the branch and submodule state

git status
git submodule status   # if any submodules are referenced
```bash

### 1.4 CrossOver Installation

1. Download and install **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Verify the installed version:
   ```bash
   /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
   defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash
3. Confirm the Wine binary architecture (must be x86_64 under Rosetta):
   ```bash
   file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected: Mach-O 64-bit executable x86_64

```bash

### 1.5 Environment Variables

```bash

# Add to ~/.zshrc or ~/.bashrc as needed

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

---

## 2. Project Structure & Architecture

### 2.1 Top-Level Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # CI build pipeline
│       ├── nightly.yml               # Nightly build pipeline
│       └── update-wiki.yml           # Wiki documentation updater
├── docs/                             # User guides & engineering write-ups
│   ├── README.md                     # Docs index & conventions
│   ├── installation.md               # Full setup & deployment guide
│   ├── graphics-performance.md       # Graphics backend guidance
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── technical.md                  # Technical architecture overview
│   ├── performance.md                # Hardware specs & real-world FPS
│   ├── 00-EXECUTIVE-SUMMARY.md       # Pre-work summary (superseded)
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-performance-on-16gb-macs.md
│   └── references.md
├── patches/
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Our Rosetta 2 signal fixes
│   │   └── ...                       # signal_x86_64.c patch (NOP skip + priv instr)
│   └── stage2-dwproton/              # dw-proton anti-cheat port
│       └── ...                       # em-backports, int3 spoof, QPC timing
├── scripts/
│   ├── README.md                     # Every script documented
│   ├── build-wine.sh                 # Full build pipeline (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver
│   ├── create-bottle.sh              # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Launch helper with -force-d3d11
│   ├── 01-capture-failure.sh         # Debug log capture helper
│   └── ...
├── patcher-app/
│   └── README.md                     # FineWine Patcher.app (SwiftPM GUI)
├── CONTRIBUTING.md                   # Contribution guidelines
├── LICENSE                           # MIT (scripts/docs)
└── README.md                         # Project quick-start
```text

### 2.2 Architecture Overview

The project operates at three layers:

```text
┌─────────────────────────────────────────────────────────┐
│  Layer 3: User Interface                                 │
│  CrossOver_Endfield_Patch.app → Gryphline Launcher       │
│  → Endfield.exe (Unity IL2CPP, DirectX 11 → D3DMetal)   │
├─────────────────────────────────────────────────────────┤
│  Layer 2: Patched Wine Modules (swapped into CrossOver)  │
│  ┌──────────────────────────────────────────────────┐   │
│  │ ntdll.so    — Rosetta NOP-skip + privileged instr │   │
│  │ kernel32.dll — KiUser*Dispatcher int3 spoof       │   │
│  │ ntoskrnl.exe — 17 em-backported NT kernel funcs   │   │
│  └──────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────┤
│  Layer 1: CrossOver Foundation                          │
│  CrossOver 26.3 (Wine 11.0) + D3DMetal 3.0/4.0        │
│  + CXCompatDB + MoltenVK + DXMT + vkd3d                │
└─────────────────────────────────────────────────────────┘
```bash

### 2.3 The Two-Stage Problem

The project solved a **two-stage** blocker:

**Stage 1 — Protector Fault (macOS-specific):**
`EndfieldBase.dll` (VMProtect/TenProtect "tpshell") triggers execute-faults at constant address `0x6CD268` under Rosetta 2. Rosetta faults on plain `0F 1F` NOPs and mis-classifies `mov reg, cr3` as invalid opcode instead of `#GP`. Fixed in `patches/stage1-macos/` via two novel signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`.

**Stage 2 — Anti-Cheat (dw-proton port):**
ACE requires `ntoskrnl.exe` kernel functions and `KiUser*Dispatcher` hooking. Ported from Linux dw-proton in `patches/stage2-dwproton/`.

### 2.4 The Surgical Module Swap

Instead of replacing the entire CrossOver app, only **three modules** are swapped:

| Module | CrossOver Path | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries. The `ntdll.so` additionally receives an `LC_RPATH` injection (`@loader_path/../../../lib64`) so `cxcompatdb.so` can find `libgnutls.30.dylib` and enable D3DMetal.

---

## 3. Coding Standards & Guidelines

### 3.1 Patch Development

All patches are **Wine source modifications** applied via `git apply`. They follow these conventions:

- **Format:** Unified diff format (`git diff` / `git format-patch`), applied with `git apply`.
- **Location:** Patches live in `patches/stage1-macos/` (our Rosetta fixes) or `patches/stage2-dwproton/` (dw-proton ports).
- **Naming:** Descriptive filenames matching the source file and change, e.g. `0001-ntdll-Skip-0F-1F-NOPs-under-Rosetta.patch`.
- **Arch guards:** Any x86_64-specific code **must** be guarded by `#ifdef __x86_64__`. This is critical because the build is x86_64-under-Rosetta; a future native-arm64 CrossOver would not compile these guards.

### 3.2 C Code Style

Patches target Wine's C codebase. Follow Wine's existing conventions:

- **Indentation:** 4 spaces, no tabs.
- **Naming:** `snake_case` for functions and variables, `PREFIX_` for macros.
- **Comments:** Use Wine's `FIXME()`, `WARN()`, `ERR()`, `TRACE()` macros for diagnostics (not `printf`).
- **Headers:** Each patch file should include a header comment with author, date, and purpose.

Example patch header:
```c
/*
- Patch: Skip 0F 1F multi-byte NOPs under Rosetta 2
- Author: Endfield_FineWine contributors
- Date: 2026-07-14
 *
- Rosetta 2 erroneously raises EXC_BAD_INSTRUCTION on plain 0F 1F NOPs.
- VMProtect emits these pervasively (100k+ per launch). Decode the NOP
- length and advance RIP past it. Zero side effects — semantically exact.
 */
```python

### 3.3 Shell Script Conventions

Build and deployment scripts (`scripts/`) follow these rules:

- **Shebang:** `#!/usr/bin/env bash` (not `#!/bin/bash`).
- **Error handling:** `set -euo pipefail` at the top of every script.
- **Variables:** UPPER_SNAKE_CASE for env vars, lower_snake_case for locals.
- **Paths:** Use absolute paths or resolve relative to `SCRIPT_DIR`.
- **Logging:** Print progress to stderr; capture output to log files.

### 3.4 Python Scripts (CI/CD)

`.github/scripts/` contains Python utilities:

- **`generate-wiki.py`**: Generates wiki documentation from the `docs/` markdown files.
- **`generate-release-notes.py`**: Compiles release notes from commit history and milestone markers.

Follow standard Python conventions: PEP 8, type hints where practical, `#!/usr/bin/env python3` shebang.

### 3.5 Documentation Conventions

All docs use these inline tags:

- **`[confidence: high/medium/low]`** — on claims where certainty matters.
- **`⚠️ VERIFIER CAUTION`** — where adversarial fact-check downgraded or corrected the original finding. **Do not skip these.**
- **`⚠️ CORRECTION:`** — where a later pass fixed an earlier error.
- **`[confidence: high — CONFIRMED]`** — verified against primary sources.
- **`[confidence: medium — PLAUSIBLE]`** — reasonable but not confirmed.

Docs are numbered `00`–`09` (research phase) and `10`–`14` (implementation results). Unnumbered pages are user-facing guides.

---

## 4. Testing Procedures

> **Note:** This project has **no formal automated test suite** (`Has Tests: False`). Verification is performed through manual end-to-end testing on real hardware.

### 4.1 Manual Verification Checklist

After any change (patch, script, or configuration), verify:

```bash

# 1. Build succeeds

./scripts/build-wine.sh all

# 2. Swap into CrossOver

./scripts/swap-into-crossover.sh

# 3. Verify the patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 4. Launch the game and confirm:

# - EndfieldBase.dll loads without fault

# - ACE modules load (ACE-Base64.dll, ACE-Service64.exe)

# - No "driver error 13"

# - Login screen renders

# - D3DMetal backend is active (check log: "set_graphics_backend using d3dmetal")

```bash

### 4.2 Debug Log Capture

```bash

# Lightweight (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy — use for debugging)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom channels via --debugmsg

"$

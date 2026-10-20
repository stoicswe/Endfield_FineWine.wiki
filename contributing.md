# Endfield_FineWine Development Documentation

## Table of Contents

- [Project Overview](#project-overview)
- [Development Environment Setup](#development-environment-setup)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Build Process](#build-process)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#ci-cd-pipeline)
- [Debugging and Troubleshooting](#debugging-and-troubleshooting)
- [Release Process](#release-process)
- [Code Review Procedures](#code-review-procedures)
- [Contribution Guidelines](#contribution-guidelines)
- [Development Tools and Links](#development-tools-and-links)
- [License](#license)

---

## Project Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides compatibility patches for CrossOver's Wine build, deployment scripts, and documentation to bring the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering pipeline to a near-native macOS experience.

### Key Facts

| Property | Value |
|----------|-------|
| **Repository** | https://github.com/stoicswe/Endfield_FineWine |
| **Primary Language** | Python (CI/scripts), Shell (build/deploy), Swift (Patcher GUI) |
| **Target Platform** | Apple Silicon (M-series), macOS 15+ |
| **Tested CrossOver** | 26.3 (Wine 11.0 ABI) |
| **Tests** | Yes (`tests/test-msync-waitall.py`) |
| **CI/CD** | Yes (build, nightly, wiki generation workflows) |
| **License** | MIT (scripts/docs), LGPL-2.1-or-later (Wine patches) |

> ⚠️ **Ethics & Scope:** This project does **not** bypass anti-cheat, modify game logic, or circumvent DRM. It adjusts the CrossOver/Wine environment so Endfield's anti-cheat services can run uninterrupted. Users must supply their own licensed copies of CrossOver, Apple's Game Porting Toolkit (GPTK), and the game. Running in an unsupported configuration may violate the game's Terms of Service.

---

## Development Environment Setup

### Hardware Requirements

- **Mac:** Apple Silicon (M-series). Intel is **not supported**.
- **Disk:** ~5 GB for the build tree.
- **Memory:** 16 GB unified memory minimum; 24 GB+ recommended for development.

### Software Requirements

| Tool | Version | Installation |
|------|---------|--------------|
| macOS | 15 (Sequoia) or newer | System update |
| Rosetta 2 | Required | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver | 26.3 (licensed) | https://www.codeweavers.com/crossover |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | Latest | https://brew.sh |
| bison | ≥ 3.0 | `brew install bison` (must precede `/usr/bin/bison` on PATH) |
| mingw-w64 | Latest | `brew install mingw-w64` |
| meson | Latest | `brew install meson` |
| pkg-config | Latest | `brew install pkg-config` |

> **Important:** Homebrew's `bison` must be version 3.0+ and appear **before** macOS system bison (2.3) on your PATH, or `configure` will fail with "Your bison version is too old."

### Initial Setup

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode CLT

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# Verify bison priority

which bison   # must NOT be /usr/bin/bison
bison --version   # must be ≥ 3.0

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```text

---

## Project Structure

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine CI build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki auto-update
├── docs/                             # Engineering write-ups & user guides
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── project-information/          # Research-phase archive (00-15)
├── patches/
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Novel Rosetta 2 signal fixes
│   └── stage2-dwproton/              # dw-proton ACE backports
├── scripts/
│   ├── build-wine.sh                 # Build patched Wine (deps, fetch, apply, configure, build)
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh              # Create game bottle (Win11 64-bit, D3DMetal, MSync)
│   ├── launch-endfield.sh            # Launch game directly with debug logging
│   ├── make-launcher-app.sh          # Create double-clickable launcher alias
│   ├── 01-capture-failure.sh         # Failure log capture helper
│   ├── build-moltenvk.sh             # Build MoltenVK (experimental Vulkan path)
│   ├── package.sh                    # Package patched modules
│   └── apply-modules.sh              # Apply modules to CrossOver copy
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   └── ContentView.swift
│   └── Tests/FineWinePatcherTests/
│       └── ModChainTests.swift
├── tests/
│   └── test-msync-waitall.py         # MSync wait-all test
├── LICENSE                           # MIT (scripts & docs)
├── README.md                         # Quick start & project overview
└── CONTRIBUTING.md                   # Contribution guidelines
```text

---

## Architecture

Endfield_FineWine uses a **surgical module swap** architecture rather than replacing the entire CrossOver application. A minimal 64-bit-only Wine is built, and only three core modules are swapped into a licensed CrossOver 26.3 copy.

### Module Swap Architecture

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### Key Technical Components

#### 1. Rosetta 2 Signal Handling Fixes (`signal_x86_64.c`)

Two novel fixes in Wine's x86_64 Unix signal handler:

- **Bug 1: Multi-byte NOP (`0F 1F`) fault** — VMProtect emits `0F 1F` NOPs pervasively. Rosetta 2 erroneously raises illegal-instruction faults on them. The fix decodes the instruction length and advances `RIP` past the NOP.
- **Bug 2: Privileged instruction misclassification (`mov cr3`)** — ACE's driver reads `CR3` as an anti-VM probe. Rosetta generates an invalid-opcode fault instead of `#GP`. The fix inspects the opcode and delivers `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

#### 2. Anti-Cheat Port (from dw-proton / Dawn Winery)

- **17 `ntoskrnl.exe` backports:** Guarded mutex primitives, process/session metadata, token security, bug check callbacks, memory/thread tracking.
- **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** Satisfies tpshell hooks without exposing real dispatcher addresses.
- **`NtDelayExecution` via QPC (`ntdll.so`):** High-resolution timing loops to avoid anti-cheat timeouts.

#### 3. Dynamic Linker `LC_RPATH` Correction

CrossOver's `ntdll.so` loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The minimal Wine build lacks the custom rpath, causing silent fallback to WineD3D and error `80004005`. Scripts inject `@loader_path/../../../lib64` into `ntdll.so` via `install_name_tool`.

#### 4. Graphics Pipeline

Recommended configuration:
- **CrossOver Backend:** `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch Flag:** `-force-d3d11`
- **GPTK4:** Optional, highly recommended for performance
- **Upscaling:** TAAU or FSR3 on stock DXMT; DLSS via MetalFX with NGX fix

---

## Coding Standards and Guidelines

### Language-Specific Standards

#### Python (`.github/scripts/`)

- Follow PEP 8 style guidelines
- Use type hints where practical
- Include docstrings for all public functions
- Scripts are executed in CI workflows; ensure they fail fast on errors

#### Shell (`scripts/`)

- Use `#!/usr/bin/env bash` shebang
- Set `set -euo pipefail` for error handling
- Quote all variable expansions
- Provide clear usage messages and error output
- Support environment variable overrides for CI (e.g., `MOD_CHAIN`, `SKIP_APP_PATCH`)

#### Swift (`patcher-app/`)

- Follow Swift API Design Guidelines
- Use Swift Package Manager (SwiftPM)
- Maintain test coverage for core logic (`ModChainTests.swift`)
- Never bundle CrossOver DLLs in the patcher payload (licensing constraint)

### Documentation Standards

- All technical claims tagged with confidence: `[confidence: high/medium/low]`
- macOS-specific unknowns explicitly called out
- Primary evidence prioritized over inference (Linux/Proton → macOS portability is the central risk)
- Use `⚠️ VERIFIER CAUTION` for corrected or refuted findings

### Licensing Guardrails

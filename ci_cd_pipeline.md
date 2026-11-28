# Endfield_FineWine Development Documentation

> **Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The repository contains two projects: **FineWine** (a standalone menu bar app with its own Wine runtime) and **FineWine Patcher** (an app that patches a licensed copy of CrossOver 26.3).
>
> This documentation is for **developers and contributors** working on the repository. For end-user installation and gameplay instructions, see the [README](../README.md) and [User Guides](docs/installation.md).

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build Process](#build-process)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#ci-cd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Release Process](#release-process)
10. [Code Review Procedures](#code-review-procedures)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools & Links](#development-tools--links)
13. [Appendix: Key References](#appendix-key-references)

---

## Project Overview

### Scope

Endfield_FineWine is compatibility work in the same category as Valve's Proton on Linux. It does **not**:

- Bypass anti-cheat; it changes the Wine environment so the game's own anti-cheat services (ACE) run uninterrupted.
- Provide in-game advantage or modify game logic.
- Circumvent DRM.
- Redistribute CrossOver, Apple's Game Porting Toolkit, or the game itself.

### Two Sub-Projects

| Project | Description | Needs CrossOver | Needs Rosetta 2 | macOS | State |
|---------|-------------|-----------------|-----------------|-------|-------|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (native ARM64 Wine, FEX, DXMT, MoltenVK) | No | No | 26+ | Beta |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 copy so ACE and game protection run on macOS | Yes (26.3 or ARM preview) | Yes (x64 variant) | 15+ | Established |

### Key Technical Decisions

- **Architecture:** x86_64 Wine running under Rosetta 2 on Apple Silicon. The dw-proton int3 dispatcher spoof is `#ifdef __x86_64__`-guarded and only compiles into an x86_64 build.
- **Module Swap:** Only three core modules are swapped into CrossOver: `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe`. All other libraries remain stock CodeWeavers binaries.
- **Rosetta 2 Fixes:** Two novel signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:
  1. Skip multi-byte `0F 1F` NOPs that Rosetta incorrectly faults on.
  2. Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions (e.g. `mov rbx, cr3`) instead of `EXCEPTION_ILLEGAL_INSTRUCTION`.
- **LC_RPATH:** `ntdll.so` is patched with `@loader_path/../../../lib64` so `cxcompatdb.so` can load `libgnutls.30.dylib` and initialize D3DMetal correctly.

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| Mac | Apple Silicon (M-series). Intel is **not supported**. |
| RAM | 16 GB minimum; 24 GB+ recommended. |
| Storage | ~5 GB free for the build tree. |
| Cooling | Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini). MacBook Air is **not recommended** due to thermal throttling. |

### Software Requirements

| Component | Requirement | Install Command |
|-----------|-------------|-----------------|
| macOS | 15 (Sequoia) or newer; tested on 26.5 and 27.0 | — |
| Rosetta 2 | Required | `softwareupdate --install-rosetta --agree-to-license` |
| Xcode Command Line Tools | Required | `xcode-select --install` |
| Homebrew | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| CrossOver | **26.3** specifically (licensed) | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Git | Latest | `brew install git` |

### Initial Setup

```bash

# 1. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Install Rosetta 2 (required for x86_64 Wine under Rosetta)

softwareupdate --install-rosetta --agree-to-license

# 3. Install Xcode Command Line Tools

xcode-select --install

# 4. Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 5. Verify the environment

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```bash

### Build Dependencies

The build script installs most dependencies automatically, but you can pre-install them:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system `bison` (2.3) on `PATH`. Verify with `which bison` — it must not return `/usr/bin/bison`.

---

## Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # GitHub Actions helper scripts (Python)
│   └── workflows/            # CI/CD workflows (build.yml, nightly.yml, update-wiki.yml)
├── docs/                     # User-facing documentation
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── graphics-performance.md
│   ├── performance.md
│   └── project-information/  # Engineering write-ups (00-35)
├── finewine-app/             # FineWine standalone app (Swift)
├── patcher-app/              # FineWine Patcher.app GUI (SwiftPM)
├── patches/                  # Wine patch inventory
│   ├── x64/
│   │   ├── stage1-macos/     # Rosetta 2 signal fixes
│   │   └── stage2-dwproton/  # dw-proton ACE patches
│   └── ARM/                  # CrossOver ARM patches
├── scripts/                  # Build, deploy, and test scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── 01-capture-failure.sh
│   ├── notproton-register.sh
│   └── lib/                  # Shared script libraries
├── tests/                    # Test suite
│   ├── test-msync-waitall.py
│   └── runtime/              # Runtime tests (C, Python)
├── runtime-extras/           # Runtime extras (steam bridge, etc.)
├── CONTRIBUTING.md
└── README.md
```python

### Architecture Diagram

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 (-force-d3d11)| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
    
    subgraph "Module Swap (3 files)"
        NTDLL["lib/wine/x86_64-unix/ntdll.so"]
        K32["lib/wine/x86_64-windows/kernel32.dll"]
        NTOS["lib/wine/x86_64-windows/ntoskrnl.exe"]
    end
    
    NTDLL -->|Rosetta fixes + NtDelayExecution QPC| Game
    K32 -->|int3 stub spoof| Game
    NTOS -->|ACE kernel API stubs| Game
```bash

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `scripts/` | Shell scripts for building Wine, swapping modules, creating bottles, launching, and capturing failures. |
| `patches/x64/stage1-macos/` | Novel Rosetta 2 signal-handling fixes (project-specific). |
| `patches/x64/stage2-dwproton/` | Ported dw-proton ACE patches (ntoskrnl backports, int3 spoof, NtDelayExecution QPC). |
| `patches/ARM/` | CrossOver ARM Wine 11.21 patches. |
| `tests/` | Python and C tests for runtime validation. |
| `finewine-app/` | Standalone FineWine app source (Swift). |
| `patcher-app/` | FineWine Patcher GUI source (SwiftPM). |
| `docs/project-information/` | Engineering write-ups numbered 00–35 in order of work performed. |

---

## Coding Standards & Guidelines

### Language-Specific Standards

#### Shell Scripts (`scripts/`)

- Use `#!/usr/bin/env bash` shebang.
- Quote all variable expansions: `"$VAR"`.
- Use `set -euo pipefail` where appropriate for safety.
- Prefer `mktemp -d` for temporary directories; clean up in traps.
- Log to stderr; keep stdout clean for machine parsing.
- Scripts must be executable: `chmod +x scripts/*.sh`.

#### Python (`.github/scripts/`, `tests/`)

- Follow [PEP 8](https://pep8.org/).
- Use type hints where practical.
- Document functions with docstrings.
- Scripts in `.github/scripts/` support GitHub Actions workflows (issue version dropdowns, validation, Discord announcements).

#### C (Wine patches in `patches/`)

- Follow Wine coding style (K&R braces, 8-space tabs, 80-column limit where possible).
- Architecture guards: `#ifdef __x86_64__` for x86_64-specific code.
- Comment non-obvious workarounds, especially ACE/tpshell-related hacks.
- All patches must apply cleanly with `git apply`.

#### Swift (`finewine-app/`, `patcher-app/`)

- Follow Swift API Design Guidelines.
- Use `let` by default; `var` only when mutation is required.
- Document public APIs with doc comments.
- Match the app's existing error-handling patterns (`Result`, `throw`).

### Commit Message Convention

```json
<type>: <short summary>

<body>

Fixes #<issue>
```html

Types: `feat`, `fix`, `docs`, `build`, `ci`, `test`, `refactor`, `perf`, `chore`.

Example:
```text
fix: add 0F 1F NOP skip to Rosetta signal handler

VMProtect emits multi-byte 0F 1F NOPs pervasively. Rosetta 2 faults on
them, causing a collided-unwind loop and stack overflow before ACE loads.

Fixes #128
```text

### Patch Submission

- Patches live in `patches/x64/stage1-macos/` (project-specific) or `patches/x64/stage2-dwproton/` (ported from dw-proton).
- Each patch must have a clear purpose and origin documented in `patches/README.md`.
- Test patches against a clean CrossOver 26.3 Wine 11.0 tree before submitting.

---

## Build Process

### Building the Patched Wine

The recommended one-shot build:

```bash
./scripts/build-wine.sh all
```bash

Or step-by-step for debugging:

```bash
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB

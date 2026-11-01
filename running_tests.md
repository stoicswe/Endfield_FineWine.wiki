# Endfield_FineWine — Development Documentation

> **Endfield_FineWine** — Compatibility patches and tooling to run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Coding Standards and Guidelines](#4-coding-standards-and-guidelines)
5. [Build Process](#5-build-process)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-ci-cd-pipeline)
8. [Debugging and Troubleshooting](#8-debugging-and-troubleshooting)
9. [Release Process](#9-release-process)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Contribution Guidelines](#11-contribution-guidelines)
12. [Development Tools and Links](#12-development-tools-and-links)
13. [Appendix: Key Technical Details](#13-appendix-key-technical-details)

---

## 1. Project Overview

### Purpose

Endfield_FineWine provides **patches to CrossOver's Wine** (LGPL), plus **scripts and documentation** to build and deploy them, enabling **Arknights: Endfield** to run on Apple Silicon Macs. The project addresses three independent blocking layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### What This Project Is

- A set of **patches** to CrossOver's Wine, plus **scripts** and **documentation** to build and deploy them.
- Compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention.

### What This Project Is NOT

- Does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.
- Does **not** bypass anti-cheat; it adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### License

| Component | License |
|-----------|---------|
| Original project tooling, scripts, documentation, patcher UI | [GNU GPL-3.0-or-later](LICENSE) |
| Patches (`patches/`) — modifications to Wine | **LGPL-2.1-or-later** (Wine's license) |
| `stage2-dwproton/` patches | Retain upstream dw-proton (Dawn Winery) authors' rights |
| Built artifacts (FineWine Patcher.app) | Patched Wine modules (LGPL-2.1-or-later) + MoltenVK (Apache-2.0) |

> You must bring your own licensed copies of CrossOver, Apple's GPTK (optional), and the game.

---

## 2. Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Software Dependencies

| Tool | Purpose | Install Command |
|------|---------|-----------------|
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) | Download from vendor |
| **Xcode Command Line Tools** | Build toolchain | `xcode-select --install` |
| **Homebrew** | Package manager (Apple Silicon, `/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **bison** | Parser generator (≥3.0 required) | `brew install bison` |
| **mingw-w64** | Windows cross-compilation | `brew install mingw-w64` |
| **meson** | Build system | `brew install meson` |
| **pkg-config** | Library configuration | `brew install pkg-config` |

> **Important:** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old." Verify with `which bison` — it must NOT be `/usr/bin/bison`.

### Initial Setup

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config

# 5. Verify bison priority

which bison  # should NOT return /usr/bin/bison

# 6. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### CrossOver Acquisition

You need a licensed **CrossOver 26.3** installation. The swapped modules must match the build's Wine 11.0 ABI.

```bash

# Verify installed CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Verify Wine architecture (must be x86_64 for Rosetta 2)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```text

---

## 3. Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── generate-release-notes.py
│   │   └── check-telemetry-privacy.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── build/
│   ├── wine-src/          # Patched Wine source tree
│   ├── wine-build64/      # Build output
│   └── *.log              # Step logs
├── docs/
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   └── ...
├── patches/
│   ├── stage1-macos/      # Novel Rosetta 2 signal fixes
│   ├── stage2-dwproton/   # dw-proton ACE backports
│   └── README.md          # Patch inventory + licensing
├── patcher-app/
│   ├── README.md
│   └── ...                # FineWine Patcher.app GUI (SwiftPM)
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```python

### Python Scripts (CI/CD Tooling)

| Script | Purpose |
|--------|---------|
| `.github/scripts/generate-wiki.py` | Generates wiki documentation from markdown |
| `.github/scripts/announce-discord-release.py` | Announces releases to Discord |
| `.github/scripts/validate-issue-version.py` | Validates issue version fields |
| `.github/scripts/post-bluesky-thread.py` | Posts release threads to Bluesky |
| `.github/scripts/update-issue-version-dropdowns.py` | Updates issue version dropdowns |
| `.github/scripts/generate-release-notes.py` | Generates release notes |
| `.github/scripts/check-telemetry-privacy.py` | Validates telemetry privacy compliance |
| `patcher-app/scripts/check-telemetry-privacy.py` | Patcher-app telemetry privacy check |

### Technical Architecture

#### Core Fixes (Two Novel Rosetta 2 Bug Fixes)

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

| Bug | Problem | Fix |
|-----|---------|-----|
| **Multi-byte NOP (`0F 1F`)** | VMProtect emits `0F 1F` NOPs; Rosetta 2 erroneously raises illegal-instruction faults, causing infinite SEH recursive fault loops | Decode instruction length (modrm, SIB, displacement) and increment `RIP` past the instruction |
| **Privileged instruction (`mov cr3`)** | ACE driver reads `CR3` as anti-VM probe; Rosetta generates invalid opcode instead of `#GP`, producing wrong exception code | Inspect faulting opcode with `is_privileged_instr()`; deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior |

#### Anti-Cheat Port (from Linux dw-proton)

| Component | Purpose |
|-----------|---------|
| `ntoskrnl.exe` backports (17 kernel routines) | ACE communicates with its Windows kernel driver expecting standard NT kernel exports |
| `KiUser*Dispatcher` int3 spoof (`kernel32.dll`) | tpshell hooks `KiUserApcDispatcher`/`KiUserCallbackDispatcher`; spoof returns `int3` stub |
| `NtDelayExecution` QPC timing (`ntdll.so`) | ACE timing checks sensitive to sleep granularity; replaces relative waits with QPC spin loops |

#### Surgical Module Swap

Instead of replacing the entire CrossOver app, only **three core modules** are swapped:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### LC_RPATH Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The minimal Wine build must bake `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

---

## 4. Coding Standards and Guidelines

### General Principles

- **Minimal surface area:** Build a minimal 64-bit-only Wine; swap only patched modules into CrossOver.
- **No `cx-llvm` / `win32on64` needed:** Endfield is 64-bit only; use the standard toolchain.
- **Auditable deployment:** All changes must be scriptable and reviewable.
- **License compliance:** Wine patches remain LGPL-2.1-or-later; tooling is GPL-3.0-or-later.

### Python Script Standards

All `.github/scripts/` Python files must:

1. Include a module docstring describing purpose.
2. Use type hints where practical.
3. Handle errors gracefully with descriptive messages.
4. Respect `NO_UI=1` for non-interactive/CI execution.
5. Write full output to `build/<step>.log` in addition to terminal output.

### Shell Script Standards

All `scripts/*.sh` files must:

1. Use `set -euo pipefail` where appropriate.
2. Support `NO_UI=1` to force plain log output instead of terminal UI.
3. Render a live dashboard in the terminal (step checklist, progress bars, scrolling log tail).
4. Write full output of every step to `build/<step>.log`.
5. Be idempotent where possible (e.g., `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings).

### Patch Standards

Patches in `patches/` must:

1. Apply cleanly with `git apply`.
2. Include comments explaining purpose and origin.
3. Preserve upstream authors' rights for dw-proton-derived patches.
4. Be organized by stage:
  - `stage1-macos/` — Novel Rosetta 2 fixes
  - `stage2-dwproton/` — dw-proton ACE backports

### Documentation Standards

- All user-facing docs live in `docs/`.
- Engineering write-ups live in `docs/project-information/`.
- Confidence tags: `[confidence: high/medium/low]` on claims where it matters.
- `⚠️ VERIFIER CAUTION` marks places where fact-checking downgraded or corrected findings.

---

## 5. Build Process

### Build Script: `scripts/build-wine.sh`

The build renders a live dashboard in the terminal. Piped output / CI gets the plain log. Set `NO_UI=1` to force plain log.

#### One-Shot Build

```bash
./scripts/build-wine.sh all

# deps -> fetch -> apply -> configure -> build (~20-60 min)

```bash

#### Step-by-Step

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3

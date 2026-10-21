# Endfield_FineWine — Development Documentation

**Arknights: Endfield on Apple Silicon macOS via custom-patched CrossOver Wine**

This document is the technical reference for contributors, maintainers, and CI operators working on the `Endfield_FineWine` repository. It covers environment setup, project architecture, coding standards, build and release processes, testing, CI/CD, debugging, and contribution procedures.

> **Scope & ethics:** This project provides compatibility patches for CrossOver's Wine build (LGPL-2.1-or-later), plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or Arknights: Endfield — you bring your own licensed copies of each. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 1. Overview

### What this project does

`Endfield_FineWine` patches CrossOver's Wine so that **Arknights: Endfield** can run on Apple Silicon Macs. The game was previously rated *"Installs, Will Not Run"* by CodeWeavers. The repository provides:

- **Two novel Rosetta 2 signal-handling fixes** in `dlls/ntdll/unix/signal_x86_64.c`:
  1. Skip multi-byte `0F 1F` NOP faults emitted by VMProtect/TenProtect.
  2. Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged `mov cr3` probes used by the ACE anti-cheat driver.
- **A port of the Linux dw-proton ACE patches**: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofing, and `NtDelayExecution` QPC timing loops.
- **Surgical module swap**: only three Wine modules are swapped into a copy of CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), with an injected `@loader_path/../../../lib64` rpath so D3DMetal loads correctly.
- **Build, deploy, bottle, and launch scripts** plus a Swift-based GUI patcher (`FineWine Patcher.app`).

### License summary

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | MIT | |
| Patches (`patches/`) | LGPL-2.1-or-later | Modifications to Wine; cannot be relicensed as MIT |
| `stage2-dwproton/` patches | Upstream dw-proton rights | Retain original authors' rights |
| Patcher app payload (patched Wine modules) | LGPL-2.1-or-later | See `patcher-app/README.md` for source offer |
| MoltenVK (bundled in patcher app) | Apache-2.0 | |

---

## 2. Development Environment Setup

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon (M-series). Intel is **not supported**. |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10–60 min depending on hardware |

### Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Install build dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Runtime libs (as needed)

brew install freetype gnutls molten-vk sdl2

# Verify bison is ≥ 3.0 and ahead of macOS system bison (2.3) on PATH

which bison   # must NOT be /usr/bin/bison
bison --version
```yaml

> **Note:** The `#1` documented build failure is an outdated `bison`. Homebrew's `bison` must be first on `PATH`, or configure fails with *"Your bison version is too old"* — often after a multi-hour build.

### Environment variables

No project-specific environment variables are required to clone and build, but the following are used during development:

| Variable | Purpose |
|----------|---------|
| `CX_LOG` | Path for CrossOver's wrapper log (e.g. `~/endfield-debug/<ts>/cxlog.txt`) |
| `DEBUG` | `light` (Wine errors only) or `1` (full CrossOver log) for `launch-endfield.sh` |
| `GPTK_DIR` | Path to mounted GPTK4 `redist/lib/external` for optional D3DMetal 4 upgrade |
| `MOD_CHAIN` | `1` to opt into the optional EFMI mod-chain step in `swap-into-crossover.sh` |
| `WINEMSYNC` | `1` to enable MSync in the bottle |

### Verify the setup

```bash

# Confirm Rosetta 2 is installed

pgrep oahd >/dev/null && echo "Rosetta 2 running" || echo "Rosetta 2 not running"

# Confirm CrossOver 26.3 is installed

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Confirm the bundled Wine is x86_64 (required for the __x86_64__ int3 hack)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```text

---

## 3. Project Structure & Architecture

### Directory tree

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # Python automation scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/
│   ├── stage1-macos/               # Novel Rosetta 2 signal fixes (this project)
│   └── stage2-dwproton/            # dw-proton ACE backports (upstream rights)
│       └── ace-core/               # ACE-CORE regression fixes
├── scripts/
│   ├── build-wine.sh               # deps → fetch → apply → configure → build
│   ├── swap-into-crossover.sh      # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh            # Create the "Arknights Endfield" bottle
│   ├── launch-endfield.sh          # Launch the game with debug logging
│   ├── 01-capture-failure.sh       # Failure-capture helper
│   ├── build-moltenvk.sh           # Build patched MoltenVK
│   ├── package.sh                  # Package modules
│   └── apply-modules.sh            # Apply modules to CrossOver copy
├── patcher-app/                    # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   └── ModChain.swift
│   └── Tests/FineWinePatcherTests/
│       └── ModChainTests.swift
├── tests/
│   └── test-msync-waitall.py       # MSync wait-all test
├── docs/                           # User and engineering guides
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── graphics-performance.md
│   ├── technical.md
│   └── ...
└── README.md
```text

### Architecture overview

The solution combines four layers:

```javascript
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ├─► VMProtect/TenProtect protector
    │     └─► Rosetta Fix 1: 0F 1F NOP skip (signal_x86_64.c)
    │
    ├─► ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)
    │     ├─► Rosetta Fix 2: mov cr3 → EXCEPTION_PRIV_INSTRUCTION
    │     ├─► kernel32.dll: KiUser*Dispatcher int3 spoof
    │     ├─► ntoskrnl.exe: 17 backported NT kernel functions
    │     └─► ntdll.so: NtDelayExecution QPC timing
    │
    └─► Unity Engine Renderer
          └─► DXMT / D3DMetal → Apple Silicon GPU (Metal)
```javascript

### Surgical module swap

Only three modules are replaced in a copy of CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### LC_RPATH dependency

CrossOver's `ntdll.so` loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The minimal Wine build must have `@loader_path/../../../lib64` baked into `ntdll.so`'s `LC_RPATH` via `install_name_tool`, otherwise D3DMetal initialization fails with error `80004005`.

---

## 4. Coding Standards & Guidelines

### Python scripts (`.github/scripts/`)

- Follow [PEP 8](https://pep8.org/) with 4-space indentation.
- Use type hints where practical.
- Include docstrings for all public functions.
- Scripts must be executable and run under Python 3.
- Example:

```python
def generate_release_notes(version: str, changelog_path: str) -> str:
    """Generate markdown release notes for the given version."""
    ...
```python

### Shell scripts (`scripts/`)

- Use `#!/usr/bin/env bash` shebang.
- Set `set -euo pipefail` at the top of every script.
- Quote all variable expansions.
- Use lowercase variable names for internal script variables; UPPER_CASE for environment overrides.
- Provide `--help` or usage output when invoked with no arguments or `--help`.
- Example:

```bash

# !/usr/bin/env bash

set -euo pipefail

usage() {
    echo "Usage: $0 {deps|fetch|apply|configure|build|all}"
    exit 1
}

[[ $# -eq 1 ]] || usage
```python

### C / Wine patches (`patches/`)

- Follow Wine coding style (see Wine's `README` and `STYLE` guidelines).
- Patches must apply cleanly with `git apply`.
- Each patch should address a single logical change.
- Include a descriptive commit message and `Signed-off-by` where appropriate.
- Arch guards (`#ifdef __x86_64__`) are required for x86_64-specific code (e.g. the int3 stub).

### Swift (`patcher-app/`)

- Follow Swift API Design Guidelines.
- Use `final class` where inheritance is not intended.
- Prefer value types (`struct`, `enum`) for data models.
- Error handling via custom `PatchError` enum with actionable messages.
- Verify with `swift test` before committing.

### Commit message conventions

```html
<type>: <short summary>

<optional body>

Signed-off-by: Name <email>
```html

Types: `feat`, `fix`, `docs`, `build`, `ci`, `test`, `refactor`, `chore`.

Example:
```html
fix: add 0F 1F NOP skip to Rosetta signal handler

VMProtect emits multi-byte 0F 1F NOPs that Rosetta 2 faults on.
Decode the instruction length and advance RIP past the NOP.

Signed-off-by: Contributor <contributor@example.com>
```html

### Documentation standards

- All user-facing changes must update `docs/` and/or `README.md`.
- Engineering research lives in `docs/project-information/`.
- Confidence tags: `[confidence: high/medium/low]` on claims where evidence varies.
- Use `⚠️ VERIFIER CAUTION` for corrected or refuted findings.

---

## 5. Build Process

### One-shot build

```bash
./scripts/build-wine.sh all

# Endfield_FineWine — Development Documentation

> **Arknights: Endfield on Apple Silicon** — A compatibility project that patches CrossOver's Wine to run Arknights: Endfield on macOS Apple Silicon. This documentation is for **developers and contributors** working on the patcher tooling, build scripts, Wine patches, and CI/CD infrastructure.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Architecture](#architecture)
5. [Coding Standards & Guidelines](#coding-standards--guidelines)
6. [Build Process](#build-process)
7. [Testing Procedures](#testing-procedures)
8. [CI/CD Pipeline](#ci-cd-pipeline)
9. [Release Process](#release-process)
10. [Debugging & Troubleshooting](#debugging--troubleshooting)
11. [Code Review Procedures](#code-review-procedures)
12. [Contributing](#contributing)
13. [Development Tools & Links](#development-tools--links)
14. [License](#license)

---

## Project Overview

Endfield_FineWine provides compatibility patches and automation tooling to run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. The project does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself — users bring their own licensed copies.

### Scope

- **Patches:** Modifications to Wine (LGPL-2.1-or-later), including Rosetta 2 signal-handling fixes and dw-proton anti-cheat backports.
- **Tooling:** Build, swap, bottle creation, and launcher scripts (GPL-3.0-or-later).
- **Patcher App:** A SwiftPM GUI application (`FineWine Patcher.app`) that automates deployment.
- **CI/CD:** GitHub Actions workflows for Wine builds, nightly builds, and wiki generation.

### What This Is Not

- Not a bypass of anti-cheat; it adjusts the CrossOver environment so ACE services run uninterrupted.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- Not a redistribution of proprietary software.

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` | Required for clang, git, make |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon path: `/opt/homebrew` |
| **Disk / time** | ~5 GB for build tree | Build ~10–60 min on M4; 1.5–2.5 h cold on 3-vCPU CI runner |

### Install Dependencies

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode CLT

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system `bison` (2.3) on `PATH`, or `configure` will fail. Verify with `which bison` — it must not be `/usr/bin/bison`.

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Verify Environment

```bash

# Check architecture

uname -m          # Should be arm64
sysctl -n machdep.cpu.brand_string

# Check Rosetta 2

pgrep oahd        # Should return a PID if Rosetta is running

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Should report 26.3

```text

---

## Project Structure

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/
│   ├── README.md
│   ├── x64/
│   │   ├── stage1-macos/          # Novel Rosetta 2 signal fixes
│   │   ├── stage2-dwproton/       # dw-proton ACE backports
│   │   └── ace-core/              # ACE-CORE driver regression fixes
│   └── ARM/
│       └── stage1-macos/
├── patcher-app/
│   ├── README.md
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   ├── Tests/
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   ├── build-app.sh
│   └── package.sh
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   ├── apply-modules.sh
│   ├── package.sh
│   └── lib/
│       └── menu-helper.sh
├── tests/
│   └── test-msync-waitall.py
├── docs/
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── notproton.md
│   └── project-information/
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```text

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `patches/x64/stage1-macos/` | Novel Rosetta 2 signal-handling fixes (`signal_x86_64.c`) |
| `patches/x64/stage2-dwproton/` | dw-proton ACE anti-cheat backports (`ntoskrnl.exe`, `kernel32.dll`, `ntdll.so`) |
| `patches/x64/ace-core/` | ACE-CORE driver regression fixes (Oct 2026) |
| `scripts/build-wine.sh` | Builds patched Wine from CrossOver source |
| `scripts/swap-into-crossover.sh` | Deploys patched modules into a CrossOver copy |
| `scripts/create-bottle.sh` | Creates and configures the game bottle |
| `patcher-app/` | SwiftPM GUI application for end-user deployment |
| `.github/scripts/` | Automation scripts for releases, wiki, and issue management |
| `tests/` | Python test suite |

---

## Architecture

### High-Level Architecture

Endfield_FineWine follows a **surgical module swap** architecture. Instead of replacing the entire CrossOver application, only three core Wine modules are patched and swapped into a copy of CrossOver:

```text
┌─────────────────────────────────────────────────────────────┐
│  Arknights: Endfield (Unity IL2CPP, x86_64 under Rosetta 2) │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Patched Wine Modules (swapped into CrossOver copy)         │
│  ├─ ntdll.so        → Rosetta 2 signal fixes + QPC timing   │
│  ├─ kernel32.dll    → KiUser*Dispatcher int3 spoof          │
│  └─ ntoskrnl.exe    → 17 NT kernel function backports       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Stock CrossOver Components (unchanged)                     │
│  ├─ D3DMetal / DXMT / DXVK graphics backends                │
│  ├─ cxcompatdb.so (per-process backend selector)            │
│  ├─ Fonts, TLS, audio, window management                    │
│  └─ GPTK4 / D3DMetal 4 (optional, user-supplied)            │
└─────────────────────────────────────────────────────────────┘
```sql

### Key Technical Components

#### 1. Rosetta 2 Signal Fixes (`signal_x86_64.c`)

Two novel fixes in Wine's x86_64 Unix signal handler:

- **Bug 1 — Multi-byte NOP (`0F 1F`):** VMProtect emits `0F 1F` NOPs pervasively. Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on some forms. The fix decodes the instruction length and advances `RIP` past it.
- **Bug 2 — Privileged instruction (`mov cr3`):** ACE's driver reads `CR3` as an anti-VM probe. Rosetta generates an invalid-opcode fault instead of `#GP`. The fix calls `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION`.

#### 2. Anti-Cheat Port (dw-proton)

Ported from Linux dw-proton (Dawn Winery):

- **17 `ntoskrnl.exe` backports:** Guarded mutex primitives, process/session metadata, token/security functions, bug check callbacks, memory/thread tracking.
- **`KiUser*Dispatcher` int3 spoof:** Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return `int3` stubs, defeating tpshell's dispatcher hooks.
- **`NtDelayExecution` via QPC:** Replaces relative waits with high-resolution QueryPerformanceCounter spin loops for timing-sensitive ACE checks.

#### 3. Module Swap & `LC_RPATH`

Only three modules are swapped. `ntdll.so` requires `@loader_path/../../../lib64` rpath injected via `install_name_tool` so `cxcompatdb.so` can load `libgnutls.30.dylib` and initialize D3DMetal correctly.

#### 4. Graphics Pipeline

| Backend | Flag | Rendering | Performance | Notes |
|---------|------|-----------|-------------|-------|
| DXMT | `-force-d3d11` | Full 3D | ⭐ Best | Recommended; ~8–12 GB RAM |
| D3DMetal | `-force-metal` | Full 3D | 🔶 Slower | Works but lower FPS |
| DXVK | `-force-d3d11` | Partial | 🔴 Slow | Shader compilation stutter |
| DirectX 12 | N/A | Broken | N/A | White screen |

---

## Coding Standards & Guidelines

### Python Scripts

The project contains Python scripts in two locations:

- `patcher-app/scripts/` — Patcher application helper scripts
- `.github/scripts/` — CI/CD and repository automation scripts

#### Style

- Follow [PEP 8](https://pep8.org/) with 4-space indentation.
- Use type hints where practical.
- Include docstrings for all public functions and classes.
- Use `pathlib` for path manipulation instead of `os.path`.
- Prefer f-strings for string formatting (Python 3.6+).

#### Example

```python
"""Verify application payload integrity."""

from pathlib import Path
import hashlib
import sys

def verify_payload(payload_path: Path, expected_hash: str) -> bool:
    """Verify SHA-256 hash of a payload file.

    Args:
        payload_path: Path to the payload file.
        expected_hash: Expected SHA-256 hex digest.

    Returns:
        True if the hash matches, False otherwise.
    """
    if not payload_path.is_file():
        print(f"Error: {payload_path} does not exist", file=sys.stderr)
        return False

    sha256 = hashlib.sha256(payload_path.read_bytes()).hexdigest()
    return sha256 == expected_hash

if __name__ == "__main__":
    payload = Path("build/payload.bin")
    expected = "e3b0c44298fc1c149afbf4c8996fb924..."
    if not verify_payload(payload, expected):
        sys.exit(1)
```python

### Shell Scripts

Build and deployment scripts (`scripts/*.sh`) follow these conventions:

- Use `#!/usr/bin/env bash` shebang.
- Set `set -euo pipefail` for strict error handling.
- Use `NO_UI=1` to force plain log output in CI/piped contexts.
- Write full step logs to `build/<step>.log`.
- Render a live terminal dashboard when running interactively.

#### Example

```bash

# !/usr/bin/env bash

set -euo pipefail

NO_UI="${NO_UI:-0}"

log_step() {
    local step="$1"
    echo "=== $step ===" | tee -a "build/${step}.log"
}

log_step "deps"
brew install bison mingw-w64 meson pkg-config 2>&1 | tee -a "build/deps.log"
```bash

### Swift (Patcher App)

The `FineWine Patcher.app` is built with SwiftPM:

- Follow [Swift API Design Guidelines](https://www.swift.org/api-design-guidelines/).
- Use `struct`-first design with value types where appropriate.
- Keep UI logic in `ContentView.swift`; business logic in `

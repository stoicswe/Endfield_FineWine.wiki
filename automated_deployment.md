# Endfield_FineWine — Development Documentation

> **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. This document covers development environment setup, coding standards, architecture, testing, CI/CD, contribution guidelines, debugging, build/release processes, code review, and tooling.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci--cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Links to Development Tools](#10-links-to-development-tools)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### 1.2 Software Dependencies

```bash

# Required toolchain

xcode-select --install          # Xcode Command Line Tools
brew install bison             # ≥3.0 (macOS system bison is 2.3)
brew install mingw-w64
brew install meson
brew install pkg-config
brew install git
brew install flex

# CrossOver (licensed)

# Download from https://www.codeweavers.com/crossover

# Version 26.3 specifically required

# Homebrew (Apple Silicon, /opt/homebrew)

# Install from https://brew.sh

```bash

### 1.3 Environment Configuration

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Set up the build environment

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export BISON="$(brew --prefix bison)/bin/bison"

# 3. Verify toolchain

which bison    # Must NOT be /usr/bin/bison
bison --version
clang --version
```text

### 1.4 Repository Layout Overview

```text
Endfield_FineWine/
├── patches/                  # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/         # Our Rosetta 2 signal fixes
│   ├── stage2-dwproton/      # dw-proton ACE patches
│   ├── moltenvk/             # Patched MoltenVK
│   └── README.md
├── scripts/                  # Build, deploy, and utility scripts
│   ├── build-wine.sh         # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy into CrossOver
│   ├── create-bottle.sh      # Create game bottle
│   ├── launch-endfield.sh    # Launch the game
│   ├── 01-capture-failure.sh # Capture failure logs
│   ├── build-moltenvk.sh     # Build MoltenVK
│   ├── package.sh            # Package modules
│   └── apply-modules.sh      # Apply swapped modules
├── patcher-app/              # FineWine Patcher.app (Swift)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── docs/                     # Documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   └── project-information/
├── mod-injection/            # Modding research (XXMI/EFMI)
├── tests/                    # Python tests
│   └── test-msync-waitall.py
├── .github/
│   ├── scripts/              # CI helper scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── generate-wiki.py
│   │   ├── generate-release-notes.py
│   │   ├── validate-issue-version.py
│   │   ├── announce-discord-release.py
│   │   └── check-telemetry-privacy.py
│   └── workflows/            # GitHub Actions workflows
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```text

---

## 2. Coding Standards and Guidelines

### 2.1 License Conventions

| Component | License |
|---|---|
| **Scripts (`scripts/`) and documentation (`docs/`, README)** | [MIT](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them |
| **`stage2-dwproton/` patches** | Retain upstream dw-proton authors' rights |
| **Built artifacts** (e.g., `FineWine Patcher.app`) | Bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) |

### 2.2 Code Style

#### Shell Scripts (`scripts/`)

- Use **bash** with `set -euo pipefail` at the top of each script
- Prefer `$(command)` over legacy backtick substitution
- Quote all variable expansions
- Use `readonly` for constants
- Validate inputs with clear error messages
- Example:
  ```bash

# !/usr/bin/env bash

  set -euo pipefail
  
  readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
  readonly PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"
  
  log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"; }
  die() { log "ERROR: $*" >&2; exit 1; }
  
  verify_crossover_version() {
      local version
      version=$(defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion)
      [[ "$version" == 26.3* ]] || die "CrossOver 26.3 required, found: $version"
  }
```python

#### Python Scripts (`.github/scripts/`)

- Follow **PEP 8** (line length: 79 characters for compatibility)
- Use type hints where helpful
- Include docstrings for functions and classes
- Example:
  ```python
  """Generate release notes from merged pull requests."""
  
  from __future__ import annotations
  
  import sys
  from typing import Any
  
  def fetch_pr_data(repo: str, token: str) -> list[dict[str, Any]]:
      """Fetch merged PR data from GitHub API."""
      ...
```python

#### Swift (`patcher-app/`)

- Follow Swift API design guidelines
- Use `swift-format` compatible style
- Prefer `let` over `var` where possible
- Use `guard` for early exits
- Example:
  ```swift
  import Foundation
  
  struct ModChain: Codable {
      let bottle: String
      let backend: ChainBackend
      let target: String
      let appliedAt: Date
  }
```javascript

#### Wine Patches (`patches/`)

- Follow existing Wine coding conventions
- Use `/* */` block comments for C code
- Keep patches minimal and surgical
- Include clear commit messages explaining the "why"

### 2.3 Documentation Standards

- **Confidence tags**: `[confidence: high/medium/low]` on claims where it matters
- **⚠️ VERIFIER CAUTION**: Marks where adversarial fact-checking downgraded, corrected, or refuted original findings
- **macOS-specific unknowns**: Call out explicitly when primary evidence is from Linux/Proton
- Use **semantic versioning** for releases
- Numbered docs (`00`–`09`) for research-phase; `10`–`14` for implementation results

---

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.2 The Two Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler).

#### Bug 1: Rosetta faults on multi-byte NOP (`0F 1F`)

- **Problem**: VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering infinite SEH recursive fault loops.
- **Fix**: When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past it.
- **Location**: `handle_cet_nop()` in `signal_x86_64.c`

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem**: ACE kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86, this causes `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, it generates an *invalid opcode* fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to abort with "driver error 13".
- **Fix**: In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### 3.3 The Anti-Cheat Port (dw-proton)

1. **`ntoskrnl.exe` backports (17 kernel routines)**: Guarded mutex primitives, process/session metadata, token & security, bug check callbacks, memory & thread tracking.
2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`)**: Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return an `int3` stub, satisfying tpshell's hook without exposing real dispatcher addresses.
3. **`NtDelayExecution` via QPC timing (`ntdll.so`)**: Replaces relative waits with high-resolution QueryPerformanceCounter spin loops.

### 3.4 The Surgical Module Swap Architecture

Only **three core modules** are swapped into CrossOver:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

### 3.5 Graphics Translation Pipeline

| Backend | Flag | Rendering | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | Recommended. Smooth, fast |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | 🔶 Slower | Functional but lower FPS |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader compilation stutter |
| **DirectX 12** | N/A | ❌ Broken | N/A | `Cannot load DXIL conversion library` |

### 3.6 The Five Shipped Wine Modules

After the ACE-CORE regression fix, the installers carry five Wine modules:

| Module | Purpose |
|---|---|
| `ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | 17+ em-backports |
| `lsass.exe` | ACE-CORE process list scan requirement |
| `wineserver` | Kernel object routing (tokens, directories) |

---

## 4. Testing Procedures

### 4.1 Test Inventory

The project has tests at multiple levels:

| Test File | Purpose |
|---|---|
| `tests/test-msync-waitall.py` | MSync waitall behavior |
| `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` | Mod chain apply/revert idempotence, CRLF preservation, backend parsing |

### 4.2 Manual Testing Checklist

#### Pre-Deployment Verification

```bash

# 1. Verify CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Expected: 26.3*

# 2. Verify Wine architecture (must be x86_64 under Rosetta)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected: Mach-O x86_64

# 3. Verify Rosetta 2 is installed

softwareupdate --rosetta --status
```bash

#### Build Verification

```bash

# Build the patched Wine

./scripts/build-wine.sh all

# Verify build artifacts exist

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```bash

#### Deployment Verification

```bash

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Verify patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Expected: patched app verifies

# Verify swapped modules

md5 /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
md5 build/wine-build64/dlls/ntdll/ntdll.so

# Expected: matching hashes

```bash

#### Game Launch Test

```bash

# Create the bottle

./scripts/create-bottle.sh

# Launch the game

./scripts/launch-endfield.sh

# Expected: game reaches login screen

```bash

### 4.3 Log Capture for Testing

```bash

# Lightweight debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Capture failure with specific channels

W

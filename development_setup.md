# Endfield_FineWine — Development Documentation

> **Project:** A custom-patched CrossOver Wine to run **Arknights: Endfield** on Apple Silicon macOS.  
> **Scope:** Compatibility work — patches, scripts, and documentation. Does **not** bundle CrossOver, Wine, Apple GPTK, or the game.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci-cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Links to Development Tools](#10-links-to-development-tools)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### 1.2 Required Software

```bash

# 1. Xcode Command Line Tools

xcode-select --install

# 2. Homebrew (Apple Silicon, /opt/homebrew)

# Install from https://brew.sh

# 3. CrossOver 26.3 (licensed) — from https://www.codeweavers.com/crossover

# The swapped modules must match the build's Wine 11.0 ABI.

# 4. Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license
```bash

### 1.3 Homebrew Dependencies

```bash

# Build tools

brew install bison          # Must be ≥ 3.0; macOS system bison is 2.3
brew install flex
brew install pkg-config
brew install make
brew install git
brew install mingw-w64
brew install meson

# Wine build dependencies

brew install freetype
brew install gnutls
brew install molten-vk
brew install sdl2

# Additional (pulled by workflow)

brew install gphoto2
brew install gst-plugins-base
brew install krb5
brew install sane-backends
```bash

> **⚠️ Critical:** Ensure `which bison` does **not** return `/usr/bin/bison` (version 2.3). Homebrew's bison must come first on `PATH`, or `configure` dies with *"Your bison version is too old"* — often after a multi-hour build.

### 1.4 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# The build script handles deps → fetch → apply patches → configure → build

./scripts/build-wine.sh all
```yaml

### 1.5 Environment Variables

The build scripts use these environment variables:

| Variable | Purpose |
|---|---|
| `GPTK_DIR` | Path to GPTK4 `redist/lib/external` for D3DMetal upgrade |
| `SKIP_GPTK=1` | Rebuild with stock D3DMetal 3.0 |
| `MOD_CHAIN=1` | Enable mod-chain (EFMI) support phase |
| `MOD_BOTTLE` | Bottle name for mod-chain step |
| `MOD_APP` | Patched app path for mod-chain step |
| `DEBUG=light` | Lightweight Wine error logging |
| `DEBUG=1` | Full CrossOver debug log |
| `CX_LOG` | Direct CrossOver log output path |

---

## 2. Coding Standards and Guidelines

### 2.1 General Philosophy

All code follows the **upstream conventions** of the project it modifies:

- **Wine patches (C):** Follow the style of the originating project (dw-proton / upstream Wine). Use `FIXME` for known issues, `ERR` for fatal paths, `trace:`/`warn:`/`fixme:`/`err:` for debug output.
- **Shell scripts:** POSIX-compatible where possible; use `set -euo pipefail`; quote all variable expansions.
- **Python scripts:** Follow PEP 8; type hints where practical.
- **Swift (patcher app):** SwiftPM conventions; use `PatchError` for clean failures.

### 2.2 Patch Development Conventions

**For Wine patches** (`patches/`):

- Each patch is a single, self-contained change with a descriptive filename.
- Patches are applied via `git apply` in `scripts/build-wine.sh`.
- The patch set is split into logical families:
  - `stage1-macos/` — Rosetta 2 signal handling fixes (our original work)
  - `stage2-dwproton/` — dw-proton anti-cheat ports (upstream provenance)
  - `stage2-dwproton/ace-core/` — ACE-CORE driver regression fixes
- **Licensing:** Wine patches are **LGPL-2.1-or-later** (Wine's license). MIT cannot relicense them. dw-proton patches retain upstream authors' rights.

**Patch file naming:**
```python
<family>/<sequence>-<short-description>.patch
```python
Example: `stage2-dwproton/ace-core/0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch`

### 2.3 Script Conventions

**Shell scripts** (`scripts/`):

```bash

# !/usr/bin/env bash

set -euo pipefail

# Use functions for reusable logic

# Prefer $(...) over backticks

# Quote all expansions: "$VAR" not $VAR

# Use readonly for constants

```python

**Python scripts** (`.github/scripts/`):

- Shebang: `#!/usr/bin/env python3`
- Docstrings on all public functions
- `if __name__ == "__main__":` guard for scripts

### 2.4 Documentation Conventions

- **Confidence tags:** `[confidence: high/medium/low]` on claims where it matters.
- **⚠️ VERIFIER CAUTION:** Marks where adversarial fact-check downgraded, corrected, or refuted the original research finding.
- **macOS-specific unknowns** are called out explicitly, because nearly all primary evidence is from **Linux/Proton**.
- Docs numbered `00`–`09` were written during the research/planning phase; `10`–`14` track implementation results. Unnumbered pages (`installation.md`, `graphics-performance.md`, `troubleshooting.md`) are user-facing guides.

### 2.5 Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```html
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```html

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `build`, `ci`.

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI helper scripts
│   │   ├── generate-wiki.py       # Wiki documentation generator
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml              # Wine build CI
│       ├── nightly.yml            # Nightly build CI
│       └── update-wiki.yml        # Auto-update project wiki
├── docs/                          # User & engineering documentation
│   ├── installation.md            # Full setup guide
│   ├── graphics-performance.md    # Graphics backends & tuning
│   ├── troubleshooting.md         # Common failures & fixes
│   ├── performance.md             # Hardware specs & FPS targets
│   ├── project-information/       # Engineering deep-dives (00–15)
│   ├── mod-injection/             # XXMI/EFMI modding research
│   └── ...                        # Additional research docs
├── patches/                       # Wine patches (LGPL-2.1)
│   ├── stage1-macos/              # Rosetta 2 fixes (our work)
│   ├── stage2-dwproton/           # dw-proton anti-cheat ports
│   │   └── ace-core/              # ACE-CORE driver fixes
│   ├── moltenvk/                  # Patched MoltenVK
│   └── README.md                  # Patch inventory & licensing
├── patcher-app/                   # FineWine Patcher.app (Swift GUI)
│   ├── Sources/                   # SwiftPM sources
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ModChain.swift
│   │   │   └── ContentView.swift
│   └── Tests/                     # Swift tests
├── scripts/                       # Build, deploy & utility scripts
│   ├── build-wine.sh              # Build patched Wine (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh     # Deploy into CrossOver bundle
│   ├── create-bottle.sh           # Create the game bottle
│   ├── launch-endfield.sh         # Direct game launcher
│   ├── make-launcher-app.sh       # Create double-clickable launcher alias
│   ├── build-moltenvk.sh          # Build patched MoltenVK
│   ├── package.sh                 # Package release artifacts
│   ├── apply-modules.sh           # Apply swapped modules
│   ├── 01-capture-failure.sh      # Capture debug logs for bug reports
│   └── README.md                  # Script inventory
├── tests/                         # Python tests
│   └── test-msync-waitall.py      # MSync wait-all test
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md                      # Project overview & quick start
```html

### 3.2 Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE/CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17+ backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.3 The Surgical Module Swap

Instead of compiling and replacing the entire monolithic CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Backported NT kernel functions |
| `lsass.exe` | `lib/wine/x86_64-windows/lsass.exe` | ACE-CORE process-list scan requirement |
| `wineboot.exe` | `bin/wineboot.exe` | Bootstraps lsass.exe stub |
| `wineserver` | `bin/wineserver` | Kernel object fixes (tokens, directories) |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.4 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 4. Testing Procedures

### 4.1 Test Inventory

| Test File | Purpose |
|---|---|
| `tests/test-msync-waitall.py` | Python test for MSync wait-all behavior |
| `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` | Swift tests for mod-chain apply/revert (9 tests) |

### 4.2 Manual Testing Procedures

**Pre-launch verification:**

```bash

# 1. Verify the patched app's signature seal

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app \
  && echo "patched app verifies"

# 2. Verify the swapped modules are in place

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Verify the bottle backend

grep "CX_GRAPHICS_BACKEND" ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

**Launch testing:**

```bash

# Test via the double-clickable alias (recommended)

open /Applications/CrossOver_Endfield_Patch.app

# Or direct launch (bypasses launcher)

./scripts/launch-endfield.sh

# Or manual wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/End

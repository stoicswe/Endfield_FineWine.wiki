# FineWine Development Documentation

FineWine enables Windows games to run on Apple Silicon macOS. The repository contains two related projects:

- **FineWine (standalone)** — a menu bar application with its own Wine runtime, FEX x86 emulation, and Metal graphics backends. Runs many Windows games without CrossOver or Rosetta 2.
- **FineWine Patcher** — patches a licensed copy of CrossOver 26.3 so *Arknights: Endfield* and its ACE anti-cheat run on macOS.

This document is the central development reference. It covers environment setup, project architecture, coding standards, build and release processes, testing, CI/CD, debugging, contributions, and code review.

---

## 1. Project Overview

### 1.1 What FineWine Is

FineWine is compatibility software for running Windows games on Apple Silicon Macs. It is **not** an emulator in the traditional sense; it provides a Windows API layer (Wine) plus CPU translation (FEX or Rosetta 2) and graphics translation (DXMT, D3DMetal, MoltenVK, KosmicKrisp, etc.).

| Project | What it is | Games | Needs CrossOver | Needs Rosetta 2 | macOS |
|---|---|---|---|---|---|
| FineWine (standalone) | Menu bar app with own Wine runtime | Many (Endfield, ZZZ, Genshin, Control Resonant, Cities: Skylines II, Minecraft, Roblox) | No | No (uses FEX) | 26 or newer |
| FineWine Patcher | Patches a licensed CrossOver 26.3 copy | Arknights: Endfield only | Yes, 26.3 (licensed) | Yes, for x64 variant | 15 or newer |

### 1.2 Repository Layout

```text
FineWine/
├── README.md                          # Project overview and quick starts
├── docs/                              # User-facing documentation
│   ├── README.md                      # Documentation index
│   ├── installation.md                # Patcher installation & setup
│   ├── performance.md                 # Performance targets and tuning
│   ├── troubleshooting.md             # Common failures and fixes
│   ├── technical.md                   # Technical architecture (patched CrossOver)
│   ├── graphics-performance.md        # Graphics backends and GPTK4
│   ├── notproton.md                   # Steam/NotProton integration
│   ├── finewine-runtime-format.md     # runtime.json format reference
│   └── ...
├── finewine-app/                      # FineWine standalone app (Swift)
├── patcher-app/                       # FineWine Patcher app (Swift)
├── patches/                           # Wine/runtime patches (C, Swift, etc.)
│   ├── x64/
│   │   ├── stage1-macos/              # Rosetta 2 signal fixes
│   │   └── stage2-dwproton/           # dw-proton ACE patches (ntoskrnl, etc.)
│   └── ARM/
├── scripts/                           # Build, deploy, test, and utility scripts
│   ├── build-wine.sh                  # Build patched Wine modules
│   ├── swap-into-crossover.sh         # Deploy patched modules into CrossOver
│   ├── create-bottle.sh               # Create and configure CrossOver bottles
│   ├── build-finewine-runtime.sh      # Build FineWine standalone runtime
│   ├── build-app.sh                   # Build FineWine.app
│   ├── test-finewine-runtime.sh       # Runtime test suite
│   ├── 01-capture-failure.sh          # Failure log capture
│   ├── capture-hang.sh                # Hang snapshot capture
│   └── ...
├── tests/                             # Test programs (C, Swift)
├── project-information/               # Engineering write-ups (00–60)
└── .github/workflows/                 # CI/CD (build.yml, nightly.yml, update-wiki.yml)
```yaml

### 1.3 Supported Platforms

| Component | Requirement |
|---|---|
| Hardware | Apple Silicon (M-series Macs). Intel is not supported. |
| macOS | 15 (Sequoia) or newer for the Patcher; 26 or newer for FineWine standalone |
| CPU translation | Rosetta 2 (Patcher x64) or FEX (FineWine standalone) |
| CrossOver | 26.3 specifically (licensed), for the Patcher path |

---

## 2. Development Environment Setup

### 2.1 Prerequisites

Install the following on your development Mac:

```bash

# 1. Xcode Command Line Tools

xcode-select --install

# 2. Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Rosetta 2 (required for the Patcher path; x86_64 Wine runs under Rosetta)

softwareupdate --install-rosetta --agree-to-license

# 4. Build dependencies

brew install bison mingw-w64 pkgconf ccache llvm
```text

### 2.2 CrossOver (Patcher Path Only)

The FineWine Patcher requires a **licensed** installation of CrossOver 26.3:

1. Download and install [CrossOver 26.3](https://www.codeweavers.com/crossover).
2. Activate it with a valid license.
3. Do **not** modify `/Applications/CrossOver.app` directly; the build scripts create a patched copy at `/Applications/CrossOver_Endfield_Patch.app`.

### 2.3 Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.4 Verify the Environment

```bash

# Check architecture

uname -m                    # should be arm64
sysctl -n machdep.cpu.brand_string

# Check Rosetta 2

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Check Xcode CLT

xcode-select -p

# Check Homebrew

brew --version
```sql

---

## 3. Project Structure & Architecture

### 3.1 FineWine Standalone (finewine-app/)

A Swift menu bar application that manages Wine prefixes, runs installed Windows programs, and creates Mac app shortcuts.

**Key components:**
- **App bundle** (`FineWine.app`) — menu bar icon, main window, settings
- **Runtime** — a Wine build plus `runtime.json` describing it
- **FEX** — x86/x64 translation for Windows code on Apple Silicon
- **Graphics backends** — DXMT, MoltenVK, KosmicKrisp, vkd3d-proton, mtld3d, DXVK, GLDirect

**Runtime format:** `runtime.json` (version 2) describes the Wine build, loader, server, graphics backends, environment variables, and capabilities. See [`docs/finewine-runtime-format.md`](docs/finewine-runtime-format.md).

### 3.2 FineWine Patcher (patcher-app/)

A Swift application that patches a licensed CrossOver 26.3 copy so *Arknights: Endfield* runs with its ACE anti-cheat.

**Patch stages:**
1. **Stage 1 (macOS/Rosetta fixes)** — `patches/x64/stage1-macos/`
  - `0F 1F` NOP skip in `signal_x86_64.c` (prevents VMProtect exception loops)
  - Privileged instruction (`mov cr3`) reclassification (fixes ACE "driver error 13")
2. **Stage 2 (dw-proton ACE port)** — `patches/x64/stage2-dwproton/`
  - `ntoskrnl.exe` em-backports (kernel function implementations)
  - `ACE-CORE` support (20 patches)
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing in `ntdll.so`

**Deployment:** Only changed modules are swapped into a CrossOver copy (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, `lsass.exe`, `wineboot.exe`, `wineserver`, `rundll32.exe`, etc.), keeping the rest of CrossOver's proprietary binaries intact.

### 3.3 Build Pipeline

```python
Source patches → build-wine.sh → Patched Wine modules
                                    ↓
                          swap-into-crossover.sh → CrossOver_Endfield_Patch.app
                                    ↓
                          create-bottle.sh → "Arknights Endfield" bottle
                                    ↓
                          Game installed via Gryphline launcher
```javascript

For FineWine standalone:
```javascript
Wine source → build-finewine-runtime.sh → Runtime with runtime.json
                                    ↓
                          build-app.sh → FineWine.app
```javascript

---

## 4. Coding Standards & Guidelines

### 4.1 Languages Used

| Language | Use | Style Reference |
|---|---|---|
| Swift | FineWine app, Patcher app | Swift API Design Guidelines, Apple Swift Style |
| C | Wine patches, runtime patches, test programs | Wine coding style, kernel-style C |
| Python | Build/utility scripts | PEP 8 |
| Shell | Build/deploy scripts | POSIX sh / bash with `set -euo pipefail` |

### 4.2 Swift Guidelines

- Use `struct` over `class` where value semantics are appropriate
- Prefer value types (`String`, `Int`, `URL`) over reference types
- Use `actor` or `MainActor` for UI-bound state
- Error handling via `throws` and `Result` types
- Access control: `internal` by default, `public` only for API surface
- Documentation comments (`///`) for all public APIs

### 4.3 C Guidelines (Wine/Runtime Patches)

- Follow Wine source code formatting (4-space indent, K&R braces)
- Functions: `static` unless exported; document with `FIXME`/`TODO` where incomplete
- Error codes: use Windows `STATUS_*` / `HRESULT` conventions where applicable
- Architecture guards: `#ifdef __x86_64__`, `#ifdef __aarch64__` as needed
- All patches must include a header comment describing purpose and origin

### 4.4 Python Guidelines

- PEP 8 compliant
- Type hints for public functions
- Docstrings for modules and public APIs
- Use `pathlib` for path manipulation
- Scripts must be executable (`chmod +x`) and start with `#!/usr/bin/env python3`

### 4.5 Shell Script Guidelines

- `set -euo pipefail` at the top
- Quote all variable expansions
- Use `local` for function-scoped variables
- Provide `--help` for user-facing scripts
- Log to stderr; keep stdout clean for piping

### 4.6 Commit Conventions

```python
<type>(<scope>): <subject>

<body>

<footer>
```html

Types: `feat`, `fix`, `docs`, `build`, `ci`, `test`, `refactor`, `perf`, `chore`

Example:
```text
fix(patches): skip 0F 1F NOP faults in Rosetta signal handler

VMProtect emits multi-byte 0F 1F NOPs that Rosetta 2 faults on.
Decode the instruction length and advance RIP past it.

Closes #45083
```text

### 4.7 Patch Submission Format

Patches under `patches/` must follow this structure:

```text
patches/x64/stage1-macos/0001-description.patch
```text

Each patch file:
- Numbered sequentially (`0001`, `0002`, …)
- Unified diff format (`git diff` / `git format-patch`)
- Includes `From:

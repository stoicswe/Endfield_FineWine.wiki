# Endfield_FineWine — Development Guide

Comprehensive documentation for developers contributing to the Endfield_FineWine project: a set of CrossOver Wine patches that enable **Arknights: Endfield** to run on Apple Silicon macOS.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Links to Development Tools](#10-links-to-development-tools)

---

## 1. Development Environment Setup

### 1.1 Hardware Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel Macs are not supported.** |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini). MacBook Air will thermal-throttle. |
| **RAM** | 24 GB recommended; 16 GB minimum for playable performance. |

### 1.2 Software Requirements

| Component | Version | Notes |
|---|---|---|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **The game** | Licensed Arknights: Endfield | Installed via Gryphline launcher |

### 1.3 Toolchain Installation

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies

brew install bison meson pkg-config mingw-w64 flex

# 5. Verify bison (must be >= 3.0, ahead of macOS system bison 2.3)

which bison

# Must NOT be /usr/bin/bison

```bash

### 1.4 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Ensure submodules are initialized

git submodule update --init --recursive
```text

### 1.5 Disk Space

- **~5 GB** for the full build tree
- Build time: ~20–60 min on a 10-core M4; 1.5–2.5 hours cold on a 3-vCPU CI runner

---

## 2. Coding Standards and Guidelines

### 2.1 General Principles

- **Patches target Wine 11.0** (CrossOver 26.3 base). All patches must apply cleanly against this version.
- **64-bit only**: Endfield is a 64-bit game. The build targets x86_64 (runs under Rosetta 2). No 32-bit support is needed.
- **Minimal changes**: Only modify what is necessary. Prefer surgical patches over broad refactoring.

### 2.2 Patch Conventions

All patches live under `patches/` and follow this structure:

```text
patches/
├── stage1-macos/          # Rosetta 2 signal handling fixes (our original work)
├── stage2-dwproton/       # dw-proton ACE anti-cheat ports
│   ├── em-backports/      # 17 ntoskrnl.exe kernel backports
│   ├── misc/              # int3 spoof, NtDelayExecution QPC
│   └── ace-core/          # ACE-CORE driver regression fixes
└── README.md              # Full patch inventory and licensing
```css

**Naming convention**: Patches are numbered sequentially (`0001-*, 0002-*`) within each subdirectory. Apply order is determined by the directory structure and is enforced by `scripts/build-wine.sh`.

### 2.3 Code Style

- **C code** follows the existing Wine coding style:
  - K&R brace style
  - 4-space indentation
  - `/* block comments */` for documentation
  - `// line comments` sparingly
- **Shell scripts**: Use `set -euo pipefail`, quote all variable expansions, and prefer `$(...)` over backticks.
- **Swift code** (patcher app): SwiftLint-friendly, clear naming, guard-early pattern.

### 2.4 Documentation Conventions

- **Confidence tags**: Inline `[confidence: high/medium/low]` on claims where certainty matters.
- **⚠️ VERIFIER CAUTION** marks places where adversarial review downgraded or corrected original findings.
- **macOS-specific unknowns** are called out explicitly, since most primary evidence is from Linux/Proton.
- Docs numbered `00`–`09` are research-phase; `10`–`15` track implementation results. Unnumbered pages are user-facing guides.

### 2.5 Licensing

| Component | License |
|---|---|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) |
| Patches (`patches/`) | **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them |
| `stage2-dwproton/` patches | Retain upstream dw-proton authors' rights |
| Built artifacts (patcher app) | Bundle patched Wine modules (LGPL) + MoltenVK (Apache-2.0) |

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── patches/                  # Wine patches (LGPL)
│   ├── stage1-macos/         # Rosetta 2 signal fixes (our original work)
│   ├── stage2-dwproton/      # dw-proton ACE ports
│   │   ├── em-backports/     # 17 ntoskrnl.exe backports
│   │   ├── misc/             # int3 spoof, QPC timing
│   │   └── ace-core/         # ACE-CORE driver fixes
│   └── moltenvk/             # Patched MoltenVK for Vulkan renderer
├── scripts/                  # Build, deploy, and utility scripts
│   ├── build-wine.sh         # Build the patched Wine
│   ├── swap-into-crossover.sh # Deploy into CrossOver
│   ├── create-bottle.sh      # Create the game bottle
│   ├── launch-endfield.sh    # Launch the game directly
│   ├── make-launcher-app.sh  # Create the double-clickable launcher
│   ├── build-moltenvk.sh     # Build patched MoltenVK
│   ├── package.sh            # Package release artifacts
│   ├── apply-modules.sh      # Apply swapped modules
│   ├── 01-capture-failure.sh # Capture debug logs
│   └── README.md
├── patcher-app/              # FineWine Patcher.app GUI (Swift)
│   ├── Sources/              # Swift source code
│   ├── Tests/                # Swift unit tests
│   └── README.md
├── docs/                     # User guides and engineering docs
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── mod-injection/        # XXMI/EFMI modding research
│   └── project-information/  # Full engineering write-up
├── tests/                    # Python tests
│   └── test-msync-waitall.py
├── .github/
│   ├── scripts/              # Wiki generation scripts
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/            # CI/CD workflows
│       ├── build.yml
│       ├── nightly.yml
│       ├── update-wiki.yml
│       └── ...
└── README.md
```yaml

### 3.2 Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect (EndfieldBase.dll)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-CORE*.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17+ backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity IL2CPP Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```javascript

### 3.3 The Three Swapped Modules

Only **three Wine modules** are swapped into CrossOver:

| Module | Location | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions |

**Additional modules** (for ACE-CORE support):
- `lsass.exe` — stub for ACE-CORE's process list scan
- `wineserver` — for token/directory kernel object support
- `wineboot.exe` — patched to start `lsass.exe`

### 3.4 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The patched `ntdll.so` must have `@loader_path/../../../lib64` added via `install_name_tool`, or D3DMetal silently fails to load.

---

## 4. Testing Procedures

### 4.1 Test Types

| Test | Location | Purpose |
|---|---|---|
| Unit tests | `tests/test-msync-waitall.py` | Python-based MSync wait-all behavior |
| Swift tests | `patcher-app/Tests/` | Patcher app logic (ModChain, etc.) |
| Integration tests | Manual on hardware | Full game launch and rendering |
| Build verification | CI workflows | Patch application, compilation, module swapping |

### 4.2 Running Tests

```bash

# Python tests

python3 -m pytest tests/

# Swift tests (patcher app)

cd patcher-app
swift test

# Build verification (CI equivalent)

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```html

### 4.3 Test Philosophy

- **Hardware tests require real Apple Silicon.** CI runners are x86_64 and cannot test Rosetta 2 behavior.
- **Every patch must compile** (`make dlls/<module>/all`) and `git apply` cleanly on the full series.
- **Verification by hash**: The swap scripts verify module hashes before and after swapping.
- **Ad-hoc signing verification**: `codesign --verify --deep --strict` must pass before first launch.

### 4.4 Known Test Gaps

- The Gryphline launcher QtWebEngine crash (`0xe0000008`) is **unresolved** — see [docs/15](docs/project-information/15-launcher-qtwebengine-crash.md).
- The ACE-CORE `"Tace"` bug check (`0x65636154`) is **cosmetic** — gameplay works, but the kernel component is not running.

---

## 5. CI/CD Pipeline

### 5.1 Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `build.yml` | Push / PR | Build the patched Wine, verify patches apply |
| `nightly.yml` | Schedule (daily) | Nightly build with latest patches |
| `update-wiki.yml` | Workflow dispatch | Generate and update project wiki from docs |

### 5.2 Build Pipeline (scripts/build-wine.sh)

```bash

# One-shot build

./scripts/build-wine.sh all

# Step-by-step

./scripts/build-wine.sh deps        # Install Homebrew dependencies
./scripts/build-wine.sh fetch       # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply       # Apply all patches
./scripts/build-wine.sh configure   # Configure 64-bit-only build
./scripts/build-wine.sh build       # Compile
```yaml

### 5.3 CI Architecture

The CI runs on a 3-vCPU macOS runner. The build takes 1.5–2.5 hours cold. Key CI steps:

1. **Fetch**: Download CrossOver 26.3 source tarball (~142 MB)
2. **Apply**: `git apply` all patches in order
3. **Configure**: 64-bit-only, under `arch -x86_64` (Rosetta host)
4. **Build**: `make -j` with the standard toolchain
5. **Verify**: Check that patched modules compile and link

### 5.4 Nightly Builds

Nightly releases ship:
- **`FineWine Patcher.app`** — the GUI patcher
- **`Arknights.Endfield.app.zip`** — double-clickable launcher alias
- Patched Wine modules ready to swap

### 5.5 Wiki Generation

```python

# .github/scripts/generate-wiki.py

# Generates project wiki from docs/ markdown files

# Triggered by update-wiki.yml workflow

```yaml

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository** and create a feature branch
2. **Read the relevant docs** for the area you're changing
3. **Make your changes** following the coding standards above
4. **Update documentation** if behavior changes
5. **Run tests** where applicable
6. **Open a PR** describing the change and rationale

### 6.2 Upstreaming

- The two Rosetta signal-handling fixes are **general CrossOver-on-Apple-Silicon bugs** and should be reported to **CodeWeavers** (reference WineHQ Bug 45083).
- Do **not** upstream Endfield-specific work to dw-proton — their `AGENTS.md` explicitly states anti-cheat research belongs to the other project.
- Keep all Endfield-specific work in FineWine's `patches/`.

### 6.3 PR

# Endfield_FineWine — Development Documentation

**Arknights: Endfield on Apple Silicon via custom-patched CrossOver Wine**

This documentation is for developers and maintainers working on the `Endfield_FineWine` project. It covers environment setup, project architecture, build and release processes, testing, CI/CD, coding standards, code review, debugging, and contribution guidelines.

> **Scope & ethics:** This project provides compatibility patches for CrossOver's Wine (LGPL), plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each. This is compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Build Process](#build-process)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#ci-cd-pipeline)
7. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
10. [Release Process](#release-process)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools and Links](#development-tools-and-links)
13. [Appendix: License and Credits](#appendix-license-and-credits)

---

## Project Overview

`Endfield_FineWine` is a set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them, enabling **Arknights: Endfield** to run on Apple Silicon macOS.

### What the project solves

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The solution combines:

- **Two novel Rosetta 2 signal-handling fixes** in `dlls/ntdll/unix/signal_x86_64.c`:
  - Skipping multi-byte `0F 1F` NOP exception loops
  - Fixing privileged `mov cr3` opcode classification
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, and high-resolution QPC timing loops
- **Surgical module swap:** only 3 Wine modules are swapped into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- **Graphics optimization:** DXMT (`-force-d3d11`) is the recommended D3D11→Metal path

### Licensing

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) | |
| Patches (`patches/`) | **LGPL-2.1-or-later** | Modifications to Wine; cannot be relicensed as MIT |
| `stage2-dwproton/` patches | dw-proton (Dawn Winery) upstream rights | Retain original authors' rights |
| Built artifacts (Patcher.app) | Bundles patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0) | See [patcher-app/README.md](../patcher-app/README.md) |

---

## Development Environment Setup

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Cloning the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Installing build dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Verify bison is ≥ 3.0 and ahead of macOS system bison (2.3) on PATH

which bison   # must NOT be /usr/bin/bison
bison --version
```bash

> **Note:** The `#1` documented build failure is an outdated `bison`. Homebrew's `bison` must be ≥ 3.0 and first on `PATH`, or `configure` fails with "Your bison version is too old" — often after a multi-hour build.

### Verifying the environment

```bash

# CrossOver version and bundled Wine

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Wine binary architecture (x86_64 under Rosetta 2 on Apple Silicon)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# macOS and hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```text

Record the CrossOver version, Wine base version, and wine binary architecture — these feed every later build decision.

---

## Project Structure and Architecture

### Top-level layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/
│   ├── README.md
│   ├── stage1-macos/          # Novel Rosetta 2 signal fixes (this project)
│   ├── stage2-dwproton/       # dw-proton ACE backports (ported from Linux)
│   └── ace-core/              # ACE-CORE regression patches (Oct 2026)
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   ├── 01-capture-failure.sh
│   ├── build-moltenvk.sh
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── patcher-app/
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ContentView.swift
│   │   └── ModChain.swift
│   ├── Tests/FineWinePatcherTests/
│   │   └── ModChainTests.swift
│   └── README.md
├── docs/
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── project-information/
├── mod-injection/             # Research: XXMI Launcher / EFMI mod loading
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```python

### Code structure (Python)

| File | Purpose |
|------|---------|
| `.github/scripts/generate-wiki.py` | CI workflow to generate wiki documentation |
| `.github/scripts/generate-release-notes.py` | CI workflow to generate release notes |
| `tests/test-msync-waitall.py` | Test for MSync wait-all behavior |
| `patcher-app/scripts/check-telemetry-privacy.py` | Telemetry privacy check for the patcher app |

### Architectural summary

```text
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ▼
VMProtect/TenProtect protector (EndfieldBase.dll)
    │  0F 1F multi-byte NOPs
    ▼
Rosetta Fix 1: Decode & skip NOP faults (signal_x86_64.c)
    │
    ▼
ACE Anti-Cheat (ACE-BASE.sys)
    │  mov cr3 privileged probe
    ▼
Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION (signal_x86_64.c)
    │
    ▼
KiUser*Dispatcher hooking (tpshell workaround)
    ▼
kernel32.dll int3 dispatcher spoof
    │
    ▼
ntoskrnl.exe 17 backported kernel functions
    │
    ▼
ntdll.so NtDelayExecution relative QPC wait
    │
    ▼
Unity Engine Renderer → DirectX 11 (-force-d3d11)
    │
    ▼
DXMT (D3D11 → Metal translation) → Apple Silicon GPU
```text

### The surgical module swap

Instead of replacing the entire CrossOver app, the project builds a minimal 64-bit-only Wine and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### LC_RPATH / cxcompatdb.so dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). Build scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Build Process

### One-shot build

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine (deps → fetch → patch → configure → build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver → /Applications/CrossOver_Endfield_Patch.app

# …and create a double-clickable "Arknights Endfield.app" launcher

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
```bash

### Step-by-step build

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

### Build notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md).

### Deploying into CrossOver (scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`. It also creates a double-clickable `Arknights Endfield.app` beside it.

### Deploying into CrossOver (manual)

See [docs/installation.md](docs/installation.md) for the full manual swap procedure, including `install_name_tool` rpath injection and `codesign` re-sealing.

### Creating the bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it via CrossOver's GUI or command line.

### Running the game

```bash

# Double-click Ar

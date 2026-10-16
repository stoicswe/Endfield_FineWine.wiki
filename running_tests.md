# Endfield_FineWine Development Documentation

**Arknights: Endfield on Apple Silicon macOS via custom-patched CrossOver Wine**

---

## 1. Overview

### 1.1 Project Description

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine build. It provides the necessary patches to CrossOver's Wine (LGPL) to bring the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands to a playable state on macOS.

The project consists of:
- **Patches** to Wine's signal handling, kernel32, and ntoskrnl modules
- **Build and deployment scripts** to compile patched Wine and swap it into CrossOver
- **Documentation** covering installation, troubleshooting, performance, and engineering deep-dives
- **A GUI patcher application** (FineWine Patcher.app) for non-developer deployment

### 1.2 What This Is and Isn't

| Is | Is Not |
|----|--------|
| A set of patches to CrossOver's Wine | A redistribution of CrossOver, Wine, GPTK, or the game |
| Scripts and documentation to build and deploy patches | A bypass of the ACE anti-cheat |
| Compatibility work (same category as Valve's Proton) | Modified game logic or in-game advantage |
| Engineering research into Rosetta 2 and Wine internals | Affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple |

> **⚠️ Ethical Notice:** These patches are provided as-is. Using this tool is your choice, and you take on the risks associated with running the game in an unsupported configuration, which may violate its Terms of Service. You must own licensed copies of CrossOver, Apple's Game Porting Toolkit (if used), and Arknights: Endfield.

### 1.3 License Summary

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | MIT |
| Patches (`patches/`) — modifications to Wine | LGPL-2.1-or-later |
| `stage2-dwproton/` patches | Retain upstream dw-proton authors' rights |
| Built artifacts (Patcher.app) — patched Wine modules | LGPL-2.1-or-later |
| MoltenVK (bundled in patcher app) | Apache-2.0 |

See [LICENSE](LICENSE) and [patches/README.md](../patches/README.md) for details.

---

## 2. Development Environment Setup

### 2.1 Prerequisites

| Requirement | Specification | Notes |
|-------------|---------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Required for build toolchain |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon (`/opt/homebrew`) |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | Depends on CPU cores (CI runner: 1.5–2.5 h cold) |

### 2.2 Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.3 Building the Patched Wine

The build is orchestrated by `scripts/build-wine.sh`. It performs dependency installation, source fetching, patch application, configuration, and compilation.

#### One-shot build

```bash
./scripts/build-wine.sh all
```bash

#### Step-by-step build

```bash

# 1. Install Homebrew dependencies (bison, mingw-w64, meson, pkg-config, ...)

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only Wine under arch -x86_64 (Rosetta host)

./scripts/build-wine.sh configure

# 5. Compile with make -j

./scripts/build-wine.sh build
```yaml

#### Build notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain (Apple/Homebrew clang + `mingw-w64`).
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). Only 3 core modules are swapped into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md).

### 2.4 Deployment into CrossOver

#### Scripted deployment (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set)
3. Re-seals the bundle with an ad-hoc signature
4. Verifies the signature
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
6. Creates a double-clickable `Arknights Endfield.app` launcher

#### Manual deployment

See [docs/installation.md](docs/installation.md) §2 for the manual swap procedure, including `install_name_tool` rpath injection and `codesign` re-sealing.

### 2.5 Bottle Creation and Game Installation

```bash
./scripts/create-bottle.sh
```bash

Creates the `Arknights Endfield` bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync). Then install the Gryphline launcher into it via CrossOver's GUI or command line.

### 2.6 Launching

```bash

# Via the generated double-clickable app (recommended)

open "/Applications/Arknights Endfield.app"

# Or directly via script

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log
```text

---

## 3. Project Structure and Architecture

### 3.1 Directory Tree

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
├── docs/
│   ├── installation.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── graphics-performance.md
├── patches/
│   ├── README.md
│   ├── stage1-macos/          # Novel Rosetta 2 signal fixes
│   ├── stage2-dwproton/       # dw-proton ACE patches (ntoskrnl, kernel32, ntdll)
│   └── ace-core/              # ACE-CORE regression fixes
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   └── 01-capture-failure.sh
├── tests/
│   └── test-msync-waitall.py
├── patcher-app/               # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── mod-injection/             # XXMI/EFMI modding research
├── project-information/       # Engineering research write-ups
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-ace-core-regression.md
│   ├── 14-performance-on-16gb-macs.md
│   ├── 15-launcher-qtwebengine-crash.md
│   └── references.md
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```html

### 3.2 Key Components

#### Patches

| Patch Set | Location | Purpose |
|-----------|----------|---------|
| **stage1-macos** | `patches/stage1-macos/` | Two novel Rosetta 2 signal-handling fixes in `signal_x86_64.c` |
| **stage2-dwproton** | `patches/stage2-dwproton/` | dw-proton ACE port: ntoskrnl backports, int3 spoof, QPC timing |
| **ace-core** | `patches/stage2-dwproton/ace-core/` | ACE-CORE driver regression fixes (return-address bits, lsass stub, MDL impls) |

#### Patched Modules (surgical swap)

Only **3 Wine modules** are swapped into CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### Graphics Pipeline

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D

# Endfield_FineWine Development Documentation

> **Arknights: Endfield on Apple Silicon** — A custom-patched CrossOver Wine compatibility layer that enables Arknights: Endfield to run on Apple Silicon macOS by patching Wine's Rosetta 2 signal handling, porting dw-proton anti-cheat fixes, and surgically swapping modules into CrossOver.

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
10. [Build and Release Processes](#build-and-release-processes)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools and Links](#development-tools-and-links)

---

## 1. Project Overview

**Endfield_FineWine** provides compatibility patches and deployment scripts for running **Arknights: Endfield** on Apple Silicon Macs through CrossOver Wine. The project does not redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself — users bring their own licensed copies.

### Core Deliverables

| Component | Purpose | License |
|-----------|---------|---------|
| Wine patches (`patches/`) | Rosetta 2 signal fixes, dw-proton ACE backports, ACE-CORE imports | LGPL-2.1-or-later (Wine) |
| Build/deploy scripts (`scripts/`) | Build Wine, swap into CrossOver, create bottle, launch game | GNU GPL-3.0-or-later |
| Patcher GUI (`patcher-app/`) | SwiftPM application for guided patching and setup | GNU GPL-3.0-or-later |
| CI scripts (`.github/scripts/`) | Wiki generation, release notes, announcements, validation | GNU GPL-3.0-or-later |
| Tests (`tests/`) | MSync wait-all validation | GNU GPL-3.0-or-later |

### Key Architectural Decisions

- **64-bit-only Wine build**: Endfield is 64-bit only, avoiding the need for `win32on64` and the unavailable patched CrossOver clang.
- **Surgical module swap**: Only 3 Wine modules are swapped into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`); all other libraries remain stock CodeWeavers binaries.
- **LC_RPATH injection**: `@loader_path/../../../lib64` is baked into `ntdll.so` so `cxcompatdb.so` can load `libgnutls.30.dylib` and initialize D3DMetal correctly.
- **No DRM circumvention**: The patches adjust the CrossOver environment to allow ACE anti-cheat services to run uninterrupted; they do not bypass anti-cheat or modify game logic.

---

## 2. Development Environment Setup

### 2.1 Prerequisites

| Requirement | Specification | Notes |
|-------------|---------------|-------|
| **Hardware** | Apple Silicon (M-series) | Intel is not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Command Line Tools |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon, `/opt/homebrew` |
| **Disk / time** | ~5 GB build tree | Build ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner |

### 2.2 Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.3 Install Build Dependencies

```bash

# Homebrew packages

brew install bison mingw-w64 meson pkg-config

# Verify bison version (must be >= 3.0 and ahead of /usr/bin/bison)

which bison   # should NOT be /usr/bin/bison
bison --version
```python

### 2.4 Build the Patched Wine

The build script renders a live terminal dashboard (step checklist, progress bars, scrolling log tail). Full logs are written to `build/<step>.log`. Piped output/CI gets plain log output; set `NO_UI=1` to force it.

```bash

# One-shot build: deps -> fetch -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **Note:** No `cx-llvm` / `win32on64` is needed. The build uses the standard toolchain (Apple/Homebrew clang + mingw-w64).

### 2.5 Deploy into CrossOver

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, optionally installs GPTK4's D3DMetal if `GPTK_DIR` is set, re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**With GPTK4 (optional, for best performance):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```python

### 2.6 Create the Bottle and Install the Game

> **Important:** Create the bottle with the patched app **after** patching. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it.

```bash
./scripts/create-bottle.sh

# "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

```bash

Then install the Gryphline launcher into the bottle via CrossOver's GUI or command line:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

### 2.7 Verify the Setup

```bash

# Verify the patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"

# Verify patched modules are present

ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```text

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── README.md                          # Quick start and project overview
├── LICENSE                            # GNU GPL-3.0-or-later (tooling/scripts/docs)
├── CONTRIBUTING.md                    # Contribution guidelines
├── build/                             # Build output and logs (gitignored)
├── patches/                           # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/                  # Novel Rosetta 2 signal fixes
│   ├── stage2-dwproton/               # dw-proton ACE backports
│   │   └── ace-core/                  # ACE-CORE regression patches
│   └── moltenvk/                      # Patched MoltenVK
├── scripts/                           # Build, deploy, bottle, launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   └── 01-capture-failure.sh
├── tests/                             # Test suite
│   └── test-msync-waitall.py
├── patcher-app/                       # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   ├── Tests/
│   └── scripts/
│       └── check-telemetry-privacy.py
├── .github/
│   ├── workflows/                     # CI/CD workflows
│   │   ├── build.yml
│   │   ├── nightly.yml
│   │   └── update-wiki.yml
│   └── scripts/                       # Python CI scripts
│       ├── generate-wiki.py
│       ├── announce-discord-release.py
│       ├── validate-issue-version.py
│       ├── post-bluesky-thread.py
│       ├── update-issue-version-dropdowns.py
│       ├── generate-release-notes.py
│       └── ...
└── docs/                              # Technical documentation
    ├── installation.md
    ├── graphics-performance.md
    ├── troubleshooting.md
    ├── performance.md
    ├── technical.md
    └── project-information/
```python

### 3.2 Code Structure (Python)

The project contains the following Python files:

| File | Purpose |
|------|---------|
| `tests/test-msync-waitall.py` | MSync wait-all behavior validation |
| `.github/scripts/generate-wiki.py` | Wiki documentation generation |
| `.github/scripts/announce-discord-release.py` | Discord release announcements |
| `.github/scripts/validate-issue-version.py` | Issue version validation |
| `.github/scripts/post-bluesky-thread.py` | Bluesky release thread posting |
| `.github/scripts/update-issue-version-dropdowns.py` | Issue version dropdown updates |
| `.github/scripts/generate-release-notes.py` | Release notes generation |
| `patcher-app/scripts/check-telemetry-privacy.py` | Telemetry privacy validation |

**Dependencies:** None declared (`[]`).

### 3.3 Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect / TenProtect"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 (-force-d3d11)| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```javascript

### 3.4 Patch Architecture

Three core modules are surgically

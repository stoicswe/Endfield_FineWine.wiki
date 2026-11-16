# Endfield_FineWine — Developer Documentation

> **Project:** Endfield_FineWine
> **Purpose:** Run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.
> **What this repo contains:** Wine patches, build/deploy scripts, a Swift patcher GUI, tests, CI/CD, and the full engineering write-up. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Build Processes](#4-build-processes)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Release Process](#7-release-process)
8. [Code Review Procedures](#8-code-review-procedures)
9. [Debugging & Troubleshooting](#9-debugging--troubleshooting)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Development Tools & Links](#11-development-tools--links)
12. [Quick Reference](#12-quick-reference)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS requirements

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel is **not** supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | The swapped modules must match the Wine 11.0 ABI |
| **Disk** | ~5 GB for the build tree | Plus the CrossOver copy and bottle |
| **Time** | ~10 min on a 10-core M4 | 1.5–2.5 h cold on a 3-vCPU CI runner |

> **Why CrossOver 26.3 specifically:** the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` are built against CrossOver 26.3's Wine 11.0 ABI. A different CrossOver point release can ship different Wine modules and will fail to load.

### 1.2 Required tooling

```bash

# Xcode command line tools (clang, make, codesign, install_name_tool, ditto)

xcode-select --install

# Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies for the Wine tree

brew install bison mingw-w64 meson pkg-config

# Swift toolchain (Xcode CLT provides swift + SwiftPM)

swift --version

# Python 3 (system python3 is sufficient; no third-party packages are required)

python3 --version
```python

**Critical:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system `bison` (2.3) on `PATH`, or `configure` fails — often *after* a multi-hour build.

```bash
which bison            # must NOT be /usr/bin/bison
export PATH="$(brew --prefix bison)/bin:$PATH"
```bash

### 1.3 First-time setup

```bash

# 1. Clone your fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Verify the toolchain

./scripts/build-wine.sh deps        # installs/validates Homebrew deps

# 3. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 4. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh    # -> /Applications/CrossOver_Endfield_Patch.app

# 5. Create the bottle

./scripts/create-bottle.sh          # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync
```html

### 1.4 Environment variables used by the build scripts

| Variable | Purpose | Default |
|---|---|---|
| `NO_UI` | Force plain log output instead of the live terminal dashboard | unset (dashboard on) |
| `GPTK_DIR` | Path to a mounted GPTK `redist/lib/external` to install D3DMetal 4 | unset |
| `SKIP_GPTK` | Rebuild with stock D3DMetal 3.0 | unset |
| `MVK_VER` | Pin a MoltenVK release | `1.4.2` |
| `MOD_CHAIN` | Enable the optional EFMI mod-chain step | `0` |
| `MOD_BOTTLE` | Bottle for the mod-chain step | `Arknights Endfield` |
| `MOD_CHAIN_MODE` | `path` (Z:\ absolute) or `copy` (stage next to EFMI) | `path` |
| `SKIP_APP_PATCH` | Run only the mod-chain step | unset |
| `MSYNC` / `BACKEND` / `UPDATE` | Bottle reconfiguration for `create-bottle.sh` | see script |
| `METAL_HUD` | Enable Apple's Metal Performance HUD in the bottle | unset |
| `ARM_WINE_TAG` | Wine tag for the ARM build | `wine-11.21` |
| `ARM_PAYLOAD_DIR` | Alternate ARM payload for `build-app.sh` | unset |

### 1.5 Repository bootstrap for the patcher app

```bash
cd patcher-app
swift build            # debug build
swift test             # run the SwiftPM test suite
./build-app.sh         # produce "FineWine Patcher.app"
```bash

---

## 2. Project Structure & Architecture

### 2.1 Repository layout

```text
Endfield_FineWine/
├── README.md                     # Quick start + project overview
├── CONTRIBUTING.md               # Contribution guide
├── LICENSE                       # GPL-3.0-or-later (tooling); patches remain LGPL-2.1+
│
├── patches/                      # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                 # Patch inventory + provenance
│   ├── x64/
│   │   ├── stage1-macos/         # Rosetta 2 signal fixes, winemac alpha, swapchain
│   │   ├── stage2-dwproton/      # dw-proton ACE port + ace-core/ series
│   │   └── moltenvk/             # Patched MoltenVK (Vulkan ray tracing, MetalFX)
│   ├── ARM/                      # CrossOver ARM (Wine 11.21) patches
│   │   ├── stage1-macos/
│   │   ├── ace-core/
│   │   └── winemac-shim/         # Runtime alpha shim for the launcher
│   ├── runtime/                  # FineWine runtime (upstream Wine on ARM64)
│   ├── fex/                      # FEX patches
│   └── dxmt/                     # DXMT patches
│
├── scripts/                      # Build / deploy / launch / capture
│   ├── build-wine.sh             # deps | fetch | apply | configure | build | all
│   ├── build-wine-arm.sh         # ARM payload build
│   ├── build-moltenvk.sh         # MoltenVK build (MVK_FLAVOR=finewine)
│   ├── build-dxmt.sh
│   ├── build-fex.sh
│   ├── build-finewine-runtime.sh
│   ├── swap-into-crossover.sh    # Deploy modules + re-seal the bundle
│   ├── create-bottle.sh          # Bottle creation / reconfiguration
│   ├── package.sh                # Package built modules
│   ├── apply-modules.sh          # Apply packaged modules
│   ├── launch-endfield.sh        # Direct launch (unsupported; reference only)
│   ├── notproton-register.sh     # Steam/NotProton integration
│   ├── 01-capture-failure.sh     # Failure capture helper
│   ├── test-finewine-runtime.sh  # Runtime test harness
│   ├── test-moltenvk-raytracing.sh
│   ├── bench-finewine-runtime.sh
│   └── lib/                      # Shared helpers
│       ├── fex-pkg_resources.py
│       └── menu-helper.sh
│
├── patcher-app/                  # FineWine Patcher.app (SwiftPM)
│   ├── Package.swift
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift   # Core patch/swap engine
│   │   ├── ContentView.swift     # SwiftUI UI
│   │   ├── ModChain.swift        # EFMI mod-chain phase
│   │   ├── D3DMetalRepair.swift  # D3DMetal glue mismatch repair
│   │   ├── ArmNtdllFix.swift     # ARM ntdll binary patching
│   │   └── ArmEmulatorIdentity.swift
│   ├── Tests/FineWinePatcherTests/
│   │   └── ModChainTests.swift
│   ├── scripts/
│   │   ├── verify-app-payload.py
│   │   └── check-telemetry-privacy.py
│   └── build-app.sh
│
├── tests/                        # Cross-cutting tests
│   └── test-msync-waitall.py
│
├── docs/                         # User guides + engineering write-up
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── notproton.md
│   ├── performance.md
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/      # Numbered research/engineering docs (00–25)
│
├── mod-injection/                # XXMI/EFMI modding research (docs only)
├── research/                     # Compatibility-layer research notes
│
└── .github/
    ├── workflows/
    │   ├── build.yml
    │   ├── nightly.yml
    │   └── update-wiki.yml
    └── scripts/
        ├── update-issue-version-dropdowns.py
        ├── validate-issue-version.py
        ├── post-bluesky-thread.py
        ├── announce-discord-release.py
        ├── generate-wiki.py
        └── generate-release-notes.py
```text

### 2.2 Runtime architecture

The patched Wine is **minimal and 64-bit-only**. Only three core modules are swapped into a copy of CrossOver; everything else (graphics

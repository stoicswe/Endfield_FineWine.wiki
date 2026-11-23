# Endfield_FineWine — Development Documentation

> **Project:** Endfield_FineWine
> **Purpose:** Run *Arknights: Endfield* (and other Windows games) on Apple Silicon macOS
> **Components:** FineWine (standalone menu-bar app + own Wine runtime) and FineWine Patcher (patches a licensed CrossOver 26.3)
> **Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Table of Contents

1. [Introduction & Scope](#1-introduction--scope)
2. [Architecture & Project Structure](#2-architecture--project-structure)
3. [Development Environment Setup](#3-development-environment-setup)
4. [Building the Project](#4-building-the-project)
5. [Coding Standards & Guidelines](#5-coding-standards--guidelines)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Release Process](#9-release-process)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Contributing Guidelines](#11-contributing-guidelines)
12. [Development Tools & Links](#12-development-tools--links)

---

## 1. Introduction & Scope

Endfield_FineWine is a compatibility project that makes **Arknights: Endfield** run on Apple Silicon Macs. It contains two independent but related products:

| | **FineWine** (standalone) | **FineWine Patcher** |
|---|---|---|
| What it is | Its own app and Wine runtime | Patches for a CrossOver you own |
| Needs CrossOver | No | Yes, 26.3 (or ARM preview), licensed |
| Needs Rosetta 2 | No (x64 via FEX) | Yes for the x64 variant |
| macOS | 26 or newer | 15 or newer |
| State | Beta | Established way to play |

### 1.1 What the project actually solves

The game is blocked by three independent layers, each addressed by a distinct part of the codebase:

1. **VMProtect / TenProtect ("tpshell") protector** in `EndfieldBase.dll` — fixed by Rosetta 2 signal-handling patches (`patches/x64/stage1-macos/`).
2. **ACE (Anti-Cheat Expert)** — fixed by ported dw-proton patches (`patches/x64/stage2-dwproton/`).
3. **Graphics translation** — DirectX 11 → Metal via DXMT/D3DMetal, or Vulkan via MoltenVK.

### 1.2 Ethical scope (read before contributing)

- Own the game. This is compatibility work (same category as Valve's Proton).
- **No in-game advantage, no modified game logic, no DRM circumvention.**
- The repository does **not** contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.
- Running a game in an unsupported configuration may violate its Terms of Service.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 2. Architecture & Project Structure

### 2.1 High-level architecture

```mermaid
flowchart TD
    subgraph Apps["Swift Applications"]
        FW["FineWine.app<br/>(menu bar, own runtime)"]
        FP["FineWine Patcher.app<br/>(patches CrossOver)"]
    end

    subgraph Core["Shared Swift Core"]
        FWC["FineWineCore<br/>(prefixes, NSIS, CJK fonts,<br/>snapshots, drives)"]
    end

    subgraph Runtime["Wine Runtime (built from this repo)"]
        WINE["ARM64 Wine 11.21"]
        FEX["FEX (x64 + 32-bit emulation)"]
        DXMT["DXMT (D3D10/11 → Metal)"]
        MVK["MoltenVK (Vulkan → Metal)"]
        DXVK["DXVK (D3D9 → Vulkan)"]
    end

    subgraph Patches["patches/"]
        P1["x64/stage1-macos<br/>(Rosetta fixes)"]
        P2["x64/stage2-dwproton<br/>(ACE, misc, em-backports)"]
        P3["ARM<br/>(CrossOver ARM)"]
        P4["runtime, fex, dxmt,<br/>moltenvk, dxvk"]
    end

    FW --> FWC
    FP --> FWC
    FW --> Runtime
    Patches --> Runtime
    Patches --> FP
```yaml

### 2.2 Repository layout

```python
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml              # Wine CI builds
│   │   ├── nightly.yml            # Nightly builds
│   │   └── update-wiki.yml        # Wiki generation from docs/
│   └── scripts/                   # Python automation (see §2.4)
├── docs/                          # User guides + engineering write-ups
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── finewine-runtime-format.md
│   ├── notproton.md
│   └── project-information/       # Numbered engineering docs (00–33)
├── finewine-app/                  # Standalone menu-bar app (SwiftPM)
│   ├── Sources/FineWineCore/      # Shared core library
│   └── Sources/...
├── patcher-app/                   # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   ├── D3DMetalRepair.swift
│   │   └── ...
│   ├── Tests/FineWinePatcherTests/
│   └── scripts/
│       ├── verify-app-payload.py
│       └── check-telemetry-privacy.py
├── patches/                       # Wine patch inventory (LGPL)
│   ├── README.md                  # Every patch + provenance
│   ├── x64/
│   │   ├── stage1-macos/          # Our Rosetta 2 fixes
│   │   ├── stage2-dwproton/       # misc, em-backports, ace-core
│   │   └── moltenvk/
│   ├── ARM/                       # CrossOver ARM patches
│   ├── runtime/                   # FineWine runtime patches (0001–0056)
│   ├── fex/                       # FEX patches
│   ├── dxmt/                      # DXMT patches
│   ├── moltenvk/                  # MoltenVK patches
│   └── dxvk/                      # DXVK patches
├── scripts/                       # Build / deploy / test shell scripts
│   ├── build-wine.sh
│   ├── build-wine-arm.sh
│   ├── build-finewine-runtime.sh
│   ├── build-fex.sh
│   ├── build-dxmt.sh
│   ├── build-moltenvk.sh
│   ├── build-dxvk.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   ├── test-finewine-runtime.sh
│   ├── 01-capture-failure.sh
│   └── lib/                       # Shared helpers (fex-pkg_resources.py, etc.)
├── tests/
│   ├── runtime/                   # C test programs (suite32, d3d11, etc.)
│   ├── moltenvk/                  # Ray tracing / MetalFX tests
│   └── test-msync-waitall.py
├── mod-injection/                 # XXMI/EFMI research sub-package
├── research/                      # Compatibility-layer research notes
├── CONTRIBUTING.md
└── README.md
```javascript

### 2.3 The two runtime models

**FineWine (standalone)** uses a `runtime.json` descriptor (see `docs/finewine-runtime-format.md`) that tells the app what a Wine build is and how to start it. Two layouts are supported:

- **Build + description together** — `runtime.json` at the root of the Wine build.
- **Description by itself** — a folder with only `runtime.json`, whose `root` points at the build.

**FineWine Patcher** performs a *surgical module swap* into a copy of CrossOver. Only these modules are replaced:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 backported NT kernel functions |
| `lsass.exe` | `lib/wine/x86_64-windows/` | ACE-CORE process-list requirement |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts `lsass.exe` |
| `wineserver` | `bin/` + `CrossOver-Hosted Application/` | Token/directory kernel objects |

### 2.4 Python automation scripts

The Python scripts are **stdlib-only** (the project declares no Python dependencies):

| Script | Purpose |
|---|---|
| `patcher-app/scripts/verify-app-payload.py` | Validates the patched app's payload modules |
| `patcher-app/scripts/check-telemetry-privacy.py` | Audits telemetry/privacy behaviour |
| `tests/test-msync-waitall.py` | MSync wait-all regression test |
| `tests/runtime/make-icons.py` | Generates test icons |
| `scripts/lib/fex-pkg_resources.py` | FEX packaging helper |
| `.github/scripts/update-issue-version-dropdowns.py` | Maintains issue template dropdowns |
| `.github/scripts/validate-issue-version.py` | Validates version fields in issues |
| `.github/scripts/announce-discord-release.py` | Discord release announcement |
| `.github/scripts/generate-release-notes.py` | Release note generation |
| `.github/scripts/post-bluesky-thread.py` | Bluesky release thread |

---

## 3. Development Environment Setup

### 3.1 Hardware & OS requirements

| | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not** supported. |
| **macOS** | 15 (Sequoia)+ for the Patcher; **26+** for FineWine standalone |
| **Rosetta 2** | Required for the x64 variant: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (Wine 11.0 ABI match) for the Patcher |
| **Disk** | ~5 GB for the build tree; build takes ~20–60 min |

### 3.2 Toolchain installation

```bash

# Xcode command-line tools

xcode-select --install

# Homebrew (Apple Silicon: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# bison must be >= 3.0 and ahead of system bison (2.3) on PATH

export PATH="$(brew --prefix bison)/bin:$PATH"
which bison   # must NOT be /usr/bin/bison
```python

> [!IMPORTANT]
> The #1 documented build failure is **bison**. Homebrew's bison must be ≥ 3.0 and ahead of macOS's system bison (2.3) on `PATH`, or `configure` dies — often *after* a multi-hour build.

### 3.3 Cloning and initial setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify the environment

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```bash

### 3.4 Swift app development

Both apps are SwiftPM packages:

```bash

# FineWine standalone app

cd finewine-app
swift build
swift test

# FineWine Patcher

cd patcher-app
swift build
swift test
```text

### 3.5 Environment variables used during development

| Variable | Used by | Meaning |
|---|---|---|
| `CX_LOG` | CrossOver wrapper | Full log path; enables default channels |
| `CX_DEBUGMSG` | CrossOver wrapper | Debug channels (replaces `WINEDEBUG`) |
| `WINEDEBUG` | Wine | Per-process channels, e.g. `endfield.exe:+ntdll` |
| `GPTK_DIR` | `swap-into-crossover.sh` | Path to GPTK `

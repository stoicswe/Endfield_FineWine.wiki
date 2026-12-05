# Endfield_FineWine — Development Documentation

Comprehensive guide for developers working on **Endfield_FineWine**, the project that runs *Arknights: Endfield* (and other Windows games) on Apple Silicon macOS.

> **Two projects, one repository.** Read [Architecture](#3-project-structure--architecture) first — the build, test and review rules differ between them.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure & Architecture](#3-project-structure--architecture)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Build Processes](#5-build-processes)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Release Process](#9-release-process)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Contributing Guidelines](#11-contributing-guidelines)
12. [Development Tools & Links](#12-development-tools--links)

---

## 1. Overview

Endfield_FineWine contains two independent products that share a goal — running Windows games on Apple Silicon:

| | **FineWine (standalone)** | **FineWine Patcher** |
|---|---|---|
| What it is | Menu bar app with its own Wine runtime | Patches a copy of a licensed CrossOver |
| Games | Many (Endfield, Control Resonant, ZZZ, Genshin, Cities: Skylines II, …) | Arknights: Endfield only |
| Needs CrossOver | No | Yes — 26.3 (or ARM preview), licensed |
| Needs Rosetta 2 | No (x64 runs through FEX) | Yes, for the x64 variant |
| macOS | 26 or newer | 15 or newer |
| State | Beta | Established |
| Code | `finewine-app/`, `patches/runtime/`, `patches/fex/`, `patches/dxmt/`, … | `patcher-app/`, `patches/x64/`, `patches/ARM/` |

**Scope & ethics (binding on all contributions):** own the game; this is compatibility work in the same category as Valve's Proton. No in-game advantage, no modified game logic, no DRM circumvention, no anti-cheat defeat. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## 2. Development Environment Setup

### 2.1 Hardware and OS requirements

| Requirement | Notes |
|---|---|
| **Apple Silicon Mac** (M1–M5) | Intel is not supported |
| **macOS 15 (Sequoia)+** | Tested on 26.5 and 27.x. KosmicKrisp needs **macOS 26+** |
| **RAM** | 16 GB minimum for play-testing; 24 GB+ recommended for building and running games |
| **Disk** | ~5 GB for the build tree, plus ~1 GB per Wine prefix |
| **Cooling** | MacBook Air works but throttles; MacBook Pro / Studio / mini recommended |

### 2.2 Toolchain

```bash

# 1. Xcode Command Line Tools

xcode-select --install

# 2. Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Rosetta 2 — required for the x64 (CrossOver-patched) track only

softwareupdate --install-rosetta --agree-to-license

# 4. Build dependencies

brew install bison mingw-w64 meson pkg-config cmake ninja
brew install freetype gnutls molten-vk sdl2
brew install llvm          # llvm-mingw / KosmicKrisp build tools
brew install osslsigncode  # signs nvngx.dll for the Streamline DLSS path
```bash

> ⚠️ **The #1 documented build failure is `bison`.** macOS ships bison 2.3; Wine needs ≥ 3.0. Verify:
> ```bash
> which bison          # must NOT be /usr/bin/bison
> bison --version      # must be >= 3.0
> ```
> If wrong, prepend Homebrew's bin: `export PATH="/opt/homebrew/opt/bison/bin:$PATH"`.

### 2.3 CrossOver (Patcher track only)

Install a **licensed** CrossOver **26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped Wine modules must match the build's Wine 11.0 ABI.

```bash

# Confirm what you have

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```python

### 2.4 Clone and sanity-check

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Python tooling used by CI and the patcher

python3 --version        # 3.11+ recommended
python3 -m pip install --user -r .github/scripts/requirements.txt 2>/dev/null || true

# Swift toolchain (ships with Xcode CLT)

swift --version
```python

### 2.5 Environment variables worth knowing

| Variable | Used by | Effect |
|---|---|---|
| `CX_LOG` | CrossOver wrapper | Full log to a file; enables the default channel set |
| `CX_DEBUGMSG` | CrossOver wrapper | Choose debug channels (overrides `WINEDEBUG`) |
| `WINEDEBUG` | Wine | Ignored by CrossOver's wrapper — use `--debugmsg` |
| `GPTK_DIR` | `swap-into-crossover.sh` | Point at a mounted GPTK `redist/lib/external` |
| `SKIP_GPTK=1` | `swap-into-crossover.sh` | Rebuild with stock D3DMetal 3.0 |
| `KOSMICKRISP=0\|1\|try` | `build-finewine.sh` | Include/exclude/attempt KosmicKrisp |
| `FINEWINE_HOME` | `finewine-app` | Override `~/Library/Application Support/FineWine` (tests) |
| `FINEWINE_TEST_FULLSCREEN=1` | test suite | Run the full-screen tests (takes over the display) |
| `FINEWINE_TEST_NOTIFICATIONS=1` | test suite | Run the balloon/notification check |

---

## 3. Project Structure & Architecture

### 3.1 Repository map

```yaml
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml                    # Wine CI build (badge)
│   │   ├── nightly.yml                  # Nightly builds (badge)
│   │   ├── update-wiki.yml              # Wiki generation (badge)
│   │   ├── build-finewine-full.yml      # Full runtime + app, KosmicKrisp required
│   │   └── build-finewine.yml           # App only
│   └── scripts/
│       ├── announce-discord-release.py
│       ├── generate-release-notes.py
│       ├── generate-wiki.py
│       ├── update-issue-version-dropdowns.py
│       ├── validate-issue-version.py
│       └── post-bluesky-thread.py
├── finewine-app/                        # Standalone menu bar app (SwiftPM)
│   ├── Sources/FineWineCore/            # Model, prefix service, launch planner
│   ├── Sources/FineWine/                # SwiftUI/AppKit UI
│   ├── Tests/FineWineCoreTests/
│   └── scripts/build-app.sh
├── patcher-app/                         # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/         # PatcherEngine, ModChain, D3DMetalRepair
│   ├── Tests/FineWinePatcherTests/
│   └── scripts/
│       ├── verify-app-payload.py
│       └── check-telemetry-privacy.py
├── patches/                             # Every Wine / layer patch (see patches/README.md)
│   ├── x64/stage1-macos/                # The two Rosetta 2 signal fixes
│   ├── x64/stage2-dwproton/             # dw-proton ACE set + ace-core/
│   ├── ARM/                             # CrossOver ARM payload patches
│   ├── runtime/                         # FineWine runtime patches (0001–0125)
│   ├── fex/                             # FEX emulator patches
│   ├── dxmt/  moltenvk/  kosmickrisp/   # Graphics layer patches
│   ├── vkd3d-proton/  dxvk/  mtld3d/  gldirect/
│   └── spike-32bit/                     # Superseded 32-bit spike
├── scripts/                             # Build / deploy / test / launch
│   ├── build-wine.sh                    # x64 CrossOver Wine (Patcher track)
│   ├── build-wine-arm.sh                # ARM payload
│   ├── build-finewine-runtime.sh        # FineWine runtime (fetch/apply/build/package)
│   ├── build-finewine.sh                # Orchestrator (all layers)
│   ├── build-fex.sh  build-dxmt.sh  build-moltenvk.sh
│   ├── build-dxvk.sh  build-mtld3d.sh  build-gldirect.sh
│   ├── build-kosmickrisp.sh  build-vkd3d-proton.sh
│   ├── swap-into-crossover.sh           # Deploy into a CrossOver copy
│   ├── create-bottle.sh                 # Bottle setup
│   ├── launch-endfield.sh               # Direct launch (unsupported)
│   ├── package.sh  apply-modules.sh
│   ├── test-finewine-runtime.sh         # The runtime test suite
│   ├── bench-finewine-runtime.sh
│   ├── notproton-register.sh
│   └── lib/                             # Shared helpers (check-runtime-compat.sh, …)
├── tests/
│   ├── runtime/                         # C test programs + make-icons.py
│   ├── moltenvk/                        # Native MoltenVK tests
│   └── test-msync-waitall.py
├── docs/                                # User guides + engineering write-ups
│   ├── installation.md  troubleshooting.md  technical.md
│   ├── graphics-performance.md

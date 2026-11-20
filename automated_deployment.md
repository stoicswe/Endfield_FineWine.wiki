# Endfield_FineWine — Development Documentation

> **Audience:** contributors, maintainers, and anyone building, testing, or extending the project.
> **Companion documents:** [`README.md`](../README.md) (user quick start), [`docs/`](../docs/) (user guides and engineering write-ups), [`patches/README.md`](../patches/README.md) (patch inventory), [`scripts/README.md`](../scripts/README.md) (script reference), [`patcher-app/README.md`](../patcher-app/README.md), [`finewine-app/README.md`](../finewine-app/README.md).

---

## Table of contents

1. [What you are developing](#1-what-you-are-developing)
2. [Repository layout](#2-repository-layout)
3. [Development environment setup](#3-development-environment-setup)
4. [Architecture](#4-architecture)
5. [Coding standards and guidelines](#5-coding-standards-and-guidelines)
6. [Build processes](#6-build-processes)
7. [Testing](#7-testing)
8. [CI/CD pipeline](#8-cicd-pipeline)
9. [Release process](#9-release-process)
10. [Debugging and troubleshooting](#10-debugging-and-troubleshooting)
11. [Code review procedures](#11-code-review-procedures)
12. [Contributing](#12-contributing)
13. [Development tools and links](#13-development-tools-and-links)

---

## 1. What you are developing

Endfield_FineWine is **two products sharing one patch corpus**:

| Product | Directory | What it is | Runtime |
|---|---|---|---|
| **FineWine** (standalone) | `finewine-app/` | A menu-bar app that manages Wine prefixes and runs Windows programs. Ships its own Wine runtime. | Native ARM64 Wine + FEX (x64) + DXMT + MoltenVK. **No CrossOver, no Rosetta 2.** |
| **FineWine Patcher** | `patcher-app/` | A GUI that patches a *copy* of a licensed CrossOver 26.3 so the game's protection and ACE anti-cheat run. | CrossOver's x86_64 Wine under Rosetta 2, with swapped modules. |

Both are **compatibility work**, not DRM circumvention: they change the Wine environment so the game's own anti-cheat services run uninterrupted. See the scope/ethics note in the top-level README before contributing.

**The load-bearing technical work** is a set of Wine patches that fix:

1. Two **Rosetta 2 signal-handling bugs** (`0F 1F` NOP faults; `mov cr3` mis-classified as illegal instruction).
2. The **ACE anti-cheat port** from Linux `dw-proton` (`ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing).
3. The **ACE-CORE regression** (`DriverInit` return-address kernel bits, `lsass.exe` stub, MDL/section-view fixes).
4. **ARM64** equivalents (stack-walk `!func` check, `winemac` alpha shim, `nsi.dll` cancel semantics).
5. The **FineWine runtime** (x18/TEB handling, low-memory shared page, W^X page flipping, MSync, Game Mode, MetalFX/DLSS).

---

## 2. Repository layout

```text
Endfield_FineWine/
├── README.md                     # user-facing overview
├── CONTRIBUTING.md               # contribution rules
├── docs/                         # user guides + engineering write-ups
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── finewine-runtime-format.md
│   └── project-information/      # numbered research/engineering docs (00–30)
├── patches/                      # the Wine patch corpus (LGPL-2.1)
│   ├── README.md                 # every patch and its provenance
│   ├── x64/
│   │   ├── stage1-macos/         # Rosetta fixes, winemac alpha, D3DMetal glue
│   │   ├── stage2-dwproton/      # misc/, em-backports/, ace-core/
│   │   └── moltenvk/
│   ├── ARM/                      # stage1-macos/, ace-core/, misc/, winemac-shim/
│   ├── runtime/                  # FineWine runtime patches (0001–0036+)
│   ├── fex/                      # FEX patches (0001–0009)
│   ├── dxmt/                     # DXMT patches (0001–0004)
│   └── moltenvk/                 # ray tracing, MetalFX (0001–0004)
├── scripts/                      # build / deploy / test / capture
│   ├── build-wine.sh             # x64 CrossOver Wine (deps|fetch|apply|configure|build|all)
│   ├── build-wine-arm.sh         # ARM payload (ARM_WINE_TAG=wine-11.21)
│   ├── build-finewine-runtime.sh # standalone runtime (Wine 11.21 + FEX + DXMT + MoltenVK)
│   ├── build-fex.sh
│   ├── build-dxmt.sh
│   ├── build-moltenvk.sh         # MVK_FLAVOR=finewine, MVK_ARCH=aarch64
│   ├── swap-into-crossover.sh    # deploy modules + GPTK + MoltenVK + mod chain
│   ├── create-bottle.sh          # bottle settings (MSYNC/BACKEND/UPDATE/METAL_HUD)
│   ├── launch-endfield.sh        # direct launch (unsupported; DEBUG/GFXARGS)
│   ├── package.sh
│   ├── apply-modules.sh
│   ├── fetch-wine-patches.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   ├── test-finewine-runtime.sh
│   ├── test-moltenvk-raytracing.sh
│   ├── bench-finewine-runtime.sh
│   └── lib/                      # menu-helper.sh, make-game-loader.sh,
│                                 # build-steam-helper.sh, fex-pkg_resources.py
├── patcher-app/                  # SwiftPM GUI (FineWine Patcher.app)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   ├── D3DMetalRepair.swift
│   │   ├── ArmNtdllFix.swift
│   │   ├── ArmEmulatorIdentity.swift
│   │   └── ContentView.swift
│   └── Tests/FineWinePatcherTests/
├── finewine-app/                 # SwiftPM menu-bar app
│   ├── Sources/FineWineCore/
│   │   ├── NSISArchive.swift / NSISScript.swift
│   │   ├── CJKFonts.swift
│   │   ├── PrefixSettings.swift / PrefixService.swift
│   │   ├── SystemProcessRunner.swift
│   │   ├── FolderCopy.swift
│   │   └── LaunchPlanner.swift
│   └── Tests/
├── tests/
│   ├── test-msync-waitall.py
│   ├── runtime/                  # C test programs (d3d9/11/12, vulkan, x64-stress, …)
│   └── moltenvk/                 # raytracing.c, rtpipeline.c, metalfx.c
├── mod-injection/                # research sub-package (XXMI/EFMI)
├── runtime-extras/steam-helper/  # steam.c
└── .github/
    ├── workflows/                # build.yml, nightly.yml, update-wiki.yml
    └── scripts/                  # release notes, wiki, Discord/Bluesky, issue forms
```yaml

---

## 3. Development environment setup

### 3.1 Host requirements

| Requirement | Notes |
|---|---|
| **Apple Silicon Mac** | M1–M5. Intel is not supported. |
| **macOS 15+** (26/27 for the standalone runtime) | The FineWine runtime needs macOS 26+ for Metal 4-adjacent features; the patched CrossOver works on 15+. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Full Xcode** | Needed only for `build-moltenvk.sh` (Metal shader compiler). |
| **Homebrew** (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` — required for the x64 CrossOver path. |
| **CrossOver 26.3** (licensed) | Only for the Patcher path. Download from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Python 3.9+** | For `.github/scripts/*.py` and `tests/test-msync-waitall.py`. |
| **Swift 5.9+** | Ships with Xcode; used by both apps (SwiftPM). |

### 3.2 Toolchain packages

```bash

# Wine build toolchain (x64 and ARM)

brew install bison mingw-w64 meson pkg-config llvm lld

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Ensure Homebrew's bison (>= 3.0) wins over macOS's 2.3

export PATH="$(brew --prefix bison)/bin:$PATH"
which bison   # must NOT be /usr/bin/bison
```bash

> **Known trap:** a stale system `bison` (2.3) fails `configure` *after* a long build with "Your bison version is too old". Always verify `which bison` first.

### 3.3 Clone and first build

```bash
git clone https://github.com/<your-fork>/Endfield_FineWine.git
cd Endfield_FineWine

# x64 CrossOver Wine (the Patcher path) — ~20–60 min

./scripts/build-wine.sh all

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh
```text

For the standalone

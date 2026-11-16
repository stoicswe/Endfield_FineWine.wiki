# Endfield_FineWine — Developer Documentation

> **Audience:** contributors, maintainers, and anyone building, testing, or reviewing changes to this repository.
> **Not the right doc?** End users should start with the [README](../README.md), [docs/installation.md](../docs/installation.md), and [docs/troubleshooting.md](../docs/troubleshooting.md).

Endfield_FineWine is a **compatibility-engineering project**: a set of Wine patches, build/deploy scripts, a macOS GUI patcher, and the engineering write-up that lets *Arknights: Endfield* run on Apple Silicon through a custom-patched CrossOver Wine.

It is **not** a game distribution. The repository contains no Wine, no CrossOver, no Apple Game Porting Toolkit, and no game binaries — you supply licensed copies of each.

---

## Table of contents

1. [Repository at a glance](#1-repository-at-a-glance)
2. [Development environment setup](#2-development-environment-setup)
3. [Project structure and architecture](#3-project-structure-and-architecture)
4. [Coding standards and guidelines](#4-coding-standards-and-guidelines)
5. [Testing procedures](#5-testing-procedures)
6. [CI/CD pipeline](#6-cicd-pipeline)
7. [Build and release processes](#7-build-and-release-processes)
8. [Debugging and troubleshooting (developer)](#8-debugging-and-troubleshooting-developer)
9. [Code review procedures](#9-code-review-procedures)
10. [Contribution guidelines](#10-contribution-guidelines)
11. [Development tools and references](#11-development-tools-and-references)

---

## 1. Repository at a glance

| Attribute | Value |
|---|---|
| **Primary language(s)** | Shell (build/deploy), Swift (patcher GUI), Python (CI + verification), C (Wine patches) |
| **Target platform** | Apple Silicon macOS 15+ (tested on 26.5 / 27.0) |
| **Runtime dependency** | Licensed **CrossOver 26.3** (Wine 11.0 ABI) |
| **Build output** | `CrossOver_Endfield_Patch.app` + `FineWine Patcher.app` |
| **Tests** | Yes — Swift unit tests, Python tests, runtime integration tests |
| **CI/CD** | Yes — `build.yml`, `nightly.yml`, `update-wiki.yml` |
| **Tooling license** | GPL-3.0-or-later |
| **Patch license** | LGPL-2.1-or-later (Wine derivative work — cannot be relicensed) |

### The one-sentence architecture

> Build a **minimal 64-bit-only Wine** from CrossOver's published source, apply the **Rosetta 2 signal fixes** and the **dw-proton anti-cheat port**, then **surgically swap only the affected modules** into a copy of `CrossOver.app` and re-seal the bundle.

Everything else in the repo exists to make that reproducible, testable, and safe to ship.

---

## 2. Development environment setup

### 2.1 Hardware and OS requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M1–M5). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Reference machines: macOS 26.5, 27.0. |
| **Rosetta 2** | Required — the patched Wine is x86_64. |
| **Cooling** | Actively cooled Mac required for *testing gameplay*. MacBook Air is unsuitable (no fan). |
| **Disk** | ~5 GB for the build tree, plus a CrossOver install and a game install. |
| **Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner. |

```bash

# Rosetta 2 (one-time)

softwareupdate --install-rosetta --agree-to-license

# Verify

uname -m                 # arm64
arch -x86_64 uname -m    # x86_64  ← must work
```bash

### 2.2 Required toolchain

```bash
xcode-select --install          # Xcode Command Line Tools (clang, make, codesign, install_name_tool)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

`./scripts/build-wine.sh deps` installs the rest via Homebrew. The set is roughly:

| Package | Why |
|---|---|
| `bison` | Wine's parser generator. **Must be ≥ 3.0 and ahead of `/usr/bin/bison` (2.3) on `PATH`** — the single most common build failure. |
| `mingw-w64` | Cross-compiles the Windows-side PE modules. |
| `meson`, `ninja`, `pkg-config` | Build system for Wine subprojects. |
| `flex`, `make`, `git` | Baseline. |
| `freetype`, `gnutls`, `molten-vk`, `sdl2` | Runtime libraries (only needed for full builds; the minimal swap build does not bundle them). |

> **No `cx-llvm` / `win32on64` required.** Endfield is 64-bit only, so the build uses the **standard toolchain** and sidesteps the (now-unavailable) patched CrossOver clang. See [docs/project-information/04-building-crossover-wine.md](../docs/project-information/04-building-crossover-wine.md).

### 2.3 Clone and bootstrap

```bash
git clone https://github.com/<you>/Endfield_FineWine.git
cd Endfield_FineWine

# Sanity-check the toolchain before the long build

which bison          # must NOT be /usr/bin/bison
bison --version      # >= 3.0
```bash

### 2.4 First build (the long path)

```bash

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

Or step by step, which is what you want when something breaks:

```bash
./scripts/build-wine.sh deps       # Homebrew packages
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply the full patch series
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```python

**Build UI:** the scripts render a live terminal dashboard (step checklist, progress bars, log tail). Full logs always land in `build/<step>.log`. Piped output / CI gets the plain log automatically; force it with:

```bash
NO_UI=1 ./scripts/build-wine.sh all
```python

### 2.5 Deploy to a patched app

```bash
./scripts/swap-into-crossover.sh

# -> /Applications/CrossOver_Endfield_Patch.app

```bash

This copies `/Applications/CrossOver.app`, swaps the patched modules, injects the `LC_RPATH`, re-seals the bundle ad-hoc, verifies it, and moves it into place.

### 2.6 Create a bottle and install the game

```bash
./scripts/create-bottle.sh

# "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

```python

> **Order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every launcher it creates with the creating app's bundle identifier, so a bottle made in the stock app keeps opening the stock app.

### 2.7 Recommended editor setup

| Tool | Purpose |
|---|---|
| **Xcode** (full) | Required for `swift test`, `swift build`, and the MoltenVK build (`scripts/build-moltenvk.sh` needs full Xcode, not just CLT). |
| **VS Code / Cursor** | Shell + Python + Markdown. Recommended extensions: ShellCheck, Swift, Python, markdownlint. |
| **ShellCheck** | `brew install shellcheck` — run over `scripts/` before opening a PR. |
| **swift-format** | `brew install swift-format` — the patcher app is formatted with it. |

---

## 3. Project structure and architecture

### 3.1 Top-level layout

```text
Endfield_FineWine/
├── README.md                     # user-facing quick start
├── CONTRIBUTING.md               # contribution rules
├── LICENSE                       # GPL-3.0-or-later (tooling)
│
├── patches/                      # Wine patch series (LGPL-2.1-or-later)
│   ├── README.md                 # patch inventory + provenance
│   ├── x64/
│   │   ├── stage1-macos/         # our Rosetta 2 signal fixes + winemac alpha + swapchain
│   │   ├── stage2-dwproton/      # ported dw-proton anti-cheat set
│   │   │   ├── misc/             # int3 dispatcher spoof, NtDelayExecution QPC, wdfldr
│   │   │   ├── em-backports/     # ntoskrnl.exe implementations
│   │   │   └── ace-core/         # ACE-CORE driver support (0001–0019)
│   │   └── moltenvk/             # patched MoltenVK (Vulkan renderer fixes)
│   ├── ARM/                      # CrossOver ARM (aarch64) patch series
│   │   ├── stage1-macos/
│   │   └── winemac-shim/         # runtime-injected launcher-alpha library
│   ├── runtime/                  # upstream-Wine runtime patches (FineWine.app)
│   ├── fex/                      # FEX x64 translator patches
│   ├── dxmt/                     # DXMT patches (MetalFX, D3D12 coexistence)
│   └── moltenvk/                 # ray tracing + MetalFX patches
│
├── scripts/                      # build / deploy / test / capture
│   ├── build-wine.sh             # the main build driver
│   ├── build-wine-arm.sh         # ARM payload build
│   ├── build-finewine-runtime.sh # upstream Wine runtime (FineWine.app)
│   ├── build-moltenvk.sh
│   ├── build-fex.sh
│   ├── build-dxmt.sh
│   ├── swap-into-crossover.sh    # deploy + re-seal + optional mod chain
│   ├── create-bottle.sh
│   ├── launch-endfield.sh        # reference direct launch (unsupported)
│   ├── package.sh                # assemble release artifacts
│   ├── apply-modules.sh
│   ├── notproton-register.sh
│   ├── test-finewine-runtime.sh
│   ├── test-moltenvk-raytracing.sh
│   ├── bench-finewine-runtime.sh
│   ├── 01-capture-failure.sh     # failure-log capture helper
│   ├── fetch-wine-patches.sh
│   └── lib/                      # shared helpers
│       ├── fex-pkg_resources.py
│       ├── menu-helper.sh
│       ├── make-game-loader.sh
│       └── build-ste

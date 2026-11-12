# Endfield_FineWine — Developer Documentation

**Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine.

> ⚠️ **Scope & ethics:** This is compatibility work — the same category as Valve's Proton on Linux. It does **not** bypass anti-cheat, modify game logic, or circumvent DRM. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure & Architecture](#3-project-structure--architecture)
4. [Build & Release Process](#4-build--release-process)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Coding Standards & Guidelines](#7-coding-standards--guidelines)
8. [Contribution Guidelines](#8-contribution-guidelines)
9. [Debugging & Troubleshooting](#9-debugging--troubleshooting)
10. [Development Tools & Resources](#10-development-tools--resources)

---

## 1. Project Overview

### 1.1 What This Is

Endfield_FineWine is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

| Aspect | Details |
|---|---|
| **Name** | Endfield_FineWine |
| **Target** | Arknights: Endfield on Apple Silicon (M-series) macOS |
| **Base** | CrossOver 26.3 (Wine 11.0), x86_64 under Rosetta 2 |
| **Latest Release Patcher** | [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Project Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **Status** | ✅ Working — game reaches login screen and is playable |

### 1.2 What It Solves

Endfield was rated *"Installs, Will Not Run"* by CodeWeavers. The blocker was three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`) — Rosetta 2 faults on multi-byte `0F 1F` NOPs, causing collided-unwind stack overflow.
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-CORE*.sys`) — privileged `mov cr3` opcode mis-classification, missing `ntoskrnl.exe` exports, timing-sensitive waits.
3. **Graphics translation** — Unity IL2CPP rendering via D3DMetal/DXMT to Apple Silicon Metal.

### 1.3 Quick Start

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build patched Wine (deps → fetch → patch → configure → build)
./scripts/swap-into-crossover.sh     # 2. deploy into /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # 3. create "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver
```python

**GUI option:** Use the latest release **FineWine Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). **Create Patched Copy…** produces the patched CrossOver; **Automated Setup…** does the full fresh install.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

---

## 2. Development Environment Setup

### 2.1 Hardware & OS Requirements

| Requirement | Minimum | Tested |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro (12-core, 24 GB), M3, base M4 (16 GB) |
| **macOS** | 15 (Sequoia) | 27.0, 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | 26.2 / 26.3 |
| **Xcode CLT / Homebrew** | Required | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB build tree | ~10 min on 10-core M4 (1.5–2.5 h cold on 3-vCPU CI) |

> [!WARNING]
> **MacBook Air is OFF-LIMITS** — no active cooling. Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### 2.2 Toolchain Dependencies

```bash

# Core build toolchain

brew install bison flex mingw-w64 meson pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Verification & packaging

brew install git zip
```bash

**Critical:** `bison` must be **≥ 3.0** and ahead of macOS's system `bison` (2.3) on PATH:

```bash
which bison          # must NOT be /usr/bin/bison
bison --version      # 3.x or newer
```python

### 2.3 Building CrossOver's Wine from Source

The build produces **x86_64 Wine binaries under Rosetta 2** — this is exactly where the dw-proton `#ifdef __x86_64__` int3 hack compiles.

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Step-by-step (useful for debugging failures)

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

**No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.

> [!NOTE]
> The build scripts render a live dashboard in the terminal (step checklist, progress bars, scrolling log tail). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

### 2.4 CrossOver ARM (Experimental)

CrossOver Preview ARM (build 27.0.0.41303, Wine 11.21) runs Endfield with no Rosetta:

```bash

# ARM build targets Wine 11.21 by default

ARM_WINE_TAG=wine-11.21 ./scripts/build-wine-arm.sh all

# Bottle settings differ from x64 (see graphics-performance.md)

# Graphics backend: Auto (no CX_GRAPHICS_BACKEND)

# MSync: Off (WINEMSYNC = "0")

# Renderer: Vulkan via MoltenVK (not DXMT)

```text

⚠️ **ACE's kernel drivers don't load on ARM.** The game still logged in and played in testing, with no ACE message, but longer sessions are untested.

---

## 3. Project Structure & Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── generate-wiki.py
│   │   ├── validate-issue-version.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-release-notes.py
│   │   └── post-bluesky-thread.py
│   └── workflows/                  # GitHub Actions workflows
├── docs/                           # User-facing guides
│   ├── performance.md
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   └── notproton.md
├── patcher-app/                    # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ContentView.swift
│   │   │   └── ModChain.swift
│   ├── Tests/
│   │   └── FineWinePatcherTests/
│   └── README.md
├── patches/                        # Wine patch inventory (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/           # Our Rosetta 2 fixes
│   │   └── stage2-dwproton/        # dw-proton ACE ports + ace-core
│   ├── ARM/                        # CrossOver ARM patches
│   └── README.md
├── scripts/                        # Build/swap/bottle/launch/capture scripts
│   ├── build-wine.sh
│   ├── build-wine-arm.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   └── lib/
├── tests/                          # Test suite
│   └── test-msync-waitall.py
├── project-information/            # Engineering write-up & research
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
│   ├── 15-launcher-qtwebengine-crash.md
│   ├── 16-launcher-black-margin.md
│   ├── 17-arm-logo-freeze.md
│   ├── 18-d3dmetal-glue-mismatch.md
│   ├── 19-arm-wine-11.21.md
│   └── README.md
├── mod-injection/                  # XXMI/EFMI modding research (documentation only)
├── research/
│   └── Windows_ARM_Translations.md
├── LICENSE
└── README.md
```html

### 3.2 Core Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-CORE*.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17+ backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.3 The Three Patched Modules

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.4 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (`CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap script bakes `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## 4. Build & Release Process

### 4.1 Building the Patched Wine

```bash
./scripts/build-wine.sh all
```javascript

This runs: `deps` → `fetch` → `apply` → `configure` → `build`.

**Configure flags (64-bit only, under Rosetta):**

```bash
CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
./configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x
```bash

### 4.2 Swapping into CrossOver

```bash
./scripts/swap

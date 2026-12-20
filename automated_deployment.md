# FineWine Development Documentation

FineWine enables Windows games—including **Arknights: Endfield**—to run on Apple Silicon Macs. The repository contains two projects:

| Project | What it is | Games | Needs CrossOver | Needs Rosetta 2 | macOS |
|---|---|---|---|---|---|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime | Many (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox) | No | No (x64 runs through FEX) | 26 or newer |
| **FineWine Patcher** | Patches a licensed copy of CrossOver 26.3 | Arknights: Endfield only | Yes, 26.3 (licensed) | Yes, for x64 variant | 15 or newer |

> [!WARNING]
> Both projects are provided as-is. Neither bypasses anti-cheat; they change the Wine environment so the game's own anti-cheat services run uninterrupted. Usage is at your own risk and may violate a game's Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

Project website: [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Contents

- [Development Environment Setup](#development-environment-setup)
- [Project Structure & Architecture](#project-structure--architecture)
- [Coding Standards & Guidelines](#coding-standards--guidelines)
- [Build Process](#build-process)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#ci-cd-pipeline)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
- [Release Process](#release-process)
- [Code Review Procedures](#code-review-procedures)
- [Contribution Guidelines](#contribution-guidelines)
- [Development Tools & Links](#development-tools--links)

---

## Development Environment Setup

FineWine targets Apple Silicon (M-series) Macs. Intel Macs are not supported.

### Prerequisites

| Requirement | Command / Notes |
|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4 or later) |
| **macOS** | 15 (Sequoia) or newer for the Patcher; 26 or newer for the standalone app |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh), installed at `/opt/homebrew` (Apple Silicon) |
| **Rosetta 2** | Required for the Patcher path: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver 26.3** | Licensed install from [codeweavers.com](https://www.codeweavers.com/crossover). Required only for the Patcher path; the standalone app does not need it. |
| **Git** | Included with Xcode CLT or via Homebrew |

### Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Install Build Dependencies

```bash
brew install bison mingw-w64 pkgconf ccache
```bash

Additional dependencies may be required depending on which components you build:

```bash

# For DXVK

brew install meson glslang

# For MoltenVK (full Xcode required)

# See scripts/build-moltenvk.sh

# For KosmicKrisp / Mesa

# SPIRV-Tools, SPIRV-LLVM-Translator, llvm-spirvlib

```bash

### Verify the Environment

```bash

# Check architecture

uname -m          # should print arm64
sysctl -n machdep.cpu.brand_string

# Check Rosetta 2 (Patcher path only)

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Check Xcode CLT

xcode-select -p
```python

---

## Project Structure & Architecture

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # Python automation scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── generate-release-notes.py
│   │   ├── generate-wiki.py
│   │   └── announce-discord-release.py
│   └── workflows/            # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── finewine-app/             # FineWine standalone menu bar app (Swift)
├── patcher-app/              # FineWine Patcher GUI app (Swift)
├── patches/                  # Wine patches (x64, ARM, DXMT, KosmicKrisp, etc.)
├── scripts/                  # Build, deploy, bottle, launch, and test scripts
│   ├── build-wine.sh
│   ├── build-wine-arm.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   └── capture-hang.sh
├── tests/                    # Test suite
│   ├── test-arm64ec-unwind.py
│   ├── test-arm64ec-thunks.py
│   ├── test-msync-waitall.py
│   └── runtime/make-icons.py
├── docs/                     # User-facing documentation
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   ├── troubleshooting.md
│   ├── graphics-performance.md
│   └── project-information/  # Engineering write-ups (00–61)
├── runtime-extras/           # Extra runtime components (steam-bridge, etc.)
└── README.md
```text

### Architecture Overview

#### FineWine Standalone

A menu bar application that manages Wine prefixes and runs Windows programs. Its architecture consists of:

- **Wine 12 (native ARM64)** — The Windows layer with FineWine's own patches
- **FEX** — Runs x64 and 32-bit Windows code on Apple Silicon (no Rosetta 2)
- **DXMT** — Direct3D 10/11 on Metal
- **KosmicKrisp or MoltenVK** — Vulkan on Metal (KosmicKrisp is default for new prefixes on macOS 26)
- **vkd3d or vkd3d-proton** — Direct3D 12 on Vulkan
- **WineD3D, DXVK or mtld3d** — Direct3D 9 and older

#### FineWine Patcher

Patches a copy of CrossOver 26.3 by swapping only the modified Wine modules:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports and ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub required by ACE-CORE |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the `lsass.exe` stub at boot |
| `rundll32.exe` | `lib/wine/x86_64-windows/` | No visible helper window during bottle creation |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | Allows ACE-CORE kernel objects |
| `winemac.so`, `winemac.drv`, `dwmapi.dll` | Various | Launcher window transparency and Dock icons |

All other libraries remain stock CodeWeavers binaries.

---

## Coding Standards & Guidelines

### General Principles

- **Minimal changes**: Patch only what is necessary. The Patcher swaps only changed modules into CrossOver rather than rebuilding the entire app.
- **No redistribution of proprietary code**: CrossOver, GPTK, and game files are never bundled or redistributed.
- **Ad-hoc code signing**: All modified binaries are re-signed with `codesign --force --sign -` to satisfy macOS Gatekeeper.
- **Backward compatibility**: Existing prefixes keep their settings; runtime format changes are versioned (`runtime.json` formatVersion).

### Language-Specific Standards

#### Swift (finewine-app, patcher-app)

- Follow Apple's Swift API Design Guidelines
- Use `finewine-app/Sources/FineWineCore/` for core logic
- Keep UI code in `finewine-app/Sources/FineWine/`
- All user-facing strings are localized into six languages (`Localizable.strings`)
- Runtime patches are applied via `patches/runtime/`

#### Python (.github/scripts/, tests/)

- Python 3
- Follow PEP 8 where practical
- Scripts in `.github/scripts/` automate CI/CD tasks (release notes, wiki generation, announcements)
- Tests use standard Python unittest/pytest patterns

#### C (Wine patches, runtime patches)

- Follow Wine coding style
- Patches live in `patches/x64/`, `patches/ARM/`, `patches/runtime/`
- Each patch directory contains a `README.md` describing what it does
- Architecture-specific guards (`#ifdef __x86_64__`, `#ifdef __aarch64__`) are required where applicable

### Commit Message Style

```python
<type>: <short description>

[optional body]

Fixes #<issue>
```bash

Types: `feat`, `fix`, `docs`, `build`, `test`, `ci`, `refactor`, `perf`, `chore`

Example:
```bash
fix: add Rosetta 2 NOP-skip for VMProtect-protected games

Adds a case for 0F 1F multi-byte NOPs in the illegal-instruction
handler so that tpshell-protected code no longer triggers a
collided-unwind loop under Rosetta 2.

Fixes #45083
```bash

---

## Build Process

### FineWine Standalone Runtime

The standalone app ships its own Wine runtime, built from this repository:

```bash

# One-shot build (deps → fetch → apply → configure → build)

./scripts/build-finewine-runtime.sh all

# Step by step

./scripts/build-finewine-runtime.sh deps    # Homebrew dependencies
./scripts/build-finewine-runtime.sh fetch   # Download Wine source
./scripts/build-finewine-runtime.sh apply   # Apply patches
./scripts/build-finewine-runtime.sh configure # Configure build
./scripts/build-finewine-runtime.sh build   # Compile
```yaml

Key environment variables:
- `WINE_TAG` — Wine version to build (default: `wine-12.0-rc1`)
- `FEX_COMMIT` — FEX emulator commit
- `MESA_COMMIT` — KosmicKrisp/Mesa commit
- `VKD3D_PROTON_COMMIT` — vkd3d-proton commit
- `JOBS` — Parallel build jobs (default: all cores)
- `BUILD_DIR` — Build directory (default: `./build`)

### FineWine Patcher (CrossOver Modules)

```bash

# Build patched Wine modules for CrossOver 26.3

./scripts/build-wine.sh all

# Step by step

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch      # CrossOver 26.3.0 source (~150 MB)
./scripts/build-wine.sh apply      # Apply 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure
./scripts/build-wine.sh build      # Build only swapped modules
```yaml

Patch application order:
1. `stage2-dwproton/em-backports` (17 patches)
2. `misc` (4 patches)
3. `ace-core` (20 patches)
4. `stage1-macos` (12 patches)

### Deploy Patched Modules into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# This script:

# 1. Copies /Applications/CrossOver.app to a staging folder

# 2. Swaps in patched Wine modules (originals kept as .cxorig)

# 3. Adds lib64 rpath to ntdll.so for D3DMetal

# 4. Optionally installs GPTK4 D3DMetal

# 5. Installs MoltenVK 1.4.2

# 6. Changes bundle identifier to com.codeweavers.CrossOvEF

# 7. Re-seals the bundle with ad-hoc signature

# 8. Outputs /Applications/CrossOver_Endfield_Patch.app

```bash

### Build the FineWine App

```bash

# Ad-hoc build (default)

./scripts/build-finewine.sh app

# Signed build (requires Developer ID certificate)

CODESIGN_ID="Developer ID Application" \
  NOTARIZE=1 \
  NOTARY_PROFILE=finewine-notary \
  scripts/build-finewine.sh app
```text

### Build Artifacts

| Artifact | Location | Description |
|---|---|---|
| FineWine.app | `finewine-app/build/` | Standalone menu bar app |
| FineWine Patcher.app | `patcher-app/build/` | CrossOver patching GUI |
| Patched Wine modules | `build/wine-build64/` | CrossOver patch modules |
| Runtime archive | `build/finewine-runtime/` | Standalone Wine runtime |
| Test binaries | `build/tests/` | Compiled test programs |

---

## Testing Procedures

FineWine includes a comprehensive test suite. The repository has tests: **True**.

### Running the Test Suite

```bash

# Full runtime test suite

./scripts/test-finewine-runtime.sh

# Specific test categories

./scripts/test-finewine-runtime.sh x64
./scripts/test-finewine-runtime.sh arm64
./scripts/test-finewine-runtime.sh 32-bit
```text

### Test Programs

| Test | Purpose | Architectures |
|---|---|---|
| `tests/test-arm64ec-unwind.py` | ARM64EC stack unwinding | ARM64EC |
| `tests/test-arm64ec-thunks.py` | ARM64EC thunk behavior | ARM64EC |
| `tests/test-msync-waitall.py` | MSync synchronization | All |
| `tests/runtime/make-icons.py` | Runtime icon generation | All |
| `tests/runtime/x64-stress.c` | FEX x64 stress test | x64 under FEX |
| `tests/runtime/d3d11-clear.c` | DXMT rendering | ARM64, x64 under FEX |
| `tests/runtime/d3d12-clear.c` | Direct3D 12 rendering | ARM64, x64 under FEX

# Endfield_FineWine — Development Documentation

> **Arknights: Endfield on Apple Silicon macOS.** This repository contains two projects that share one goal: running Windows games — Arknights: Endfield in particular — on Apple Silicon Macs.
>
> - **FineWine** — a standalone menu-bar app with its own Wine runtime. No CrossOver, no Rosetta 2.
> - **FineWine Patcher** — an app that patches a copy of a licensed CrossOver 26.3 so the game's protection and the ACE anti-cheat run on macOS as they do on Windows.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Repository Structure and Architecture](#3-repository-structure-and-architecture)
4. [Coding Standards and Guidelines](#4-coding-standards-and-guidelines)
5. [Build Processes](#5-build-processes)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Debugging and Troubleshooting](#8-debugging-and-troubleshooting)
9. [Release Process](#9-release-process)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Contribution Guidelines](#11-contribution-guidelines)
12. [Development Tools and Links](#12-development-tools-and-links)

---

## 1. Project Overview

### 1.1 The two projects

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| What it is | Its own app and Wine runtime | Patches for a CrossOver you own |
| Needs CrossOver | No | Yes, 26.3 (or the ARM preview), licensed |
| Needs Rosetta 2 | No (x64 code runs through FEX) | Yes for the x64 variant |
| macOS | 26 or newer | 15 or newer |
| State | Beta | The established way to play Endfield |
| Source | `finewine-app/` | `patcher-app/` |

### 1.2 What the software actually does

The game is blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell")** in `EndfieldBase.dll`.
2. **ACE (Anti-Cheat Expert)** — `ACE-Base64.dll`, `ACE-Service64.exe`, and kernel drivers (`ACE-BASE.sys`, later `ACE-CORE*.sys`).
3. **Graphics translation** — Unity IL2CPP rendering through D3DMetal / DXMT / MoltenVK.

The project solves these with:

- Two Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:
  - decode and skip multi-byte `0F 1F` NOPs that Rosetta wrongly faults on;
  - deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions such as `mov reg, cr3`.
- A port of the Linux **dw-proton** anti-cheat patches (`ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing).
- The **ACE-CORE** fixes (`DriverInit` return-address kernel bits, `lsass.exe` stub, MDL/section-view implementations, token/directory kernel objects).
- A surgical module swap into a copy of CrossOver, with correct `LC_RPATH` and ad-hoc re-sealing.

### 1.3 Scope and ethics

- Own the game. This is compatibility work, the same category as Valve's Proton on Linux.
- No in-game advantage, no modified game logic, no DRM circumvention.
- The repository does **not** contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 2. Development Environment Setup

### 2.1 Hardware and OS requirements

| Component | Requirement |
|---|---|
| Mac | Apple Silicon (M-series). Intel is not supported. |
| macOS | 15 (Sequoia) or newer for the Patcher; 26+ for FineWine standalone |
| Cooling | Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is not recommended.** |
| RAM | 16 GB minimum; 24 GB+ recommended |
| Disk | ~5 GB for the build tree; ~20–60 min build time |

### 2.2 Base toolchain

```bash

# Xcode command-line tools

xcode-select --install

# Homebrew (Apple Silicon prefix)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Rosetta 2 — required for the x64 CrossOver variant

softwareupdate --install-rosetta --agree-to-license
```python

### 2.3 Build dependencies

```bash
brew install bison mingw-w64 meson pkg-config
brew install freetype gnutls molten-vk sdl2
```python

> [!IMPORTANT]
> Homebrew's `bison` must be **≥ 3.0** and **ahead of macOS's system bison (2.3)** on `PATH`, or `configure` fails — often after a long build.
>
> ```bash
> which bison          # must NOT be /usr/bin/bison
> export PATH="$(brew --prefix bison)/bin:$PATH"
> ```

### 2.4 CrossOver (Patcher only)

Install a **licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI.

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```python

### 2.5 Python and Swift

| Tool | Used for |
|---|---|
| Python 3.9+ | `patcher-app/scripts/*.py`, `.github/scripts/*.py`, `tests/*.py` |
| Swift 5.9+ / Xcode | `patcher-app/` and `finewine-app/` (SwiftPM) |

```bash
python3 --version
swift --version
```python

### 2.6 Clone and first build

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```yaml

### 2.7 Environment variables used across scripts

| Variable | Purpose |
|---|---|
| `CX_ROOT` | CrossOver root inside the app bundle |
| `WINEPREFIX` | Bottle/prefix path |
| `CX_LOG` | Full CrossOver log file (replaces `WINEDEBUG`) |
| `CX_DEBUGMSG` | Debug channels when `CX_LOG` is set |
| `GPTK_DIR` | Path to a mounted GPTK `redist/lib/external` |
| `SKIP_GPTK=1` | Rebuild with stock D3DMetal 3.0 |
| `MVK_VER` | Pin a MoltenVK release |
| `ARM_WINE_TAG` | Wine tag for the ARM payload (default `wine-11.21`) |
| `METAL_HUD=1` | Enable Apple's Metal Performance HUD |
| `FINEWINE_TEST_FULLSCREEN=1` | Run the full-screen test |
| `FINEWINE_ZERO_PAGES=1` | Experimental zero-page backing |
| `FINEWINE_COMPACTBLOCKRECORDS=1` | Compact FEX block records |

---

## 3. Repository Structure and Architecture

### 3.1 Top-level layout

```json
Endfield_FineWine/
├── finewine-app/            # Standalone menu-bar app (SwiftPM)
├── patcher-app/             # FineWine Patcher.app (SwiftPM)
│   └── scripts/             # verify-app-payload.py, check-telemetry-privacy.py
├── patches/                 # Wine / FEX / DXMT / MoltenVK / DXVK patches
│   ├── x64/
│   │   ├── stage1-macos/    # Rosetta signal fixes, winemac, dwmapi
│   │   └── stage2-dwproton/ # misc, em-backports, ace-core
│   ├── ARM/                 # CrossOver ARM payload patches
│   ├── runtime/             # FineWine runtime patches (0001–0061)
│   ├── fex/                 # FEX patches (0001–0015)
│   ├── dxmt/                # DXMT patches
│   ├── moltenvk/            # MoltenVK ray tracing / MetalFX
│   └── dxvk/                # DXVK D3D9 patches
├── scripts/                 # Build, swap, bottle, launch, capture
│   └── lib/                 # fex-pkg_resources.py, glib-pyshim, menu-helper.sh
├── runtime-extras/          # steam-bridge, steam-helper
├── tests/                   # Runtime tests (C), Python tests
│   ├── runtime/             # x64/ARM64/32-bit test programs
│   └── moltenvk/            # Ray tracing tests
├── docs/                    # User guides + engineering write-ups
│   ├── project-information/ # Numbered research/implementation docs
│   └── ...
├── mod-injection/           # XXMI / EFMI research
├── research/                # Compatibility-layer research notes
└── .github/
    ├── workflows/           # build.yml, nightly.yml, update-wiki.yml
    └── scripts/             # Issue/release automation
```yaml

### 3.2 FineWine Patcher architecture

```text
FineWine Patcher.app (SwiftUI)
        │
        ├── PatcherEngine.swift      # module swap + re-seal
        ├── SetupEngine.swift        # Automated Setup (bottle + installer)
        ├── ModChain.swift           # EFMI proxy_d3d11 chaining
        ├── D3DMetalRepair.swift     # detect/repair mixed D3DMetal
        ├── ArmNtdllFix.swift        # patch CrossOver ARM ntdll.dll
        └── ArmEmulatorIdentity.swift# CPUID brand string / hypervisor bit
```text

The app mirrors `scripts/swap-into-crossover.sh` step for step. The payload is the anti-cheat module set only:

| Module

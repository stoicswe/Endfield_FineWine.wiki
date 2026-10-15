# Endfield_FineWine Development Documentation

> **Arknights: Endfield on Apple Silicon** — A set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. Enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine build.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Build Process](#4-build-process)
5. [Release Process](#5-release-process)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-ci-cd-pipeline)
8. [Coding Standards and Guidelines](#8-coding-standards-and-guidelines)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Debugging and Troubleshooting](#10-debugging-and-troubleshooting)
11. [Contribution Guidelines](#11-contribution-guidelines)
12. [Development Tools and Resources](#12-development-tools-and-resources)
13. [License and Legal Notices](#13-license-and-legal-notices)

---

## 1. Overview

### 1.1 Project Description

**Endfield_FineWine** provides compatibility patches and deployment tooling to run **Arknights: Endfield** on Apple Silicon Macs through CrossOver Wine. The project:

- Patches CrossOver's Wine (LGPL-2.1-or-later) to fix Rosetta 2 signal-handling bugs and port Linux `dw-proton` anti-cheat compatibility patches.
- Swaps only three surgical Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver, leaving the rest of the bundle stock.
- Ships scripts to build, deploy, create bottles, and launch the game.
- Does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself — users bring their own licensed copies.

### 1.2 Scope and Ethics

> **What this is:** compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention.
>
> **Risk:** Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### 1.3 Repository Links

| Resource | URL |
|---|---|
| Repository | https://github.com/stoicswe/Endfield_FineWine |
| Releases | https://github.com/stoicswe/Endfield_FineWine/releases |
| Issues | https://github.com/stoicswe/Endfield_FineWine/issues |
| Wiki | Generated from `docs/` via CI |

---

## 2. Development Environment Setup

### 2.1 Prerequisites

| Requirement | Specification | Notes |
|---|---|---|
| **Hardware** | Apple Silicon (M-series) | Intel is **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Command Line Tools |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon: `/opt/homebrew` |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI |

### 2.2 Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.3 Installing Dependencies

The project's declared dependency list is empty (`Dependencies: []`), but the build environment requires the following Homebrew packages:

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Runtime libraries (as needed by the Wine build)

brew install freetype gnutls molten-vk sdl2
```python

> **Important:** Homebrew's `bison` must be **≥ 3.0** and must appear **before** macOS's system `bison` (2.3) on `PATH`. Verify with:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> ```

### 2.4 Environment Verification

```bash

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify architecture (should be x86_64 under Rosetta)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```text

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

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
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── graphics-performance.md
│   └── project-information/   # 00–15 engineering write-ups
├── patches/
│   ├── README.md
│   ├── stage1-macos/          # Novel Rosetta 2 signal fixes
│   ├── stage2-dwproton/       # dw-proton ACE port
│   │   └── ace-core/          # ACE-CORE regression fixes
│   └── moltenvk/              # Patched MoltenVK
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   ├── 01-capture-failure.sh
│   └── README.md
├── patcher-app/               # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```python

### 3.2 Code Structure

| Language | Files | Purpose |
|---|---|---|
| **Python** | `.github/scripts/generate-wiki.py` | CI wiki generation |
| **Python** | `.github/scripts/generate-release-notes.py` | CI release notes generation |
| **Python** | `tests/test-msync-waitall.py` | MSync wait-all behavior test |
| **Shell** | `scripts/*.sh` | Build, swap, bottle, launch, capture |
| **Swift** | `patcher-app/Sources/` | FineWine Patcher GUI |
| **C** | `patches/*.patch` | Wine source patches (LGPL) |

### 3.3 Technical Architecture

Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

#### Architecture Diagram

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

#### Key Components

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### LC_RPATH / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). Build scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 4. Build Process

### 4.1 Overview

The build produces a **minimal 64-bit-only Wine** (x86_64 under Rosetta 2). Endfield is 64-bit only, so `win32on64` / custom

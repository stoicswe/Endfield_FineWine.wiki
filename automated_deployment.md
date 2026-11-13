# Endfield_FineWine — Development Documentation

**Project:** Endfield_FineWine  
**Description:** Compatibility patches and deployment tooling for running *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine.  
**License:** GNU GPL-3.0-or-later (tooling, scripts, documentation); LGPL-2.1-or-later (Wine patches in `patches/`)  
**Tests:** Yes  
**CI/CD:** Yes  
**Primary languages:** Python, Swift, Shell  
**Supported platform:** Apple Silicon (M-series) macOS 15+; Intel is not supported

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure & Architecture](#3-project-structure--architecture)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Build Process](#5-build-process)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Release Process](#9-release-process)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Contribution Guidelines](#11-contribution-guidelines)
12. [Development Tools & Resources](#12-development-tools--resources)
13. [License & Legal](#13-license--legal)

---

## 1. Project Overview

Endfield_FineWine provides compatibility patches for CrossOver's Wine build so that *Arknights: Endfield* can run on Apple Silicon Macs. The project solves three independent blocking layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### What this project is

- A set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them.
- Two novel Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`.
- A port of the Linux **dw-proton** anti-cheat patches (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing).
- Surgical module swap: only three Wine modules are replaced (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`); the rest of CrossOver remains stock.

### What this project is NOT

- It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You bring your own licensed copies.
- It does **not** bypass anti-cheat, modify game logic, provide in-game advantage, or circumvent DRM.
- It is **not** affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

> **Ethics & scope:** Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See the [LICENSE](LICENSE) file.

---

## 2. Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **RAM** | 16 GB minimum; 24 GB+ recommended |
| **Cooling** | Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini). MacBook Air is off-limits due to thermal throttling. |

### Software Prerequisites

| Component | Requirement | Install Command |
|-----------|-------------|-----------------|
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 | — |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) | — |
| **Xcode CLT** | Command Line Tools | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for build tree; ~10–60 min build on M4 | — |

### Homebrew Dependencies

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** macOS ships `bison` 2.3; Wine requires ≥ 3.0. Ensure Homebrew's `bison` is first on `PATH` (`which bison` must not return `/usr/bin/bison`).

### Initial Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```python

### Environment Verification

Two Python verification scripts are provided in `patcher-app/scripts/`:

| Script | Purpose |
|--------|---------|
| `verify-app-payload.py` | Verifies the patched app payload integrity |
| `check-telemetry-privacy.py` | Checks telemetry/privacy compliance |

Run these after any build or patch modification to confirm the environment is sane.

---

## 3. Project Structure & Architecture

### Directory Layout

```text
Endfield_FineWine/
├── patches/                      # Wine patches (LGPL-2.1-or-later)
│   ├── x64/
│   │   ├── stage1-macos/         # Novel Rosetta 2 signal fixes
│   │   ├── stage2-dwproton/      # dw-proton ACE port
│   │   └── ace-core/             # ACE-CORE driver regression fixes
│   └── ARM/                      # CrossOver ARM patches
├── scripts/                      # Build, deploy, and utility scripts
│   ├── build-wine.sh             # Wine build orchestrator
│   ├── swap-into-crossover.sh    # Module swap & code-signing
│   ├── create-bottle.sh          # Bottle creation & configuration
│   ├── launch-endfield.sh        # Game launch helper (unsupported direct launch)
│   ├── notproton-register.sh     # NotProton/Steam integration
│   ├── 01-capture-failure.sh     # Failure log capture
│   └── .github/scripts/          # CI automation scripts
├── patcher-app/                  # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   └── ContentView.swift
│   └── Tests/FineWinePatcherTests/
├── tests/                        # Test suite
│   └── test-msync-waitall.py
├── docs/                         # User & engineering documentation
│   ├── technical.md
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   └── performance.md
├── .github/
│   ├── workflows/                # build.yml, nightly.yml, update-wiki.yml
│   └── scripts/                  # Issue version dropdowns, release notes, wiki, etc.
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```python

### Build & Deployment Architecture

The build pipeline follows a minimal, surgical approach:

1. **Build** a 64-bit-only Wine from CrossOver 26.3 source with patches applied.
2. **Swap** only three patched modules into a copy of `CrossOver.app`:
  - `lib/wine/x86_64-unix/ntdll.so` — Rosetta signal fixes + `NtDelayExecution` QPC timing
  - `lib/wine/x86_64-windows/kernel32.dll` — `KiUser*Dispatcher` int3 spoof
  - `lib/wine/x86_64-windows/ntoskrnl.exe` — 17 `ntoskrnl.exe` em-backports
3. **Re-seal** the bundle with an ad-hoc code signature and add `@loader_path/../../../lib64` to `ntdll.so`'s `LC_RPATH` so `cxcompatdb.so` loads correctly.
4. **Create** a Windows 11 64-bit bottle and install the Gryphline launcher.

```mermaid
flowchart TD
    Build["build-wine.sh: Build patched Wine 11.0 (64-bit only)"] --> Swap["swap

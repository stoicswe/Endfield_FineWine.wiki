# FineWine Development Documentation

FineWine enables Windows games to run on Apple Silicon (ARM) Macs. This documentation is for developers contributing to the FineWine project, covering environment setup, architecture, build processes, testing, CI/CD, and contribution guidelines.

## Table of Contents

- [Overview](#overview)
- [Development Environment Setup](#development-environment-setup)
- [Project Structure & Architecture](#project-structure--architecture)
- [Coding Standards & Guidelines](#coding-standards--guidelines)
- [Build Processes](#build-processes)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#ci-cd-pipeline)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
- [Contribution Guidelines](#contribution-guidelines)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools & Links](#development-tools--links)
- [Appendix](#appendix)

---

## Overview

FineWine consists of two related projects that share the goal of running Windows games on Apple Silicon Macs:

| Project | Description | Requirements |
|---------|-------------|--------------|
| **FineWine (standalone)** | A menu bar app with its own Wine runtime (ARM64 + FEX). Runs many games, not just Arknights: Endfield. No CrossOver or Rosetta 2 required. | macOS 26+, Apple Silicon |
| **FineWine Patcher** | Patches a licensed copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS. Endfield only. | macOS 15+, CrossOver 26.3 (licensed), Rosetta 2 |

**Repository:** [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)  
**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

> [!WARNING]  
> Both projects are provided as-is. Neither bypasses anti-cheat; they change the Wine environment so the game's own anti-cheat services run uninterrupted. Usage is at your own risk. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Development Environment Setup

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon (M-series) Mac. Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer for the Patcher; 26 or newer for FineWine standalone. |
| **Rosetta 2** | Required for the Patcher path: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed) for the Patcher path. The swapped Wine modules must match its Wine ABI. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Install Build Dependencies

```bash
./scripts/build-wine.sh deps
```bash

This installs via Homebrew: `bison`, `mingw-w64`, `pkgconf`, `ccache`.

> [!NOTE]  
> Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` — it must not be `/usr/bin/bison`.

### Verify the Environment

```bash

# Check architecture

uname -m          # should be arm64
sysctl -n machdep.cpu.brand_string

# Check Rosetta 2 (Patcher path)

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Check Xcode CLT

xcode-select -p

# Check Homebrew

brew --version
```sql

---

## Project Structure & Architecture

### Top-Level Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # CI helper scripts (Python)
│   └── workflows/            # GitHub Actions (build.yml, nightly.yml, update-wiki.yml)
├── patches/
│   ├── x64/
│   │   ├── stage1-macos/     # Rosetta 2 signal fixes (NOP skip, privileged instructions)
│   │   ├── stage2-dwproton/  # dw-proton ACE patches (em-backports, misc)
│   │   └── ace-core/         # ACE-CORE driver support patches
│   ├── ARM/                  # CrossOver ARM patches
│   ├── dxmt/, moltenvk/, kosmickrisp/, vkd3d-proton/  # Graphics component patches
│   ├── runtime/              # FineWine runtime patches
│   └── fex/                  # FEX emulator patches
├── scripts/
│   ├── build-wine.sh         # Build patched CrossOver Wine
│   ├── swap-into-crossover.sh# Deploy patched modules into CrossOver
│   ├── create-bottle.sh      # Create CrossOver bottle for Endfield
│   ├── build-finewine-runtime.sh  # Build FineWine standalone runtime
│   ├── build-app.sh          # Build FineWine.app
│   ├── sign-app.sh / notarize-app.sh  # Code signing & notarization
│   ├── 01-capture-failure.sh # Failure log capture
│   ├── capture-hang.sh       # Hang snapshot capture
│   ├── lib/                  # Shared shell libraries
│   └── test-finewine-runtime.sh  # Runtime test suite
├── patcher-app/              # FineWine Patcher GUI (Swift)
├── finewine-app/             # FineWine standalone GUI (Swift)
├── tests/                    # Test programs (C, Swift)
├── docs/                     # User-facing documentation
└── project-information/      # Engineering write-ups (numbered notes 00–59)
```python

### Python Scripts

The repository includes several Python scripts used by CI and maintenance:

| Script | Purpose |
|--------|---------|
| `patcher-app/scripts/verify-app-payload.py` | Verifies the Patcher app payload integrity |
| `patcher-app/scripts/check-telemetry-privacy.py` | Checks telemetry/privacy compliance |
| `tests/test-msync-waitall.py` | MSync wait-all behavior test |
| `tests/runtime/make-icons.py` | Generates test icon assets |
| `scripts/lib/fex-pkg_resources.py` | FEX package resource helpers |
| `scripts/lib/glib-pyshim/distutils/` | distutils shim for glib builds |
| `.github/scripts/update-issue-version-dropdowns.py` | Updates GitHub issue version dropdowns |
| `.github/scripts/validate-issue-version.py` | Validates issue version fields |
| `.github/scripts/announce-discord-release.py` | Announces releases to Discord |

### Architecture Summary

```bash
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ├─► Protector (VMProtect/TenProtect "tpshell")
    │     └─► Rosetta fix 1: decode & skip 0F 1F NOP faults
    │     └─► Rosetta fix 2: deliver EXCEPTION_PRIV_INSTRUCTION for mov cr3
    │
    ├─► ACE anti-cheat (kernel driver)
    │     └─► ntoskrnl.exe: em-backports + ace-core patches
    │     └─► ntdll.so: NtDelayExecution relative wait via QPC
    │     └─► kernel32.dll: KiUser*Dispatcher int3 spoof
    │
    └─► Unity engine renderer
          └─► DirectX 11 (-force-d3d11) → DXMT → Metal → Apple Silicon GPU
```text

The project builds a **minimal 64-bit-only Wine** and swaps only the changed modules into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports, ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub required by ACE-CORE |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the lsass.exe stub at boot |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | ACE-CORE kernel objects; protocol must match ntdll.so |
| `rundll32.exe` | `lib/wine/x86_64-windows/` | No visible helper window during bottle creation |

---

## Coding Standards & Guidelines

### Languages Used

- **Swift** — FineWine.app and Patcher.app GUIs
- **C** — Wine patches, runtime patches, test programs
- **Python** — CI scripts, maintenance tools
- **Shell** — Build, deploy, and test scripts

### Swift Guidelines

- Follow Apple's Swift API Design Guidelines
- Use `finewine-app/Sources/FineWineCore/` for core logic
- Keep UI code in `finewine-app/Sources/FineWine/`
- All user-facing strings must be localized in `*.lproj/Localizable.strings` (six languages)
- New capabilities require entries in `runtime.json` format documentation

### C Guidelines

- Wine patches follow upstream Wine coding style
- Patch files are named sequentially: `0001-description.patch`, `0002-description.patch`
- Architecture-specific patches go in `patches/x64/` or `patches/ARM/`
- Graphics component patches go in `patches/dxmt/`, `patches/moltenvk/`, `patches/kosmickrisp/`, `patches/vkd3d-proton/`
- Runtime patches go in `patches/runtime/`

### Python Guidelines

- CI scripts in `.github/scripts/` must be Python 3 compatible
- Scripts should handle missing dependencies gracefully
- Use type hints where practical
- Follow PEP 8

### Shell Script Guidelines

- Scripts in `scripts/` use `#!/usr/bin/env bash`
- Use `set -euo pipefail` where appropriate
- Environment overrides follow the pattern `VARIABLE=${VARIABLE:-default}`
- Log output goes to `build/<step>.log` for build steps

### Commit Conventions

- Commit messages should be descriptive and reference related documentation
- Example: `"wine upgrade (2026-12-07)"`, `"runtime 0129 (Lucida Console)"`
- Large changes should reference the project-information note number (e.g., doc 54)

### Patch Naming

Patches follow the convention:
```text
NNNN-short-description.patch
```text

Where `NNNN` is a sequential number within its category (e.g., `patches/x64/stage2-dwproton/ace-core/0001-...`).

---

## Build Processes

### 1. Build the Patched Wine

```bash

# One-shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Home

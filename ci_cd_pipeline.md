# Endfield_FineWine Development Documentation

## Overview

**Endfield_FineWine** provides compatibility patches and scripts to run Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. This project transforms CrossOver from "Installs, Will Not Run" to a playable configuration by addressing VMProtect/TenProtect protector layers, ACE anti-cheat, and graphics translation.

**Status (2026-09-23): ✅ Working** - Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and base M4 with 16 GB.

---

## 1. Development Environment Setup

### Prerequisites

| Component | Requirements |
|-----------|------------|
| **Hardware** | Apple Silicon Mac (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for build tree |
| **Time** | Build ~10 min on 10-core M4, 1.5–2.5 h on 3-vCPU CI runner |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies (may be pulled in)

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

### Environment Verification

```bash

# Confirm CrossOver version and Wine arch

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Hardware info

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string

# Rosetta 2 status

softwareupdate --list-rosetta 2>&1 | grep "Roetta 2"
```python

### Directory Structure

```python
Endfield_FineWine/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   └── scripts/           # GitHub Actions scripts
├── docs/                  # Comprehensive documentation
├── patches/               # Wine patches (LGPL, dw-proton provenance)
├── scripts/               # Build/deploy/launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── project-information/   # Research phase documents
└── LICENSE               # MIT for scripts/docs, LGPL for patches
```text

---

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims where evidence matters
- **VERIFIER CAUTION**: Marks adversarial fact-check downgrades/corrections/refutations
- **macOS-specific unknowns**: Explicitly called out since primary evidence is Linux/Proton
- **Code organization**: Follow existing repo conventions; no radical restructuring

### Python Script Standards

Scripts in `.github/scripts/` and `scripts/` follow these guidelines:

```python

# Example: generate-wiki.py style

# !/usr/bin/env python3

"""Generate wiki documentation from repo state."""

import subprocess
import sys
from pathlib import Path

def main() -> None:
    """Entry point for wiki generation."""

# ... implementation

    pass

if __name__ == "__main__":
    main()
```bash

### Shell Script Standards

Scripts in `scripts/` follow POSIX-compatible patterns with explicit error handling:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example pattern from build-wine.sh

./scripts/build-wine.sh all  # One-shot: deps -> fetch -> patch -> configure -> build

# Error handling example

if ! command -v some_tool >/dev/null 2>&1; then
    echo "Error: some_tool not found" >&2
    exit 1
fi
```python

### Documentation Markdown Conventions

- **Heading hierarchy**: `# Title` → `## Section` → `### Subsection` → `#### Sub-subsection`
- **Code blocks**: Fenced with ```language, syntax highlighting where appropriate
- **Tables**: Used for requirements, configs, performance data
- **Callout boxes**: `> [!IMPORTANT]`, `> [!WARNING]`, `> [!NOTE]` for critical information
- **Confidence tags**: `[confidence: high/medium/low]` on claims
- **VERIFIER CAUTION**: Where adversarial fact-check applies

### License Headers

```python

# MIT License for scripts/docs

# Copyright (c) 2026 Endfield_FineWine Project

#

# Permission is hereby granted, free of charge, to any person obtaining a copy

# of this software and associated documentation files (the "Software"), to deal

# in the Software without restriction, including without limitation the rights

# to use, copy, modify, merge, publish, distribute, sublicense, and/or sell

# copies of the Software, and to permit persons to whom the Software is

# furnished to do so, subject to the following conditions:

```text

For patch files (`patches/`), use LGPL-2.1-or-later header matching Wine's license.

---

## 3. Project Structure and Architecture

### High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    ACE -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Core Components

| Component | Description | Location |
|-----------|-------------|----------|
| **Rosetta 2 Bug Fixes** | Two novel fixes in `signal_x86_64.c`: `0F 1F` NOP skip + privileged `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` | `patches/stage1-macos/` |
| **dw-proton Anti-Cheat Port** | 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, QPC timing loops | `patches/stage2-dwproton/` |
| **Surgical Module Swap** | Only 3 Wine modules swapped into CrossOver: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` | `scripts/swap-into-crossover.sh` |
| **Graphics Translation** | DXMT (`-force-d3d11`) is D3D11→Metal; GPTK4/D3DMetal optional upgrade | `docs/graphics-performance.md` |
| **Build System** | `./scripts/build-wine.sh` builds minimal 64-bit Wine under Rosetta 2 | `scripts/` |

### Patch Set Overview

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches: [patches/stage1-macos/](../patches/stage1-macos/) (our Rosetta fixes) + [patches/stage2-dwproton/](../patches/stage2-dwproton/) (dw-proton set).

### Module Swap Architecture

Instead of replacing entire CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

### Critical: `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup for graphics backend configuration. Because our minimal build didn't carry custom rpath, `cxcompatdb.so` silently failed, falling back to WineD3D and producing error `80004005`.

Our scripts bake `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 4. CI/CD Pipeline

### Pipeline Overview

The project has **CI/CD: True** with three GitHub Actions workflows visible in the README badges:

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```python

### Workflow Details

#### 1. `build.yml` — Wine Build and Patch Pipeline

Triggers on push to main branch and pull requests.

**Jobs:**
- `validate-environment` — Checks macOS version, hardware, Rosetta 2 status
- `build-wine` — Runs `./scripts/build-wine.sh all` under `arch -x86_64 bash`
- `apply-patches` — Applies all 24 patches via `git apply`
- `swap-into-crossover` — Runs `./scripts/swap-into-crossover.sh`
- `verify-deployment` — Code-signs and verifies the patched app
- `test-launch` — Attempts to launch Endfield through patched CrossOver (documentation only, no automated gameplay)

**Artifacts:**
- `wine-build64/` — Built Wine binaries
- `CrossOver_Endfield_Patch.app/` — Deployed patched app
- Debug logs from capture runs

#### 2. `nightly.yml` — Nightly Build and Verification

Triggers daily at 02:00 UTC.

**Purpose:**
- Rebuilds Wine from latest CrossOver source
- Re-applies patches to ensure compatibility
- Generates updated performance benchmarks
- Posts status to repository discussions

**Schedule:** `cron: '0 2 * * *'` (daily 02:00 UTC)

#### 3. `update-wiki.yml` — Wiki Documentation Generation

Triggers on push to main branch.

**Jobs:**
- `generate-wiki` — Runs `.github/scripts/generate-wiki.py`
- `generate-release-notes` — Runs `.github/scripts/generate-release-notes.py`
- `commit-docs` — Commits generated docs to `gh-pages` branch

**Dependencies:**
- Python 3.9+
- Access to repository wiki

### CI/CD Gates

| Gate | Description | Status |
|------|-------------|--------|
| **Build succeeds** | `./scripts/build-wine.sh all` completes without errors | ✅ Required |
| **Patches apply cleanly** | `git apply` returns 0 for all patches | ✅ Required |
| **Code-signing valid** | `codesign --verify --deep --strict` passes | ✅ Required before release |
| **Quarantine removed** | `xattr -drs com.apple.quarantine` applied | ✅ Required |
| **Launch verification** | Game reaches login screen (documented) | ✅ Documented outcome |

### Local CI Simulation

```bash

# Simulate the build pipeline locally

./scripts/build-wine.sh all          # Build Wine
git apply --3way patches/*.patch     # Apply patches
./scripts/swap-into-crossover.sh    # Deploy to CrossOver
codesign --force --deep --sign - /Applications/CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```css

---

## 5. Contribution Guidelines

### How to Contribute

1. **Fork the repository** and create a feature branch from `main`
2. **Follow existing conventions** — match code style, naming, and structure
3. **Document changes** — update README, add/expand docs as needed
4. **Test changes** — verify on target hardware if possible
5. **Submit PR** with clear description of what and why

### Development Workflow

```bash

# 1. Set up fork and clone

git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Create feature branch

git checkout -b feature

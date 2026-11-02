# Endfield_FineWine Development Documentation

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables running Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patches, scripts, and documentation to build and deploy a patched Wine that resolves VMProtect/TenProtect protector faults and ACE anti-cheat initialization issues, allowing the game to render through Apple's D3DMetal/DXMT backends.

**Status**: ✅ Working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable with memory management).

**Project Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## 1. Development Environment Setup

### 1.1 Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) |

### 1.2 Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Essential build tools

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Additional dependencies

brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```bash

### 1.3 Repository Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Key directories

├── docs/                    # Documentation (this file + 20+ markdown files)
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/deploy/launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── .github/               # CI/CD workflows
├── build/                 # Build output directory
└── LICENSE                # Project licensing
```bash

### 1.4 Initial Environment Verification

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Check macOS version

sw_vers -productVersion

# Verify Apple Silicon

uname -m
```text

---

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims where they matter
- **VERIFIER CAUTION** marks adversarial fact-check downgrades/corrections/refutations
- **macOS unknown** marks claims where primary evidence is Linux/Proton and macOS behavior is inferred
- All code must be auditable and follow the project's de-risking methodology

### 2.2 Shell Script Standards

```bash

# !/usr/bin/env bash

set -euo pipefail

# All scripts must:

# 1. Use `set -euo pipefail` for strict error handling

# 2. Document exit codes and error conditions

# 3. Provide --help flag with usage information

# 4. Log operations to stderr for CI compatibility

# 5. Support NO_UI=1 environment variable to force plain log output

# Example pattern from scripts/README.md

./scripts/build-wine.sh all          # With UI (default)
NO_UI=1 ./scripts/build-wine.sh all  # Plain log output for CI
```python

### 2.3 Python Script Standards

- Scripts in `.github/scripts/` follow consistent patterns
- All scripts must be piped-output compatible (CI gets plain log)
- Full output always written to `build/<step>.log`
- Piped output gets plain log instead

### 2.4 Documentation Conventions

- Markdown with proper heading hierarchy (H1-H6)
- Code blocks with appropriate language specification
- Mermaid diagrams for architecture flows
- Confidence indicators inline
- Cross-references to other documentation files

### 2.5 File Naming Conventions

- Scripts: `verb-noun.sh` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- Patch files: `XXXXX-descriptive-name.patch`
- Documentation: `NN-topic-description.md`
- State files: Use `.cxorig` suffix for backups

---

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    ACE -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 (-force-d3d11)| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.2 Core Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **Rosetta 2 Fixes** | `patches/stage1-macos/` | Two novel Rosetta 2 signal handling fixes in `signal_x86_64.c` |
| **dw-proton ACE Port** | `patches/stage2-dwproton/` | 17 ntoskrnl.exe backports, int3 dispatcher spoof, QPC timing |
| **Minimal Wine Build** | `scripts/build-wine.sh` | 64-bit-only Wine under `arch -x86_64` Rosetta 2 translation |
| **Module Swap** | `scripts/swap-into-crossover.sh` | Surgical swap of 3 patched modules into CrossOver |
| **Graphics Backends** | `docs/graphics-performance.md` | DXMT, D3DMetal, DXVK, Vulkan/MoltenVK configuration |
| **Patcher App** | `patcher-app/` | SwiftUI GUI for automated setup and mod chain support |

### 3.3 Module Swap Architecture

Instead of replacing the entire CrossOver app, the project builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

### 3.4 Graphics Translation Pipeline

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11-to-Metal translation layer)
       │ (Thin, direct DX11 → Metal API mapping)
       ▼
Metal Framework / Apple Silicon GPU
```javascript

**Backend Comparison**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter |

### 3.5 Bundle Layout

```javascript
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/
            ├── bin/              ← wine, wineserver, wineloader
            ├── lib/wine/         ← 32-bit-side PE + .so libraries
            ├── lib64/wine/       ← 64-bit-side PE + .so libraries
            │   └── apple_gpt/    ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf  ← [Bottle Defaults]/[EnvironmentVariables]
```html

Bottles (prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/`.

---

## 4. Testing Procedures

### 4.1 Test Suite

The project has `Has Tests: True` and includes various test-related scripts:

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Debug logging with different intensity levels

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log

# Failure capture helper

./scripts/01-capture-failure.sh

# Performance measurement

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

### 4.2 Test Environments

| Environment | Purpose |
|-------------|---------|
| **Reference Machine** | Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 |
| **M3 Machine** | MacBook Pro 14" (Mac15,3), M3 8-core, 24 GB, macOS 27.2 |
| **16 GB M4** | MacBook Pro 14", M4 10-core, 16 GB unified memory, macOS 27.0 |
| **CI Runner** | 3-vCPU runner, build ~1.5–2.5 h cold |

### 4.3 Performance Metrics

**DXMT + `-force-d3d11` + TAAU (M4 Pro, 24 GB)**:
- **~120 FPS** on Max settings
- RAM usage: **8–12 GB**
- GPU utilization: varies

**D3DMetal fallback (M3 Pro)**:
- ~60 FPS on Medium, 100% render scale

**Vulkan renderer** (with patched MoltenVK 1.4.2):
- Smoother frame pacing than DX11
- Uses ~half the GPU memory of D3DMetal
- No DLSS support; TAAU/FSR3 available

### 4.4 Test Commands

```bash

# Basic launch test

./scripts/launch-endfield.sh

# DXMT backend test

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# D3DMetal backend test

CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh

# Vulkan test (requires patched MoltenVK)

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh

# Memory pressure check

sysctl vm.swapusage
memory_pressure | tail -1

# GPU status check

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```text

### 4.5 Test Coverage

- ✅ VMProtect/TenProtect protector (`EndfieldBase.dll`) passes
- ✅ ACE anti-cheat fully passes (no driver-error-13)
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple D3DMetal renders to login screen
- ⚠️ One non-fatal residual: ACE thread aborts on `PsGetProcessExitStatus`
- ✅ Game reaches login screen and is playable

---

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

The project uses GitHub Actions for CI/CD, as referenced in the README:

```yaml

# .github/workflows/build.yml - Build workflow

# .github/workflows/nightly.yml - Nightly builds

# .github/workflows/update-wiki.yml - Wiki documentation generation

```yaml

### 5.2 CI Configuration

```yaml

# Example CI workflow structure (from .github/workflows/)

name: Endfield_FineWine CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
          softwareupdate --install-rosetta --agree-to-license
          
      - name: Build Patched Wine
        run: |
          ./scripts/build-wine.sh all
          
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
          
      - name: Test Launch
        run: |
          ./scripts/launch-endfield.sh
          
# Nightly builds test latest configurations

  nightly:
    runs-on: macos-latest
    schedule:
      - cron: '0 3 * * *'  # 3 AM daily
    steps:
      - ... (similar build + test pipeline)
```python

### 5.3 Nightly Workflow

- Tests latest available release patch

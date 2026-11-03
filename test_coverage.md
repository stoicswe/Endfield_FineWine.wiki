# Endfield_FineWine Development Documentation

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Links to Development Tools](#links-to-development-tools)

---

## Development Environment Setup

### Prerequisites

| Requirement | Details |
|---|---|
| **OS** | macOS 15 (Sequoia) or newer, Apple Silicon (M-series) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` for Apple Silicon packages |
| **Disk Space** | ~5 GB for build tree |
| **Time** | Build ~10 min on 10-core M4, 1.5–2.5 h on CI runner |

### Required Tools

```bash

# Install dependencies via Homebrew

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Set up PATH for cross-compilation

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### Build Directory Structure

```bash
mkdir -p "$PWD/build/wine64"
mkdir -p "$PWD/build/wine32on64"  # Only if 32-bit support needed
```bash

### Verified Build Environment

The project has been validated on:
- Apple M3, macOS 26.5, Homebrew, Xcode CLT clang 21
- Apple M4 Pro, macOS 27.0, CrossOver 26.3.0
- Base M4 with 16 GB unified memory

> **Note:** The `cx-llvm` bottle is reported unavailable (GabLeRoux issue #51). If unavailable, compile bundled `clang/llvm` from the CrossOver source tarball yourself.

---

## Coding Standards and Guidelines

### General Conventions

- **Confidence tags** are inline as `[confidence: high/medium/low]` on claims where they matter
- **VERIFIER CAUTION** marks adversarial fact-check downgrades/corrections/refutations
- **macOS unknown** marks claims where primary evidence is Linux/Proton and macOS behavior is inferred
- All code must preserve existing `[confidence]` tags when modifying documented claims

### Python Style Guide

Follow [PEP 8](https://pep8.org/) with these project-specific additions:

```python

# Example from tests/test-msync-waitall.py

def test_msync_waitall_timeout():
    """Test that MSync waitall times out appropriately."""

# Arrange

    bottle = "Arknights Endfield"
    
# Act

    result = run_msync_waitall(bottle, timeout=5)
    
# Assert

    assert result == "timeout"
```bash

### Shell Script Guidelines

- Use `#!/usr/bin/env arch -x86_64 bash` for CrossOver Wine builds
- Always backup files before modification: `cp file file.cxorig`
- Verify operations: `codesign --verify --deep --strict "$APP"`
- Never hard-code paths; use environment variables or detect dynamically
- Error handling: check exit codes and provide meaningful messages

### Swift (Patcher App) Guidelines

- Follow SwiftPM conventions for package structure
- Use `CryptoKit.SHA256` for hash verification rather than size alone
- Never bundle CrossOver DLLs in `Resources/payload/` (licensing violation)
- Preserve `[confidence]` tags when modifying subsystem documentation
- All mod-chain edits must be byte-for-byte in `d3dx.ini` - never rewrite the whole file

### Documentation Conventions

- Use `⚠️` for warnings and caveats
- Use `✅` for verified findings
- Use `[confidence: high/medium/low]` inline on claims
- Use `⚠️ VERIFIER CAUTION` for adversarial fact-check corrections
- Reference external sources with full URLs where possible

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── .github/                    # GitHub Actions workflows
│   ├── workflows/
│   └── scripts/
├── docs/                       # Comprehensive documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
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
│   ├── 14-performance-on-16gb-macs.md
│   ├── 15-launcher-qtwebengine-crash.md
│   ├── 16-launcher-black-margin.md
│   ├── 17-arm-logo-freeze.md
│   └── 14-ace-core-regression.md
├── patches/                    # Wine patch inventory
│   └── README.md
├── scripts/                    # Build/swap/bottle/launch/capture scripts
│   └── README.md
├── patcher-app/                # FineWine Patcher.app (SwiftPM)
│   └── README.md
├── mod-injection/              # XXMI Launcher / EFMI research
│   └── README.md
└── README.md                   # Quick start / project overview
```bash

### Key Components

#### 1. Build System (`scripts/build-wine.sh`)

```bash

# One-shot build

./scripts/build-wine.sh all

# Step-by-step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

#### 2. Module Swap (`scripts/swap-into-crossover.sh`)

Deploys patched Wine into CrossOver.app:

```bash
./scripts/swap-into-crossover.sh
```bash

This copies CrossOver, swaps 3 patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe), re-signs the bundle, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

#### 3. Bottle Creation (`scripts/create-bottle.sh`)

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle

# With options:

UPDATE=1 ./scripts/create-bottle.sh    # re-applies settings to existing bottle
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh  # disable MSync
METAL_HUD=1 ./scripts/create-bottle.sh  # enable Metal HUD overlay
```bash

#### 4. Launch Script (`scripts/launch-endfield.sh`)

```bash
./scripts/launch-endfield.sh    # Handles wineserver cleanup, graphics args, debug logging
DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log
```bash

#### 5. Patcher App (`patcher-app/`)

SwiftUI-based GUI for:
- Building patched CrossOver
- Module swapping
- Bottle creation
- GPTK4 installation
- Mod chain support (optional)

### Code Structure Highlights

**Python Scripts** (9 files):
- `tests/test-msync-waitall.py` - MSync testing
- `.github/scripts/*.py` - Various automation scripts
- `patcher-app/scripts/*.py` - Verification and telemetry checks

**Wine Patches** (patches/):
- `stage1-macos/` - Rosetta 2 signal fixes (2 NOP-skip fixes)
- `stage2-dwproton/` - dw-proton anti-cheat port (17 ntoskrnl backports, int3 spoof, QPC timing)
- `ACE-CORE/` - ACE-CORE driver regression fixes

**Graphics Backends** (docs/06):
- D3DMetal (Apple's GPTK/D3DMetal)
- DXMT (3Shain/dxmt D3D11→Metal)
- DXVK (DirectX→Vulkan→MoltenVK)
- Vulkan (via patched MoltenVK)

### Architecture Diagram

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] -->|VMProtect/TenProtect| Protector["Protector (EndfieldBase.dll)"]
    Protector -->|0F 1F NOP skip| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 -->|mov cr3 privileged| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    RosettaFix2 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|KiUser*Dispatcher int3| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|17 ntoskrnl backports| Ntoskrnl["ntoskrnl.exe kernel emulation"]
    Game -->|DirectX 11 (-force-d3d11)| DXMT["DXMT (D3D11→Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
    Game -->|Vulkan| MoltenVK["MoltenVK (Vulkan→Metal)"]
    Metal -->|D3DMetal framework| D3DMetal["D3DMetal (DX→Metal)"]
```html

### Subsystem Research

| Area | Documentation |
|---|---|
| ACE Anti-Cheat | `docs/01-ace-anticheat-and-endfield.md` |
| dw-proton Patches | `docs/02-dwproton-ace-patches.md` |
| CrossOver Architecture | `docs/03-crossover-wine-architecture.md` |
| Building Wine | `docs/04-building-crossover-wine.md` |
| Module Swap | `docs/05-swapping-into-crossover.md` |
| Graphics & GPTK | `docs/06-graphics-and-gptk.md` |
| Rosetta/Wine Spoofing | `docs/07-rosetta-and-windows-spoofing.md` |
| Risks & Unknowns | `docs/08-risks-unknowns-open-questions.md` |
| Implementation Plan | `docs/09-implementation-roadmap.md` |

---

## Testing Procedures

### Test Coverage

The project has `Has Tests: True` with the following test structure:

```python

# tests/test-msync-waitall.py - Example test

def test_msync_waitall_basic():
    """Basic MSync waitall test."""
    result = run_msync_waitall("Arknights Endfield", timeout=10)
    assert result in ["success", "timeout"]
```python

### Test Types

| Test Category | Description | Location |
|---|---|---|
| Unit Tests | Individual script functionality | `tests/` |
| Integration Tests | End-to-end build/swap/launch | `scripts/` |
| Regression Tests | Verify known fixes still work | `10-milestone-1-results.md` |
| Performance Tests | FPS, memory, thermal measurements | `14-performance-on-16gb-macs.md` |

### Running Tests

```bash

# Run all tests

pytest tests/ -v

# Run specific test

pytest tests/test-msync-waitall.py -v

# With coverage

pytest tests/ --cov=scripts --cov=patcher-app
```sql

### Test Infrastructure

- **`scripts/01-capture-failure.sh`** - Captures failure logs with `CX_LOG` + `--debugmsg`
- **`scripts/launch-endfield.sh`** - Handles wineserver cleanup, graphics args, debug logging
- **Debug channels** via `CX_LOG` or `WINEDEBUG` (CrossOver wrapper overwrites `WINEDEBUG`)
- **`CX_DEBUGMSG`** environment variable for channel selection

### Test Workflow

1. **Snapshot bottle state** before touching it (copy `cxbottle.conf` and `user.reg`)
2. **Apply change** (backend switch, override, patch)
3. **Launch game** via `./scripts/launch-endfield.sh` or direct `wine` command
4. **Capture log** with `DEBUG=1 scripts/launch-endfield.sh`
5. **Compare against baseline** - check for expected/acceptable behavior
6. **Revert** if needed, restore bottle state

### Success Criteria Examples

| Experiment | Success Condition |
|---|---|
| A1 (DLL injection) | `Inject` returns `0`, `+loaddll` shows `EFMI\d3d11.dll` loaded |
| B1 (d3dcompiler_47 override) | Mods' shaders compile, no flat-mesh |
| C1 (DXMT backend) | Mods render successfully |
| L3 (proxy_d3d11 chain) | `Proxy loading active, Forcing load_library_redirect=0` in log |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project has three primary workflows:

#### 1. Build Workflow (`build.yml`)

Triggers on push to main branch and pull requests:

```yaml

# .github/workflows/build.yml

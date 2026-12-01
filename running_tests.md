# Endfield_FineWine — Development Documentation

> **Arknights: Endfield on Apple Silicon** — comprehensive development reference for the Endfield_FineWine project, covering environment setup, architecture, testing, CI/CD, contribution, debugging, builds, releases, and tooling.

---

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
9. [Build and Release Processes](#build-and-release-processes)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools and Links](#development-tools-and-links)

---

## Overview

**Endfield_FineWine** is a compatibility layer project that enables **Arknights: Endfield** (and other Windows games) to run on **Apple Silicon Macs** via a custom-patched **CrossOver Wine** runtime.

The project consists of two main components:

| Component | Description |
|---|---|
| **FineWine (standalone)** | A menu bar app with its own Wine runtime (native ARM64 Wine, FEX for x64, DXMT for D3D10/11, MoltenVK for Vulkan). Runs many games. |
| **FineWine Patcher** | An app that patches a copy of CrossOver 26.3 so Endfield's protection and the **ACE anti-cheat** run on macOS as they do on Windows. Supports **Arknights: Endfield only**. |

### Key Technical Facts

- **Game engine:** Unity IL2CPP (not Unreal Engine — a common early misconception).
- **Anti-cheat:** ACE (Anti-Cheat Expert), a rebrand of Tencent's TenProtect ("tpshell").
- **Graphics:** DirectX 11 via DXMT (`-force-d3d11`) is the recommended path; D3DMetal via GPTK4 is optional; Vulkan via MoltenVK also works.
- **Rosetta 2 fixes:** Two critical fixes in `dlls/ntdll/unix/signal_x86_64.c`:
  1. Skip multi-byte NOPs (`0F 1F`) that Rosetta 2 faults on.
  2. Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions (e.g., `mov cr3`) that Rosetta mis-classifies.

---

## Development Environment Setup

### Requirements

| Requirement | Version/Detail | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel not supported. |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 26.5 and 27.0 | |
| **Rosetta 2** | Installed | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 specifically | Licensed install from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Required for building Wine. |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | Required for dependencies. |
| **Xcode** | Full toolchain for some builds | Required for MoltenVK builds, etc. |
| **Python** | 3.x | For scripts. |
| **Swift** | 5.x | For the patcher app (SwiftPM). |

### Environment Setup Commands

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew dependencies

brew install bison mingw-wine meson pkg-config flex

# Verify environment

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
sw_vers
uname -m
```text

### Build Toolchain Notes

- **No `cx-llvm` / `win32on64` needed** for the 64-bit-only build — Endfield is 64-bit only, so a standard toolchain suffices.
- **Bison version:** Must be ≥ 3.0 and ahead of macOS system bison (2.3). Use Homebrew's bison.
- **Build under `arch -x86_64`** (Rosetta host) for the x64 Wine build.
- **Minimal build:** The build is intentionally minimal (no bundled fonts/TLS/graphics libs); only three core modules are swapped into CrossOver.

### FineWine App Development

The FineWine standalone app is an **Swift/SwiftUI** project:

```bash
cd finewine-app
swift build          # Build
swift test           # Run unit tests
```bash

The patcher app is also Swift/SwiftPM:

```bash
cd patcher-app
swift build
swift test
```bash

---

## Project Structure and Architecture

### Top-Level Layout

```text
Endfield_FineWine/
├── docs/                          # User guides + engineering write-ups
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── finewine-runtime-format.md
│   ├── performance.md
│   └── project-information/
├── patches/                       # Wine patch inventory + licensing
├── scripts/                       # Build/swap/bottle/launch/capture scripts
├── patcher-app/                    # FineWine Patcher.app (SwiftUI)
├── finewine-app/                   # FineWine standalone app (SwiftUI)
├── .github/                        # CI workflows
├── tests/                          # Runtime test programs
└── runtime-extras/                 # Runtime extras (steam bridge, notification helper, etc.)
```python

### Architecture Overview

#### The Patch Pipeline

```python
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ├── Stage 1: VMProtect/TenProtect protector (EndfieldBase.dll)
    │   └── Rosetta 2 fixes (NOP skip, privileged instruction handling)
    │
    ├── Stage 2: ACE Anti-Cheat
    │   ├── int3-stub KiUser*Dispatcher spoof (kernel32.dll)
    │   ├── ntoskrnl.exe em-backports (17 kernel functions)
    │   └── NtDelayExecution via QPC (ntdll.so)
    │
    └── Stage 3: Graphics
        ├── DXMT (D3D11 → Metal) + `-force-d3d11`
        └── Or D3DMetal (GPTK4) / Vulkan (MoltenVK)
```text

#### Module Swap Architecture

The custom Wine build swaps only three core modules into CrossOver:

| Module | Location | Purpose |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports |

**Critical detail:** The patched `ntdll.so` needs `@loader_path/../../../lib64` added as an rpath so that `cxcompatdb.so` can find `libgnutls.30.dylib` and initialize the graphics backend.

#### Runtime Format

The FineWine runtime uses a `runtime.json` format (version 2) describing Wine builds:

- `id`, `name`, `version`, `wineVersion`, `architecture`
- `graphics` (DXMT, DXVK, mtld3d, gldirect entries)
- `formatVersion`, `root`, `loader`, `server`, `libraryPath`
- `environment`, `capabilities`, `prefixSetup`
- Placeholders: `${root}`, `${folder}`, `${prefix}`, `${home}`

---

## Coding Standards and Guidelines

### Documentation Conventions

- **Confidence tagging:** Claims are tagged inline as `[confidence: high/medium/low]`.
- **⚠️ VERIFIER CAUTION:** Marks places where adversarial fact-checking downgraded, corrected, or refuted findings. Do not skip these.
- **macOS-specific unknowns** are called out explicitly, since most primary evidence is from Linux/Proton.

### Code Style Notes

- Patches live in `patches/` with numbered subdirectories (e.g., `patches/x64/stage1-macos/`, `patches/x64/stage2-dwproton/`, `patches/runtime/`, `patches/dxvk/`, `patches/moltenvk/`, `patches/kosmickrisp/`, `patches/fex/`, `patches/mtld3d/`, `patches/gldirect/`).
- Patch naming convention: `NNNN-description.patch` (e.g., `0001-...`, `0010-...`).
- Runtime patches: `NNN-description.patch` (e.g., `0001`, `0035`, `0095`).
- FEX patches: `NNN-description.patch` (e.g., `0001`, `0005`, `0013`, `0014`).

### Commit and Patch Hygiene

- Patches should apply cleanly to a fresh Wine tree; verify with `git apply --check`.
- Keep patch headers descriptive; include origin attribution (e.g., "ported from dw-proton", "from Siliconium").
- Preserve license attribution (LGPL-2.1 for Wine portions, MIT for some components).

---

## Testing Procedures

### Runtime Test Suite

The primary test entry point is:

```bash
scripts/test-finewine-runtime.sh
```bash

This runs a suite of runtime tests including:

- MSync tests
- Fullscreen tests
- File dialogs
- Native menus
- Mac look (controls, alerts)
- Mac shell (Dock, notifications, dialogs)
- Shader overlay
- Shader activity
- IME keys
- Live controls
- Code rewrite / generated code
- Memory tests
- Vulkan device tests
- D3D11/D3D12/D3D9 tests
- Media tests
- Steam tests
- DLSS tests
- Ray tracing tests
- MoltenVK tests
- KosmicKrisp tests
- GLDirect tests
- mtld3d tests
- FEX tests
- x64 stress tests

### Individual Test Programs

Tests live in `tests/runtime/` and `tests/moltenvk/`:

| Test | Purpose |
|---|---|
| `tests/runtime/d3d11-clear.c` | D3D11 device creation + clear |
| `tests/runtime/d3d12-clear.c` | D3D12 device creation + clear |
| `tests/runtime/vulkan-device.c` | Vulkan device creation |
| `tests/runtime/fullscreen.c` | Fullscreen behavior |
| `tests/runtime/file-dialogs.c` | File dialogs |
| `tests/runtime/mac-look.c` | Mac look/controls |
| `tests/runtime/shader-overlay.c` | Shader overlay |
| `tests/runtime/shader-activity.c` | Shader activity |
| `tests/runtime/ime-keys.c` | IME keys |
| `tests/runtime/code-rewrite-silent.c` | Code rewrite |
| `tests/runtime/memory.c` | Memory |
| `tests/runtime/threads.c` | Thread creation |
| `tests/runtime/x64-stress.c` | x64 stress |
| `tests/runtime/dlss-*.c` | DLSS tests |
| `tests/runtime/mtld3d-*.c` | mtld3d tests |
| `tests/runtime/gldirect-*.c` | GLDirect tests |
| `tests/runtime/kosmickrisp-*.c` | KosmicKrisp tests |
| `tests/runtime/moltenvk-*.c` | MoltenVK tests |

### Test Execution Examples

```bash

# Run the full runtime test suite

scripts/test-finewine-runtime.sh

# Run specific tests with flags

FINEWINE_TEST_FULLSCREEN=1 scripts/test-finewine-runtime.sh
FINEWINE_TEST_NOTIFICATIONS=1 scripts/test-finewine-runtime.sh
FINEWINE_TEST_OVERLAY_FALLBACK_MATERIAL=1 scripts/test-finewine-runtime.sh
FINEWINE_TEST_EXE=... scripts/test-finewine-runtime.sh

# Build and run specific test programs

swift test --filter <TestName>
```html

### Test Infrastructure

- **Swift tests:** `finewine-app/Tests/FineWineCoreTests/`
- **Native test programs:** `tests/` compiled with the runtime
- **Runtime patches:** Some tests require runtime patches (e.g., `FINEWINE_TEST_FULLSCREEN` requires patch 0012).

---

## CI/CD Pipeline

### GitHub Workflows

The repository has three main GitHub Actions workflows:

| Workflow | File | Purpose |
|---|---|---|
| **Build** | `.github/workflows/build.yml` | Build CI |
| **Nightly** | `.github/workflows/nightly.yml` | Nightly builds |
| **Wiki** | `.github/workflows/update-wiki.yml` | Generate Wiki documentation |

### CI/CD Badges

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

### CI/CD Considerations

- Release builds require CrossOver 26.3 ABI compatibility.
- The swap scripts must re-seal code signatures after module swaps.
- Nightly builds may include pre-release patches.

---

## Contribution Guidelines

### General

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

### Rosetta Fixes

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

### Contribution Areas

- Build and deploy scripts
- Apps (FineWine, patcher)
- Testing on more chips and macOS versions
- Documentation improvements

---

## Debugging and Troubleshooting Tips

### Key Debugging Commands

```bash

# Capture failure logs

scripts/01-capture-failure.sh

# Launch with debug logging

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx

# Endfield_FineWine Development Documentation

## Table of Contents

- [1. Development Environment Setup](#1-development-environment-setup)
- [2. Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
- [3. Project Structure and Architecture](#3-project-structure-and-architecture)
- [4. Testing Procedures](#4-testing-procedures)
- [5. CI/CD Pipeline](#5-cicd-pipeline)
- [6. Contribution Guidelines](#6-contribution-guidelines)
- [7. Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
- [8. Build and Release Processes](#8-build-and-release-processes)
- [9. Code Review Procedures](#9-code-review-procedures)
- [10. Development Tools and Resources](#10-development-tools-and-resources)
- [Appendices](#appendices)

---

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for build tree |
| **Memory** | 16 GB minimum; 24 GB+ recommended for optimal performance |

### 1.2 Dependencies

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Build tools

brew install gcenx/wine/cx-llvm  # or compile bundled clang/LLVM from source
```bash

### 1.3 Environment Variables

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 1.4 Build Verification

```bash

# Verify CrossOver version and Wine architecture

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Check macOS version

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```text

---

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags** are inline as `[confidence: high/medium/low]` on claims where they matter
- **macOS-specific unknowns** are called out explicitly with `⚠️ VERIFIER CAUTION` markers
- All primary evidence is from **Linux/Proton**; Linux→macOS portability is the central risk
- Use `⚠️` for warnings and important notes

### 2.2 Documentation Conventions

- Docs numbered `00`–`09` were written during research/planning phase
- `10`–`14` track implementation results
- User-facing guides are unnumbered (`installation.md`, `graphics-performance.md`, `troubleshooting.md`)
- Confidence levels are tagged inline
- `⚠️ macOS unknown` marks claims where primary evidence is Linux/Proton

### 2.3 Code Style

- Use consistent indentation (2 spaces)
- Follow existing project naming conventions
- Document all non-obvious decisions
- Keep code comments concise but informative
- Use meaningful variable names

### 2.4 Licensing Notes

- Scripts (`scripts/`) and documentation (`docs/`, README): MIT
- Patches (`patches/`): LGPL-2.1-or-later (Wine's license)
- `stage2-dwproton/` patches originate from dw-proton project
- This repo's source does not include Wine, CrossOver, Apple's GPTK, or the game

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── docs/                    # Comprehensive documentation
├── patches/                 # Wine patch inventory + licensing
├── scripts/                 # Build/swap/bottle/launch/capture scripts
├── patcher-app/             # FineWine Patcher.app GUI (SwiftPM)
├── .github/                 # CI/CD workflows
├── mod-injection/           # Modding research sub-package
└── README.md               # Quick start overview
```text

### 3.2 Key Documentation Files

| File | Purpose |
|------|---------|
| `project-information/00-EXECUTIVE-SUMMARY.md` | Pre-work summary (superseded) |
| `project-information/01-ace-anticheat-and-endfield.md` | ACE anti-cheat specifics |
| `project-information/02-dwproton-ace-patches.md` | Patch-level inventory of dw-proton fixes |
| `project-information/03-crossover-wine-architecture.md` | CrossOver Wine on macOS architecture |
| `project-information/04-building-crossover-wine.md` | Building CrossOver Wine from source |
| `project-information/05-swapping-into-crossover.md` | Swapping Wine into CrossOver.app |
| `project-information/06-graphics-and-gptk.md` | Graphics backends and GPTK4 |
| `project-information/07-rosetta-and-windows-spoofing.md` | Rosetta 2 detection surface |
| `project-information/08-risks-unknowns-open-questions.md` | Risk register |
| `project-information/09-implementation-roadmap.md` | Implementation roadmap |
| `project-information/10-milestone-1-results.md` | Milestone 1 results |
| `project-information/11-linux-vs-macos-comparison.md` | Linux vs macOS comparison |
| `project-information/12-stage1-protector-fault.md` | Stage 1 protector fault investigation |
| `project-information/13-working-solution.md` | The working solution ✅ |
| `project-information/14-ace-core-regression.md` | ACE-CORE regression analysis |
| `project-information/15-launcher-qtwebengine-crash.md` | Launcher crash investigation |
| `references.md` | Consolidated source list |

### 3.3 Architecture Overview

```html
Game (Endfield.exe) → VMProtect/TenProtect protector → ACE Anti-Cheat → Graphics
                                                          ↓
                                                    D3DMetal/DXMT/DXVK
                                                          ↓
                                                    Apple Silicon GPU (Metal)
```text

### 3.4 Core Fixes

1. **Rosetta 2 Bug Fixes** (2 fixes in `signal_x86_64.c`):
  - Multi-byte `0F 1F` NOP exception loop skipping
  - Privileged `mov cr3` opcode classification fix

2. **dw-proton Anti-Cheat Port** (17 ntoskrnl.exe backports + int3 spoof + QPC timing)

3. **Surgical Module Swap** (3 core modules into CrossOver):
  - `ntdll.so` - Rosetta signal fixes + QPC timing
  - `kernel32.dll` - `KiUser*Dispatcher` int3 spoof
  - `ntoskrnl.exe` - 17 backported NT kernel functions

### 3.5 Graphics Pipeline

- **Recommended**: DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`
- **GPTK4 optional**: Upgrades D3DMetal 3.0 → 4.0 for DX12 → Metal 4
- **DLSS**: Do NOT enable under DXMT (causes black screen)
- **Upscaling**: TAAU or AMD FSR3 recommended

---

## 4. Testing Procedures

### 4.1 Test Coverage

| Area | Status |
|------|--------|
| **Has Tests**: True | ✅ |
| **CI/CD**: True | ✅ |

### 4.2 Test Scripts

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Launch game with debug logging

./scripts/launch-endfield.sh

# Build patched Wine

./scripts/build-wine.sh all

# Swap into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh
```bash

### 4.3 Debug Logging

```bash

# Lightweight: only error channels

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1

# Full log with CX_LOG

CX_LOG="$OUTDIR/cxlog.txt" "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+process,+module,+loaddll,+seh,+unwind,+threadname" --wait-children --cx-app "$TARGET"
```bash

### 4.4 Test Scenarios

- **Stage 1**: Verify protector (EndfieldBase.dll) runs past `0x6CD268` fault
- **Stage 2**: Confirm ACE loads past int3 spoof and ntoskrnl backports
- **Stage 3**: Test graphics backend (DXMT vs D3DMetal vs DXVK)
- **Stage 4**: Validate GPTK4/D3DMetal 4 upgrade
- **Stage 5**: Mod injection with EFMI (optional)

---

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

The project uses GitHub Actions for continuous integration:

```yaml

# .github/workflows/build.yml

# Build patched Wine and generate artifacts

# .github/workflows/nightly.yml

# Nightly builds and testing

# .github/workflows/update-wiki.yml

# Generate wiki documentation

```python

### 5.2 Build Pipeline

1. **Trigger**: Push to main branch or manual dispatch
2. **Steps**:
  - Checkout repository
  - Set up dependencies (Homebrew, cx-llvm)
  - Build patched Wine from source
  - Apply all patches (`git apply`)
  - Build artifacts
  - Sign and package

### 5.3 Nightly Pipeline

- Runs on schedule (nightly)
- Builds latest release/patch
- Generates wiki documentation
- Tests on reference hardware (M4 Pro, macOS 27.0)

### 5.4 Wiki Generation

```yaml

# update-wiki.yml

# Generates documentation wiki from docs/

# Runs on every push to main

```text

### 5.5 CI/CD Artifacts

- Patched Wine binaries
- Release notes
- Wiki documentation
- Debug logs (on failure)
- Build timestamps

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make changes** following coding standards
4. **Test your changes** thoroughly
5. **Commit with clear messages**
6. **Push to your fork**
7. **Open a Pull Request**

### 6.2 Pull Request Process

1. Ensure PR title follows convention: `[area] description`
2. Fill PR template completely
3. Link to related issues
4. Ensure all CI checks pass
5. Address reviewer feedback
6. Maintainer merges after approval

### 6.3 Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No harassment or discrimination
- Follow project conventions

### 6.4 Recognition

- Contributors listed in `CREDITS.md`
- Significant contributors may be added to maintainers team
- Acknowledgment in release notes

---

## 7. Debugging and Troubleshooting

### 7.1 Common Failures and Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Version mismatch | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `swap-into-crossover.sh` to re-seal |
| **ACE "driver error 13"** | Patched modules not loading | Verify swap paths and launch patched app |
| **Launcher crashes (QtWebEngine)** | Chromium renderer failure | Use `scripts/launch-endfield.sh` or direct `wine --cx-app` path |
| **White/blank screen** | Game reset to Vulkan/DX12 | Set renderer to DirectX 11 (`-force-d3d11`) |
| **Vulkan black screen after FPS change** | MoltenVK swapchain bug | Upgrade to MoltenVK 1.4.2 or use DX11 |
| **Vulkan pipeline cache stale** | Old PSO cache from previous build | Delete `vulkan_pso_cache.bin` manually |
| **DLSS causes black screen** | NVIDIA DLSS under DXMT | Use TAAU or FSR3 instead |
| **High Resolution Mode white screen** | Quadruples pixel count | Leave High Resolution Mode off |
| **Memory-pressure freeze (16 GB Macs)** | Swap past ~6 GB | Quit background apps, free memory |

### 7.2 Capture Failure Logs

```bash

# Using capture script

./scripts/01-capture-failure.sh

# Manual capture

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "err+all,+ntoskrnl,+module,+loaddll" \
    --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

# OS-level tracing (for file/network)

sudo fs_usage -f filesys  # watch file system

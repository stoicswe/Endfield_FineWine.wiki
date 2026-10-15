# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci--cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools Links](#10-development-tools-links)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |

### 1.2 Software Dependencies

```bash

# Required toolchain

xcode-select --install              # Xcode Command Line Tools
brew install bison                  # >= 3.0 (critical: macOS system bison is 2.3)
brew install mingw-w64              # Windows cross-compiler
brew install meson                  # Build system
brew install pkg-config             # Build configuration
brew install flex                   # Lexer generator

# CrossOver (licensed)

# Download from: https://www.codeweavers.com/crossover

# Version: 26.3 specifically (Wine 11.0 ABI match)

# Game (licensed)

# Arknights: Endfield via Gryphline launcher

```bash

### 1.3 Environment Configuration

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Set up build environment variables

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Verify toolchain

which bison    # Must NOT be /usr/bin/bison
clang --version
make --version
```text

### 1.4 Repository Layout Overview

```text
Endfield_FineWine/
├── patches/                  # Wine patches (LGPL-2.1)
│   ├── stage1-macos/         # Rosetta 2 signal fixes
│   ├── stage2-dwproton/      # dw-proton ACE patches
│   └── moltenvk/             # Patched MoltenVK
├── scripts/                  # Build/swap/bottle/launch scripts
├── patcher-app/              # FineWine Patcher.app GUI (Swift)
├── docs/                     # Full engineering documentation
├── mod-injection/            # Modding research (XXMI/EFMI)
├── tests/                    # Test suite
└── .github/                  # CI/CD workflows & scripts
```text

---

## 2. Coding Standards and Guidelines

### 2.1 License Compliance

| Component | License | Notes |
|---|---|---|
| `scripts/`, `docs/`, README | **MIT** | Permissive; can be relicensed |
| `patches/` | **LGPL-2.1-or-later** | Wine's license; MIT cannot relicense |
| `stage2-dwproton/` | **Upstream dw-proton authors** | Retain original author rights |
| Built artifacts | **LGPL-2.1-or-later** + **Apache-2.0** (MoltenVK) | See `patcher-app/README.md` |

### 2.2 Patch Development Conventions

- All Wine patches must apply cleanly against CrossOver 26.3's Wine 11.0 source
- Patches are organized in `patches/` by stage:
  - `stage1-macos/` — Rosetta 2 fixes (our original work)
  - `stage2-dwproton/` — Ported from Linux dw-proton project
  - `ace-core/` — ACE-CORE driver regression fixes
- Each patch file should include a descriptive header comment explaining the purpose
- Use `git apply` for patch application; verify with `--check` before full apply

### 2.3 Code Style

- **C code** (Wine patches): Follow existing Wine coding style (K&R braces, `/* */` comments)
- **Shell scripts**: Use `set -euo pipefail`, quote all variables, add comments for non-obvious steps
- **Swift** (patcher app): Follow Apple's Swift API design guidelines
- **Python** (CI scripts): PEP 8 compliant, type hints where appropriate

### 2.4 Ethics & Scope

- This is **compatibility work** (same category as Valve's Proton on Linux)
- **No** in-game advantage, **no** modified game logic, **no** DRM circumvention
- Does **NOT** bypass anticheat — adjusts the Crossover env to allow Endfield's anticheat to run
- Running the game in an unsupported configuration may violate its ToS; risk is the user's
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

---

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect Armor"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-CORE*.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17+ backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.2 The Two Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

**Bug 1: Multi-byte NOP (`0F 1F`) fault**
- VMProtect emits hundreds of thousands of `0F 1F` NOPs
- Rosetta 2 erroneously raises illegal-instruction faults on some forms
- **Fix:** Decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past the instruction

**Bug 2: Privileged instruction (`mov reg, cr3`) mis-classification**
- ACE's kernel driver reads `CR3` control register as an anti-VM probe
- On real x86: `#GP` → `EXCEPTION_PRIV_INSTRUCTION` (ACE expects this)
- Under Rosetta 2: arrives as invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION` (wrong code)
- **Fix:** Inspect the faulting opcode with `is_privileged_instr()` before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`

### 3.3 Module Swap Architecture

Only **three core modules** are swapped into CrossOver:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions |

**The `LC_RPATH` Dependency:** CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` which depends on `@rpath/libgnutls.30.dylib`. The swap script bakes `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

### 3.4 Graphics Translation Pipeline

| Backend | Flag | Rendering | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | Recommended |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | 🔶 Slower | Works but lower FPS |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader stutter |
| **DirectX 12** | N/A | ❌ Broken | N/A | `Cannot load DXIL conversion library` |

> ⚠️ **Do NOT enable NVIDIA DLSS** under DXMT — it causes a black screen. Use **TAAU** or **AMD FSR3** instead.

### 3.5 Directory Structure

```html
Endfield_FineWine/
├── patches/
│   ├── stage1-macos/              # 2 Rosetta signal fixes (our original work)
│   ├── stage2-dwproton/
│   │   ├── misc/                  # int3 spoof, NtDelayExecution QPC, wdfldr stubs
│   │   ├── em-backports/          # 17 ntoskrnl.exe kernel backports
│   │   └── ace-core/              # ACE-CORE driver regression fixes
│   └── moltenvk/                  # Patched MoltenVK (Vulkan → Metal)
├── scripts/
│   ├── build-wine.sh              # deps → fetch → patch → configure → build
│   ├── swap-into-crossover.sh     # Deploy into CrossOver + code-signing
│   ├── create-bottle.sh           # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh          # Start game directly with -force-d3d11
│   ├── make-launcher-app.sh       # Create double-clickable launcher alias
│   ├── build-moltenvk.sh          # Build patched MoltenVK
│   ├── package.sh                 # Create release artifacts
│   ├── apply-modules.sh           # Apply swapped modules
│   └── 01-capture-failure.sh      # Capture debug logs for bug reports
├── patcher-app/
│   ├── Sources/FineWinePatcher/   # Swift GUI application
│   └── Tests/                     # Swift test suite
├── docs/
│   ├── installation.md            # User-facing setup guide
│   ├── graphics-performance.md    # Graphics backend guide
│   ├── troubleshooting.md         # Common failures & fixes
│   ├── technical.md               # Full engineering deep-dive
│   ├── performance.md             # Hardware specs & FPS targets
│   └── project-information/       # 00-15 numbered research docs
├── mod-injection/                 # XXMI/EFMI modding research
├── tests/
│   └── test-msync-waitall.py      # MSync waitall test
└── .github/
    ├── scripts/
    │   ├── generate-wiki.py       # Wiki documentation generator
    │   └── generate-release-notes.py  # Release notes generator
    └── workflows/
        ├── build.yml              # Main build CI
        ├── nightly.yml            # Nightly build CI
        └── update-wiki.yml        # Wiki update CI
```yaml

---

## 4. Testing Procedures

### 4.1 Test Suite

The project has tests in `tests/test-msync-waitall.py`. Run them with:

```bash
python -m pytest tests/ -v
```python

### 4.2 Manual Testing Checklist

**Pre-launch verification:**
```bash

# Verify patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Verify bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep -E "CX_GRAPHICS_BACKEND|WINEMSYNC"

# Verify swapped modules

md5 /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
md5 build/wine-build64/dlls/ntdll/ntdll.so
```bash

**Launch testing:**
```bash

# Direct game launch (recommended for testing)

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh         # Full CrossOver log

# With specific Wine debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+ntoskrnl,+module,+loaddll,+seh,+process" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### 4.3 Known Test Configurations

| Test | Platform | Status |
|---|---|---|
| M4 Pro (24 GB), macOS 27.0, CrossOver 26.3 | Apple Silicon | ✅ 120 FPS Max settings |
| M3, macOS 26.5 | Apple Silicon | ✅ Verified |
| M4 (16 GB), macOS 27.0 | Apple Silicon | ✅ Playable (memory-limited) |
| MacBook Air | ❌ | Not recommended (no active cooling) |

### 4.4 Failure Capture Procedure

```bash

# Capture a failure log for bug reports

./scripts/01-capture-failure.sh

# The script uses WINEDEBUG channels. Key channels:

# +ntoskrnl  - Kernel driver calls

# +module    - Module loading

# +loaddll   - DLL loading (most useful for mod work)

# +seh       - Exception handling

# +process   - Process lifecycle

```python

---

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

The project has three GitHub Actions workflows:

| Workflow | Purpose | Badge |
|---|---|---|
| `build.yml` | Main build verification | [![build](...)](...) |
| `nightly.yml` | Nightly automated builds | [![nightly](...)](...) |
| `update-wiki.yml` | Auto-generate wiki documentation | [![Generate Wiki](...)](...) |

### 5.2 Build Pipeline

The CI pipeline (`build.yml`) typically performs:
1. Checkout repository
2. Install dependencies (Homebrew packages)
3. Build patched Wine (`./scripts/build-wine.sh all`)
4. Run test suite
5. Build patcher app (Swift)
6. Upload artifacts

### 5.3 Nightly Pipeline

The nightly pipeline (`nightly.yml`):
1. Runs on a schedule (e.g., daily at 2 AM UTC)
2. Builds with latest dependency versions
3. Tests against newest CrossOver source if available
4. Reports regression status

### 5.4 Wiki Generator

The `update-wiki.yml` workflow:
1. Runs `scripts/generate-wiki.py`
2. Converts `docs/` markdown files to GitHub Wiki format
3. Commits changes to the wiki repository

### 5.5 CI Scripts

**`.github/scripts/generate-wiki.py`:** Converts the `docs/` directory structure into a GitHub-compatible wiki with proper navigation and cross-links.

**`.github/scripts/generate-release-notes.py`:** Auto-generates release notes from:
- Git commit history (categorized by type)
- Linked issues and PRs
- Changed files summary
- Download instructions

### 5.6 Environment Variables for CI

```yaml

# Example CI configuration

env:
  MACOS_VERSION: "27.0"
  CROSSOVER_VERSION: "26.3"
  WINE_BUILD_JOBS: "10"  # Matches M4 Pro core count
  TEST_SUITE: "full"
```text

---

## 6. Contribution Guidelines

### 6.1 Getting Started

1. **Fork the repository** and clone your fork
2. **Create a feature branch:** `git checkout -b feature/my-fix`
3. **Make your changes**

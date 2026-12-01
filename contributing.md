# Endfield_FineWine — Development Documentation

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
- [Development Tools and Resources](#development-tools-and-resources)

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer recommended | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 specifically | Licensed install from codeweavers.com |
| **Xcode CLT** | `xcode-select --install` | Required for build tools |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | `brew.sh` |
| **Disk / time** | ~5 GB for build tree | Build takes ~20–60 min |

### Build Dependencies

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```bash

### Source Acquisition

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Download CrossOver 26.3 Wine source

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
```bash

### Build Environment Configuration

```bash

# Set up environment variables (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```python

### Verified Build Path

**Important:** The DIY FOSS build produces **x86_64 (Intel) Wine binaries that run under Rosetta 2** — it is NOT a native arm64 Wine. This is the recommended path and sidesteps the `cx-llvm` blocker. The `win32on64` compiler is not needed for 64-bit-only games like Arknights: Endfield.

---

## Coding Standards and Guidelines

### General Principles

- **Minimal changes**: The build is intentionally minimal (no bundled fonts/TLS/graphics libs). Only swap 3 core modules into CrossOver, which provides everything else.
- **64-bit only**: Endfield is 64-bit only, so builds use the standard toolchain — no `cx-llvm`/`win32on64` needed.
- **Rosetta 2 compatibility**: All x86_64 code runs through Rosetta 2 on Apple Silicon. The int3 hack `#ifdef __x86_64__` only compiles into x86_64 Wine builds.

### Code Style

- **Shell scripts**: Use `#!/usr/bin/env arch -x86_64 bash` pattern (GabLeRoux convention)
- **Python scripts**: Follow standard Python conventions; scripts in `patcher-app/scripts/` and `tests/` directories
- **Commenting**: Critical fixes and workarounds must be well-documented (e.g., Rosetta signal handling fixes)
- **Error handling**: Scripts should fail fast with clear error messages

### Key Conventions from the Codebase

```bash

# Example from build scripts

./scripts/build-wine.sh all          # One-shot: deps -> fetch source -> apply patches -> configure -> build
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```javascript

### Naming Conventions

- Scripts use `snake_case` naming: `build-wine.sh`, `swap-into-crossover.sh`
- Patch files follow `00XX-descriptive-name.md` pattern
- Runtime.json fields use `snake_case` or `camelCase` as specified in format docs
- Environment variables use `UPPER_SNAKE_CASE`: `WINEMSYNC`, `CX_GRAPHICS_BACKEND`, `FINEWINE_DLSS`

---

## Project Structure and Architecture

### High-Level Organization

```text
Endfield_FineWine/
├── finewine-app/              # Standalone menu bar app with its own Wine runtime
│   ├── README.md
│   └── Sources/               # SwiftUI app code
├── patcher-app/               # App that patches CrossOver for Endfield
│   ├── README.md
│   └── Sources/               # SwiftPM GUI code
├── docs/                      # Comprehensive documentation (this repo)
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   └── ... (many more)
├── patches/                   # Wine patch inventory + licensing
├── scripts/                   # Build/swap/bottle/launch/capture scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── ...
├── .github/                   # CI/CD workflows
│   └── workflows/
├── tests/                     # Test programs and suites
│   ├── test-finewine-runtime.sh
│   └── runtime/               # Test programs
└── references.md              # Consolidated source list
```bash

### Core Architecture

The project solves three independent layers blocking Arknights: Endfield on macOS:

1. **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`)
  - Fixed by Rosetta 2 NOP-skip and privileged instruction fixes
  - Two novel Rosetta 2 signal handling fixes in `dlls/ntdll/unix/signal_x86_64.c`

2. **ACE (Anti-Cheat Expert) Anti-Cheat**
  - Kernel driver `ACE-BASE.sys` + user-mode components
  - Ported from dw-proton (Dawn Winery) with 4 key patches
  - Em-backports for 17 ntoskrnl.exe functions

3. **Graphics translation pipeline**
  - DXMT (D3D11 → Metal translation)
  - D3DMetal (Apple's Game Porting Toolkit)
  - MoltenVK (Vulkan → Metal)
  - GPTK4 (optional, for best performance)

### Key Technical Documents

- `technical.md` — Comprehensive technical architecture overview
- `01-ace-anticheat-and-endfield.md` — ACE specifics and Endfield details
- `02-dwproton-ace-patches.md` — Patch-level inventory of dw-proton fixes
- `06-graphics-and-gptk.md` — Graphics backends and GPTK overview
- `13-working-solution.md` — The complete working solution summary

### Runtime Format

- `runtime.json` describes Wine builds for FineWine prefixes
- Format version 2 with fields: `id`, `name`, `version`, `wineVersion`, `architecture`, `graphics`, `formatVersion`, `root`, `loader`, `server`, `libraryPath`, `environment`, `capabilities`, `prefixSetup`
- Capabilities include: `upscaling`, `dlss`, `gpuIdentity`, `fullScreenModes`, `msync`, etc.

---

## Testing Procedures

### Test Suites

| Test Script | Purpose |
|-------------|---------|
| `scripts/test-finewine-runtime.sh` | Full runtime test suite (12+ checks) |
| `tests/runtime/compat-switches.c` | Compatibility switches testing |
| `tests/runtime/game-cases.c` | Game-specific case tests |
| `tests/runtime/media.c` | Media playback tests |
| `tests/runtime/shader-activity-protocol.c` | Shader activity overlay protocol |
| `tests/runtime/file-dialogs.c` | File dialog tests |
| `tests/runtime/mac-dialogs.c` | macOS dialog tests |
| `tests/runtime/native-menus.c` | Native menu tests |

### Running Tests

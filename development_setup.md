# Endfield_FineWine Development Documentation

**Arknights: Endfield on Apple Silicon macOS via custom-patched CrossOver Wine**

This documentation covers the development, build, test, and contribution workflows for the Endfield_FineWine project. It is intended for maintainers, contributors, and advanced users who want to understand or modify the patching toolchain.

---

## 1. Project Overview

### Purpose

Endfield_FineWine provides compatibility patches and deployment scripts that allow **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine build. The project addresses three independent blocking layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### What This Project Is

- A set of **patches to CrossOver's (LGPL) Wine**, plus scripts and documentation to build and deploy them.
- A **minimal 64-bit-only Wine build** with surgical module replacement into CrossOver (only 3 core modules are swapped).
- **Not** a redistribution of CrossOver, Wine, Apple's Game Porting Toolkit, or the game. Users bring their own licensed copies.

### Scope & Ethics

- **Own the game.** This is compatibility work (same category as Valve's Proton on Linux).
- **No in-game advantage, no modified game logic, no DRM circumvention.**
- Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### License

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| `stage2-dwproton/` patches | dw-proton (Dawn Winery) project; retain upstream authors' rights |
| Built artifacts (e.g. `FineWine Patcher.app`) | Bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0) |

---

## 2. Development Environment Setup

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Initial Setup

```bash

# 1. Install Xcode Command Line Tools

xcode-select --install

# 2. Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 4. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Verify Environment

```bash

# Check architecture

uname -m          # Should return arm64
sysctl -n machdep.cpu.brand_string

# Check Rosetta 2 status

pgrep oahd        # Should return a PID if Rosetta is running

# Check CrossOver installation

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString  # Should be 26.3
```text

---

## 3. Project Structure & Architecture

### Directory Layout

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
├── patches/
│   ├── README.md
│   ├── stage1-macos/          # Novel Rosetta 2 signal-handling fixes
│   ├── stage2-dwproton/       # dw-proton ACE anti-cheat ports
│   │   └── ace-core/          # ACE-CORE regression fixes
│   └── moltenvk/              # Patched MoltenVK
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   ├── 01-capture-failure.sh
│   ├── build-moltenvk.sh
│   ├── package.sh
│   └── apply-modules.sh
├── tests/
│   └── test-msync-waitall.py
├── patcher-app/               # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── docs/
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── project-information/
└── mod-injection/             # XXMI / EFMI modding research
    └── README.md
```python

### Code Structure

The project contains Python scripts in `.github/scripts/` and `tests/`:

| File | Purpose |
|------|---------|
| `.github/scripts/generate-wiki.py` | Generates wiki documentation from markdown sources |
| `.github/scripts/generate-release-notes.py` | Generates release notes for GitHub releases |
| `tests/test-msync-waitall.py` | Tests MSync wait-all behavior |

### Technical Architecture

#### Core Fixes

1. **Rosetta 2 Signal Handling Fixes** (`dlls/ntdll/unix/signal_x86_64.c`)
  - **Bug 1:** Rosetta faults on multi-byte NOP (`0F 1F`). Fix: decode instruction length and skip past it.
  - **Bug 2:** Rosetta mis-classifies privileged instructions (`mov reg, cr3`). Fix: deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`.

2. **Anti-Cheat Port** (from Linux dw-proton / Dawn Winery)
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing loops in `ntdll.so`

3. **Surgical Module Swap**
   Only 3 Wine modules are swapped into CrossOver:
   | Module | Location | Responsibility |
   |--------|----------|----------------|
   | `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + QPC timing |
   | `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
   | `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

4. **LC_RPATH Correction**
   `ntdll.so` needs `@loader_path/../../../lib64` rpath injected so `cxcompatdb.so` can load `libgnutls.30.dylib` and initialize D3DMetal correctly.

#### Graphics Pipeline

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11-to-Metal translation layer)
       │
       ▼
Metal Framework / Apple Silicon GPU
```yaml

**Recommended configuration (October 2026):**
- CrossOver Backend: `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`)
- Launch Flag: `-force-d3d11`
- GPTK Patch: v4 (highly recommended)
- Upscaling: TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with NGX fix

---

## 4. Build Process

### One-Shot Build

```bash
./scripts/build-wine.sh all
```bash

This performs: deps → fetch → apply → configure → build (~20–60 min).

### Step-by-Step Build

```bash

# Install build dependencies

./scripts/build-wine.sh deps

# Download CrossOver 26.3 Wine source (~142 MB), git-init it

./scripts/build-wine.sh fetch

# Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# Configure 64-bit-only, under arch -x86_64 (Rosetta host)

./scripts/build-wine.sh configure

# Build with make -j

./scripts/build-wine.sh build
```bash

### Deploy into CrossOver (Scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set)
3. Re-seals the bundle with an ad-hoc signature
4. Verifies the bundle
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
6. Creates a double-clickable `Arknights Endfield.app` launcher

### Deploy into CrossOver (Manual)

See [docs/installation.md](docs/installation.md) for the manual swap procedure using `ditto`, `install_name_tool`, and `codesign`.

### Create Bottle and Install Game

```bash
./scripts/create-bottle.sh
```bash

Creates the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync). Then install the Gryphline launcher into it via CrossOver's GUI.

### Launch the Game

```bash

# Via the double-clickable launcher (recommended)

open "/Applications/Arknights Endfield.app"

# Or directly via script

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log
```python

---

## 5. Testing Procedures

### Test Suite

The project includes a Python test suite located in `tests/`:

| Test File | Purpose |
|-----------|---------|
| `tests/test-msync-waitall.py` | Tests MSync wait-all behavior |

### Running Tests

```bash

# Run the MSync test

python3 tests/test-msync-waitall.py
```python

### Failure Capture

To capture logs for debugging and bug reports:

```bash

# Capture a failure log with Wine debug channels

./scripts/01-capture-failure.sh

# With specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh
```bash

### Debug Logging Methods

CrossOver's `bin/wine` is a Perl wrapper that manages `WINEDEBUG`. Use these methods:

```bash

# Full log: wrapper's own log + default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only requested channels on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```python

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends `--debugmsg` channels.

---

## 6. CI/CD Pipeline

The project uses GitHub Actions for continuous integration and delivery.

### Workflows

| Workflow | Badge | Purpose |
|----------|-------|---------|
| `build.yml` | [![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) | Wine CI builds |
| `nightly.yml` | [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) | Nightly builds |
| `update-wiki.yml` | [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) | Wiki documentation generation

# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build System](#build-system)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Release Process](#release-process)
10. [Code Review Procedures](#code-review-procedures)
11. [Contribution Guidelines](#contribution-guidelines)
12. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1) for ACE anti-cheat compatibility
- **Build scripts** for compiling patched Wine modules
- **Deployment scripts** for surgical module swapping into CrossOver
- **GUI Patcher App** (Swift) for end-user installation
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

- Two novel Rosetta 2 CPU bug fixes in `signal_x86_64.c`
- Port of 17 `ntoskrnl.exe` kernel backports from dw-proton
- `KiUser*Dispatcher` int3 spoof for tpshell/VMProtect compatibility
- High-resolution QPC timing loops for ACE timing checks
- Surgical module swap architecture (only 3 modules replaced)

### License

- **Tooling, scripts, documentation, patcher UI**: GNU GPL-3.0-or-later
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **Built artifacts**: Bundle patched Wine modules (LGPL-2.1) + MoltenVK (Apache-2.0)

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **RAM** | 16 GB minimum (24 GB+ recommended) |
| **Disk** | ~5 GB for build tree |

### Software Dependencies

```bash

# macOS version

macOS 15 (Sequoia) or newer — tested on 27.0 / 26.5

# Required tools

xcode-select --install                    # Xcode Command Line Tools
brew install bison mingw-w64 meson pkg-config git  # Homebrew dependencies

# Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# CrossOver 26.3 (licensed, from codeweavers.com)

# Must be installed at /Applications/CrossOver.app

```bash

### Environment Variables

```bash

# Build configuration

export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Force x86_64 build under Rosetta (critical for int3 hack)

# The build scripts handle this via `arch -x86_64`

# Optional: Disable UI for CI/piped output

export NO_UI=1
```python

### Repository Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify CrossOver 26.3 is installed

ls /Applications/CrossOver.app
```text

---

## Project Structure & Architecture

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # CI/CD automation scripts
│   │   ├── generate-wiki.py
│   │   ├── announce-discord-release.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── update-issue-version-dropdowns.py
│   │   └── generate-release-notes.py
│   └── workflows/                  # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                           # User & technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── notproton.md
│   └── project-information/        # Engineering write-ups (00-17)
├── patcher-app/                    # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ContentView.swift       # SwiftUI interface
│   │   ├── ModChain.swift          # EFMI mod chain support
│   │   └── ...
│   ├── Tests/
│   ├── build-app.sh
│   └── README.md
├── patches/                        # Wine patches (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/           # Rosetta 2 fixes (novel)
│   │   │   ├── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip.patch
│   │   │   └── 0002-ntdll-signal_x86_64-Privileged-instr-fix.patch
│   │   ├── stage2-dwproton/        # Ported from dw-proton
│   │   │   ├── em-backports/       # 17 ntoskrnl.exe functions
│   │   │   ├── misc/               # int3 hack, NtDelayExecution QPC
│   │   │   └── ace-core/           # ACE-CORE regression fixes
│   │   └── moltenvk/               # Patched MoltenVK
│   └── README.md
├── scripts/                        # Build & deployment scripts
│   ├── build-wine.sh               # Main build orchestrator
│   ├── swap-into-crossover.sh      # Module swap + code signing
│   ├── create-bottle.sh            # Bottle creation & config
│   ├── launch-endfield.sh          # Game launch helper
│   ├── notproton-register.sh       # Steam/NotProton integration
│   ├── 01-capture-failure.sh       # Debug log capture
│   ├── build-moltenvk.sh           # MoltenVK build
│   ├── package.sh                  # Module packaging
│   ├── apply-modules.sh            # Module application
│   └── lib/                        # Shared shell libraries
│       └── menu-helper.sh
├── tests/
│   └── test-msync-waitall.py       # MSync test
├── LICENSE                         # GPL-3.0-or-later
├── CONTRIBUTING.md
└── README.md
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield.exe (Unity IL2CPP)                  │
└──────────────────────────┬──────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              VMProtect/TenProtect (EndfieldBase.dll)            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Rosetta Fix 1: 0F 1F NOP skip (signal_x86_64.c)       │   │
│  │  Rosetta Fix 2: mov cr3 → PRIV_INSTRUCTION              │   │
│  └─────────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ACE Anti-Cheat (ACE-BASE.sys)                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  kernel32.dll: KiUser*Dispatcher int3 spoof             │   │
│  │  ntoskrnl.exe: 17 backported kernel functions           │   │
│  │  ntdll.so: NtDelayExecution QPC timing                  │   │
│  │  ace-core/: DriverInit return-address fix + lsass.exe   │   │
│  └─────────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Unity Engine Renderer                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  -force-d3d11 → DXMT (D3D11→Metal)  ← RECOMMENDED      │   │
│  │  -force-metal → D3DMetal (GPTK4 optional)               │   │
│  │  -force-vulkan → MoltenVK (patched 1.4.2+)              │   │
│  └─────────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Apple Silicon GPU (Metal 3/4)                │
└─────────────────────────────────────────────────────────────────┘
```text

### Surgical Module Swap

Only **3 core modules** are replaced in CrossOver:

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Shell Scripts (Bash)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# Strict mode

set -euo pipefail
IFS=$'\n\t'

# Use functions for reusable logic

log_info() { echo "[INFO] $*"; }
log_error() { echo "[ERROR] $*" >&2; }
die() { log_error "$*"; exit 1; }

# Prefer local variables

main() {
    local target="${1:-default}"

# ...

}

# Quote all variables

cp "$SRC" "$DEST"

# Use [[ ]] for conditionals

if [[ -f "$FILE" ]]; then

# Document functions with comments

# build_wine - Builds the patched Wine tree

# Arguments:

# $1 - build stage (deps|fetch|apply|configure|build|all)

build_wine() {

# ...

}
```json

### Swift (Patcher App)

```swift
// Follow Swift API Design Guidelines
// Use async/await for concurrency
// Prefer value types (struct) over classes
// Document public APIs with /// comments

/// Applies the FineWine patches to a CrossOver app bundle.
/// - Parameters:
///   - source: Path to the original CrossOver.app
///   - destination: Path for the patched output
///   - options: Patching options (GPTK, mod chain, etc.)
/// - Throws: PatcherError on failure
func applyPatches(
    source: URL,
    destination: URL,
    options: PatchOptions
) async throws -> PatchedAppInfo {
    // Implementation
}
```html

### Patch Files

- Follow Wine's patch format (unified diff)
- Each patch addresses a single logical change
- Include descriptive commit messages in patch headers
- Test patches apply cleanly: `git apply --check patches/x64/stage1-macos/*.patch`

### Documentation

- Use Markdown with proper heading hierarchy
- Include confidence tags: `[confidence: high/medium/low]`
- Mark corrections: `⚠️ VERIFIER CAUTION`
- Tag macOS-specific unknowns: `⚠️ macOS unknown`

---

## Build System

### Build Script: `scripts/build-wine.sh`

```bash

# Full build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Individual stages

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # Compile with make -j

# Build output

# Patched Wine: build/wine-build64/

# Logs: build/*.log (full output always captured)

```bash

### Build Configuration

```bash

# 64-bit only (Endfield is 64-bit only)

# No win32on64, no cx-llvm needed

# Standard toolchain: Apple clang + mingw-w64

# Configure flags (from build-wine.sh)

../wine-src/configure \
    --enable-win64 \
    --disable-tests \
    --without-alsa --without-capi --without-dbus \
    --without-inotify --without-oss --without-pulse \
    --without-udev --without-usb --without-v4l2 \
    --without-gsm --without-quicktime --without-x \
    --with-vulkan
```bash

### Module Packaging

```bash

# Package built modules for deployment

./scripts/package.sh

# Apply modules to CrossOver copy

./scripts/apply-modules.sh
```bash

### MoltenVK Build (Optional)

```bash

# Requires full Xcode (not just CLT)

./scripts/build-moltenvk.sh

# Uses patches/x64/moltenvk/ (ported from mary-ext's fork)

```bash

---

## Testing Procedures

### Automated Tests

```bash

# MSync waitall test

python3 tests/test-msync-waitall.py

# Patcher app tests

cd patcher-app
swift test

# Runs 9 ModChain tests + engine tests

```text

### Manual Testing Checklist

#### 1. Build Verification

- [ ] `./scripts/build-wine.sh all` completes without errors
- [ ] All 3 patched modules exist in `build/wine-build64/`
- [ ] Modules are Mach-O 64-bit x86_64: `file build/wine-build64/dlls/ntdll/ntdll.so`

#### 2. Deployment Verification

- [ ] `./scripts/swap-into-crossover.sh` creates `/Applications/CrossOver_Endfield_Patch.app`
- [ ] `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` passes
- [ ] Patched modules present in deployed app:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
  ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
  ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

#### 3. Bottle Creation

- [ ] `./scripts/create-bottle.sh` creates "Arknights Endfield" bottle
- [ ] Bottle config: Windows 11 64-bit, D3DMetal, DLSS, MSync
- [ ] `cxbottle.conf` contains correct keys:
  ```ini
  "CX_GRAPHICS_BACKEND" = "d3dmetal"
  "D3DM_ENABLE_METALFX" = "1"
  "WINEMSYNC" = "1"
```text

#### 4. Game Launch Testing

- [ ] Gryphline launcher installs

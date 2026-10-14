# Endfield_FineWine Development Documentation

## Table of Contents

- [Project Overview](#project-overview)
- [Development Environment Setup](#development-environment-setup)
- [Project Structure & Architecture](#project-structure--architecture)
- [Coding Standards & Guidelines](#coding-standards--guidelines)
- [CI/CD Pipeline](#cicd-pipeline)
- [Build & Release Processes](#build--release-processes)
- [Contribution Guidelines](#contribution-guidelines)
- [Code Review Procedures](#code-review-procedures)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
- [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** provides patches and tooling to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. The project implements compatibility fixes for:

- **VMProtect/TenProtect** anti-tamper protection
- **ACE (Anti-Cheat Expert)** kernel-level anti-cheat
- **Graphics translation** via D3DMetal/DXMT to Apple's Metal API

### Key Technical Achievements

- Two novel Rosetta 2 CPU bug fixes in `signal_x86_64.c`
- Port of 17 `ntoskrnl.exe` kernel backports from dw-proton
- Surgical module swap architecture (only 3 Wine modules replaced)
- Dynamic linker `LC_RPATH` corrections for D3DMetal integration

### License

- **Scripts & Documentation**: MIT License
- **Wine Patches**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **RAM** | 16 GB minimum; 24 GB+ recommended |
| **Storage** | ~5 GB for build tree |

### Software Dependencies

```bash

# Required tools

xcode-select --install                    # Xcode Command Line Tools
/bin/bash -c "$(curl -fsSL https://brew.sh/install.sh)"  # Homebrew

# Build dependencies (via Homebrew)

brew install bison mingw-w64 meson pkg-config git make flex

# Verify bison version (must be ≥3.0, not system 2.3)

which bison  # Should be /opt/homebrew/bin/bison
bison --version
```bash

### CrossOver Requirements

- **CrossOver 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover)
- Must match the Wine source version exactly for ABI compatibility

### Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify structure

ls -la

# Should show: patches/, scripts/, patcher-app/, docs/, .github/

```text

---

## Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine build CI
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki updates
├── docs/                             # User & technical documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/          # Engineering write-ups
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Rosetta 2 fixes (novel)
│   │   └── 0001-rosetta-nop-skip-and-priv-instr-fix.patch
│   └── stage2-dwproton/              # Ported from dw-proton
│       ├── 0001-ntoskrnl-em-backports.patch
│       ├── 0002-kernel32-int3-spoof.patch
│       └── 0003-ntdll-qpc-timing.patch
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ContentView.swift         # SwiftUI interface
│   │   ├── ModChain.swift            # EFMI mod chain support
│   │   └── Models.swift
│   ├── Tests/
│   └── README.md
├── scripts/                          # Build & deployment automation
│   ├── README.md
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Deploy to CrossOver
│   ├── create-bottle.sh              # Create game bottle
│   ├── launch-endfield.sh            # Launch with debug options
│   ├── 01-capture-failure.sh         # Failure log capture
│   ├── build-moltenvk.sh             # Patched MoltenVK build
│   ├── package.sh
│   └── apply-modules.sh
└── LICENSE
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield.exe (Unity IL2CPP)                  │
├─────────────────────────────────────────────────────────────────┤
│  Protector Armor (VMProtect/TenProtect) → Rosetta Fix 1        │
│  ACE Anti-Cheat (ACE-BASE.sys)       → Rosetta Fix 2 + dw-proton│
│  Unity Renderer                        → DXMT + D3DMetal       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              Patched CrossOver Wine (3 modules swapped)         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  ntdll.so   │  │ kernel32.dll│  │     ntoskrnl.exe        │  │
│  │  (Rosetta   │  │ (KiUser*    │  │  (17 kernel backports,  │  │
│  │   fixes)    │  │  Dispatcher)│  │   QPC timing)           │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Apple Silicon GPU (Metal)                    │
└─────────────────────────────────────────────────────────────────┘
```javascript

### Patched Modules

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# Strict mode

set -euo pipefail
IFS=$'\n\t'

# Use descriptive variable names

CROSSOVER_APP="/Applications/CrossOver.app"
PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"
WINE_BUILD_DIR="$PWD/build/wine-build64"

# Functions for reusable logic

log_info() { echo "[INFO] $*"; }
log_error() { echo "[ERROR] $*" >&2; }
die() { log_error "$*"; exit 1; }

# Always verify critical operations

verify_codesign() {
    codesign --verify --deep --strict "$1" || die "Code signature verification failed"
}
```bash

### Swift Code (`patcher-app/`)

```swift
// Follow Swift API Design Guidelines
// Use structured concurrency (async/await)
// Prefer value types (struct) over reference types (class)

// Error handling with typed throws
enum PatchError: LocalizedError {
    case missingSource(String)
    case codesignFailed(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .missingSource(let path): return "Missing source: \(path)"
        case .codesignFailed(let msg): return "Code signing failed: \(msg)"
        case .verificationFailed(let msg): return "Verification failed: \(msg)"
        }
    }
}

// Use CryptoKit for hashing
import CryptoKit
func sha256(of url: URL) throws -> String {
    let data = try Data(contentsOf: url)
    return SHA256.hash(data: data).compactMap { String(format: "%02x", $0) }.joined()
}
```python

### Patch Files (`patches/`)

- Follow Wine's patch submission guidelines
- Include `Signed-off-by` trailer
- One logical change per patch
- Update `patches/README.md` when adding/modifying patches

### Documentation

- Use proper heading hierarchy (`#`, `##`, `###`)
- Include confidence tags: `[confidence: high/medium/low]`
- Mark verifier corrections: `⚠️ VERIFIER CAUTION`
- Cross-reference related documents

---

## CI/CD Pipeline

### Workflow Overview

```mermaid
graph LR
    A[Push to main] --> B[build.yml]
    A --> C[nightly.yml]
    A --> D[update-wiki.yml]
    
    B --> B1[Build Wine 64-bit]
    B --> B2[Run basic tests]
    B --> B3[Create artifacts]
    
    C --> C1[Nightly build]
    C --> C2[Deploy to releases]
    
    D --> D1[Generate wiki from docs/]
    D --> D2[Push to wiki repo]
```yaml

### `.github/workflows/build.yml`

```yaml
name: Build Patched Wine
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  build-wine:
    runs-on: macos-latest  # GitHub-hosted M1 runners
    timeout-minutes: 180
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 meson pkg-config
          echo "/opt/homebrew/opt/bison/bin" >> $GITHUB_PATH
      
      - name: Build patched Wine
        run: ./scripts/build-wine.sh all
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: wine-build
          path: build/wine-build64/
          retention-days: 7
```yaml

### `.github/workflows/nightly.yml`

```yaml
name: Nightly Build
on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build and package
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
          ./scripts/package.sh
      - name: Create release
        uses: softprops/action-gh-release@v1
        with:
          tag_name: nightly-${{ github.run_number }}
          name: "Nightly Build ${{ github.run_number }}"
          draft: false
          prerelease: true
          files: |
            FineWine-Patcher-*.dmg
            CrossOver_Endfield_Patch-*.tar.zst
```yaml

### `.github/workflows/update-wiki.yml`

```yaml
name: Generate Wiki Documentation
on:
  push:
    paths:
      - 'docs/**'
      - 'README.md'
  workflow_dispatch:

jobs:
  update-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
      - name: Push to wiki
        uses: github-actions-x/commit@v2
        with:
          repository: stoicswe/Endfield_FineWine.wiki
          branch: master
```bash

---

## Build & Release Processes

### Building Patched Wine

#### One-Command Build

```bash
./scripts/build-wine.sh all
```bash

#### Step-by-Step Build

```bash

# 1. Install build dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified clean apply)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only build under Rosetta

./scripts/build-wine.sh configure

# 5. Build with parallel jobs

./scripts/build-wine.sh build
```bash

#### Build Configuration Details

```bash

# The build runs under Rosetta 2 (x86_64)

arch -x86_64 ./configure \
  --enable-win64 \
  --disable-tests \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x \
  --with-vulkan

# No win32on64 needed - Endfield is 64-bit only

# Standard toolchain (no cx-llvm required)

```bash

### Deploying to CrossOver

#### Scripted Deployment (Recommended)

```bash

# With optional GPTK4/D3DMetal upgrade

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or without GPTK4

./scripts/swap-into-crossover.sh
```bash

#### Manual Deployment

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Copy CrossOver 26.3

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Backup and swap 3 modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix ntdll.so rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal bundle (CRITICAL - see troubleshooting)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify

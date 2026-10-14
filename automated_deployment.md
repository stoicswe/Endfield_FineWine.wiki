# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging & Troubleshooting](#debugging--troubleshooting)
10. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for anti-cheat compatibility
- **Scripts** to build, deploy, and manage the patched environment
- **Documentation** covering the full engineering write-up

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Rosetta 2 NOP fault fix (`0F 1F` multi-byte NOP skip) |
| **ACE Anti-Cheat** | dw-proton kernel backports + `KiUser*Dispatcher` int3 spoof + QPC timing |
| **Graphics** | DXMT (`-force-d3d11`) for D3D11→Metal translation |
| **Deployment** | Surgical 3-module swap into CrossOver.app |

### License Summary

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Docs (`docs/`, `README.md`) | MIT |
| Wine Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| dw-proton patches (`patches/stage2-dwproton/`) | Upstream authors' rights retained |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later (Wine modules) + Apache-2.0 (MoltenVK) |

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Mac Hardware** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For build tree |
| **Build Time** | ~20–60 min | On M4 Pro; 1.5–2.5h on 3-vCPU CI |

### Homebrew Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but these help)

brew install freetype gnutls molten-vk sdl2

# Optional: for Vulkan/MoltenVK development

brew install glslang vulkan-headers vulkan-loader
```bash

### Verify Environment

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Wine architecture (must be x86_64 for int3 hack)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Check macOS + hardware

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string

# Verify Rosetta 2

sysctl sysctl.proc_translated
```bash

### Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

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
│       ├── build.yml                 # Wine CI build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki updates
├── docs/                             # User & engineering documentation
│   ├── installation.md               # Complete setup guide
│   ├── graphics-performance.md       # Backend selection & GPTK4
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── performance.md                # Hardware specs & FPS targets
│   ├── technical.md                  # Deep architectural dive
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/          # Research phase archive (00-14)
├── mod-injection/                    # XXMI/EFMI mod research (docs only)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Rosetta 2 signal fixes
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   └── stage2-dwproton/              # Ported from dw-proton
│       ├── 0001-ntoskrnl-Add-em-backports-for-ACE.patch
│       ├── 0002-kernel32-Add-int3-stub-for-KiUser-Dispatchers.patch
│       ├── 0003-ntdll-NtDelayExecution-QPC-timing.patch
│       └── ... (17 ntoskrnl backports)
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── README.md
│   ├── Package.swift
│   └── Sources/FineWinePatcher/
│       ├── PatcherEngine.swift       # Core patching logic
│       ├── ContentView.swift         # SwiftUI interface
│       ├── ModChain.swift            # EFMI mod chain support
│       └── Models.swift
├── scripts/                          # Build/deploy/launch automation
│   ├── README.md
│   ├── build-wine.sh                 # Build patched Wine (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh        # Deploy into CrossOver copy
│   ├── create-bottle.sh              # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Launch game with debug options
│   ├── 01-capture-failure.sh         # Capture failure logs
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package artifacts
│   └── apply-modules.sh              # Apply modules to CrossOver
├── LICENSE                           # MIT (scripts/docs)
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Quick start & overview
```html

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```javascript

### Patched Modules (Surgical Swap)

Only **3 modules** are swapped into CrossOver — everything else remains stock:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Critical: `LC_RPATH` Fix

The patched `ntdll.so` must load `cxcompatdb.so` (which depends on `libgnutls.30.dylib` in `lib64/`). The fix:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

```bash

# !/usr/bin/env bash

# -*- mode: shell-script; coding: utf-8 -*-

# 1. Strict mode

set -euo pipefail
IFS=$'\n\t'

# 2. Descriptive variable names

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# 3. Functions for reusable logic

log_info() { printf '\033[32m[INFO]\033[0m %s\n' "$*"; }
log_error() { printf '\033[31m[ERROR]\033[0m %s\n' "$*" >&2; }
die() { log_error "$*"; exit 1; }

# 4. Validate prerequisites early

require_command() {
  command -v "$1" >/dev/null 2>&1 || die "Required command '$1' not found"
}

# 5. Use readonly for constants

readonly CROSSOVER_VERSION="26.3"
readonly WINE_ARCH="x86_64"
```text

### Swift Code (`patcher-app/`)

```swift
// 1. Swift 5.9+ / SwiftPM
// 2. Use structured concurrency
// 3. Error handling with typed throws
enum PatcherError: LocalizedError {
    case missingCrossOver(String)
    case codeSignFailure(String)
    case validationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .missingCrossOver(let path): return "CrossOver not found at \(path)"
        case .codeSignFailure(let msg): return "Code signing failed: \(msg)"
        case .validationFailed(let msg): return "Validation failed: \(msg)"
        }
    }
}

// 4. Async/await for I/O
func applyModChain(plan: ChainPlan) async throws {
    try await locateBottle(plan.bottle)
    try await backupIni(plan.d3dxIni)
    try await editIni(plan.d3dxIni, target: plan.targetPathInBottle)
    try await writeStateFile(plan)
    try await verify(plan)
}

// 5. Use CryptoKit for hashes
import CryptoKit
let hash = SHA256.hash(data: data).compactMap { String(format: "%02x", $0) }.joined()
```python

### Patch Files (`patches/`)

- **Format**: Unified diff (`git format-patch` or `diff -u`)
- **Naming**: `NNNN-descriptive-name.patch` (4-digit sequence)
- **Headers**: Include `Subject`, `Author`, `Date`, `Signed-off-by`
- **Scope**: One logical change per patch
- **Testing**: All patches must apply cleanly to target Wine version

```diff

# Example patch header

From: Author Name <author@example.com>
Date: 2026-09-23
Subject: [PATCH 1/3] ntdll: Add 0F 1F NOP skip and privileged instruction fix

Signed-off-by: Author Name <author@example.com>
---
 dlls/ntdll/unix/signal_x86_64.c | 45 ++++++++++++++++++++++++++++++++++++++-
 1 file changed, 44 insertions(+), 1 deletion(-)
```python

---

## Build & Release Processes

### Local Build (Full Pipeline)

```bash

# 1. Build patched Wine (all steps)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh

# 3. Create game bottle

./scripts/create-bottle.sh

# 4. Install Gryphline launcher via CrossOver GUI

# Then launch game via patched app

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Step-by-Step Build

```bash

# Dependencies only

./scripts/build-wine.sh deps

# Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# Apply all 24 patches (verified clean)

./scripts/build-wine.sh apply

# Configure (64-bit only, under Rosetta)

./scripts/build-wine.sh configure

# Build (parallel make)

./scripts/build-wine.sh build
```bash

### Build Configuration Details

```bash

# The build runs under Rosetta 2 (x86_64 target)

arch -x86_64 ./configure \
  --enable-win64 \
  --disable-tests \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x \
  --with-vulkan

# No win32on64 needed — Endfield is 64-bit only

# Standard toolchain (no cx-llvm required)

```text

### Release Process

1. **Version Bump**: Update version in `patcher-app/Package.swift` and `scripts/build-wine.sh`
2. **Tag Release**: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`
3. **CI Build**: GitHub Actions builds Wine + Patcher.app
4. **Artifacts**:
  - `FineWine_Patcher.app.zip` (GUI tool)
  - Patched Wine modules (for manual deploy)
5. **Release Notes**: Auto-generated via `generate-release-notes.py`
6. **Wiki Update**: Auto-generated via `generate-wiki.py`

### Release Artifacts

| Artifact | Contents | License |
|----------|----------|---------|
| `FineWine_Patcher.app` | Patched Wine modules + MoltenVK | LGPL-2.1 / Apache-2.0 |
| `wine-patched-modules.tar.gz` | `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` | LGPL-2.1 |
| Source code | All scripts, patches, docs | MIT / LGPL-2.1 |

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### 1. `build.yml` — Wine CI Build

```yaml

# Triggered on: push to main, PRs, manual dispatch

# Runs on: macos-latest (GitHub-hosted, 3 vCPU)

# Duration: ~1.5–2.5 hours (cold build)

jobs:

# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Build & Release Processes](#build--release-processes)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Coding Standards & Guidelines](#coding-standards--guidelines)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging & Troubleshooting](#debugging--troubleshooting)
10. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) for ACE anti-cheat compatibility
- **Build scripts** to compile the patched Wine from source
- **Deployment scripts** to swap patched modules into CrossOver.app
- **Bottle creation** and game launch automation
- **Engineering documentation** of the compatibility work

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| VMProtect/TenProtect protector | Rosetta 2 NOP-skip (`0F 1F` multi-byte NOPs) + privileged instruction fix (`mov cr3`) |
| ACE anti-cheat (user-mode) | `ntoskrnl.exe` em-backports (17 functions) + `KiUser*Dispatcher` int3 spoof |
| Timing sensitivity | `NtDelayExecution` reimplementation via QPC busy-wait |
| Graphics | DirectX 11 → D3DMetal (Apple's Game Porting Toolkit) |

### License Summary

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, `README.md`) | MIT |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| Stage 2 patches (`patches/stage2-dwproton/`) | Upstream dw-proton authors' rights retained |

---

## Development Environment Setup

### Hardware & OS Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); Intel **not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~20–60 min on M4 (1.5–2.5 h cold on 3-vCPU CI runner) |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but build needs headers)

brew install freetype gnutls molten-vk sdl2

# Optional: for GPTK4 integration

# Download from developer.apple.com/games/game-porting-toolkit/

```bash

### Critical Toolchain Notes

> ⚠️ **bison version**: Homebrew's `bison` (≥3.0) **must be ahead of system bison (2.3) on PATH**, or configure fails with "Your bison version is too old" — often after a multi-hour build.
> ```bash
> export PATH="$(brew --prefix bison)/bin:$PATH"
> which bison  # Must NOT be /usr/bin/bison
> ```

> ⚠️ **No `cx-llvm` needed**: Endfield is 64-bit only. This builds a **64-bit-only Wine** with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the unavailable patched CrossOver clang.

### Environment Variables for Building

```bash
export CC=clang
export CXX=clang++
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

---

## Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   └── generate-wiki.py          # Wiki documentation generator
│   └── workflows/
│       ├── build.yml                 # Wine CI build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki sync
├── docs/                             # User guides & engineering docs
│   ├── installation.md               # Full setup guide
│   ├── graphics-performance.md       # Graphics backends & GPTK4
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── 14-performance-on-16gb-macs.md # Memory-constrained Macs
│   ├── 13-working-solution.md        # ✅ The working solution
│   ├── 10-milestone-1-results.md     # Real failure signature
│   ├── 11-linux-vs-macos-comparison.md # Linux vs macOS log diff
│   ├── 12-stage1-protector-fault.md  # Stage 1 root cause analysis
│   ├── 00-EXECUTIVE-SUMMARY.md       # Pre-work summary (historical)
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md    # Patch-level inventory
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   └── references.md                 # Consolidated sources
├── patches/
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Our Rosetta 2 fixes (NEW)
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   └── stage2-dwproton/              # dw-proton patches (ported)
│       ├── 0001-ntoskrnl-Add-em-backports-for-ACE.patch
│       ├── 0002-kernel32-Add-int3-stub-for-KiUser-Dispatchers.patch
│       ├── 0003-ntdll-NtDelayExecution-QPC-reimplementation.patch
│       └── ... (17 total patches)
├── scripts/
│   ├── README.md                     # Script inventory
│   ├── build-wine.sh                 # Build orchestrator (deps→fetch→apply→configure→build)
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh              # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Launch game with DX11 + debug logging
│   └── 01-capture-failure.sh         # Failure capture for bug reports
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
│   ├── README.md
│   ├── Package.swift
│   └── Sources/
├── LICENSE                           # MIT for scripts/docs
└── CONTRIBUTING.md                   # Contribution guidelines
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                        CrossOver_Endfield_Patch.app             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Contents/SharedSupport/CrossOver/                         │  │
│  │   ├── bin/                                                │  │
│  │   │   ├── wine, wine64, wineserver, wineloader           │  │
│  │   ├── lib/wine/          ← 32-bit PE + .so (win32on64)   │  │
│  │   ├── lib64/wine/        ← 64-bit PE + .so (OUR TARGET)  │  │
│  │   │   ├── x86_64-unix/ntdll.so          ← PATCHED (stage1)│  │
│  │   │   ├── x86_64-windows/kernel32.dll   ← PATCHED (stage2)│  │
│  │   │   └── x86_64-windows/ntoskrnl.exe   ← PATCHED (stage2)│  │
│  │   └── lib64/apple_gpt/   ← D3DMetal (GPTK3/4)             │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Wine Process (x86_64 → Rosetta 2 → arm64)  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │ Endfield.exe    │  │ EndfieldBase.dll│  │ ACE-Service64.exe│  │
│  │ (Unity IL2CPP)  │  │ (VMProtect/tpshell)│  │ (ACE user-mode) │  │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘  │
│           │                    │                    │           │
│           ▼                    ▼                    ▼           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Patched ntdll.so (signal_x86_64.c)         │   │
│  │  • 0F 1F NOP-skip (handle_cet_nop extension)            │   │
│  │  • mov cr3 → EXCEPTION_PRIV_INSTRUCTION (not ILLEGAL)   │   │
│  │  • NtDelayExecution via QPC                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│           │                    │                    │           │
│           ▼                    ▼                    ▼           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Patched kernel32.dll (module.c)            │   │
│  │  • GetProcAddress(KiUserApc/CallbackDispatcher) → int3  │   │
│  └─────────────────────────────────────────────────────────┘   │
│           │                    │                    │           │
│           ▼                    ▼                    ▼           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Patched ntoskrnl.exe (17 em-backports)     │   │
│  │  KeAcquireGuardedMutex, PsGetProcessImageFileName, ...  │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```text

### CrossOver Wine Architecture (macOS)

| Layer | Technology |
|-------|------------|
| **32-on-64** | `win32on64` (custom Clang thunks, i386 LDT) — *not used for Endfield* |
| **Architecture** | x86_64 Wine → **Rosetta 2** → arm64 |
| **GUI Driver** | `winemac.drv` (Cocoa/Quartz/Metal) |
| **Graphics** | D3DMetal (DX→Metal), DXMT, DXVK+MoltenVK |
| **Sync** | MSync (kqueue/Mach semaphores) |
| **Bottles** | `~/Library/Application Support/CrossOver/Bottles/<name>/` |

---

## Build & Release Processes

### Building the Patched Wine

#### One-Command Build (Recommended)

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Full build: deps → fetch source → apply patches → configure → build

./scripts/build-wine.sh all
```bash

#### Step-by-Step Build (For Debugging)

```bash

# 1. Install build dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.2 Wine source (~142 MB), git-init it

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified clean apply)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only under Rosetta host

./scripts/build-wine.sh configure

# 5. Build (parallel make)

./scripts/build-wine.sh build
```javascript

#### Build Configuration Details

```bash

# Configure flags (64-bit only, minimal)

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../wine-src/configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x
```bash

**Output**: `build/wine-build64/dlls/ntdll/ntdll.so`, `dlls/kernel32/x86_64-windows/kernel32.dll`, `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe`

### Deploying into CrossOver

#### Scripted Deployment (Recommended)

```bash

# Optional: point to GPTK4 for D3DMetal 4

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or use default (bundled D3DMetal 3.0)

./scripts/swap-into-crossover.sh
```text

**What it does**:
1. Copies `/Applications/CrossOver.app` → staging area
2. Swaps 3 patched modules into `lib/wine/`
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (critical for `cxcompatdb.so`)
4. Ad-hoc re-signs swapped files + outer bundle
5. Verifies signature, moves to `/Applications/CrossOver_Endfield_Patch.app`

#### Manual Deployment (For Auditing)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86

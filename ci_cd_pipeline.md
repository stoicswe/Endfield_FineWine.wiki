# Endfield_FineWine Development Documentation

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

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables **Arknights: Endfield** to run on Apple Silicon macOS. The project achieves this through:

- **Two novel Rosetta 2 bug fixes** in Wine's signal handler (`signal_x86_64.c`)
- **Port of dw-proton anti-cheat patches** (17 `ntoskrnl.exe` backports, int3 dispatcher spoof, QPC timing)
- **Surgical module swap** — only 3 Wine modules replaced in CrossOver
- **Graphics translation** via Apple's D3DMetal (DirectX 11 → Metal)

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| VMProtect/TenProtect armor | Rosetta 2 NOP fault fix (`0F 1F` multi-byte NOPs) |
| ACE anti-cheat kernel probes | `mov cr3` privileged instruction classification fix |
| ACE dispatcher hooks | `KiUser*Dispatcher` int3 stub spoof in `kernel32.dll` |
| ACE kernel API calls | 17 `ntoskrnl.exe` function backports from dw-proton |
| Timing sensitivity | `NtDelayExecution` QPC busy-wait implementation |
| Graphics pipeline | DirectX 11 → D3DMetal → Metal (bypassing broken DX12/Vulkan paths) |

### License Structure

- **Scripts & Documentation**: MIT License
- **Wine Patches**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights
- **Built artifacts**: Bundle LGPL-2.1-or-later Wine modules + Apache-2.0 MoltenVK

---

## Development Environment Setup

### Hardware Requirements

- **Apple Silicon Mac** (M-series) — Intel Macs not supported
- **Active cooling required** — MacBook Air is OFF-LIMITS (thermal throttling)
- Minimum 16 GB RAM (24 GB+ recommended for development)

### Software Prerequisites

```bash

# macOS 15 (Sequoia) or newer

# Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Verify bison version (must be ≥3.0, not system 2.3)

which bison  # Must show /opt/homebrew/bin/bison
bison --version
```text

### CrossOver Requirements

- **CrossOver 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover)
- Must match the Wine source version exactly for module ABI compatibility

### Optional: Game Porting Toolkit 4 (GPTK4)

For enhanced graphics performance on macOS 27+:
1. Download "Evaluation environment for Windows games 4.x" DMG from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
2. Mount DMG — the patcher can install D3DMetal 4 from it

### Repository Setup

```bash

# Clone your fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify structure

ls -la

# Should show: patches/, scripts/, patcher-app/, docs/, .github/, LICENSE, README.md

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
│       ├── build.yml                 # Wine CI build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki updates
├── docs/                             # User & engineering documentation
│   ├── installation.md               # Complete setup guide
│   ├── graphics-performance.md       # Graphics backends & GPTK4
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── performance.md                # Hardware specs & benchmarks
│   ├── technical.md                  # Deep architectural dive
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/          # Research phase archive (00-14)
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                     # Patch inventory & licensing
│   ├── stage1-macos/                 # Rosetta 2 signal handler fixes
│   │   └── 0001-rosetta-nop-and-priv-instr-fix.patch
│   ├── stage2-dwproton/              # Ported dw-proton ACE patches
│   │   ├── 0001-ntoskrnl-em-backports.patch
│   │   ├── 0002-int3-dispatcher-spoof.patch
│   │   └── 0003-ntdelayexecution-qpc.patch
│   └── moltenvk/                     # Patched MoltenVK for Vulkan
├── scripts/                          # Build & deployment automation
│   ├── README.md                     # Script documentation
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Module swap into CrossOver
│   ├── create-bottle.sh              # Bottle creation & config
│   ├── launch-endfield.sh            # Game launcher with debug
│   ├── build-moltenvk.sh             # MoltenVK build
│   ├── package.sh                    # Artifact packaging
│   ├── apply-modules.sh              # Module application
│   └── 01-capture-failure.sh         # Debug log capture
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── README.md                     # App documentation & licensing
│   ├── Package.swift
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ContentView.swift         # SwiftUI interface
│   │   ├── ModChain.swift            # EFMI mod chain support
│   │   └── Models.swift
│   ├── Resources/
│   │   └── payload/                  # Patched Wine modules (LGPL)
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── build/                            # Build artifacts (gitignored)
│   ├── wine-src/                     # CrossOver Wine source
│   └── wine-build64/                 # 64-bit build output
├── LICENSE                           # MIT for scripts/docs
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Project overview & quick start
```bash

### Architecture Overview

```bash
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield.exe (Unity IL2CPP)                  │
├─────────────────────────────────────────────────────────────────┤
│  Protector Layer (VMProtect/TenProtect "tpshell")               │
│  ├── 0F 1F NOP fault → Rosetta Fix 1 (signal_x86_64.c)         │
│  └── KiUser*Dispatcher hooks → int3 spoof (kernel32.dll)       │
├─────────────────────────────────────────────────────────────────┤
│  ACE Anti-Cheat (ACE-BASE.sys kernel driver)                    │
│  ├── mov cr3 probe → Rosetta Fix 2 (signal_x86_64.c)           │
│  ├── ntoskrnl.exe calls → 17 backports (ntoskrnl.exe)          │
│  └── Timing checks → QPC NtDelayExecution (ntdll.so)           │
├─────────────────────────────────────────────────────────────────┤
│  Unity Engine Renderer                                          │
│  └── DirectX 11 → D3DMetal (GPTK) → Metal → Apple GPU          │
└─────────────────────────────────────────────────────────────────┘
```text

### Module Swap Architecture

Only **3 modules** are swapped into CrossOver (minimal, surgical approach):

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Patch Development (Wine/C Code)

#### Style Requirements

- Follow **Wine project coding style** (Linux kernel style with Wine adaptations)
- Use `git diff` format for all patches
- Each patch must be **atomic** — one logical change per patch
- Include **detailed commit messages** explaining the problem and solution

#### Patch Header Format

```c
/*
- Patch description: What problem this solves
-
- Problem: Detailed explanation of the issue
- Solution: How this patch addresses it
- Testing: How it was verified
-
- Signed-off-by: Your Name <email@example.com>
 */
```javascript

#### Rosetta 2 Signal Handler Guidelines

```c
// In dlls/ntdll/unix/signal_x86_64.c

// DO: Decode instruction length properly for multi-byte NOPs
static int decode_nop_length(const unsigned char *ip) {
    // ModR/M byte analysis for 0F 1F /0
    // Handle SIB and displacement bytes
    return instruction_length;
}

// DO: Use Wine's existing is_privileged_instr() for CR3 detection
if (is_privileged_instr(faulting_ip)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
}

// DON'T: Hardcode instruction patterns without decoding
// DON'T: Modify exception handling for non-Rosetta paths
```python

#### dw-proton Port Guidelines

- Preserve original authorship in patch headers
- Maintain `#ifdef __x86_64__` guards for int3 hack
- Keep process-name gating (`Endfield.exe`, `EM-Win64-Shipping.exe`)
- Support `PROTON_ENABLE_INT3_HACK=1` environment override

### Shell Scripts (Bash)

```bash

# !/usr/bin/env bash

# Script description

# Usage: ./script-name.sh [options]

set -euo pipefail  # Strict mode

# Constants at top

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Functions before main logic

log_info() { echo "[INFO] $*" >&2; }
log_error() { echo "[ERROR] $*" >&2; }
die() { log_error "$*"; exit 1; }

# Main function

main() {

# Implementation

}

main "$@"
```python

**Requirements**:
- `set -euo pipefail` at top
- Functions for reusable logic
- Descriptive variable names
- Error handling with meaningful messages
- `--help` support for user-facing scripts

### Swift (patcher-app)

```swift
// Follow Swift API Design Guidelines
// Use Swift Concurrency (async/await) over callbacks
// Prefer value types (struct) over classes
// Document public APIs with /// comments

public struct ChainPlan: Sendable {
    public let bottle: URL
    public let backend: ChainBackend
    public let importerDir: URL
    public let d3dxIni: URL
    public let mode: Mode
    public let targetPathInBottle: String
    public let sourceFile: URL
}

public enum ChainBackend: String, CaseIterable, Sendable {
    case d3dmetal, dxmt, dxvk, none
}
```text

**Requirements**:
- Swift 5.9+ / SwiftPM
- Minimum macOS 14.0 deployment target
- Unit tests for core logic (`ModChainTests.swift`)
- No force-unwrapping in production paths
- Proper error types conforming to `LocalizedError`

### Documentation Standards

- **Heading hierarchy**: `#` → `##` → `###` (no skipping levels)
- **Code blocks**: Always specify language (`bash`, `c`, `swift`, `ini`)
- **Confidence tags**: `[confidence: high/medium/low]` for technical claims
- **Verifier cautions**: `⚠️ VERIFIER CAUTION` for corrected findings
- **Cross-references**: Relative links to other docs (`[text](file.md#section)`)

---

## Build & Release Processes

### Building the Patched Wine

#### One-Command Build (Recommended)

```bash
./scripts/build-wine.sh all

# Steps: deps → fetch → apply → configure → build (~20-60 min on M4)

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

# 5. Build with all cores

./scripts/build-wine.sh build
```bash

#### Build Configuration Details

```bash

# The configure step runs under arch -x86_64 (Rosetta host)

# Key flags (from build-wine.sh):

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../wine-src/configure \
  --enable-win64 \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x \
  --with-vulkan
```python

**Important**: 64-bit-only build — no `win32on64` / `cx-llvm` needed (Endfield is 64-bit only).

### Deploying into CrossOver

#### Scripted Deployment (Recommended)

```bash

# Basic swap

./scripts/swap-into-crossover.sh

# With GPTK4 D3DMetal (mount GPTK DMG first)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Mod chain support (optional)

MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" ./scripts/swap-into-crossover.sh
```bash

#### Manual Deployment (Auditable)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Copy CrossOver 26.3

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Backup & swap 3 modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls

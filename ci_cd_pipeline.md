# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** (a Unity IL2CPP game protected by VMProtect/TenProtect and ACE Anti-Cheat Expert) to run on **Apple Silicon macOS** through a custom-patched CrossOver Wine build.

### Key Technical Achievements

| Component | Solution |
|-----------|----------|
| **VMProtect/TenProtect** | Two novel Rosetta 2 signal-handling fixes in `signal_x86_64.c` |
| **ACE Anti-Cheat** | Port of 17 `ntoskrnl.exe` kernel backports + `KiUser*Dispatcher` int3 spoof from dw-proton |
| **Graphics** | DXMT (DirectX 11 → Metal) with `-force-d3d11`; GPTK4 optional for D3DMetal backend |
| **Deployment** | Surgical 3-module swap (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into CrossOver 26.3 |

### Scope & Ethics

- **No anti-cheat bypass** — patches adjust the Wine environment so ACE runs uninterrupted
- **No game logic modification** — pure compatibility work (same category as Valve's Proton)
- **User assumes ToS risk** — running in unsupported configuration may violate game Terms of Service
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

---

## Development Environment Setup

### Hardware Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); Intel **not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **RAM** | 16 GB minimum; 24 GB+ recommended |
| **Cooling** | Active cooling required (MacBook Pro, Mac Studio, Mac mini) — **MacBook Air OFF-LIMITS** |

### Software Dependencies

```bash

# Required tools

xcode-select --install                    # Xcode Command Line Tools
/bin/bash -c "$(curl -fsSL https://brew.sh)"  # Homebrew (Apple Silicon: /opt/homebrew)

# Build dependencies (installed by scripts/build-wine.sh deps)

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime requirements

softwareupdate --install-rosetta --agree-to-license  # Rosetta 2 (mandatory)

# CrossOver 26.3 (licensed, from codeweavers.com)

# - Must be exactly version 26.3 for ABI compatibility

# - Installed at /Applications/CrossOver.app

```bash

### Repository Setup

```bash

# Clone your fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify structure

ls -la

# Should show: patches/, scripts/, patcher-app/, docs/, .github/, tests/

```bash

### Environment Variables

```bash

# Optional: pin MoltenVK version for swap script

export MVK_VER="1.4.2"

# Optional: GPTK4 D3DMetal source (mount DMG first)

export GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external"

# Optional: skip GPTK installation during swap

export SKIP_GPTK=1

# Optional: mod chain configuration

export MOD_CHAIN=1
export MOD_BOTTLE="Arknights Endfield"
export MOD_CHAIN_MODE="path"  # or "copy"
```yaml

---

## Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/                 # Rosetta 2 signal-handling fixes
│   │   └── 0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip-and-privileged-instruction-fix.patch
│   ├── stage2-dwproton/              # dw-proton ACE patches (ported)
│   │   ├── em-backports/             # 17 ntoskrnl.exe implementations
│   │   ├── misc/                     # int3 spoof, NtDelayExecution QPC, etc.
│   │   └── ace-core/                 # ACE-CORE regression fixes (7 new imports + DriverInit + lsass)
│   └── moltenvk/                     # MoltenVK patches for Vulkan stability
├── scripts/                          # Build, deploy, and utility scripts
│   ├── build-wine.sh                 # Main build orchestrator
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh              # Create/configure the game bottle
│   ├── launch-endfield.sh            # Launch game with correct flags
│   ├── build-moltenvk.sh             # Build patched MoltenVK (needs full Xcode)
│   ├── package.sh                    # Package built modules
│   ├── apply-modules.sh              # Apply modules to CrossOver copy
│   ├── 01-capture-failure.sh         # Debug log capture helper
│   └── diagnose-vulkan.sh            # Vulkan diagnostics
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Core patching logic
│   │   ├── ModChain.swift            # EFMI mod chain integration
│   │   └── ContentView.swift         # SwiftUI interface
│   ├── Tests/                        # Unit tests (swift test)
│   └── build-app.sh                  # App build script
├── docs/                             # Comprehensive documentation
│   ├── installation.md               # User-facing install guide
│   ├── graphics-performance.md       # Backend selection & performance
│   ├── troubleshooting.md            # Common issues & fixes
│   ├── technical.md                  # Deep technical architecture
│   ├── performance.md                # Hardware specs & benchmarks
│   └── project-information/          # Engineering write-ups (00-15)
├── tests/                            # Test scripts
│   └── test-msync-waitall.py         # MSync waitall test
├── .github/
│   ├── workflows/                    # CI/CD pipelines
│   │   ├── build.yml                 # Wine build & test
│   │   ├── nightly.yml               # Nightly builds
│   │   └── update-wiki.yml           # Wiki generation
│   └── scripts/                      # Automation scripts
│       ├── generate-wiki.py
│       ├── generate-release-notes.py
│       ├── validate-issue-version.py
│       ├── update-issue-version-dropdowns.py
│       ├── announce-discord-release.py
│       ├── post-bluesky-thread.py
│       └── check-telemetry-privacy.py
├── LICENSE                           # MIT (scripts/docs) + LGPL-2.1 (patches)
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Quick start & overview
```html

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```javascript

### Module Swap Architecture

Only **3 core Wine modules** are swapped into CrossOver; everything else remains stock:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**Critical**: `ntdll.so` requires `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → D3DMetal loading.

---

## Coding Standards & Guidelines

### Patch Development (LGPL-2.1-or-later)

All patches in `patches/` modify Wine and **must remain LGPL-2.1-or-later** — MIT cannot relicense them.

```c
// Patch header template
/*
- Patch: <description>
- Origin: <upstream commit or "novel fix">
- Author: <name> <email>
- License: LGPL-2.1-or-later
-
- <Technical rationale>
 */

// Example: signal_x86_64.c fix
static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context, EXCEPTION_RECORD *record)
{
    // Existing 0F 1E (CET) handling...
    
    // NEW: 0F 1F multi-byte NOP handling
    if (opcode[0] == 0x0F && opcode[1] == 0x1F) {
        // Decode modrm, SIB, displacement
        // Advance RIP past instruction
        return TRUE;
    }
    return FALSE;
}
```bash

### Shell Scripts (MIT)

```bash

# !/usr/bin/env bash

# Script: <name>

# Purpose: <one-line description>

# License: MIT

set -euo pipefail  # Strict mode

# Use descriptive variable names

CROSSOVER_APP="/Applications/CrossOver.app"
PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"
BUILD_DIR="${PWD}/build/wine-build64"

# Functions for reusable logic

log_info() { echo "[INFO] $*"; }
log_error() { echo "[ERROR] $*" >&2; }
die() { log_error "$*"; exit 1; }

# Validate preconditions

[[ -d "$CROSSOVER_APP" ]] || die "CrossOver not found at $CROSSOVER_APP"
```python

### Swift Code (Patcher App)

```swift
// FineWine Patcher - MIT License
// File: <name>.swift

import Foundation
import CryptoKit

// Use structured error types
enum PatchError: LocalizedError {
    case missingCrossOver(String)
    case codesignFailed(String)
    case verificationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .missingCrossOver(let path): return "CrossOver not found at \(path)"
        case .codesignFailed(let msg): return "Code signing failed: \(msg)"
        case .verificationFailed(let msg): return "Bundle verification failed: \(msg)"
        }
    }
}

// Async/await for long-running operations
func applyModChain(plan: ChainPlan) async throws {
    // Implementation with proper error handling
}
```bash

### Documentation Standards

- **Heading hierarchy**: `#` → `##` → `###` → `####`
- **Confidence tags**: `[confidence: high/medium/low]` on technical claims
- **Verifier cautions**: `⚠️ VERIFIER CAUTION:` for corrected/refuted findings
- **macOS unknowns**: `⚠️ macOS unknown` for Linux-only evidence
- **Code blocks**: Language-tagged (`bash`, `c`, `swift`, `ini`)

---

## Build & Release Processes

### Building the Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (for debugging)

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

**Build Output**: `build/wine-build64/` containing patched modules.

### Deploying into CrossOver

#### Scripted (Recommended)

```bash

# Basic deployment

./scripts/swap-into-crossover.sh

# With GPTK4 (mount GPTK DMG first)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# With mod chain support

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

#### Manual Deployment (Auditable)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Copy CrossOver 26.3 (preserve original)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Backup & swap 3 modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix ntdll.so rpath (critical for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal bundle (ad-hoc, preserve entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

### Creating the Game Bottle

```bash

# Creates "Arknights Endfield" bottle: Win11 64-bit, D3DMetal + DLSS + MSync

./scripts/create-bottle.sh

# Re-apply settings to existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync if launcher crashes

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```yaml

### Release Process

1. **Version bump**: Update version in `patcher-app/Sources/FineWinePatcher/Version.swift` and `scripts/build-wine.sh`
2. **Tag release**: `git tag -a v1.2.3 -m "FineWine 1.2.3"`
3. **CI builds**: GitHub Actions `build.yml` produces:
  - `FineWine-Patcher-v1.2.

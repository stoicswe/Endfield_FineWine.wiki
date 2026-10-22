# Endfield_FineWine — Development Documentation

> **Project:** Arknights: Endfield on Apple Silicon via custom-patched CrossOver Wine
> **Repository:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
> **Status:** ✅ Working (verified M4 Pro / macOS 27.0, CrossOver 26.3)

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards & Guidelines](#2-coding-standards--guidelines)
3. [Project Structure & Architecture](#3-project-structure--architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging & Trouaging Tips](#7-debugging--troubleshooting-tips)
8. [Build & Release Processes](#8-build--release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools & Links](#10-development-tools--links)

---

## 1. Development Environment Setup

### Hardware Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series only; Intel unsupported) |
| **CPU** | Minimum M3 / base M4; recommended M4 Pro or higher |
| **RAM** | 16 GB minimum (24 GB+ recommended); memory is the primary bottleneck |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically (must match Wine ABI) |
| **Disk** | ~5 GB for the build tree; ~10 min build time on a 10-core M4 |

### Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Homebrew packages

brew install bison mingw-w64 meson pkgconfig flex
brew install freetype gnutls molten-vk sdl2
```bash

### Environment Variables

Set these before building:

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr.bin"
export CC="$(brew --prefix bison)/bin/bison"   # MUST be >= 3.0
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14        # Avoids "segment DLL" linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Quick Start (Using Patcher.app)

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run **Create Patched Copy…** to produce `CrossOver_Endfield_Patch.app`
3. Run **Automated Setup…** for the full fresh install flow

### Manual Build Sequence

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Step 1: Build the patched Wine

./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# Step 2: Deploy into CrossOver

./scripts/swap-into-crossover.sh      # Creates CrossOver_Endfield_Patch.app

# Step 3: Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# Step 4: Run the game

open /Applications/CrossOver_Endfield_Patch.app   # NOT the stock CrossOver app
./scripts/launch-endfield.sh         # DXMT + -force-d3d11
```python

### Important: Fresh Install Order Matters

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the stock CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## 2. Coding Standards & Guidelines

### Patch Formatting

All patches in `patches/` are **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights.

```bash

# Verify patches apply cleanly

git apply --check patches/*.patch

# Apply all patches

git apply patches/*.patch
```bash

### Shell Script Conventions (`scripts/`)

Scripts follow POSIX sh conventions with bash extensions where needed:

```bash

# !/usr/bin/env bash

set -euo pipefail   # Exit on error, undefined vars, pipe failures

# Always use absolute paths where possible

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Quote all variables

cp "$SRC" "$DST"

# Use functions for reusable logic

do_swap() { ... }
do_swap
```javascript

### Swift Conventions (`patcher-app/`)

The SwiftPM app follows standard Swift conventions:

```swift
// Use type aliases for complex types
typealias ChainBackend = String

// Structs for data models
struct ChainTarget {
    let backend: ChainBackend
    let crossoverSubpath: String
}

// Error handling via custom errors
enum PatchError: Error {
    case notFound(String)
    case verificationFailed(String)
}

// Protocol-oriented design
protocol PayloadModule {
    func patch(source: URL, destination: URL) throws
}
```text

### Documentation Conventions

All documentation uses inline confidence tags:

```markdown
[confidence: high]
[confidence: medium]
[confidence: low]
[⚠️ VERIFIER CAUTION]
[⚠️ macOS unknown]
```bash

Documentation numbered `00`–`09` were written during the research phase; `10`–`14` track implementation results.

### Code Style Rules

1. **No comments referencing removed code** — e.g., don't grep current sources for `/* workaround for tpshell */` (removed in current dw-proton)
2. **Preserve byte-for-byte** when editing `d3dx.ini` — only modify the `proxy_d3d11` line inside `[System]`
3. **Never bundle CrossOver DLLs** — licensing guardrail; copy from user's own install at patch time
4. **Never overwrite graphics DLLs** with `apple_gptk` copies — breaks `unityplayer.dll` init (error 1114)
5. **Always backup before modifying** — `d3dx.ini.cxorig`, module files, etc.
6. **Use `--preserve-metadata=entitlements`** when re-signing bundles

---

## 3. Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml          # Main CI build
│   │   ├── nightly.yml        # Nightly builds
│   │   └── update-wiki.yml    # Wiki generation
│   ⟨scripts/post-bluesky-thread.py
│   ⟨scripts/update-issue-version-dropdowns.py
│   ⟨scripts/generate-wiki.py
│   ⟨scripts/generate-release-notes.py
│   ⟨scripts/validate-issue-version.py
│   ⟨scripts/announce-discord-release.py
│   ⟨scripts/check-telemetry-privacy.py
│   ⟨scripts/01-capture-failure.sh
│   ⟨scripts/build-wine.sh
│   ⟨scripts/swap-into-crossover.sh
│   ⟨scripts/create-bottle.sh
│   ⟨scripts/launch-endfield.sh
│   ⟨scripts/build-moltenvk.sh
│   ⟨scripts/package.sh
│   ⟨scripts/apply-modules.sh
│   ⟨scripts/README.md
├── docs/                       # Full engineering documentation
│   ├── technical.md            # Architecture deep dive
│   ├── performance.md           # Hardware performance
│   ├── installation.md         # Installation guide
│   ├── troubleshooting.md     # Common failures
│   ├── graphics-performance.md # Graphics backends
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/     # Research-phase archive
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── 03-crossover-wine-architecture.md
│       ├── 04-building-crossover-wine.md
│       ├── 05-swapping-into-crossover.md
│       ├── 06-graphics-and-gptk.md
│       ├── 07-rosetta-and-windows-spoofing.md
│       ├── 08-risks-unknowns-open-questions.md
│       ├── 09-implementation-roadmap.md
│       ├── 10-milestone-1-results.md
│       ├── 11-linux-vs-macos-comparison.md
│       ├── 12-stage1-protector-fault.md
│       ├── 13-working-solution.md
│       ├── 14-ace-core-regression.md
│       ├── 15-launcher-qtwebengine-crash.md
│       └── references.md
├── mod-injection/              # Modding research (documentation only)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                   # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── stage1-macos/          # Rosetta 2 NOP fix + privileged instruction fix
│   └── stage2-dwproton/       # ACE anti-cheat port
│       ├── ace-core/          # ACE-CORE regression fixes
│       ├── misc/              # Int3 dispatcher spoof, QPC timing
│       └── ntoskrnl/          # Kernel function backports
├── patcher-app/               # FineWine Patcher.app (SwiftPM)
│   ├── README.md
│   └── Sources/
│       ├── FineWinePatcher/
│       │   ├── PatcherEngine.swift
│       │   ├── ModChain.swift
│       │   └── ContentView.swift
│       └── Tests/
│           └── FineWinePatcherTests/
│               └── ModChainTests.swift
├── tests/
│   └── test-msync-waitall.py
├── LICENSE                    # MIT (scripts/docs) + LGPL-2.1-or-later (patches)
└── README.md
```html

### Core Architecture

The solution combines four layers:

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
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```javascript

### The Three Swapped Modules

Only three core modules are swapped into CrossOver (minimal Wine build):

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports

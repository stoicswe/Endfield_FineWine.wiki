# Endfield_FineWine — Developer Documentation

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Project Structure and Architecture](#project-structure-and-architecture)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Build and Release Processes](#build-and-release-processes)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools](#development-tools)

---

## Overview

**Endfield_FineWine** is a project that provides custom-patched CrossOver Wine to run **Arknights: Endfield** on Apple Silicon Macs. The patches allow the game's ACE anti-cheat to operate on macOS while adjusting the crossover environment for compatibility.

| Property | Value |
|---|---|
| Repository | `stoicswe/Endfield_FineWine` |
| License | GPL-3.0-or-later (tooling), LGPL-2.1-or-later (Wine patches) |
| Target Platform | Apple Silicon (M-series), macOS 15+ |
| Base Wine | CrossOver 26.3 (Wine 11.0) |

---

## Development Environment Setup

### Prerequisites

Before setting up the development environment, ensure you have the following:

#### Hardware & OS Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not** supported. |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |

#### Required Tools

```bash

# 1. Xcode Command Line Tools

xcode-select --install

# 2. Homebrew (Apple Silicon, /opt/homebrew)

# Visit https://brew.sh to install

# 3. CrossOver 26.3 (licensed)

# Download from https://www.codeweavers.com/crossover

# 4. Git

git --version  # Should be >= 2.30
```bash

#### Development Dependencies

Install the following Homebrew packages:

```bash

# Build dependencies

brew install bison meson pkg-config mingw-w64

# Additional tools

brew install git make flex
```bash

> **Note:** `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure will fail. Verify with `which bison` — it must NOT return `/usr/bin/bison`.

#### Environment Configuration

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Set up the build environment

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"

# 3. Verify toolchain

which bison    # Must be Homebrew's bison
which meson    # Must be found
which mingw-w64 # Must be found
```bash

### Repository Setup

```bash

# Initialize submodules and fetch dependencies

./scripts/build-wine.sh deps

# Verify repository structure

ls -la

# Expected top-level directories:

# docs/           - Documentation

# patches/        - Wine patches (LGPL)

# scripts/        - Build, swap, bottle, launch scripts

# patcher-app/    - FineWine Patcher.app GUI (Swift)

# tests/          - Test suite

# .github/        - CI/CD workflows and scripts

```text

---

## Coding Standards and Guidelines

### General Principles

1. **Compatibility First**: All changes must maintain compatibility with CrossOver 26.3's Wine 11.0 ABI.
2. **Minimal Surface Area**: Only three core modules are swapped into CrossOver — `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe`. Avoid unnecessary modifications.
3. **Licensing Awareness**: Wine patches remain **LGPL-2.1-or-later**. Original project code is **GPL-3.0-or-later**. Never bundle CrossOver, Wine, GPTK, or the game.

### C Code Standards (Wine Patches)

- Follow the existing Wine coding style (K&R braces, 4-space indentation, `/* */` comments)
- Use `#ifdef __x86_64__` guards for architecture-specific code (the int3 dispatcher spoof is x86_64-only)
- Tag patches with clear commit messages referencing the upstream fix or issue
- All new `ntoskrnl.exe` functions must be added to `dlls/ntoskrnl.exe/ntoskrnl.exe.spec`

```c
// Example: Adding a new ntoskrnl export
// File: dlls/ntoskrnl.exe/ntoskrnl.exe.spec
// Add: @ stdcall DWORD NewFunction(ptr,ulong)

// File: dlls/ntoskrnl.exe/ntoskrnl.c
DWORD NewFunction(void *arg1, ULONG arg2)
{
    // Implementation
    return STATUS_SUCCESS;
}
```python

### Shell Script Standards

- Use `set -euo pipefail` at the top of scripts
- Prefer `$(command)` over backticks for command substitution
- Quote all variable expansions
- Use `readonly` for constants
- Provide `--help` output for scripts with options

```bash

# !/usr/bin/env bash

set -euo pipefail

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

usage() {
    cat <<EOF
Usage: $(basename "$0") [OPTIONS]

Options:
  --help       Show this help message
  --verbose    Enable verbose output

Environment Variables:
  NO_UI=1       Disable terminal UI, output plain logs
EOF
}
```json

### Swift Code Standards (Patcher App)

- Follow Apple's Swift API Design Guidelines
- Use `SwiftUI` for UI components
- Prefer `async/await` over completion handlers
- Use `CryptoKit` for hashing (SHA256)
- Structure code with clear separation of concerns (Engine, Views, Models)

```swift
// Example: ModChain state in PatcherEngine
struct ChainPlan {
    let bottle: URL
    let backend: ChainBackend
    let importerDir: URL
    let d3dxIni: URL
    let mode: Mode
    let targetPathInBottle: String
    let sourceFile: URL
}

enum ChainBackend: String {
    case d3dmetal, dxmt, dxvk, none
}
```text

### Documentation Standards

- Use Markdown with proper heading hierarchy
- Tag confidence levels inline: `[confidence: high/medium/low]`
- Mark macOS-specific unknowns explicitly
- Include code examples with syntax highlighting

---

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── notproton.md
│   └── project-information/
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
├── mod-injection/
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/
│   ├── README.md
│   ├── stage1-macos/           # Rosetta 2 signal fixes
│   └── stage2-dwproton/        # dw-proton ACE patches
│       └── ace-core/           # ACE-CORE driver fixes
├── patcher-app/
│   ├── README.md
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ContentView.swift
│   │       └── ModChain.swift
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── scripts/
│   ├── README.md
│   ├── build-wine.sh           # Build patched Wine
│   ├── swap-into-crossover.sh  # Deploy into CrossOver
│   ├── create-bottle.sh        # Create game bottle
│   ├── launch-endfield.sh      # Launch the game
│   ├── build-moltenvk.sh       # Build MoltenVK
│   ├── package.sh              # Package release artifacts
│   ├── apply-modules.sh        # Apply swapped modules
│   ├── 01-capture-failure.sh   # Capture failure logs
│   └── notproton-register.sh   # Register with NotProton
├── tests/
│   └── test-msync-waitall.py
└── docs/
    └── screenshot_2026.09.28.png
```html

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"] --> Armor["VMProtect/TenProtect (EndfieldBase.dll)"]
    Armor --> RosettaFix1["Rosetta Fix 1: 0F 1F NOP skip"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE --> RosettaFix2["Rosetta Fix 2: mov cr3 → PRIV_INSTRUCTION"]
    Armor --> Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE --> Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE --> QPC["ntdll.so NtDelayExecution QPC timing"]
    Game --> Unity["Unity Renderer"]
    Unity --> DXMT["DXMT (D3D11→Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```javascript

### The Three Swapped Modules

| Module | Path in CrossOver | Purpose |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ntoskrnl em-backports |

### Graphics Backend Selection

| Backend | Flag | Rendering | Performance |
|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best (120 FPS) |
| D3DMetal | `-force-d3d11` | ✅ Full 3D | OK (~60 FPS) |
| DXVK | `-force-d3d11` | ⚠️ Partial | Slow (stutter) |
| DirectX 12 | N/A | ❌ Broken | White screen |

---

## Testing Procedures

### Test Suite

The project includes tests in `tests/`:

```bash

# Run the test suite

python -m pytest tests/ -v

# Specific test file

python -m pytest tests/test-msync-waitall.py -v
```python

### Patcher App Tests

```bash

# Swift Package Manager tests

cd patcher-app
swift test
```bash

### Manual Testing Procedures

#### 1. Build Verification

```bash

# Step 1: Build the patched Wine

./scripts/build-wine.sh all

# Step 2: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 3: Create the bottle

./scripts/create-bottle.sh

# Step 4: Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### 2. Game Launch Test

```bash

# Launch the game directly

./scripts/launch-endfield.sh

# Or with custom graphics arguments

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh
```bash

#### 3. Failure Capture

```bash

# Capture a failure log for bug reports

./scripts/01-capture-failure.sh

# With specific Wine debug channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/01-capture-failure.sh
```bash

#### 4. Mod Injection Testing

```bash

# Test EFMI mod chain

MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" ./scripts/swap-into-crossover.sh

# Verify the chain

cat ~/Library/Application Support/CrossOver/Bottles/Arknights\ Endfield/drive_c/users/crossover/AppData/Roaming/XXMI\ Launcher/EFMI/d3d11_log.txt | grep "Proxy loading active"
```text

### Known Test Scenarios

| Test | Expected Result | Troubleshooting |
|---|---|---|
| Game launches past ACE | Login screen renders | See [troubleshooting.md](docs/troubleshooting.md) |
| DXMT backend renders | 120 FPS on max settings | Use TAAU/FSR3 if DLSS broken |
| D3DMetal backend renders | ~60 FPS | Check GPTK4 installation |
| Mod chain applied | `Proxy loading active` in log | See [mod-injection/](mod-injection/README.md) |

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project uses three GitHub Actions workflows:

#### 1. Build Workflow (`.github/workflows/build.yml`)

```yaml
name: build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Install dependencies
        run: |
          brew install bison meson pkg-config mingw-w64
      
      - name: Build patched Wine
        run: |
          ./scripts/build-wine.sh all
        env:
          NO_UI: 1
      
      - name: Verify build artifacts
        run: |
          test -f build/wine-build64/dlls/ntdll/ntdll.so
          test -f build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
          test -f build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```yaml

#### 2. Nightly Workflow (`.github/workflows/nightly.yml`)

```yaml
name: nightly
on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Nightly build
        run:

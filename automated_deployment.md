# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Project Structure and Architecture](#project-structure-and-architecture)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Build and Release Processes](#build-and-release-processes)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools and Links](#development-tools-and-links)

---

## Project Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a **custom-patched CrossOver Wine**. The project provides the necessary compatibility edits to bring the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands to run properly on macOS.

> **Important:** This project does **NOT** bypass anticheat — it adjusts the CrossOver environment to allow Endfield's anticheat services to run uninterrupted. Users must own a licensed copy of the game, CrossOver, and Apple's Game Porting Toolkit.

### Key Features

| Feature | Status |
|---|---|
| Rosetta 2 CPU bug fixes | ✅ Two novel fixes in `signal_x86_64.c` |
| dw-proton anti-cheat port | ✅ 17 `ntoskrnl.exe` kernel backports |
| Graphics translation | ✅ DXMT (`-force-d3d11`) with D3DMetal |
| Mod support (EFMI/XXMI) | ✅ Via `[System] proxy_d3d11` chain |
| GUI patcher application | ✅ `FineWine Patcher.app` |
| Automated CI/CD builds | ✅ GitHub Actions workflows |

---

## Development Environment Setup

### Prerequisites

| Requirement | Version / Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on CI runner |

### Step-by-Step Setup

#### 1. Install System Dependencies

```bash

# Install Rosetta 2 (required for x86_64 Wine under translation)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config
```bash

> ⚠️ **Critical:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` — it must **NOT** be `/usr/bin/bison`.

#### 2. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### 3. Verify CrossOver Version

```bash

# Confirm you have CrossOver 26.3 installed

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

#### 4. Environment Configuration

```bash

# Set up the build environment (mimics the CI environment)

export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export HOMEBREW_PREFIX="/opt/homebrew"

# Verify toolchain

which bison      # Must be Homebrew's bison, not /usr/bin/bison
which clang      # Xcode CLT clang
which make
which git
```bash

### Development Workflow Overview

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the game bottle

./scripts/create-bottle.sh

# 4. Run tests

swift test          # Patcher app tests
pytest tests/       # Python tests

# 5. Build release artifacts

./scripts/package.sh
```python

---

## Coding Standards and Guidelines

### Patch Development

All Wine patches live under `patches/` and follow strict conventions:

```text
patches/
├── stage1-macos/          # Our Rosetta 2 fixes (signal_x86_64.c)
├── stage2-dwproton/       # dw-proton anti-cheat ports
│   ├── em-backports/      # ntoskrnl.exe kernel backports
│   ├── misc/              # int3 spoof, NtDelayExecution QPC
│   └── ace-core/          # ACE-CORE driver fixes
└── moltenvk/              # Patched MoltenVK
```bash

#### Patch Naming Convention

```bash

# Format: <sequence>-<author>-<short-description>.patch

0001-macos-0F1F-NOP-skip.patch
0002-dwproton-int3-spoof.patch
0003-dwproton-NtDelayExecution-QPC.patch
```javascript

#### Patch Application Order

Patches must be applied in strict dependency order:

1. **`stage2-dwproton/em-backports/`** — ntoskrnl kernel functions first
2. **`stage2-dwproton/misc/`** — int3 spoof, QPC timing
3. **`stage2-dwproton/ace-core/`** — ACE-CORE driver fixes
4. **`stage1-macos/`** — Rosetta 2 signal fixes last

```bash

# Apply patches in order

git apply patches/stage2-dwproton/em-backports/*.patch
git apply patches/stage2-dwproton/misc/*.patch
git apply patches/stage2-dwproton/ace-core/*.patch
git apply patches/stage1-macos/*.patch
```python

### Shell Script Standards

All scripts in `scripts/` must:

- Use `#!/usr/bin/env bash` shebang
- Use `set -euo pipefail` for strict error handling
- Validate inputs with clear error messages
- Support `--help` flag with usage information
- Log progress with timestamped messages
- Clean up temporary files on exit (use `trap`)

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example: Standard script header

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
TMP_DIR="$(mktemp -d)"

cleanup() {
    rm -rf "$TMP_DIR"
}
trap cleanup EXIT

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

die() {
    log "ERROR: $*" >&2
    exit 1
}
```bash

### Swift Standards (Patcher App)

The `patcher-app/` directory uses Swift Package Manager:

- Use `swift-format` for formatting
- Follow Apple's Swift API Design Guidelines
- Prefer `let` over `var` where possible
- Use `Result<T, Error>` for error handling
- Document all public APIs with Swift comments

```swift
/// Applies the mod chain configuration to EFMI's d3dx.ini.
/// - Parameters:
///   - plan: The resolved chain plan containing bottle, backend, and target info.
///   - Throws: `PatchError` if the configuration cannot be applied.
func applyModChain(plan: ChainPlan) throws(PatchError) {
    // Implementation
}
```yaml

### Licensing Awareness

When modifying code, respect the licensing boundaries:

| Component | License |
|---|---|
| `scripts/` and `docs/` | MIT |
| `patches/` (Wine modifications) | LGPL-2.1-or-later |
| `patcher-app/` payload (bundled modules) | LGPL-2.1-or-later + Apache-2.0 (MoltenVK) |
| dw-proton originated patches | Retain upstream authors' rights |

---

## Project Structure and Architecture

### Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/                  # CI helper scripts
│   │   ├── generate-wiki.py      # Wiki documentation generator
│   │   └── generate-release-notes.py  # Release notes automation
│   └── workflows/
│       ├── build.yml             # Main build workflow
│       ├── nightly.yml           # Nightly build workflow
│       ├── update-wiki.yml       # Wiki update workflow
│       └── test.yml              # Test workflow
├── docs/                         # User-facing documentation
│   ├── installation.md           # Setup guide
│   ├── graphics-performance.md   # Graphics backend guide
│   ├── troubleshooting.md        # Common issues
│   ├── performance.md            # Hardware benchmarks
│   ├── technical.md              # Deep architecture dive
│   └── project-information/       # Engineering research notes
├── mod-injection/                # Mod loading research
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                      # Wine patches
│   ├── README.md                 # Patch inventory and licensing
│   ├── stage1-macos/             # Rosetta 2 fixes
│   ├── stage2-dwproton/          # dw-proton anti-cheat ports
│   │   ├── em-backports/
│   │   ├── misc/
│   │   └── ace-core/
│   └── moltenvk/                 # Patched MoltenVK
├── patcher-app/                  # FineWine Patcher.app (Swift)
│   ├── README.md
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── scripts/                      # Build, deploy, and utility scripts
│   ├── README.md
│   ├── build-wine.sh             # Build patched Wine
│   ├── swap-into-crossover.sh    # Deploy into CrossOver
│   ├── create-bottle.sh          # Create game bottle
│   ├── launch-endfield.sh        # Launch the game
│   ├── make-launcher-app.sh      # Create launcher alias
│   ├── package.sh                # Create release artifacts
│   ├── build-moltenvk.sh         # Build patched MoltenVK
│   ├── apply-modules.sh          # Apply swapped modules
│   ├── 01-capture-failure.sh     # Capture failure logs
│   └── ...
├── tests/                        # Test suite
│   └── test-msync-waitall.py
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```html

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"] --> Armor["VMProtect/TenProtect Armor"]
    Armor -->|0F 1F NOPs| RosettaFix1["Rosetta Fix 1: NOP Skip"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3| RosettaFix2["Rosetta Fix 2: PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher| Spoof["int3 Dispatcher Spoof"]
    ACE -->|Kernel APIs| Ntoskrnl["ntoskrnl.exe Backports"]
    ACE -->|Timing| QPC["QPC Timing Loop"]
    Game --> Unity["Unity Renderer"]
    Unity -->|"DX11 (-force-d3d11)"| DXMT["DXMT D3D11→Metal"]
    DXMT --> Metal["Apple Silicon Metal"]
```json

### Module Swap Architecture

The project builds a **minimal 64-bit-only Wine** and swaps only **three core modules** into CrossOver:

| Module | Path | Purpose |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 NT kernel backports |
| `lsass.exe` | `lib/wine/x86_64-windows/lsass.exe` | ACE-CORE requirement |
| `wineserver` | `bin/wineserver` | Kernel object routing |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

---

## Testing Procedures

### Test Inventory

| Test File | Description |
|---|---|
| `tests/test-msync-waitall.py` | Tests MSync wait-all behavior |
| `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` | 9 mod chain tests |

### Running Tests

```bash

# Python tests

pytest tests/ -v

# Swift tests (patcher app)

cd patcher-app
swift test -v
```text

### Test Categories

#### 1. Mod Chain Tests

```swift
// Tests cover:
// - Apply/re-apply idempotence
// - Commented-example preservation
// - User-chain replacement + restoration
// - No-[System] error handling
// - Byte-identical revert (LF and CRLF)
// - Copy mode staging + clean revert
// - Backend parsing
```python

#### 2. MSync Tests

```python

# tests/test-msync-waitall.py

# Tests the MSync wait-all behavior under various conditions

```bash

### Manual Testing Procedures

#### Build Verification

```bash

# 1. Verify patches apply cleanly

./scripts/build-wine.sh apply

# Expected: All 24+ patches apply without conflicts

# 2. Verify build completes

./scripts/build-wine.sh build

# Expected: No compilation errors

# 3. Verify module swap

./scripts/swap-into-crossover.sh

# Expected: CrossOver_Endfield_Patch.app created and verified

```bash

#### Launch Testing

```bash

# Test with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Full debug capture

DEBUG=1 ./scripts/launch-endfield.sh

# Vulkan renderer test

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

#### Failure Capture

```bash

# Capture a failure log for bug reports

./scripts/01-capture-failure.sh

# This uses WINEDEBUG=+ntoskrnl,+module,+loaddll

```bash

### Known Test Configurations

| Test | Command | Expected Result |
|---|---|---|
| DXMT backend | `CX_GRAPHICS_BACKEND=dxmt` | 120 FPS on Max settings |
| D3DMetal backend | `CX_GRAPHICS_BACKEND=d3dmetal` | ~60 FPS medium settings |
| DX11 mode | `-force-d3d11` | Correct rendering |
| Vulkan mode | `-force-vulkan` | Experimental, needs MoltenVK 1.4.2+ |
| Mod chain | `MOD_CHAIN=1` | EFMI loads with proxy_d3d11 |

---

## CI/CD Pipeline

### Workflow Overview

| Workflow | Trigger | Purpose |
|---|---|---|
| `build.yml` | Push to main | Build patched Wine modules |
| `nightly.yml` | Schedule (daily) | Nightly builds with latest deps |
| `update-wiki.yml` | Workflow dispatch | Generate wiki documentation |
| `test.yml` | Pull request | Run test suite |

### Build Workflow

```yaml

# .github/workflows/build.yml

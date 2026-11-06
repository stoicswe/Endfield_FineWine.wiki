# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools and Resources](#development-tools-and-resources)

---

## Development Environment Setup

### Prerequisites

Endfield_FineWine targets Apple Silicon Macs running macOS 15 (Sequoia) or newer. The development environment requires specific tooling for building patched Wine and managing the patcher application.

#### Hardware Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Disk Space** | ~5 GB for the build tree |
| **RAM** | 16 GB+ recommended (build is CPU-bound) |

#### Software Dependencies

```bash

# Rosetta 2 (required for x86_64 build under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon default: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://brew.sh)"

# Build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config \
  flex git make \
  freetype gnutls molten-vk sdl2
```yaml

> **Note:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

#### CrossOver License

A licensed copy of **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover) is required. The swapped modules must match the build's Wine 11.0 ABI.

### Environment Configuration

```bash

# Set up build environment (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# For x86_64 build under Rosetta 2

# The build scripts use `arch -x86_64` to target Intel translation

```bash

### Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify structure

ls -la

# Expected: patches/, scripts/, patcher-app/, docs/, .github/

```text

---

## Coding Standards and Guidelines

### General Principles

Endfield_FineWine follows the licensing and conventions of its upstream projects. The codebase spans multiple languages and purposes, so standards are adapted per component.

#### Wine Patches (C)

The Wine patches in `patches/x64/` follow upstream Wine coding conventions:

- **Style:** K&R braces, 4-space indentation, `/* */` comments
- **Naming:** Snake case for functions, `PascalCase` for types (Wine convention)
- **Arch guards:** x86_64-specific code must be guarded with `#ifdef __x86_64__`
- **Process gating:** Endfield-specific patches should gate on process name (`Endfield.exe`, `EM-Win64-Shipping.exe`) via `needs_int3_hack()`-style helpers
- **Portability:** Avoid macOS-specific assumptions in portable C code

```c
// Example: Correct process-gated patch pattern

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1)
    {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, L'/')))  name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return ret;
}

# endif

```python

#### Shell Scripts (`scripts/`)

- **Shebang:** `#!/usr/bin/env bash`
- **Error handling:** Use `set -euo pipefail` where appropriate
- **Logging:** Build scripts render a live dashboard; set `NO_UI=1` for CI/pipe output
- **Path handling:** Use `$HOME` and absolute paths consistently
- **Idempotency:** Scripts must be safe to re-run (check existing state before acting)

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example: Idempotent module swap pattern

if [ ! -f "$CXR/lib/wine/x86_64-unix/ntdll.so.cxorig" ]; then
    mv "$CXR/lib/wine/x86_64-unix/ntdll.so" \
       "$CXR/lib/wine/x86_64-unix/ntdll.so.cxorig"
fi
cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

#### Swift (Patcher App)

- **Style:** Swift API design conventions, descriptive variable names
- **Architecture:** Follows MVVM with `PatcherEngine` as the central coordinator
- **Error handling:** Use custom `PatchError` types with actionable messages
- **Testing:** Use `swift test` with XCTest framework

```swift
// Example: Engine step pattern
final class PatcherEngine {
    func applyModChain(plan: ChainPlan) {
        // Step 1: Resolve backend
        // Step 2: Locate EFMI folder
        // Step 3: Backup d3dx.ini
        // Step 4: Edit [System] section
        // Step 5: Write state file
        // Step 6: Verify
    }
    
    func revertModChain(plan: ChainPlan)
}
```python

#### Python Scripts (`.github/scripts/`, `patcher-app/scripts/`)

- **Style:** PEP 8 compliant
- **Shebang:** `#!/usr/bin/env python3`
- **Type hints:** Use for public-facing functions
- **Testing:** Unit tests where logic is non-trivial

### Licensing Conventions

| Component | License |
|---|---|
| Original tooling, scripts, documentation, patcher UI | GPL-3.0-or-later |
| Wine patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| `stage2-dwproton/` patches | Upstream dw-proton authors' rights |
| Bundled MoltenVK | Apache-2.0 |
| Patched Wine modules in artifacts | LGPL-2.1-or-later |

---

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── patches/                      # Wine patch inventory (LGPL)
│   ├── README.md                 # Patch licensing and provenance
│   ├── x64/
│   │   ├── stage1-macos/         # Our Rosetta 2 signal fixes
│   │   │   └── signal_x86_64.c  # 0F 1F NOP-skip + privileged instruction fix
│   │   ├── stage2-dwproton/      # dw-proton ACE patches
│   │   │   ├── em-backports/     # 17 ntoskrnl.exe kernel backports
│   │   │   ├── misc/             # int3 spoof, QPC timing, WDF stubs
│   │   │   └── ace-core/         # ACE-CORE driver compatibility
│   │   └── ARM/                  # ARM64-specific patches
│   └── x64/moltenvk/            # Patched MoltenVK
├── scripts/                      # Build, deploy, and utility scripts
│   ├── build-wine.sh             # Build patched Wine (deps → fetch → patch → configure → build)
│   ├── swap-into-crossover.sh    # Deploy into CrossOver copy
│   ├── create-bottle.sh          # Create game bottle
│   ├── launch-endfield.sh        # Direct game launch (unsupported)
│   ├── build-moltenvk.sh         # Build patched MoltenVK
│   ├── package.sh                # Package patcher app
│   ├── apply-modules.sh          # Apply swapped modules
│   ├── 01-capture-failure.sh     # Failure log capture helper
│   ├── notproton-register.sh     # Steam/NotProton integration
│   └── lib/
│       └── menu-helper.sh        # Menu Helper launcher script
├── patcher-app/                  # FineWine Patcher.app (SwiftPM)
│   ├── README.md                 # Patcher app documentation
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift    # Central coordination
│   │       ├── ModChain.swift          # EFMI mod chain logic
│   │       └── ContentView.swift       # UI
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift     # 9 tests for mod chain
├── docs/                         # Comprehensive documentation
│   ├── installation.md           # User setup guide
│   ├── graphics-performance.md   # Graphics backends & GPTK4
│   ├── troubleshooting.md        # Common failures and fixes
│   ├── performance.md            # Hardware specs & real-world performance
│   ├── technical.md              # Deep architecture dive
│   ├── notproton.md              # Steam/NotProton integration
│   └── project-information/      # Engineering research archive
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
│       ├── 16-launcher-black-margin.md
│       └── 17-arm-logo-freeze.md
├── mod-injection/                # Modding research (XXMI/EFMI)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── .github/
│   ├── scripts/                  # CI helper scripts
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/                # GitHub Actions workflows
│       ├── build.yml             # Main build workflow
│       ├── nightly.yml           # Nightly build
│       └── update-wiki.yml       # Wiki documentation generation
├── LICENSE                       # GPL-3.0-or-later
├── CONTRIBUTING.md               # Contribution guidelines
└── README.md                     # Project overview and quick start
```yaml

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Key Components

| Component | Purpose | Location |
|---|---|---|
| `ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing | `lib/wine/x86_64-unix/ntdll.so` |
| `kernel32.dll` | KiUser*Dispatcher int3 spoof | `lib/wine/x86_64-windows/kernel32.dll` |
| `ntoskrnl.exe` | 17 backported NT kernel functions | `lib/wine/x86_64-windows/ntoskrnl.exe` |
| `PatcherEngine.swift` | GUI coordination, app patching | `patcher-app/Sources/FineWinePatcher/` |
| `ModChain.swift` | EFMI mod chain configuration | `patcher-app/Sources/FineWinePatcher/` |
| Build scripts | Automated build pipeline | `scripts/build-wine.sh` |

---

## Testing Procedures

### Test Categories

Endfield_FineWine has tests: True. Testing spans multiple layers:

#### 1. Unit Tests (Patcher App)

```bash

# Run the Swift test suite

cd patcher-app
swift test
```text

Test coverage includes (`ModChainTests.swift` — 9 tests):
- Apply/re-apply idempotence
- Commented-example preservation
- User-chain replacement + restoration
- No `[System]` section error handling
- Byte-identical revert (LF and CRLF)
- Backend parsing from `cxbottle.conf`

#### 2. Build Verification

```bash

# Full build pipeline test

./scripts/build-wine.sh all

# Individual steps for debugging

./scripts/build-wine.sh deps       # Verify dependencies
./scripts/build-wine.sh fetch      # Verify source download
./scripts/build-wine.sh apply      # Verify all 24 patches apply cleanly
./scripts/build-wine.sh configure  # Verify 64-bit-only configuration
./scripts/build-wine.sh build      # Verify compilation
```bash

#### 3. Module Swap Verification

```bash

# Deploy and verify the patched app

./scripts/swap-into-crossover.sh

# Verify signature and module presence

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

#### 4. Bottle Configuration Test

```bash

# Create and verify bottle

./scripts/create-bottle.sh

# Verify bottle settings

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```text

#### 5. Game Launch

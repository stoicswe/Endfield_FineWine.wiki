# Endfield_FineWine — Developer Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools and Resources](#10-development-tools-and-resources)

---

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

### 1.2 Toolchain Installation

```bash

# Install Rosetta 2 (required for x86_64 Wine under translation)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config flex
```bash

> **⚠️ Critical:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 1.3 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify environment

./scripts/build-wine.sh deps       # Check all dependencies are satisfied
```yaml

### 1.4 IDE and Editor Configuration

The project follows standard macOS development conventions:

- **VS Code** with Swift extensions for `patcher-app/` development
- **Xcode** for the Swift GUI application (`FineWine Patcher.app`)
- Terminal-based build with `scripts/build-wine.sh` for Wine patching
- Vim/Emacs for patch file editing in `patches/`

---

## 2. Coding Standards and Guidelines

### 2.1 Patch Development Standards

All Wine patches in `patches/` follow these conventions:

- **Naming:** Patches use semantic versioning: `<stage>-<author>/<number>-<description>.patch`
- **Format:** Standard unified diff (`git diff` format)
- **Headers:** Each patch file must include:
  - Original author attribution
  - Date of the change
  - Purpose description
- **Testing:** Patches must apply cleanly with `git apply` and compile with `make`

### 2.2 Code Style

#### C Code (Wine patches)

```c
// Follow upstream Wine coding style
// - 4-space indentation
// - K&R brace style
// - CamelCase for functions, snake_case for variables
// - Use Wine's existing macros and types

// Example: signal handler fix
static BOOL handle_cet_nop(void *addr, CONTEXT *context)
{
    // Decode multi-byte NOP and advance RIP
    BYTE *ip = (BYTE *)context->Rip;
    if (ip[0] == 0x0F && ip[1] == 0x1F) {
        // Decode ModRM, SIB, displacement
        context->Rip += decode_nop_length(ip);
        return TRUE;
    }
    return FALSE;
}
```json

#### Swift Code (Patcher App)

```swift
// Follow Apple's Swift API design guidelines
// - Use struct types for value semantics
// - Prefix types with project name where ambiguous

struct PatchStep {
    let name: String
    let action: () throws -> Void
    let rollback: (() -> Void)?
}

final class PatcherEngine {
    // Use descriptive error types
    enum PatchError: Error, LocalizedError {
        case missingDependency(String)
        case codeSigningFailed(String)
        case buildFailed(String)
        
        var errorDescription: String? {
            switch self {
            case .missingDependency(let dep):
                return "Missing dependency: \(dep)"
            case .codeSigningFailed(let msg):
                return "Code signing failed: \(msg)"
            case .buildFailed(let msg):
                return "Build failed: \(msg)"
            }
        }
    }
}
```bash

#### Shell Script Code

```bash

# !/usr/bin/env bash

# scripts/ — follow these conventions:

# - Set `set -euo pipefail` at the top

# - Use `NO_UI=1` to force non-interactive output for CI

# - Write all logs to `build/<step>.log`

# - Use descriptive variable names

# - Validate inputs before use

# Example: build step wrapper

run_step() {
    local step_name="$1"
    shift
    echo "=== Running step: $step_name ==="
    if ! "$@" > "build/${step_name}.log" 2>&1; then
        echo "ERROR: Step '$step_name' failed. See build/${step_name}.log"
        exit 1
    fi
    echo "=== Step '$step_name' completed ==="
}
```bash

### 2.3 Licensing Requirements

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT License
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license) — MIT cannot relicense them
- **`stage2-dwproton/` patches:** Originate from the dw-proton (Dawn Winery) project and retain upstream authors' rights
- **Patcher app payload:** Bundled Wine modules are LGPL-2.1-or-later; MoltenVK is Apache-2.0

> Every patch file must include a license header matching its source.

### 2.4 Documentation Standards

- All documentation uses **Markdown** with GitHub-flavored extensions
- Confidence tags inline: `[confidence: high/medium/low]`
- ⚠️ **VERIFIER CAUTION** marks where adversarial review downgraded or corrected findings
- Code blocks use language specifiers for syntax highlighting
- Mermaid.js diagrams for architecture flows

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/                 # Our Rosetta 2 signal fixes
│   ├── stage2-dwproton/              # dw-proton ACE patches
│   │   └── ace-core/                 # ACE-CORE driver fixes
│   └── moltenvk/                     # Patched MoltenVK
├── scripts/                          # Build, deploy, and utility scripts
│   ├── build-wine.sh                 # Wine build orchestrator
│   ├── swap-into-crossover.sh        # Deploy into CrossOver
│   ├── create-bottle.sh              # Create game bottle
│   ├── launch-endfield.sh            # Launch the game
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   ├── package.sh                    # Package release artifacts
│   ├── apply-modules.sh              # Apply swapped modules
│   ├── 01-capture-failure.sh         # Failure log capture
│   └── ...
├── patcher-app/                      # FineWine Patcher.app (Swift GUI)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── docs/                             # User guides and engineering docs
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   └── project-information/
├── mod-injection/                    # Mod loading research (documentation only)
├── tests/                            # Test suite
│   └── test-msync-waitall.py
├── .github/
│   ├── scripts/                      # CI helper scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                    # CI/CD workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
└── build/                            # Build artifacts (gitignored)
```yaml

### 3.2 Architecture Overview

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

### 3.3 Core Components

| Component | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |
| `cxcompatdb.so` | `lib/wine/x86_64-unix/cxcompatdb.so` | Per-process graphics backend selection |
| `D3DMetal.framework` | `lib64/apple_gptk/external/` | Apple's D3D11/12 → Metal translation |
| MoltenVK | `lib64/libMoltenVK.dylib` | Vulkan → Metal translation |

### 3.4 Module Swap Architecture

The build produces a **minimal 64-bit-only Wine** and swaps only **three core modules** into CrossOver:

| Module | Contains |
|---|---|
| `ntdll.so` | Two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.5 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The swap scripts bake `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## 4. Testing Procedures

### 4.1 Test Suite

The project has tests in `tests/`:

```bash

# Run the test suite

python -m pytest tests/ -v
```python

Current tests:
- `tests/test-msync-waitall.py` — Tests MSync wait-all behavior
- `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` — 9 tests for mod chain apply/revert

### 4.2 Manual Testing Procedures

#### 4.2.1 Build Verification

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Verify the build succeeded

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

# 3. Verify modules are newer than stock

shasum build/wine-build64/dlls/ntdll/ntdll.so
```bash

#### 4.2.2 Swap Verification

```bash

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"

# Verify swapped modules

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
file "$CXR/lib/wine/x86_64-unix/ntdll.so"
file "$CXR/lib/wine/x86_64-windows/kernel32.dll"
file "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

#### 4.2.3 Bottle and Game Testing

```bash

# Create the game bottle

./scripts/create-bottle.sh

# Verify bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Launch the game (once installed)

./scripts/launch-endfield.sh
```bash

#### 4.2.4 Failure Capture

```bash

# Capture a failure log for bug reports

./scripts/01-capture-failure.sh

# Or manually with specific debug channels

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh         # Full CrossOver log
```text

### 4.3 Hardware Testing Matrix

| macOS Version | CrossOver Version | Chip | Status |
|---|---|---|---|
| 27.0 | 26.3.0 | M4 Pro (12-core, 24 GB) | ✅ Verified |
| 26.5 | 26.3.0 | M3 (8-core, 24 GB) | ✅ Verified |
| 27.0 | 26.2.0 | M4 (10-core, 16 GB) | ✅ Playable |

### 4.4 Known Issues to Test

1. **ACE-CORE regression** — Verify `KeBugCheckEx 0x65636157` is gone after `ace-core/` patches
2. **Gryphline launcher crash** — Known unresolved QtWebEngine issue
3. **DXMT DLSS** — Test TAAU/FSR3 on stock DXMT 0.80
4. **Vulkan renderer** — Test patched MoltenVK against Snowy Forest area

---

## 5. CI/CD Pipeline

### 5.1 Workflow

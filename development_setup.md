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
10. [Development Tools and Links](#10-development-tools-and-links)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### 1.2 Required Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

# Install from https://brew.sh

# Build dependencies (install via Homebrew)

brew install bison mingw-w64 meson pkg-config flex

# Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license
```yaml

### 1.3 CrossOver & Game Dependencies

| Component | Version | Source |
|---|---|---|
| **CrossOver** | **26.3** specifically | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Wine ABI** | 11.0 (bundled with CrossOver 26.3) | Matched by build |
| **GPTK4** *(optional)* | Apple Game Porting Toolkit 4 | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) |
| **Arknights: Endfield** | Licensed copy via Gryphline launcher | [endfield.gryphline.com](https://endfield.gryphline.com) |

### 1.4 Environment Configuration

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Set up PATH for Homebrew tools (Apple Silicon default)

export PATH="/opt/homebrew/bin:$PATH"

# Verify toolchain

which bison      # Must NOT be /usr/bin/bison (system bison is 2.3, need >= 3.0)
which clang      # Apple clang or Homebrew clang
which make
```html

### 1.5 Repository Layout Overview

```text
Endfield_FineWine/
├── patches/                  # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/         # Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/      # dw-proton ACE anti-cheat ports
│   ├── moltenvk/             # Patched MoltenVK
│   └── README.md
├── scripts/                   # Build, deploy, and utility scripts
│   ├── build-wine.sh         # Build the patched Wine
│   ├── swap-into-crossover.sh # Deploy into CrossOver
│   ├── create-bottle.sh      # Create the game bottle
│   ├── launch-endfield.sh    # Launch the game directly
│   ├── make-launcher-app.sh  # Create double-clickable launcher
│   ├── build-moltenvk.sh     # Build patched MoltenVK
│   ├── package.sh            # Package release artifacts
│   ├── apply-modules.sh      # Apply swapped modules
│   ├── 01-capture-failure.sh # Capture failure logs
│   └── README.md
├── patcher-app/              # FineWine Patcher.app (Swift GUI)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── docs/                     # Full documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   ├── mod-injection/
│   └── project-information/
├── tests/                    # Test suite
│   └── test-msync-waitall.py
├── .github/
│   ├── scripts/              # Wiki/release notes generators
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/            # CI/CD pipelines
└── README.md
```python

---

## 2. Coding Standards and Guidelines

### 2.1 Language & Platform Conventions

This project primarily involves **shell scripting**, **Python**, **Swift**, and **C** (for Wine patches). Each has its own conventions:

#### Shell Scripts (`scripts/`)

- Use **`#!/usr/bin/env bash`** shebang
- Prefer **`set -euo pipefail`** for strict error handling
- Quote all variable expansions: `"$VAR"` (never bare `$VAR`)
- Use `$(command)` for command substitution, not backticks
- Use `readonly` or `declare -r` for constants
- Functions: `snake_case` naming, with descriptive comments
- Example:
  ```bash

# !/usr/bin/env bash

  set -euo pipefail
  
  readonly BUILD_DIR="${1:-build/wine-build64}"
  
  build_wine() {
      local src_dir="$1"
      echo "Building Wine from ${src_dir}..."
      make -C "${src_dir}" -j"$(sysctl -n hw.ncpu)"
  }
```python

#### Python (`.github/scripts/`, `tests/`)

- Follow **PEP 8** (line length 79 characters)
- Use **type hints** for function signatures
- Docstrings for all public functions (Google style preferred)
- Example:
  ```python
  from pathlib import Path
  from typing import Optional
  
  def generate_wiki(docs_dir: Path, output: Optional[Path] = None) -> None:
      """Generate wiki markdown from documentation files.
      
      Args:
          docs_dir: Path to the docs directory.
          output: Optional output file path. Defaults to stdout.
      """
```json

#### Swift (`patcher-app/`)

- Use **SwiftPM** for building (`swift build`)
- Follow Apple's [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- Prefer `let` over `var` where possible
- Use `guard` for early exits
- Example:
  ```swift
  struct ModChain {
      let bottle: URL
      let backend: ChainBackend
      
      func apply() throws -> ChainResult {
          guard let d3dxIni = findD3dxIni() else {
              throw ChainError.d3dxNotFound
          }
          // ...
      }
  }
```css

#### C Patches (Wine modifications)

- Follow the **existing Wine coding style** (4-space indentation, K&R braces)
- Maintain the **LGPL-2.1** license header on modified files
- Use `FIXME` for known issues, `TODO` for future work
- Keep patches minimal and surgical — only modify what's necessary
- Include a descriptive commit message explaining the **why**, not just the what

### 2.2 Patch Development Conventions

1. **Patches must apply cleanly** to CrossOver 26.3's Wine 11.0 source tree
2. Each patch file should be **self-contained** with a clear filename
3. Patches in `patches/stage1-macos/` are **original work (MIT)**
4. Patches in `patches/stage2-dwproton/` are **ported from dw-proton** and retain upstream author attribution
5. Use `git apply` for testing; commit patches to the repo for reproducibility
6. Document patch provenance in `patches/README.md`

### 2.3 Documentation Standards

- **Confidence tags**: `[confidence: high/medium/low]` on claims where it matters
- **VERIFIER CAUTION**: Marks where adversarial review downgraded/corrected original findings
- Use **`> [!NOTE]`**, **`> [!WARNING]`**, **`> [!IMPORTANT]`** for GitHub-flavored callouts
- Code blocks with language identifiers for syntax highlighting
- Mermaid.js flowcharts for architecture diagrams where helpful

---

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect Armor<br>(EndfieldBase.dll)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1:<br>Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat<br>(ACE-BASE.sys / ACE-CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2:<br>Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17+ backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution<br>relative QPC wait"]
    Game --> Unity["Unity IL2CPP Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.2 The Three-Layer Solution

#### Layer 1: Rosetta 2 Signal Fixes (`patches/stage1-macos/`)

- **Bug 1 — NOP Fault**: VMProtect emits multi-byte `0F 1F` NOPs; Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION`. Fix: decode instruction length and advance RIP.
- **Bug 2 — Privileged Instruction**: `mov rbx, cr3` generates invalid-opcode fault under Rosetta instead of `#GP`. Fix: inspect opcode and deliver `EXCEPTION_PRIV_INSTRUCTION`.

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`).

#### Layer 2: Anti-Cheat Port (`patches/stage2-dwproton/`)

Ported from Linux dw-proton (Dawn Winery):
- **17+ `ntoskrnl.exe` kernel backports** — `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`, `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `KeRegisterBugCheckCallback`, `KeCapturePersistentThreadState`, etc.
- **`KiUser*Dispatcher` int3 spoof** — `kernel32.dll` returns `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to defeat tpshell's dispatcher hooking.
- **`NtDelayExecution` QPC timing** — `ntdll.so` uses high-resolution `QueryPerformanceCounter` spin loops.
- **ACE-CORE support** (`ace-core/` subdirectory) — 7 new `ntoskrnl.exe` imports, `DriverInit` return-address kernel-bit fix, `lsass.exe` stub.

#### Layer 3: Graphics Translation

- **DXMT** (`-force-d3d11`) — D3D11→Metal translation, independent of D3DMetal
- **D3DMetal** — Apple's GPTK4 D3D11/12→Metal path (optional upgrade)
- **MoltenVK** (Vulkan) — Experimental, patched version fixes swapchain issues

### 3.3 Surgical Module Swap Architecture

Instead of rebuilding the entire CrossOver app, only **three core modules** are swapped:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing, `cxcompatdb.so` loading |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions |

Plus **five modules** for ACE-CORE support: `ntoskrnl.exe`, `lsass.exe`, `wineboot.exe`, `wineserver`, and `ntdll.so`.

### 3.4 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The swap script bakes `@loader_path/../../../lib64` into `ntdll.so` using `install_name_tool` to ensure D3DMetal initializes correctly.

### 3.5 Key Subsystems

| Subsystem | Location | Description |
|---|---|---|
| Build system | `scripts/build-wine.sh` | Deps → fetch → patch → configure → build |
| Swap/deploy | `scripts/swap-into-crossover.sh` | Copy CrossOver, swap modules, re-seal |
| Bottle creation | `scripts/create-bottle.sh` | Win11 64-bit, D3DMetal + DLSS + MSync |
| GUI patcher | `patcher-app/` | Swift GUI equivalent of shell scripts |
| CI/CD | `.github/workflows/` | Build, nightly, wiki generator |
| Mod research | `mod-injection/` | XXMI/EFMI mod loading research |

---

## 4. Testing Procedures

### 4.1 Test Suite

The project includes tests in `tests/test-msync-waitall.py`:

```bash

# Run the test suite

python -m pytest tests/ -v

# Or directly

python tests/test-msync-waitall.py
```python

### 4.2 Hardware Testing Checklist

Testing must be performed on actual Apple Silicon hardware. The reference machine is an **M4 Pro (12-core, 24 GB)** running **macOS 27.0** with **CrossOver 26.3**.

#### Pre-launch Verification

```bash

# 1. Verify patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Verify Wine version matches

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# 3. Verify bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep -E "CX_GRAPHICS_BACKEND|WINEMSYNC"
```bash

#### Launch Testing

```bash

# Direct game launch (bypasses launcher)

./scripts/launch-endfield.sh

# Via the launcher alias

open /Applications/Arknights.Endfield.app

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh         # Full CrossOver log
```bash

#### Performance Testing

```bash

# Monitor system resources during gameplay

sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # free percentage
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f '

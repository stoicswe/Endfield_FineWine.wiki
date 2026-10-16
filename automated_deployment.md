# Endfield_FineWine — Developer Documentation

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

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides compatibility patches that allow the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands to operate properly on macOS.

> **Scope & Ethics:** This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. The project does **NOT** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

**Key Technologies:**
- Wine 11.0 (CrossOver 26.3 base)
- Rosetta 2 (x86_64 → ARM64 translation)
- D3DMetal / DXMT / DXVK (graphics translation)
- MoltenVK (Vulkan → Metal)
- Swift (patcher GUI), Bash (build scripts), Python (CI/CD helpers)

---

## Development Environment Setup

### Prerequisites

| Requirement | Setup Command / Source |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

### Development Dependencies

```bash

# Toolchain

brew install bison flex pkg-config mingw-w64 meson

# Runtime libs

brew install freetype gnutls molten-vk sdl2

# Build tools

brew install git make

# For MoltenVK building (optional)

# Needs full Xcode

```bash

### Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify environment

./scripts/check-env.sh  # if available
```python

### Local Build Pipeline

```bash

# 1. Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# 4. (Optional) Build MoltenVK

./scripts/build-moltenvk.sh
```text

### Environment Variables

| Variable | Purpose |
|---|---|
| `GPTK_DIR` | Path to GPTK4 `redist/lib/external` for D3DMetal upgrade |
| `MVK_VER` | Pin MoltenVK version (default: latest) |
| `SKIP_GPTK=1` | Rebuild without GPTK |
| `DEBUG=light` | Lightweight Wine debug logging |
| `DEBUG=1` | Full CrossOver debug log |
| `CX_LOG` | Direct CrossOver log output path |
| `WINEDEBUG` | Wine debug channels (note: CrossOver wrapper overwrites this) |

---

## Coding Standards and Guidelines

### Patch Development Conventions

All Wine patches live under `patches/` and follow strict conventions:

```javascript
patches/
├── stage1-macos/          # Our Rosetta 2 fixes (signal_x86_64.c)
├── stage2-dwproton/       # dw-proton anti-cheat ports
│   ├── misc/              # int3 spoof, NtDelayExecution QPC
│   ├── em-backports/      # ntoskrnl.exe kernel functions
│   └── ace-core/          # ACE-CORE driver support
└── moltenvk/              # MoltenVK patches
```javascript

### Patch Naming

```bash

# Format: <sequence>-<author>-<description>.patch

# Example: 0001-signal-x86_64-0F1F-NOP-skip.patch

```python

### Code Style for C (Wine patches)

- Follow existing Wine coding style (K&R braces, 8-space indent for case bodies)
- Use `#ifdef __x86_64__` guards for x86_64-specific code
- Add descriptive comments referencing the upstream commit or issue
- Use `FIXME` for known limitations, `ERR` for error paths

### Code Style for Swift (Patcher App)

- Swift 5.x, SwiftPM build system
- Use `PatchError` for clean error handling
- Prefer `run("/usr/bin/codesign", ...)`-style helpers
- Verification by size + real hash (CryptoKit.SHA256)

### Code Style for Bash (Scripts)

```bash

# !/usr/bin/env bash

set -euo pipefail

# Use functions for reusable logic

# Always quote variables

# Check command existence before use

```bash

### Licensing

| Component | License |
|---|---|
| `scripts/` and `docs/` | MIT |
| `patches/` (Wine modifications) | LGPL-2.1-or-later |
| `stage2-dwproton/` | Upstream dw-proton authors' rights retained |
| `patcher-app/` payload | LGPL-2.1-or-later + Apache-2.0 (MoltenVK) |

---

## Project Structure and Architecture

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py  # Release notes automation
│   └── workflows/
│       ├── build.yml                 # Wine CI builds
│       ├── nightly.yml               # Nightly releases
│       └── update-wiki.yml           # Wiki doc generation
├── docs/                             # Full engineering write-up
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   └── project-information/           # Research archive (00-15)
├── mod-injection/                    # XXMI/EFMI modding research
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/
│   ├── stage1-macos/                 # Rosetta 2 signal fixes
│   ├── stage2-dwproton/              # dw-proton ACE ports
│   │   ├── misc/                     # int3 spoof, QPC timing
│   │   ├── em-backports/             # ntoskrnl.exe functions
│   │   └── ace-core/                 # ACE-CORE driver support
│   └── moltenvk/                     # MoltenVK patches
├── patcher-app/                      # FineWine Patcher.app (Swift)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ModChain.swift
│   │   │   └── ContentView.swift
│   │   └── FineWinePatcherCLI/
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── scripts/
│   ├── build-wine.sh                 # Build patched Wine
│   ├── swap-into-crossover.sh        # Deploy into CrossOver
│   ├── create-bottle.sh              # Create game bottle
│   ├── launch-endfield.sh            # Launch game directly
│   ├── make-launcher-app.sh          # Create launcher alias
│   ├── build-moltenvk.sh             # Build MoltenVK
│   ├── package.sh                    # Package for release
│   ├── apply-modules.sh              # Apply patched modules
│   ├── 01-capture-failure.sh         # Capture failure logs
│   └── README.md
├── tests/
│   └── test-msync-waitall.py         # MSync waitall test
├── docs/                             # User-facing documentation
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```html

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect Armor"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: NOP skip"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backports"]
    ACE -->|Timing checks| QPC["ntdll.so QPC timing"]
    Game --> Unity["Unity Renderer"]
    Unity -->|"DX11 (-force-d3d11)"| DXMT["DXMT / D3DMetal"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```html

### The Three Swapped Modules

| Module | Location | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ntoskrnl backports |

### The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` which depends on `@rpath/libgnutls.30.dylib`. The swap scripts inject `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

---

## Testing Procedures

### Unit Tests

```bash

# Run Python tests

python -m pytest tests/

# Run specific test

python -m pytest tests/test-msync-waitall.py -v
```python

### Patcher App Tests

```bash
cd patcher-app
swift test
```javascript

### Integration Testing

The project uses a multi-tier testing approach:

1. **Module-level tests**: Verify individual patched functions
2. **Build verification**: Confirm patches apply cleanly and compile
3. **Swap verification**: Validate module replacement into CrossOver
4. **Bottle creation**: Test bottle setup with correct settings
5. **Hardware testing**: End-to-end verification on actual Apple Silicon

### Test Matrix

| Test | Scope | Frequency |
|---|---|---|
| Patch apply | All patches apply cleanly | Every build |
| Compilation | 64-bit Wine builds | Every build |
| Module swap | 3 modules swap + re-sign | Every release |
| Bottle creation | Win11 bottle with correct settings | Every release |
| Game launch | End-to-end on M-series hardware | Nightly |

### Known Test Limitations

- Hardware testing requires Apple Silicon Mac
- CrossOver 26.3 license required
- Game license required
- Rosetta 2 must be installed

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          brew install bison flex pkg-config mingw-w64 meson
      - name: Build patched Wine
        run: ./scripts/build-wine.sh all
      - name: Verify build
        run: |
          test -f build/wine-build64/dlls/ntdll/ntdll.so
          test -f build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
          test -f build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```yaml

#### Nightly Workflow (`.github/workflows/nightly.yml`)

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
        with:
          ref: main
      - name: Build nightly
        run: |
          ./scripts/build-wine.sh all
          ./scripts/package.sh
      - name: Create release
        uses: softprops/action-gh-release@v1
        with:
          tag_name: nightly-${{ steps.date.outputs.date }}
          files: |
            FineWine-Patcher.app.zip
            Arknights.Endfield.app.zip
```bash

#### Wiki Generator (`.github/workflows/update-wiki.yml`)

```yaml
name: Update Wiki
on:
  push:
    paths:
      - 'docs/**'
      - 'docs/project-information/**'
    branches: [main]

jobs:
  update-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python .github/scripts/generate-wiki.py
      - name: Push to wiki
        run: |
          git config --global user.name "Wiki Bot"
          git config --global user.email "wiki-bot@users.noreply.github.com"

# Wiki push logic

```python

### Release Notes Generation

```python

# .github/scripts/generate-release-notes.py

# Generates release notes from merged PRs and commit history

# Outputs markdown formatted for GitHub releases

```python

### CI/CD Pipeline Diagram

```python
Push → Build → Test → Package → Release
  │       │       │        │         │
  │       │       │        │         └─ Nightly .app.zip
  │       │       │        └─ Patcher.app
  │       │       └─ Unit tests + build verification
  │       └─ 64-bit Wine compilation
  └─ Trigger on push/PR to main
```text

---

## Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone your fork
2. **Read the documentation** in `docs/` thoroughly
3. **Set up your environment** following [Development Environment Setup](#development-environment-setup)
4. **Create a feature branch**: `git checkout -b feature/my-feature`

### Pull Request Process

1. Ensure tests pass: `swift test` and `python -m pytest tests/`
2. Verify patches apply cleanly on fresh clone
3. Update documentation if adding features
4. Submit PR with clear description and linked issues

### Coding Conventions

- **Patches**: Follow existing Wine style; reference upstream commits
- **Scripts**: Bash with `set -euo pipefail`; use functions
- **Swift**: SwiftPM; use `PatchError` for clean failures
- **Documentation**: Markdown with inline `[confidence: high/medium/low]` tags

### Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and should be reported to **CodeWeavers** (with Bug 45083 as reference).

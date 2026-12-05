# Endfield_FineWine Development Documentation

> **Endfield_FineWine** enables **Arknights: Endfield** and other Windows games to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The repository contains two projects:
> - **FineWine (standalone)** — a menu bar app with its own Wine runtime (no CrossOver, no Rosetta 2 required).
> - **FineWine Patcher** — an app that patches a licensed copy of CrossOver 26.3 so ACE anti-cheat and game protection run on macOS.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Project Structure and Architecture](#project-structure-and-architecture)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Build Process](#build-process)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#ci-cd-pipeline)
7. [Release Process](#release-process)
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools and Links](#development-tools-and-links)

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Installation Command |
|-----------|-------------|---------------------|
| **Mac** | Apple Silicon (M-series) | N/A |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 | `sw_vers` |
| **Xcode Command Line Tools** | Required | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **CrossOver** | **26.3** specifically (licensed) | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Rosetta 2** | Required for x86_64 Wine | `softwareupdate --install-rosetta --agree-to-license` |
| **Disk space** | ~5 GB for the build tree | N/A |
| **Build time** | ~20–60 minutes | N/A |

> [!IMPORTANT]
> CrossOver 26.3 is required because the swapped Wine modules must match the build's Wine 11.0 ABI. Other versions are not supported for the module swap.

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Install Build Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Runtime libraries (as needed)

brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be >= 3.0 and ahead of /usr/bin/bison)

which bison   # must NOT be /usr/bin/bison
bison --version
```bash

> [!WARNING]
> Homebrew's system `bison` is version 2.3, which is too old. Install `bison` via Homebrew and ensure it appears first on `PATH`, or `configure` will fail with "Your bison version is too old" — often after a multi-hour build.

### Environment Variables

```bash
export PATH="/opt/homebrew/bin:$PATH"
export MACOSX_DEPLOYMENT_TARGET=15.0
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Initial Verification

Confirm the CrossOver installation and architecture:

```bash

# CrossOver version and bundled Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Wine binary architecture (must be x86_64 for the int3 __x86_64__ hack)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Hardware and OS

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```text

---

## Project Structure and Architecture

### Top-Level Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # Python automation scripts
│   │   ├── announce-discord-release.py
│   │   ├── generate-release-notes.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   └── post-bluesky-thread.py
│   └── workflows/            # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                     # User and engineering documentation
│   ├── installation.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── performance.md
│   └── project-information/  # Engineering write-ups (00–48)
├── finewine-app/             # FineWine standalone app (Swift/SwiftPM)
├── patcher-app/              # FineWine Patcher app (Swift/SwiftPM)
├── patches/                  # Wine patch inventory
│   ├── x64/
│   │   ├── stage1-macos/     # Novel Rosetta 2 fixes
│   │   └── stage2-dwproton/  # dw-proton ACE patches
│   └── ARM/                  # CrossOver ARM port
├── scripts/                  # Build, swap, bottle, launch, capture scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── 01-capture-failure.sh
│   ├── notproton-register.sh
│   └── README.md
├── tests/                    # Test suite
│   ├── test-msync-waitall.py
│   └── runtime/
│       └── make-icons.py
├── patcher-app/scripts/      # Patcher validation scripts
│   ├── verify-app-payload.py
│   └── check-telemetry-privacy.py
├── CONTRIBUTING.md
└── README.md
```javascript

### Architecture Overview

```mermaid
flowchart TD
    User[User / Developer] --> FineWineApp[FineWine.app]
    User --> PatcherApp[FineWine Patcher.app]
    
    FineWineApp --> Runtime[Wine Runtime + runtime.json]
    Runtime --> FEX[FEX Emulator x86_64 → ARM64]
    Runtime --> DXMT[DXMT D3D11 → Metal]
    Runtime --> MoltenVK[MoltenVK Vulkan → Metal]
    
    PatcherApp --> Swap[Module Swap into CrossOver]
    Swap --> PatchedCO[CrossOver_Endfield_Patch.app]
    PatchedCO --> WineModules[Patched ntdll.so, kernel32.dll, ntoskrnl.exe]
    PatchedCO --> Bottle[Arknights Endfield Bottle]
    Bottle --> Game[Endfield.exe]
    
    WineModules --> RosettaFix1[Rosetta Fix 1: 0F 1F NOP skip]
    WineModules --> RosettaFix2[Rosetta Fix 2: mov cr3 → PRIV_INSTRUCTION]
    WineModules --> ACEFix[ACE Anti-Cheat: ntoskrnl backports + KiUser*Dispatcher spoof]
    
    Game --> ACE[ACE Anti-Cheat]
    Game --> Graphics[Graphics: D3DMetal / DXMT / Vulkan]
    Graphics --> Metal[Apple Silicon GPU (Metal)]
```javascript

### Key Components

| Component | Location | Responsibility |
|-----------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |
| FineWine app | `finewine-app/` | Standalone menu bar app, prefix management |
| Patcher app | `patcher-app/` | GUI for patching CrossOver, automated setup |
| Build scripts | `scripts/` | Wine build, module swap, bottle creation, launch |

### The Two Novel Rosetta 2 Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP (`0F 1F`) skip** — VMProtect emits `0F 1F` NOPs pervasively. Rosetta 2 erroneously raises illegal-instruction faults on some forms. The fix decodes instruction length and advances `RIP` past the instruction.

2. **Privileged instruction classification** — ACE's `mov rbx, cr3` anti-VM probe generates an invalid-opcode fault under Rosetta 2 instead of `#GP`. The fix inspects the faulting opcode with `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

---

## Coding Standards and Guidelines

### Python Scripts (`.github/scripts/`)

- Follow [PEP 8](https://pep8.org/) style.
- Use type hints where practical.
- Include docstrings for all public functions.
- Scripts must be executable and have proper shebangs (`#!/usr/bin/env python3`).
- Error handling: exit with non-zero codes on failure; log to stderr.

Example:

```python

# !/usr/bin/env python3

"""Generate release notes from GitHub tags and merge commits."""

import sys
from pathlib import Path

def generate_release_notes(tag: str) -> str:
    """Generate markdown release notes for the given tag."""
    ...

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: generate-release-notes.py <tag>", file=sys.stderr)
        sys.exit(1)
    print(generate_release_notes(sys.argv[1]))
```json

### Swift (FineWine.app and Patcher.app)

- Follow [Swift API Design Guidelines](https://www.swift.org/api-design-guidelines/).
- Use `SwiftLint` if configured; otherwise match existing code style.
- Prefer value types (`struct`, `enum`) over reference types where appropriate.
- Use `actor` or `DispatchQueue` for shared mutable state.
- All user-facing strings must be localized in `Localizable.strings` (six languages).

### Shell Scripts (`scripts/`)

- Shebang: `#!/usr/bin/env bash` or `#!/usr/bin/env arch -x86_64 bash` for x86_64 builds.
- Use `set -euo pipefail` where safe.
- Quote all variable expansions.
- Prefer `[[ ]]` over `[ ]` for conditionals.
- Provide `--help` output for user-facing scripts.

Example:

```bash

# !/usr/bin/env bash

set -euo pipefail

usage() {
    echo "Usage: $0 <command>"
    echo "Commands: deps, fetch, apply, configure, build, all"
}

main() {
    local cmd="${1:-}"
    case "$cmd" in

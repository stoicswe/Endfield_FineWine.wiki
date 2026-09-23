# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Build and Release Processes](#build-and-release-processes)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
10. [Development Tools and Links](#development-tools-and-links)

---

## Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides compatibility edits to bring the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands to run properly on macOS.

> **Important:** This project does **not** bypass anticheat — it adjusts the crossover environment to allow Endfield's anticheat services to run uninterrupted. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. Users must bring their own licensed copies.

### Key Technical Facts

| Aspect | Detail |
|---|---|
| Target Platform | Apple Silicon (M-series); Intel not supported |
| Minimum macOS | 15 (Sequoia) or newer |
| Required Tool | Rosetta 2 |
| Base Software | CrossOver 26.2 (licensed) |
| Wine Version | Wine 11.0 (CrossOver 26.2 fork) |
| Game Engine | Unity 2021.3.34f5, IL2CPP |
| Graphics Backend | D3DMetal (DirectX 11 → Metal) |

---

## Development Environment Setup

### Prerequisites

Before setting up the development environment, ensure you have the following:

#### Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| Mac | Apple Silicon (M-series). Intel is not supported. |
| macOS | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5 |
| Rosetta 2 | Required: `softwareupdate --install-rosetta --agree-to-license` |
| Disk Space | ~5 GB for the build tree |
| Build Time | ~20–60 minutes |

#### Software Dependencies

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies via Homebrew

brew install bison          # Must be >= 3.0 (system bison is 2.3)
brew install mingw-w64
brew install meson
brew install pkg-config
brew install flex
brew install git
brew install freetype
brew install gnutls
brew install molten-vk
brew install sdl2
```yaml

#### CrossOver Installation

- **CrossOver 26.2** specifically — the swapped modules must match the build's Wine 11.0 ABI
- A licensed CrossOver install from [codeweavers.com](https://www.codeweavers.com/crossover)

### Environment Configuration

Set up the following environment variables before building:

```bash

# Toolchain paths

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

---

## Project Structure and Architecture

### Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   └── generate-wiki.py          # Wiki documentation generator
│   └── workflows/
│       ├── build.yml                 # Wine CI build workflow
│       ├── nightly.yml               # Nightly build workflow
│       └── update-wiki.yml           # Wiki update workflow
├── docs/                             # Comprehensive documentation
│   ├── installation.md               # User installation guide
│   ├── graphics-performance.md       # Graphics backend guide
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── 00-EXECUTIVE-SUMMARY.md       # Research-phase summary
│   ├── 01-ace-anticheat-and-endfield.md  # ACE anti-cheat internals
│   ├── 02-dwproton-ace-patches.md    # dw-proton patch inventory
│   ├── 03-crossover-wine-architecture.md  # CrossOver Wine architecture
│   ├── 04-building-crossover-wine.md # Build from source guide
│   ├── 05-swapping-into-crossover.md # Swapping into CrossOver
│   ├── 06-graphics-and-gptk.md       # Graphics backends
│   ├── 07-rosetta-and-windows-spoofing.md  # Rosetta detection surface
│   ├── 08-risks-unknowns-open-questions.md  # Risk register
│   ├── 09-implementation-roadmap.md  # Implementation roadmap
│       ├── 10-milestone-1-results.md # Failure signature capture
│       ├── 11-linux-vs-macos-comparison.md  # Platform comparison
│       ├── 12-stage1-protector-fault.md    # Protector fault analysis
│       ├── 13-working-solution.md    # The working solution
│       └── 14-performance-on-16gb-macs.md  # Performance measurements
├── patches/
│   ├── stage1-macos/                 # Our Rosetta signal fixes
│   │   └── signal_x86_64.c           # NOP-skip + privileged-instruction fix
│   └── stage2-dwproton/              # dw-proton patch set
│       ├── misc/                     # int3 hack, NtDelayExecution QPC
│       └── em-backports/             # ntoskrnl.exe implementations
├── scripts/
│   ├── build-wine.sh                 # Build the patched Wine
│   ├── swap-into-crossover.sh        # Deploy into CrossOver
│   ├── create-bottle.sh              # Create the game bottle
│   ├── launch-endfield.sh            # Launch the game
│   └── 01-capture-failure.sh         # Capture failure logs
├── patcher-app/
│   └── README.md                     # FineWine Patcher.app (SwiftPM)
├── docs/                             # Additional documentation
├── LICENSE                           # MIT (scripts/docs), LGPL (patches)
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # Project README
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                     User's Mac (Apple Silicon)               │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐    ┌──────────────────────────────┐  │
│  │ CrossOver_Endfield │  │ Gryphline Launcher (CEF)    │  │
│  │ Patch.app         │    │                              │  │
│  │                   │    │                              │  │
│  │ ┌───────────────┐ │    │ ┌──────────────────────────┐ │  │
│  │ │ Patched Wine  │ │    │ │ Endfield.exe (Unity)     │ │  │
│  │ │ (x86_64)      │ │    │ │   └─ EndfieldBase.dll    │ │  │
│  │ │               │ │    │ │     (VMProtect/tpshell)  │ │  │
│  │ │ • ntdll.so    │ │    │ └──────────────────────────┘ │  │
│  │ │   (Rosetta    │ │    │                              │ │  │
│  │ │    fixes)     │ │    │ ACE Anti-Cheat:             │ │  │
│  │ │               │ │    │ • ACE-Base64.dll           │ │  │
│  │ │ • kernel32.dll│ │    │ • ACE-Service64.exe       │ │  │
│  │ │   (int3 hack) │ │    │ • ACE-BASE.sys (driver)   │ │  │
│  │ │               │ │    │                              │ │  │
│  │ │ • ntoskrnl.exe│ │    │ Graphics:                   │ │  │
│  │ │   (em-backports)│ │  │ • DirectX 11 → D3DMetal   │ │  │
│  │ └───────────────┘ │    │   → Metal                  │ │  │
│  │        │           │    │                              │ │  │
│  │        ▼ Rosetta 2 │    │                              │ │  │
│  │  ┌───────────────┐ │    │                              │ │  │
│  │ │ arm64 Runtime │ │    │                              │ │  │
│  │ └───────────────┘ │    │                              │ │  │
│  └──────────────────┘    └──────────────────────────────┘  │
│                          │                                 │
│                          ▼                                 │
│              ┌──────────────────────┐                      │
│              │   Apple Metal (GPU)  │                      │
│              └──────────────────────┘                      │
└─────────────────────────────────────────────────────────────┘
```text

### Key Components

#### 1. Patched Wine Modules (3 swapped modules)

| Module | Path | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta signal fixes (`0F 1F` NOP-skip, privileged-instruction fix) + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 stub spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 `ntoskrnl.exe` em-backports for ACE |

#### 2. The Two Rosetta Signal Fixes

Both are in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, `TRAP_x86_PRIVINFLT` case):

1. **NOP-skip:** VMProtect emits multi-byte `0F 1F` NOPs; Rosetta raises illegal-instruction faults on them. The fix decodes the NOP length and skips it.
2. **Privileged instruction:** ACE's driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this is `#GP` → `EXCEPTION_PRIV_INSTRUCTION`; under Rosetta it arrives as invalid-opcode → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix delivers `EXCEPTION_PRIV_INSTRUCTION` on the Rosetta path.

#### 3. Patch Set (8 files, ~394 lines)

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW** (stage1-macos) | `0F 1F` NOP-skip + privileged-instruction fix |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC |
| `dlls/ntoskrnl.exe/ntoskrnl.c` | dw-proton | `create_process_object` fix + em-backports |
| `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | dw-proton | Export definitions |
| `dlls/ntoskrnl.exe/_private.h` | dw-proton | Private declarations |
| `dlls/ntoskrnl.exe/sync.c` | dw-proton | Synchronization backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

---

## Coding Standards and Guidelines

### Language Standards

#### C Code (Wine Patches)

All patches target C code within the Wine codebase. Follow these conventions:

```c
// Use Wine's existing coding style — K&R braces, 4-space indent
// Example: signal_x86_64.c patch
static BOOL handle_cet_nop(void *addr)
{
    // ... existing CET NOP handling ...
    
    // ADD: 0F 1F multi-byte NOP case
    case 0x1F:
    {
        unsigned char modrm = *(unsigned char *)(rip + 1);
        // Decode multi-byte NOP length
        // ... skip past the NOP ...
        return TRUE;
    }
}
```python

**Guidelines:**
- Match the surrounding Wine code style exactly (K&R braces, 4-space indentation)
- Use `#ifdef __x86_64__` guards for x86_64-specific code
- Conform to Wine's naming conventions (`wine_*`, `Nt*`, `Zw*` prefixes)
- All new patches must apply cleanly to CrossOver 26.2's Wine 11.0 source

#### Shell Script Standards

Build and deployment scripts follow POSIX shell conventions:

```bash

# !/usr/bin/env bash

set -euo pipefail

# Use functions for reusable logic

build_wine() {
    local build_type="$1"
    local build_dir="$BUILDROOT/${build_type}"
    
    mkdir -p "$build_dir" && cd "$build_dir"
    
    CC=clang CXX=clang++ \
    CROSSCFLAGS="-g -O2" \
    CFLAGS="-g -O2 -Wno-implicit-function-declaration" \
    LDFLAGS="-Wl,-headerpad_max_install_names" \
    "$SRC_DIR"/configure --enable-win64 --with-vulkan --disable-tests \
        --without-alsa --without-capi --without-dbus \
        --without-inotify --without-oss \
        --without-pulse --without-udev --without-usb \
        --without-v4l2 --without-gsm \
        --without-quicktime --without-x
    
    make -j"$(sysctl -n hw.ncpu)"
}
```python

**Guidelines:**
- Always use `#!/usr/bin/env bash` shebang
- Use `set -euo pipefail` for strict error handling
- Quote all variable expansions
- Use descriptive, snake_case function names
- Provide help text via `--help` flag where appropriate

#### Python Standards

The wiki generator script uses Python 3:

```python

# !/usr/bin/env python3

"""
generate-wiki.py — Generate project wiki documentation from docs/ directory.
"""

import argparse
import os
import re
from pathlib import Path
from typing import List, Dict, Tuple

def parse_markdown_front_matter(content: str) -> Dict[str, str]:
    """Parse YAML front matter from markdown content."""
    if not content.startswith('---'):
        return {}
    
    end = content.find('---', 3)
    if end == -1:
        return {}
    
    front_matter = content[3:end].strip()
    result = {}
    for line in front_matter.split('\n'):
        if ':' in line:
            key, value = line.split(':', 1)
            result[key.strip()] = value.strip()
    return result

def generate_wiki_page(docs_dir: Path, output_dir: Path) -> None:
    """Generate a wiki page from documentation source."""
    for doc_file in docs_dir.glob('*.md'):
        if doc_file.name == 'README.md':
            continue
        
        content = doc_file.read_text(encoding='utf-8')
        front_matter = parse_markdown_front_matter(content)
        
# Process content for wiki format

        wiki_content = convert_to_wiki_format(content)
        
        output_file = output_dir / doc_file.name
        output_file.write_text(wiki_content, encoding='utf-8')

def main() -> None:
    parser = argparse.ArgumentParser(
        description='Generate wiki documentation for Endfield_FineWine'
    )
    parser.add_argument(
        '--docs-dir',
        type=Path,
        default=Path('docs'),
        help='Source documentation directory'
    )
    parser.add_argument(
        '--output-dir',
        type=Path,
        default=Path('wiki'),
        help='Output wiki directory'
    )
    args = parser.parse_args()
    
    generate

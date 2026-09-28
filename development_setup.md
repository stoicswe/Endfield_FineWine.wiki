# Endfield_FineWine Development Documentation

## Project Overview

**Endfield_FineWine** is a compatibility layer project that enables running *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patches, scripts, and documentation to build and deploy a working setup that passes the game's VMProtect/TenProtect anti-tamper and ACE anti-cheat systems, rendering through Apple's D3DMetal.

**Status (2026-09-23): ✅ Working** - Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable with memory limitations).

**Key Achievements:**
- ✅ VMProtect/TenProtect "tpshell" protector bypass
- ✅ ACE anti-cheat fully passes
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple D3DMetal to login screen
- ✅ Two novel Rosetta 2 bug fixes discovered and fixed

---

## 1. Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Hardware** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Command line tools |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon `/opt/homebrew` |
| **Disk Space** | ~5 GB for build tree | Build takes ~10-60 min |
| **The Game** | Licensed Arknights: Endfield | Install via Gryphline launcher |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```python

### Directory Structure

```python
Endfield_FineWine/
├── .github/
│   └── workflows/          # CI/CD pipelines
├── docs/                   # Documentation (this repo)
├── patches/                # Wine patches (LGPL-2.1-or-later)
├── scripts/                # Build/deploy/launch scripts
├── patcher-app/            # FineWine Patcher.app (SwiftPM)
├── LICENSE                 # MIT for scripts/docs, LGPL for patches
├── CONTRIBUTING.md         # Contribution guidelines
└── README.md               # User-facing quick start
```bash

### Initial Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig freetype gnutls molten-vk sdl2

# Install Rosetta 2 if not already installed

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver is installed and version 26.3

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```text

---

## 2. Coding Standards and Guidelines

### General Principles

1. **Readability First** - Code should be self-documenting with clear variable names and logical flow
2. **Minimal Changes** - Only modify what's necessary; prefer surgical patches over broad changes
3. **Auditability** - All modifications should be traceable and understandable
4. **Safety** - Never compromise code-signing or system integrity

### Python Style Guidelines (for `.github/scripts/`)

```python

# Example: generate-release-notes.py

"""
Generate release notes for Endfield_FineWine patches.

Follows Google-style docstrings with type hints.
"""

from typing import List, Dict

def parse_changelog(changelog_path: str) -> List[Dict[str, str]]:
    """Parse the changelog file and return structured release data."""
    releases = []

# ... implementation

    return releases

def format_release_notes(releases: List[Dict[str, str]]) -> str:
    """Format release data into markdown release notes."""

# ... implementation

    return notes

def main() -> None:
    """Entry point for the script."""
    changelog = "CHANGELOG.md"
    notes = format_release_notes(parse_changelog(changelog))
    print(notes)

if __name__ == "__main__":
    main()
```python

### Shell Script Guidelines

1. **Error Handling** - Use `set -euo pipefail` for strict error handling
2. **Shebang** - Use `#!/usr/bin/env arch -x86_64 bash` for x86_64 builds under Rosetta
3. **Comments** - Explain *why* not just *what*
4. **Idempotency** - Scripts should be safe to run multiple times

```bash

# !/usr/bin/env arch -x86_64 bash

set -euo pipefail

# build-wine.sh - Build patched Wine from CrossOver source

# Verify we're on Apple Silicon

if [[ $(uname -m) != "arm64" ]]; then
    echo "Error: This script requires Apple Silicon Mac"
    exit 1
fi

# ... build steps

```text

### Documentation Standards

- Use markdown with clear heading hierarchy (H1-H6)
- Include code examples with syntax highlighting
- Add confidence tags `[confidence: high/medium/low]` on claims
- Mark verifier cautions with `⚠️ VERIFIER CAUTION`
- Reference related documents with cross-links

---

## 3. Project Structure and Architecture

### High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    Armor["Protector Armor (VMProtect / TenProtect)"]
    ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    RosettaFix1["Rosetta Fix 1: 0F 1F NOP-skip"]
    RosettaFix2["Rosetta Fix 2: Privileged instr → PRIV_INSTRUCTION"]
    Spoof["kernel32.dll int3 dispatcher spoof"]
    Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    QPC["ntdll.so NtDelayExecution QPC timing"]
    D3DMetal["Apple D3DMetal (DirectX → Metal)"]
    Metal["Apple Silicon GPU (Metal 3 / 4)"]
    
    Game --> Armor
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1
    RosettaFix1 --> ACE
    ACE -->|mov cr3 privileged probe| RosettaFix2
    Armor -->|KiUser*Dispatcher hooking| Spoof
    ACE -->|Kernel routines| Ntoskrnl
    ACE -->|Timing checks| QPC
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 mode| D3DMetal
    D3DMetal --> Metal
```html

### Core Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | `patches/stage1-macos/` | Rosetta 2 signal handling fixes (2 bugs) |
| `dlls/kernel32/module.c` | `patches/stage2-dwproton/` | int3 `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | `patches/stage2-dwproton/` | `NtDelayExecution` QPC timing |
| `dlls/ntoskrnl.exe/` | `patches/stage2-dwproton/` | 17 `ntoskrnl.exe` em-backports |
| `scripts/build-wine.sh` | `scripts/` | Build patched Wine from source |
| `scripts/swap-into-crossover.sh` | `scripts/` | Deploy patched modules into CrossOver |
| `scripts/create-bottle.sh` | `scripts/` | Create game bottle with D3DMetal settings |
| `scripts/launch-endfield.sh` | `scripts/` | Launch game with correct graphics args |

### Patch Set Overview

The project applies **8 patches** across **5 files** to CrossOver 26.3's Wine 11.0:

| File | Origin | Lines | Purpose |
|------|--------|-------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW** (stage1-macos) | ~200 | Two Rosetta 2 bug fixes: 0F 1F NOP-skip + privileged instruction fix |
| `dlls/kernel32/module.c` | dw-proton | ~50 | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | ~30 | `NtDelayExecution` relative-wait via QPC |
| `dlls/ntoskrnl.exe/ntoskrnl.c` | dw-proton | ~80 | `create_process_object` fix + em-backports |
| `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | dw-proton | ~20 | Export definitions |
| `dlls/win32u/vulkan.c` | build fix | ~10 | `SONAME_LIBVULKAN` fallback |
| `dlls/ntoskrnl.exe/.spec/_private.h` | dw-proton | ~15 | Private type definitions |
| `dlls/ntoskrnl.exe/sync.c` | dw-proton | ~15 | Synchronization stubs |

**Total: ~394 lines across 8 files**

### Module Swap Architecture

Rather than rebuilding the entire CrossOver app, the project:

1. **Builds a minimal 64-bit-only Wine** from CrossOver source
2. **Swaps only 3 core modules** into a copy of CrossOver.app:
  - `ntdll.so` - Rosetta fixes + QPC timing
  - `kernel32.dll` - int3 dispatcher spoof
  - `ntoskrnl.exe` - 17 kernel backports
3. **Preserves** all other CrossOver components (D3DMetal, fonts, TLS, etc.)
4. **Bakes `@loader_path/../../../lib64` rpath** into `ntdll.so` for `cxcompatdb.so` loading

---

## 4. CI/CD Pipeline

### GitHub Actions Workflows

The project has **3 CI/CD workflows** defined in `.github/workflows/`:

1. **`build.yml`** - Build patched Wine from source
2. **`nightly.yml`** - Nightly builds and testing
3. **`update-wiki.yml`** - Generate wiki documentation

### `build.yml` Workflow

```yaml
name: Build Patched Wine

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-wine:
    runs-on: macos-latest
    timeout-minutes: 120
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          
      - name: Install dependencies
        run: |
          brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
          brew install freetype gnutls molten-vk sdl2
          
      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
          
      - name: Swap into CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
          
      - name: Verify installation
        run: |

# Check that the patched app launches

          /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
          
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: crossover-patched
          path: /Applications/CrossOver_Endfield_Patch.app
```yaml

### `nightly.yml` Workflow

```yaml
name: Nightly Build and Test

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    timeout-minutes: 180
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        
      - name: Build and deploy
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
          
      - name: Capture launch log
        run: |
          CX_LOG="/tmp/nightly-cxlog.txt" \
          ./scripts/launch-endfield.sh \
            DEBUG=light > /tmp/nightly-launch.log 2>&1 || true
          
      - name: Upload logs
        uses: actions/upload-artifact@v4
        with:
          name: nightly-logs
          path: /tmp/nightly-*.log
```yaml

### `update-wiki.yml` Workflow

```yaml
name: Update Wiki Documentation

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  generate-wiki:
    runs-on: macos-latest
    timeout-minutes: 60
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        
      - name: Generate wiki pages
        run: |
          python3 .github/scripts/generate-wiki.py
          
      - name: Generate release notes
        run: |
          python3 .github/scripts/generate-release-notes.py
          
      - name: Commit wiki updates
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add docs/
          git commit -m "Update wiki documentation [skip ci]"
          git push
```yaml

### CI/CD Status Badges

The README includes these badges:

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/

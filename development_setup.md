# Endfield_FineWine — Development Documentation

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay.

> **Status (2026-09-23):** ✅ Working. Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## Table of Contents

1. [Overview](#overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build Process](#build-process)
6. [Release Process](#release-process)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Code Review Procedures](#code-review-procedures)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Debugging & Troubleshooting](#debugging--troubleshooting)
11. [Development Tools & Links](#development-tools--links)
12. [License](#license)

---

## Overview

Endfield_FineWine provides a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### Scope & Ethics

- Own the game; this is compatibility work (same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention.
- Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### What This Is

| Component | Description |
|---|---|
| **Patches** (`patches/`) | Modifications to Wine — **LGPL-2.1-or-later** (Wine's license) |
| **Scripts** (`scripts/`) | Build, swap, bottle creation, launch, capture — **MIT** |
| **Documentation** (`docs/`) | User guides and engineering write-up — **MIT** |
| **Patcher App** (`patcher-app/`) | GUI for the module swap + re-seal — **MIT** |

---

## Development Environment Setup

### Hardware Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro (12-core, 24 GB) |
| **macOS** | 15 (Sequoia) | 27.0 / 26.5 |
| **Disk** | ~5 GB for build tree | 10+ GB |
| **Build Time** | ~1.5–2.5 h (3-vCPU CI) | ~10 min (10-core M4) |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling. Expect ~90 °C thermals and fully maxed CPU on any Mac; performance is CPU + RAM bound, not GPU.

### Software Dependencies

```bash

# Rosetta 2 (required — patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison flex mingw-w64 meson pkg-config
```bash

| Dependency | Purpose |
|---|---|
| **CrossOver** | **26.3** specifically (swapped modules must match Wine 11.0 ABI) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | bison, mingw-w64, meson, pkg-config, etc. |
| **Rosetta 2** | Required for x86_64 Wine binaries |

### Verify Your Environment

```bash

# CrossOver + Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Wine binary architecture (decides int3 hack relevance)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```bash

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

---

## Project Structure & Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine CI builds
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki generation
├── patches/
│   ├── stage1-macos/                 # Our Rosetta 2 fixes (LGPL)
│   └── stage2-dwproton/              # dw-proton ACE patches (LGPL)
├── scripts/
│   ├── build-wine.sh                 # Build patched Wine (deps → fetch → patch → configure → build)
│   ├── swap-into-crossover.sh        # Deploy into CrossOver + re-seal
│   ├── create-bottle.sh              # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Launch helper with debug logging
│   └── 01-capture-failure.sh         # Failure log capture helper
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift       # Patch engine
│   │   ├── ModChain.swift            # Mod chain support
│   │   └── ContentView.swift         # UI
│   └── Tests/FineWinePatcherTests/
├── docs/                             # User guides & engineering write-up
│   ├── installation.md               # Full install guide
│   ├── graphics-performance.md       # Graphics backends & GPTK4
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── technical.md                  # Technical architecture deep dive
│   └── 14-performance-on-16gb-macs.md # 16 GB Mac measurements
├── mod-injection/                    # Modding research (XXMI/EFMI)
└── README.md
```html

### Core Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 mode| D3DMetal["Apple D3DMetal (DirectX -> Metal)"]
    D3DMetal --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### The Three Patched Modules

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Coding Standards & Guidelines

### General Conventions

- **Confidence tagging:** `[confidence: high/medium/low]` on claims where it matters.
- **⚠️ VERIFIER CAUTION:** marks places where adversarial fact-checking downgraded, corrected, or refuted findings.
- **⚠️ macOS unknown:** marks claims where all primary evidence is Linux/Proton and macOS behavior is inferred.
- **⚠️ Superseded:** marks historical documents whose claims are outdated.

### Shell Script Guidelines (`scripts/`)

```bash

# !/usr/bin/env bash

#

# build-wine.sh — Build the patched CrossOver Wine

#

# Usage: ./scripts/build-wine.sh [all|deps|fetch|apply|configure|build]

#

# Exit codes:

# 0  Success

# 1  General error

# 2  Missing dependency

# 3  Patch application failed

#

set -euo pipefail

# --- Configuration ---

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"
readonly BUILD_DIR="${REPO_ROOT}/build"
readonly WINE_SRC="${BUILD_DIR}/wine-src"

# --- Logging helpers ---

log_info()  { echo "[INFO]  $(date '+%Y-%m-%d %H:%M:%S') $*"; }
log_error() { echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2; }
log_step()  { echo ">>> $*"; }

# --- Dependency check ---

check_dependencies() {
    local missing=()
    for dep in bison flex mingw-w64 meson pkg-config git; do
        if ! command -v "$dep" >/dev/null 2>&1; then
            missing+=("$dep")
        fi
    done

    if [[ ${#missing[@]} -gt 0 ]]; then
        log_error "Missing dependencies: ${missing[*]}"
        log_info "Install with: brew install ${missing[*]}"
        exit 2
    fi

# bison must be >= 3.0 and ahead of macOS system bison (2.3)

    if command -v bison >/dev/null 2>&1; then
        local bison_version
        bison_version=$(bison --version | head -n1 | awk '{print $3}')
        if [[ "$(printf '%s\n' "$bison_version" "3.0" | sort -V | head -n1)" != "3.0" ]]; then
            log_error "bison version $bison_version is too old (need >= 3.0)"
            exit 2
        fi
    fi
}

# --- Main ---

main() {
    local stage="${1:-all}"

    check_dependencies

    case "$stage" in
        all)
            build_all
            ;;
        deps)
            log_step "Installing Homebrew dependencies..."
            brew install bison flex mingw-w64 meson pkg-config
            ;;
        fetch)
            log_step "Downloading CrossOver 26.3 Wine source..."
            fetch_wine_source
            ;;
        apply)
            log_step "Applying patches..."
            apply_patches
            ;;
        configure)
            log_step "Configuring build..."
            configure_wine
            ;;
        build)
            log_step "Building Wine..."
            build_wine
            ;;
        *)
            log_error "Unknown stage: $stage"
            echo "Usage: $0 [all|deps|fetch|apply|configure|build]"
            exit 1
            ;;
    esac
}

main "$@"
```python

**Key conventions:**
- `set -euo pipefail` for strict error handling
- `readonly` for configuration constants
- Named functions with single responsibilities
- Exit codes documented in header
- Logging helpers with timestamps
- No unquoted variables

### Python Script Guidelines (`.github/scripts/`)

```python

# !/usr/bin/env python3

"""
generate-wiki.py — Generate the Endfield_FineWine wiki documentation.

This script reads the docs/ directory and generates a consolidated wiki
index, keeping the per-document structure intact.

Usage:
    .github/scripts/generate-wiki.py [--output OUTPUT_DIR]
"""

from __future__ import annotations

import argparse
import re
import shutil
import sys
from dataclasses import dataclass, field
from pathlib import Path
from typing import Dict, List, Optional

@dataclass
class DocEntry:
    """Represents a single documentation entry."""

    title: str
    path: str
    description: str = ""
    category: str = "misc"
    status: str = "unknown"

    def to_markdown(self) -> str:
        """Render this entry as a markdown table row."""
        return f"| [{self.title}]({self.path}) | {self.description} |"

@dataclass
class WikiGenerator:
    """Generates the wiki documentation from the docs directory."""

    docs_dir: Path
    output_dir: Path
    entries: List[DocEntry] = field(default_factory=list)

    def discover_docs(self) -> None:
        """Scan the docs directory for markdown files."""
        for md_file in sorted(self.docs_dir.glob("*.md")):
            if md_file.name in ("README.md", "references.md"):
                continue

            entry = self._parse_document(md_file)
            self.entries.append(entry)

    def _parse_document(self, path: Path) -> DocEntry:
        """Extract title and description from a markdown document."""
        content = path.read_text(encoding="utf-8")
        lines = content.splitlines()

# Extract title from H1

        title = "Untitled"
        for line in lines:
            if line.startswith("# "):
                title = line[2:].strip()
                break

# Extract description from first paragraph

        description = ""
        for line in lines[1:]:
            if line.startswith("#"):
                break
            if line.strip() and not line.startswith(">"):
                description = line.strip()
                break

        return DocEntry(title=title, path=f"docs/{path.name}", description=description)

    def generate(self) -> Path:
        """Generate the wiki index and write to output directory."""
        self.output_dir.mkdir(parents=True, exist_ok=True)

        output = self.output_dir / "WIKI_INDEX.md"
        output.write_text(self._render_wiki(), encoding="utf-8")

# Copy all source documents into the wiki

        for entry in self.entries:
            src = self.docs_dir / entry.path
            dst = self.output_dir / entry.path
            dst.parent.mkdir(parents=True, exist_ok=True)
            shutil.copy2(src, dst)

        return output

    def _render_wiki(self) -> str:
        """Render the complete wiki markdown."""
        lines = [
            "#

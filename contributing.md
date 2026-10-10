# Endfield_FineWine — Development Documentation

**Arknights: Endfield** runs on Apple Silicon macOS through a custom-patched CrossOver Wine. This document provides comprehensive guidance for developers contributing to the project, including environment setup, architecture, build/release processes, CI/CD, and contribution guidelines.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build Process](#build-process)
6. [Release Process](#release-process)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Testing](#testing)
9. [Debugging & Troubleshooting](#debugging--troubleshooting)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Code Review Procedures](#code-review-procedures)
12. [Development Tools & Resources](#development-tools--resources)

---

## Project Overview

| Attribute | Value |
|---|---|
| **Name** | Endfield_FineWine |
| **Description** | Compatibility patches for CrossOver Wine to run Arknights: Endfield on Apple Silicon macOS |
| **Repository** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases** | [github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Has Tests** | ❌ No automated test suite |
| **Has CI/CD** | ✅ Yes (GitHub Actions) |
| **Primary Language** | Python (build/release scripts) |
| **Target Platform** | Apple Silicon (M-series) macOS 15+ |

### What This Project Is

Endfield_FineWine is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### Scope & Ethics

- Own the game; this is compatibility work (same category as Valve's Proton on Linux)
- No in-game advantage, no modified game logic, no DRM circumvention
- Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE))
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Initial Setup

```bash

# 1. Install Rosetta 2 (required for x86_64 Wine binaries)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies

brew install bison flex mingw-w64 meson pkg-config git
```bash

### Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Verifying Your Environment

```bash

# Confirm CrossOver version matches build target

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Confirm Wine architecture (must be x86_64 for the int3 hack to compile)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Confirm macOS and hardware

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string

# Verify Rosetta 2 is installed

ls /usr/libexec/oah > /dev/null && echo "Rosetta 2 installed"
```html

### Bottleneck Awareness

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling. Sustained CPU translation generates intense, continuous heat, causing severe thermal-throttling into heavy stuttering, freezes, and stalls. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/                    # CI/CD pipeline definitions
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                             # User guides and engineering write-up
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── 14-performance-on-16gb-macs.md
│   └── [project-history/...]
├── mod-injection/                    # Modding research (XXMI/EFMI)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── README.md
│   ├── stage1-macos/                 # Our Rosetta fixes
│   └── stage2-dwproton/              # dw-proton port
├── project-information/              # Research-phase archive
│   ├── README.md
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   └── references.md
├── scripts/                          # Build, deploy, bottle, launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── 01-capture-failure.sh
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
│   ├── README.md
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ModChain.swift
│   │       └── ContentView.swift
│   └── Tests/
│       └── FineWinePatcherTests/
├── LICENSE
└── README.md
```html

### Core Architecture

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

### The Three Patched Modules

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Coding Standards & Guidelines

### Python Script Conventions (`.github/scripts/`)

The project's Python scripts follow these conventions:

```python

# !/usr/bin/env python3

"""Module docstring: clear description of purpose."""

from __future__ import annotations

import argparse
import logging
import os
import shutil
import subprocess
import sys
from pathlib import Path

# ---------------------------------------------------------------------------

# Constants

# ---------------------------------------------------------------------------

PROJECT_ROOT = Path(__file__).resolve().parent.parent
SCRIPTS_DIR = PROJECT_ROOT / "scripts"
LOG_LEVEL = os.getenv("DEBUG", "0") == "1" and logging.DEBUG or logging.INFO

# ---------------------------------------------------------------------------

# Helper functions

# ---------------------------------------------------------------------------

def log(message: str, level: int = logging.INFO) -> None:
    """Log a message with timestamp and script name."""
    logger = logging.getLogger(__name__)
    logger.log(level, message)

def run_command(command: list[str], check: bool = True) -> subprocess.CompletedProcess:
    """Execute a command and log its output."""
    log(f"Running: {' '.join(command)}")
    result = subprocess.run(
        command,
        capture_output=True,
        text=True,
        check=check,
    )
    if result.stdout:
        log(result.stdout.strip(), logging.DEBUG)
    if result.stderr:
        log(result.stderr.strip(), logging.ERROR)
    return result

# ---------------------------------------------------------------------------

# Main entry point

# ---------------------------------------------------------------------------

def main() -> int:
    parser = argparse.ArgumentParser(description="Endfield_FineWine build script")
    parser.add_argument("stage", choices=["deps", "fetch", "apply", "configure", "build"])
    args = parser.parse_args()
    return handle_stage(args.stage)

if __name__ == "__main__":
    sys.exit(main())
```python

### Swift Conventions (`patcher-app/`)

The GUI follows these conventions:

```swift
import Foundation
import SwiftUI

/// Error types for the patcher engine.
enum PatchError: LocalizedError {
    case bottleNotFound(String)
    case backendNotSupported(String)
    case fileNotFound(URL)
    case signatureFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .bottleNotFound(let name):
            return "Bottle '\(name)' not found."
        case .backendNotSupported(let backend):
            return "Backend '\(backend)' is not supported."
        case .fileNotFound(let url):
            return "File not found: \(url.path)"
        case .signatureFailed(let reason):
            return "Code signing failed: \(reason)"
        }
    }
}

/// Plan for the mod chain application.
struct ChainPlan {
    let bottle: URL
    let backend: ChainBackend
    let importerDir: URL
    let d3dxIni: URL
    let mode: Mode
    let targetPathInBottle: String
    let sourceFile: URL
}
```javascript

### Documentation Conventions

All documentation pages follow these conventions:

- **Confidence** is tagged inline as `[confidence: high/medium/low]` on claims where it matters
- **⚠️ VERIFIER CAUTION** marks places where the adversarial fact-check downgraded, corrected, or refuted the original research finding
- **macOS-specific unknowns** are called out explicitly, because nearly all primary evidence is from **Linux/Proton**
- Docs numbered `00`–`09` were written during the research/planning phase; `10`–`14` track implementation results

### Code Style

| Aspect | Guideline |
|---|---|
| **Indentation** | 4 spaces (Python), 4 spaces (Swift) |
| **Line length** | ≤ 100 characters |
| **Naming** | `snake_case` for Python functions/variables; `camelCase` for Swift |
| **Comments** | Explain *why*, not *what*; mark unverified claims with `⚠️` |
| **Error handling** | Fail fast with actionable messages; never silently ignore errors |
| **Logging** | Use structured logging with appropriate levels (DEBUG/INFO/WARN/ERROR) |

---

## Build Process

### Prerequisites

```bash

# Ensure all dependencies are installed

brew install bison flex mingw-w64 meson pkg-config git
xcode-select --install

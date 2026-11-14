# Endfield_FineWine — Development Documentation

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. It provides Wine patches, build/deploy scripts, a GUI patcher application, and CI/CD automation to bring the game's VMProtect/TenProtect protector, ACE anti-cheat, and DirectX rendering pipeline to macOS.

> **Scope & ethics:** This project provides compatibility patches only. It does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. Users must bring their own licensed copies. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.

---

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Project Structure and Architecture](#project-structure-and-architecture)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Build Process](#build-process)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#ci-cd-pipeline)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Release Process](#release-process)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools and Links](#development-tools-and-links)

---

## Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` | Required for build toolchain |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon path: `/opt/homebrew` |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | Depends on CPU cores |

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Install Build Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Verify bison version (must be >= 3.0 and ahead of system bison 2.3)

which bison  # must NOT be /usr/bin/bison
bison --version
```html

### Environment Variables

The build scripts support several environment variables to control behavior:

| Variable | Purpose | Example |
|----------|---------|---------|
| `NO_UI=1` | Force plain log output instead of terminal dashboard | `NO_UI=1 ./scripts/build-wine.sh all` |
| `DEBUG=light` | Wine errors only during launch | `DEBUG=light ./scripts/launch-endfield.sh` |
| `DEBUG=1` | Full CrossOver log during launch | `DEBUG=1 ./scripts/launch-endfield.sh` |
| `METAL_HUD=1` | Enable Apple Metal Performance HUD overlay | `METAL_HUD=1 ./scripts/create-bottle.sh` |
| `MSYNC=0` | Disable MSync for a bottle | `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| `GPTK_DIR` | Path to GPTK redist for D3DMetal upgrade | `GPTK_DIR="/Volumes/.../redist/lib/external" ./scripts/swap-into-crossover.sh` |
| `SKIP_GPTK=1` | Skip GPTK step during re-patch | `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` |
| `UPDATE=1` | Re-apply settings to an existing bottle | `UPDATE=1 ./scripts/create-bottle.sh` |

---

## Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── patcher-app/
│   ├── scripts/
│   │   ├── verify-app-payload.py
│   │   ├── check-telemetry-privacy.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   ├── generate-release-notes.py
│   │   └── ...
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   └── ...
│   └── Tests/FineWinePatcherTests/
│       └── ModChainTests.swift
├── tests/
│   └── test-msync-waitall.py
├── .github/
│   ├── scripts/
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── validate-issue-version.py
│   │   ├── post-bluesky-thread.py
│   │   ├── announce-discord-release.py
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/
│   ├── x64/
│   │   ├── stage1-macos/          # Novel Rosetta 2 fixes
│   │   └── stage2-dwproton/       # dw-proton ACE patches
│   └── README.md
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── 01-capture-failure.sh
│   ├── notproton-register.sh
│   └── ...
├── docs/
│   ├── technical.md
│   ├── installation.md
│   ├── performance.md
│   ├── troubleshooting.md
│   └── ...
└── project-information/
    ├── 01-ace-anticheat-and-endfield.md
    ├── 02-dwproton-ace-patches.md
    ├── 13-working-solution.md
    └── ...
```text

### Technical Architecture

The project combines several layers to make Arknights: Endfield run on Apple Silicon:

1. **Rosetta 2 Signal Handling Fixes** (`dlls/ntdll/unix/signal_x86_64.c`)
  - Skip multi-byte `0F 1F` NOP faults emitted by VMProtect/TenProtect
  - Correctly classify privileged `mov cr3` instructions as `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

2. **Anti-Cheat Port** (from Linux dw-proton/Dawn Winery)
  - 17 `ntoskrnl.exe` kernel routine backports
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing loops in `ntdll.so`

3. **Surgical Module Swap**
   Only three Wine modules are swapped into CrossOver:
   | Module | Location | Responsibility |
   |--------|----------|----------------|
   | `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing |
   | `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Dispatcher int3 spoof |
   | `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | NT kernel backports |

4. **Graphics Pipeline**
  - DXMT (`-force-d3d11`) is the recommended backend (D3D11 → Metal)
  - D3DMetal (GPTK) is the alternative DirectX → Metal path
  - `LC_RPATH` (`@loader_path/../../../lib64`) is injected into `ntdll.so` so `cxcompatdb.so` can load `libgnutls.30.dylib`

---

## Coding Standards and Guidelines

### Python Scripts

Python scripts live in `patcher-app/scripts/` and `.github/scripts/`. Follow these conventions:

- Use Python 3
- Follow PEP 8 style guidelines
- Include docstrings for all public functions
- Use type hints where practical
- Handle errors gracefully with descriptive messages
- Scripts must work both interactively and in CI (detect piped output vs. TTY)

Example structure:

```python

# !/usr/bin/env python3

"""Verify the patched CrossOver app payload integrity."""

import sys
from pathlib import Path

def verify_payload(app_path: Path) -> bool:
    """Verify that all required patched modules are present."""
    required = [
        "lib/wine/x86_64-unix/ntdll.so",
        "lib/wine/x86_64-windows/kernel32.dll",
        "lib/wine/x86_64-windows/ntoskrnl.exe",
    ]
    missing = [m for m in required if not (app_path / m).exists()]
    if missing:
        print(f"Missing modules: {missing}", file=sys.stderr)
        return False
    return True

if __name__ == "__main__":
    sys.exit(0 if verify_payload(Path(sys.argv[1])) else 1)
```python

### Shell Scripts

Build and deploy scripts live in `scripts/`. Follow these conventions:

- Use `#!/usr/bin/env bash`
- Set `set -euo pipefail` where appropriate
- Provide clear usage messages with `--help`
- Support environment variable overrides
- Write full logs to `build/<step>.log`
- Render a live terminal dashboard when attached to a TTY; plain log when piped

### Swift (Patcher App)

The `FineWine Patcher.app` is built with SwiftPM/SwiftUI:

- Follow Swift API Design Guidelines
- Use `Result` types for error handling
- Keep UI and engine logic separated (`PatcherEngine.swift` vs `ContentView.swift`)
- Write unit tests in `Tests/FineWinePatcherTests/`
- Never bundle CrossOver DLLs in the app payload (licensing guardrail)

### Wine Patches (C)

Patches in `patches/x64/` modify Wine source:

- Follow Wine coding style
- Document the purpose of each patch in `patches/README.md`
- Keep patches minimal and focused
- Mark arch-specific code with `#ifdef __x86_64__` where applicable
- Include upstream references (dw-proton commits, WineHQ bugs)

### Documentation

- Use Markdown with proper heading hierarchy (`#`, `##`, `###`)
- Tag confidence levels inline: `[confidence: high/medium/low]`
- Use `⚠️ VERIFIER CAUTION` for corrected or refuted findings
- Include code blocks with language tags
- Link to related docs using relative paths

---

## Build Process

### One-Shot Build

```bash
./scripts/build-wine.sh all
```bash

This performs: deps → fetch → apply → configure → build.

### Step-by-Step Build

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine under arch -x86_64
./scripts/build-wine.sh build      # Compile with make -j
```bash

### Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `CrossOver.app`, swaps in the patched modules, adds the `LC_RPATH`, re-seals the bundle with an ad-hoc signature, verifies it, and places it at `/Applications/CrossOver_Endfield_Patch.app`.

### Create Bottle and Install Game

```bash
./scripts/create-bottle.sh
```bash

Creates the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync). Then install the Gryphline launcher into it via CrossOver's GUI.

### Build Output

- Build logs: `build/<step>.log`
- Build tree: `build/wine-build64`
- Patched app: `/Applications/CrossOver_Endfield_Patch.app`

---

## Testing Procedures

### Automated Tests

| Test | Location | Purpose |
|------|----------|---------|
| `test-msync-waitall.py` | `tests/` | Tests MSync wait-all behavior |
| `ModChainTests.swift` | `patcher-app/Tests/FineWinePatcherTests/` | 9 tests for mod chain apply/revert/idempotence |

### Run Swift Tests

```bash
cd patcher-app
swift test
```bash

### CI Testing

CI runs on GitHub Actions via `.github/workflows/build.yml` and `.github/workflows/nightly.yml`. Tests include:

- Wine build verification
- Patch application checks
- Patcher app unit tests
- Release notes generation

### Manual Testing

1. **Failure Capture:** Use `scripts/01-capture-failure.sh` to capture debug logs when the game fails to launch:

   ```bash
   ./scripts/01-capture-failure.sh
```bash

   This uses `CX_LOG` and `--wait-children` to capture CrossOver's wrapper log.

2. **Debug Logging Channels:**
   ```bash

# Full log with default channels

   CX_LOG="$OUTDIR/cxlog.txt" "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only requested channels

   "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

3. **Verify Patched App Signature:**
   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```python

4. **Verify Patched Modules Present:**
   ```bash
   ./scripts/notproton-register.sh
```python

---

## CI/CD Pipeline

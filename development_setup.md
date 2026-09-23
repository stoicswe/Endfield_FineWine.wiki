# Endfield_FineWine Development Documentation

## Overview

**Endfield_FineWine** is a compatibility layer that enables running *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the patches, scripts, and documentation necessary to build and deploy a working setup that passes the game's anti-cheat (ACE) and renders through Apple's D3DMetal.

> **Status (2026-09-23): ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0), M3/macOS 26.5, and base M4 with 16 GB (playable with memory management).

---

## 1. Development Environment Setup

### Prerequisites

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon Mac (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Version 26.2 licensed from CodeWeavers |
| **Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree |
| **Time** | Build takes ~20–60 minutes |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Verification

which bison                    # Must NOT be /usr/bin/bison (version 2.3)
which clang                    # Should be from cx-llvm
```text

### Directory Structure

```text
Endfield_FineWine/
├── docs/                    # This documentation
├── patches/                 # Wine patches (LGPL-2.1-or-later)
├── scripts/                 # Build/swap/bottle/launch scripts
├── .github/                 # CI/CD workflows
│   └── scripts/             # Wiki generation
├── LICENSE
└── README.md
```bash

### Initial Clone

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

---

## 2. Coding Standards and Guidelines

### General Principles

- **Readability over cleverness** — Code should be understandable to other developers
- **Consistent formatting** — Follow the existing code style in the repository
- **Clear comments** — Explain why, not just what
- **Minimal changes** — Only modify what's necessary for the fix

### Shell Script Guidelines

```bash

# !/usr/bin/env bash

set -euo pipefail

# Always use explicit paths for critical operations

APP="/Applications/CrossOver.app"

# Log with timestamps for debugging

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

# Fail fast on errors

trap 'log "ERROR on line $LINENO"; exit 1' ERR
```python

### Python Script Guidelines (`.github/scripts/generate-wiki.py`)

```python

# !/usr/bin/env python3

"""Generate wiki documentation from project files."""

import pathlib
import sys

def main() -> None:
    """Entry point for wiki generation."""
    root = pathlib.Path(__file__).resolve().parent.parent

# ... implementation

if __name__ == "__main__":
    main()
```text

### Documentation Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims
- **VERIFIER CAUTION** markers for adversarially fact-checked corrections
- **macOS-specific unknowns** called out explicitly
- Numbered docs `00`-`09` from research phase; `10`-`14` from implementation results

---

## 3. Project Structure and Architecture

### High-Level Architecture

```mermaid
graph TD
    A[Apple Silicon Mac] -->|Rosetta 2 translation| B[CrossOver Wine (x86_64)]
    B -->|Patched modules| C[Arknights: Endfield]
    C -->|DirectX 11| D[D3DMetal → Metal]
    C -->|ACE Anti-Cheat| E[ACE-BASE.sys (user-mode path)]
    
    style A fill:#f9f9f9,stroke:#333
    style B fill:#e3f2fd,stroke:#333
    style C fill:#fff3e0,stroke:#333
    style D fill:#e8f5e9,stroke:#333
    style E fill:#ffebee,stroke:#333
```css

### Core Components

| Component | Description |
|-----------|-------------|
| **Patched Wine** | x86_64 build under Rosetta 2 with 3 custom modules |
| **D3DMetal** | Apple's Direct3D 11/12 → Metal translator |
| **ACE Anti-Cheat** | Tencent's anti-cheat (TenProtect rebrand) |
| **VMProtect/TenProtect** | Protector that runs before ACE |
| **Gryphline Launcher** | CEF/Chromium-based game launcher |

### Patched Wine Modules

| Module | Purpose | Lines |
|--------|---------|-------|
| `ntdll.so` | Rosetta signal fixes + `NtDelayExecution` QPC timing | ~200 |
| `kernel32.dll` | int3 `KiUser*Dispatcher` spoof | ~50 |
| `ntoskrnl.exe` | 17 em-backports for ACE kernel calls | ~144 |

### Graphics Backend Flow

```json
Endfield.exe
    ↓ (forces DX11 via -force-d3d11)
    unityplayer.dll
    ↓
    D3DMetal (DX11 → Metal)
    ↓
    Metal API
    ↓
    GPU rendering
```json

---

## 4. Testing Procedures

**Note**: Project has `Has Tests: False` — no automated test suite exists. Manual testing is the primary validation method.

### Manual Testing Checklist

#### Stage 1: Build Validation

- [ ] `./scripts/build-wine.sh all` completes successfully
- [ ] All 24 patches apply cleanly
- [ ] Wine binaries produce correct version output

#### Stage 2: Deployment

- [ ] `./scripts/swap-into-crossover.sh` completes without errors
- [ ] Patched app verifies: `codesign --verify --deep --strict`
- [ ] No quarantine warnings on first launch

#### Stage 3: Bottle Creation

- [ ] `./scripts/create-bottle.sh` creates "Arknights Endfield" bottle
- [ ] Graphics backend set to D3DMetal
- [ ] DLSS and MSync enabled

#### Stage 4: Game Launch

- [ ] Launch via CrossOver_Endfield_Patch.app
- [ ] Select "Launch with DirectX 11" from dropdown
- [ ] Game reaches login screen

#### Stage 5: Gameplay

- [ ] In-game graphics settings confirmed (Very Low recommended for 16 GB Macs)
- [ ] Memory usage monitored (Avoid >6 GB swap)
- [ ] No white/blank screen issues

### Capturing Debug Logs

```bash

# Lightweight: only error channels

"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  > wine.log 2>&1

# Full log with CrossOver default channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+seh,+unwind" \
  --wait-children --cx-app "$TARGET"
```python

---

## 5. CI/CD Pipeline

**Has CI/CD: True** — The repository includes GitHub Actions for automated builds and wiki generation.

### Workflow Overview

```yaml

# .github/workflows/build.yml

name: Build Wine

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          brew install bison gnutls
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Verify build
        run: ./scripts/verify-wine.sh
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Nightly build
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
```yaml

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki

on:
  push:
    paths:
      - 'docs/**'
      - 'scripts/**'

jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: python3 .github/scripts/generate-wiki.py
      - name: Publish wiki
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./wiki
```bash

### CI/CD Checklist

- [ ] All workflows pass on push to main
- [ ] Nightly builds complete without errors
- [ ] Wiki generation succeeds
- [ ] Build artifacts verified
- [ ] Code-signing steps validated

---

## 6. Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the roadmap** — understand current milestone status
3. **Set up development environment** (see Section 1)
4. **Create a branch** for your changes

### Development Workflow

```bash

# 1. Create feature branch

git checkout -b feature/your-feature

# 2. Make changes following coding standards

# 3. Test locally

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# 4. Commit with descriptive message

git commit -m "feat: add descriptive message

- What changed
- Why it changes
- Any caveats"

# 5. Push and open PR

git push origin feature/your-feature
```text

### Pull Request Process

1. **Fill PR template** with:
  - Description of changes
  - Reason for changes
  - Testing performed
  - Screenshots (if UI changes)

2. **Address reviewer feedback** promptly
3. **Ensure CI passes** — all workflows green
4. **Squash and merge** after approval

### Branch Naming Conventions

- `feature/xxx` — New features
- `bugfix/xxx` — Bug fixes
- `docs/xxx` — Documentation updates
- `hotfix/xxx` — Critical production fixes

### Code of Conduct

- Be respectful and inclusive
- Assume good faith in discussions
- Focus on the problem, not the person
- Follow the project's communication channels

---

## 7. Debugging and Troubleshooting Tips

### Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver.app is damaged"** | Broken code signature | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"CrossOver_Endfield_Patch is damaged"** | Missing quarantine removal | `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` |
| **White/blank screen** | Game defaults to Vulkan/DX12 | Use "Launch with DirectX 11" or `-force-d3d11` |
| **Error 1114** | Overwriting graphics DLLs | Restore stock DLLs from CrossOver.app |
| **ACE "driver error 13"** | Patched modules not loading | Verify swap paths and launch patched app |
| **GRYPHLINK not listed** | Shortcuts not registered | `cxmenu --bottle "Arknights Endfield" --install` |
| **Memory pressure freeze** | Unified memory limit on 16 GB Macs | Quit other apps; lower texture quality |
| **High Resolution Mode white screen** | Known issue #2 | Leave High Resolution Mode off |

### Debug Logging Commands

```bash

# Lightweight error log

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# With CX_LOG set

CX_LOG=~/endfield-debug/cxlog.txt ./scripts/launch-endfield.sh
```bash

### Capturing Failure Logs Script

```bash

# !/usr/bin/env bash

# scripts/01-capture-failure.sh

set -euo pipefail

OUTDIR="$(cd "$(dirname "$0")/.." && pwd)/debug/$1"
mkdir -p "$OUTDIR"

CXBIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin"
TARGET="C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

# Full log with CrossOver default channels + requested channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll" \
  --wait-children --cx-app "$TARGET" > "$OUTDIR/wine-stdout.txt" 2>&1
```bash

### Investigation Hierarchy (from 08-risks-unknowns-open-questions.md)

1. **Observe real failure** on stock CrossOver (WINEDEBUG logs)
2. **Free user-space spoofs** (winecfg Windows version; HideWineExports)
3. **Linux baseline** (dw-proton on x86_64

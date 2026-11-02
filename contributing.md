# Endfield_FineWine — Development Documentation

> **Endfield_FineWine** patches CodeWeavers CrossOver Wine so that **Arknights: Endfield** runs on Apple Silicon macOS.  
> It provides compatibility edits for VMProtect/TenProtect, the ACE anti-cheat, and the D3DMetal/DXMT graphics pipeline — plus build, deploy, and tooling scripts.

**Project:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)  
**Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  
**Releases:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)  
**License:** GPL-3.0-or-later (tooling/scripts/docs); LGPL-2.1-or-later (Wine patches)

---

## 1. Development Environment Setup

### 1.1 Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is **not supported** |
| **RAM** | 16 GB minimum; 24 GB+ recommended | Unified memory is shared with the GPU |
| **Cooling** | Actively cooled (MacBook Pro, Mac Studio, Mac mini) | MacBook Air is off-limits (no active cooling) |

### 1.2 Software Requirements

| Component | Version | Installation |
|-----------|---------|--------------|
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **Git** | Latest | Via Xcode CLT or Homebrew |

### 1.3 Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

> Use your own fork URL if you intend to contribute via pull request.

### 1.4 Verify the Environment

```bash

# Check architecture

uname -m                      # should be arm64
sysctl -n machdep.cpu.brand_string

# Verify Rosetta 2

pgrep oahd                    # Rosetta daemon should be running

# Verify CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# should report 26.3

# Verify Homebrew tools

brew --version
xcode-select -p
```sql

---

## 2. Project Structure & Architecture

```text
Endfield_FineWine/
├── README.md                         # Quick start & user-facing overview
├── LICENSE                           # GPL-3.0-or-later (tooling)
├── CONTRIBUTING.md                   # Contribution guidelines
├── docs/                             # Engineering & user documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── performance.md
│   ├── technical.md
│   ├── troubleshooting.md
│   ├── notproton.md
│   └── project-information/          # Deep-dive research & implementation notes
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── 03-crossover-wine-architecture.md
│       ├── 04-building-crossover-wine.md
│       ├── 05-swapping-into-crossover.md
│       ├── 06-graphics-and-gptk.md
│       ├── 07-rosetta-and-windows-spoofing.md
│       ├── 08-risks-unknowns-open-questions.md
│       ├── 09-implementation-roadmap.md
│       ├── 10-milestone-1-results.md
│       ├── 11-linux-vs-macos-comparison.md
│       ├── 12-stage1-protector-fault.md
│       ├── 13-working-solution.md
│       ├── 14-ace-core-regression.md
│       ├── 14-performance-on-16gb-macs.md
│       ├── 15-launcher-qtwebengine-crash.md
│       ├── 16-launcher-black-margin.md
│       ├── 17-arm-logo-freeze.md
│       └── references.md
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── x64/stage1-macos/             # Rosetta 2 signal-handling fixes
│   └── x64/stage2-dwproton/          # dw-proton ACE backports
├── scripts/                          # Build, swap, bottle, launch, CI scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   ├── generate-release-notes.py
│   ├── generate-wiki.py
│   ├── announce-discord-release.py
│   ├── validate-issue-version.py
│   ├── post-bluesky-thread.py
│   └── update-issue-version-dropdowns.py
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   ├── Tests/
│   ├── build-app.sh
│   └── README.md
├── tests/                            # Test suite
│   └── test-msync-waitall.py
└── .github/
    ├── scripts/                      # Automation scripts
    │   ├── generate-wiki.py
    │   ├── announce-discord-release.py
    │   ├── validate-issue-version.py
    │   ├── post-bluesky-thread.py
    │   ├── update-issue-version-dropdowns.py
    │   └── generate-release-notes.py
    └── workflows/
        ├── build.yml                 # Wine CI build
        ├── nightly.yml               # Nightly builds
        └── update-wiki.yml           # Wiki documentation generation
```yaml

### 2.1 Architectural Overview

The project applies a **surgical module swap** into CrossOver:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

The build pipeline is:

1. **Build** patched Wine from CrossOver 26.3 source (`build-wine.sh`)
2. **Swap** patched modules into a copy of CrossOver (`swap-into-crossover.sh`)
3. **Re-seal** the bundle with an ad-hoc code signature
4. **Create** a Windows 11 64-bit bottle (`create-bottle.sh`)
5. **Install** the Gryphline launcher and game into the bottle

### 2.2 Key Design Decisions

- **64-bit-only Wine build:** Endfield is 64-bit only, so `win32on64` and the custom CrossOver clang are not required.
- **Minimal dependency set:** Only 3 core Wine modules are swapped; CrossOver provides graphics, audio, fonts, and TLS.
- **`LC_RPATH` injection:** `@loader_path/../../../lib64` is baked into `ntdll.so` so `cxcompatdb.so` can load `libgnutls.30.dylib` and initialize D3DMetal.
- **Bundle identifier isolation:** Patched app uses `com.codeweavers.CrossOvEF` so bottle launchers route to the patched copy, not stock CrossOver.

---

## 3. Coding Standards & Guidelines

### 3.1 Shell Scripts (`scripts/`, `.github/scripts/`)

- Use `#!/usr/bin/env bash` or `#!/bin/sh` with `set -euo pipefail`
- Quote all variable expansions
- Prefer `[[ ]]` over `[ ]` for conditionals
- Use `local` for function-scoped variables
- Log to `build/<step>.log` for every pipeline step
- Support `NO_UI=1` to force plain log output (CI/piped output)
- Render a live terminal dashboard (checklist, progress bars, scrolling log tail) when a TTY is available

### 3.2 Python Scripts (`.github/scripts/`, `patcher-app/scripts/`)

- Python 3 (no external dependencies declared; standard library only where possible)
- Type hints recommended for new code
- Docstrings on all public functions
- Follow PEP 8 where practical
- Scripts must be executable (`chmod +x`)

### 3.3 Swift (`patcher-app/`)

- Swift Package Manager (SwiftPM)
- Structured concurrency (`async`/`await`) for asynchronous work
- `Result` types for error handling
- Unit tests in `Tests/` directory
- Ad-hoc code signing for development; App Store distribution requires proper entitlements

### 3.4 Wine Patches (`patches/`)

- C source matching Wine coding style
- Patches must apply cleanly with `git apply`
- Document the origin (upstream dw-proton, novel Rosetta fix, etc.)
- Preserve existing license headers (LGPL-2.1-or-later for Wine modifications)

### 3.5 Documentation

- Markdown with proper heading hierarchy (`#` → `##` → `###`)
- Confidence tags inline: `[confidence: high/medium/low]`
- `⚠️ VERIFIER CAUTION` markers for corrected or downgraded claims
- Cross-references between docs using relative links

---

## 4. Build Process

### 4.1 One-Shot Build

```bash
./scripts/build-wine.sh all
```bash

This performs: deps → fetch → apply → configure → build (~20–60 min on Apple Silicon).

### 4.2 Step-by-Step Build

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### 4.3 Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app`, swaps in the patched modules, optionally installs GPTK4 D3DMetal if `GPTK_DIR` is set, re-seals the bundle, verifies it, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

### 4.4 Create the Bottle

```bash
./scripts/create-bottle.sh
```python

Creates the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync).

### 4.5 Build Logs

- Full output of every step is written to `build/<step>.log`
- Piped output / CI gets plain log; set `NO_UI=1` to force it
- Live dashboard renders in terminal when a TTY is available

---

## 5. Testing Procedures

### 5.1 Test Suite

| Test File | Location | Purpose |
|-----------|----------|---------|
| `test-msync-waitall.py` | `tests/` | Validates MSync wait-all behavior |

### 5.2 Running Tests

```bash
python3 tests/test-msync-waitall.py
```python

### 5.3 Manual Testing Checklist

Before submitting changes, verify:

- [ ] Build completes without errors (`./scripts/build-wine.sh all`)
- [ ] Swap script produces a verifiable app (`codesign --verify --deep --strict`)
- [ ] Bottle creation succeeds (`./scripts/create-bottle.sh`)
- [ ] Game launches to login screen via Gryphline launcher
- [ ] Direct launch (`scripts/launch-endfield.sh`) works for reference (unsupported for end users)
- [ ] No regressions on M3, M4 Pro, or base M4 (16 GB) hardware

### 5.4 Capturing Failure Logs

```bash
./scripts/01-capture-failure.sh
```bash

Useful debug channels:
```bash
WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh,+process
CX_LOG="$OUTDIR/cxlog.txt"
```python

For file/network operations not visible via `WINEDEBUG`, use:
```bash
sudo fs_usage -f filesys
```python

---

## 6. CI/CD Pipeline

The project uses GitHub Actions with three workflows:

### 6.1 Build Workflow (`.github/workflows/build.yml`)

- Builds patched Wine on macOS runners
- Validates patch application and compilation
- Reports build status via badge

### 6.2 Nightly Workflow (`.github/workflows/nightly.yml`)

- Produces nightly builds of the patcher app
- Includes latest patches from dw-proton and stage1-macos

### 6.3 Wiki Generation (`.github/workflows/update-wiki.yml`)

- Runs `.github/scripts/generate-wiki.py`
- Generates project wiki from `docs/` markdown

### 6.4 CI Badges

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield

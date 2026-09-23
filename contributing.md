# Endfield_FineWine — Development Documentation

> **Project**: Custom-patched CrossOver Wine to run Arknights: Endfield on Apple Silicon macOS.
> **License**: Scripts and docs are [MIT](LICENSE); patches are [LGPL-2.1-or-later](LICENSE) (Wine's license).
> **Status**: ✅ Working (verified on M4 Pro / M3, macOS 26.5–27.0, CrossOver 26.2.0).

---

## 1. Development Environment Setup

### 1.1 Hardware and OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build takes ~20–60 min |

### 1.2 Toolchain Installation

```bash

# 1. Install Rosetta 2 (required for x86_64 Wine binaries)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not already present)

# Follow https://brew.sh — must be on Apple Silicon at /opt/homebrew

# 4. Install build dependencies

./scripts/build-wine.sh deps
```bash

The `build-wine.sh deps` command installs via Homebrew: `bison` (≥3.0, must precede macOS system bison 2.3 on PATH), `mingw-w64`, `meson`, `pkg-config`, `flex`, and other runtime libraries (`freetype`, `gnutls`, `molten-vk`, `sdl2`).

> ⚠️ **The #1 documented failure is `bison`.** Homebrew's `bison` must be ≥3.0 and ahead of `/usr/bin/bison` (macOS 2.3) on PATH, or configure dies with "Your bison version is too old" — often after a multi-hour build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 1.3 Environment Variables

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export MACOSX_DEPLOYMENT_TARGET=10.14        # avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 1.4 CrossOver Source Acquisition

```bash

# Download CrossOver 26.2 source (~142 MB)

curl -L -o crossover-sources-26.2.0.tar.gz \
  https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.2.0.tar.gz
```yaml

> ⚠️ The source page (codeweavers.com/crossover/source) returns HTTP 403 to automated fetchers — use a browser. The tarball contains `sources/wine`, `sources/android`, `sources/cabextract`, `sources/freetype`, `sources/glib`, `sources/gnutls`, `sources/makedep`, `sources/moltenvk`, `sources/po4a`, `sources/vkd3d`, `sources/wine`. **No `clang`/`llvm` is bundled** — the build uses the standard toolchain.

### 1.5 Development Machine Profiles

The project has been verified on the following configurations:

| Machine | CPU | RAM | macOS | CrossOver | Result |
|---|---|---|---|---|---|
| Reference | M4 Pro | 24 GB | 27.0 | 26.2.0 | ✅ Full working |
| Test | M3 | — | 26.5.2 | 26.2.0 + 27-Preview | ✅ Working |
| Budget | M4 | 16 GB | 27.0 | 26.2.0 | ✅ Playable (memory-limited) |

---

## 2. Project Structure and Architecture

### 2.1 Top-Level Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/generate-wiki.py      # Python wiki generator
│   └── workflows/
│       ├── build.yml                 # CI: Wine build pipeline
│       ├── nightly.yml               # CI: Nightly build
│       └── update-wiki.yml           # CI: Wiki documentation generation
├── docs/                             # User guides + engineering write-up
│   ├── README.md                     # Doc index and conventions
│   ├── installation.md               # Full setup, build, deploy, launch
│   ├── graphics-performance.md       # D3DMetal, DX11, GPTK4
│   ├── troubleshooting.md            # Common failures and fixes
│   ├── 00-EXECUTIVE-SUMMARY.md       # Pre-work summary (superseded)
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
│   ├── 14-performance-on-16gb-macs.md
│   └── references.md
├── patches/
│   ├── README.md                     # Patch inventory + licensing
│   ├── stage1-macos/                 # Our Rosetta fixes (NOP-skip, privileged instr)
│   └── stage2-dwproton/              # dw-proton set (int3 hack, em-backports, QPC)
├── scripts/
│   ├── README.md                     # Every script documented
│   ├── build-wine.sh                 # deps → fetch → patch → configure → build
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver
│   ├── create-bottle.sh              # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Launch helper with -force-d3d11
│   ├── 01-capture-failure.sh         # Debug log capture
│   └── ...
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
│   └── README.md
├── LICENSE
└── README.md                         # Quick start
```text

### 2.2 Architecture Overview

The project operates at three layers:

```yaml
┌─────────────────────────────────────────────────────┐
│  Layer 3: User Experience                           │
│  Patcher.app → scripts → CrossOver_Endfield_Patch   │
├─────────────────────────────────────────────────────┤
│  Layer 2: Deployment                                │
│  swap-into-crossover.sh → module swap + re-sign     │
│  create-bottle.sh → bottle config (D3DMetal/DLSS)   │
├─────────────────────────────────────────────────────┤
│  Layer 1: Patched Wine (the core)                   │
│  CrossOver 26.2 Wine 11.0 source                    │
│  + stage1-macos patches (Rosetta signal fixes)      │
│  + stage2-dwproton patches (ACE compatibility)      │
└─────────────────────────────────────────────────────┘
```text

### 2.3 The Three Patched Modules

Only **three modules** are swapped into CrossOver — the rest is provided by CrossOver itself:

| Module | Path in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

### 2.4 The Build Pipeline

The build produces a **64-bit-only x86_64 Wine** under Rosetta 2 — **not** a native arm64 build. This is intentional: the `#ifdef __x86_64__` int3 hack requires an x86_64 Wine.

```python
CrossOver 26.2 source tarball
        │
        ▼
  ./scripts/build-wine.sh fetch    # Download source, git-init
        │
        ▼
  ./scripts/build-wine.sh apply    # git apply all 24 patches
        │
        ▼
  ./scripts/build-wine.sh configure # 64-bit-only, under arch -x86_64
        │
        ▼
  ./scripts/build-wine.sh build    # make -j
        │
        ▼
  Output: build/wine-build64/
```html

> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so the standard toolchain (Apple/Homebrew clang + `mingw-w64`) suffices. This sidesteps the (now-unavailable) patched CrossOver clang.

---

## 3. Coding Standards and Guidelines

### 3.1 Patch Development

All patches are **Wine modifications** and must follow Wine's coding conventions:

- **Language**: C (plain portable C for most patches; architecture-specific code guarded by `#ifdef __x86_64__`)
- **Patch format**: `git apply` compatible unified diffs
- **Naming**: Descriptive filenames in `patches/stage1-macos/` and `patches/stage2-dwproton/`
- **Comments**: Every patch must have a comment explaining the problem it solves, the confidence level, and any verifier corrections

### 3.2 Confidence Tagging Convention

All claims in documentation use inline confidence tags:

```text
[confidence: high]    — Verified against primary sources or observed on hardware
[confidence: medium]  — Plausible but not fully verified
[confidence: low]     — Speculative or unverified
```text

### 3.3 Verifier Correction Tags

When the adversarial fact-check downgrades or corrects a finding:

```bash
⚠️ VERIFIER CAUTION: ...
⚠️ VERIFIER CORRECTION: ...
```python

These must **never be skipped** — several are load-bearing.

### 3.4 Shell Script Conventions

Scripts follow these conventions:

- **Shebang**: `#!/usr/bin/env bash`
- **Error handling**: `set -euo pipefail` where appropriate
- **Variables**: UPPER_SNAKE_CASE for env vars, lower_snake for locals
- **Paths**: Absolute paths for system tools, relative for project-internal
- **Logging**: All scripts support `DEBUG=1` for verbose output

### 3.5 Documentation Conventions

- Docs numbered `00`–`09` = research/planning phase (some superseded)
- Docs numbered `10`–`14` = implementation results
- Unnumbered docs = user-facing guides
- All code blocks are labeled with their purpose
- Every doc has a "Primary sources" section at the bottom

---

## 4. Testing Procedures

> **Note**: This project does **not** have an automated test suite (`Has Tests: False`). Testing is performed manually on hardware.

### 4.1 Manual Testing Protocol

Every change to the patch set or scripts must be validated through the following manual procedure:

```bash

# 1. Rebuild the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a fresh CrossOver copy

./scripts/swap-into-crossover.sh

# 3. Create or reset the bottle

./scripts/create-bottle.sh

# 4. Launch the game and verify

./scripts/launch-endfield.sh

# 5. Check for the expected outcome:

# - Game reaches the login screen

# - No "damaged app" dialog

# - No stack overflow in logs

# - D3DMetal backend is active

```bash

### 4.2 Verification Checklist

| Check | Command / Method | Expected |
|---|---|---|
| Bundle verifies | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` | "patched app verifies" |
| Wine binary arch | `file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver` | `Mach-O 64-bit executable x86_64` |
| Backend active | `WINEDEBUG=+process .../wine --bottle "Arknights Endfield" ...` | `set_graphics_backend using d3dmetal` |
| No stack overflow | Check `cxlog.txt` for `virtual_setup_exception stack overflow` | 0 occurrences |
| ACE loads | Check log for `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` | All present |

### 4.3 Debug Logging

```bash

# Lightweight: Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom channels via --debugmsg

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "$TARGET"
```bash

> ⚠️ CrossOver's `bin/wine` is a **Perl wrapper** that overwrites `WINEDEBUG`. Use `CX_LOG` or `--debugmsg` instead. With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname`.

### 4.4 Failure Capture

```bash

# Automated capture loop for bug reports

./scripts/01-capture-failure.sh
```python

This produces a structured debug directory (`~/endfield-debug/<timestamp>/`) with `cxlog.txt`, `inventory.txt`, and `macos-log.txt`.

---

## 5. CI/CD Pipeline

The project uses **GitHub Actions** with three workflows:

### 5.1 Build Pipeline (`.github/workflows/build.yml`)

Triggers on pushes to `main` and pull requests. Builds the patched Wine to verify patches apply cleanly and the build succeeds.

```yaml

# Simplified

# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Build and Release Processes](#build-and-release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Contribution Guidelines](#contribution-guidelines)
9. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools and Links](#development-tools-and-links)

---

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched **CrossOver Wine**. The project provides:

- **Wine patches** (LGPL-2.1-or-later) that fix Rosetta 2 signal handling, defeat ACE anti-cheat kernel probes, and backport missing `ntoskrnl.exe` kernel functions.
- **Build automation scripts** that compile the patched Wine, swap modules into a CrossOver copy, create configured bottles, and launch the game.
- **A GUI patcher app** (`FineWine Patcher.app`) written in Swift that performs the same operations through a user-friendly interface.
- **CI/CD pipelines** (GitHub Actions) for automated builds, nightly releases, and wiki documentation generation.

> **Scope & Ethics:** This is compatibility work — the same category as Valve's Proton on Linux. It does **not** bypass anticheat, modify game logic, or circumvent DRM. Users must own licensed copies of CrossOver, the game, and any optional tools (GPTK4, etc.).

---

## Development Environment Setup

### Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel Macs are **not** supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon default at `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### Toolchain Installation

```bash

# 1. Install Rosetta 2 (if not already present)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not already present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config flex git

# 5. Verify toolchain

which bison      # Must NOT be /usr/bin/bison (system bison is v2.3; need >= 3.0)
which clang      # Should be Homebrew's clang
which make
which git
```bash

### Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Configure git for the patch workflow

git config user.name "Your Name"
git config user.email "you@example.com"

# The patches directory uses git-apply workflow — ensure line endings are preserved

git config core.autoclf false
```yaml

### Build Environment Variables

The build scripts honor these environment variables:

| Variable | Purpose |
|---|---|
| `NO_UI=1` | Force plain log output (disable terminal dashboard) |
| `GPTK_DIR` | Path to Apple GPTK4 `redist/lib/external` for D3DMetal upgrade |
| `MVK_VER` | Pin a specific MoltenVK version (default: latest) |
| `SKIP_GPTK=1` | Rebuild without GPTK (use stock D3DMetal 3.0) |
| `DEBUG=light` | Lightweight Wine error logging |
| `DEBUG=1` | Full CrossOver debug log |
| `CX_GRAPHICS_BACKEND` | Graphics backend: `d3dmetal`, `dxmt`, `dxvk` |

---

## Project Structure and Architecture

### Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── workflows/              # GitHub Actions CI/CD
│   │   ├── build.yml           # Wine build + module packaging
│   │   ├── nightly.yml         # Nightly release builds
│   │   └── update-wiki.yml     # Auto-generate project wiki
│   └── scripts/                # CI helper scripts (Python)
│       ├── post-bluesky-thread.py
│       ├── validate-issue-version.py
│       ├── generate-wiki.py
│       ├── update-issue-version-dropdowns.py
│       ├── announce-discord-release.py
│       └── generate-release-notes.py
├── patches/                    # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/           # Novel Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/        # dw-proton ACE anti-cheat ports
│   │   └── ace-core/           # ACE-CORE driver regression fixes
│   └── moltenvk/               # Patched MoltenVK for Vulkan renderer
├── scripts/                    # Build, deploy, and utility scripts
│   ├── build-wine.sh           # Build the patched Wine (deps → fetch → patch → configure → build)
│   ├── swap-into-crossover.sh  # Deploy patched modules into a CrossOver copy
│   ├── create-bottle.sh        # Create the "Arknights Endfield" bottle
│   ├── launch-endfield.sh      # Launch the game with correct graphics args
│   ├── build-moltenvk.sh       # Build patched MoltenVK
│   ├── package.sh              # Package modules for release
│   ├── apply-modules.sh        # Apply swapped modules to a CrossOver copy
│   ├── 01-capture-failure.sh   # Capture debug logs for bug reports
│   └── README.md               # Script documentation
├── patcher-app/                # FineWine Patcher.app (Swift GUI)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ModChain.swift
│   │   │   └── ContentView.swift
│   │   └── FineWinePatcherTests/
│   │       └── ModChainTests.swift
│   ├── Resources/              # Payload resources
│   └── README.md
├── docs/                       # User-facing and engineering documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   └── project-information/     # Engineering research & milestone docs
├── mod-injection/              # Mod loading research (XXMI/EFMI)
├── tests/                      # Test suite
│   └── test-msync-waitall.py
├── LICENSE
├── CONTRIBUTING.md
├── README.md                   # Quick start guide
└── patches/README.md           # Patch inventory & licensing
```python

### Component Architecture

```mermaid
flowchart TD
    subgraph Build Pipeline
        A[build-wine.sh] --> B[Fetch CrossOver 26.3 Source]
        B --> C[Apply Patches<br>stage1-macos + stage2-dwproton]
        C --> D[Configure 64-bit-only<br>under arch -x86_64]
        D --> E[Build Wine<br>make -j]
    end

    subgraph Deploy
        E --> F[swap-into-crossover.sh]
        F --> G[Copy CrossOver.app<br>to staging folder]
        G --> H[Swap 3 patched modules<br>ntdll.so, kernel32.dll, ntoskrnl.exe]
        H --> I[Inject @loader_path/../../../lib64 rpath<br>into ntdll.so]
        I --> J[Ad-hoc codesign<br>re-seal outer bundle]
        J --> K[CrossOver_Endfield_Patch.app]
    end

    subgraph Runtime
        K --> L[create-bottle.sh<br>Win11 64-bit, D3DMetal + DLSS + MSync]
        L --> M[Install Gryphline launcher<br>into bottle]
        M --> N[launch-endfield.sh<br>-force-d3d11]
    end

    subgraph Anti-Cheat Fixes
        RosettaFix1[0F 1F NOP skip<br>signal_x86_64.c] --> ACE[ACE Anti-Cheat]
        RosettaFix2[mov cr3 →<br>EXCEPTION_PRIV_INSTRUCTION] --> ACE
        Spoof[KiUser*Dispatcher<br>int3 stub] --> ACE
        Backports[17 ntoskrnl.exe<br>em-backports] --> ACE
        QPC[NtDelayExecution<br>QPC timing] --> ACE
    end

    subgraph Graphics
        Game[Endfield.exe DX11] --> DXMT[DXMT D3D11→Metal]
        Game --> D3DMetal[D3DMetal → Metal]
        Game --> DXVK[DXVK → Vulkan → MoltenVK]
    end
```python

### Key Design Decisions

1. **Surgical module swap:** Only 3 Wine modules are replaced (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`). All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries. This minimizes licensing exposure and keeps the patch surface small.

2. **x86_64-under-Rosetta build:** The patched Wine is built as a 64-bit x86_64 binary that runs under Rosetta 2. This is deliberate — the dw-proton `KiUser*Dispatcher` int3 spoof is guarded by `#ifdef __x86_64__` and only compiles into x86_64 Wine.

3. **Minimal Wine build:** The custom Wine is built without bundled fonts, TLS, or graphics libraries. CrossOver already provides these, so the minimal build is sufficient for the module swap.

4. **`LC_RPATH` injection:** CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The swap script bakes `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool` so D3DMetal initializes correctly.

5. **Ad-hoc code signing:** The swapped modules and outer bundle are re-sealed with ad-hoc signatures. Nested CodeWeavers Developer ID signatures are preserved on untouched binaries. The bundle identifier is changed to `com.codeweavers.CrossOvEF` to isolate the patched app from the stock CrossOver.

---

## Coding Standards and Guidelines

### Patch Development Standards

Patches in `patches/` follow the **git apply** workflow. Each patch must:

- **Apply cleanly** against CrossOver 26.3's Wine 11.0 source (`build/wine-src`)
- **Be self-contained** — each patch file modifies exactly one logical change
- **Include a descriptive filename** following the pattern: `<area>/<sequence>-<short-description>.patch`
- **Preserve original provenance** — dw-proton patches retain their upstream commit references in the patch header

```bash

# Apply all patches in order

cd build/wine-src
for patch in ../../patches/stage1-macos/*.patch \
            ../../patches/stage2-dwproton/misc/*.patch \
            ../../patches/stage2-dwproton/ace-core/*.patch; do
    git apply --whitespace=nowarn "$patch"
done
```bash

**Patch file conventions:**
- Use `git diff` format (not `diff -N`)
- Preserve line endings (LF for source files)
- Include a clear commit message in the patch header
- Tag confidence levels inline in comments: `[confidence: high/medium/low]`

### Shell Script Standards

Scripts in `scripts/` follow these conventions:

- **Shebang:** `#!/usr/bin/env bash`
- **Error handling:** `set -euo pipefail` at the top of every script
- **Logging:** Scripts render a live dashboard in the terminal (step checklist, progress bars, scrolling log tail). Set `NO_UI=1` for plain log output (CI-friendly).
- **Log output:** Full logs always written to `build/<step>.log`
- **Idempotency:** Re-running a script with the same inputs should be a no-op or safely re-apply
- **Environment variables:** All configurable options are exposed as environment variables with sensible defaults

```bash

# !/usr/bin/env bash

set -euo pipefail

# --- Configuration (override via environment) ---

NO_UI="${NO_UI:-0}"
GPTK_DIR="${GPTK_DIR:-}"
MVK_VER="${MVK_VER:-}"

# --- Logging ---

log_step() { echo "==> $*"; }
log_info() { echo "    $*"; }
```bash

### Swift Standards (Patcher App)

The `patcher-app/` uses Swift Package Manager:

- **Swift version:** 5.9+
- **Architecture:** MVVM with `PatcherEngine` as the central state machine
- **Error handling:** Custom `PatchError` enum with actionable messages
- **Testing:** XCTest suite in `patcher-app/Tests/`

### Documentation Standards

Documentation in `docs/` follows these conventions:

- **Confidence tags:** `[confidence: high/medium/low]` on claims where it matters
- **Verifier caution:** `⚠️ VERIFIER CAUTION` marks places where the adversarial fact

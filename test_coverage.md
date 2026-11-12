# Endfield_FineWine — Developer Documentation

> **Project:** Endfield_FineWine
> **Purpose:** Run *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine.
> **Audience:** Contributors building, testing, packaging, or reviewing changes to the patch set, build scripts, patcher app, and documentation pipeline.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Repository Structure & Architecture](#3-repository-structure--architecture)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Build & Release Processes](#7-build--release-processes)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Development Tools & Links](#11-development-tools--links)
12. [Appendix: Quick Reference](#12-appendix-quick-reference)

---

## 1. Overview

Endfield_FineWine is a **compatibility-engineering project**, not a conventional application. It ships:

- **Wine patches** (`patches/`) that fix Rosetta 2 signal-handling bugs and port the dw-proton ACE anti-cheat workarounds to CrossOver's Wine 11.0 tree.
- **Build/deploy scripts** (`scripts/`) that fetch CrossOver's Wine source, apply patches, build a minimal 64-bit Wine, and surgically swap modules into a copy of `CrossOver.app`.
- **A SwiftUI patcher app** (`patcher-app/`) that performs the same swap, bottle creation, GPTK4 installation, and mod-chain configuration without developer tools.
- **Documentation** (`docs/`, `mod-injection/`, `research/`) generated into a project wiki by CI.

### Repository at a glance

| Attribute | Value |
|---|---|
| Primary languages | Bash, Python 3, Swift 5.9+, C (Wine patches) |
| Build system | Custom shell scripts + SwiftPM |
| Test frameworks | `unittest`/`pytest` (Python), `XCTest` (Swift) |
| CI/CD | GitHub Actions (`build.yml`, `nightly.yml`, `update-wiki.yml`) |
| Target platform | Apple Silicon, macOS 15+ (tested on 26.5 / 27.0) |
| Runtime dependency | Licensed CrossOver **26.3** |
| Licensing | Tooling: GPL-3.0-or-later · Patches: LGPL-2.1-or-later · MoltenVK: Apache-2.0 |

> ⚠️ **Scope & ethics.** This is compatibility work (the same category as Valve's Proton). It does **not** bypass anti-cheat, modify game logic, or circumvent DRM. Do not submit changes that disable, spoof around, or weaken ACE beyond making its own initialization path complete. See [§10](#10-contribution-guidelines).

---

## 2. Development Environment Setup

### 2.1 Hardware & OS requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M1–M5). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Reference: 27.0; also tested on 26.5. |
| **RAM** | 16 GB minimum for testing; 24 GB+ recommended for building and playing simultaneously. |
| **Disk** | ~5 GB for the build tree, plus a CrossOver install and a game bottle. |
| **Cooling** | Actively cooled Mac required for runtime testing. **MacBook Air is unsuitable** (no fans → thermal throttle). |

### 2.2 Required tooling

```bash

# 1. Rosetta 2 — the patched Wine is x86_64

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools (clang, make, codesign, install_name_tool)

xcode-select --install

# 3. Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies

brew install bison mingw-w64 meson pkg-config python@3.12

# 5. Full Xcode (only needed to build the patched MoltenVK)

# Install from the App Store, then:

sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```bash

> **`bison` must be ≥ 3.0 and ahead of `/usr/bin/bison` on `PATH`.** This is the single most common build failure — configure dies with *"Your bison version is too old"* after a long build. Verify with `which bison` (must **not** be `/usr/bin/bison`).

### 2.3 CrossOver

Install a **licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the Wine 11.0 ABI of that specific release.

```bash

# Confirm the version the swap scripts will check against

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```python

### 2.4 Clone and bootstrap

```bash
git clone https://github.com/<your-fork>/Endfield_FineWine.git
cd Endfield_FineWine

# Optional: create a Python virtualenv for the CI helper scripts

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip

# (helper scripts are stdlib-only; no requirements.txt is required)

```python

### 2.5 Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `NO_UI=1` | `scripts/build-wine.sh` | Disable the terminal dashboard; emit plain logs (CI default). |
| `GPTK_DIR` | `scripts/swap-into-crossover.sh` | Path to a mounted GPTK DMG's `redist/lib/external`. |
| `SKIP_GPTK=1` | `scripts/swap-into-crossover.sh` | Rebuild with stock D3DMetal 3.0. |
| `MVK_VER` | `scripts/swap-into-crossover.sh` | Pin a MoltenVK release (default 1.4.2). |
| `ARM_WINE_TAG` | `scripts/build-wine-arm.sh` | Wine base tag for the ARM payload (default `wine-11.21`). |
| `MOD_CHAIN=1` | `scripts/swap-into-crossover.sh` | Enable the optional EFMI mod-chain step. |
| `CX_LOG` | Wine wrapper | Write the full CrossOver log to a file. |
| `METAL_HUD=1` | `scripts/create-bottle.sh` | Enable Apple's Metal Performance HUD. |

### 2.6 Verify the toolchain

```bash
arch -x86_64 /usr/bin/true && echo "Rosetta OK"
which bison && bison --version | head -1
which x86_64-w64-mingw32-gcc && echo "mingw-w64 OK"
swift --version
python3 --version
```python

---

## 3. Repository Structure & Architecture

### 3.1 Directory layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml              # Wine build + patcher app CI
│   │   ├── nightly.yml            # Nightly patcher build
│   │   └── update-wiki.yml        # Regenerate wiki from docs/
│   └── scripts/
│       ├── update-issue-version-dropdowns.py
│       ├── generate-wiki.py
│       ├── validate-issue-version.py
│       ├── announce-discord-release.py
│       ├── generate-release-notes.py
│       └── post-bluesky-thread.py
├── patches/
│   ├── README.md                  # Patch inventory + licensing
│   ├── x64/
│   │   ├── stage1-macos/          # Rosetta signal fixes, winemac alpha, etc.
│   │   ├── stage2-dwproton/       # dw-proton port + ace-core/ series
│   │   └── moltenvk/              # Patched MoltenVK sources
│   └── ARM/                       # ARM64EC port (Wine 11.21)
├── scripts/
│   ├── build-wine.sh              # deps → fetch → apply → configure → build
│   ├── build-wine-arm.sh          # ARM payload build
│   ├── build-moltenvk.sh          # Patched MoltenVK (needs full Xcode)
│   ├── swap-into-crossover.sh     # Module swap + re-seal + optional GPTK/mod-chain
│   ├── create-bottle.sh           # Bottle creation + settings
│   ├── launch-endfield.sh         # Direct launch (unsupported; reference only)
│   ├── package.sh                 # Assemble release payload
│   ├── apply-modules.sh           # Apply packaged modules
│   ├── notproton-register.sh      # Steam/NotProton integration
│   ├── 01-capture-failure.sh      # Debug log capture helper
│   └── lib/menu-helper.sh         # Launcher stub generator
├── patcher-app/
│   ├── Package.swift              # SwiftPM manifest
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift    # Core swap/repair engine
│   │   ├── ModChain.swift         # EFMI proxy_d3d11 configuration
│   │   ├── D3DMetalRepair.swift   # Framework/DLL mismatch repair
│   │   ├── ArmNtdllFix.swift      # ARM ntdll binary patcher
│   │   └── ContentView.swift      # SwiftUI interface
│   ├── Tests/FineWinePatcherTests/
│   │   └── ModChainTests.swift
│   ├── scripts/
│   │   ├── verify-app-payload.py
│   │   └── check-telemetry-privacy.py
│   └── build-app.sh
├── tests/
│   └── test-msync-waitall.py
├── docs/                          # User guides

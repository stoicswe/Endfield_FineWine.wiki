# Endfield_FineWine — Development Documentation

> **Project:** Endfield_FineWine
> **Purpose:** Run *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine.
> **Audience:** Contributors building, testing, packaging, or reviewing changes to the patched Wine modules, build/deploy scripts, and the FineWine Patcher.app.
>
> This document is the developer-facing companion to the user guides in [`docs/`](docs/). For the end-user install flow, see [`docs/installation.md`](docs/installation.md); for the engineering deep-dive, see [`docs/technical.md`](docs/technical.md) and [`docs/project-information/`](docs/project-information/).

---

## Table of Contents

1. [What This Project Is (and Is Not)](#1-what-this-project-is-and-is-not)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Repository Structure & Architecture](#3-repository-structure--architecture)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Build Process](#5-build-process)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Release Process](#8-release-process)
9. [Debugging & Troubleshooting](#9-debugging--troubleshooting)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Code Review Procedures](#11-code-review-procedures)
12. [Development Tools & Links](#12-development-tools--links)

---

## 1. What This Project Is (and Is Not)

**It is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts**, a **Swift patcher app**, and **documentation** to build, deploy, and verify them.

**It is not:** a redistribution of CrossOver, Wine, Apple's Game Porting Toolkit, MoltenVK binaries, or the game. Contributors must supply their own licensed copies.

**Scope & ethics (binding on all contributions):**

- Compatibility work only — the same category as Valve's Proton on Linux.
- **No** in-game advantage, **no** modified game logic, **no** DRM circumvention.
- The project does **not** bypass ACE; it adjusts the Wine/CrossOver environment so ACE can run uninterrupted.
- Do **not** upstream Endfield-specific anti-cheat work to dw-proton (their `AGENTS.md` is explicit about this).

**Licensing map (must be respected in every PR):**

| Component | License |
|---|---|
| Original tooling, scripts, docs, patcher UI | GPL-3.0-or-later |
| `patches/` (modifications to Wine) | LGPL-2.1-or-later (cannot be relicensed) |
| `stage2-dwproton/` patches | Upstream dw-proton authors' rights retained |
| Bundled MoltenVK (in patcher app) | Apache-2.0 |

---

## 2. Development Environment Setup

### 2.1 Hardware & OS

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on 26.5 and 27.0. |
| **Cooling** | Actively cooled machine required (MacBook Pro / Studio / mini). **MacBook Air is off-limits** for testing — no fans, severe thermal throttling. |
| **RAM** | 16 GB minimum for playable testing; 24 GB+ recommended for the reference configuration. |
| **Disk** | ~5 GB for the build tree, plus a CrossOver install and a game install. |

### 2.2 Required Toolchain

```bash

# 1. Rosetta 2 — the patched Wine is x86_64

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies

brew install bison mingw-w64 meson pkg-config

# 5. Verify bison is >= 3.0 and NOT the system one

which bison          # must NOT be /usr/bin/bison
bison --version
```bash

> **⚠️ The #1 documented build failure is `bison`.** macOS ships 2.3; Wine's `configure` requires ≥ 3.0. If `which bison` returns `/usr/bin/bison`, prepend Homebrew's bin to `PATH`.

### 2.3 CrossOver

Install a **licensed CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI.

```bash

# Confirm the installed version and the bundled Wine arch

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expect: Mach-O 64-bit executable x86_64

```python

### 2.4 Python (for CI helper scripts and tests)

The repository's Python tooling targets the interpreter bundled with the GitHub Actions `ubuntu-latest`/`macos-latest` images. Locally:

```bash
python3 --version          # 3.11+ recommended
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip

# No third-party runtime dependencies are declared; tests use the stdlib.

```python

### 2.5 Swift (for the patcher app)

The patcher is a SwiftPM package. Full Xcode is required for `swift test` and `build-app.sh` (Command Line Tools alone are insufficient for the app bundle build).

```bash
xcodebuild -version
swift --version
```bash

### 2.6 Clone and Sanity Check

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Confirm the tree is intact

ls scripts/ patches/ patcher-app/ docs/ .github/workflows/
```text

### 2.7 Environment Variables Used by the Build/Deploy Scripts

| Variable | Used by | Meaning |
|---|---|---|
| `NO_UI=1` | `build-wine.sh` | Force plain log output (no terminal dashboard). CI sets this implicitly. |
| `GPTK_DIR` | `swap-into-crossover.sh` | Path to a mounted GPTK DMG's `redist/lib/external`. |
| `SKIP_GPTK=1` | `swap-into-crossover.sh` | Rebuild with stock D3DMetal 3.0. |
| `MVK_VER` | `swap-into-crossover.sh` | Pin a MoltenVK release (default 1.4.2). |
| `ARM_WINE_TAG` | `build-wine-arm.sh` | Wine tag to target (default `wine-11.21`). |
| `MVK_ARCH` | `build-moltenvk.sh` | `x86_64` or `aarch64`. |
| `ARM_PAYLOAD_DIR` | `build-app.sh` | Bundle a test ARM payload without touching `build/wine-arm-payload`. |
| `MOD_CHAIN=1` | `swap-into-crossover.sh` | Enable the optional EFMI mod-chain step. |
| `MOD_BOTTLE`, `MOD_APP`, `MOD_IMPORTER`, `MOD_CHAIN_MODE`, `MOD_BOTTLES_ROOT`, `SKIP_APP_PATCH` | `swap-into-crossover.sh` | Mod-chain step configuration. |
| `MSYNC`, `BACKEND`, `UPDATE`, `METAL_HUD` | `create-bottle.sh` | Bottle settings (see §5.4). |
| `DEBUG`, `GFXARGS` | `launch-endfield.sh` | Debug logging level and graphics args. |

---

## 3. Repository Structure & Architecture

### 3.1 Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml              # Wine CI build
│   │   ├── nightly.yml            # Nightly build
│   │   └── update-wiki.yml        # Wiki generation
│   └── scripts/
│       ├── update-issue-version-dropdowns.py
│       ├── generate-wiki.py
│       ├── validate-issue-version.py
│       ├── announce-discord-release.py
│       ├── generate-release-notes.py
│       └── post-bluesky-thread.py
├── patches/
│   ├── x64/
│   │   ├── stage1-macos/          # Rosetta signal fixes, winemac alpha, etc.
│   │   └── stage2-dwproton/       # dw-proton port + ace-core/ series
│   ├── ARM/                       # ARM64EC patches + winemac-shim
│   └── README.md                  # Patch inventory + licensing
├── scripts/
│   ├── build-wine.sh              # x86_64 Wine build (deps/fetch/apply/configure/build/all)
│   ├── build-wine-arm.sh          # ARM Wine build
│   ├── build-moltenvk.sh          # Patched MoltenVK build
│   ├── swap-into-crossover.sh     # Deploy modules into a CrossOver copy
│   ├── create-bottle.sh           # Create/update the game bottle
│   ├── launch-endfield.sh         # Direct launch (unsupported, reference only)
│   ├── notproton-register.sh      # Steam/NotProton integration
│   ├── package.sh                 # Package built modules
│   ├── apply-modules.sh           # Apply packaged modules
│   ├── 01-capture-failure.sh      # Failure-capture helper
│   └── lib/menu-helper.sh         # Menu Helper replacement script
├── patcher-app/
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   ├── ArmNtdllFix.swift
│   │   ├── D3DMetalRepair.swift
│   │   └── ContentView.swift
│   ├── Tests/FineWinePatcherTests/
│   │   └── ModChainTests.swift
│   ├── scripts/
│   │   ├── verify-app-payload.py
│   │   └── check-telemetry-privacy.py
│   ├── build-app.sh
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── docs/                          # User guides + engineering write-up
├── mod-injection/                 # XXMI/EFMI research sub-package
├── build/                         # Generated: build trees, logs (gitignored)
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```html

### 3.2 Component Architecture

```mermaid
flowchart TD
    subgraph Source["Source of truth"]
        P1["patches/x64/stage1-macos<br/>(Rosetta fixes, winemac alpha)"]
        P2["patches/x64/stage2-dwproton<br/>(ACE backports, ace-core)"]
        P3["patches/ARM<br/>(ARM64EC + winemac-shim)"]
    end

    subgraph Build["Build pipeline"]
        BW["scripts/build-wine.sh"]
        BWA["scripts/build-wine-arm.sh"]
        BMVK["scripts/build-moltenvk.sh"]
    end

    subgraph Deploy["Deployment"]
        SW["

# Endfield_FineWine — Development Documentation

> **Arknights: Endfield on Apple Silicon** — A set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. This document is for **contributors and maintainers** working on the repository itself. For end-user installation instructions, see the [project README](../README.md) and [docs/installation.md](docs/installation.md).

---

## 1. Project Overview

### 1.1 What This Project Is

`Endfield_FineWine` provides compatibility patches that allow **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine build. The project:

- Builds a **64-bit-only Wine** from CrossOver 26.3 source.
- Applies **two novel Rosetta 2 signal-handling fixes** (VMProtect `0F 1F` NOP skip and privileged `mov cr3` classification).
- Ports the Linux **dw-proton** anti-cheat patches (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing).
- Surgically swaps **only three patched modules** into a copy of CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
- Ships scripts and a GUI (`FineWine Patcher.app`) to build, deploy, and launch the game.

### 1.2 What This Project Is NOT

| Not included | Reason |
|-------------|--------|
| CrossOver, Wine, Apple GPTK, or the game binaries | You bring your own licensed copies. |
| DRM circumvention or anti-cheat bypass | The patches adjust the CrossOver environment so ACE runs uninterrupted; they do not disable it. |
| Modified game logic or in-game advantage | Scope is compatibility work only (same category as Valve's Proton on Linux). |
| Affiliation with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple | Independent community project. |

> **Ethics & risk:** Running the game in an unsupported configuration may violate its Terms of Service. That risk is yours. See [LICENSE](LICENSE) and the scope note in the root README.

### 1.3 Licensing

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) | |
| Patches (`patches/`) | **LGPL-2.1-or-later** | Modifications to Wine; inherit Wine's license. Cannot be relicensed as MIT. |
| `stage2-dwproton/` patches | Upstream dw-proton rights | Originate from the [dw-proton / Dawn Winery](https://dawn.wine/) project. |
| Built artifacts (e.g. `FineWine Patcher.app`) | Mixed | Bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0). See [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. |

---

## 2. Development Environment Setup

### 2.1 Hardware Requirements

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is off-limits** — no active cooling leads to severe thermal throttling (~90 °C sustained). |

### 2.2 Software Prerequisites

Install the following before building:

```bash

# 1. Rosetta 2 (required — patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. CrossOver 26.3 (licensed)

# Download from https://www.codeweavers.com/crossover and install to /Applications/CrossOver.app

```bash

### 2.3 Build Dependencies

| Package | Purpose | Install command |
|---------|---------|-----------------|
| `bison` | Parser generator (must be ≥ 3.0, ahead of system bison 2.3) | `brew install bison` |
| `mingw-w64` | Windows cross-compiler toolchain | `brew install mingw-w64` |
| `meson` | Build system for some dependencies | `brew install meson` |
| `pkg-config` | Library configuration | `brew install pkg-config` |
| `flex` | Lexer generator | Usually present via Xcode CLT |
| `git` | Version control | Usually present via Xcode CLT |
| `make` | Build automation | Usually present via Xcode CLT |

> **⚠️ Critical:** Homebrew's `bison` must be **≥ 3.0** and appear **before** `/usr/bin/bison` on `PATH`. Verify with `which bison` — it must not resolve to `/usr/bin/bison`, or `configure` will fail with "Your bison version is too old."

### 2.4 Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.5 Verify Environment

```bash

# Check architecture

uname -m                      # should be arm64
sysctl -n machdep.cpu.brand_string

# Check Rosetta

pgrep oahd                    # Rosetta daemon should be running

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expect: wine-11.0 (CrossOver 26.3)

```text

---

## 3. Project Structure & Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── README.md                     # User quick start + badges
├── LICENSE                       # MIT (scripts/docs)
├── CONTRIBUTING.md               # Contribution guidelines
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # Wine CI build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki auto-update
├── scripts/
│   ├── build-wine.sh               # deps → fetch → apply → configure → build
│   ├── swap-into-crossover.sh      # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh            # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh          # Launch game with debug logging options
│   ├── make-launcher-app.sh        # Create double-clickable Arknights Endfield.app
│   ├── 01-capture-failure.sh       # Failure log capture helper
│   └── README.md                   # Script inventory
├── patches/
│   ├── README.md                   # Patch inventory + licensing
│   ├── stage1-macos/               # Novel Rosetta 2 fixes (this project)
│   ├── stage2-dwproton/            # dw-proton anti-cheat port
│   │   └── ace-core/               # ACE-CORE regression fixes (Oct 2026)
│   └── moltenvk/                   # Patched MoltenVK (optional)
├── docs/                           # Engineering write-ups & user guides
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── graphics-performance.md
│   ├── technical.md
│   └── project-information/        # Deep-dive research (00–15)
├── patcher-app/                    # FineWine Patcher.app (SwiftPM GUI)
│   ├── README.md
│   └── Sources/
├── tests/
│   └── test-msync-waitall.py       # MSync wait-all test
└── docs/                           # (symlinked/duplicated user guides)
```yaml

### 3.2 Build Architecture

The project uses a **surgical module swap** strategy rather than replacing the entire CrossOver application:

1. Build a **minimal 64-bit-only Wine** from CrossOver 26.3 source.
2. Apply patches to three core modules only.
3. Swap those modules into a copy of `CrossOver.app`.
4. Re-seal the bundle with an ad-hoc code signature.
5. Inject `@loader_path/../../../lib64` rpath into `ntdll.so` so `cxcompatdb.so` → `libgnutls.30.dylib` resolves correctly.

| Module | CrossOver location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta

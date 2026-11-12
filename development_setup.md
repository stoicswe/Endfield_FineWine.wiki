# Endfield_FineWine — Development Documentation

**Project:** Endfield_FineWine
**Purpose:** Patches, build tooling, and a patcher app that let *Arknights: Endfield* run on Apple Silicon macOS through a custom-patched CrossOver Wine.
**Audience:** Contributors, maintainers, and reviewers working on the build scripts, Wine patch series, patcher app, or CI/release automation.

> **Scope note.** This repository does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, MoltenVK binaries, or the game. It contains patches, scripts, documentation, and a patcher UI. Anything that touches a licensed component must be read from a copy the user supplies.
>
> **Caveat on specifics.** Command shapes below reflect the interfaces documented in `README.md`, `docs/`, and the script headers. Where a script exposes flags not covered by the docs, confirm with `--help` before relying on it.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Debugging and Troubleshooting](#6-debugging-and-troubleshooting)
7. [Build and Release Processes](#7-build-and-release-processes)
8. [Code Review Procedures](#8-code-review-procedures)
9. [Contribution Guidelines](#9-contribution-guidelines)
10. [Development Tools and Links](#10-development-tools-and-links)
11. [Appendix A — Environment Variable Reference](#appendix-a--environment-variable-reference)
12. [Appendix B — Glossary](#appendix-b--glossary)

---

## 1. Development Environment Setup

### 1.1 Hardware and OS requirements

| Component | Requirement | Notes |
|---|---|---|
| Mac | Apple Silicon (M-series) | **Intel is not supported.** |
| macOS | 15 (Sequoia) or newer | Tested on 26.5 and 27.0/27.2/27.3 |
| Rosetta 2 | Required for the x86_64 track | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver | **26.3** (licensed) | The swapped modules must match the build's Wine 11.0 ABI |
| Xcode CLT | Required | `xcode-select --install` |
| Homebrew | Required (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| Disk | ~5 GB for the build tree | Plus space for the staged CrossOver copy |
| Time | ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner | Longer on fewer cores |

A **CrossOver ARM** track also exists (preview builds, Wine 11.21). It is experimental; see [§3.6](#36-the-arm-track-experimental).

### 1.2 Declared dependencies

The repository declares **no package dependencies** — there is no `requirements.txt`, `Package.resolved` in-tree for the tooling, or vendored library. Everything is either:

- **System tooling** invoked as subprocesses (`git`, `codesign`, `install_name_tool`, `ditto`, `xattr`, `sw_vers`, `ioreg`, `sample`, `fs_usage`, `sysctl`), or
- **Homebrew packages** required only for the Wine build step.

Python automation under `.github/scripts/` and the verification scripts under `patcher-app/scripts/` are written against the **standard library only**. Do not introduce third-party Python packages without an explicit dependency-manifest change and a matching CI install step.

### 1.3 Build toolchain (Wine track)

```bash

# Core toolchain

brew install bison flex mingw-w64 meson pkg-config git make

# Runtime libraries the minimal build links against

brew install freetype gnutls molten-vk sdl2
```bash

**Critical:** Homebrew's `bison` must be **≥ 3.0 and ahead of `/usr/bin/bison` (2.3) on `PATH`**, or `configure` dies with *"Your bison version is too old"* — often after a long build.

```bash
which bison    # must NOT be /usr/bin/bison
```bash

`scripts/build-wine.sh deps` installs these for you.

### 1.4 What you do *not* need

- **`cx-llvm` / CodeWeavers' patched Clang.** The `gcenx/wine` tap ships casks only, and the CrossOver 26.3 source tarball does not bundle `clang`/`llvm`. Endfield is a 64-bit-only title, so this project builds a **64-bit-only Wine with the standard toolchain**, sidestepping `win32on64` entirely.
- **A full Xcode install** for the Wine build (CLT suffices). Full Xcode **is** required for `scripts/build-moltenvk.sh` and the ARM `winemac` shim work.

### 1.5 Clone and first build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

Step-by-step (recommended when something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew packages
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply the full patch series
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

Then deploy and create the bottle:

```bash
./scripts/swap-into-crossover.sh   # -> /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh         # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync
```bash

> **Order matters on fresh installs.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every launcher it generates with the creating app's bundle identifier; a bottle or launcher made in the stock app keeps opening the stock CrossOver.

### 1.6 Build output layout

| Path | Contents |
|---|---|
| `build/wine-src/` | Fetched + patched CrossOver Wine source tree (git-initialised so `git apply` works) |
| `build/wine-build64/` | Configured/built 64-bit tree (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, …) |
| `build/wine-arm-payload/` | ARM payload (overridable with `ARM_PAYLOAD_DIR`) |
| `build/*.log` | Full log of every build step |
| `build/CrossOver_patched.app` | Staging copy of CrossOver before it is moved into `/Applications` |

### 1.7 Patcher app development (Swift)

`patcher-app/` is a SwiftPM package.

```bash
cd patcher-app
swift build          # compile
swift test           # unit tests (includes ModChainTests)
swift run            # run the patcher locally
```bash

To bundle a test payload without touching the default build:

```bash
ARM_PAYLOAD_DIR=/path/to/payload ./build-app.sh
```python

### 1.8 Terminal UI behaviour

The build scripts render a live dashboard (step checklist, progress bars, scrolling log tail). Piped output and CI

# Endfield_FineWine Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
3. [Coding Standards & Guidelines](#coding-standards--guidelines)  
4. [Project Structure & Architecture](#project-structure--architecture)  
4.1. [Repository Layout](#repository-layout)  
4.2. [Key Modules](#key-modules)  
5. [Testing Procedures](#testing-procedures)  
6. [CI/CD Pipeline](#ci-cd-pipeline)  
7. [Contribution Guidelines](#contribution-guidelines)  
7.1. [Workflow](#workflow)  
7.2. [PR Checklist](#pr-checklist)  
8. [Debugging & Troubleshooting](#debugging--troubleshooting)  
9. [Build & Release Process](#build--release-process)  
10. [Code Review Procedure](#code-review-procedure)  
11. [Links to Development Tools](#links-to-development-tools)  

---  

## 1. Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity‑based, anti‑cheat‑protected game) to run on **Apple Silicon macOS** using a **custom‑patched CrossOver Wine** build.  

The project consists of:

- **Patched Wine** (x86_64 under Rosetta 2) – built from source, with a handful of low‑level patches.  
- **CrossOver bundle** (`CrossOver_Endfield_Patch.app`) – the patched app that ships the Wine binaries and the required graphics shims.  
- **Utility scripts** (`scripts/…`) for building, swapping, signing, and creating bottles.  
- **Patcher GUI** (`patcher-app/`) – a Swift‑based UI that mirrors the script steps and provides a “one‑button” experience.  
- **Comprehensive documentation** (this file) covering everything from environment setup to CI/CD.  

---  

## 1. Development Environment Setup

### 1.1 OS & Hardware

| Requirement | Details |
|-------------|---------|
| **OS** | macOS **15 (Sequoia)** or newer. Tested on macOS 27.0 (Apple M4 Pro, 24 GB). |
| **CPU** | Apple Silicon (M1/M2/M3/M4). Rosetta 2 is required for x86_64 builds. |
| **GPU** | Metal‑capable (Apple Silicon GPU). No discrete GPU needed. |
| **Disk** | ≥ 10 GB free for build artefacts and bottle data. |
| **Network** | Required for downloading CrossOver source tarballs and external dependencies. |

### 1.2 Xcode & Command‑Line Tools

```bash

# Install Xcode (App Store) and run:

xcode-select --install
sudo xcodebuild -license accept
```bash

*Xcode 15+ is recommended; it provides the required clang/LLVM toolchain and the `xcode-select` command.*

### 1.3 Homebrew (Apple Silicon)

```bash

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to your PATH (Apple Silicon default)

echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```bash

### 1.4 Core Development Packages

| Package | Purpose | Install command |
|---------|---------|-----------------|
| `bison` (≥ 3.0) | Generates parser files for Wine’s `configure` scripts. | `brew install bison` |
| `mingw-w64` | Cross‑compiler for Windows PE binaries. | `brew install mingw-w64` |
| `meson` | Build system used by Wine’s `configure` script. | `brew install meson` |
| `pkg-config` | Resolves library dependencies. | `brew install pkg-config` |
| `git` | Version control. | `brew install git` |
| `python3` + `pip` | Scripting, CI helpers. | `brew install python` |
| `wget` / `curl` | Downloads for source tarballs. | `brew install wget curl` |
| `jq` | JSON parsing in scripts. | `brew install jq` |
| `git-lfs` | Large binary handling (optional). | `brew install git-lfs` |
| `brew install gcenx/wine/cx-llvm` *(optional)* | Pre‑built patched clang/LLVM bottle (currently **unavailable** – see § 1.5). | — |
| `brew install gnutls` | TLS support for Wine networking. | `brew install gnutls` |
| `brew install molten-vk` | MoltenVK (Vulkan‑to‑Metal) runtime. | `brew install molten-vk` |
| `brew install sdl2` | Simple DirectMedia Layer – used by some Wine components. | `brew install sdl2` |
| `brew install freetype` | Font rendering for Wine. | `brew install freetype` |
| `brew install gnutls` | TLS library used by Wine. | `brew install gnutls` |

> **⚠️ Important:** The `gcenx/wine/cx-llvm` bottle (the pre‑built patched clang/LLVM) is **currently unavailable** (see issue #51). The recommended path is to **build a 64‑bit‑only Wine** using the **standard Apple/Homebrew clang** (see § 1.5).  

### 1.5 Building a 64‑bit‑only Wine (the recommended path)

The Endfield game is **64‑bit only**; therefore a **win32on64** compiler is unnecessary. The steps below reproduce the **sarimarton** recipe (adapted for current Homebrew packages).

```bash

# 1️⃣  Prepare environment

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix clang)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14   # avoids linker errors on newer SDKs
export BUILDROOT="${PWD}/build"
export INSTALLROOT="${PWD}/install"

# 2️⃣  Clone the CrossOver source (replace <VERSION> with the version you target)

mkdir -p "${BUILDROOT}/wine64"
cd "${BUILDROOT}/wine64"
git clone --depth 1 --branch <VERSION> https://github.com/codeweavers/crossover-source.git
cd crossover-source

# 3️⃣  Configure & build (64‑bit only)

CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
./configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --disable-capi --disable-dbus --disable-inotify --disable-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)

# 4️⃣  Build the 32‑on‑64 tree (optional, only if you need 32‑bit support)

mkdir -p "${BUILDROOT}/wine32on64"
cd "${BUILDROOT}/wine32on64"
CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
./configure --enable-win32on64 --with-wine64="${BUILDROOT}/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```python

**Key points**

- The `./configure` script **does not** set `--host`/`--build` triples; it uses the host’s native toolchain.  
- The build produces `wine64` and `wine32on64` binaries in `usr/local/bin/`.  
- The resulting Wine is **x86_64** (runs under Rosetta 2 on Apple Silicon). The `#ifdef __x86_64__` guard in dw‑proton’s int3 hack will therefore compile.  

### 1.6 Verifying the Build

```bash

# Verify that the binary is 64‑bit and runs under Rosetta

file "$(brew --prefix clang)/bin/clang++"   # should show x86_64
arch -x86_64 /usr/local/bin/wine64 --version   # should succeed
```bash

If the binary crashes immediately with a “illegal instruction” error, double‑check that **bison ≥ 3.0** is on your `$PATH` (Homebrew’s `bison` is 3.8 as of 2026‑09‑23).

---  

## 2. Coding Standards & Guidelines

| Area | Rule |
|------|------|
| **Language** | Primary languages: **Swift** (patcher‑app), **Bash** (scripts), **Python** (CI helpers). No C/C++ in the repo – all Wine patches are applied via scripts. |
| **File naming** | Lower‑snake_case for scripts (`swap-into-crossover.sh`), PascalCase for Swift classes (`FineWinePatcher.swift`). |
| **Indentation** | 4 spaces per indent, no tabs. |
| **Line length** | ≤ 100 characters; wrap lines at logical breaks. |
| **Comments** | Use `///` for Swift, `#` for Bash/Python. Keep comments concise, explain *why* not *what*. |
| **Formatting** | Run `swift format` on Swift files, `black` on Python, `prettier` on Markdown. CI enforces this. |
| **Error handling** | Use `set -e` in Bash scripts; propagate errors with `&&` or `|| exit 1`. |
| **Logging** | Use `CX_LOG` (defined in `scripts/01-capture-failure.sh`) for structured logs. Do **not** rely on `WINEDEBUG` alone – it is overwritten by CrossOver’s wrapper. |
| **Versioning** | Follow Semantic Versioning (MAJOR.MINOR.PATCH). Update `CHANGELOG.md` for every release. |
| **Dependency management** | Pin Homebrew formulae via `brew autorenew` and lock versions in `brew.txt` (generated by `brew bundle`). |
| **Security** | All binaries must be **ad‑hoc signed** (`codesign --force --sign -`) after any binary swap. Do **not** ship signed DLLs from the patcher payload. |

### 2.1 Linting & Formatting

- **Swift** – `swift format` (run automatically on PR).  
- **Bash** – `shellcheck` (CI step).  
- **Python** – `ruff` (fast linter) + `black`.  

Add the following to `.github/workflows/ci.yml` (see § 6) to enforce formatting:

```yaml
- name: Format code
  run: |
    swift format --in-place --all .
    black -l 100 .
    ruff check --fix .
```text

---  

## 3. Project Structure & Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions CI/CD
├─ docs/                         # Markdown documentation (this repo)
├─ patches/                      # Wine patch files (LGPL‑2.1)
├─ scripts/                      # Build, swap, bottle, launch helpers
├─ patcher-app/                  # SwiftUI GUI (patcher‑app)
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ModChain.swift
│   │   │   ├─ ModChainTests.swift
│   │   └─ ContentView.swift
│   └─ Resources/
├─ patcher-app/README.md
├─ patcher-app/Tests/
├─ patcher-app/Info.plist
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj
├─ patcher-app/Endfield_FineWine.xcodeproj

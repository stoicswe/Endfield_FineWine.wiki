# Endfield_FineWine Development Documentation

> **Status:** ✅ Working (2026‑09‑23)  
> **Target Platform:** Apple Silicon macOS (M‑series)  
> **Core Engine:** Unity 2021 IL2CPP (not Unreal 5)  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
  - 2.1 Prerequisites  
  - 2.2 Installing Homebrew & System Tools  
  - 2.3 Building CrossOver Wine (win64 / win32on64)  
  - 2.4 Building FineWine Runtime  
  - 2.5 Patching & Deploying into CrossOver  
3. [Coding Standards & Guidelines](#coding-standards--guidelines)  
  - 6.1 Naming & Formatting  
  - 6.2 Language‑Specific Rules  
  - 6.3 Documentation & Linting  
4. [Project Structure & Architecture](#project-structure--architecture)  
  - 6.1 Directory Layout  
  - 6.4 Core Modules & Responsibilities  
  - 6.4 Architecture Diagram (textual)  
5. [Testing Procedures](#testing-procedures)  
  - 6.1 Unit & Integration Tests  
  - 6.2 Performance Benchmarks  
  - 6.3 Regression & Milestone Tests  
  - 6.4 Running Tests  
7. [CI/CD Pipeline](#ci-cd-pipeline)  
  - 7.1 GitHub Actions Overview  
  - 7.2 Build Stages  
  - 7.3 Artifact Publishing  
  - 7.4 Release Process  
8. [Contribution Guidelines](#contribution-guidelines)  
  - 7.1 Forking & Branching  
  - 7.2 Commit Message Conventions  
  - 7.4 Code Review Checklist  
  - 7.5 Maintainer Contact  
8. [Debugging & Troubleshooting](#debugging--troubleshooting)  
  - 7.1 Logging & Debug Channels  
  - 7.2 Common Failure Modes & Fixes  
  - 7.3 Debugging Tools & Commands  
9. [Build & Release Process](#build--release-process)  
  - 8.1 Wine Build Pipeline  
  - 8.2 FineWine Runtime Build  
  - 8.3 Packaging & Signing  
  - 8.4 Release Cycle  
10. [Code Review Procedures](#code-review-procedures)  
10. [Links to Development Tools](#links-to-development-tools)  

---  

## 1. Overview

Endfield_FineWine is a **custom‑patched CrossOver Wine** build that enables **Arknights: Endfield** to run on Apple Silicon macOS. The project solves three core problems:

1. **VMProtect/TenProtect “tpshell” protector** (`EndfieldBase.dll`) – Rosetta 2 exception‑handling bugs.  
2. **ACE (Anti‑Cheat Expert) anti‑cheat** – missing `ntoskrnl.exe` kernel exports and timing‑sensitive `NtDelayExecution`.  
3. **Graphics rendering** – DX11 via **DXMT** or **D3DMetal**, with optional **GPTK4** upgrade.

All fixes are **user‑space patches** (no kernel driver, no kernel‑mode code). The project follows a **de‑risking roadmap** (milestones 0‑13) and is fully automated via CI/CD.

---  

## 2. Development Environment Setup

### 2.1 Prerequisites

| Requirement | Minimum Version | Notes |
|-------------|----------------|-------|
| macOS | 15 (Sequoia) or newer | Apple Silicon (M1/M2/M3/M4) required for native ARM64 Wine; Rosetta 2 required for x86_64 builds. |
| Xcode Command Line Tools | 15.x | `xcode-select --install` |
| Homebrew | latest | `/opt/homebrew` on Apple Silicon |
| Python | 3.11+ | Used for scripts (`scripts/…`). |
| Git | latest | For cloning the repo. |
| `clang`/`llvm` | CodeWeavers‑patched version (see `scripts/build-wine.sh`) | Stock Homebrew `clang` **cannot** build `--enable-win32on64`. |
| `bison` | ≥ 3.0 | Homebrew `bison` must be first on `$PATH`. |
| `meson`, `ninja`, `pkg-config` | latest | Required for Wine build system. |
| `wineboot`, `wineserver` | part of Wine build output | Not installed manually. |

### 2.2 Installing Homebrew & System Tools

```bash

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to PATH (Apple Silicon)

echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# Install required packages

brew install \
    bison \
    mingw-w64 \
    pkg-config \
    meson \
    ninja \
    pkgconf \
    clang \
    llvm \
    gnutls \
    freetype \
    sdl2 \
    gphoto2 \
    krb5 \
    sane-backends \
    git \
    python3 \
    jq \
    jq \
    wget \
    curl \
    openssl@3
```bash

### 2.3 Building CrossOver Wine (win64 / win32on64)

> **Note:** The official CrossOver source tarball (`crossover-sources-26.3.0.tar.gz`) is hosted at `media.codeweavers.com`. Use a browser to download it; automated `curl` fetches are blocked by a 403.

#### 2.3.1 Clone the CrossOver source

```bash
git clone https://github.com/Gcenx/winecx.git
cd winecx
git checkout crossover-wine   # branch that matches CrossOver 26.x
```bash

#### 2.3.4 Configure & Build (x86_64 under Rosetta)

```bash

# Export the required environment variables (adjust paths as needed)

export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14   # avoids linker errors
export BUILDROOT="${PWD}/build"
export INSTALLROOT="${PWD}/install"

# Create build directories

mkdir -p "${BUILDROOT}/wine64" "${BUILDROOT}/wine32on64"

# 64‑bit build (the one we need for Endfield)

cd "${BUILDROOT}/wine64"
mkdir -p "${BUILDROOT}/wine64"
cd "${BUILDROOT}/wine64"

# Configure – note the `--enable-win64` flag

../configure \
    --enable-win64 \
    --with-vulkan \
    --disable-tests \
    --without-alsa \
    --without-capi \
    --without-dbus \
    --without-inotify \
    --without-oss \
    --without-pulse \
    --without-udev \
    --without-usb \
    --without-v4l2 \
    --without-gsm \
    --without-quicktime \
    --without-x

# Build (use all CPU cores)

make -j$(sysctl -n hw.ncpu)
```bash

#### 2.3.4 Build 32‑bit on 64‑bit (win32on64)

```bash
cd "${BUILDROOT}/wine32on64"
mkdir -p "${BUILDROOT}/wine32on64"
cd "${BUILDROOT}/wine32on64"

# Use the already‑built 64‑bit tree as the Wine base

../configure \
    --enable-win32on64 \
    --with-wine64="${BUILDROOT}/wine64" \
    --without-cms \
    --without-openal \
    --without-gstreamer \
    --without-gphoto \
    --without-krb5 \
    --without-sane \
    --without-vulkan \
    --disable-vulkan_1 \
    --disable-winevulkan \
    --disable-tests

make -j$(sysctl -n hw.ncpu)
```bash

#### 2.3.5 Verify the Build

```bash

# Verify that the binaries are executable and signed

file "${BUILDROOT}/wine64/wine64"
file "${BUILDROOT}/wine32on64/wine32on64"

# Quick sanity check – run wineboot (will exit 0 if the prefix is clean)

wineboot --init
```bash

### 2.4 Building FineWine Runtime

```bash

# Clone the FineWine repo (if not already present)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the runtime (this creates a self‑contained Wine prefix)

./scripts/build-finewine-runtime.sh
```javascript

The script:

1. Clones Wine 11.21 (or newer) into `build/finewine-runtime`.  
2. Applies ARM64 patches (`patches/ARM`) and runtime patches (`patches/runtime`).  
3. Builds Wine for **arm64ec** (Windows ARM64) and **ARM64X** (x86_64 under Rosetta).  
4. Packages the runtime into `build/finewine-runtime` with a `runtime.json` manifest.  

### 2.5 Patching & Deploying into CrossOver

The **official deployment flow** is implemented in `scripts/swap-into-crossover.sh`. The steps are:

```bash

# 1. Create a copy of the installed CrossOver.app

ditto --noextattr --noqtn /Applications/CrossOver.app \
      /Applications/CrossOver_Endfield_Patch.app

# 2. Swap the patched Wine binaries into the copy

./scripts/swap-into-crossover.sh \
    --app /Applications/CrossOver_Endfield_Patch.app \
    --bottle "Arknights Endfield" \
    --mod-chain \
    --bottles-root "$HOME/Library/Application Support/CrossOver/Bottles"

# 3. Re‑sign the bundle (ad‑hoc signature required on Apple Silicon)

codesign --force --deep --sign - /Applications/CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```text

**Key points**

- The **app bundle identifier** must be changed to `com.codeweavers.CrossOvEF` (25‑character length).  
- The **bottle** (`Arknights Endfield`) must already exist; the script will create it if missing.  
- The **`CX_GRAPHICS_BACKEND`** is set via the bottle’s `cxbottle.conf` (default `d3dmetal`).  

---  

## 3. Coding Standards & Guidelines

### 6.1 Naming & Formatting

| Element | Convention |
|---------|------------|
| **Source files** | `snake_case.c` for C, `PascalCase.swift` for Swift, `snake_case.py` for Python. |
| **Classes / structs** | `PascalCase` (e.g., `PatcherEngine`). |
| **Functions / variables** | `snake_case` (C/C++), `snake_case` (Python). |
| **Macros** | `UPPER_SNAKE_CASE`. |
| **Constants** | `UPPER_SNAKE_CASE` (e.g., `CX_GRAPHICS_BACKEND`). |
| **Comments** | Doxygen‑compatible (`/** … */`). |
| **Line length** | ≤ 120 characters (clang‑format). |
| **Indentation** | 4 spaces (no tabs). |

### 6.2 Language‑Specific Rules

| Language | Linter / Formatter | Additional Rules |
|----------|------------------|-----------------|
| **C / C++** | `clang-format -style=file` (`.clang-format`) | - No `goto`. <br> - Use `const` for output parameters. <br> - Prefer `static inline` for tiny helpers. |
| **Swift** | `swiftformat` | - Use `@available` for version checks. <br> - Keep `@discardableResult` for functions that return values that are ignored. |
| **Python** | `flake8`, `black` | - No `import *`. <br> - Use type hints (`def foo(x: int) -> int:`). |
| **Shell scripts** | `shellcheck` | - Use `set -euo pipefail`. <br> - Avoid hard‑coded paths; use `$HOME`/`$PWD`. |

### 6.2 Documentation & Linting

*

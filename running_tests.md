# Endfield_FineWine Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)  
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)  
3. [Project Structure and Architecture](#project-structure-and-architecture)  
4. [Testing Procedures](#testing-procedures)  
5. [CI/CD Pipeline](#ci-cd-pipeline)  
6. [Contribution Guidelines](#contribution-guidelines)  
7. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)  
8. [Build and Release Processes](#build-and-release-processes)  
9. [Code Review Procedures](#code-review-procedures)  
10. [Links to Development Tools](#links-to-development-tools)  

---  

## Development Environment Setup

### 1. System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **OS** | macOS 15 (Sequoia) or newer | macOS 15 (Sequoia) |
| **CPU** | Apple Silicon (M1/M2/M3/M4) | Apple Silicon M4 Pro (12‑core) |
| **RAM** | 16 GB unified memory | 24 GB unified memory |
| **Disk** | 10 GB free for source & build artifacts | 20 GB free |
| **Xcode Command Line Tools** | `xcode-select --install` | latest Xcode 15.x |
| **Homebrew** | installed | latest version |
| **Python 3.11+** | optional (for scripts) | latest |

### 2. Install Core Tools

```bash

# Install Xcode command‑line tools

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install \
    bison \
    mingw-w64 \
    meson \
    pkg-config \
    freetype \
    gnutls \
    molten-vk \
    sdl2 \
    gphoto2 \
    krb5 \
    sane-backends \
    gst-plugins-base \
    libpng \
    mpg123 \
    glslang \
    git \
    python3 \
    jq \
    wget \
    unzip
```python

### 3. Build the Patched CrossOver Wine

> **Important:** The DIY FOSS build uses a **64‑bit‑only** Wine under Rosetta 2.  
> The `win32on64` compiler is **not required** for Arknights: Endfield (64‑bit only).

```bash

# Clone the CrossOver source (replace <VERSION> with the target release)

git clone https://github.com/CodeWeavers/crossover-source.git
cd crossover-source
git checkout <VERSION>   # e.g. 26.3.0

# Create a build directory

mkdir -p build && cd build

# Export the compiler and environment variables (adjust paths if needed)

export CC="$(brew --prefix gcenx/wine/cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14   # avoids linker errors on Apple Silicon
export BUILDROOT="${PWD}/build"
export INSTALLROOT="${PWD}/install"

# Build the 64‑bit tree

mkdir -p wine64 && cd wine64
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)

# Build the 32‑on‑64 tree (optional, not needed for Endfield)

mkdir -p wine32on64 && cd wine32on64
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto \
  --without-krb5 --without-sane --without-vulkan --disable-vulkan_1 \
  --disable-winedbg --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)

# Install and strip quarantine

sudo xattr -r -d com.apple.quarantine install/
```bash

> **Note:** If `bison` is older than 3.0, reinstall it (`brew reinstall bison`) and ensure it is first on `$PATH`.

### 4. Build the Patched CrossOver Application

```bash

# Copy the original CrossOver.app to a staging folder

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# Run the swap script (this will replace the Wine binaries and re‑sign the bundle)

./scripts/swap-into-crossover.sh \
    --app /Applications/CrossOver_Endfield_Patch.app \
    --bottle "Arknights Endfield" \
    --backend d3dmetal \
    --graphics d3dmetal \
    --dlss off \
    --msync on
```text

The script performs the following steps:

1. **Creates a copy** of the original CrossOver bundle.  
2. **Swaps** the patched `wine64`, `wine32on64`, `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into the copy.  
3. **Adds** the required `@loader_path/../../../lib64` rpath to `ntdll.so`.  
4. **Re‑signs** the bundle ad‑hoc (`codesign --force --sign -`).  
5. **Removes** the quarantine attribute (`xattr -drs com.apple.quarantine`).  

All steps are idempotent; re‑running the script on a clean copy has no side effects.

### 5. Verify the Build

```bash

# Verify the patched bundle can launch a trivial app

open /Applications/CrossOver_Endfield_Patch.app

# If the app opens without a “damaged” dialog, the signature is valid.

```text

If you see a “damaged” dialog, re‑run the **Verified recipe** (see the *Verified recipe* section in the *Code‑signing* documentation) and ensure the bundle has no `com.apple.provenance` xattr.

---  

## Coding Standards and Guidelines

### 1. General Principles

| Principle | Description |
|-----------|-------------|
| **Readability** | Prefer clear, self‑documenting names. Functions ≤ 30 LOC, modules ≤ 200 LOC. |
| **Consistency** | Follow the existing style of the repository (indentation 4 spaces, no trailing whitespace). |
| **Explicitness** | Do not rely on implicit defaults; add comments where the intent is non‑obvious. |
| **Fail Fast** | Return early on invalid input; use `assert` or explicit checks in development builds. |
| **No Magic Numbers** | Use named constants or enums instead of literals. |

### 2. Naming Conventions

| Type | Convention |
|------|------------|
| **Modules / Packages** | `lowercase_with_underscores` (e.g., `patcher_app`, `scripts`) |
| **Classes / Types** | `PascalCase` (e.g., `PatcherEngine`) |
| **Functions / Variables** | `snake_case` (e.g., `apply_mod_chain`) |
| **Constants** | `UPPER_SNAKE_CASE` (e.g., `CX_GRAPHICS_BACKEND`) |
| **Constants for magic values** | Define in a dedicated `constants.py` module. |
| **File names** | `snake_case.py` for modules, `snake_case_test.py` for tests, `README.md` for docs. |

### 3. Commit Messages

- Use the **Conventional Commits** format: `type(scope): description`.  
- Example: `feat(patcher): add mod‑chain detection logic`.  
- Include a short **body** (max 72 characters) and an optional **footer** with references (`Closes #123`).  

### 4. Pull Request Workflow

1. **Fork** the repository and create a feature branch: `feature/<short‑description>`.  
2. **Write code** following the style guide.  
2. **Add unit tests** for any new functionality.  
3. **Run the CI pipeline** locally (`make test`).  
4. **Open a PR** with a clear description, link to relevant issue, and request review.  

### 5. Linting & Formatting

- **Pre‑commit hook** (`pre-commit`) runs `black`, `isort`, and `flake8`.  
- CI enforces the same checks; any failure blocks the merge.  

### 6. Documentation

- All public functions must have a docstring following the **NumPy style**.  
- README files are required for each top‑level directory.  
- Update `CHANGELOG.md` for every release (use `towncrier` if available).  

---  

## Project Structure and Architecture

```text
Endfield_FineWine/
│
├─ .github/                     # GitHub Actions workflows, issue templates
├─ docs/                         # Full technical documentation (markdown)
│   ├─ 00-executive-summary.md
│   ├─ 01-ace-anticheat-and-endfield.md
│   ├─ 02-dwproton-ace-patches.md
│   ├─ 03-crossover-wine-architecture.md
│   ├─ 04-building-crossover-wine.md
│   ├─ 05-known-issues-and-references.md
│   ├─ 06-experiment-plan.md
│   ├─ 07-load-ordering-and-chaining.md
│   ├─ 08-patcher-integration-plan.md
│   └─ ... (other numbered sections)
├─ patches/                      # Wine patches (LGPL‑2.1)
│   ├─ x64/
│   │   ├─ stage1-macos/
│   │   └─ stage2-dwproton/
│   └─ README.md
├─ scripts/                      # Build, swap, bottle, launch, capture helpers
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   └─ ... (other utility scripts)
├─ patcher-app/                  # GUI (SwiftPM) and engine (PatcherEngine.swift)
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ModChain.swift
│   │   │   └─ PatcherEngine.swift
│   │   └─ ContentView.swift
│   ├─ Tests/
│   │   └─ ModChainTests.swift
│   └─ README.md
├─ mod-injection/                # Research notes, experiments, references
│   ├─ 01-xxmi-efmi-mod-loading.md
│   ├─ 02-wine-dll-loading-and-mod-dlls.md
│   ├─ 03-crossover-backend-landscape.md
│   ├─ 04-dwproton-and-related-patches.md
│   ├─ 05-known-issues-and-references.md
│   ├─ 06-experiment-plan.md
│   ├─ 07-load-ordering-and-chaining.md
│   └─ 08-patcher-integration-plan.md
├─ mod-injection/                # (symlink or separate repo) – see above
├─ references.md                 # Consolidated bibliography
└─ README.md                     # High‑level overview, quick‑start guide
```bash

### 6. Core Modules

| Module | Responsibility |
|--------|----------------|
| **patches/** | Contains all Wine‑level patches (int3 hack, ntoskrnl em‑backports, NtDelayExecution QPC, etc.). |
| **scripts/** | Shell utilities for building Wine, swapping binaries, creating bottles, launching the game, and capturing logs. |
| **patcher-app/** | The **FineWine Patcher** GUI (SwiftPM) and its engine (`PatcherEngine.swift`). Handles the mod‑chain configuration, d3dx.ini editing, and verification. |
| **mod-injection/** | Research notes, experiment plans, and reference material for mod‑loading (XXMI, EFMI, 3DMigoto). |
| **docs/** | Full technical documentation, experiment plans, and architecture details. |
| **mod-injection/** (research sub‑package) | Detailed analysis of XXMI/ EFMI injection mechanics, load ordering, and backend compatibility. |

### 7. Architecture Overview

```html
+-------------------+        +-------------------+
|  Development      |        |  CI/CD (GitHub)   |
|  Environment      |<------>|  (build, test,   |
|  (macOS, Homebrew) |        |   release)        |
+-------------------+        +-------------------+
          |                         |
          |  Source code & scripts  |
          v                         v
+-----------------------------------------------+
|               Endfield_FineWine               |
|                                               |
|  +-------------------+   +-------------------+ |
|  |   patches/        |   |   scripts/        | |
|  +-------------------+   +-------------------+ |
|  |  patcher-app/     |   |  mod-injection/   | |
|  +-------------------+   +-------------------+ |
|  |  docs/            |   |  references.md   | |
|  +-------------------+   +-------------------+ |
+-----------------------------------------------+
```text

- **Core runtime** runs a **patched CrossOver Wine** (x86_64 under Rosetta 2).  
- **Patcher‑app** modifies the bundle’s `d3dx.ini` and copies the required backend DLLs.  
- **Scripts** orchestrate the build‑swap‑sign‑launch cycle.  

---  

## Testing Procedures

### 1. Unit Tests

- **Framework:** `swift test` (XCTest) for Swift code in `patcher-app/Tests`.  
- **Coverage:** `swift test --coverage` → must achieve ≥ 85 % overall.  

### 2. Integration Tests

- **Automation:** `scripts/01-capture-failure.sh` and `scripts/launch-endfield.sh` are executed in a clean bottle.  
- **Success criteria:**  
  - Game reaches the login screen.  
  - No uncaught exceptions (`EXC_BAD_ACCESS`, `SIGSEGV`).  
  - Log files contain expected backend selection messages (`using d3d

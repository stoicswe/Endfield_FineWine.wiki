# Endfield_FineWine – Development Documentation

*Version 1.0 – 2026‑11‑11*  

---  

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)  
2. [Coding Standards & Guidelines](#2-coding-standards--guidelines)  
3. [Project Structure & Architecture](#3-project-structure--architecture)  
4. [Testing Procedures](#4-testing-procedures)  
5. [CI/CD Pipeline](#5-ci-cd-pipeline)  
7. [Contribution Guidelines](#7-contribution-guidelines)  
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)  
9. [Build & Release Process](#9-build--release-process)  
10. [Code Review Procedures](#10-code-review-procedures)  
10. [Links to Development Tools](#11-links-to-development-tools)  

---  

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **OS** | macOS 15 (Sequoia) or newer | macOS 15 (Sequoia) |
| **CPU** | Apple Silicon (M1/M2/M3/M4) | Apple Silicon (M4 Pro) |
| **Memory** | 16 GB unified RAM | 24 GB unified RAM |
| **Disk** | 10 GB free for source + build artifacts | 20 GB free |
| **Rosetta 2** | Required (x86_64 → arm64) | Installed (`softwareupdate --install-rosetta`) |
| **CrossOver** | 26.3 (or 27 Preview) | 26.3.0 (release) or 27.0.0.41303 (preview) |
| **Wine** | 11.0 (x86_64 under Rosetta) | 11.0‑13 (wine‑dwproton) |
| **Homebrew** | Required | Installed (`brew`) |
| **Xcode Command Line Tools** | Required (`xcode-select --install`) | Installed |

> **Note:** The project is **x86_64‑under‑Rosetta 2** on Apple Silicon. Native arm64 CrossOver builds are not supported yet; the int3‑hack (`#ifdef __x86_64__`) only compiles for the Rosetta‑translated Wine.

### 1.2 Prerequisite Packages

```bash

# Homebrew (Apple Silicon)

brew install \
    bison \
    mingw-w64 \
    pkg-config \
    clang \
    meson \
    freetype \
    gnutls \
    molten-vk \
    sdl2 \
    gphoto2 \
    gst-plugins-base \
    krb5 \
    sane-backends
```python

> **Important:** Homebrew’s `bison` must be **≥ 3.0** and must be first on `$PATH`. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 1.2 Building the Patched Wine

The project ships a **`scripts/build-wine.sh`** script that automates the entire build:

```bash

# 1) Clone the repo (or your fork)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2) Install dependencies (see 1.1)

# 3) Run the build script

./scripts/build-wine.sh all
```yaml

The script performs the following steps (high‑level):

| Step | Description |
|------|-------------|
| **deps** | Installs Homebrew dependencies (`bison`, `mingw-w64`, `meson`, etc.). |
| **fetch** | Downloads CrossOver 26.3 source tarball (`crossover-sources-26.3.0.tar.gz`). |
| **apply** | Applies all patches (`patches/x64/…`). |
| **configure** | Runs `./configure` with the appropriate flags (see `scripts/build-wine.sh` for exact arguments). |
| **build** | Compiles `wine64` and `wine32on64` using the patched clang/LLVM. |
| **package** | Strips quarantine, re‑signs the binaries, and produces a ready‑to‑use `wine64`/`wine32on64` bundle. |

#### 1.2.1 Key Build Flags

| Flag | Meaning |
|------|---------|
| `--enable-win64` | Build 64‑bit Wine (the only supported arch for this project). |
| `--with-vulkan` | Enable Vulkan support (required for DXVK). |
| `--disable-tests` | Skip building test suites (speed up CI). |
| `--without-alsa` / `--without-pulse` | Exclude optional audio back‑ends that are not needed for Endfield. |
| `CC=clang` / `CXX=clang++` | Use the patched clang/LLVM that ships with the CrossOver source. |
| `CROSSCFLAGS="-g -O2"` | Debug‑friendly optimisation level. |
| `LDFLAGS="-Wl,-headerpad_max_install_names"` | Prevents linker errors on macOS. |

### 1.3 Swapping the Patched Wine into CrossOver

The **`scripts/swap-into-crossover.sh`** script automates the swap:

```bash

# 1) Ensure you have a clean copy of CrossOver 26.3

ditto --noextattr --noqtn /Applications/CrossOver.app \
      /Applications/CrossOver_Endfield_Patch.app

# 2) Copy the three patched modules into the CrossOver bundle

./scripts/swap-into-crossover.sh \
    --app /Applications/CrossOver_Endfield_Patch.app \
    --bottle "Arknights Endfield" \
    --mods ntdll kernel32 ntoskrnl
```text

The script:

1. **Copies** `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into  
   `Contents/SharedSupport/CrossOver/lib/wine/`.
2. **Preserves** the original files as `*.cxorig` for rollback.
3. **Re‑signs** the patched bundle (`codesign --force --sign -`).
4. **Removes** the quarantine flag (`xattr -drs com.apple.quarantine`).

> **Important:** The script must run **after** the CrossOver app has been fully assembled and signed. Do **not** run it on a freshly downloaded CrossOver bundle.

### 1.4 Verifying the Swap

After the swap, launch the game via the patched CrossOver app:

```bash
open /Applications/CrossOver_Endfield_Patch.app

# In the bottle UI select "Arknights Endfield" → "Launch with DirectX 11"

```bash

If the game reaches the login screen, the swap succeeded. If you see a black screen or crash, consult the **Debugging & Troubleshooting** section.

---  

## 2. Coding Standards & Guidelines

| Area | Guideline |
|------|-----------|
| **Language** | C for Wine patches, Swift for the Patcher app, Bash for scripts. |
| **Naming** | `snake_case` for variables/functions, `PascalCase` for classes, `UPPER_SNAKE_CASE` for macros/constants. |
| **Comments** | Use `//` for inline comments; block comments (`/* … */`) for longer explanations. Keep comments up‑to‑date. |
| **Formatting** | `clang-format` with `-style=llvm` is mandatory. Run `clang-format -i` before committing. |
| **Error handling** | Use `errno` checks; propagate errors with `return` statements; avoid swallowing errors silently. |
| **Logging** | Use `CX_LOG` (defined in `include/logging.h`) for structured logs. Do **not** use `printf` directly. |
| **Magic numbers** | All numeric literals must be defined as named constants (`constexpr int kSomeValue = 42;`). |
| **TODO / FIXME** | Mark temporary work with `// TODO: …` or `// FIXME: …`. Remove before merging. |
| **Documentation** | All public functions must have Doxygen comments (`/** … */`). |
| **Versioning** | Follow Semantic Versioning (MAJOR.MINOR.PATCH). Update `VERSION` in `include/version.h`. |
| **License** | All source files must retain the LGPL‑2.1‑or‑later header. Do not add additional licensing headers. |

### 2.5 Linting & Static Analysis

- **`clang-tidy`** – enforce modern C++/C style, detect dead code, suggest fixes.  
- **`cppcheck`** – additional static analysis for C code.  
- **`swiftlint`** – enforce Swift style in the Patcher app.  

Add the following to `.github/workflows/ci.yml` (see CI/CD section) to enforce linting on every PR.

---  

## 3. Project Structure & Architecture

```python
Endfield_FineWine/
├─ .github/                     # GitHub Actions CI/CD
├─ .github/workflows/            # CI pipelines
├─ patches/                      # Wine patches (x64, ARM, etc.)
│   ├─ x64/
│   │   ├─ stage1-macos/         # Rosetta 2 signal fixes
│   │   └─ stage2-dwproton/      # dw-proton ACE patches
│   └─ ARM/
│       └─ stage1-macos/         # ARM‑specific fixes
├─ scripts/                      # Build, swap, capture, launch helpers
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   ├─ launch-endfield.sh
│   └─ 01-capture-failure.sh
├─ patcher-app/                  # FineWine Patcher GUI (SwiftPM)
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ PatcherEngine.swift
│   │   └─ ContentView.swift
│   └─ Tests/
│       └─ ModChainTests.swift
├─ docs/                         # Human‑readable documentation (this file)
│   ├─ 01-ace-anticheat-and-endfield.md
│   ├─ 02-dwproton-ace-patches.md
│   ├─ 03-crossover-wine-architecture.md
│   ├─ 04-building-crossover-wine.md
│   ├─ 05-swapping-into-crossover.md
│   ├─ 06-graphics-and-gptk.md
│   ├─ 06-rosetta-and-windows-spoofing.md
│   ├─ 06-experiment-plan.md
│   ├─ 06-experiment-plan.md
│   ├─ 06-experiment-plan.md
│   └─ 06-experiment-plan.md
├─ patches/                      # (duplicate for convenience, see above)
├─ patches/README.md             # inventory of patches, provenance, and notes
├─ scripts/README.md             # usage guide for all scripts
├─ patcher-app/README.md         # Patcher app build & usage guide
├─ docs/                         # Detailed design docs (this file)
│   ├─ 01-ace-anticheat-and-endfield.md
│   ├─ 02-dwproton-ace-patches.md
│   ├─ 03-crossover-wine-architecture.md
│   ├─ 04-building-crossover-wine.md
│   ├─ 05-swapping-into-crossover.md
│   ├─ 06-graphics-and-gptk.md
│   ├─ 06-rosetta-and-windows-spoofing.md
│   ├─ 06-experiment-plan.md
│   └─ 06-experiment-plan.md
├─ references.md                 # Consolidated source list
└─ README.md                     # Quick‑start guide (see Installation.md)
```text

### 3.1 Key Architectural Components

| Component | Role | Primary Files |
|---------|------|--------------|
| **Patched Wine** | Provides the Wine runtime with the anti‑cheat and Rosetta fixes. | `patches/x64/…`, `scripts/build-wine.sh`, `build/…` |
| **CrossOver App** | Commercial Wine wrapper; the target of the patch swap. | `CrossOver.app` (original), `CrossOver_Endfield_Patch.app` (patched) |
| **Bottle** | Isolated Wine prefix for Endfield; contains `cxbottle.conf`, `user.reg`, etc. | `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/` |
| **ACE (Anti‑Cheat Expert)** | Kernel driver (`ACE-BASE.sys`) + user‑mode components. Patched via dw‑proton backports. | `patches/x64/stage2-dwproton/ace-core/…` |
| **Patcher App** | GUI tool that automates the swap, signs the bundle, and offers a UI for mod‑chain configuration. | `patcher-app/` (SwiftPM) |
| **Mod‑Chain (EFMI)** | Optional mod loader that uses the `proxy_d3d11` chain to route D3D11 calls. | `patches/x64/stage2-dwproton/ace-core/0010` (MDL/section‑view patches) |
| **Launcher** | Gryphline launcher (`Launcher.exe`) – CEF/QtWebEngine based; black‑margin bug fixed in stage 1. | `scripts/01-capture-failure.sh`, `patches/x64/stage1-macos/0009` |

---  

## 4. Testing Procedures

### 4.1 Test Types

| Type | Description | How to Run |
|------|-------------|------------|
| **Unit Tests** | Verify individual C functions (e.g., `signal_x86_64.c`, `ntoskrnl.c`). | `make check` (uses `ctest`). |
| **Integration Tests** | End‑to‑end launch of Endfield via the patched CrossOver app, with ACE enabled. | `./scripts/launch-endfield.sh` (direct) or via the Gryphline launcher. |
| **Regression Tests** | Verify that a previously working configuration still works after a patch. | Use `scripts/01-capture-failure.sh` with `WINEDEBUG=+ntoskrnl,+module,+loaddll`. |
| **Performance / Stress Tests** | Run Endfield for extended periods (e.g., 30 min) while monitoring CPU, memory, GPU, and swap usage. | `top`, `htop`, `vm_stat`, `ioreg -c IOAccelerator`, `scripts/01-capture-failure.sh`. |
| **Cross‑Platform Tests** | Verify that the same bottle works on x86_64 (Rosetta) and on ARM

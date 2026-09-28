# Endfield_FineWine – Development Documentation

*Version: 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
3. [Project Structure & Architecture](#project-structure--architecture)  
4. [Coding Standards & Guidelines](#coding-standards--guidelines)  
5. [Build & Release Process](#build--release-process)  
6. [CI/CD Pipeline](#ci-cd-pipeline)  
7. [Testing Procedures](#testing-procedures)  
8. [Debugging & Troubleshooting](#debugging--troubleshooting)  
9. [Contribution Guidelines](#contribution-guidelines)  
10. [Code Review Procedure](#code-review-procedure)  
11. [Links to Development Tools](#links-to-development-tools)  
12. [References](#references)  

---  

## 1. Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity IL2CPP game protected by VMProtect/TenProtect and the **ACE** anti‑cheat) to run on **Apple Silicon macOS** via a **custom‑patched CrossOver Wine**.  

Key points:  

- The project **does not redistribute** CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself.  
- All patches are **LGPL‑2.1‑or‑later** (Wine) or **MIT** (scripts & docs).  
- The core of the solution is a **two‑stage fix**:  
  1. **Stage 1** – Resolve the Rosetta 2 exception‑handling bug that prevents the VMProtect/TenProtect protector from running.  
  2. **Stage 2** – Apply the **dw‑proton** anti‑cheat patches (ntoskrnl back‑ports, int3‑stub, QPC timing) to get past ACE.  

The roadmap is deliberately **de‑risked**: each milestone produces concrete evidence before moving to the next, more expensive step.  

---  

## 2. Development Environment Setup

### 2.1 Prerequisites

| Component | Minimum version | Installation command |
|-----------|----------------|----------------------|
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) | System Update |
| **Apple Silicon** (M‑series) | – | – |
| **Rosetta 2** | – | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | <https://www.codeweavers.com/crossover> |
| **Xcode Command Line Tools** | – | `xcode-select --install` |
| **Homebrew** | – | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Bison** | ≥ 3.0 (system bison 2.3 is too old) | `brew install bison` |
| **Clang/LLVM** | CodeWeavers‑patched version (see § 2.3) | `brew install gcenx/wine/cx-llvm` **or** compile bundled clang/llvm from the CrossOver source tarball |
| **Meson** | – | `brew install meson` |
| **pkg‑config** | – | `brew install pkg-config` |
| **Git** | – | `brew install git` |
| **Additional runtime libs** | – | `brew install freetype gnutls molten-vk sdl2` |

> **NOTE** – The `cx-llvm` bottle is currently unavailable (GitHub issue #51). If you cannot install it, clone the CrossOver source tarball and compile the bundled `clang/llvm` + `clang/clang` manually (see § 2.3).  

### 2.2 Environment Variables (recommended)

```bash

# Ensure the patched clang is first on PATH

export PATH="/opt/homebrew/opt/gcenx/wine/cx-llvm/bin:$PATH"

# Rosetta 2 execution mode (required for x86_64 Wine)

export CC="arch -x86_64 clang"
export CXX="arch -x86_64 clang++"

# Build root (adjust as needed)

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 2.3 Building the Patched Wine (x86_64 under Rosetta)

The **recommended** build path sidesteps the missing `win32on64` compiler:

```bash

# 1️⃣ Clone the repo (your fork or the upstream mirror)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2️⃣ Build deps (bison, mingw-w64, meson, etc.)

./scripts/build-wine.sh deps

# 3️⃣ Fetch CrossOver 26.3 source (the Wine version used by the app)

./scripts/build-wine.sh fetch

# 4️⃣ Apply all patches (24 verified patches)

./scripts/build-wine.sh apply

# 5️⃣ Configure (64‑bit only, under Rosetta)

./scripts/build-wine.sh configure

# 6️⃣ Build (takes ~20‑60 min on an M4)

./scripts/build-wine.sh build
```bash

**Result:** a minimal `wine64` binary located in `build/wine-build64/usr/local/bin/`.  

### 2.4 Verifying the Build

```bash

# Run a simple test program

wine64 --version

# Expected output: Wine 11.0 (or later) – the exact version depends on the source tarball.

```bash

If the command fails with “bison version too old”, ensure `bison` is first on `$PATH`:

```bash
which bison   # should point to /opt/homebrew/opt/bison/bin/bison
```bash

---  

## 3. Project Structure & Architecture

```yaml
Endfield_FineWine/
├─ .github/
│   └─ workflows/
│       ├─ build.yml          # CI: build Wine, run tests (none)
│       ├─ nightly.yml        # Nightly build of patched Wine
│       └─ update-wiki.yml    # Generate wiki from docs
├─ docs/
│   ├─ 00-EXECUTIVE-SUMMARY.md
│   ├─ 01-ACE-ANTICHEAT-AND-ENDFIELD.md
│   ├─ 02-DWPROTON-ACE-PATCHES.md
│   ├─ 03-CROSSOVER-WINE-ARCHITECTURE.md
│   ├─ 04-BUILDING-CROSSOVER-WINE.md
│   ├─ 05-SWAPPING-INTO-CROSSOVER.md
│   ├─ 06-GRAPHICS-AND-GPTK.md
│   ├─ 07-ROSETTA-AND-WINDOWS-SPOOFING.md
│   ├─ 08-RISKS-UNKNOWN-OPEN-QUESTIONS.md
│   ├─ 08-IMPLEMENTATION-ROADMAP.md
│   ├─ 08-IMPLEMENTATION-ROADMAP.md
│   ├─ 09-IMPLEMENTATION-ROADMAP.md
│   ├─ 10-MILESTONE-1-RESULTS.md
│   ├─ 11-LINUX-VS-MACOS-COMPARISON.md
│   ├─ 12-STAGE1-PROTECTOR-FAULT.md
│   ├─ 13-WORKING-SOLUTION.md
│   ├─ 14-PERFORMANCE-ON-16GB-MACS.md
│   └─ references.md
├─ patches/
│   ├─ stage1-macos/          # Rosetta 2 signal fixes
│   ├─ stage2-dwproton/       # dw‑proton anti‑cheat patches
│   └─ README.md
├─ scripts/
│   ├─ build-wine.sh          # deps → fetch → apply → configure → build
│   ├─ swap-into-crossover.sh # copy CrossOver, replace modules, re‑sign
│   ├─ create-bottle.sh       # create the “Arknights Endfield” bottle
│   ├─ launch-endfield.sh     # launch with DirectX 11, debug logging
│   ├─ 01-capture-failure.sh  # capture logs for failure analysis
│   └─ README.md
├─ patcher-app/
│   └─ README.md              # GUI wrapper (SwiftPM)
├─ .gitignore
└─ README.md
```text

- **`docs/`** – All architectural, procedural, and troubleshooting information.  
- **`patches/`** – Source of the Wine patches (LGPL‑2.1).  
- **`scripts/`** – All automation (build, swap, bottle creation, launch, log capture).  
- **`patcher-app/`** – The SwiftUI “FineWine Patcher.app” that can apply graphics payloads (GPTK4, DXMT, etc.) but **does not** replace the Wine binaries.  

---  

## 4. Coding Standards & Guidelines

| Area | Guideline |
|------|-----------|
| **Indentation** | 4 spaces per level; no tabs. |
| **Naming** | `snake_case` for variables/functions, `PascalCase` for classes, `UPPER_SNAKE_CASE` for macros/constants. |
| **Comments** | Use `//` for inline comments; block comments for large sections. Keep comments up‑to‑date with code. |
| **Error handling** | Prefer `return` with an error code; avoid `assert` in production builds. |
| **Logging** | Use `WINEDEBUG` channels (`+process`, `+seh`, `+module`, `+loaddll`, `+relay`). Do **not** rely on `WINEDEBUG` environment variable – CrossOver overwrites it. |
| **Commit messages** | Follow Conventional Commits (`type(scope): description`). Example: `feat(wine): add int3 spoof for tpshell`. |
| **Branching** | Work on short‑lived feature branches (`feature/<ticket‑id>-short‑description`). Rebase onto `main` before PR. |
| **Documentation** | All public functions must have a docstring; update `README.md` and relevant `docs/` files when API changes. |
| **License headers** | Every source file must contain the appropriate SPDX identifier (`SPDX-License-Identifier: LGPL-2.1-or-later` for Wine patches, `MIT` for scripts). |

---  

## 5. Build & Release Process

### 5.1 Build Pipeline (local)

1. **Environment** – Run `./scripts/setup-env.sh` (creates `$BUILDROOT`, `$INSTALLROOT`, sets env vars).  
2. **Dependencies** – `./scripts/build-wine.sh deps`.  
3. **Fetch source** – `./scripts/build-wine.sh fetch`.  
4. **Apply patches** – `./scripts/build-wine.sh apply`.  
5. **Configure** – `./scripts/build-wine.sh configure`.  
6. **Build** – `./scripts/build-wine.sh build`.  

The resulting binaries are placed under `build/wine-build64/usr/local/bin/`.  

### 5.2 Deploying into CrossOver

```bash

# 1️⃣ Make a copy of the installed CrossOver.app (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Run the swap script (it does the module copy, rpath fix, and re‑signs)

./scripts/swap-into-crossover.sh
```text

The script:

- Copies the original CrossOver bundle.  
- Replaces `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` with the freshly built patched versions.  
- Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`.  
- Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
- Removes quarantine attributes (`xattr -drs com.apple.quarantine`).  

### 5.3 Creating the Bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield` with:

- **Graphics backend** → `d3dmetal` (D3DMetal)  
- **DLSS** → enabled (MetalFX)  
- **MSync** → enabled  

You can later modify the bottle via the CrossOver GUI or by editing `cxbottle.conf` directly.  

### 5.3 Launching the Game

```bash

# Preferred: use the Gryphline launcher and select “Launch with DirectX 11”

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher UI → choose the “Arknights Endfield” bottle → click “Launch with DirectX 11”

```bash

Or directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

---  

## 6. CI/CD Pipeline

GitHub Actions runs three workflows on **macOS‑latest** (Apple Silicon) and **ubuntu‑latest** (x86_64) runners:

| Workflow | Trigger | Main steps |
|----------|---------|------------|
| **build.yml** | `push` to `main` or PR | 1. Checkout repo 2. Install dependencies (brew, clang, meson) 3. Run `./scripts/build-wine.sh all` 4. Archive the built Wine as an artifact |
| **nightly.yml** | `schedule` (daily at 02:00 UTC) | Same as `build.yml` but on a clean macOS runner; also uploads a nightly build of the patched Wine. |
| **update-wiki.yml** | `push` to `main` | 1. Render `docs/` markdown to HTML 2. Commit the generated `wiki/` folder back to the repo (GitHub Pages). |

**Artifacts** – The built `wine64` binary is stored as a workflow artifact, making it easy to download for manual testing.  

**Status badges** – The README includes badges for each workflow (e.g., `![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)`).  

---  

## 7. Testing Procedures

- **False** – The project **does not ship automated unit or integration tests** (`Has Tests: False`).  
- **Manual verification** – All functionality is validated by running the game, checking the login screen, and observing frame‑rate / crash logs.  
- **Log capture** – Use `scripts/01-capture-failure.sh` (or the equivalent `CX_LOG`/`--debugmsg` flags) to collect a full CrossOver log for any failure.  

---  

## 8. Debugging & Troubleshooting

### 8.1 Common Failure Patterns

| Symptom | Likely cause | Quick fix |
|---------|--------------|-----------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (missing ad‑hoc signature) | Re‑run `swap-into-crossover.sh`; ensure `xattr -drs com.apple.quarantine` is cleared. |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12; DX12 fails (`vkd3d`), Vulkan needs newer MoltenVK. | Launch with **DirectX 11** (`-force-d3d11` or launcher dropdown). |
| **Black screen after changing FPS/V‑Sync (Vulkan)** | Swapchain recreation bug in bundled MoltenVK 1.2.10. | Upgrade MoltenVK to **1.4.2** (or the patched version from `patches/moltenvk`). |
| **Error 1114 – “unityplayer.dll missing or corrupt”** | Wrong DLLs (Apple GPTK copies) placed in Wine lib path. | Restore the original `d3d11/d3d12/dxgi.dll` files from a clean CrossOver install. |
| **High CPU usage / freeze on 16 GB Macs** | Memory pressure – game’s GPU allocation competes with OS memory. | Close browsers, Discord, Creative Cloud; lower texture quality; enable **MSync** in bottle settings. |
| **“ACE driver error 13” returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading (wrong paths or signature). | Verify the swap paths in `swap-into-crossover.sh`; re‑sign the bundle; ensure you launch the **patched** CrossOver app, not the stock one. |

### 8.2 Capturing Logs

```bash

# Light debug (only errors)

CX_LOG="$HOME/debug/cxlog_light.txt" \
  ./scripts/launch-endfield.sh DEBUG=light

# Full CrossOver log (heavy)

CX_LOG="$HOME/debug/cxlog_full.txt" \
  ./scripts/launch-endfield.sh DEBUG=1
```bash

- `--debugmsg` can be used to filter channels, e.g. `+process+seh+module+loaddll`.  
- The `CX_LOG` environment variable is respected by CrossOver’s wrapper and automatically adds timestamps, PID, SEH, unwind, process, module, and loaddll channels.  

### 8.3 Common Debug Commands

```bash

# Show the current bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Force a specific graphics backend (DXMT)

export CX_GRAPHICS_BACKEND=dxmt

# Enable the int3 spoof manually (for testing)

export PROTON_ENABLE_INT3_HACK=1
```json

---  

## 9. Contribution Guidelines

1. **Fork** the repository and create a **feature branch** (`git checkout -b feat/<ticket-id>-description`).  
2. **Follow the coding standards** (indentation, naming, commit messages).  
3. **Run the build locally** (`./scripts/build-wine.sh all`) to ensure the patch applies cleanly.  
4. **Add or update documentation** in `docs/` if you modify public APIs or workflows.  
5. **Open a Pull Request** – the PR title should be concise, the body should contain:  
  - Description of the change  
  - Why it is needed (link to relevant issue or doc)  
  - Any new dependencies or build steps  
6. **Code Review** – at least one maintainer must approve. Reviewers check:  
  - Correctness of the patch (does it compile, does it solve the intended problem)  
  - Adherence to coding standards  
  - Impact on existing functionality (no regressions)  
7. **Squash & merge** – maintain a clean linear history; squash commits that are “fixup” or “chore”.  

### 9.1 Code of Conduct

We follow the **Contributor Covenant v2.1**. Be respectful, constructive, and inclusive.  

---  

## 10. Code Review Procedure

1. **Automated checks** – GitHub Actions run `clang-format` and `clang-tidy` on every PR.  
2. **Manual review** – A maintainer reviews:  
  - **Functionality** – Does the change achieve the intended goal?  
  - **Safety** – No unsafe casts, no memory leaks, proper error handling.  
  - **Documentation** – Updated docstrings, README, and relevant `docs/` pages.  
  - **License compliance** – All files retain correct SPDX headers.  
3. **Feedback loop** – Reviewers comment inline; the author must address each comment before merging.  
4. **Merge** – Only after all checks pass and the PR is approved.  

---  

## 11. Links to Development Tools

| Tool | Purpose | Link |
|------|---------|------|
| **Homebrew** | Package manager for macOS | <https://brew.sh> |
| **gcenx/wine/cx-llvm** | Patched Clang/LLVM (if bottle unavailable) | <https://github.com/gcenx/wine-on-mac> |
| **CXPatcher** | GUI for applying graphics payloads (GPTK4, DXMT) | <https://github.com/italomandara/CXPatcher> |
| **Procyon** (successor to CXPatcher) | Supports GPTK4 integration | <https://github.com/italomandara/Procyon> |
| **GitHub Actions** | CI/CD pipelines (build, nightly, wiki) | <https://github.com/stoicswe/Endfield_FineWine/actions> |
| **WineHQ Bug Tracker** | Report Wine‑related bugs (e.g., 59411) | <https://bugs.winehq.org> |
| **dw‑proton** | Source of anti‑cheat patches (Linux) | <https://dawn.wine/dawn-winery/dwproton> |
| **MoltenVK** | Vulkan‑to‑Metal implementation (used for experimental Vulkan) | <https://github.com/KhronosGroup/MoltenVK> |
| **Apple Game Porting Toolkit (GPTK)** | Official Apple graphics translation framework | <https://developer.apple.com/games/game-porting-toolkit/> |
| **Rosetta 2 Documentation** | Apple’s translation environment | <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment> |

---  

## 12. References

- **Endfield_FineWine – Executive Summary** – `00-EXECUTIVE-SUMMARY.md`  
- **ACE Anti‑Cheat & Endfield** – `01-ACE-ANTICHEAT-AND-ENDFIELD.md`  
- **dw‑proton Patch Inventory** – `02-DWPROTON-ACE-PATCHES.md`  
- **CrossOver Wine Architecture** – `03-CROSSOVER-WINE-ARCHITECTURE.md`  
- **Build Instructions** – `04-BUILDING-CROSSOVER-WINE.md`  
- **Swapping Modules** – `05-SWAPPING-INTO-CROSSOVER.md`  
- **Graphics & GPTK** – `06-GRAPHICS-AND-GPTK.md`  
- **Rosetta 2 & Windows Spoofing** – `07-ROSETTA-AND-WINDOWS-SPOOFING.md`  
- **Risks & Open Questions** – `08-RISKS-UNKNOWN-OPEN-QUESTIONS.md`  
- **Implementation Roadmap** – `08-IMPLEMENTATION-ROADMAP.md` (and subsequent milestone docs)  
- **Milestone 1 Results** – `10-MILESTONE-1-RESULTS.md`  
- **Linux vs macOS Comparison** – `11-LINUX-VS-MACOS-COMPARISON.md`  
- **Stage 1 Protector Fault** – `12-STAGE1-PROTECTOR-FAULT.md`  
- **Working Solution** – `13-WORKING-SOLUTION.md`  
- **Performance on 16 GB Macs** – `14-PERFORMANCE-ON-16GB-MACS.md`  
- **References** – `references.md`  

---  

*End of Documentation*

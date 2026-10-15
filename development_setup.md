# Endfield_FineWine Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
  - 2.1 [Hardware & OS Requirements](#hardware--os-requirements)  
  - 2.2 [CrossOver & Wine Versions](#crossover--wine-versions)  
  - 2.3 [Toolchain & Dependencies](#toolchain--dependencies)  
  - 2.4 [Initial Environment Configuration](#initial-environment-configuration)  
3. [Project Structure & Architecture](#project-structure--architecture)  
4. [Coding Standards & Guidelines](#coding-standards--guidelines)  
5. [Testing Procedures](#testing-procedures)  
6. [CI/CD Pipeline](#cicd-pipeline)  
7. [Contribution Guidelines](#contribution-guidelines)  
8. [Debugging & Troubleshooting](#debugging--troubleshooting)  
9. [Build & Release Process](#build--release-process)  
9.1 [Build Pipeline](#build-pipeline)  
9.2 [Release Process](#release-process)  
10. [Code Review Procedures](#code-review-procedures)  
10. [Links to Development Tools](#links-to-development-tools)  
11. [Appendix: Quick Reference Cheat‑Sheet](#appendix-quick-reference-cheat-sheet)  

---  

## Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity‑based game) to run on **Apple Silicon macOS** through a **custom‑patched CrossOver Wine** build.  

Key points:  

- The game must launch **DirectX 11** (via `-force-d3d11`) and use the **DXMT** graphics backend.  
- The **ACE (Anti‑Cheat Expert)** anti‑cheat driver is loaded via a set of **Wine patches** (int3‑stub, ntoskrnl em‑backports, QPC timing).  
- The **Rosetta 2** translation layer on Apple Silicon introduces a **stage‑1 protector fault** (`EndfieldBase.dll`) that must be resolved before the ACE stage can be reached.  
- All scripts, patches, and configuration files are version‑controlled in this repository; the build pipeline is fully automated.  

---  

## Development Environment Setup

### 2.1 Hardware & OS Requirements

| Requirement | Details |
|-------------|---------|
| **CPU** | Apple Silicon (M1/M2/M3/M4) – Rosetta 2 is required for x86_64 Wine. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 26.5 and macOS 27.0. |
| **Disk** | ≥ 10 GB free for the build tree and temporary files. |
| **RAM** | 16 GB minimum; 24 GB recommended for smooth builds. |
| **GPU** | Not a build requirement, but a Metal‑capable GPU is needed for DXMT/D3DMetal testing. |

### 2.2 CrossOver & Wine Versions

| Component | Recommended Version | Why |
|-----------|--------------------|-----|
| **CrossOver** | 26.3 (stable) or 27.0 (preview) | Matches the Wine 11.0 ABI used by the patched build. |
| **Wine** | 11.0 (bundled with CrossOver 26.3) | Required for the `win32on64` build and the `#ifdef __x86_64__` int3 hack. |
| **Homebrew** | Latest stable (2026‑09) | Provides `bison`, `mingw-w64`, `meson`, `pkg-config`, etc. |

> **Note:** The `win32on64` compiler (`cx-llvm`) is **not** available via Homebrew; you must either use the bundled Clang/LLVM from the CrossOver source or compile it yourself (see §2.4).

### 2.3 Toolchain & Dependencies

| Dependency | Install Command | Purpose |
|------------|----------------|---------|
| **Xcode Command Line Tools** | `xcode-select --install` | Provides `clang`, `make`, `git`, etc. |
| **Homebrew** | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` | Package manager for macOS. |
| **bison** (≥ 3.0) | `brew install bison` | Required for the Wine configure script. |
| **mingw‑w64** | `brew install mingw-w64` | Cross‑compiler for 32‑bit Wine (`wine32on64`). |
| **meson** | `brew install meson` | Build system used by CrossOver. |
| **pkg-config** | `brew install pkg-config` | Resolves library dependencies. |
| **git** | `brew install git` | Version control. |
| **flex** | `brew install flex` | Required by Wine’s build system. |
| **gcc / clang** | Provided by Xcode CLT; ensure the **Apple‑provided clang** is used for the 64‑bit build. |
| **wine64 / wine32on64** | Built from source (see §2.4) | The actual Wine binaries that will be swapped into CrossOver. |

### 2.4 Initial Environment Configuration

```bash

# 1️⃣ Install Homebrew (if not already present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2️⃣ Install required packages

brew install bison mingw-w64 meson pkg-config flex gcc

# 3️⃣ Verify the architecture of the bundled CrossOver Wine

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected output: "Mach-O x86_64" (Rosetta‑2 translated)

# 4️⃣ Set up PATH for the DIY build (adjust if you use a different prefix)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14   # avoids linker errors on newer SDKs
```bash

> **Tip:** After installing `bison`, verify its version: `bison --version`. If it reports < 3.0, reinstall with `brew reinstall bison`.

---  

## Project Structure & Architecture

```yaml
Endfield_FineWine/
├─ .github/                     # GitHub Actions CI workflows
├─ patches/                     # All Wine patches (dw-proton, stage‑1, stage‑2)
│   ├─ stage1-macos/            # Rosetta‑2 NOP‑skip & privileged‑instruction fixes
│   └─ stage2-dwproton/          # Anti‑cheat em‑backports, int3 spoof, timing fixes
├─ scripts/                     # Build, swap, sign, launch, capture helpers
│   ├─ build-wine.sh            # Full Wine build (deps → fetch → configure → build)
│   ├─ swap-into-crossover.sh     # Deploy patched modules into a CrossOver copy
│   ├─ create-bottle.sh         # Create the “Arknights Endfield” bottle
│   └─ launch-endfield.sh       # Run the game with proper DX11 flags & debug logging
├─ docs/                        # All markdown documentation (this file included)
│   ├─ 01-ace-anticheat-and-endfield.md
│   ├─ 02-dwproton-ace-patches.md
│   ├─ 03-crossover-wine-architecture.md
│   ├─ 04-building-crossover-wine.md
│   ├─ 05-swapping-into-crossover.md
│   ├─ 06-graphics-and-gptk.md
│   ├─ 07-rosetta-and-windows-spoofing.md
│   ├─ 08-risks-unknowns-open-questions.md
│   ├─ 09-implementation-roadmap.md
│   ├─ 09-milestone-1-results.md
│   ├─ 09-milestone-2-results.md
│   ├─ 09-milestone-3-results.md
│   ├─ 09-milestone-4-results.md
│   ├─ 09-milestone-5-results.md
│   ├─ 09-milestone-6-results.md
│   ├─ 09-milestone-7-results.md
│   ├─ 09-milestone-8-results.md
│   ├─ 09-milestone-9-results.md
│   ├─ 09-milestone-9-results.md
│   ├─ 10-milestone-1-results.md
│   ├─ 11-linux-vs-macos-comparison.md
│   ├─ 12-stage1-protector-fault.md
│   ├─ 13-working-solution.md
│   ├─ 14-ace-core-regression.md
│   ├─ 14-performance-on-16gb-macs.md
│   ├─ 15-launcher-qtwebengine-crash.md
│   └─ ... (other reference docs)
├─ patches/                     # (symlink to ../patches/ for easy import)
│   └─ README.md                # Patch inventory & licensing notes
├─ patcher-app/                 # GUI (SwiftUI) for the FineWine Patcher
│   ├─ Sources/
│   └─ ContentView.swift
├─ build/                       # Temporary build output (git‑ignored)
├─ .gitignore
└─ README.md
```bash

*Key directories*  

- **`patches/`** – The only place where Wine source is modified. All patches are **LGPL‑2.1‑or‑later** (Wine) or **dw‑proton**‑specific (also LGPL‑compatible).  
- **`scripts/`** – Shell scripts that drive the entire workflow. They are **idempotent** and can be run repeatedly without side effects.  
- **`patcher-app/`** – The graphical “FineWine Patcher” that mirrors the script steps in a user‑friendly UI.  

---  

## Coding Standards & Guidelines

| Area | Guideline |
|--------|-----------|
| **Naming** | Use `snake_case` for scripts, `PascalCase` for Swift classes, `camelCase` for C/C++ functions. Keep names short but descriptive. |
| **Comments** | Every public function must have a doc‑string (Python) or Doxygen comment (C). Explain *why* a change was made, not just *what*. |
| **Formatting** | Run `clang-format` (LLVM style) on C/C++ files; `black` on Python; `prettier` on Markdown. |
| **Logging** | Use `WINEDEBUG` with channel prefixes (`+loaddll`, `+module`, `+seh`, `+process`). Never enable `+all` in production – it produces multi‑GB logs. |
| **Error handling** | In shell scripts, use `set -euo pipefail`. In C, return `NTSTATUS` values and log them with `WINEDEBUG`. |
| **Version control** | Commit in small, logical chunks. Use the conventional commit format: `type(scope): description`. Example: `feat(ntoskrnl): add PsGetProcessImageFileName export`. |
| **Documentation** | Every new script must have a header comment with purpose, usage, and required environment variables. |
| **Testing** | All new code must have at least one unit test (Python `pytest` or C `assert`). Integration tests are run via the `scripts/` helpers. |
| **Security** | Never embed proprietary binaries (CrossOver, the game, or Apple’s GPTK) in the repo. All binaries must be obtained from their official sources. |

---  

## Testing Procedures

### 8.1 Unit Tests

- **Python helpers** (`scripts/tests/`) – use `pytest` with coverage reporting.  
- **C unit tests** – compiled into the Wine build (`make dlls/.../all`) and executed via `make test`.  

### 8.2 Integration Tests

- **`scripts/01-capture-failure.sh`** – captures a full log (`CX_LOG`) and verifies that the game reaches the login screen.  
- **`scripts/launch-endfield.sh`** – runs the game with `-force-d3d11` and checks that the process exits cleanly.  

### 8.3 Regression Tests

- Keep a **baseline log** from a clean CrossOver 26.3 bottle (no patches).  
- After each patch application, re‑run the baseline test and compare the logs (diff‑based).  

### 8.4 Test Coverage

- Aim for **≥ 80 %** line coverage on all Python scripts.  
- C code coverage is measured via `llvm-cov` when building the patched Wine.  

---  

## CI/CD Pipeline

The repository uses **GitHub Actions** (`.github/workflows/`).  

### 8.1 Pipeline Overview

| Stage | Description | Artifacts |
|---------|-------------|-----------|
| **Lint** | `flake8`, `black`, `clang-format` checks. | `lint-report.txt` |
| **Build** | Run `scripts/build-wine.sh` on an Ubuntu‑latest runner (x86_64). | `wine64` binaries, `wine32on64` tarball. |
| **Patch Validation** | Verify that each patch applies cleanly (`git apply --check`). | `patch-apply-report.json` |
| **Signing** | Re‑sign the patched CrossOver bundle (`codesign --force --deep --sign -`). | Signed bundle (`CrossOver_patched.app`). |
| **Publish** | Upload the signed bundle as a **GitHub Release** (tag `vX.Y.Z`). | Release asset `Endfield_FineWine_<version>.zip`. |

### 8.2 Secrets & Permissions

- `CROSSOVER_SIGNING_KEY` – an ad‑hoc signing identity (generated via `codesign --sign -`).  
- `WINE_DEBUG` – set per‑workflow to `+loaddll,+module,+ntoskrnl,+seh` for detailed diagnostics.  

---  

## Contribution Guidelines

1. **Fork** the repository and create a **feature branch** (`git checkout -b feat/short-description`).  
2. **Run the full test suite** locally (`./scripts/build-wine.sh && ./scripts/launch-endfield.sh`). Fix any failures before pushing.  
3. **Open a Pull Request** with a clear description:  
  - **Motivation** – why the change is needed.  
  - **Implementation** – what files were modified and why.  
  - **Testing** – which tests were added/updated and the results.  
4. **Code Review** – at least two reviewers must approve. Review checklist:  
  - Does the change respect coding standards?  
  - Are all new functions documented?  
  - Are unit tests added/updated?  
  - Does the CI pipeline pass?  
5. **Squash commits** before merging (use `git rebase -i` to keep a linear history).  
6. **Merge** via “Squash and merge” to keep the history tidy.  

---  

## Debugging & Troubleshooting

| Symptom | Likely Cause | Debug Steps |
|---------|--------------|-------------|
| **Game crashes immediately** | Wrong Wine version or missing `win32on64` build. | Verify `file wineserver` → should be `Mach-O x86_64`. Re‑run `scripts/build-wine.sh`. |
| **Launcher window disappears** | QtWebEngine renderer OOM (`0xe0000008`). | Run with `WINEDEBUG=+loaddll,+seh` and look for `CompositorTileWorker` messages. |
| **White screen / “cannot load DXIL”** | Game launched in Vulkan/DX12 instead of DX11. | Ensure the launcher or `launch-endfield.sh` passes `-force-d3d11`. |
| **“CrossOver.app is damaged”** | Bundle signature missing or quarantine xattr present. | `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then `codesign --force --sign -`. |
| **ACE “driver error 13”** | Missing `ntoskrnl` export or int3 gate not compiled for the current architecture. | Verify that the `win32on64` build is used and that `PROTON_ENABLE_INT3_HACK=1` is set if needed. |
| **Performance stalls / freezes** | CPU‑bound Rosetta translation or memory pressure. | Use `top`, `vm_stat`, and `memory_pressure` to see which resource is saturated. Close background apps. |

**General tip:** Always start a new capture with `scripts/01-capture-failure.sh` – it sets up `CX_LOG` and the proper `WINEDEBUG` channels automatically.

---  

## Build & Release Process

### 9.1 Build Pipeline

```bash

# 1️⃣ Clone the repo (if you haven't already)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Build the patched Wine (x86_64 under Rosetta)

./scripts/build-wine.sh all

# 3️⃣ Deploy the patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4️⃣ Re‑sign and de‑quarantine the patched bundle

codesign --force --deep --sign - CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```bash

**Verification:**  

```bash

# Verify the signature

codesign -dv --entitlements :- CrossOver_Endfield_Patch.app

# Run a quick sanity check

./scripts/launch-endfield.sh
```python

If the game reaches the login screen, the build pipeline succeeded.

### 9.2 Release Process

1. **Tag** the commit that passed all milestones:  

   ```bash
   git tag -a v1.0.0 -m "First stable release"
   git push origin v1.0.0
```bash

2. **Create a GitHub Release** (automated via the CI workflow). The release includes:  

  - `Endfield_FineWine_<version>.zip` – contains the patched CrossOver bundle, the `Arknights Endfield.app` launcher, and the `scripts/` directory.  
  - Release notes summarizing the version, known issues, and upgrade steps.  

3. **Announce** the release on the project’s Discord/Slack channel and update the README with the new version badge.  

---  

## Code Review Procedures

1. **Submit a PR** with a descriptive title and a concise description in the PR body.  
2. **Add a “Testing” section** to the PR description listing any new tests and their results.  
3. **Review Checklist** (reviewer must tick all):  

  - [ ] Code follows the project’s naming and formatting conventions.  
  - [ ] All new functions have appropriate documentation.  
  - [ ] New or modified tests exist and pass.  
  - [ ] CI pipeline passes (lint, build, test).  
  - [ ] No new hard‑coded paths or secrets.  
  - [ ] License headers are intact.  

4. **Required reviewers** – at least two senior contributors (one from the **core** team, one from **graphics** or **anti‑cheat**).  

5. **After approval**, the PR is squashed (if needed) and merged via “Squash and merge”. The CI pipeline automatically rebuilds and publishes the next release if the tag is created.

---  

## Links to Development Tools

| Tool | URL | Purpose |
|--------|-----|---------|
| **GitHub** | https://github.com/stoicswe/Endfield_FineWine | Source control, PR workflow, issue tracking |
| **GitHub Actions** | https://github.com/stoicswe/Endfield_FineWine/actions | CI/CD pipeline (build, test, release) |
| **CrossOver** | https://www.codeweavers.com/crossover | Commercial Wine distribution (requires license) |
| **dw‑proton** | https://dawn.wine/dawn-winery/wine-dwproton | Source of the anti‑cheat patches |
| **CXPatcher** | https://github.com/italomandara/CXPatcher | GUI alternative for module swapping |
| **Homebrew** | https://brew.sh | Package manager for macOS dependencies |
| **Wine Debugging** | https://wiki.winehq.org/Debugging | `WINEDEBUG` channel reference |
| **Rosetta 2 Documentation** | https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment | Understanding Rosetta 2 behavior on Apple Silicon |

---  

## Appendix: Quick Reference Cheat‑Sheet

```bash

# Build the patched Wine (x86_64 under Rosetta)

./scripts/build-wine.sh all

# Deploy patched modules into a CrossOver copy

./scripts/swap-into-crossover.sh

# Create the game bottle (adjust bottle name if needed)

./scripts/create-bottle.sh

# Launch the game (debug logging enabled)

./scripts/launch-endfield.sh

# Capture a failure log (useful for issue reports)

./scripts/01-capture-failure.sh
```python

**Important:** Always run the build and swap steps **inside a clean directory** (e.g., `~/tmp/endfield-build`) to avoid contaminating your home folder.

---  

*End of Documentation*

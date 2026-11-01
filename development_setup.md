# Endfield_FineWine Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
3. [Coding Standards & Guidelines](#coding-standards--guidelines)  
4. [Project Structure & Architecture](#project-structure--architecture)  
5. [Build & Release Process](#build--release-process)  
6. [Testing Procedures](#testing-procedures)  
7. [CI/CD Pipeline](#ci-cd-pipeline)  
8. [Contribution Guidelines](#contribution-guidelines)  
9. [Debugging & Troubleshooting](#debugging--troubleshooting)  
9. [Code Review Procedures](#code-review-procedures)  
10. [Links to Development Tools](#links-to-development-tools)  
11. [Appendices](#appendices)  

---  

## 1. Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity IL2CPP game) to run on **Apple Silicon macOS** via a **custom‑patched CrossOver Wine** build.  

Key concepts  

| Concept | Description |
|---------|-------------|
| **CrossOver** | Commercial Wine distribution from CodeWeavers. Its Wine is a fork of upstream Wine with CodeWeavers patches. |
| **Wine 11.0** | The version bundled with CrossOver 26.x (the target for this project). |
| **Rosetta 2** | Translates x86_64 code to arm64 on Apple Silicon. The DIY build produces an **x86_64** Wine binary that runs under Rosetta 2. |
| **dw‑proton patches** | A set of Wine patches (int3‑stub, ntoskrnl em‑backports, QPC timing) that make Endfield launch on Linux. They are **not** directly applicable to CrossOver but the same concepts are used in the macOS port. |
| **Modding framework** | XXMI Launcher + EFMI package (3DMigoto) – the only supported mod loader for Endfield. |

The repository contains:

- **Scripts** – build, swap, sign, and launch pipelines (`scripts/`).  
- **Patches** – dw‑proton and stage‑1 macOS fixes (`patches/`).  
- **Patcher app** – GUI wrapper (`patcher-app/`).  
- **Documentation** – user guides, architecture, experiment plan, etc.  

---  

## 1. Development Environment Setup

### 1.1 Prerequisites

| Tool | Minimum version | Install command |
|------|----------------|-----------------|
| **Homebrew** | 4.0+ | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Xcode Command Line Tools** | 15.0+ | `xcode-select --install` |
| **Git** | 2.40+ | pre‑installed with Xcode |
| **Python 3.11** | – | `brew install python@3.11` |
| **Bison** | ≥ 3.0 | `brew install bison` |
| **Flex** | – | `brew install flex` |
| **Mingw‑w64** | – | `brew install mingw-w64` |
| **Meson** | – | `brew install meson` |
| **Pkg‑config** | – | `brew install pkg-config` |
| **Clang/LLVM** | – | **Do not use** `gcenx/wine/cx-llvm` (deprecated). Use the **standard Apple clang** that ships with Xcode. |
| **CrossOver** | 26.2 or 26.3 (the exact version you intend to patch) | Download from CodeWeavers or use the official installer. |
| **Apple Silicon** | M1/M2/M3/M4 (Rosetta 2 enabled) | `softwareupdate --install-rosetta --agree-to-license` |

### 1.2 Recommended macOS configuration

```bash

# Enable Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# Ensure Homebrew is up‑to‑date

brew update

# Verify required tools are on PATH

echo $PATH
which clang
which bison
which meson
```bash

### 1.3 Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 1.4 Verify the build environment

```bash

# Check that the DIY build script will use x86_64 under Rosetta

./scripts/build-wine.sh deps | grep "arch -x86_64"

# Expected output contains "arch -x86_64"

```text

If any required tool is missing, install it via Homebrew and re‑run the verification.  

---  

## 2. Coding Standards & Guidelines

| Area | Standard |
|------|----------|
| **Language** | • **Swift** for the patcher GUI (`patcher-app/`). <br>• **Bash** for build scripts (`scripts/`). <br>• **Python 3.11** for helper utilities (`scripts/01‑capture‑failure.sh`, etc.). |
| **Formatting** | • Swift: `swiftformat` (run `swiftformat .` before commit). <br>• Bash: `shellcheck` (run `shellcheck script.sh`). <br>• Python: `black` + `flake8` (run `black . && flake8 .`). |
| **Naming** | • Types: `PascalCase` (Swift classes, structs). <br>• Functions & variables: `snake_case`. <br>• Constants: `UPPER_SNAKE_CASE`. |
| **Comments** | • Inline comments: one‑line after the code, prefixed with `//`. <br>• Block comments: `/* … */`. <br>• Doc‑strings for Swift functions (`///`). |
| **Error handling** | • Use `throw` for unrecoverable errors, `do‑catch` for recoverable ones. <br>• In scripts, exit with non‑zero status and print a clear message to `stderr`. |
| **Logging** | • Use `print` with a prefix (`[INFO]`, `[WARN]`, `[ERROR]`). <br>• For detailed debugging, set `WINEDEBUG=+loaddll,+seh` and capture `cxlog.txt`. |
| **Version control** | • All commits must be **atomic** (one logical change). <br>• Commit messages follow the **Conventional Commits** format: `type(scope): description`. <br>• Example: `feat(bottle): add proxy_d3d11 config`. |
| **Branching** | • `main` – production‑ready builds. <br>• `release/*` – upcoming release candidate. <br>• `feature/*` – experimental work (e.g., new backend). <br>• `hotfix/*` – urgent fixes to `main`. |
| **Documentation** | • All public functions, scripts, and CLI flags must have a **README** entry. <br>• Update `docs/` whenever a public API changes. |
| **Security** | • Never commit private keys or signed binaries. <br>• When signing the patched CrossOver bundle, use an **ad‑hoc** signature (`codesign --force --sign -`). |
| **Licensing** | • All scripts and patches are **GNU GPL‑3.0‑or‑later**. <br>• The patched Wine binaries inherit **LGPL‑2.1‑or‑later** from Wine. |

---  

## 3. Project Structure & Architecture

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions CI workflows
├─ docs/                         # User guides, architecture, experiment plan
│   ├─ 00-EXECUTIVE-SUMMARY.md
│   ├─ 01-ACE-ANTICHEAT-AND-ENDFIELD.md
│   ├─ 02-DWPROTON-ACE-PATCHES.md
│   ├─ 03-CROSSOVER-WINE-ARCHITECTURE.md
│   ├─ 04-BUILDING-CROSSOVER-WINE.md
│   ├─ 05-KNOWN-ISSUES-AND-REFERENCES.md
│   ├─ 06-EXPERIMENT-PLAN.md
│   ├─ 07-LOAD-ORDERING-AND-CHAINING.md
│   ├─ 08-PATCHER-INTEGRATION-PLAN.md
│   └─ 09-EXECUTIVE-SUMMARY.md
├─ patches/                      # dw‑proton & stage‑1 macOS patches (LGPL‑2.1)
│   ├─ stage1-macos/
│   └─ stage2-dwproton/
├─ scripts/                      # Build, swap, sign, launch, capture
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   ├─ launch-endfield.sh
│   └─ 01-capture-failure.sh
├─ patcher-app/                  # FineWine Patcher GUI (SwiftPM)
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ModChain.swift
│   │   │   ├─ PatcherEngine.swift
│   │   │   └─ ContentView.swift
│   │   └─ Tests/
│   │       └─ ModChainTests.swift
│   └─ Resources/
│       └─ d3dx.ini (template)
├─ mod-injection/                # Research notes on XXMI/EFMI mod loading
│   ├─ 01-xxmi-efmi-mod-loading.md
│   ├─ 02-wine-dll-loading-and-mod-dlls.md
│   ├─ 03-crossover-backend-landscape.md
│   ├─ 03-experiment-plan.md
│   ├─ 04-dwproton-and-related-patches.md
│   ├─ 05-known-issues-and-references.md
│   ├─ 05-load-ordering-and-chaining.md
│   ├─ 05-known-issues-and-references.md
│   └─ 06-experiment-plan.md
└─ .gitignore
```bash

### 3.1 Key directories

| Directory | Purpose |
|-----------|---------|
| `docs/` | Full technical documentation, user guides, experiment plan. |
| `scripts/` | All command‑line utilities; each script is **idempotent** and logs its own output to `build/*.log`. |
| `patches/` | Source of dw‑proton and stage‑1 macOS patches; never edited directly – apply via `scripts/build-wine.sh`. |
| `patcher-app/` | The **only** GUI component; mirrors the script logic and provides a user‑friendly “Apply/Revert” workflow. |
| `mod-injection/` | Research notes on how XXMI/​EFMI actually load mods; not part of the build pipeline. |

---  

## 4. Build & Release Process

### 4.1 Building the patched Wine

1. **Prepare the environment** (see Section 1).  
2. **Run the build script**  

```bash
./scripts/build-wine.sh all
```bash

*What the script does*  

| Step | Description |
|------|-------------|
| **deps** | Installs missing Homebrew packages (`bison`, `meson`, `mingw-w64`, etc.). |
| **fetch** | Downloads CrossOver 26.3 source tarball (`crossover-sources-26.3.0.tar.gz`). |
| **apply** | Applies all patches from `patches/` (stage‑1 macOS + dw‑proton). |
| **configure** | Runs `./configure` with the following flags (recommended): <br>`--enable-win64 --with-vulkan --disable-tests --without-alsa --without-capi --without-dbus --without-inotify --without-oss --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm --without-quicktime --without-x` |
| **build** | `make -j$(sysctl -n hw.ncpu)` – builds a **64‑bit‑only** Wine binary under Rosetta 2. |
| **package** | Strips quarantine (`xattr -r -d com.apple.quarantine`) and creates a signed bundle (`CrossOver_Endfield_Patch.app`). |

> **Important** – The script **does not** use `cx-llvm`; it builds a **standard clang** from Xcode. This sidesteps the deprecated `cx-llvm` bottle (issue #51).  

### 4.2 Deploying the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script performs the following steps (see `swap-into-crossover.sh` for details):

1. **Copy** the patched `wine64` binary into `CrossOver.app/Contents/SharedSupport/CrossOver/bin`.  
2. **Replace** the three core libraries (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with the patched versions.  
3. **Patch** the bundle identifier (`com.codeweavers.CrossOverEF`) and re‑sign the outer bundle ad‑hoc.  
4. **Remove** the quarantine attribute (`xattr -drs com.apple.quarantine`).  
5. **Verify** the bundle with `codesign --verify --deep --strict`.  

### 4.3 Release packaging

1. **Create a release tag** (semantic versioning, e.g., `v1.0.0`).  
2. **Run the CI pipeline** (see Section 7).  
3. **Upload** the following artifacts to the GitHub Release page:  

  - `CrossOver_Endfield_Patch.app` (the signed, patched bundle)  
  - `scripts/` (all build scripts)  
  - `docs/` (full documentation)  
  - `patches/` (source of patches)  

4. **Announce** the release on the project’s GitHub Discussions page and the community Discord/Slack channel.  

---  

## 5. Testing Procedures

### 5.1 Unit & Integration Tests

| Test | Scope | How to run |
|------|-------|------------|
| **Script unit tests** | Verify each script exits with the expected status and logs correctly. | `bash -n scripts/*.sh && ./scripts/test-scripts.sh` (custom helper script). |
| **Patcher app UI tests** | Verify UI state after applying the mod chain (e.g., `d3dx.ini` marker present). | `swift test patcher-app/Tests/ModChainTests.swift` |
| **Integration test – injection** | Confirm that `d3d11.dll` from EFMI loads into the game process. | Run `WINEDEBUG=+loaddll ./scripts/launch-endfield.sh` and inspect `cxlog.txt`. |
| **Regression test – unmodded game** | Ensure the game still launches and reaches the login screen after each backend change. | Manual test on a clean bottle; capture `cxlog.txt`. |

### 5.2 Automated CI (GitHub Actions)

The repository ships a **`.github/workflows/ci.yml`** workflow that runs on every push and on release tags.

Key jobs:

| Job | Description |
|-----|-------------|
| **build-wine** | Checks out the repo, installs Homebrew deps, runs `./scripts/build-wine.sh all`, archives the resulting `CrossOver_Endfield_Patch.app`. |
| **test-mod-injection** | Spins up a temporary bottle, installs XXMI + EFMI, runs the launcher with `WINEDEBUG=+loaddll`, asserts that `d3d11.dll` loads without error. |
| **code‑style** | Runs `swiftformat`, `black`, `

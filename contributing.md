# Endfield_FineWine – Development Documentation

> **Purpose** – This document is the single source of truth for developers who want to build, test, extend, or contribute to the **Endfield_FineWine** project. It covers the development environment, project layout, coding standards, testing, CI/CD, contribution workflow, debugging, and release process.  

---  

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)  
2. [Project Structure & Architecture](#project-structure--architecture)  
3. [Coding Standards & Guidelines](#coding-standards--guidelines)  
3.1. [General Principles](#general-principles)  
3.2. [Language‑Specific Conventions](#language‑specific-conventions)  
3.2.1. [Python (scripts)](#python)  
3.2.2. [Swift (patcher app)](#swift)  
3.2.3. [C / C++ (Wine patches)](#c-c)  
3.3. [Linting, Formatting, and Static Analysis](#linting-formatting-and-static-analysis)  
3.4. [Documentation Style](#documentation-style)  
4. [Testing Procedures](#testing-procedures)  
5. [CI/CD Pipeline](#ci-cd-pipeline)  
6. [Contribution Guidelines](#contribution-guidelines)  
7. [Debugging & Troubleshooting](#debugging--troubleshooting)  
8. [Build & Release Process](#build--release-process)  
8.1. [Versioning & Tagging](#versioning--tagging)  
8.2. [Packaging & Distribution](#packaging--distribution)  
9. [Code Review Procedures](#code-review-procedures)  
10. [Links to Development Tools](#links-to-development-tools)  
11. [Appendices](#appendices)  

---  

## 1. Development Environment Setup

### 1.1 Prerequisites

| Tool | Minimum Version | Install Command | Notes |
|------|----------------|----------------|-------|
| **Homebrew** | 4.0+ | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` | Required for all other tools. |
| **Xcode Command Line Tools** | 15.0+ | `xcode-select --install` | Provides clang, make, and other system utilities. |
| **Git** | 2.40+ | `brew install git` | Use SSH keys for GitHub access. |
| **Python 3.11** | 3.11.0+ | `brew install python@3.11` | Used for the patcher app (Swift) and helper scripts. |
| **Meson** | 0.65+ | `brew install meson` | Build system for Wine. |
| **Bison** | 3.8+ | `brew install bison` | Required for `configure` scripts (must be first on `$PATH`). |
| **Mingw‑w64** | 12.2+ | `brew install mingw-w64` | Provides the Windows cross‑compiler for `win32on64`. |
| **Clang/LLVM** | 15.0+ (Homebrew `llvm`) | `brew install llvm` | Used for the DIY Wine build (see §4). |
| **CrossOver** | 26.2+ (or 27‑Preview) | Download from CodeWeavers | Must be installed to create a patched bottle. |
| **Apple Silicon** | M1/M2/M3/M4 (any Apple‑silicon Mac) | – | Rosetta 2 is required for x86_64 builds. |

> **Important** – The DIY Wine build (`scripts/build-wine.sh`) forces an **x86_64** environment via `arch -x86_64`. Do **not** run it on a native arm64 system; the `#ifdef __x86_64__` guards in the patches will not compile.

### 1.2 Environment Variables

Add the following to `~/.zshrc` (or your preferred shell rc file) and reload:

```bash

# Toolchain order – ensure the patched clang is first

export PATH="/opt/homebrew/opt/llvm/bin:$PATH"

# CrossOver source location (adjust if you keep it elsewhere)

export CX_SRC_ROOT="$HOME/src/Endfield_FineWine"

# Wine build root (used by scripts)

export BUILD_ROOT="$CX_SRC_ROOT/build"
export INSTALL_ROOT="$BUILD_ROOT/install"

# Wine prefix for the patched bottle (default)

export CX_BOTTLE="Arknights Endfield"

# Optional: enable the int3 hack for debugging

export PROTON_ENABLE_INT3_HACK=0   # set to 1 when testing the int3 patch
```python

### 1.3 Verifying the Setup

```bash

# Verify Homebrew packages

brew list | grep -E 'bison|meson|llvm|mingw-w64|python@3.11|git'

# Verify Rosetta 2 is active (x86_64)

arch -x86_64 echo $HOSTTYPE   # should print "arm64" (Rosetta translation)

# Verify that the Wine build script can locate the required tools

./scripts/build-wine.sh deps | head -n 5   # should list bison, meson, etc.
```bash

If any step fails, consult the **“Known Issues”** section in the **Appendices** (Appendix A).  

---  

## 2. Project Structure & Architecture

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions CI workflows
├─ docs/                        # All Markdown documentation (this file)
│   ├─ 00-EXECUTIVE-SUMMARY.md
│   ├─ 01-ACE-ANTICHEAT-AND-ENDFIELD.md
│   ├─ 02-DWPROTON-ACE-PATCHES.md
│   ├─ 03-CROSSOVER-WINE-ARCHITECTURE.md
│   ├─ 04-BUILDING-CROSSOVER-WINE.md
│   ├─ 05-KNOWN-ISSUES-AND-REFERENCES.md
│   ├─ 06-EXPERIMENT-PLAN.md
│   ├─ 07-LOAD-ORDERING-AND-CHAINING.md
│   ├─ 08-PATCHER-INTEGRATION-PLAN.md
│   ├─ 09-IMPLEMENTATION-ROADMAP.md
│   └─ 10-MILESTONE-1-RESULTS.md
├─ scripts/                     # Helper scripts for building, swapping, launching
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   ├─ launch-endfield.sh
│   └─ 01-capture-failure.sh
├─ patcher-app/                 # SwiftUI GUI (FineWine Patcher.app)
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ModChain.swift
│   │   │   ├─ PatcherEngine.swift
│   │   │   └─ ContentView.swift
│   │   └─ Tests/
│   │       └─ FineWinePatcherTests/
│   ├─ ContentView.swift
│   ├─ Info.plist
│   └─ README.md
├─ mod-injection/               # Research notes, experiments, and prototypes
│   ├─ 01-xxmi-efmi-mod-loading.md
│   ├─ 02-wine-dll-loading-and-mod-dlls.md
│   ├─ 03-crossover-backend-landscape.md
│   ├─ 04-dwproton-and-related-patches.md
│   ├─ 04-dwproton-and-related-patches.md
│   ├─ 05-known-issues-and-references.md
│   ├─ 05-known-issues-and-references.md
│   ├─ 06-experiment-plan.md
│   ├─ 07-load-ordering-and-chaining.md
│   ├─ 08-patcher-integration-plan.md
│   └─ README.md
├─ patches/                     # Wine patch inventory (LGPL‑2.1)
│   ├─ stage1-macos/
│   ├─ stage2-dwproton/
│   └─ README.md
├─ references.md                # Consolidated bibliography
├─ .gitignore
└─ README.md                    # Quick‑start overview (points to docs/00)
```yaml

### 2.1 Key Artifacts

| Artifact | Purpose | Location |
|----------|---------|----------|
| **Patched CrossOver app** (`CrossOver_Endfield_Patch.app`) | Contains the custom Wine binaries and D3DMetal payload. | `patcher-app/Contents/...` (generated by `swap-into-crossover.sh`) |
| **Patched Wine** (`wine64`, `wine32on64`, `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) | Core compatibility layer. | `scripts/build-wine.sh` → `build/wine64/` |
| **Bottle configuration** (`cxbottle.conf`, `user.reg`) | Per‑bottle settings (backend, DLSS, MSync, etc.). | `~/Library/Application Support/CrossOver/Bottles/<name>/` |
| **Mod manager** (`XXMI Launcher`, `EFMI`) | Handles mod injection via `d3d11.dll` and `3dmloader.dll`. | `mod-injection/` (research only) |
| **CI/CD pipelines** | Automated builds, tests, and releases. | `.github/workflows/` |

---  

## 3. Coding Standards & Guidelines

### 3.1 General Principles

1. **Readability first** – code should be understandable to a newcomer with basic knowledge of the language.  
2. **Explicit is better than implicit** – avoid magic numbers, implicit conversions, and hidden side‑effects.  
3. **Fail fast** – validate inputs early, return clear error messages, and abort before proceeding with unsafe operations.  
4. **Single responsibility** – each function/module should do one thing well.  
5. **No hard‑coded paths** – use environment variables or configuration files for all file system locations.  

### 3.2 Language‑Specific Conventions

#### 3.2.1 Python (scripts)

| Item | Requirement |
|------|-------------|
| **File naming** | `snake_case.py` (e.g., `build-wine.sh` → `build_wine.py` for Python equivalents). |
| **Shebang** | `#!/usr/bin/env python3` at top of executable scripts. |
| **Type hints** | Use `typing` module; annotate function signatures (`def foo(bar: int) -> str:`). |
| **Docstrings** | Follow **PEP 257** – one‑line summary, blank line, detailed description if needed. |
| **Linting** | Run `flake8` (max line length 88) and `black` for formatting on every commit. |
| **Testing** | Use `pytest` with fixtures; keep tests in `tests/` directory. |
| **Logging** | Use the standard library `logging` module; set level via env var `CX_LOG_LEVEL` (default `INFO`). |
| **Error handling** | Raise custom exceptions (`CXError`) that inherit from `Exception`; never swallow exceptions silently. |

#### 3.2.2 Swift (patcher app)

| Item | Requirement |
|------|-------------|
| **Project** | Swift Package Manager (SPM) – `Package.swift` in the repo root. |
| **Modules** | Keep UI code in `FineWinePatcher` and engine logic in `PatcherEngine`. |
| **Naming** | `PascalCase` for types, `camelCase` for variables and functions. |
| **Error handling** | Use `throw` / `try` / `catch`; define custom `CXError` enum. |
| **Documentation** | DocC‑compatible comments (`///`) for public APIs. |
| **Testing** | XCTest – place tests in `Tests/`; use `XCTAssertEqual` and `XCTAssertTrue`. |
| **Build** | `swift build` for development; `swift test` for CI. |
| **Linting** | Run `swiftlint` (configured via `.swiftlint.yml`). |

#### 3.2.3 C / C++ (Wine patches)

| Item | Requirement |
|------|-------------|
| **Compiler** | Use the **system clang** (Homebrew) for building the Wine source; do **not** use the bundled `cx-llvm` unless explicitly required. |
| **Formatting** | `clang-format` with `-style=llvm`; enforce via pre‑commit hook. |
| **Headers** | Include guards (`#ifndef … #define … #endif`) and follow the existing file layout (`*.c` → `*.h`). |
| **Memory management** | Use `malloc`/`free` for native allocations; avoid ARC‑style ownership semantics. |
| **Error codes** | Return `0` on success, non‑zero error codes defined in `error.h`. |
| **Logging** | Use `fprintf(stderr, ...)` for debug; consider adding a `CX_LOG_LEVEL` env var. |
| **Testing** | Write unit tests with **CMocka** or **Unity**; integrate into the `scripts/` CI pipeline. |

### 3.3 Linting, Formatting, and Static Analysis

| Tool | Language | Config File | CI Integration |
|------|----------|-------------|----------------|
| **flake8** | Python | `.flake8` | Run on PRs (GitHub Actions). |
| **black** | Python | `pyproject.toml` | Auto‑format on commit (pre‑commit hook). |
| **clang-format** | C/C++ | `.clang-format` | Enforced in CI. |
| **swiftlint** | Swift | `.swiftlint.yml` | CI step. |
| **clang-tidy** | C/C++ | `.clang-tidy` | CI step (optional but recommended). |

All CI jobs must **fail** if any of these tools report a violation.  

### 3.4 Documentation Style

- Use **Markdown** for all docs (the repository already follows this).  
- Section headings must be `#` (level 1) → `##` (level 2) → `###` (level 3).  
- Code blocks must be fenced with triple backticks and a language identifier (` ```python `).  
- Inline code must be wrapped in backticks (`\`code\``).  
- All external links must be HTTPS and point to the official repository or documentation site.  

---  

## 4. Testing Procedures

### 4.1 Unit Tests

| Component | Test Framework | Coverage Goal |
|-----------|----------------|---------------|
| Python scripts (`scripts/`) | `pytest` | ≥ 80 % line coverage |
| Swift patcher app | XCTest | ≥ 70 % line coverage |
| C/C++ Wine patches | **CMocka** or **Unity** | ≥ 60 % coverage (critical paths only) |

All unit tests must be **deterministic** – they must not depend on external files or network resources. Use temporary directories (`tempfile`) and mock external calls where needed.

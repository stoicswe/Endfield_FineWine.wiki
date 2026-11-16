# Endfield_FineWine Developer Documentation

This document provides comprehensive guidance for developers contributing to **Endfield_FineWine**, the project that patches CrossOver Wine to run *Arknights: Endfield* on Apple Silicon Macs. It covers environment setup, coding standards, project architecture, testing, CI/CD, contribution guidelines, debugging, build/release processes, code review, and development tools.

---

## 1. Introduction

Endfield_FineWine is a set of patches to CodeWeavers' CrossOver Wine (based on Wine 11.0) plus supporting scripts and a Swift patcher application. The goal is to bring *Arknights: Endfield* to macOS by defeating the game's VMProtect/TenProtect anti-tamper layer and ACE anti-cheat, while providing a performant DirectX 11→Metal translation path via DXMT or D3DMetal.

The project is split into several components:

- **Wine patches** (`patches/`) – modifications to Wine's source, including two novel Rosetta 2 bug fixes and a port of dw-proton's anti-cheat work.
- **Build and deployment scripts** (`scripts/`) – automate building the patched Wine, swapping modules into a copy of CrossOver, creating a game bottle, and launching the game.
- **Patcher application** (`patcher-app/`) – a Swift GUI that performs the same steps as the scripts, intended for end users.
- **Documentation** (`docs/`, `project-information/`) – user guides and detailed engineering write-ups.

---

## 2. Development Environment Setup

### 2.1 Hardware & OS Requirements

| Component | Requirement |
|-----------|-------------|
| Mac | Apple Silicon (M‑series). Intel Macs are **not** supported. |
| macOS | 15 (Sequoia) or newer; tested on 27.0 and 26.5. |
| Rosetta 2 | Must be installed (`softwareupdate --install-rosetta --agree-to-license`). |
| CrossOver | **26.3** (licensed), from [codeweavers.com](https://www.codeweavers.com/crossover). |
| Xcode Command Line Tools | `xcode-select --install`. |
| Homebrew | [brew.sh](https://brew.sh) (Apple Silicon default `/opt/homebrew`). |
| Disk space | ~5 GB for the build tree; build time ~10 min on a 10‑core M4, longer on fewer cores. |

### 2.2 Install Dependencies

The build scripts pull most dependencies automatically, but ensure the following are present before starting:

```bash

# Update Homebrew

brew update

# Build tools

brew install bison                  # version >= 3.0 (system bison is 2.3 and too old)
brew install mingw-w64
brew install meson
brew install pkg-config
brew install flex

# Runtime libraries (may be needed for some configurations)

brew install freetype gnutls molten-vk sdl2
```bash

### 2.3 Initial Repository Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install Rosetta 2 if not already present

softwareupdate --install-rosetta --agree-to-license
```python

The build process is orchestrated by `scripts/build-wine.sh`. Running `./scripts/build-wine.sh all` will execute the full pipeline (deps → fetch → patch → configure → build). Each step can also be run individually.

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── patches/                 # Wine patches (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/    # Novel Rosetta 2 fixes
│   │   └── stage2-dwproton/ # Ported dw-proton anti-cheat patches
│   └── ARM/                 # CrossOver ARM patches (experimental)
├── scripts/                 # Build, swap, bottle, launch scripts
│   ├── build-wine.sh        # Build the patched Wine
│   ├── swap-into-crossover.sh # Deploy modules into a CrossOver copy
│   ├── create-bottle.sh     # Create the game bottle
│   ├── launch-endfield.sh   # Direct game launch (unsupported)
│   ├── 01-capture-failure.sh # Capture diagnostic logs
│   └── lib/                 # Shared shell library functions
├── patcher-app/             # FineWine Patcher GUI (Swift)
│   ├── Sources/             # Swift source code
│   ├── Tests/               # Swift unit tests
│   └── Resources/           # App icons, etc.
├── docs/                    # User-facing documentation
├── project-information/      # Engineering research notes
├── mod-injection/           # Research on XXMI/EFMI mod support
├── tests/                   # Python tests (e.g., test-msync-waitall.py)
└── .github/                 # CI workflows and helper scripts
```python

### 3.2 High‑Level Architecture

The project works by **surgically swapping three core Wine modules** into a copy of CrossOver 26.3:

1.  **`ntdll.so`** – contains the two Rosetta 2 signal‑handling fixes (multi‑byte `0F 1F` NOP skip and privileged instruction classification) and the `NtDelayExecution` QPC timing loop.
2.  **`kernel32.dll`** – contains the `KiUser*Dispatcher` int3 spoof that defeats the TenProtect dispatcher probe.
3.  **`ntoskrnl.exe`** – contains 17+ backported NT kernel functions required by the ACE anti‑cheat driver.

All other Wine modules (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries. The patched modules are loaded by CrossOver's `cxcompatdb.so` graphics backend selector, which requires an additional `LC_RPATH` injection into `ntdll.so` so that `libgnutls.30.dylib` can be found at runtime.

The full technical deep‑dives are in `docs/technical.md` and the numbered `project‑information/` files.

---

## 4. Coding Standards and Guidelines

### 4.1 Code Style

- **C code (Wine patches)** – Follow the existing Wine coding style: 4‑space indentation, K&R braces, `snake_case` for variables, `PascalCase` for types. The patches are applied to Wine's source, so they must match the surrounding style exactly.
- **Swift code (patcher‑app)** – Use Swift's API design guidelines: clear, descriptive names, avoid force‑unwraps, prefer `let` over `var` where possible. The existing code uses SwiftUI and follows a MVVM pattern.
- **Shell scripts** – Use `#!/usr/bin/env bash`, `set -euo pipefail`, and `readonly` for constants. Functions are named `step_*` or `lib_*` (in `scripts/lib/`).
- **Python scripts** – Follow PEP 8. Scripts in `.github/scripts/` are utility tools; keep them self‑contained and well‑commented.

### 4.2 Licensing

- **Patches (`patches/`)** – Remain **LGPL‑2.1‑or‑later** (Wine's license). They cannot be relicensed by this project. The `stage2‑dwproton/` patches originate from the dw‑proton (Dawn Winery) project and retain their upstream authors' rights.
- **Original tooling, scripts, documentation, and patcher UI** – Licensed under **GNU GPL‑3.0‑or‑later**. See `LICENSE` for details.
- Always include the appropriate license header when adding new source files. The `patches/README.md` explains the licensing provenance of each patch set.

### 4.3 Commit Messages

Use the conventional commit format:

```html
<type>(<scope>): <subject>

<body>
```python

- **Types:** `fix`, `feat`, `docs`, `style`, `refactor`, `test`, `chore`.
- **Scopes:** `patcher`, `scripts`, `docs`, `patches`, `ci`.
- **Body:** Explain *what* and *why*, not just *how*. Reference issue numbers where applicable.

### 4.4 Documentation

Every new feature, significant refactor, or change to the build pipeline must be documented in the appropriate place:

- User‑facing changes → `docs/` (installation, troubleshooting, etc.)
- Engineering changes → `project‑information/` (research notes, architecture)
- Script usage → inline `--help` or `scripts/README.md`

---

## 5. Testing Procedures

The project has tests at multiple levels.

### 5.1 Unit Tests

**Python tests** (`tests/`):

```bash

# Run all Python tests

python -m pytest tests/
```python

Currently the test suite includes `test-msync-waitall.py`, which validates the MSync wait‑all behaviour under the patched Wine.

**Swift tests** (`patcher-app/Tests/`):

```bash
cd patcher-app
swift test
```javascript

The Swift test suite covers the patcher engine's module‑swapping logic, mod‑chain configuration, and runtime integration tests (e.g., `RuntimeIntegrationTests`). Tests are written using XCTest and should be added for any new engine functionality.

### 5.2 Integration Testing

Because the final target requires a licensed CrossOver and a copy of the game, full integration testing is performed manually on the developer's machine. The standard procedure is:

1.  Build the patched Wine (`./scripts/build-wine.sh all`).
2.  Swap modules into a fresh CrossOver copy (`./scripts/swap-into-crossover.sh`).
3.  Create the game bottle (`./scripts/create-bottle.sh`).
4.  Install the Gryphline launcher and the game via CrossOver's GUI.
5.  Launch with **Launch with DirectX 11** and verify the login screen renders.

The `patcher‑app`'s **Automated Setup…** feature performs steps 2–4 in a single guided flow, which is useful for testing on clean machines.

### 5.3 Known Test Coverage

- The Rosetta 2 NOP‑skip and privileged instruction fixes are verified by the game reaching the login screen.
- The `ntoskrnl.exe` backports are verified by the absence of `unimplemented function` aborts.
- The `LC_RPATH` injection is verified by the game logging `set_graphics_backend using d3dmetal as the graphics backend`.
- The `test-msync-waitall.py` test covers a specific Wine server request.
- The Swift unit tests cover the patcher's file‑manipulation logic but **not** the Wine patches themselves.

---

## 6. CI/CD Pipeline

The project uses **GitHub Actions** for continuous integration. The workflows are defined in `.github/workflows/`.

### 6.1 `build.yml`

Runs on every push and pull request. It:

1.  Sets up the macOS runner (Apple Silicon).
2.  Installs Homebrew dependencies.
3.  Checks out the repository.
4.  Runs `./scripts/build-wine.sh fetch` and `./scripts/build-wine.sh apply` to obtain and patch the Wine source.
5.  Attempts to compile the patched Wine (64‑bit only).
6.  Runs the Python test suite.
7.  Builds the patcher‑app (`swift build`).

If the build fails, the workflow is marked as failed and a log artifact is uploaded

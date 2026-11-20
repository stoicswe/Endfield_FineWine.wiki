# Endfield_FineWine — Developer Documentation

This document describes the development environment, coding standards, architecture, testing, CI/CD, contribution, debugging, build/release processes, and tools for the **Endfield_FineWine** project. It is intended for contributors and maintainers.

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

- **Mac with Apple Silicon** (M1/M2/M3/M4/M5 series). Intel Macs are not supported.
- **macOS 15 (Sequoia) or newer**; tested on macOS 26.5 and 27.0.
- **Rosetta 2** must be installed (required for the x86_64 Wine build):
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```python

### 1.2 Required Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Xcode Command Line Tools** | C/C++ compiler, linker, build tools | `xcode-select --install` |
| **Homebrew** | Package manager for macOS | `https://brew.sh` |
| **Git** | Version control | Included with Xcode CLT or `brew install git` |
| **Python 3** | Build scripts, CI workflows | `brew install python@3` |
| **Swift** | Build the patcher app (Xcode or SwiftPM) | Included with Xcode or `brew install swift` |
| **Node.js** (optional) | For wiki generator scripts | `brew install node` |

### 1.3 Project Dependencies

Install the following via Homebrew (see `scripts/build-wine.sh` for the exact list):
```bash

# Build tools

brew install bison flex meson pkg-config mingw-w64

# Wine build dependencies

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install git make
```bash

**Note:** `bison` must be version 3.0 or newer; macOS’ system `bison` (2.3) is too old. Ensure `which bison` points to the Homebrew version.

### 1.4 Repository Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# The project uses submodules for some components (e.g., Wine source is fetched by scripts).

# No manual submodule init is required; the build scripts handle fetching.

```text

### 1.5 Environment Variables

The build scripts use several environment variables. Common ones:
- `PATH` – must include Homebrew’s `bin` (e.g., `/opt/homebrew/bin`).
- `CC` / `CXX` – set to `clang` / `clang++` (from Xcode CLT).
- `BISON` – path to Homebrew’s bison.
- `MACOSX_DEPLOYMENT_TARGET` – set to `10.14` or later to avoid “segment DLL” linker errors.
- `CX_ROOT` – (runtime) path to the CrossOver app bundle.

---

## 2. Coding Standards and Guidelines

### 2.1 Languages & Toolchains

| Language | Standard | Usage |
|----------|----------|-------|
| **Swift 5.8+** | SwiftPM (`Package.swift`) | Patcher app (`patcher-app/`), runtime tests |
| **Python 3.10+** | PEP 8, type hints encouraged | CI scripts (`.github/scripts/`), build helpers |
| **Bash** | `set -euo pipefail`, `shellcheck` clean | Build/swap/deploy scripts (`scripts/*.sh`) |
| **C** | ANSI C, Wine coding style | Wine patches (`patches/`), runtime tests |

### 2.2 Style & Conventions

- **Swift:** Follow the existing code style in `patcher-app/Sources/`. Use `let`/`var` consistently, prefer `async`/`await` for new code, and document public APIs with `///` comments.
- **Python:** Use 4-space indentation, meaningful variable names, and `if __name__ == "__main__":` guards. Add type hints for function signatures.
- **Shell scripts:** Always use `#!/usr/bin/env bash` and `set -euo pipefail`. Quote all variable expansions. Use `$(command)` for command substitution.
- **C (Wine patches):** Follow the upstream Wine coding style (K&R braces, `#ifdef` guards). Patches should be minimal and well-commented, especially any workarounds for Rosetta 2 or ACE.

### 2.3 Licensing

- Wine patches (`patches/`) are **LGPL-2.1** (inherited from upstream Wine and dw-proton).
- Patcher app and new code are **MIT** (see `LICENSE` file).
- Never bundle proprietary code (CrossOver, GPTK, game files) without explicit permission.

### 2.4 Issue & PR Templates

- Use the provided GitHub issue templates for bugs and feature requests.
- PRs must include a clear description, link to any related issue, and checklist of testing performed.

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/          # Python scripts for CI (wiki generation, release notes, etc.)
│   └── workflows/        # GitHub Actions definitions
├── docs/                 # User and technical documentation
├── mod-injection/        # Research on XXMI/EFMI mod loading
├── patches/              # Wine patches (organized by architecture and stage)
├── patcher-app/          # FineWine Patcher (Swift app)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── scripts/              # Build, swap, bottle, launch scripts
├── tests/                # Runtime and unit tests
└── README.md             # Project overview
```yaml

### 3.2 High-Level Architecture

The project consists of two main components:

1. **FineWine Patcher** (`patcher-app/`): A Swift app that patches a copy of CrossOver 26.3 with custom Wine modules to run *Arknights: Endfield* on Apple Silicon. It automates:
  - Building a minimal 64-bit Wine from source (with Rosetta 2 fixes and ACE anti-cheat patches).
  - Swapping three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into the CrossOver bundle.
  - Creating a properly configured bottle (Windows 11, D3DMetal backend, MSync, etc.).
  - Optionally integrating GPTK4 for improved graphics performance.

2. **FineWine Standalone** (described in `finewine-app/README.md`, not in this repository): A menu bar app that manages Wine prefixes and runs Windows programs with its own Wine runtime.

**Key technical layers:**
```javascript
Arknights: Endfield (x86_64 Windows)
    ↓
CrossOver 26.3 (x86_64 under Rosetta 2)
    ↓
Patched Wine modules:
  - ntdll.so: Rosetta 2 signal fixes (NOP skip, privileged instruction handling)
  - kernel32.dll: int3 stub spoof for KiUser*Dispatcher
  - ntoskrnl.exe: 17 backported NT kernel functions for ACE
    ↓
Graphics: D3DMetal / DXMT (Direct3D 11 → Metal)
    ↓
Apple Silicon GPU (Metal 3/4)
```javascript

### 3.3 Core Scripts

| Script | Purpose |
|--------|---------|
| `scripts/build-wine.sh` | Fetch, configure, and build Wine from source with patches |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into a copy of CrossOver and code-sign |
| `scripts/create-bottle.sh` | Create and configure the game bottle |
| `scripts/launch-endfield.sh` | Launch the game with proper arguments |
| `scripts/package.sh` | Create distributable payload for the patcher app |
| `scripts/test-finewine-runtime.sh` | Run runtime integration tests |

---

## 4. Testing Procedures

### 4.1 Unit Tests

- **Patcher app (Swift):** `cd patcher-app && swift test`
- **Python scripts:** Run with `python -m pytest` (if tests exist) or execute directly to verify functionality.

### 4.2 Runtime Tests

The script `scripts/test-finewine-runtime.sh` runs a suite of tests against the built Wine runtime, covering:
- Basic Wine functionality (prefix creation, registry).
- x64 program execution under FEX.
- Direct3D 11/12 and Vulkan rendering.
- DLSS/MetalFX integration.
- CJK font handling.
- Steam helper integration.

Run with:
```bash
FINEWINE_TEST_EXE=./tests/runtime/x64-hello.c ./scripts/test-finewine-runtime.sh
```bash

### 4.3 Integration Tests

The patcher app contains integration tests (`patcher-app/Tests/FineWinePatcherTests/`) that verify:
- Module swapping and code-signing.
- Bottle creation and configuration.
- Mod chain (EFMI) application and revert.

### 4.4 Manual Testing

- Build the patcher app and run it against a real CrossOver installation.
- Install *Arknights: Endfield* via the Gryphline launcher and verify the game reaches the login screen.
- Test on multiple macOS versions and Apple Silicon chips if possible.

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

The project uses three main workflows (visible in `.github/workflows/`):

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push / PR | Builds the patched Wine, runs tests, and uploads artifacts. |
| `nightly.yml` | Scheduled (daily) | Performs a full build with latest dependencies and nightly release. |
| `update-wiki.yml` | Wiki push / manual | Generates and updates the project wiki from `docs/`. |

### 5.2 Build Pipeline Details

1. **Setup:** Install Xcode CLT, Homebrew, and all dependencies.
2. **Fetch:** Download CrossOver 26.3 Wine source and initialize a git repository.
3. **Apply Patches:** `git apply` all patches from `patches/x64/` in order.
4. **Configure & Build:** Build 64-bit Wine under `arch -x86_64` (Rosetta).
5. **Swap & Sign:** Use `scripts/swap-into-crossover.sh` to deploy into a staging copy of CrossOver and ad-hoc sign.
6. **Test:** Run runtime tests and basic smoke tests.
7. **Package:** Create a `.zip` or `.dmg` of the patched app for distribution.

### 5.3 Nightly Pipeline

- Same as build, but:
  - Uses the latest Wine source and patches from the `main` branch.
  - May build for multiple macOS versions.
  - Creates a GitHub pre-release with the built artifacts.

### 5.4 Wiki Generator

- Runs `scripts/generate-wiki.py` to convert `docs/*.md` into MediaWiki format and pushes to the project wiki.

---

## 6. Contribution Guidelines

### 6.1 Fork & Branch Strategy

- Fork the repository on GitHub.
- Create a feature branch from `main` (e.g., `feature/your-feature`).
- Never commit directly to `main`.

### 6.2 Pull Request Process

1. Ensure all CI checks pass (build, tests, lint).
2. Write a clear PR title and description.
3. Link any related issues.
4. Tag reviewers (typically `stoicswe`).

### 6.3 Code of Conduct

- Be respectful and constructive.
- Harassment or discrimination will not be tolerated.

### 6.4 Issue Reporting

- Use the issue templates.
- Include:
  - macOS version and hardware (e.g., macOS 27.0, M4 Pro).
  - Steps to reproduce.
  - Relevant logs (see debugging section).

### 6.5 Licensing Contributions

- By contributing, you agree that your contributions are licensed under the project’s license (MIT for new code, LGPL for Wine patches).

---

## 7. Debugging and Troubleshooting

### 7.1 Logging

CrossOver’s `bin/wine` is a Perl wrapper that intercepts `WINEDEBUG`. Use **`CX_LOG`** or **`--debugmsg`** to capture Wine debug output:
```bash

# Full log (includes default channels)

CX_LOG=/path/to/cxlog.txt "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+seh,+process,+loaddll" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Lightweight: only errors and all channels on stderr

"$CXBIN/wine" --bottle "Arknights End

# FineWine Development Documentation

FineWine is a gaming compatibility layer for Apple Silicon (ARM) Macs that enables running Windows games—including **Arknights: Endfield**—without Rosetta 2 or CrossOver (standalone), or by patching a licensed copy of CrossOver 26.3 (Patcher).

This documentation is for developers contributing to FineWine. It covers environment setup, project architecture, coding standards, testing, CI/CD, contributions, debugging, builds, releases, and code review.

---

## 1. Overview

### Projects

| Project | Description | Requirements |
|---------|-------------|--------------|
| **FineWine (standalone)** | Menu bar app with its own Wine 12 (native ARM64) runtime, FEX for x64/32-bit emulation, DXMT/KosmicKrisp/MoltenVK graphics, and per-prefix management. | macOS 26+, Apple Silicon, no CrossOver, no Rosetta 2 |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 install so Arknights: Endfield and its ACE anti-cheat run on macOS. | macOS 15+, CrossOver 26.3 (licensed), Rosetta 2 |

### Technology Stack

- **Swift** — FineWine.app and FineWine Patcher.app (macOS UI and core logic)
- **Python** — CI/CD automation scripts (`.github/scripts/`)
- **Shell** — Build, deploy, bottle, and test scripts (`scripts/`)
- **C / C++** — Wine runtime patches (`patches/`)
- **GitHub Actions** — CI/CD (build, nightly, wiki generation)

### Repository Layout (Top Level)

```python
FineWine/
├── .github/
│   ├── scripts/          # Python CI/CD automation scripts
│   └── workflows/        # GitHub Actions (build.yml, nightly.yml, update-wiki.yml)
├── docs/                 # User-facing documentation
├── finewine-app/         # FineWine standalone app (Swift)
├── patches/              # Wine runtime patches (C/C++)
├── project-information/  # Engineering write-ups and research notes
├── scripts/              # Build, deploy, bottle, launch, test scripts
├── tests/                # Test suite (Python and runtime tests)
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```python

---

## 2. Development Environment Setup

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer for Patcher; 26 or newer for standalone FineWine development. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Git** | Installed via Xcode CLT or Homebrew |

### Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Install Build Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 pkgconf ccache

# Runtime libraries (as needed)

brew install freetype gnutls molten-vk sdl2

# Additional workflow dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```html

> **Note:** Homebrew's `bison` must be **≥ 3.0** and must appear before macOS's system `bison` (2.3) on `PATH`. Verify with `which bison` — it must not be `/usr/bin/bison`.

### Environment Variables

Common overrides used by the build scripts:

| Variable | Default | Purpose |
|----------|---------|---------|
| `CX_VER` | `26.3.0` | CrossOver source version to build |
| `BUILD_DIR` | `./build` | Build output directory |
| `JOBS` | all cores | Parallel build jobs |
| `CX_SHA256` | pinned | Checksum for CrossOver source verification |
| `GPTK_DIR` | unset | Path to mounted GPTK DMG `redist/lib/external` |
| `MVK_VER` | `1.4.2` | MoltenVK version |
| `SKIP_MVK` | unset | Skip MoltenVK installation |
| `SKIP_GPTK` | unset | Skip GPTK installation |
| `MOD_CHAIN` | unset | Enable mod-chain (EFMI) patching step |
| `FINEWINE_ZERO_PAGES` | unset | Enable zero-page memory backing (runtime) |

### Verify the Setup

```bash

# Check toolchain

xcode-select -p
brew --version
bison --version

# Verify repository structure

ls scripts/ patches/ finewine-app/ patcher-app/ tests/
```text

---

## 3. Project Structure & Architecture

### FineWine (Standalone)

A menu bar application that manages Wine prefixes, runs installed Windows programs, and creates Mac app shortcuts for them.

**Core Components:**

| Component | Responsibility |
|-----------|----------------|
| Wine 12 (native ARM64) | Windows API layer with FineWine patches |
| FEX | x64 and 32-bit Windows code emulation on Apple Silicon |
| DXMT | Direct3D 10/11 → Metal |
| KosmicKrisp / MoltenVK | Vulkan on Metal |
| vkd3d / vkd3d-proton | Direct3D 12 on Vulkan |
| WineD3D, DXVK, mtld3d | Direct3D 9 and older |

**Runtime Format (`runtime.json`):**

FineWine runtimes are described by a `runtime.json` manifest at version 2 (format 3 adds runner runtimes). Key fields include `id`, `name`, `version`, `wineVersion`, `architecture`, `graphics`, `capabilities`, `environment`, and `prefixSetup`.

Example:
```json
{
  "id": "finewine-12.0-rc1-1",
  "name": "FineWine 12.0-rc1",
  "version": "1",
  "wineVersion": "12.0-rc1",
  "architecture": "arm64",
  "graphics": {
    "dxmt": { "dllPath": "lib/dxmt", "overrides": { "d3d11": "n,b" } }
  },
  "capabilities": ["msync", "dlss", "upscaling", "gameMode"]
}
```text

### FineWine Patcher

Patches a licensed CrossOver 26.3 installation by swapping only the modified Wine modules into a copy of the app.

**Swapped Modules:**

| Module | Responsibility |
|--------|----------------|
| `ntdll.so` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | NT kernel backports, ACE-CORE support |
| `lsass.exe` | Stub required by ACE-CORE |
| `wineboot.exe` | Starts `lsass.exe` stub at boot |
| `wineserver` | Token and directory kernel objects |
| `rundll32.exe` | Fixes bottle creation on macOS 26 |
| `winemac.so`, `winemac.drv`, `dwmapi.dll` | Launcher transparency and Dock icons |

### Key Directories

| Directory | Contents |
|-----------|----------|
| `finewine-app/` | Standalone macOS app (Swift) |
| `patcher-app/` | FineWine Patcher macOS app (Swift) |
| `patches/` | Wine patches organized by stage (`x64/stage1-macos/`, `x64/stage2-dwproton/`, `ARM/`) |
| `scripts/` | Build, deploy, bottle, launch, and test scripts |
| `tests/` | Test suite |
| `docs/` | User documentation |
| `project-information/` | Engineering write-ups (numbered notes 00–61) |
| `.github/scripts/` | Python CI/CD automation |
| `.github/workflows/` | GitHub Actions workflows |

---

## 4. Coding Standards & Guidelines

### Swift (finewine-app, patcher-app)

- Follow [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/).
- Use `struct` over `class` for value types unless reference semantics are required.
- Prefer `let` over `var`; minimize mutability.
- Use `guard` statements for early exits.
- Document public APIs with `///` comments.
- Keep view logic separate from business logic (MVVM-ish separation).
- All user-facing strings must be localized (`.lproj` folders).
- Runtime patches and settings must declare capabilities in `runtime.json` when they require runtime support.

### Python (`.github/scripts/`)

- Target Python 3.
- Use type hints where practical.
- Follow PEP 8 formatting.
- Scripts must be executable and include a shebang (`#!/usr/bin/env python3`).
- Handle errors gracefully with clear exit codes and messages.
- Log to stdout/stderr for CI capture.

### Shell Scripts (`scripts/`)

- Use `#!/usr/bin/env bash`.
- Enable strict mode: `set -euo pipefail`.
- Quote all variable expansions.
- Use `local` for function-scoped variables.
- Provide `--help` output for user-facing scripts.
- Log step output to `build/<step>.log` where applicable.

### C / C++ (Runtime Patches)

- Follow Wine coding style where modifying Wine sources.
- New files should match surrounding Wine code conventions.
- Patches must be self-contained and clearly commented.
- Architecture guards (`#ifdef __x86_64__`, `#ifdef __aarch64__`) must be explicit.
- Test additions go in `tests/runtime/`.

### Commit Conventions

- Use imperative mood: "Fix crash on launch" not "Fixed crash".
- Reference issue numbers when applicable: `Fixes #123`.
- Keep commits atomic and focused.
- Include a body for non-trivial changes explaining *why*, not just *what*.

---

## 5. Testing Procedures

FineWine has tests enabled. The test suite includes Python scripts and runtime tests.

### Test Structure

| Path | Description |
|------|-------------|
| `tests/test-arm64ec-unwind.py` | ARM64EC unwind tests |
| `tests/test-arm64ec-thunks.py` | ARM64EC thunk tests |
| `tests/test-msync-waitall.py` | MSync wait-all tests |
| `tests/runtime/make-icons.py` | Runtime icon generation test |
| `tests/runtime/*.c` | C-based runtime tests (compiled and run against the runtime) |

### Running Tests

```bash

# Run the full runtime test suite

./scripts/test-finewine-runtime.sh

# Run specific test categories

./scripts/test-finewine-runtime.sh --help  # for available options
```html

### Writing Runtime Tests

Runtime tests are C programs located in `tests/runtime/`. They are compiled against the built runtime and executed to verify behavior across architectures (ARM64, x64 under FEX, 32-bit).

Example test structure:
```c

# include <stdio.h>

# include <windows.h>

int main(void) {
    // Test specific behavior
    printf("test-name: ok\n");
    return 0;
}
```text

### Test Categories

| Category | Coverage |
|----------|----------|
| Memory | Zero pages, commit-on-use, lookup tables |
| Graphics | D3D9, D3D11, D3D12, Vulkan, DXMT, KosmicKrisp, MoltenVK |
| Audio | Device periods, buffer matching |
| Input | Raw mouse, game controllers |
| Threading | Suspend/resume, critical sections, mutexes |
| Compatibility | CJK text, input methods, Steam bridge |

### Continuous Testing

Tests run as part of the CI build workflow. Failing tests block merge.

---

## 6. CI/CD Pipeline

FineWine uses GitHub Actions for continuous integration and delivery.

### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push, PR, release | Build FineWine app, run tests, produce artifacts |
| `nightly.yml` | Schedule (nightly) | Build nightly runtime and app |
| `update-wiki.yml` | Schedule / manual | Generate wiki documentation from repo |

### Build Workflow (`build.yml`)

1. Checkout repository
2. Install dependencies (Homebrew packages)
3. Build Wine runtime
4. Build FineWine.app
5. Run test suite
6. Code sign (if `CODESIGN_ID` secret is present)
7. Notarize (if `NOTARIZE=1` and notary secrets present)
8. Publish release assets

### Nightly Workflow (`nightly.yml`)

- Runs on a schedule
- Produces nightly runtime archives
- Uploads as `finewine-runtime` artifact
- Not marked as "latest"

### Wiki Generation (`update-wiki.yml`)

- Generates documentation wiki from `docs/` and `project-information/`
- Runs on schedule or manual dispatch

### Required CI Secrets

| Secret | Purpose |
|--------|---------|
| `MACOS_S

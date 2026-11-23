# Development Guide

This document describes the development environment, coding standards, project architecture, testing, CI/CD, contribution guidelines, debugging, build/release processes, and code review practices for **Endfield_FineWine**.

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

- **Mac with Apple Silicon** (M1/M2/M3/M4/M5 series). Intel Macs are not supported.
- **macOS** 15 (Sequoia) or newer; tested on macOS 26.5 and 27.0.
- **Rosetta 2** must be installed (if not already present):
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash

### 1.2 Software Dependencies

Install the following using Homebrew (on Apple Silicon, `/opt/homebrew`):

```bash

# Build tools

brew install bison meson pkg-config flex mingw-w64

# Wine build dependencies

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install git make
```bash

Ensure `bison` is version 3.0 or newer and is ahead of the system bison (2.3) on your `PATH`. The Homebrew `bison` is usually installed in `/opt/homebrew/bin`; make sure it appears before `/usr/bin` in `PATH`.

**Xcode Command Line Tools** are also required:
```bash
xcode-select --install
```bash

### 1.3 Repository Setup

Clone the repository and initialize any submodules (if applicable):
```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
git submodule update --init --recursive
```bash

### 1.4 Environment Variables

The build scripts use several environment variables. At minimum, ensure your shell profile sets:
```bash
export PATH="/opt/homebrew/bin:$PATH"
export HOMEBREW_PREFIX="/opt/homebrew"
```bash

For building Wine, the scripts set `CC`, `CXX`, `BISON`, etc. automatically, but you can override them if needed.

---

## 2. Coding Standards and Guidelines

This project follows the conventions of the languages used. Adhere to the existing style in each file.

### 2.1 Python

- **Style**: PEP 8 (4-space indentation, 79-char line limit where practical).
- **Scripts**: Utility scripts in `.github/scripts/` and `patcher-app/scripts/` should be self-contained and executable (`#!/usr/bin/env python3`).
- **Testing**: Use the `unittest` framework. Tests live under `tests/`.
- **Dependencies**: Prefer the standard library; if a third-party library is needed, document it in the script's docstring and ensure it is available in the CI environment.

### 2.2 Swift

- The **FineWine Patcher** app (`patcher-app/`) is written in Swift (SwiftPM).
- Follow Apple's Swift API Design Guidelines and the existing code style in the `Sources/` folder.
- Use `swiftformat` or `swiftlint` if integrating (currently not enforced in CI).

### 2.3 Shell Scripts

- Use `#!/usr/bin/env bash` as the shebang.
- Quote all variable expansions.
- Use `set -euo pipefail` at the top of scripts that are meant to be robust.
- Functions should be prefixed with the script name or a short namespace (e.g., `fw_log`, `cx_swap`).

### 2.4 Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) style:
```javascript
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```html
- **Types**: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `build`, `ci`, `perf`, `revert`.
- **Scopes**: e.g., `patcher-app`, `scripts`, `patches`, `docs`.
- **Examples**:
  - `fix(patches): add 0F 1F NOP skip for Rosetta 2`
  - `docs(installation): update GPTK4 instructions`
  - `chore(build): update Homebrew dependency versions`

### 2.5 Licensing

All new code must be licensed under the project's license (see `LICENSE` file in the repository root). Include the license header in source files if the project requires it.

---

## 3. Project Structure and Architecture

The repository is organized into several major components:

```text
Endfield_FineWine/
├── docs/                     # User and engineering documentation
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   └── project-information/  # Deep-dive engineering write-ups
├── patches/                  # Wine, FEX, DXMT, MoltenVK patches
│   ├── x64/                  # Patches for x86_64 Wine (Rosetta 2)
│   ├── ARM/                  # Patches for ARM64 Wine
│   ├── runtime/              # FineWine runtime patches
│   ├── dxmt/                 # DXMT patches
│   ├── fex/                  # FEX patches
│   └── moltenvk/             # MoltenVK patches
├── scripts/                  # Build, swap, bottle, and utility scripts
│   ├── build-wine.sh         # Build the patched Wine
│   ├── swap-into-crossover.sh# Deploy into a CrossOver copy
│   ├── create-bottle.sh      # Create the game bottle
│   ├── launch-endfield.sh    # Launch the game directly (unsupported)
│   ├── build-finewine-runtime.sh
│   ├── build-fex.sh
│   ├── build-dxmt.sh
│   ├── build-moltenvk.sh
│   └── lib/                  # Shared script libraries
├── finewine-app/             # FineWine standalone app (Swift)
├── patcher-app/              # FineWine Patcher app (Swift)
│   ├── Sources/
│   └── Tests/
├── tests/                    # Python and runtime tests
│   ├── test-msync-waitall.py
│   └── runtime/              # C test programs for the runtime
├── mod-injection/            # Mod loading research (docs only)
└── .github/                  # CI workflows and utility scripts
    ├── workflows/            # GitHub Actions definitions
    └── scripts/              # Release and issue management scripts
```text

### 3.1 High-Level Architecture

```text
┌─────────────────────────────────────────────────────┐
│                  FineWine Patcher                    │
│   (Swift app: creates patched CrossOver copy)       │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│         CrossOver_Endfield_Patch.app                 │
│   - Stock CodeWeavers CrossOver 26.3                 │
│   - Swapped patched Wine modules (ntdll, kernel32,  │
│     ntoskrnl)                                        │
│   - Optional GPTK4 D3DMetal framework                │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│              "Arknights Endfield" Bottle             │
│   - Windows 11 64-bit prefix                        │
│   - Game installed via Gryphline launcher           │
│   - Graphics backend: D3DMetal or DXMT               │
└─────────────────────────────────────────────────────┘
```text

The patched Wine contains three key modifications:
1. **Rosetta 2 signal fixes** (`ntdll.so`): skip `0F 1F` NOPs and correctly deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions.
2. **ACE anti-cheat port** (`kernel32.dll`, `ntoskrnl.exe`): `KiUser*Dispatcher` int3 spoof, 17 `ntoskrnl.exe` backports, and QPC-based `NtDelayExecution`.
3. **Module swap**: Only these three modules are replaced; everything else (graphics, audio, fonts) remains stock CodeWeavers.

---

## 4. Testing Procedures

### 4.1 Unit Tests

The project contains unit tests in multiple languages:

**Python tests** (run from the repository root):
```bash
python -m pytest tests/ -v
```python

**Swift tests** (for the patcher app):
```bash
cd patcher-app
swift test
```python

**Runtime tests**: The `tests/runtime/` directory contains C programs that exercise specific features of the FineWine runtime (when used standalone). These are built and run by `scripts/test-finewine-runtime.sh`.

### 4.2 Integration Tests

Integration tests verify the full build pipeline. The primary integration test is `scripts/test-finewine-runtime.sh`, which:
- Builds the runtime
- Creates a prefix
- Runs a suite of C test programs (x64, ARM64, 32-bit)
- Checks windowing, Direct3D, Vulkan, audio, and networking

Run it with:
```bash
FINEWINE_TEST_FULLSCREEN=1 ./scripts/test-finewine-runtime.sh
```bash

### 4.3 Manual Testing

For the patched CrossOver path, the manual test is:
1. Build the patched Wine (`./scripts/build-wine.sh all`)
2. Swap into CrossOver (`./scripts/swap-into-crossover.sh`)
3. Create the bottle (`./scripts/create-bottle.sh`)
4. Install the Gryphline launcher and the game
5. Launch with DirectX 11

See `docs/installation.md` for detailed steps.

---

## 5. CI/CD Pipeline

The repository uses GitHub Actions for continuous integration. Workflows are defined in `.github/workflows/`:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push / PR | Builds the patched Wine, runs tests, and uploads artifacts |
| `nightly.yml` | Schedule (daily) | Nightly build with latest upstream sources |
| `update-wiki.yml` | Push to `main` (or manual) | Generates and updates the project wiki from `docs/` |

### 5.1 Local CI Execution

To run a workflow locally, you can use the `act` tool (if installed) or simply execute the steps described in the workflow YAML files manually. The build steps are also encapsulated in the shell scripts (`build-wine.sh`, `test-finewine-runtime.sh`, etc.).

### 5.2 Pipeline Stages

The `build.yml` workflow typically performs:
1. **Dependency installation** (Homebrew packages)
2. **Source fetch** (download CrossOver Wine source)
3. **Patch application** (`git apply` all patches)
4. **Build** (`make -j`)
5. **Swap into CrossOver** (staging copy)
6. **Smoke test** (launch a trivial Windows program)
7. **Artifact upload** (patched modules as a zip)

The `nightly.yml` workflow additionally updates the Wine and other submodule sources before building.

---

## 6. Contribution Guidelines

### 6.1 Pull Requests

- **Scope**: PRs should be focused on a single logical change.
- **Tests**: Add tests for new functionality or bug fixes. For C/Python code, add a test under `tests/`. For build changes, ensure the CI passes.
- **Documentation**: Update relevant documentation files (`docs/`, `README.md`) if the change affects users or the build process.
- **Commit history**: Squash merge commits before requesting review; a clean, linear history is preferred.

### 6.2 Issue Reporting

Use the GitHub issue tracker. Include:
- macOS version (`sw_vers`)
- CrossOver version (`defaults read .../Info.plist CFBundleVersion`)
- Steps to reproduce
- Relevant logs (captured with `scripts/01-capture-failure.sh` or `CX_LOG`)

### 6.3 Code Review

All PRs require at least one review from a maintainer. The reviewer should verify:
- The change adheres to the coding standards.
- Tests are added/updated.
- Documentation is updated if necessary.
- No obvious performance or security regressions.

### 6.4 Licensing and Attribution

By contributing, you agree that your contributions are licensed under the project's open-source license (see `LICENSE`). Any new patches or code must include appropriate attribution if derived from other open-source projects (e.g., dw-proton, FEX, DXMT).

---

## 7. Debugging and Troubleshooting

### 7.1 Logging

The project uses several logging mechanisms:

**CrossOver/Wine logging**:
- Set `CX_LOG` to a file path to capture CrossOver's wrapper log.
- Use `--debugmsg` with Wine debug channels (e.g., `+seh,+process,+loaddll`) when launching via `bin/wine`.
- Example:
  ```bash
  CX_LOG=/tmp/cxlog.txt /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle "Arknights Endfield" --debugmsg "+seh,+loaddll,+process" \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

**FineWine runtime logging** (for standalone app):
- Set `WINEDEBUG` environment variable for the prefix.

**Script debugging**:
- Most scripts support `set -x` for trace output (uncomment or run with `bash -x`).

### 7.2 Common Issues and Solutions

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `CrossOver_Endfield

# Endfield_FineWine — Developer Documentation

## Table of Contents

1. [Introduction](#introduction)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
5. [Build and Release Processes](#build-and-release-processes)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Testing Procedures](#testing-procedures)
8. [Contribution Guidelines](#contribution-guidelines)
9. [Code Review Procedures](#code-review-procedures)
10. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
11. [Development Tools and Links](#development-tools-and-links)

---

## Introduction

This document provides comprehensive development documentation for **Endfield_FineWine**, a project that enables running *Arknights: Endfield* on Apple Silicon Macs through a custom-patched CrossOver Wine. The project consists of Wine patches, build/deployment scripts, a Swift-based patcher app, and extensive documentation.

**Target audience:** Developers who wish to understand, modify, or contribute to the project.

---

## Development Environment Setup

### Hardware & OS Requirements

- **Mac:** Apple Silicon (M-series). Intel Macs are **not** supported.
- **macOS:** 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5.
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`).
- **CrossOver:** Version **26.3** specifically, licensed from [CodeWeavers](https://www.codeweavers.com/crossover).
- **Disk space:** ~5 GB for the build tree.
- **Build time:** ~10 min on a 10-core M4; 1.5–2.5 hours on a 3-vCPU CI runner.

### Software Dependencies

Install the following using Homebrew (`/opt/homebrew` on Apple Silicon):

```bash

# Toolchain

brew install bison flex mingw-w64 meson pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install git make
```bash

**Note:** Homebrew’s `bison` must be ≥3.0 and ahead of macOS’s system bison (2.3). Verify with `which bison` (must NOT be `/usr/bin/bison`).

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Getting the Source

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

---

## Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── patches/                 # Wine patch inventory (LGPL-2.1)
│   ├── stage1-macos/        # Our Rosetta 2 signal fixes
│   └── stage2-dwproton/     # dw-proton anti-cheat patches
├── scripts/                 # Build, deploy, and utility scripts
│   ├── build-wine.sh        # Build the patched Wine
│   ├── swap-into-crossover.sh  # Deploy into CrossOver
│   ├── create-bottle.sh     # Create the game bottle
│   ├── launch-endfield.sh   # Launch the game
│   ├── 01-capture-failure.sh # Capture failure logs
│   └── README.md            # Script documentation
├── patcher-app/             # FineWine Patcher.app (SwiftPM)
├── docs/                    # Full engineering write-up and user guides
├── .github/
│   ├── scripts/             # CI helper scripts
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/           # GitHub Actions workflows
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── README.md                # Quick start
├── LICENSE                  # MIT for scripts/docs, LGPL for patches
└── CONTRIBUTING.md          # Contribution guidelines
```yaml

### High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 mode| D3DMetal["Apple D3DMetal (DirectX -> Metal)"]
    D3DMetal --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

**Key components:**
- **Patched Wine modules:** Three modules are swapped into CrossOver: `ntdll.so` (Rosetta fixes + QPC timing), `kernel32.dll` (int3 spoof), `ntoskrnl.exe` (17 kernel backports).
- **Build system:** A minimal 64-bit-only Wine is built from CrossOver 26.3 source using standard toolchain (no custom clang required).
- **Deployment:** The patched modules are swapped into a copy of CrossOver, which is re-sealed with an ad-hoc signature.
- **Graphics:** The game runs in DirectX 11 mode, translated by Apple’s D3DMetal to Metal.

---

## Coding Standards and Guidelines

### Bash Scripts

- Use `set -euo pipefail` at the top of every script.
- Follow [ShellCheck](https://www.shellcheck.net/) recommendations; treat warnings as errors.
- Use `#!/usr/bin/env bash` shebang.
- Quote all variable expansions.
- Provide `--help` output for complex scripts.

### Python Scripts (CI helpers)

- Follow [PEP 8](https://peps.python.org/pep-0008/).
- Use type hints for function signatures.
- Include a `if __name__ == "__main__":` guard.
- Document arguments with argparse help strings.

### Documentation

- Write in Markdown; use the same heading hierarchy as this document.
- Tag claims with confidence levels: `[confidence: high/medium/low]`.
- Mark corrections or verifier cautions with `⚠️ VERIFIER CAUTION`.
- Keep user-facing docs separate from engineering notes (see `docs/` structure).

### Licensing

- **Scripts and documentation:** MIT (see `LICENSE`).
- **Patches:** LGPL-2.1-or-later (Wine’s license); dw-proton patches retain upstream author rights.

---

## Build and Release Processes

### Building the Patched Wine

The build process is orchestrated by `scripts/build-wine.sh`. It performs the following steps:

```bash

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build
./scripts/build-wine.sh build      # Compile with make
```bash

**Build details:**
- The build is 64-bit-only, under `arch -x86_64` (Rosetta host).
- No `cx-llvm` / `win32on64` needed (Endfield is 64-bit).
- Output: `build/wine-build64/dlls/ntdll/ntdll.so`, etc.

### Deploying into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
1. Copies `/Applications/CrossOver.app` to a staging folder.
2. Swaps the three patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`.
3. Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`.
4. Re-seals the bundle with an ad-hoc signature.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Creating the Game Bottle

```bash
./scripts/create-bottle.sh
```bash
Creates a Windows 11 64-bit bottle named "Arknights Endfield" with D3DMetal, DLSS, and MSync enabled.

### Building the Patcher App (GUI)

The `patcher-app/` directory contains a SwiftPM project that builds `FineWine Patcher.app`. It automates the module swap and re-seal process without requiring developer tools.

```bash
cd patcher-app
swift build -c release
```bash

### Release Process

1. Tag a release on GitHub.
2. The `update-wiki.yml` workflow generates documentation from `docs/`.
3. The `build.yml` workflow builds the patched Wine and uploads artifacts.
4. The release is published with:
  - `FineWine Patcher.app` (bundled patched Wine modules + MoltenVK).
  - Release notes generated by `scripts/generate-release-notes.py`.

---

## CI/CD Pipeline

The project uses GitHub Actions with three workflows:

### 1. `build.yml`

- **Trigger:** Push to `main` or pull request.
- **Jobs:** Builds the patched Wine on a macOS runner, archives the three modules, and uploads them as artifacts.
- **Purpose:** Verify the build succeeds and provide pre-built modules for testing.

### 2. `nightly.yml`

- **Trigger:** Scheduled (daily).
- **Jobs:** Same as `build.yml`, but runs on a clean runner to catch regressions.
- **Purpose:** Ensure the build remains stable over time.

### 3. `update-wiki.yml`

- **Trigger:** Push to `main` (or manual dispatch).
- **Jobs:** Runs `scripts/generate-wiki.py` to convert `docs/*.md` into the project wiki.
- **Purpose:** Keep the GitHub wiki in sync with the documentation.

**Helper scripts:**
- `.github/scripts/generate-wiki.py` — parses Markdown and updates wiki pages.
- `.github/scripts/generate-release-notes.py` — generates release notes from commit history.

---

## Testing Procedures

**Note:** This project has **no automated tests** (`Has Tests: False`). Validation is performed manually on target hardware.

### Manual Testing Steps

1. Build the patched Wine: `./scripts/build-wine.sh all`.
2. Deploy into CrossOver: `./scripts/swap-into-crossover.sh`.
3. Create the bottle: `./scripts/create-bottle.sh`.
4. Install the Gryphline launcher into the bottle via CrossOver’s GUI.
5. Launch the game using `CrossOver_Endfield_Patch.app` and select **Launch with DirectX 11**.
6. Verify the game reaches the login screen and is playable.

### Regression Testing

After any patch or script change, re-run the above steps. Use `DEBUG=light ./scripts/launch-endfield.sh` to capture Wine error logs during testing.

---

## Contribution Guidelines

### How to Contribute

1. **Report issues** on the GitHub issue tracker. Include logs captured with `scripts/01-capture-failure.sh`.
2. **Submit pull requests** for:
  - Build/deploy

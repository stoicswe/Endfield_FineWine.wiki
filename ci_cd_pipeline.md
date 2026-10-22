# Endfield_FineWine — Developer Documentation

## Overview

Welcome to the developer documentation for **Endfield_FineWine**. This project provides the custom patches, build scripts, and tooling required to run *Arknights: Endfield* on Apple Silicon macOS via a patched CrossOver Wine environment.

This document serves as the authoritative guide for developers looking to understand the codebase architecture, set up a development environment, contribute patches, run tests, or modify the automated CI/CD pipelines.

---

## 1. Development Environment Setup

To build, modify, and test the Endfield_FineWine patches, you must configure a development environment matching the target specifications.

### Hardware & OS Requirements

- **Architecture:** Apple Silicon (M-series: M1, M2, M3, M4, Pro, Max, Ultra). *Intel Macs are not supported.*
- **macOS Version:** 15 (Sequoia) or newer (tested on macOS 26.5, 27.0).
- **Rosetta 2:** Required to run the x86_64 Wine build. Ensure it is installed:
    ```bash
    softwareupdate --install-rosetta --agree-to-license
```bash

### Tooling & Dependencies

The project relies on standard macOS development tools and specific package managers.

1.  **Xcode Command Line Tools (CLT):**
    ```bash
    xcode-select --install
```bash
2.  **Homebrew:** Install the package manager for macOS:
    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash
3.  **Core Build Dependencies (via Homebrew):**
    ```bash
    brew install bison mingw-w64 meson pkg-config git flex
```bash
    *Note: Ensure the Homebrew `bison` (version $\ge$ 3.0) is ahead of the macOS system `bison` (version 2.3) on your `PATH` to avoid configure-time failures.*

### Licensed Inputs (Provided by the User)

Because this project performs compatibility layer modifications, it does not bundle proprietary software. You must supply:
- **CrossOver 26.3:** A licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover).
- **Apple Game Porting Toolkit 4 (GPTK4):** Optional but highly recommended for best performance. Downloaded from Apple's developer portal.
- **Arknights: Endfield:** A licensed copy of the game installed via the Gryphline launcher.

---

## 2. Coding Standards and Guidelines

Adhering to consistent standards ensures that patches apply cleanly and the automation scripts function reliably across CI runners.

### Shell Scripts (`scripts/`)

Build, deployment, and bottle creation scripts are written in Bash.
- **Portability:** Target Bash 5+ on macOS. Use `set -euo pipefail` at the start of scripts to fail fast on errors.
- **UI vs. CI Mode:** The build scripts support a terminal UI dashboard for interactive runs. In CI or piped environments, set `NO_UI=1` to force plain log output:
    ```bash
    NO_UI=1 ./scripts/build-wine.sh all
```python
- **Logging:** All build logs must write to the `build/` directory (e.g., `build/<step>.log`).

### Python Scripts (`.github/scripts/` & `tests/`)

Python 3 is used for CI helpers, issue bots, and unit tests.
- **Style:** Follow PEP 8. Use type hints for function signatures where applicable.
- **Idempotency:** Scripts that modify GitHub state (e.g., `.github/scripts/update-issue-version-dropdowns.py`) must be idempotent to allow safe re-runs in CI.

### Swift GUI (`patcher-app/`)

The patcher application is written in Swift using Swift Package Manager (SwiftPM).
- **Concurrency:** Utilize Swift Concurrency (`async/await`, `Task`) for network requests and file operations to keep the UI responsive.
- **Error Handling:** Use custom `Error` enums (e.g., `PatchError`) to provide clear, actionable feedback to the user during the patching pipeline.

### Wine Patch Formatting (`patches/`)

Patches targeting Wine must be formatted as standard unified diffs (`git diff` format).
- **Context:** Maintain at least 3 lines of context around modifications to simplify rebasing onto CrossOver's Wine fork (`winecx`).
- **Commit Messages:** Clearly describe the upstream origin (e.g., dw-proton commit hashes) and the specific functional impact (e.g., "Fix Rosetta 2 classification of privileged `mov cr3` instructions").

---

## 3. Project Structure and Architecture

The project is modular, separating the core Wine patches, the build/deployment scripts, the GUI wrapper, and extensive technical documentation.

```bash
Endfield_FineWine/
├── patches/                     # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/            # Novel Rosetta 2 bug fixes (signal_x86_64.c)
│   ├── stage2-dwproton/         # Ported dw-proton ACE patches
│   │   └── ace-core/            # ACE-CORE driver regression fixes
│   └── moltenvk/                # Patched MoltenVK for Vulkan rendering
├── scripts/                     # Bash automation scripts
│   ├── build-wine.sh            # Orchestrates fetching, patching, and building Wine
│   ├── swap-into-crossover.sh   # Deploys patched modules into a copy of CrossOver
│   ├── create-bottle.sh         # Configures the "Arknights Endfield" bottle
│   └── launch-endfield.sh       # Starts the game with optimal DX11 flags
├── patcher-app/                 # FineWine Patcher GUI (SwiftPM)
│   ├── Sources/
│   │   └── FineWinePatcher/    # PatcherEngine, ModChain, and SwiftUI Views
│   └── Tests/                   # Swift unit tests (e.g., ModChainTests)
├── docs/                        # User-facing and engineering guides
├── .github/scripts/             # Python automation scripts for issues/releases
└── tests/                       # Python test suite (e.g., test-msync-waitall.py)
```python

### Core Architecture: The Surgical Module Swap

Instead of compiling a complete replacement for CrossOver, the project builds a **minimal 64-bit-only Wine** and surgically swaps **only three core modules** into a copy of the stock CrossOver application. This preserves CodeWeavers' proprietary graphics payloads (D3DMetal, DXMT) and system integration.

```html
[Stock CrossOver 26.3] ──(copy)──> [CrossOver_Endfield_Patch.app]
                                            │
                     ┌──────────────────────┼──────────────────────┐
                     ▼                      ▼                      ▼
    lib/wine/x86_64-unix/ntdll.so   lib/wine/x86_64-windows/   lib/wine/x86_64-windows/
    (Rosetta NOP fixes,             kernel32.dll               ntoskrnl.exe
     QPC timing)                    (KiUser* int3 spoof)       (17 ntoskrnl backports)
```bash

#### The `LC_RPATH` Dependency Injection

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` to select graphics backends. Because our minimal build lacks the custom rpath, `cxcompatdb.so` fails to load its dependency on `libgnutls.30.dylib`, silently falling back to broken WineD3D.

To fix this, the deployment scripts inject the required search path directly into `ntdll.so`'s Mach-O header:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## 4. Testing Procedures

Testing is divided into automated unit tests, script validation, and manual hardware verification on physical Apple Silicon Macs.

### Automated Unit Tests

The repository includes Python tests to verify core synchronization logic and Swift tests for the GUI patcher.
- **Python Test Suite:** Run the MSync wait-all tests with:
    ```bash
    python -m pytest tests/
```python
- **Swift Patcher Tests:** Verify the mod-chain configuration parsing and state machine logic:
    ```bash
    cd patcher-app && swift test
```python

### Script Diagnostics

- **Telemetry & Privacy Check:** The patcher app bundles a script to verify that no telemetry data is leaked outside the local environment:
    ```bash
    python patcher-app/scripts/check-telemetry-privacy.py
```python

### Hardware Integration Testing

Because anti-cheat behavior is highly environment-specific, developers must perform physical hardware tests on actual Apple Silicon Macs (M-series).

1.  **Build & Deploy:** Build the patched Wine and deploy it using the scripts.
2.  **Verify Anti-Cheat Bypass:** Launch the game with debug logging enabled

# Endfield_FineWine — Development Documentation

This document serves as the definitive guide for developers contributing to, building, and maintaining the Endfield_FineWine project. It consolidates the project's architecture, build processes, testing strategies, and contribution guidelines.

## 1. Project Overview

**Endfield_FineWine** is a compatibility project designed to run **Arknights: Endfield** on Apple Silicon macOS using a custom-patched CrossOver Wine distribution. The project addresses three primary technical challenges:

1.  **Rosetta 2 Compatibility:** Fixing specific x86_64-to-ARM64 translation bugs that cause VMProtect/TenProtect protectors to crash.
2.  **Anti-Cheat (ACE) Compatibility:** Porting patches from the Linux `dw-proton` project to satisfy Endfield's ACE anti-cheat requirements.
3.  **Graphics Translation:** Ensuring the game renders correctly via Apple's D3DMetal framework.

The project does not contain the game, CrossOver, Wine, or Apple's Game Porting Toolkit (GPTK). It provides the scripts and patches to build and deploy a custom CrossOver instance.

## 2. Development Environment Setup

### 2.1 System Requirements

| Requirement | Details |
|-------------|---------|
| **Operating System** | macOS 15 (Sequoia) or newer (tested on 27.0, 26.5) |
| **Architecture** | Apple Silicon (M-series). **Intel is not supported.** |
| **Rosetta 2** | Required for x86_64 Wine builds (`softwareupdate --install-rosetta --agree-to-license`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10–60 minutes (depends on CPU core count) |

### 2.2 Installing Dependencies

The project relies on Homebrew for most development tools. Ensure you have Xcode Command Line Tools installed first.

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install bison gnutls mingw-w64 pkg-config sdl2

# Note: `cx-llvm` is currently unavailable (see Risk #3 in docs/08-risks-unknowns-open-questions.md)

# You must build the patched clang/LLVM from the CrossOver source tarball.

```bash

**Critical Note on `bison`:**
The system-provided `bison` (version 2.3) is too old. Ensure Homebrew's `bison` is first on your `PATH`:
```bash
export PATH="/opt/homebrew/opt/bison/bin:$PATH" # or /usr/local on Intel
which bison # Should point to /opt/homebrew/Cellar/bison/*/bin/bison
```bash

### 2.3 Cloning the Repository

```bash
git clone <repository-url> Endfield_FineWine
cd Endfield_FineWine
```python

## 3. Coding Standards and Guidelines

The project consists primarily of **Bash** (`.sh`) and **Python** (`.py`) scripts. Adhering to consistent standards ensures maintainability.

### 3.1 Shell Scripts (`.sh`)

- **Shebang:** Use `#!/usr/bin/env bash`.
- **Error Handling:** Scripts should exit on error (`set -e`) and treat unset variables as errors (`set -u`). Use `||`, `&&` carefully.
- **Quoting:** Always quote variables (`"${VAR}"`).
- **Linting:** Use `shellcheck` for syntax checking.
    ```bash

# Install shellcheck

    brew install shellcheck

# Run linting

    shellcheck scripts/*.sh
```python

### 3.2 Python Scripts (`.py`)

- **Shebang:** Use `#!/usr/bin/env python3`.
- **Formatting:** Use `black` for auto-formatting.
    ```bash
    brew install black
    black scripts/
```python
- **Linting:** Use `flake8` or `pylint`.
- **Imports:** Use `isort` to sort imports.

### 3.3 Commit Message Conventions

- **Subject:** Keep under 72 characters.
- **Body:** Use a blank line between subject and body. Explain *why* the change was made, not just *what*.
- **Prefix:** Use prefixes like `[PATCH]`, `[BUILD]`, `[DOCS]`, `[FIX]` to categorize changes.

## 4. Project Structure and Architecture

### 4.1 Repository Layout

```text
Endfield_FineWine/
├── .github/                 # GitHub workflows (CI/CD)
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/                 # Wine patches (LGPL-2.1)
│   ├── stage1-macos/       # Rosetta 2 fixes
│   └── stage2-dwproton/    # dw-proton ACE patches
├── scripts/                 # Build, deployment, and utility scripts (MIT)
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── docs/                   # Documentation (MIT)
│   ├── installation.md
│   ├── technical.md
│   └── ... (etc.)
├── README.md
└── LICENSE
```text

### 4.2 Technical Architecture

The architecture follows a **three-stage** approach:

1.  **Stage 1 (Rosetta 2 Fixes):** Two specific bugs in `dlls/ntdll/unix/signal_x86_64.c` that cause VMProtect to crash on macOS.
    - **Bug 1:** Rosetta faults on multi-byte NOPs (`0F 1F`). Fix: Decode and skip the instruction.
    - **Bug 2:** Rosetta misclassifies privileged instructions (`mov rbx, cr3`). Fix: Deliver `EXCEPTION_PRIV_INSTRUCTION`.
2.  **Stage 2 (dw-proton ACE Patches):** A port of Linux `dw-proton` patches to satisfy Endfield's ACE anti-cheat.
    - **`ntoskrnl.exe` backports:** Implement 17 missing kernel functions.
    - **`kernel32.dll` int3 spoof:** Spoof `KiUser*Dispatcher` to defeat ACE detection.
    - **`ntdll.so` QPC timing:** Reimplement `NtDelayExecution` using `QueryPerformanceCounter`.
3.  **Deployment (Surgical Module Swap):** Build a minimal x86_64 Wine, apply patches, and swap only the three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver 26.3. This ensures compatibility with CrossOver's D3DMetal and other bundled libraries.

## 5. Testing Procedures

**Note:** The project currently has **no automated unit tests** (`Has Tests: False`). Verification relies on manual testing and log capture.

### 5.1 Manual Testing Workflow

To verify a build and confirm the game launches past the ACE stage:

1.  **Build the patched Wine:** `./scripts/build-wine.sh all`
2.  **Deploy into CrossOver:** `./scripts/swap-into-crossover.sh`
3.  **Create the bottle:** `./scripts/create-bottle.sh`
4.  **Capture Failure Logs (if any):**
    ```bash

# Lightweight: Only errors

    DEBUG=light ./scripts/launch-endfield.sh

# Full: Complete CrossOver log (heavy)

    DEBUG=1 ./scripts/launch-endfield.sh
```python
5.  **Verify Launch:** The game should reach the login screen. If it crashes with "driver error 13", the patches are not applied correctly.

### 5.2 Debugging Scripts

- **`scripts/01-capture-failure.sh`:** A loop that captures crash logs and system logs (`log stream`) to diagnose failures.
- **`scripts/launch-endfield.sh`:** Handles `wineserver` cleanup, graphics arguments (`-force-dx11`), and debug logging.

## 6. CI/CD Pipeline

The project uses GitHub Actions to automate building and documentation generation.

### 6.1 Workflow Files

- **`.github/workflows/build.yml`:** Builds the patched Wine and deploys it. This is the most critical workflow for developers.
- **`.github/workflows/nightly.yml`:** Likely runs nightly builds or checks.
- **`.github/workflows/update-wiki.yml`:** Runs the Python script `generate-wiki.py` to sync the `docs/` folder with the GitHub Wiki.

### 6.2 Build Workflow (`build.yml`)

The build workflow typically performs the following steps:
1.  Checkout code.
2.  Install dependencies (Homebrew packages).
3.  Run `./scripts/build-wine.sh all`.
4.  Run `./scripts/swap-into-crossover.sh`.
5.  Run `./scripts/create-bottle.sh`.
6.  (Optional) Run tests/verification scripts.

## 7. Contribution Guidelines

### 7.1 Fork and Branch

1.  Fork the repository.
2.  Create a feature branch from `main`:
    ```bash
    git checkout -b feature/your-name/issue-description
```bash

### 7.2 Making Changes

- **Patches:** All changes to Wine must be placed in the appropriate `patches/` directory, following the existing structure (Stage 1 vs Stage 2).
- **Scripts:** Modifications to `scripts/` should include error handling and logging.
- **Documentation:** Updates to `docs/` should follow the existing markdown structure.

### 7.3 Submitting a Pull Request (PR)

1.  Commit your changes with a descriptive message.
2.  Push to your feature branch.
3.  Open a Pull Request against the `main` branch of the upstream repository.
4.  **Code Review:** Wait for reviewers to approve. Address any requested changes.

## 8. Debugging and Troubleshooting Tips

### 8.1 Common Issues

- **"CrossOver.app is version X, expected 26.3"**
    - *Cause:* The swap script requires a specific Wine ABI matching CrossOver 26.3.
    - *Fix:* Ensure you are using CrossOver 26.3. Re-run the swap script.
- **"CrossOver_Endfield_Patch is damaged and can't be opened"**
    - *Cause:* The bundle's code signature is broken after swapping modules.
    - *Fix:* Re-run `./scripts/swap-into-crossover.sh`. It re-seals the bundle.
- **"ACE driver error 13"**
    - *Cause:* The patched `ntoskrnl.exe` or `kernel32.dll` modules are not loaded.
    - *Fix:* Verify the swap paths in `swap-into-crossover.sh`. Ensure the patched modules are copied to `Contents/SharedSupport/CrossOver/lib/wine/`.
- **"White / blank screen"**
    - *Cause:* The game defaults to Vulkan/DX12, which fail under CrossOver 26.3.
    - *Fix:* Use the launcher's **"Launch with DirectX 11"** option or pass `-force-d3d11` to the script.

### 8.2 Log Capture

To capture detailed logs for a bug report:

```bash

# Set up environment

export CX_LOG="$HOME/endfield-debug/cxlog.txt"
export WINEDEBUG="err+all" # Note: CrossOver wrapper overwrites WINEDEBUG, use --debugmsg

# Run the launcher with the patched app

./Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+module,+ntoskrnl,+loaddll" \
  --wait-children \
  --cx-app "/Applications/GRYPHLINK/Endfield.exe"
```bash

## 9. Build and Release Processes

### 9.1 Building the Patched Wine

The primary build script is `./scripts/build-wine.sh`. It accepts arguments to run specific stages:

```bash
./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download CrossOver Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure Wine (x86_64 only)
./scripts/build-wine.sh build     # Compile Wine
./scripts/build-wine.sh all       # Run all stages
```yaml

**Key Build Configuration:**
- **Architecture:** The build runs under `arch -x86_64` to target Rosetta 2.
- **Minimal Build:** It explicitly disables bundled fonts, TLS, and graphics libraries to keep the build size

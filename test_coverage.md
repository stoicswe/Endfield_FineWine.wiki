# Endfield_FineWine — Developer Documentation

This document provides comprehensive development documentation for **Endfield_FineWine**, a project that enables running *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine build.

---

## 1. Development Environment Setup

To build, modify, and test the Endfield_FineWine patches and tooling, the following environment setup is required.

### Hardware & OS Requirements

- **Architecture:** Apple Silicon (M-series: M1, M2, M3, M4, Pro, Max, Ultra). **Intel Macs are not supported.**
- **macOS Version:** 15 (Sequoia) or newer recommended. Tested on macOS 27.0 and 26.5.
- **Rosetta 2:** Required to run the x86_64 Wine build under translation.
    ```bash
    softwareupdate --install-rosetta --agree-to-license
```bash

### Tooling & Dependencies

- **CrossOver 26.3:** A licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover) is required. The patched Wine modules must match the Wine 11.0 ABI of CrossOver 26.3.
- **Xcode Command Line Tools:** Provides the core macOS compilation toolchain (`clang`, `git`, `make`).
    ```bash
    xcode-select --install
```bash
- **Homebrew:** Used to install build dependencies on Apple Silicon (installs to `/opt/homebrew`).
    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash
- **Brew Packages:**
    ```bash
    brew install bison mingw-w64 meson pkg-config molten-vk
```bash
- **Disk Space:** Allocate at least **5 GB** of free disk space for the Wine source build tree.
- **Build Time:** Approximately 10 minutes on a 10-core M4 chip; can extend up to 1.5–2.5 hours on slower CI runners.

---

## 2. Coding Standards and Guidelines

Due to the nature of this project—modifying Wine (LGPL-2.1), providing utility scripts (MIT), and packaging a GUI application (Swift)—specific guidelines must be followed to ensure licensing compliance and code integrity.

### Licensing Constraints

- **Scripts (`scripts/`) and Documentation (`docs/`, `README`):** Licensed under **MIT**. You are free to modify and redistribute these.
- **Patches (`patches/`):** These modify Wine, meaning they are governed by **LGPL-2.1-or-later**. They cannot be relicensed under MIT. The `stage2-dwproton/` patches originate from the dw-proton (Dawn Winery) project and must retain their upstream authors' rights and attributions.
- **Proprietary Assets:** Never bundle CrossOver-owned DLLs, Apple's GPTK (Game Porting Toolkit) binaries, or the game itself in source repositories or release artifacts. Patches and scripts must dynamically read these from the user's local system (e.g., pointing `GPTK_DIR` to the mounted Apple DMG).

### Code Quality & Style

- **Bash Scripts:** Use `set -euo pipefail` at the top of all build, swap, and bottle creation scripts. Avoid unsafe path expansions. Use `mv` and `cp` instead of overwriting files in place when swapping binaries to preserve backup originals (e.g., `.cxorig`).
- **Python Scripts:** Follow **PEP 8** style guidelines. Ensure scripts executed in CI (such as `.github/scripts/generate-wiki.py`) handle file paths robustly using `pathlib`.
- **Swift (Patcher App):** Follow standard Swift API design guidelines. Keep UI state and engine logic separated (`PatcherEngine.swift` vs. `ContentView.swift`). Use `PatchError` custom error types to surface clean, actionable messages to the user.

---

## 3. Project Structure and Architecture

The project is structured into modular directories separating the core Wine patches, automation scripts, GUI tools, and documentation.

```bash
Endfield_FineWine/
├── patches/                 # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/        # Novel Rosetta 2 signal fixes
│   └── stage2-dwproton/     # Ported dw-proton ACE anti-cheat patches
├── scripts/                 # Bash automation (build, swap, bottle, launch)
├── patcher-app/             # FineWine Patcher GUI (SwiftPM)
├── docs/                    # User guides and engineering write-ups
├── mod-injection/           # XXMI / EFMI mod loading research
├── tests/                   # Automated test suites
└── .github/scripts/         # CI helper scripts (wiki generator, release notes)
```html

### Core Technical Architecture

The solution overcomes three primary barriers to run the game on macOS: the VMProtect anti-tamper layer, the ACE anti-cheat kernel driver, and the graphics translation layer.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"] --> Armor["VMProtect / TenProtect Armor"]
    Armor -->|0F 1F NOP faults| RosettaFix1["Rosetta Fix 1: NOP Skip"]
    RosettaFix1 --> ACE["ACE Anti-Cheat Driver"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: Exception Delivery"]
    
    Armor -->|KiUser*Dispatcher Hook| Spoof["kernel32 int3 Spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 Backports"]
    ACE -->|Timing checks| QPC["ntdll QPC Timing"]
    
    Game -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 -> Metal)"]
    DXMT --> Metal["Apple Silicon Metal"]
```javascript

### Key Component Responsibilities

- **`ntdll.so`**: Contains the two Rosetta 2 signal handling fixes in `signal_x86_64.c` and the `NtDelayExecution` QPC timing loop in `sync.c`.
- **`kernel32.dll`**: Implements the `KiUser*Dispatcher` int3 spoof in `module.c` to bypass the protector's environment probe.
- **`ntoskrnl.exe`**: Contains 17 backported NT kernel functions required by the ACE driver (`ACE-CORE*.sys`).
- **`cxcompatdb.so` Integration**: The swap script injects the `@loader_path/../../../lib64` rpath into `ntdll.so` so that CrossOver's `cxcompatdb.so` dynamically loads `libgnutls.30.dylib` correctly, enabling the D3DMetal graphics backend.

---

## 4. Testing Procedures

Testing is vital due to the tight coupling between the patched Wine modules, the specific CrossOver version, and the target macOS version.

### Unit and Integration Tests

The repository includes automated tests to verify module behaviors and sync primitives.
- **Python Tests:** Located in `tests/` (e.g., `test-msync-waitall.py`). Run them using pytest or direct execution:
    ```bash
    python -m pytest tests/
```python
- **Swift PM Tests:** The `patcher-app/` contains a test target (`FineWinePatcherTests`). You can run the test suite via Swift Package Manager:
    ```bash
    cd patcher-app && swift test
```python

### Hardware & Runtime Testing

Because the target software is a commercial game running under translation layers, runtime validation on physical hardware is required.
1.  **Module Verification:** Before launching the game, verify that the swapped Mach-O files are ad-hoc signed and load correctly:
    ```bash
    codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash
2.  **Log Captures:** Use the helper capture script

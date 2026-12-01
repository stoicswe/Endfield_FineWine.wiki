# Endfield_FineWine Development Documentation

> **Endfield_FineWine** – A compatibility layer that enables **Arknights: Endfield** (and other Windows games) to run on Apple Silicon macOS via a patched CrossOver Wine build. This documentation covers the full development lifecycle, from environment setup to code review and release processes.

---

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **OS** | macOS 15 (Sequoia) or later | macOS 15+ (Apple Silicon) |
| **CPU** | Apple M1/M2/M3/M4 (ARM64) | Apple M4 Pro (10‑core) or better |
| **Memory** | 16 GB | 24 GB+ |
| **Storage** | 10 GB free | 50 GB+ (for build artifacts) |
| **Tools** | Homebrew, Xcode Command Line Tools (CLT) | Homebrew, Xcode 15+, clang 15+, mingw-w64 |

### 1.2 Homebrew Packages

```bash

# Core development tools

brew install git bison mingw-w64 meson pkg-config clang clang-format clang-tidy

# Runtime dependencies (runtime patches)

brew install freetype gnutls molten-vk sdl2

# Optional: for debugging

brew install gdb lldb strace
```bash

### 1.3 Compiler & Toolchain Setup

- **Clang**: Use the system clang (Apple clang) for C/C++ code. For cross‑compiling 32‑bit Windows code, install `mingw-w64` and ensure `clang` is linked against the mingw‑w64 libraries.
- **LLVM/Clang**: The project uses the standard Apple clang (LLVM 15+). No custom patched clang is required for the 64‑bit build path (the `win32on64` compiler is only needed for 32‑bit Windows code, which is not used by Endfield).

### 1.4 Environment Variables

```bash
export CC="clang"
export CXX="clang++"
export CC_FLAGS="-Wall -Wextra -Werror -Wno-unused-parameter -Wformat=2 -Werror=implicit-function-declaration"
export CXX_FLAGS="-Wall -Wextra -Werror -Wno-unused-parameter -Wformat=2 -Werror=implicit-function-declaration"
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH"
export PYTHONPATH="${HOME}/projects/Endfield_FineWine/patches:$PYTHONPATH"
```python

### 1.5 Build Scripts

- **`scripts/build-wine.sh`** – builds the patched Wine (64‑bit) from source.
- **`scripts/build-finewine-runtime.sh`** – builds the FineWine runtime (runtime.json, patches, etc.).
- **`scripts/swap-into-crossover.sh`** – deploys the patched Wine into a copy of `CrossOver.app`.

> **Note:** The build scripts are idempotent and can be re‑run after patch updates.

---

## 2. Coding Standards and Guidelines

### 2.1 General Style

- **Language**: Use **C** for low‑level components (e.g., Wine patches) and **Swift** for the GUI (`PatcherEngine.swift`).
- **Formatting**: Enforce with `clang-format` using the project‑specific `.clang-format` file.
- **Linting**: Run `clang-tidy` on all C/C++ files; enforce with `clang-tidy` and `clang-format` in CI.

### 1.2 Naming Conventions

| Type | Convention |
|------|------------|
| **Classes / Structs** | `PascalCase` (e.g., `PatcherEngine`) |
| **Functions / Variables** | `snake_case` (e.g., `apply_mod_chain`) |
| **Constants** | `UPPER_SNAKE_CASE` (e.g., `FINEWINE_MAC_CONTROLS`) |
| **Enums** | `SCREAMING_SNAKE_CASE` (e.g., `FINEWINE_MAC_CONTROLS`) |
| **Files** | Lowercase with underscores (e.g., `patches/x64/stage1-macos/0009-patch.diff`) |

### 1.3 Error Handling

- Use `NSError` for Swift UI code.
- In C, return error codes via `int` and document them in header files.
- Centralize error messages in `include/error_codes.h`.

### 1.4 Logging

- Use the **CX_LOG** macro for runtime logging (see `runtime/logging.h`).
- In C, use `fprintf(stderr, ...)` with `CX_LOG` prefix.
- In Swift, use `print` with `FileHandle.standardError` for debug output.

### 1.5 Documentation

- All public APIs must have Doxygen‑compatible comments.
- Inline comments should follow the `///` style.
- README and `README.md` must be updated with each major change.

### 1.6 Linting & Formatting

```bash

# Apply clang-format

clang-format -i *.c *.h *.swift

# Run clang-tidy (requires .clang-tidy file)

clang-tidy -p build/ patches/**/*.c

# Pre‑commit hook (optional)

pre-commit install
```text

### 1.7 Testing Discipline

- **Unit tests** must be written in Swift (XCTest) for UI code and in C (GoogleTest) for core logic.
- **Integration tests** use the `scripts/test-finewine-runtime.sh` harness.
- **Coverage** must be ≥ 85 % for core modules; use `llvm-cov` after CI runs.

---

## 3. Project Structure and Architecture

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions, issue templates, PR templates
├─ patches/                      # All Wine patches (stage1, stage2, etc.)
│   ├─ x64/
│   │   ├─ stage1-macos/
│   │   └─ stage2-dwproton/
│   └─ runtime/
├─ scripts/                      # Build, swap, test, and packaging scripts
│   ├─ build-wine.sh
│   ├─ build-finewine-runtime.sh
│   ├─ swap-into-crossover.sh
│   └─ test-finewine-runtime.sh
├─ runtime/                      # Core runtime code (C, Swift)
│   ├─ runtime.json                # Runtime configuration (runtime version, patches, etc.)
│   ├─ cxbottle.conf             # CrossOver bottle configuration
│   ├─ runtime/
│   │   ├─ runtime.c
│   │   ├─ runtime.h
│   │   └─ ... (other runtime modules)
│   └─ runtime.json                # Runtime JSON manifest (runtime version, patches, etc.)
├─ runtime-patches/              # Patched modules (ntdll, kernel32, ntoskrnl, etc.)
│   ├─ stage1-macos/
│   └─ stage2-dwproton/
├─ tests/                        # All test files
│   ├─ runtime/
│   │   ├─ runtime.c
│   │   ├─ runtime.h
│   │   └─ ... (unit and integration tests)
│   └─ runtime-patches/
│       └─ ... (test patches)
├─ patches/                      # Raw patch files (git diffs)
│   ├─ stage1-macos/
│   └─ stage2-dwproton/
├─ scripts/                      # Build, test, packaging, and deployment scripts
│   ├─ build-wine.sh
│   ├─ build-finewine-runtime.sh
│   ├─ swap-into-crossover.sh
│   └─ test-finewine-runtime.sh
├─ .github/                      # GitHub Actions, issue templates, PR templates
├─ .github/workflows/            # CI/CD pipelines
├─ .gitignore
├─ README.md
└─ LICENSE
```python

### 3.1 Patch Organization

- **Stage 1** – Rosetta 2 and anti‑tamper fixes (`stage1-macos/`).
- **Stage 2** – dw‑proton anti‑cheat patches (`stage2-dwproton/`).
- Each stage contains sub‑patches (e.g., `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch`).

### 3.2 Runtime Configuration

- **`runtime.json`** – defines runtime version, patch list, and optional features (e.g., `FINEWINE_MAC_CONTROLS`).
- **`cxbottle.conf`** – per‑bottle configuration (backend, MSync, DLSS, etc.).

### 3.3 Architecture Overview

```javascript
+-------------------+       +-------------------+
|  Patcher Engine   |<----->|  Runtime Core     |
|  (Swift)        |       |  (C)            |
+-------------------+       +-------------------+
        ^                         ^
        |                         |
        v                         |
+-------------------+       +-------------------+
|  Patches (C)    |<----->|  Runtime Modules |
|  (C, .c/.h)     |       |  (C)            |
+-------------------+       +-------------------+
        ^                         ^
        |                         |
        v                         v
+-------------------+       +-------------------+
|  Build Scripts  |<----->|  Runtime JSON     |
|  (scripts/)     |       |  runtime.json     |
+-------------------+       +-------------------+
```javascript

---

## 4. Testing Procedures

### 4.1 Unit Tests

- **C/C++**: GoogleTest (`gtest`) for core logic.
- **Swift**: XCTest for UI and runtime integration.

### 4.2 Integration Tests

- **Runtime Tests**: Use `scripts/test-finewine-runtime.sh` to verify:
  - Runtime loads correctly with various backends (`d3dmetal`, `dxmt`, `dxvk`).
  - ACE anti‑cheat passes (no `KeBugCheckEx` 0x65636157).
  - Graphics rendering (DX11/DX12/Vulkan) works on Apple Silicon and x86_64 under Rosetta.

### 4.2 Regression Tests

- Run the full test suite after each patch:
  ```bash
  ./scripts/test-finewine-runtime.sh --full
```bash
- Verify that the **memory‑pressure freeze** (issue #14) is resolved on 16 GB Macs.

### 4.3 Test Coverage

- **Target**: ≥ 85 % line coverage for core modules (`runtime/`, `patches/`).
- Use `llvm-cov` after CI runs to generate coverage reports.

### 4.4 Test Harness

- **`scripts/test-finewine-runtime.sh`** – orchestrates end‑to‑end tests:
  - Spins up a CrossOver bottle.
  - Runs the game through the Gryphline launcher.
  - Captures logs (`CX_LOG`) and validates expected outcomes.

---

## 5. CI/CD Pipeline

### 5.1 CI System

- **Platform**: GitHub Actions (`.github/workflows/ci.yml`).
- **Runners**: `macos-14` (Apple Silicon) and `ubuntu-latest` (x86_64).

### 5.2 Pipeline Stages

| Stage | Description | Artifacts |
|-------|-------------|-----------|
| **Build** | `scripts/build-wine.sh` → builds patched Wine; `scripts/build-finewine-runtime.sh`

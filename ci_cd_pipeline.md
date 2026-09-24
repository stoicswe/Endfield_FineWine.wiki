# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#ci-cd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## 1. Development Environment Setup

### Prerequisites

| Component | Minimum Requirement | Notes |
|-----------|---------------------|-------|
| **macOS** | macOS 15 (Sequoia) or later | Tested on 27.0; 16GB+ unified memory recommended |
| **Apple Silicon** | M1/M2/M3 series | Required for the x86_64 Wine path; native arm64 builds are in progress |
| **Intel Mac** | Intel-based Mac with Rosetta 2 | Supported for the x86_64 Wine path; native arm64 builds planned |
| **RAM** | 16GB minimum (32GB+ recommended) | Memory is the limiting factor on 16GB systems |

### Software Stack

```bash

# Core dependencies (Homebrew)

brew install \
    xcode-cli \
    rosetta-2 \
    gcc \
    python@3.11 \
    libffi \
    libssl \
    zlib \
    mesa-utils

# Runtime dependencies

brew install \
    wine-crossover \
    gfxpressive \
    gfxpressive-libs

# Development tools

brew install \
    cmake \
    ninja \
    clang \
    meson \
    pkg-config \
    dwarftools \
    valgrind \
    ltrace \
    strace
```yaml

### Cross-Compilation Configuration

The project uses a **hybrid build approach**:

- **CrossOver Wine** built natively on x86_64 (Intel) or arm64 (Apple Silicon) using the official CrossOver source tree
- **Custom patches** applied to the Wine tree via `scripts/swap-into-crossover.sh`
- **Ghostscript** for PDF generation (optional)
- **Automated testing** via `scripts/01-capture-failure.sh`

### Environment Variables

Set these before building:

```bash
export CROSSOVER_VERSION="26.2.0"      # CrossOver version
export WINE_BASE_VERSION="11.0"         # Wine base version
export TARGET_ARCH="x86_64"             # x86_64 or arm64
export ROSETTA_VERSION="15.0"           # macOS version
export DISPLAY="true"                   # GUI dependencies
```bash

### Bootstrapping the Development Environment

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Install dependencies (see prerequisites)

brew install --force

# Build the patched Wine tree

./scripts/build-wine.sh all

# Swap the patched Wine into CrossOver.app

./scripts/swap-into-crossover.sh

# Verify the build

xcrun -sdk macosx -e "echo 'Build successful'"

# Test the launcher

./scripts/launch-endfield.sh
```css

---

## 2. Coding Standards and Guidelines

### Code Style

| Rule | Specification |
|------|---------------|
| **Language** | C++17 (minimum), Rust for new features |
| **Formatting** | Google C++ Style Guide (adapted for Wine) |
| **Naming** | CamelCase for classes, PascalCase for types, snake_case for variables |
| **Comments** | JSDoc-style comments for public APIs; inline comments for complex logic |
| **Type Safety** | Use `std::string_view`, `std::span`, and explicit bounds checking |
| **Error Handling** | Throw exceptions for recoverable errors; return error codes for system failures |
| **Logging** | Use `log::info/debug/error/warning` macros; never print raw pointers |

### Code Organization

```text
Endfield_FineWine/
├── src/                    # Core source code
│   ├── wine/               # CrossOver Wine patches
│   │   ├── patches/        # Individual patch directories
│   │   ├── ntoskrnl/       # ntoskrnl em-backports
│   │   └── misc/           # Utility patches
│   ├── arknights/          # Endfield-specific logic
│   │   ├── engine/         # Game engine integration
│   │   ├── ui/             # UI layer
│   │   └── networking/     # Networking (if any)
│   └── utils/              # Shared utilities
├── scripts/                # Build and deployment scripts
├── docs/                   # Documentation
├── build/                  # Generated build artifacts
├── bottles/                # Wine bottle configurations
├── tests/                  # Unit and integration tests
└── Makefile                # Top-level build orchestration
```yaml

### Patches

All patches must reside in `src/wine/patches/` and follow this structure:

```text
src/wine/patches/
├── stage1-protector/       # Stage 1: EndfieldBase.dll exception loop
│   ├── 0009-ntdll-unix/    # Signal handling patches
│   ├── 0010-ntdll-synctime/ # NtDelayExecution QPC fix
│   └── 0020-ntoskrnl-embacks/ # Em-backports for ntoskrnl
└── stage2-dwproton/        # Stage 2: ACE kernel shim (post-stage-1)
    └── ...
```text

Each patch must include:
- **Header comment** with purpose, affected version, and change description
- **Diff format** (git diff) showing before/after
- **Regression test** that verifies the fix

---

## 3. Project Structure and Architecture

### High-Level Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                        Endfield_FineWine                    │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Launcher   │  │   Engine     │  │   Graphics       │  │
│  │  (GUI/Qt)    │  │  (Core logic)│  │   (D3DMetal/DXMT)│
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                  │                    │             │
│         ▼                  ▼                    ▼             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              CrossOver Wine (patched)               │   │
│  │  • win32on64 (x86_64 guest)                       │   │
│  │  • win64 (64-bit host)                             │   │
│  │  • ntoskrnl (kernel emulation)                    │   │
│  │  • GPTK4 (D3DMetal/DX12/DX11)                   │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```text

### Key Components

#### 3.1 CrossOver Wine (Patched)

The core of the project. Three subsystems:

1. **win32on64** – 32-bit guest code execution on x86_64
  - Handles 32-bit Windows binaries (including Endfield.exe)
  - Requires custom Clang/LLVM for 32-bit ARM support
  - Manages the `win32on64` ABI bridge

2. **win64** – 64-bit host environment
  - Provides the macOS runtime (Rosetta 2, GPTK4)
  - Manages D3DMetal/DXMT/DXVK backends
  - Handles graphics rendering pipeline

3. **ntoskrnl** – Kernel emulation
  - Implements ACE kernel drivers (ACE-BASE.sys, ACE-Service)
  - Provides VMProtect/TenProtect detection evasion
  - Includes the int3 `KiUser*Dispatcher` spoof (Stage 1)

#### 3.2 Engine

- **Game logic** – Endfield's core mechanics (combat, progression, UI)
- **Networking** – Optional online features (if any)
- **Asset management** – Asset loading, compression, streaming

#### 3.3 Graphics Backends

Three rendering paths selected per bottle:

| Backend | Description | When Used |
|---------|-------------|-----------|
| **D3DMetal** | Direct DX11 → D3DMetal translation | Default for most builds |
| **DXMT** | Direct DX11 → D3DMetal translation | When DX11 is preferred |
| **DXVK + MoltenVK** | Vulkan → Metal via MoltenVK | Fallback for older hardware |

#### 3.4 Bottle System

Each bottle is a self-contained Wine installation:

```json
// Example bottle configuration (bottles/Arknights_Endfield_2026.json)
{
  "name": "Arknights_Endfield",
  "productName": "Arknights: Endfield",
  "version": "1.0.0",
  "arch": "x86_64",
  "dependencies": [
    "crossover-26.2.0",
    "wine-crossover",
    "gfxpressive"
  ],
  "resources": {
    "assets": ["Assets/", "Textures/", "Models/"],
    "libraries": ["D3DMetal.framework", "DXMT.framework"]
  },
  "environment": {
    "CX_BOTTLE_PATH": "/Applications/CrossOver_Endfield_Patch.app",
    "PROTON_ENABLE_INT3_HACK": "1",
    "NETLATENCY": "0"
  }
}
```text

---

## 4. Testing Procedures

### Unit Testing

Unit tests are located in `tests/unit/`:

```cpp
// Example test structure

# include <gtest/gtest.h>

TEST(D3DMetalBackend, Initialization) {
    D3DMetalContext ctx;
    EXPECT_NE(ctx.isValid(), false);
    // Assert context can be initialized
}

TEST(NToskrnlEmBackport, PsGetProcessImageFileName) {
    // Mock the ntoskrnl function
    EXPECT_EQ(ntoskrnl::PsGetProcessImageFileName(
        "Endfield.exe",
        "TestApp.exe",
        0),
        true);
}
```bash

**Running tests:**

```bash

# Run all unit tests

cd tests/unit
ctest -j 8

# Run with coverage

cd tests/unit
ctest --coverage --coverage_report=html
```python

### Integration Testing

Integration tests verify the full pipeline:

```bash

# Build and run the game

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/launch-endfield.sh

# Automated playtest suite

./scripts/integration_test.sh
```text

**Playtest checklist:**
- [ ] Game launches successfully
- [ ] Login screen displays correctly
- [ ] Combat system responds to input
- [ ] Graphics render without crashes
- [ ] Save/load cycles work
- [ ] Multiplayer connectivity (if applicable)

### Regression Testing

Every patch must include a **regression test** that verifies the previously broken functionality still works:

```cpp
// Regression test example
void TestEndfieldCombat() {
    ArknightsEngine engine;
    engine.Initialize();
    
    // Test that combat damage calculation works
    float damage = engine.CalculateDamage(Player, Enemy);
    EXPECT_GT(damage, 0.0f);
    
    // Test that the game can reach the login screen
    engine.StartGame("login");
    EXPECT_TRUE(engine.IsAtLoginScreen());
}
```bash

### Automated Benchmarking

Performance benchmarks are collected periodically:

```bash

# Measure frame rate

./scripts/benchmark.sh --mode framerate --output results/framerate.csv

# Memory usage

valgrind --massif ./endfield --report=heap.txt
```python

---

## 5. CI/CD Pipeline

### Continuous Integration

The project uses GitHub Actions for continuous integration:

```yaml

# .github/workflows/ci.yml

name: CI

on: [push, pull_request]

jobs:
  build:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4
      
      - name: Install dependencies
        run: |
          brew install --force
          brew install gcc clang meson pkg-config libffi zlib mesa-utils
        
      - name: Build Wine
        run: ./scripts/build-wine.sh all
        
      - name: Swap patched Wine
        run: ./scripts/swap-into-crossover.sh
        
      - name: Run unit tests
        run: cd tests/unit && ctest -j 8
        
      - name: Run integration tests
        run: ./scripts/integration_test.sh
        
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: build-artifacts
          path: build/
```bash

### Continuous Deployment

Bottles are packaged and uploaded to the Gryphline launcher:

```bash

# Package a bottle for distribution

./scripts/create-bottle.sh --name "Arknights_Endfield_1.0" --platform "x86_64"

# Upload to Gryphline

gryphlink upload --package Arknights_Endfield_1.0
```python

### Pipeline Stages

| Stage | Description | Success Criteria |
|-------|-------------|------------------|
| **Lint** | Run clang-tidy, clang-format, and static analysis | Zero warnings |
| **Build** | Compile all source trees | Binary builds succeed |
| **Test** | Unit + integration tests | All tests pass |
| **Package** | Create bottle configuration | Valid JSON schema |
| **Deploy** | Upload to Gryphline | Package accepted |

---

## 6. Contribution Guidelines

### Getting Started

1. **Fork the repository** and create a feature branch
2. **Read the documentation** in the root directory
3. **Clone the appropriate branch** (stable vs. development)
4. **Create a new branch** for your feature: `git checkout -b feature/my-feature`

### Pull Request Process

1. **Write a clear PR description** including:
  - Problem statement
  - Changes made
  - Related issues (if any)
  - Testing performed
   
2. **Ensure all tests pass** before submitting
3. **Update documentation** if you modify public APIs
4. **Request review** from at least one other contributor

### Code Review Checklist

When reviewing PRs, verify:

- [ ] Code follows the coding standards (naming, formatting, style)
- [ ] All new code is properly commented
- [ ] Existing functionality is not broken
- [ ] Tests are added for new functionality
- [ ] No hardcoded values or magic numbers
- [ ] Error handling is appropriate
- [ ] Memory safety is maintained (no buffer overflows)
- [ ] Build succeeds on multiple architectures (x86_64, arm64)

### Branch Naming Convention

```bash
feature/<short-description>-<long-description>
fix/<short-description>
hotfix/<critical-bug-fix>
docs/<documentation-update>
refactor/<code-refactor>
```bash

Example:
```bash
git

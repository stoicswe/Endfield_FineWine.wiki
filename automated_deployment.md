# Endfield_FineWine Development Documentation

## Overview

**Endfield_FineWine** is a compatibility layer project that enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patches, scripts, and documentation to build and deploy a patched Wine version that bypasses VMProtect/TenProtect protector and ACE anti-cheat, enabling DirectX 11/Vulkan rendering through Apple's D3DMetal/DXMT.

**Status**: ✅ Working - verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and base M4 with 16 GB.

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Requirements |
|-----------|------------|
| **Hardware** | Apple Silicon Mac (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed 26.3 from codeweavers.com |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for build tree |

### 1.2 Required Tools

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2

# Verify Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver is installed and versioned

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### 1.3 Repository Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Key directories

├── docs/              # Comprehensive documentation
├── patches/           # Wine patches (LGPL-2.1-or-later)
├── scripts/           # Build/deploy/launch scripts
├── patcher-app/       # FineWine Patcher.app (SwiftUI)
├── project-information/ # Engineering write-ups
└── mod-injection/     # XXMI/EFMI modding research
```bash

### 1.4 Development Workflow

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh

# 4. Launch game

./scripts/launch-endfield.sh
```text

---

## 2. Coding Standards and Guidelines

### 2.1 Patch Format

All Wine patches follow the standard Wine patch format:

```diff
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,22 @@
 case TRAP_x86_PRIVINFLT:
- /*
- * Rosetta 2 NOP-skip fix: VMProtect emits multi-byte 0F 1F NOPs
- * that Rosetta erroneously faults on. Decode instruction length
- * and skip past it.
- */
- if (INSN_IS_0F_1F(instruction)) {
- decoded_len = decode_0f_1f_length(instruction);
- regs->rip += decoded_len;
- return EXCEPTION_CONTINUE_EXECUTION;
- }
     default:
         ...
```python

### 2.2 Naming Conventions

- **Script files**: `kebab-case` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- **Patch files**: `snakecase` with descriptive names (e.g., `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch`)
- **Commit messages**: Imperative mood, concise (max 72 chars)

### 2.3 Documentation Standards

- All user-facing docs in `docs/` use Markdown
- Code examples fenced with triple backticks
- Confidence levels tagged: `[confidence: high/medium/low]`
- ⚠️ VERIFIER CAUTION for adversarial fact-check corrections
- macOS-specific unknowns explicitly called out

### 2.4 Error Handling in Scripts

```bash

# !/bin/bash

set -euo pipefail

# All scripts must handle errors gracefully

if ! ./scripts/build-wine.sh deps; then
    echo "❌ Dependency installation failed"
    exit 1
fi
```text

---

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    Armor["VMProtect/TenProtect (tpshell)"]
    RosettaFix1["Rosetta Fix 1: 0F 1F NOP-skip"]
    RosettaFix2["Rosetta Fix 2: mov cr3 → EXCEPTION_PRIV_INSTRUCTION"]
    ACE["ACE Anti-Cheat"]
    Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    DXMT["DXMT (D3D11 → Metal)"]
    Metal["Apple Silicon GPU (Metal 3/4)"]
    
    Game -->|Protector| Armor
    Armor -->|NOP faults| RosettaFix1
    RosettaFix1 -->|Privileged instr| RosettaFix2
    RosettaFix2 --> ACE
    ACE -->|Kernel routines| Ntoskrnl
    Game -->|DX11 (-force-d3d11)| DXMT
    DXMT --> Metal
```javascript

### 3.2 Core Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **Rosetta 2 fixes** | `dlls/ntdll/unix/signal_x86_64.c` | Two bug fixes for Rosetta exception handling |
| **ACE int3 spoof** | `dlls/kernel32/module.c` | Spoof `KiUser*Dispatcher` to defeat tpshell |
| **ntoskrnl em-backports** | `dlls/ntoskrnl.exe/` | 17 kernel function implementations |
| **DXMT backend** | `lib/dxmt/x86_64-windows/d3d11.dll` | Full D3D11→Metal translation |
| **D3DMetal shim** | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | Thin forwarder to D3DMetal.framework |
| **Patched MoltenVK** | `patches/moltenvk/` | Fixes Vulkan swapchain recreation bug |

### 3.3 Module Swap Architecture

Instead of rebuilding entire CrossOver, the project builds a minimal 64-bit Wine and swaps only **three core modules**:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries remain stock CodeWeavers binaries.

### 3.4 RPATH Correction

Critical for D3DMetal initialization:

```bash

# Add rpath so cxcompatdb.so can find libgnutls

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```text

Without this, `cxcompatdb.so` silently fails, falling back to wined3d and producing error `80004005`.

---

## 4. Testing Procedures

### 4.1 Test Suite

The project has `Has Tests: True` - tests are located in `scripts/README.md` and cover:

```bash

# Run all tests

./scripts/test-all.sh

# Specific test areas

./scripts/test-wine-build.sh    # Wine build verification
./scripts/test-bottle-setup.sh  # Bottle creation validation
./scripts/test-launch.sh        # Game launch verification
```text

### 4.2 Test Coverage

| Test Area | Coverage | Status |
|-----------|----------|--------|
| Wine build | Full compile + module swap | ✅ Passing |
| Bottle creation | Win11 64-bit, D3DMetal + MSync | ✅ Passing |
| ACE initialization | int3 spoof + ntoskrnl backports | ✅ Passing |
| Graphics backend | DXMT + `-force-d3d11` | ✅ Passing |
| GPTK4 integration | D3DMetal 4 upgrade | ✅ Passing |
| Mod injection | EFMI/XXMI compatibility | 📝 Research only |

### 4.3 Manual Testing Checklist

```bash

# Verify game launches to login screen

./scripts/launch-endfield.sh

# Check for ACE errors

grep -i "driver error" ~/endfield-debug/*.log

# Verify graphics backend

grep "using d3dmetal as the graphics backend" ~/endfield-debug/*.log

# Test DLSS/FSR3 behavior

grep "NGX" ~/endfield-debug/*.log || echo "No NGX errors (using TAAU/FSR3)"

# Verify no stack overflow from protector

grep -c "stack overflow" ~/endfield-debug/*.log || echo "No stack overflows"
```text

### 4.4 Regression Testing

When modifying patches:

1. Build Wine: `./scripts/build-wine.sh all`
2. Swap modules: `./scripts/swap-into-crossover.sh`
3. Recreate bottle: `./scripts/create-bottle.sh`
4. Launch game: `./scripts/launch-endfield.sh`
5. Capture log: `DEBUG=1 ./scripts/launch-endfield.sh`

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

The project has three CI workflows (from README badges):

```yaml

# .github/workflows/build.yml

name: Build
on:
  push:
    branches: [main]
  pull_request:
jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Verify build
        run: ./scripts/verify-build.sh

# .github/workflows/nightly.yml

name: Nightly
on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily
jobs:
  nightly-test:
    runs-on: macos-latest
    steps:
      - ...run nightly test suite...
      - ...post results to Discord...

# .github/workflows/update-wiki.yml

name: Update Wiki
on:
  push:
    branches: [main]
jobs:
  generate-wiki:
    runs-on: macos-latest
    steps:
      - ...generate documentation...
      - ...push to GitHub Pages...
```python

### 5.2 CI Pipeline Stages

```mermaid
graph TD
    A[Push to main] --> B[Trigger build.yml]
    B --> C[Build patched Wine]
    C --> D[Run test suite]
    D --> E[Pass: merge enabled]
    D --> F[Fail: block PR]
    E --> G[Trigger nightly.yml]
    G --> H[Run nightly tests]
    H --> I[Post to Discord]
    I --> J[Update wiki via update-wiki.yml]
```python

### 5.3 Local CI Equivalent

```bash

# Emulate CI pipeline locally

make ci-check

# Runs:

# 1. ./scripts/build-wine.sh deps

# 2. ./scripts/build-wine.sh fetch

# 3. ./scripts/build-wine.sh apply

# 4. ./scripts/build-wine.sh configure

# 5. ./scripts/build-wine.sh build

# 6. ./scripts/test-wine-build.sh

```text

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/short-description`
3. **Make changes** following coding standards
4. **Add/update tests** as appropriate
5. **Commit with descriptive messages**
6. **Push and create Pull Request**

### 6.2 Patch Submission

```bash

# Example: Adding a new Rosetta fix

git checkout -b rosetta/nop-skip

# Modify signal_x86_64.c

# Add test case in tests/

# Run: ./scripts/test-all.sh

# Commit

git commit -m "feat: add 0F 1F NOP skip in segv_handler

This fixes VMProtect multi-byte NOP faults under Rosetta 2.
Resolves issue where EndfieldBase.dll exception loop causes stack overflow."

# Push

git push origin rosetta/nop-skip
```text

### 6.3 Contribution Requirements

- ✅ All new patches must have accompanying documentation in `docs/`
- ✅ All new scripts must have test coverage
- ✅ No CrossOver DLLs bundled in releases (licensing guardrail)
- ✅ LGPL-2.1-or-later compliance for Wine patches
- ✅ dw-proton patches retain upstream authors' rights
- ✅ No redistribution of CrossOver, Wine, GPTK, or the game

### 6.4 Recognition

Contributors to critical fixes are listed in `CREDITS` and:
- `docs/technical.md` credits section
- GitHub usernames in commit history
- Release notes for significant contributions

---

## 7. Debugging and Troubleshooting

### 7.1 Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| `"CrossOver_Endfield_Patch is damaged"` | Broken code signature | Run `./scripts/swap-into-crossover.sh` which re-seals the bundle |
| `"ACE "driver error 13""` | Privileged instruction mis-classification | Ensure Rosetta Fix 2 is applied in `signal_x86_64.c` |
| Game opens stock CrossOver | Bottle created before patching | Delete stock launchers, recreate from

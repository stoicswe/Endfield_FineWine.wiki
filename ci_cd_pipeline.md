# FineWine Development Documentation

## Table of Contents

- [Project Overview](#project-overview)
- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting](#debugging-and-troubleshooting)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools and Resources](#development-tools-and-resources)

---

## Project Overview

FineWine is a compatibility layer that enables running Windows games on Apple Silicon Macs. The project consists of two main components:

1. **FineWine (standalone)** — A menu bar app with its own Wine runtime built from this repository. Runs many Windows games without needing CrossOver or Rosetta 2.

2. **FineWine Patcher** — Patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS.

### Key Features

- ARM64EC Wine runtime with FEX for x64 code emulation
- DXMT (Direct3D 10/11 on Metal) graphics backend
- D3DMetal (Apple's Game Porting Toolkit) support
- ACE anti-cheat patches for Arknights: Endfield
- CrossOver patching for broader game compatibility

### Supported Games (tested)

- Arknights: Endfield
- Control Resonant
- Zenless Zone Zero
- Genshin Impact
- Cities: Skylines II
- Minecraft
- Roblox

---

## Development Environment Setup

### Prerequisites

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required packages

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
  freetype gnutls molten-vk sdl2

# Verify installation

which bison        # Must be ≥ 3.0
which clang        # From cx-llvm
which mingw-w64    # For Windows cross-compilation
```bash

### Building Wine from Source

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build Wine (64-bit only, no win32on64 needed for Endfield)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 source
./scripts/build-wine.sh apply      # Apply 53 patches
./scripts/build-wine.sh configure  # 64-bit only configure
./scripts/build-wine.sh build      # Compile Wine modules
```bash

### Development Environment Verification

```bash

# Check Wine version

wine --version          # Should show Wine 11.0 or newer
wineserver --version    # Check wineserver

# Verify ARM64EC support

fex --version           # Check FEX emulator
clang --version         # Check clang version

# Verify CrossOver compatibility

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```text

### Directory Structure

```text
Endfield_FineWine/
├── .github/              # GitHub Actions workflows
├── patches/              # Wine patches and modifications
├── scripts/              # Build, deploy, and test scripts
├── tests/                # Test programs and test infrastructure
├── finewine-app/         # Standalone FineWine app source
├── patcher-app/          # FineWine Patcher app source
├── project-information/  # Engineering notes and documentation
├── docs/                 # User-facing documentation
└── README.md             # Project overview and quick starts
```python

---

## Coding Standards and Guidelines

### Python Style (PEP 8)

```python

# Good practices from existing scripts

def build_wine():
    """Build Wine from source with proper error handling."""
    try:

# Step 1: Install dependencies

        install_deps()

# Step 2: Fetch source

        fetch_source()

# Step 3: Apply patches

        apply_patches()

# Step 4: Configure and build

        configure_build()
        build_modules()
    except BuildError as e:
        logger.error(f"Build failed: {e}")
        raise
```yaml

### C/C++ for Wine Patches

```c
// Patch style - follow existing conventions
// In dlls/ntdll/unix/signal_x86_64.c

// Handle Rosetta 2 signal faults
case 0x1F:  // 0F 1F multi-byte NOP
{
    // Decode instruction length and skip past it
    UINT8 len = decode_nop_length(instruction);
    RIP += len;  // Move past the NOP
    break;
}

// Privileged instruction handling
case X86_CR3:
{
    // Check if privileged, deliver correct exception
    if (is_privileged_instr(fault_info)) {
        deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
    } else {
        deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION);
    }
    break;
}
```html

### Commit Message Convention

```html
<type>(<scope>): <subject>

<body>

<footer>
```html

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

**Example:**
```yaml
feat(patcher): add mod-chain support to swap-into-crossover.sh

- Enable --mod-chain flag for EFMI chain configuration
- Add --mod-chain-revert to restore original state
- Update PatcherEngine.swift with chain application logic

Closes #123
```python

### Code Formatting

- Use 4 spaces for indentation (no tabs)
- Maximum line length: 100 characters
- Blank lines between function definitions
- Consistent brace style (Allman style for C, Google style for Python)
- Comment complex logic thoroughly

---

## Project Structure and Architecture

### High-Level Architecture

```text
FineWine Stack (from bottom to top):
1. Apple Silicon GPU (Metal)
2. Graphics Backends:
  - DXMT: D3D11 → Metal translation
  - D3DMetal: DirectX → Metal (GPTK)
  - DXVK: DirectX → Vulkan → MoltenVK
  - vkd3d-proton: D3D12 → Vulkan → MoltenVK
3. Wine Runtime (x86_64 under Rosetta 2 or native ARM64EC)
4. FEX Emulator: x64 → ARM64EC translation
5. FineWine App: Menu bar interface and prefix management
```text

### Key Components

#### 1. Wine Runtime

- Built from CrossOver 26.3 source with 53 patches
- Minimal build: only swapped modules included
- Key patched modules:
  - `ntdll.so`: Rosetta 2 signal fixes
  - `kernel32.dll`: int3 dispatcher spoof
  - `ntoskrnl.exe`: ACE em-backports
  - `wineserver`: ACE-CORE support

#### 2. FEX Emulator

- ARM64EC mode for x64 code translation
- Built with llvm-mingw toolchain
- Patches for:
  - x18 register preservation
  - Low memory handling
  - Writable/executable memory management

#### 3. Graphics Stack

- **DXMT**: Full D3D11→Metal implementation (4.7 MB d3d11.dll)
- **D3DMetal**: GPTK shim (114 KB forwarder)
- **DXVK**: D3D→Vulkan layer
- **vkd3d-proton**: D3D12→Vulkan layer
- **MoltenVK**: Vulkan→Metal translation

#### 4. Anti-Cheat Patches

- Stage 1: Rosetta 2 fault fixes (NOP skip + privileged instr)
- Stage 2: dw-proton ACE patches (em-backports, int3 spoof)
- Stage 3: ACE-CORE driver support

### Runtime Format (`runtime.json`)

```json
{
  "id": "finewine-12.0-rc1-1",
  "name": "FineWine 12.0-rc1",
  "version": "1",
  "wineVersion": "12.0-rc1",
  "architecture": "arm64",
  "formatVersion": 2,
  "root": "/Applications/FineWine.app/Contents/Resources/wine",
  "loader": "bin/wine64",
  "server": "bin/wineserver-arm64",
  "libraryPath": ["lib"],
  "capabilities": ["dxmt", "msync", "dlss"],
  "graphics": {
    "dxmt": {
      "dllPath": "lib/dxmt",
      "overrides": {"d3d11": "n,b"}
    }
  }
}
```bash

---

## Testing Procedures

### Test Infrastructure

```bash

# Run the full test suite

./scripts/test-finewine-runtime.sh

# Run specific test categories

./scripts/test-finewine-runtime.sh fex    # FEX tests
./scripts/test-finewine-runtime.sh dxmt   # DXMT tests
./scripts/test-finewine-runtime.sh vulkan # Vulkan/MoltenVK tests
./scripts/test-finewine-runtime.sh hdr    # HDR tests
```text

### Test Categories

| Category | Description | Example |
|----------|-------------|---------|
| FEX | Emulator correctness | `tests/runtime/x64-stress.c` |
| DXMT | D3D11→Metal translation | `tests/runtime/d3d11-clear.c` |
| MoltenVK | Vulkan→Metal | `tests/runtime/vulkan-device.c` |
| vkd3d-proton | D3D12 support | `tests/runtime/d3d12-clear.c` |
| HDR | High Dynamic Range | `tests/runtime/hdr-swapchain.c` |
| Shader overlay | Compile progress tracking | `tests/runtime/shader-activity.c` |
| File panels | macOS dialogs | `tests/runtime/file-dialogs.c` |
| 32-bit programs | WoW64 support | `tests/runtime/suite32.c` |

### Running Tests

```bash

# Full test suite (may take 30+ minutes)

scripts/test-finewine-runtime.sh

# Quick smoke test

scripts/test-finewine-runtime.sh quick

# Individual test program

build/finewine-runtime/lib/finewine/hang-snapshot/x86_64-windows/finewine-hang-snapshot.exe \
    --bottle "Arknights Endfield" --samples 20 --interval 100
```text

### Test Coverage Requirements

- **Minimum 80% line coverage** for new code
- **All critical paths** must have test coverage
- **Regression tests** for known issues
- **Cross-architecture testing**: ARM64, x64, and 32-bit where applicable

### Example Test Program

```c
// tests/runtime/d3d11-clear.c - Minimal D3D11 test

# include <windows.h>

# include <d3d11.h>

// Creates a D3D11 device and clears the render target
int main() {
    // Initialize D3D11 device
    // Clear render target to blue
    // Present frame
    return 0;
}
```python

---

## CI/CD Pipeline

### GitHub Actions Workflows

#### Build and Test Workflow

```yaml

# .github/workflows/build-finewine-full.yml

name: FineWine Full Build

on:
  push:
    branches: [main, release/*]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    strategy:
      matrix:
        kosmickrisp: [0, 1, try]
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: |
          brew update
          brew install bison gnutls sdl2

# Install cx-llvm if needed

          brew install gcenx/wine/cx-llvm || true
      
      - name: Build FineWine runtime
        run: |
          FINEWINE_KK=${{ matrix.kosmickrisp }}
          scripts/build-finewine-full.yml \
            --kosmickrisp $FINEWINE_KK
      
      - name: Run tests
        run: |
          scripts/test-finewine-runtime.sh
      
      - name: Verify artifacts
        run: |
          ls -la build/finewine-runtime/
          spctl -a -vv build/FineWine.app
```yaml

#### Release Workflow

```yaml

# .github/workflows/release.yml

name: FineWine Release

on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up signing
        env:
          MACOS_SIGNING_CERTIFICATE: ${{ secrets.MACOS_SIGNING_CERTIFICATE }}
          NOTARY_KEY: ${{ secrets.NOTARY_KEY }}
          NOTARY_KEY_ID: ${{ secrets.NOTARY_KEY_ID }}
          NOTARY_ISSUER: ${{ secrets.NOTARY_ISSUER }}
        run: |

# Set up keychains

          security create-keychain -p "" build.keychain
          security import -k build.keychain cert.p12
          security unlock-keychain -p "" build.keychain
          
      - name: Build and sign
        run: |
          CODESIGN_ID="Developer ID Application" \
          NOTARIZE=1 \
          NOTARY_PROFILE=finewine-notary \
          scripts/build-finewine.sh app
      
      - name

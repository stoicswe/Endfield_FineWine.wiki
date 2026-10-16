# Endfield_FineWine — Development Documentation

## Table of Contents

- [Project Overview](#project-overview)
- [Development Environment](#development-environment)
- [Building and Installation](#building-and-installation)
- [Architecture and Technical Details](#architecture-and-technical-details)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contributing Guidelines](#contributing-guidelines)
- [Debugging and Troubleshooting](#debugging-and-troubleshooting)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools and Links](#development-tools-and-links)

---

## Project Overview

**Endfield_FineWine** is a compatibility project that enables running Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patches, scripts, and documentation to bring the game to near-native macOS gaming experience.

### Key Features

- Patched Wine with Rosetta 2 bug fixes for VMProtect/TenProtect protection
- ACE Anti-Cheat Expert support via dw-proton patches
- Graphics translation via D3DMetal/DXMT/DXVK
- Performance optimized for Apple Silicon (M-series chips)
- Near-native FPS performance (up to 120 FPS on M4 Pro)

### Supported Configurations

- **Minimum**: M1/M2/M3/M4 with 16 GB RAM
- **Recommended**: M4 Pro/Max with 24 GB+ RAM
- **Not Supported**: MacBook Air (no active cooling)

### Hardware Requirements

- Apple Silicon Mac (M-series chips)
- macOS 15 (Sequoia) or newer
- Rosetta 2 enabled

### License

- **Scripts and documentation**: MIT
- **Patches**: LGPL-2.1-or-later (Wine modifications)
- **Third-party**: MoltenVK (Apache-2.0), dw-proton patches (various)

---

## Development Environment

### Prerequisites

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from CodeWeavers |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for build tree |

### Required Homebrew Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

### Build Environment Setup

```bash

# Install Rosetta 2 if not already present

softwareupdate --install-rosetta --agree-to-license

# Verify Apple Silicon detection

sysctl -n machdep.cpu.brand_string

# Install CrossOver 26.3 from CodeWeavers

# Download and install licensed copy

# Set up build directory

mkdir -p ~/Endfield_FineWine/build
cd ~/Endfield_FineWine/build

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```html

### Directory Structure

```text
Endfield_FineWine/
├── docs/                    # Documentation files
├── patches/                 # Wine patches (LGPL)
├── scripts/                 # Build/deploy/launch scripts
├── patcher-app/             # FineWine Patcher.app (SwiftPM)
├── .github/                 # CI/CD workflows
├── LICENSE                  # MIT license for scripts/docs
├── CONTRIBUTING.md          # Contribution guidelines
├── README.md                # Project overview
└── tests/                   # Test files
```text

---

## Building and Installation

### Build Workflow

#### One-Shot Build

```bash
./scripts/build-wine.sh all
```bash
This performs: deps → fetch → patch → configure → build

#### Step-by-Step Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# 3. Apply patches (24 verified patches)

./scripts/build-wine.sh apply

# 4. Configure build (64-bit only under Rosetta)

./scripts/build-wine.sh configure

# 5. Build Wine

./scripts/build-wine.sh build
```bash

#### Manual Build Steps

```bash

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison

# Install missing dependencies

brew install mingw-w64 meson

# Set up environment

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### Deploy into CrossOver

#### Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash
This copies CrossOver, swaps patched modules, re-signs the bundle, and creates launcher alias.

#### Manual Deployment

```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

### Create Bottle and Install Game

```bash

# Create bottle with D3DMetal backend

./scripts/create-bottle.sh

# Install Gryphline launcher via CrossOver GUI

# Or via command line:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

### Run the Game

#### Using Launcher App

Double-click `Arknights Endfield.app` next to the patched CrossOver application.

#### Direct Launch

```bash
./scripts/launch-endfield.sh

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Architecture and Technical Details

### Technical Overview

The project solves three independent compatibility layers:

1. **VMProtect/TenProtect ("tpshell") protector** (`EndfieldBase.dll`)
2. **ACE Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DXMT)

### Rosetta 2 Bug Fixes (Critical)

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c`:

#### Fix 1: Multi-byte NOP (`0F 1F`) Handling

- **Problem**: VMProtect emits `0F 1F` NOPs; Rosetta raises illegal-instruction faults
- **Fix**: Decode NOP length and advance RIP past the instruction
- **Result**: VMProtect executes without crashing

#### Fix 2: Privileged Instruction Classification

- **Problem**: ACE reads `mov rbx, cr3` as anti-VM probe; Rosetta mis-classifies as illegal opcode
- **Fix**: Check `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`
- **Result**: ACE's anti-VM check passes

### Anti-Cheat Port (from dw-proton)

17 `ntoskrnl.exe` kernel backports including:
- `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- `PsGetProcessSessionId`, `PsGetProcessImageFileName`
- `PsReferencePrimaryToken`, `MmGetVirtualForPhysical`
- `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)
- `NtDelayExecution` via QPC timing

### Graphics Translation Pipeline

| Backend | Flag | Performance | Notes |
|---------|------|-------------|-------|
| **DXMT** | `-force-d3d11` | ⭐ Best | Recommended; 120 FPS on M4 Pro |
| **D3DMetal** | `-force-metal` | 🔶 Slower | Works but lower FPS |
| **DXVK** | `-force-d3d11` | 🔴 Slow | Shader compilation stutter |
| **Vulkan** | `GFXARGS=-force-vulkan` | Experimental | Needs MoltenVK 1.4.2+ |

### Key Architecture Diagrams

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
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Module Swap Architecture

Only **three core modules** are swapped into CrossOver; all other libraries remain stock CodeWeavers binaries:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### RPATH Fix

Critical: `@loader_path/../../../lib64` rpath must be baked into `ntdll.so` for `cxcompatdb.so` to load D3DMetal correctly.

---

## Testing Procedures

### Test Coverage: True

The project includes comprehensive testing across multiple dimensions:

#### Unit Tests

- Script tests in `tests/test-msync-waitall.py`
- Patcher app tests: `patcher-app/Tests/FineWinePatcherTests/ModChainTests.swift` (9 tests)

#### Integration Tests

- Full build and deploy pipeline verification
- CrossOver swap and re-sign verification
- Bottle creation and configuration validation

#### Hardware Testing

- M4 Pro: 120 FPS on Max settings (DXMT + `-force-d3d11`)
- M3: Verified working
- Base M4 with 16 GB: Playable at Low-Medium settings

#### Performance Testing

- Frame rate measurements per chip tier
- Thermal behavior tracking (~90°C under sustained load)
- Memory pressure analysis (1

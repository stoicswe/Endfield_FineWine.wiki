# Patch and Script Reference

## Overview

This document serves as a comprehensive reference for the patches and scripts used in the Endfield_FineWine project. It provides detailed information about the compatibility layers, anti-cheat solutions, and build/deployment tools that enable Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine.

## Table of Contents

- [Patch Architecture](#patch-architecture)
- [Anti-Cheat Patches](#anti-cheat-patches)
  - [Stage 1: Protector Fixes](#stage-1-protector-fixes)
  - [Stage 2: ACE Kernel Backports](#stage-2-ace-kernel-backports)
  - [Rosetta 2 Compatibility Fixes](#rosetta-2-compatibility-fixes)
- [Build and Deployment Scripts](#build-and-deployment-scripts)
  - [Core Build Scripts](#core-build-scripts)
  - [Module Swap Scripts](#module-swap-scripts)
  - [Bottle Management Scripts](#bottle-management-scripts)
  - [Launch and Debug Scripts](#launch-and-debug-scripts)
- [Patch Application Guide](#patch-application-guide)
  - [Applying Patches to Wine](#applying-patches-to-wine)
  - [Deploying to CrossOver](#deploying-to-crossover)
  - [Creating and Configuring Bottles](#creating-and-configuring-bottles)
- [Graphics and Backend Configuration](#graphics-and-backend-configuration)
  - [Graphics Backend Options](#graphics-backend-options)
  - [GPTK4 Integration](#gptk4-integration)
  - [DXMT Configuration](#dxmt-configuration)
- [Troubleshooting and Common Issues](#troubleshooting-and-common-issues)
  - [Patch Application Failures](#patch-application-failures)
  - [Graphics Backend Issues](#graphics-backend-issues)
  - [Anti-Cheat Related Problems](#anti-cheat-related-problems)
- [References and Related Documentation](#references-and-related-documentation)
- [Script Usage Examples](#script-usage-examples)

---

## Patch Architecture

### Overview

The Endfield_FineWine project employs a multi-layered patching strategy to overcome macOS compatibility challenges:

1. **Stage 1 Patches**: Address macOS-specific issues (Rosetta 2 compatibility, protector handling)
2. **Stage 2 Patches**: Port Linux dw-proton anti-cheat fixes to macOS
3. **Graphics Backend Patches**: Enable D3DMetal, DXMT, and DXVK support

### Patch Categories

| Category | Purpose | Files |
|----------|---------|-------|
| **Stage 1** | macOS Rosetta 2 compatibility fixes | `patches/stage1-macos/` |
| **Stage 2** | ACE kernel driver backports | `patches/stage2-dwproton/` |
| **Graphics** | D3DMetal/DXMT/DXVK integration | `patches/graphics/` |
| **MoltenVK** | Vulkan on Metal support | `patches/moltenvk/` |

### Patch Application Strategy

The patching approach follows a surgical module replacement strategy:

1. **Minimal Build**: Create a minimal 64-bit-only Wine build
2. **Selective Replacement**: Swap only 3 core modules into CrossOver:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (ACE kernel backports)
3. **Preserve Existing**: All other libraries remain stock CodeWeavers binaries

---

## Anti-Cheat Patches

### Stage 1: Protector Fixes

#### Rosetta 2 NOP Exception Handling

**Problem**: VMProtect emits multi-byte `0F 1F` NOPs that Rosetta 2 incorrectly faults on, causing infinite SEH exception loops.

**Solution**: Modified `dlls/ntdll/unix/signal_x86_64.c` to decode and skip `0F 1F` NOP instructions.

**Files**:
- `patches/stage1-macos/0001-rosetta-nop-fix.patch`

**Impact**: Enables VMProtect/TenProtect armor to function on macOS.

#### Privileged Instruction Classification

**Problem**: Rosetta 2 misclassifies privileged instructions (`mov rbx, cr3`) as invalid opcodes instead of general protection faults.

**Solution**: Enhanced `segv_handler` to detect privileged instructions and deliver `EXCEPTION_PRIV_INSTRUCTION`.

**Files**:
- `patches/stage1-macos/0002-rosetta-privileged-instr-fix.patch`

**Impact**: Allows ACE kernel driver's anti-VM checks to pass correctly.

### Stage 2: ACE Kernel Backports

#### dw-proton Port Overview

The dw-proton project solved ACE anti-cheat execution under Proton on Linux. This stage ports those patches to CrossOver's Wine 11.0:

#### int3 Dispatcher Spoof

**Purpose**: Spoof `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to defeat ACE's TenProtect dispatcher hooks.

**Implementation**:
- Modified `dlls/kernel32/module.c` to return `int3` stubs for dispatcher symbols
- Guarded with `#ifdef __x86_64__` for macOS compatibility
- Gated by process name (`Endfield.exe` or `EM-Win64-Shipping.exe`)

**Files**:
- `patches/stage2-dwproton/misc/0002-int3-dispatcher-spoof.patch`
- `patches/stage2-dwproton/misc/0003-int3-dispatcher-gate.patch`

#### NtDelayExecution QPC Timing

**Purpose**: Replace relative waits with high-resolution QueryPerformanceCounter spin loops to avoid ACE timing checks.

**Implementation**:
- Modified `dlls/ntdll/unix/sync.c` to use `NtQueryPerformanceCounter` for negative timeouts
- Prevents ACE from detecting timing anomalies

**Files**:
- `patches/stage2-dwproton/misc/0004-ntdelayexecution-qpc.patch`

#### ntoskrnl.exe Kernel Backports

**Purpose**: Implement 17 missing NT kernel functions required by ACE kernel driver.

**Functions Implemented**:
- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process metadata: `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsGetThreadProcess`
- Security: `PsReferencePrimaryToken`, `SeLocateProcessImageName`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`
- Memory/thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`
- Process creation: `create_process_object` fix

**Files**:
- `patches/stage2-dwproton/em-backports/` (18 patches)

### Rosetta 2 Compatibility Fixes

#### Summary

Two novel Rosetta 2 bug fixes discovered during research:

1. **Multi-byte NOP handling**: `0F 1F` NOP exception loops
2. **Privileged instruction classification**: `mov cr3` opcode handling

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` and are essential for macOS compatibility.

---

## Build and Deployment Scripts

### Core Build Scripts

#### `./scripts/build-wine.sh`

**Purpose**: Complete Wine build pipeline (dependencies → fetch → patch → configure → build)

**Usage**:
```bash

# Full build

./scripts/build-wine.sh all

# Step-by-step

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Build Wine
```yaml

**Features**:
- Automatic dependency installation via Homebrew
- Progress tracking and logging
- Support for both minimal and full builds
- Cross-platform compatibility

#### `./scripts/build-moltenvk.sh`

**Purpose**: Build patched MoltenVK for Vulkan on Metal support

**Usage**:
```bash
./scripts/build-moltenvk.sh
```bash

**Features**:
- Requires full Xcode installation
- Builds patched MoltenVK with Endfield-specific fixes
- Integrates with CrossOver's Vulkan support

### Module Swap Scripts

#### `./scripts/swap-into-crossover.sh`

**Purpose**: Deploy patched Wine modules into CrossOver copy

**Key Operations**:
1. Creates backup copy of original CrossOver
2. Swaps 3 core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
3. Applies `LC_RPATH` corrections for D3DMetal compatibility
4. Re-seals bundle with ad-hoc signature
5. Verifies bundle integrity

**Environment Variables**:
- `GPTK_DIR`: Path to Apple's GPTK4 DMG for D3DMetal upgrades
- `SKIP_GPTK`: Skip GPTK4 installation
- `MOD_CHAIN`: Enable mod-chain support for EFMI

**Usage**:
```bash

# Basic swap

./scripts/swap-into-crossover.sh

# With GPTK4

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# With mod-chain support

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```yaml

### Bottle Management Scripts

#### `./scripts/create-bottle.sh`

**Purpose**: Create CrossOver bottle configured for Endfield

**Default Configuration**:
- Windows 11 64-bit
- D3DMetal backend with DLSS and MSync
- Optimized for Apple Silicon performance

**Usage**:
```bash

# Create bottle

./scripts/create-bottle.sh

# Update existing bottle

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```yaml

**Customizable Options**:
- `BACKEND`: Graphics backend (`d3dmetal`, `dxmt`, `dxvk`)
- `MSYNC`: Enable/disable MSync (`0` or `1`)
- `UPDATE`: Update existing bottle configuration

### Launch and Debug Scripts

#### `./scripts/launch-endfield.sh`

**Purpose**: Launch Endfield with proper Wine configuration and debugging

**Features**:
- Handles wineserver cleanup
- Sets graphics arguments (`-force-d3d11`)
- Supports debug logging levels
- Manages CrossOver environment

**Usage**:
```bash

# Basic launch

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh
DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### `./scripts/01-capture-failure.sh`

**Purpose**: Capture detailed failure logs for troubleshooting

**Features**:
- Multi-channel Wine debugging
- Automatic log organization
- CrossOver wrapper compatibility

**Usage**:
```bash
./scripts/01-capture-failure.sh
```bash

---

## Patch Application Guide

### Applying Patches to Wine

#### Prerequisites

1. **Install Dependencies**:
```bash
./scripts/build-wine.sh deps
```bash

2. **Download Wine Source**:
```bash
./scripts/build-wine.sh fetch
```bash

3. **Apply Patches**:
```bash
./scripts/build-wine.sh apply
```bash

#### Patch Application Process

The patch application follows a structured approach:

1. **Stage 1 Patches**: macOS-specific fixes
2. **Stage 2 Patches**: dw-proton ACE fixes
3. **Graphics Patches**: D3DMetal/DXMT/DXVK support

Each patch is applied using `git apply` with verification of clean application.

### Deploying to CrossOver

#### Scripted Deployment

```bash

# Full deployment pipeline

./scripts/build-wine.sh all          # Build patched Wine
./scripts/swap-into-crossover.sh     # Deploy to CrossOver copy
./scripts/create-bottle.sh           # Create bottle
```python

#### Manual Deployment

```bash

# Step 1: Copy CrossOver

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Step 2: Swap modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup original modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Step 3: Apply rpath and re-sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Step 4: Re-seal bundle

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### Creating and Configuring Bottles

#### Bottle Configuration

The `create-bottle.sh` script configures bottles with optimal settings for Endfield:

**Default Settings**:
- **Architecture**: Windows 11 64-bit
- **Graphics**: D3DMetal with DLSS and MSync
- **Backend**: D3DMetal (recommended for macOS)
- **MSync**: Enabled for better performance

#### Custom Bottle Creation

```bash

# Create bottle with custom settings

BACKEND=dxmt MSYNC=1 ./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```yaml

---

## Graphics and Backend Configuration

### Graphics Backend Options

#### D3DMetal (Recommended)

**Characteristics**:
- DirectX 11/12 → Metal translation
- Native Apple Silicon integration
- DLSS upscaling via MetalFX
- Requires GPTK4 for optimal performance

**Configuration**:
```bash

# Set D3DMetal backend

CX_GRAPHICS_BACKEND=d3dmetal
```bash

#### DXMT (DirectX to Metal Translation)

**Characteristics**:
- D3D11 → Metal translation
- Independent of D3DMetal/GPTK payload
- Requires `-force-d3d11` flag
- Better memory efficiency (~50% less RAM)

**Configuration**:
```bash

# Set DXMT backend

CX_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11

-force-d3d11
```text

#### DXVK (DirectX to Vulkan)

**Characteristics**:
- DirectX 10/11 → Vulkan → MoltenVK
- Extra hop (DX → Vulkan → Metal)
- No DLSS support
- Slower but widely compatible

**Configuration**:
```bash
CX_GRAPHICS_BACKEND=dxvk
```bash

### GPTK4 Integration

#### Installation

GPTK4 (Game Porting Toolkit 4) provides significant performance improvements:

**Requirements**:
- macOS 15+ (Sequoia) or newer
- Manual download from Apple Developer website
- Mount DMG and apply via swap script

**Installation via Script**:
```bash

# Point to GPTK4 DMG

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual Installation**:
```bash

# Replace D3DMetal libraries

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null

# Re-seal bundle

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### DXMT Configuration

#### NGX Resource Parameter Fix

**Issue**: CrossOver 26.3's bundled DXMT 0.80 has a DLSS parameter-conversion bug.

**Solution**: Use TAAU or AMD FSR3 with stock DXMT, or apply the 3Shain/dxmt#235 fix for DLSS support.

**Configuration**:
```bash

# Enable DXMT with DLSS (requires fix)

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1
```text

---

## Troubleshooting and Common Issues

### Patch Application Failures

#### "CrossOver.app is version X, expected 26.3"

**Solution**: Ensure you're using CrossOver 26.3 specifically. The swapped modules must match the build's Wine 11.0 ABI.

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**:
1. Click Cancel (not Move to Trash)
2. Re-run `./scripts/swap-into-crossover.sh`
3. The script re-seals the bundle with proper signature

#### "CrossOver stamps every program launcher it creates with the bundle identifier"

**Solution**:
1. Quit both stock and patched CrossOver apps
2. Delete launchers under `~/Applications/CrossOver/…`
3. Create bottle and install launcher from patched copy

### Graphics Backend Issues

#### White Screen with DirectX 12

**Problem**: Game update resets renderer to DirectX 12, which fails under CrossOver 26.3.

**Solution**: Force DirectX 11:
```bash

# Via launcher

Launch with DirectX 11 (dropdown next to Start

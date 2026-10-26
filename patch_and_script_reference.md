# Patch and Script Reference

## Overview

This document provides comprehensive information about the patches and scripts used in the Endfield_FineWine project to enable Arknights: Endfield to run on Apple Silicon Macs through CrossOver Wine.

## Table of Contents

1. [Introduction](#introduction)
2. [Patch Overview](#patch-overview)
  - [Stage 1: macOS-Specific Fixes](#stage-1-macos-specific-fixes)
  - [Stage 2: dw-proton ACE Patches](#stage-2-dw-proton-ace-patches)
  - [Patch Application](#patch-application)
3. [Script Documentation](#script-documentation)
  - [Build Scripts](#build-scripts)
  - [Deployment Scripts](#deployment-scripts)
  - [Utility Scripts](#utility-scripts)
4. [Build and Deployment Process](#build-and-deployment-process)
5. [Troubleshooting](#troubleshooting)
6. [References and Further Reading](#references-and-further-reading)

---

## Introduction

The Endfield_FineWine project combines three key components to make Arknights: Endfield work on macOS:

1. **Custom-built Wine** with minimal dependencies
2. **Surgical patches** to Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. **Automation scripts** for building, deploying, and managing the setup

This document provides detailed information about each component, how they work together, and how to use them effectively.

---

## Patch Overview

### Stage 1: macOS-Specific Fixes

These patches address macOS-specific issues that prevent the game from launching:

#### 1. Rosetta 2 NOP Skip Fix

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Problem:** Rosetta 2 incorrectly raises illegal instruction faults on multi-byte `0F 1F` NOPs emitted by VMProtect/TenProtect.

**Solution:** Decode and skip these NOP instructions by advancing RIP past them.

```c
// In handle_cet_nop() function
if (opcode == 0x0F) {
    uint8_t next = fetch_byte(rip);
    if (next == 0x1F) {
        // Decode multi-byte NOP and advance RIP
        int len = decode_nop(rip);
        rip += len;
        continue;
    }
}
```text

**Impact:** Allows VMProtect/TenProtect to execute smoothly without crashing.

#### 2. Rosetta 2 Privileged Instruction Fix

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Problem:** Rosetta 2 misclassifies privileged instructions like `mov rbx, cr3` as invalid opcode instead of general protection fault.

**Solution:** Check if the faulting instruction is privileged and deliver the correct exception.

```c
// In segv_handler()
if (is_privileged_instr(faulting_opcode)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
} else {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
}
```text

**Impact:** ACE's anti-VM check passes completely.

### Stage 2: dw-proton ACE Patches

These patches port the Linux dw-proton anti-cheat fixes to CrossOver:

#### 1. int3 Dispatcher Spoof

**File:** `dlls/kernel32/module.c`

**Problem:** ACE hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debuggers.

**Solution:** Return an int3 stub instead of real dispatcher addresses.

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    // Check if process is Endfield.exe or EM-Win64-Shipping.exe
    // or PROTON_ENABLE_INT3_HACK environment variable is set
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

if (needs_int3_hack() &&
    (strcmp(function, "KiUserApcDispatcher") == 0 ||
     strcmp(function, "KiUserCallbackDispatcher") == 0)) {
    return (FARPROC)&int3_stub;
}

# endif

```text

#### 2. NtDelayExecution QPC Timing

**File:** `dlls/ntdll/unix/sync.c`

**Problem:** ACE performs timing checks sensitive to sleep granularity.

**Solution:** Replace relative waits with high-resolution QueryPerformanceCounter spin loops.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10; // QPC 100ns ticks → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

#### 3. ntoskrnl.exe Em-backports

**File:** `dlls/ntoskrnl.exe/` (multiple files)

**Problem:** ACE calls kernel functions that Wine doesn't implement.

**Solution:** Implement/stub 17 missing NT kernel functions.

```c
// Example: PsGetProcessImageFileName
NTSTATUS PsGetProcessImageFileName(
    PEPROCESS Process,
    PWCHAR   Buffer,
    ULONG    BufferSize
) {
    // Implementation to get process image file name
    // ...
}

// Example: KeAcquireGuardedMutex
NTSTATUS KeAcquireGuardedMutex(
    PKGUARDED_MUTEX Mutex
) {
    // Implementation to acquire guarded mutex
    // ...
}
```bash

### Patch Application

#### Applying Patches

```bash

# Navigate to the wine source directory

cd build/wine-src

# Apply all patches

git apply ../patches/stage1-macos/*.patch
git apply ../patches/stage2-dwproton/*.patch

# Verify patches applied cleanly

git status
```bash

#### Patch Verification

```bash

# Check if patches are applied

git apply --check ../patches/stage1-macos/*.patch
git apply --check ../patches/stage2-dwproton/*.patch

# View patch details

git diff --stat
```text

---

## Script Documentation

### Build Scripts

#### `./scripts/build-wine.sh`

**Purpose:** Builds the custom Wine with all patches applied.

**Usage:**
```bash

# Build everything (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Build step by step

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure Wine
./scripts/build-wine.sh build     # Build Wine
```yaml

**Key Features:**
- Automatic dependency installation
- Progress tracking with progress bars
- Detailed logging to `build/*.log`
- Support for both full build and incremental steps

#### `./scripts/build-moltenvk.sh`

**Purpose:** Builds MoltenVK with custom patches.

**Usage:**
```bash
./scripts/build-moltenvk.sh
```bash

### Deployment Scripts

#### `./scripts/swap-into-crossover.sh`

**Purpose:** Deploys patched Wine modules into CrossOver.

**Usage:**
```bash

# Basic deployment

./scripts/swap-into-crossover.sh

# With GPTK4 integration

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# With custom options

./scripts/swap-into-crossover.sh --app "/Applications/CrossOver.app" --bottle "Arknights Endfield"
```text

**Key Features:**
- Creates backup of original modules
- Applies patches to ntdll.so, kernel32.dll, ntoskrnl.exe
- Adds required rpath to ntdll.so
- Re-signs the CrossOver bundle
- Verifies the deployment

#### `./scripts/create-bottle.sh`

**Purpose:** Creates the game bottle with optimal settings.

**Usage:**
```bash

# Create bottle with default settings

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Create with custom settings

BACKEND=dxmt MSYNC=0 ./scripts/create-bottle.sh
```yaml

**Key Features:**
- Sets Windows 11 64-bit configuration
- Configures graphics backend (D3DMetal, DXMT, DXVK)
- Enables MSync and DLSS where appropriate
- Sets up the Gryphline launcher integration

### Utility Scripts

#### `./scripts/launch-endfield.sh`

**Purpose:** Launches the game with optimal settings.

**Usage:**
```bash

# Basic launch

./scripts/launch-endfield.sh

# With debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# With specific graphics backend

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```text

**Key Features:**
- Handles wineserver cleanup
- Sets graphics arguments
- Supports debug logging
- Manages launch options

#### `./scripts/01-capture-failure.sh`

**Purpose:** Captures failure logs for debugging.

**Usage:**
```bash

# Capture failure with basic logging

./scripts/01-capture-failure.sh

# Capture failure with debug logging

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh
```text

---

## Build and Deployment Process

### Step-by-Step Process

#### 1. Prerequisites

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required tools

brew install bison git make mingw-w64 meson pkg-config

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

#### 2. Clone and Build

```bash

# Clone the repository

git clone <repository-url> Endfield_FineWine
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all
```bash

#### 3. Deploy to CrossOver

```bash

# Deploy patched modules

./scripts/swap-into-crossover.sh

# Verify deployment

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### 4. Create Bottle

```bash

# Create the game bottle

./scripts/create-bottle.sh

# Install the Gryphline launcher

# (Use CrossOver GUI or command line)

```bash

#### 5. Launch the Game

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Configuration Options

#### Environment Variables

```bash

# Graphics backend

export CX_GRAPHICS_BACKEND=dxmt    # DXMT
export CX_GRAPHICS_BACKEND=d3dmetal # D3DMetal
export CX_GRAPHICS_BACKEND=dxvk     # DXVK

# MSync (Mach semaphore sync)

export WINEMSYNC=1

# Debug logging

export DEBUG=1                      # Full logging
export DEBUG=light                   # Errors only

# Graphics arguments

export GFXARGS="-force-d3d11"
```yaml

#### Bottle Configuration

The bottle configuration is stored in `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf` and includes:

```ini
{
  "Graphics": {
    "CX_GRAPHICS_BACKEND": "d3dmetal",
    "D3DM_ENABLE_METALFX": 1,
    "WINEMSYNC": 1
  },
  "EnvironmentVariables": {
    "CX_GRAPHICS_BACKEND": "d3dmetal",
    "WINEMSYNC": "1"
  }
}
```text

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

**Problem:** The swap needs a matching Wine ABI.

**Solution:** Install CrossOver 26.3 specifically.

```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Install correct version if needed

```bash

#### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:** Re-run the swap script or re-seal manually.

```bash

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Or re-run swap script

./scripts/swap-into-crossover.sh
```bash

#### Issue 3: ACE "driver error 13"

**Problem:** The patched ntdll.so/ntoskrnl.exe aren't loading.

**Solution:** Verify swap paths and ensure you're launching the patched app.

```bash

# Check if patched app is being used

ls -la /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 4: Launcher crashes immediately

**Problem:** The Gryphline launcher's QtWebEngine renderer crashes.

**Solution:** Use the direct wine path instead of the GUI Start button.

```bash

# Direct launcher path

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Logging

#### Enable Debug Logging

```bash

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Wine errors only (light)

DEBUG=light ./scripts/launch-endfield.sh

# Specific Wine channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh
```bash

#### Capture Failure Logs

```bash

# Capture failure with debug info

./scripts/01-capture-failure.sh

# With specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/01-capture-failure.sh
```text

### Performance Troubleshooting

#### Memory Issues

**Symptoms:** Game freezes with sound still playing, high swap usage.

**Solutions:**
1. Close background applications
2. Reduce in-game settings
3. Use DXMT backend (lower memory usage)
4. Check memory pressure: `memory_pressure | tail -1`

#### Graphics Issues

**Symptoms:** White screen, black screen, or rendering problems.

**Solutions:**
1. Ensure `-force-d3d11` flag is set
2. Verify graphics backend is correct
3. Check for game updates that reset renderer
4. Clear Vulkan pipeline cache if needed

---

## References and Further Reading

### Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Graphics backend details
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep technical details

### Scripts Reference

- [Scripts README](scripts/README.md) - All scripts documentation
- [Mod Injection](mod-injection/README.md) - Mod loading research

### Project Information

- [Working Solution](13-working-solution.md) - What actually works
- [ACE Core Regression](14-ace-core-regression.md) - ACE driver issues
- [Launcher Crash](15-launcher-qtwebengine-crash.md) - Launcher troubleshooting

### External Resources

- [dw-proton](https://dawn.wine/) - Linux ACE patches
- [CodeWeavers CrossOver](https://www.codeweavers.com/crossover) - Commercial CrossOver
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/) - GPTK4
- [KhronosGroup MoltenVK](https://github.com/KhronosGroup/MoltenVK) - Vulkan on Metal

---

## License and Credits

### Project Credits

- **dw-proton / Dawn Winery** - Linux ACE/Endfield patches
- **CodeWeavers CrossOver** - Foundation
- **Apple Game Porting Toolkit** - D3DMetal
- **Khronos Group MoltenVK** - Vulkan on Metal
- **WineHQ Bug 45083** - Prior art for Rosetta VMProtect problem

### Licensing

- **Patches:** LGPL-2.1-or-later (Wine's license)
- **Scripts/Documentation:** GNU GPL-3.0-or-later
- **CrossOver, GPTK, Game:** Proprietary - you bring your own licensed copies

---

This document provides a comprehensive reference for all patches and scripts used in the Endfield_FineWine project. For the most current information and detailed implementation guides, refer to the linked documentation files.

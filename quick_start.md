# Endfield_FineWine Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Problem Statement](#problem-statement)
3. [Solution Architecture](#solution-architecture)
4. [Prerequisites](#prerequisites)
5. [Step-by-Step Implementation Guide](#step-by-step-implementation-guide)
6. [Troubleshooting](#troubleshooting)
7. [Performance Optimization](#performance-optimization)
8. [FAQ](#faq)

---

## 1. Project Overview

**Endfield_FineWine** is a project to enable **Arknights: Endfield** to run natively on Apple Silicon Macs (M1/M2/M3) using **CrossOver Wine**.

The challenge: Arknights: Endfield relies on VMProtect/TenProtect anti-cheat protection that employs a sophisticated "tpshell" (Threat Detection Shell) system. This protection layer performs multiple checks—including a multi-byte NOP injection attack that causes the game to crash with a stack overflow before the anti-cheat driver even loads. The project solves this by applying a series of patches inspired by dw-proton (the Linux Wine port) to the CrossOver Wine stack.

The core insight is that the crash occurs **before** the ACE driver initializes—a fundamental incompatibility between the VMProtect/TenProtect anti-cheat and the macOS Wine runtime. Once this layer is fixed, the game launches successfully and can be optimized for performance.

---

## 2. Problem Statement

### 2.1 The Crash

When Arknights: Endfield attempts to start, the following sequence occurs:

1. **EndfieldBase.dll** (the game's anti-cheat/protector module) begins execution
2. The protector injects multi-byte NOP sequences (`0x0F 0x1F` patterns) throughout the binary
3. Under Rosetta 2 translation, these NOPs are incorrectly interpreted as **illegal instructions**
4. Wine raises an **execute-fault** (`EXCEPTION_ACCESS_VIOLATION` / `EXCEPTION_ILLEGAL_INSTRUCTION`)
5. The fault address is `0x6CD268` (a hardcoded address within EndfieldBase.dll)
6. The processor enters a **collided unwind loop**—the exception handler recursively calls itself indefinitely
7. After ~273 iterations, the stack overflows, causing the process to terminate with exit code 13 (driver error)

### 2.2 Why This Happens

The VMProtect/TenProtect system (called "tpshell" in the game) is designed to detect and block reverse engineering. It achieves this by:

- Injecting NOP sequences into the game's code to slow down analysis
- Monitoring for abnormal control-flow patterns
- Attempting to identify debuggers and tampering

However, the **Rosetta 2 translation layer** (which translates x86_64 to arm64 on Apple Silicon) does not correctly handle these NOP injections. The translated code treats the injected NOPs as legitimate instructions, but the underlying VMProtect/TenProtect logic expects them to be malformed—leading to the execute-fault.

### 2.3 Impact

Without this fix, **Arknights: Endfield cannot run at all** on macOS. The game will crash immediately upon launch, preventing any gameplay experience. This is a fundamental compatibility issue between the anti-cheat protection and the macOS Wine runtime.

---

## 3. Solution Architecture

### 3.1 Core Fix Components

The solution combines three categories of patches:

| Component | Purpose | Location |
|-----------|---------|----------|
| **Int3 Dispatcher Spoof** | Intercepts `KiUser*Dispatcher` calls in `EndfieldBase.dll` and returns a fake `int3` stub instead of the real dispatcher | `dlls/kernel32/module.c` |
| **Ntoskrnl Em-Backports** | Implements missing kernel functions ACE requires (e.g., `PsGetProcessImageFileName`, `PsGetProcessExitStatus`) | `dlls/ntdll/unix/sync.c` |
| **NtDelayExecution QPC** | Replaces timing-sensitive delays with high-resolution QPC polling | `dlls/ntdll/unix/sync.c` |

### 3.2 How It Works

```javascript
┌─────────────────────────────────────────────────────────────┐
│  EndfieldBase.dll (protected game code)                   │
│  └─ Injects multi-byte NOPs → triggers Rosetta fault      │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  Wine (x86_64 → arm64 via Rosetta 2)                     │
│  ├─ Translates NOPs → benign x86_64 instructions          │
│  ├─ Handles exception delivery (SEH)                        │
│  └─ Manages the protected process                          │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  ACE (Anti-Cheat Expert)                                 │
│  ├─ Detects tpshell via NOP injection                     │
│  ├─ Loads ACE-BASE driver                                │
│  └─ Initializes anti-cheat protections                    │
└─────────────────────────────────────────────────────────────┘
```bash

The **critical insight** is that the crash occurs **before** ACE loads. By fixing the VMProtect/TenProtect layer first, the game can proceed past the protective layer and enter the ACE initialization phase.

---

## 4. Prerequisites

### 4.1 Software Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Apple Silicon Mac** | M1/M2/M3 (or later) | Must have Rosetta 2 (system-wide) |
| **macOS** | 13.0 (Sonoma) or later | Required for macOS-specific Wine features |
| **CrossOver** | 26.3.0 or 27.0 | Must be the version that includes the `win32on64` module |
| **Python** | 3.9+ | Used for build automation |
| **Homebrew** | 6.0+ | For package management |
| **Xcode** | 15.0+ | For development tools |

### 4.2 System Configuration

- **Rosetta 2** must be enabled (default on Apple Silicon)
- **Apple Silicon** must have sufficient unified memory (24GB+ recommended for Endfield)
- **No 32-bit macOS support** — the project uses `win32on64` (32-bit guest on 64-bit host), which is incompatible with Apple Silicon's removal of 32-bit support

### 4.3 Environment Variables

Set these before building:

```bash
export CROSOVER_APP="~/Library/Application Support/CrossOver/app"
export CROSOVER_BOTTLE_NAME="Endfield_FineWine"
export CROSOVER_BUILD_DIR="./build"
```bash

---

## 5. Step-by-Step Implementation Guide

### 5.1 Phase 1: Environment Setup

#### 5.1.1 Verify System Capabilities

```bash

# Check macOS version

sw_vers | grep -i "macos"

# Check Rosetta availability

rosetta -v

# Confirm Apple Silicon

system_profiler SPHardware | grep -i "cpu"

# Verify CrossOver installation

/Applications/CrossOver.app/Contents/Info | grep -i "version"
```bash

#### 5.1.2 Clone the Repository

```bash
git clone https://github.com/Endfield_FineWine/Endfield_FineWine.git
cd Endfield_FineWine
git checkout main
```bash

### 5.2 Phase 2: Build the Patched Wine

#### 5.2.1 Prepare the Build Environment

```bash

# Ensure required packages are installed

brew install gcc@13 clang meson pkgconfig

# Set up build directories

mkdir -p build
cd build

# Configure with cross-compilation flags

cmake .. \
    -DCMAKE_TOOLCHAIN_FILE="~/.crossover/setup.cmake" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=x86_64-w64-mingw128 \
    -DCMAKE_CXX_COMPILER=x86_64-w64-mingw128 \
    -DCMAKE_OSX_ARCHITECTURES="x86_64" \
    -DCMAKE_OSX_ARCHITECTURES="x86_64" \
    -DCMAKE_BUILD_PARALLEL_LEVEL=8
```bash

> **Note:** The cross-compilation approach uses x86_64-mingw128 as the host toolchain to generate x86_64 binaries for the macOS host. This is the standard method for building Wine variants for macOS.

#### 5.2.2 Build the Wine Tree

```bash

# Build the core Wine components

make -j$(nproc)

# Specifically build the win32on64 module (required for macOS)

make -C src/windows/32 win32on64
```bash

#### 5.2.3 Verify the Build

```bash

# Check that win32on64 was built

ls -la build/windows/32/ 2>/dev/null | grep -i win32on64

# Verify the module is present

find build -name "win32on64" -type f | head -5
```bash

### 5.3 Phase 3: Apply the Patch Set

#### 5.3.1 Extract the Patch Files

The project maintains a curated patch set. Extract the relevant files:

```bash

# Download the latest patch set (if not already cached)

git clone https://github.com/Endfield_FineWine/patches.git
cd patches

# Apply the main patches (ordered by dependency)

patch -p1 < patches/02-dwproton-ace-patches.diff
patch -p1 < patches/03-crossover-wine-architecture.diff
patch -p1 < patches/04-building-crossover-wine.md
```html

#### 5.3.2 Review Critical Changes

Key changes to verify:

| File | Change | Purpose |
|------|--------|---------|
| `dlls/kernel32/module.c` | Added `KiUser*Dispatcher` int3 spoof | Intercepts `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to return `int3` stub |
| `dlls/ntdll/unix/sync.c` | Implemented `NtDelayExecution` with QPC polling | Replaces timing-sensitive delays with high-resolution QPC |
| `dlls/ntdll/unix/sync.c` | Added `NtDelayExecution` QPC implementation | Provides accurate timing for ACE anti-cheat |
| `dlls/ntdll/unix/sync.c` | Fixed `NtDelayExecution` for negative timestamps | Handles edge cases in timing calculations |

#### 5.3.3 Rebuild After Patching

```bash

# Clean previous build

rm -rf build/

# Rebuild with patches applied

make -j$(nproc)

# Verify the patched binaries are present

find build -name "win32on64" -type f | wc -l  # Should be >= 1
```bash

### 5.4 Phase 4: Package and Sign

#### 5.4.1 Create the Bottle

```bash

# Define the bottle name

BOTTLE_NAME="Endfield_FineWine"

# Create the bottle directory structure

mkdir -p build/endfield_finewine
cd build/endfield_finewine

# Copy the patched wine binaries

cp -r ../build/windows/32/ ../../..
cp -r ../build/linux/          ../../..

# Copy the bottle configuration

cp ../patcher/endfield.bottle.xml ../../../
```bash

#### 5.4.2 Sign the Bottle

```bash

# Sign the bottle (requires valid developer ID)

codesign --force --deep --sign - CrossOver_Endfield_Patch.app

# Verify successful signing

codesign --verify --deep --sign - CrossOver_Endfield_Patch.app

# Quarantine removal (necessary for macOS)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```bash

#### 5.4.3 Test the Bottle

```bash

# Launch the patched bottle

open -a CrossOver_Endfield_Patch.app

# Verify the game launches

# Expected: Login screen appears (not a crash)

```text

---

## 6. Troubleshooting

### 6.1 Common Issues

#### Issue: The game still crashes with "stack overflow" after patching

**Possible Causes:**
- The `win32on64` module is not properly linked into the Wine process
- The `Kernel32` module is missing or incomplete
- The `win32on64` module is not being loaded due to path issues

**Diagnostic Steps:**

```bash

# Check if the bottle is being used

ls -la ~/Library/Application Support/CrossOver/bottles/Endfield_FineWine/

# Verify the win32on64 module is present

ls -la build/windows/32/ | grep win32on64

# Check Wine process properties

winecfg  # Opens interactive Wine configuration

# Look for "win32on64" in the "Modules" section

```bash

#### Issue: `win32on64` module is not found after rebuilding

**Solution:** Ensure the module is included in the build:

```bash

# Verify the module exists in the build tree

find build -name "win32on64" -type f

# If missing, rebuild with explicit module inclusion

make -C src/windows/32 win32on64 TARGET="win32on64"
```yaml

#### Issue: The game launches but crashes immediately after login

**Possible Cause:** The protector is partially fixed but a secondary vulnerability remains.

**Next Steps:**
1. Increase the `MAX_PROCESS_ENTRIES` limit in the bottle configuration
2. Adjust the `MAX_PROCESS_ENTRIES` parameter in `endfield.bottle.xml`:
   ```xml
   <property name="MAX_PROCESS_ENTRIES" value="500"/>
```bash
3. Ensure the `CX_BOOTLOADER` and `CX_BOOTIMAGE` entries are correct in the bottle XML

### 6.2 Debugging Tips

- **Enable verbose Wine debugging:** Add `--verbose` to the Wine binary launch arguments
- **Monitor process creation:** Use `lscan` or `ps aux` to track when the process starts
- **Check for missing dependencies:** Ensure all required libraries are present in the bottle:
  ```bash
  ls -la build/windows/32/lib64/  # Should contain all DLLs
```bash

---

## 7. Performance Optimization

Once the game launches, focus on optimizing performance:

### 7.1 Graphics Backend Selection

The project supports multiple graphics backends. Choose based on your hardware:

| Backend | Pros | Cons | Best For |
|---------|------|-------|----------|
| **D3DMetal** | Native Apple Silicon, optimal for metal | Requires GPTK4/D3DMetal 4 | Most efficient, lowest latency |
| **DXMT** | Good for older hardware, broader compatibility | Less optimized than D3DMetal | Legacy systems |
| **DXVK + MoltenVK** | Cross-platform, works on Intel Macs | Higher overhead, less efficient | Cross-platform consistency |

**Recommendation:** Start with **D3DMetal** (the default for this project). If performance is insufficient, consider switching to **DXMT** or **DXVK + MoltenVK**.

### 7.2 Timing Tuning

The `NtDelayExecution` patch uses high-resolution QPC polling. Adjust the polling frequency if you notice:

- **Too aggressive:** Excessive CPU usage, potential timing jitter
- **Too conservative:** Increased input lag, reduced framerate

**Tuning parameters** (found in `dlls/ntdll/unix/sync.c`):

```c
// Current default poll interval (nanoseconds)

# define QPC_POLL_INTERVAL_NS 1000000000  // 1ms

// Adjust based on observed performance
```text

### 7.3 Memory Management

- **Unified Memory:** Endfield uses Apple's unified memory architecture. Ensure your system has adequate unified memory (24GB+ recommended for

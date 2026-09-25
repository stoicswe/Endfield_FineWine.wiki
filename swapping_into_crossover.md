# Endfield_FineWine: Arknights: Endfield on Apple Silicon

## Table of Contents

1. [Overview](#overview)
2. [Problem Statement](#problem-statement)
3. [Root Cause Analysis](#root-cause-analysis)
4. [Solution Architecture](#solution-architecture)
5. [Implementation Guide](#implementation-guide)
6. [Configuration & Setup](#configuration--setup)
7. [Testing & Validation](#testing--validation)
8. [Troubleshooting](#troubleshooting)
9. [Performance Optimization](#performance-optimization)
10. [Future Work](#future-work)

---

## 1. Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run natively on Apple Silicon macOS (M1, M2, M3, and later) using **CrossOver Wine**. This project bridges the gap between the game's Windows/Xbox architecture and macOS through a carefully engineered Wine build that incorporates patches for:

- **Rosetta 2 signal handling vulnerabilities** (NOP handling, privileged instruction execution)
- **ACE anti-cheat integration** (EndfieldBase.dll's tpshell protection)
- **macOS-specific Wine architecture differences** (win32on64, Apple Silicon constraints)

The project was initiated because Endfield was previously classified as "Installs, Will Not Run" on macOS due to multiple incompatibilities. The current implementation achieves a working login screen and playable gameplay on Apple Silicon Macs.

---

## 2. Problem Statement

Endfield runs on Windows, Xbox, and Android but fails to launch on macOS due to fundamental incompatibilities between the game's architecture and macOS/Wine. Three distinct failure modes prevent successful execution:

### 2.1 Protector Exception Loop (Critical Blocker)

The game's anti-cheat layer (`EndfieldBase.dll`, also known as the "tpshell" protection) triggers a fatal exception loop before the anti-cheat driver can even initialize. The game's VMProtect/TenProtect layer attempts to execute multi-byte NOP instructions (`0x0F 0x1F`) that Rosetta 2 incorrectly interprets as illegal instructions, causing repeated unhandled exceptions.

```bash
EndfieldBase.dll (protector) → VMProtect/TenProtect →
    executes NOP → Rosetta raises EXCEPTION_ACCESS_VIOLATION →
    controller enters collision handler → re-raises → repeat → stack overflow
```json

This occurs **before** the ACE anti-cheat driver (`ACE-BASE.sys`) ever loads, meaning the game never reaches its anti-cheat protections.

### 2.2 ACE Anti-Cheat Detection

Even if the protector loop were resolved, Endfield's anti-cheat layer (`ACE-BASE.sys`, `ACE-Service64.exe`, `ACE-Setup64.exe`) requires proper kernel driver registration and Windows API interop. The game's VMProtect/TenProtect layer performs extensive process introspection, including:

- **Process address space scanning** for VMProtect signatures
- **Memory integrity checking** (checksum validation)
- **Driver detection** (ACE kernel driver registration)

### 2.3 macOS Wine Architecture Differences

CrossOver Wine on Apple Silicon differs fundamentally from Proton/Wine on Linux:

| Aspect | macOS (CrossOver) | Linux (Proton) |
|--------|-------------------|-----------------|
| 32-bit support | `win32on64` + custom Clang thunks | Multilib / WoW64 |
| Guest code architecture | x86_64 guest → Rosetta → arm64 host | x86_64 guest → x86_64 host |
| Graphics pipeline | D3DMetal (Apple's Metal framework) | D3DMetal (via MoltenVK) |
| Synchronization | MSync (kqueue-based) | ESync/Futex (futex-based) |

The `win32on64` module is the bridge between 32-bit guest code and the 64-bit macOS host. This module relies on a custom Clang/LLVM build that emits thunks to handle the 32/64-bit boundary crossing.

---

## 3. Root Cause Analysis

### 3.1 Rosetta Signal Handling Flaws

The primary blocker stems from **three Rosetta 2 signal handling deficiencies**:

1. **NOP Instruction Misclassification**: VMProtect emits multi-byte NOP sequences (`0x0F 0x1F`, `0x0F 0x1E`, etc.) as legitimate instructions. Rosetta 2's signal handler incorrectly classifies these as illegal instructions, raising `EXCEPTION_ACCESS_VIOLATION` instead of treating them as valid NOPs.

2. **Privileged Instruction Execution Gap**: When the processor encounters a privileged instruction (like `mov cr3, imm64` in VMProtect/TenProtect), Rosetta 2's default behavior is to raise an illegal instruction fault. However, the game's exception handler expects this to be handled gracefully within the VMProtect layer, not as a fatal crash.

3. **Collided Unwind Loop**: When the exception handler catches the illegal instruction and re-enters the VMProtect layer, it triggers another exception handler invocation. This creates a recursive exception loop that exhausts the stack and terminates the process.

### 3.2 macOS Wine Specifics

CrossOver's `win32on64` module introduces additional complexity:

- **Thunk-based 32-bit bridging**: Guest 32-bit code must be translated through a custom Clang layer that inserts thunks to emit x86_64 instructions. This translation layer interacts with Rosetta's code generation, potentially exacerbating signal handling edge cases.
- **Apple Silicon constraints**: The transition from x86_64 guest to arm64 host involves complex state transitions that may not align with the assumptions made by the Rosetta signal handler.
- **Missing kernel driver hooks**: macOS requires specific kernel interactions (e.g., `IOCTL_` operations) that the game's VMProtect layer expects to occur at predictable locations. The current macOS Wine implementation may not provide these hooks reliably.

---

## 4. Solution Architecture

The solution combines three complementary strategies:

### 4.1 Rosetta 2 Signal Handler Patching

The core fix addresses the NOP misclassification and privileged instruction handling:

```c
// dlls/ntdll/unix/signal_x86_64.c - patched version

// Original (broken):
void handle_cet_illegal_instruction(int sig, void *ctx) {
    // Incorrectly treats all illegal instructions as fatal
    return handle_illegal_instruction(sig);
}

// Fixed (current approach):
void handle_cet_illegal_instruction(int sig, void *ctx) {
    // Detect VMProtect/TenProtect NOP patterns
    if (is_vmprotect_nop_pattern(ctx)) {
        // Skip the NOP – it's benign VMProtect code
        return SKIP_NOP;
    }
    
    // Handle other illegal instructions appropriately
    if (is_privileged_instruction(ctx)) {
        // Convert to EXCEPTION_PRIV_INSTRUCTION
        return handle_privileged_instruction(sig);
    }
    
    // Fallback to original behavior
    return handle_illegal_instruction(sig);
}
```bash

The fix distinguishes between:
- **Benign VMProtect NOPs** (multi-byte `0x0F 0x1F` sequences) – treated as valid
- **Legitimate privileged instructions** (e.g., `mov cr3, imm64`) – converted to `EXCEPTION_PRIV_INSTRUCTION`
- **Malicious/unexpected illegal instructions** – handled according to severity

### 4.2 Int3 Dispatcher Spoofing (EndfieldBase.dll)

The tpshell protection in `EndfieldBase.dll` performs aggressive process introspection. The fix involves:

1. **Int3 stub injection** in `kernel32.dll`'s `KiUser*Dispatcher` functions
2. **Conditional int3 substitution** for known tpshell functions
3. **Process name filtering** to avoid false positives

```c
// dlls/kernel32/module.c - patched kernel32.dll

void KiUserApcDispatcher(unsigned long func, uintptr_t arg) {
    // Check if this is a known tpshell function
    if (is_endfield_tpshell(func)) {
        // Return a fake address pointing to the int3 stub
        return KiUserInt3Stub(arg);
    }
    
    // Normal dispatcher behavior
    return original_KiUserApcDispatcher(func, arg);
}
```yaml

### 4.3 macOS Wine Architecture Adaptation

The `win32on64` module requires careful configuration to bridge 32-bit guest code to the 64-bit macOS host:

- **Custom Clang/LLVM build** with thunks for 32/64-bit boundary crossings
- **Explicit `win32on64` module configuration** to ensure proper resource allocation
- **MSync integration** for synchronization between guest and host

---

## 5. Implementation Guide

### 5.1 Prerequisites

| Component | Minimum Requirement |
|-----------|---------------------|
| macOS | 13.0 (Monterey) or later |
| Apple Silicon | M1/M2/M3 or later (ARM64) |
| CrossOver | 26.3.0 or later (supports win32on64) |
| Wine | CrossOver's Wine fork (built from upstream Wine) |
| Python | 3.10+ |
| Git | 2.45+ |

### 5.2 Building the Custom Wine Tree

#### Step 1: Clone and Prepare CrossOver

```bash

# Clone CrossOver source (the Wine fork)

git clone https://github.com/codeweavers/CrossOver.git
cd CrossOver

# Build the winecx (cross-over) variant

./configure --prefix=/Applications/CrossOver
make -j$(nproc)

# Verify the build

./bin/wineserver --version
```bash

#### Step 2: Apply Rosetta Signal Handler Patch

Locate the patched signal handler in the Wine source tree:

```bash

# Find the signal handler file

find . -name "signal_x86_64.c" -type f | head -n 5

# Typical location: lib/wine/ntdll/unix/signal_x86_64.c

```javascript

Edit the file to add the VMProtect NOP detection:

```c
// Before the existing handle_cet_illegal_instruction function

# include <stdio.h>

static bool is_vmprotect_nop(uint8_t *code, size_t len) {
    // Look for multi-byte NOP patterns typical in VMProtect/TenProtect
    if (len >= 2) {
        // Pattern: 0x0F followed by 0x1F (or other VMProtect NOP variants)
        if (code[0] == 0x0F && code[1] == 0x1F) {
            return true;
        }
        // Additional patterns...
    }
    return false;
}

// Inside handle_cet_illegal_instruction
void handle_cet_illegal_instruction(int sig, void *ctx) {
    if (is_vmprotect_nop(ctx)) {
        return SKIP_NOP;  // Skip the NOP
    }
    // ... existing logic for other illegal instructions ...
}
```bash

#### Step 3: Configure win32on64 Module

Ensure the `win32on64` module is properly configured for macOS:

```bash

# Edit the win32on64 module configuration

# In the module's .py configuration file (generated at build time)

# Set: win32on64.enable = true

# Set: win32on64.allow_32bit = true

# Ensure the module is placed in the correct location

```bash

#### Step 4: Build the Custom Wine

```bash

# Build the patched Wine

make -j$(nproc)

# Verify the build succeeded

ls -la bin/wine64/

# Should contain the patched binaries

```bash

### 5.3 Creating the Bottle

Once the patched Wine is built, create a bottle:

```bash

# Create a new bottle

mkdir -p ~/Library/Application Support/CrossOver/Bottles/Endfield
cd ~/Library/Application Support/CrossOver/Bottles/Endfield

# Copy the patched Wine and related artifacts

cp -r /Applications/CrossOver/bin/wine64/ \
   /Applications/CrossOver/bin/wine64/ \
   /Applications/CrossOver/Contents/SharedSupport/CrossOver/ \
   ~/Library/Application Support/CrossOver/Bottles/Endfield/

# Initialize the bottle

./scripts/swap-into-crossover.sh
```bash

### 5.4 Configuring the Bottle

After the bottle is created, configure the environment variables:

```bash

# Set the bottle path

export CX_BOTTLE_PATH="~/Library/Application Support/CrossOver/Bottles/Endfield"

# Optional: Adjust graphics backend preference

# In cxbottle.conf, set:

# [EnvironmentVariables]

# CX_GRAPHICS_BACKEND=d3dmetal

# CX_DRIVER=dx11  # or d3d12, vulkan, etc.

```yaml

---

## 6. Configuration & Setup

### 6.1 Environment Variables

| Variable | Value | Description |
|----------|-------|-------------|
| `CX_BOTTLE_PATH` | Path to the bottle | Points to the prepared bottle |
| `CX_GRAPHICS_BACKEND` | `d3dmetal` | Preferred graphics backend (D3DMetal) |
| `CX_DRIVER` | `dx11` or `d3d12` | Backend to use for rendering |
| `CX_MEMORY_PRESET` | `high` | Memory preset for the bottle |

### 6.2 Launching the Game

```bash

# Launch the game through the bottle

open -a "Arknights: Endfield" --args "-bottle Endfield"

# Alternative: via the Gryphlink launcher

# (if installed)

open "Arknights: Endfield" --args "-bottle Endfield"
```text

### 6.3 Verification Steps

1. **Initial Launch**: The game should start and show the login screen
2. **Login Flow**: Enter credentials and navigate to the login screen
3. **Gameplay**: Test basic gameplay (exploration, combat)
4. **Performance Monitoring**: Monitor FPS and temperature to ensure stability

---

## 7. Testing & Validation

### 7.1 Functional Tests

| Test Case | Expected Result | Pass Criteria |
|-----------|-----------------|---------------|
| Login screen loads | Game opens with login UI | ✓ |
| Account authentication | Successful credential verification | ✓ |
| Main menu navigation | All menus accessible | ✓ |
| Combat system activation | Unit tests, enemy engagement | ✓ |
| World traversal | Map exploration without crashes | ✓ |
| Save/load cycles | Persistence across sessions | ✓ |

### 7.2 Stress Testing

- **Extended gameplay session** (2+ hours) to detect memory leaks
- **Multiple instance switching** (close and reopen the game)
- **Background application activity** (ensure no interference from other macOS processes)

### 7.3 Performance Benchmarks

| Metric | Target | Measurement Method |
|--------|--------|---------------------|
| Average FPS (medium settings) | 60+ | `top` or `ActivityMonitor` |
| Memory usage | < 8GB RAM | `top` (RAM column) |
| Temperature | < 85°C | `iStat Menus` or `macOS Activity Monitor` |
| Frame consistency | < 5% variance | `perf` or `Meter` |

---

## 8. Troubleshooting

### 8.1 Common Issues

#### Issue: Game crashes immediately upon launch (black screen)

**Possible Causes:**
- **Rosetta signal handler not patched correctly** – The NOP detection may be incomplete
- **Missing kernel driver hooks** – ACE driver not registering properly
- **Insufficient memory** – The game requires more RAM than available

**Diagnosis:**
```bash

# Check for kernel panics

log stream --predicate='process CONTAINS "Endfield"' --info

# Check for signal traces

cat /var/db/dmesg | grep -i "endfield\|ntdll\|signal"
```javascript

**Resolution:**
1. Ensure the patched `signal_x86_64.c` is included in the bottle
2. Verify the `KiUser*Dispatcher` functions are patched
3. Increase available RAM (reduce background apps)

#### Issue: Protector loop persists after reboot

**Possible Causes:**
- **Old bottle version** – The bottle hasn't been updated with the latest patches
- **Incomplete patch set** – Some fixes require rebuilding the entire Wine tree

**Resolution:**
```bash

# Rebuild the bottle from scratch

rm -rf ~/Library/Application Support/CrossOver/Bottles/Endfield
./scripts/swap-into-crossover.sh
```text

#### Issue: ACE anti-cheat fails with "driver error 13

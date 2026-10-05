# Linux vs macOS Comparison

## Overview

This document provides a comprehensive comparison between the Linux and macOS execution environments for **Arknights: Endfield** under the Endfield_FineWine project. Understanding these differences is crucial for diagnosing compatibility issues and implementing effective fixes.

## Execution Environment Comparison

### Platform Architecture

| Aspect | Linux (Proton/dw-proton) | macOS (CrossOver) |
|--------|---------------------------|-------------------|
| **Wine Base** | Proton forks (Valve) | CrossOver (CodeWeavers) |
| **32-bit Support** | Classic WoW64 multilib | win32on64 (custom) |
| **Graphics Backend** | DXVK/VKD3D over Vulkan | D3DMetal/DXMT/DXVK |
| **Synchronization** | esync/fsync (futex/eventfd) | MSync (kqueue/Mach) |
| **GUI Driver** | winex11.drv/winewayland.drv | winemac.drv |

### Key Architectural Differences

#### 1. Memory Management

```bash

# Linux - Standard memory layout

Linux: 0x0000000000000000 - 0x00007fffffffffff (user space)
       Stack grows down from high addresses

# macOS - Different ASLR and library loading

macOS: More aggressive randomization
       Different shared library placement
       Rosetta 2 adds translation layer complexity
```text

#### 2. Exception Handling

```c
// Linux signal handling (POSIX)
void sigsegv_handler(int sig, siginfo_t *info, void *context) {
    // Direct signal delivery
    // Predictable exception codes
}

// macOS Mach exceptions (through winemac.drv)
// More complex translation layer
// Potential for different exception delivery timing
```text

## Failure Signature Analysis

### Linux (Working Path)

```text
[100%] Loading Endfield.exe
[ 95%] ACE-BASE.sys loaded successfully
[ 90%] DXVK initializing
[ 85%] Game running with Proton patches
```text

### macOS (Current Failure)

```text
[100%] Loading Endfield.exe
[ 95%] EndfieldBase.dll executing
[ 90%] Execute fault at 0x6CD268
[ 85%] Collided unwind detected
[ 80%] Stack overflow - process restart
```text

## Critical Differences Impacting Compatibility

### 1. Rosetta 2 Translation Layer

**Linux:**
- Native x86_64 execution
- Direct hardware access
- Predictable timing characteristics

**macOS (Apple Silicon):**
```bash

# Process runs under Rosetta 2

$ file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Output: Mach-O 64-bit executable x86_64 (not arm64)

# Translation overhead affects:

# - Instruction timing

# - Memory access patterns

# - Exception delivery

```bash

### 2. DLL Loading and Overrides

#### Linux Proton Configuration

```bash

# Proton uses DXVK with specific overrides

WINEDLLOVERRIDES="d3d11=n,b;dxgi=n,b;d3dcompiler_47=n,b"
DXVK_HUD=1
DXVK_LOG_LEVEL=debug
```bash

#### macOS CrossOver Configuration

```bash

# CrossOver uses cxcompatdb.so for backend selection

# Different override mechanism

CX_GRAPHICS_BACKEND=d3dmetal

# No equivalent to Proton's DXVK_HUD

```python

### 3. Graphics Pipeline Differences

| Component | Linux (Proton) | macOS (CrossOver) |
|-----------|----------------|-------------------|
| **DirectX 11** | DXVK → Vulkan → MoltenVK | D3DMetal → Metal |
| **DirectX 12** | VKD3D → Vulkan → MoltenVK | D3DMetal → Metal |
| **Vulkan** | Native Vulkan | MoltenVK → Metal |
| **Shader Compilation** | Standard SPIR-V | MSL via airconv |

## ACE Anti-Cheat Behavior Comparison

### Linux ACE Interaction

```log

# Linux - ACE loads successfully

fixme:ntoskrnl:PsGetProcessImageFileName stub
err:ntoskrnl:KeAcquireGuardedMutex unimplemented

# Game continues with patches

# ACE detects Wine but tolerates it

# Uses Proton-specific workarounds

```text

### macOS ACE Interaction

```log

# macOS - ACE never loads

# Failure occurs in EndfieldBase.dll before ACE initialization

# Different exception handling breaks protector's control flow

```text

## Timing and Synchronization Differences

### Linux Timing Model

```c
// Standard Linux timing
struct timespec ts;
clock_gettime(CLOCK_MONOTONIC, &ts);
// Microsecond precision, predictable behavior
```text

### macOS Timing Model

```c
// macOS with MSync
// Mach absolute time for high precision
uint64_t start = mach_absolute_time();
// Different behavior under Rosetta 2 translation
```text

## Practical Implications

### 1. Patch Applicability

The dw-proton patches that work on Linux may not directly apply to macOS due to:

- Different Wine fork base (CrossOver vs Proton)
- win32on64 architecture differences
- Exception handling variations
- Timing sensitivity under Rosetta

### 2. Debugging Approach

```bash

# Linux debugging

PROTON_LOG=1 %command%
DXVK_LOG_LEVEL=debug

# macOS debugging

CX_LOG=1 scripts/launch-endfield.sh
WINEDEBUG=+ntoskrnl,+seh,+virtual,+loaddll
```bash

### 3. Performance Characteristics

```bash

# Linux - Direct hardware access

CPU: Native execution
GPU: Direct Vulkan/Metal access
Memory: Standard allocation patterns

# macOS - Translation overhead

CPU: Rosetta 2 x86_64 → arm64 translation
GPU: D3DMetal translation layer
Memory: Unified memory architecture impact
```bash

## Recommendations for Cross-Platform Fixes

### 1. Environment Detection

```bash

# Check platform-specific conditions

if [[ "$(uname)" == "Darwin" ]]; then

# macOS-specific adjustments

    export ROSETTA_TRANSLATION=1
    export CX_GRAPHICS_BACKEND=d3dmetal
else

# Linux-specific adjustments

    export DXVK_HUD=1
fi
```python

### 2. Timing Adjustments

```c

# ifdef __APPLE__

    // macOS-specific timing handling
    // Account for Rosetta 2 translation overhead
    usleep(adjusted_delay);

# else

    // Linux timing
    usleep(original_delay);

# endif

```python

### 3. Exception Handling

```c
// Platform-aware exception handling

# ifdef __APPLE__

    // Handle Mach exceptions through winemac
    // Different fault delivery mechanism

# else

    // Standard POSIX signal handling

# endif

```text

## Conclusion

The fundamental difference between Linux and macOS execution lies in the additional translation layers on macOS (Rosetta 2, winemac.drv) that don't exist on Linux. This creates timing discrepancies, different exception delivery mechanisms, and altered memory access patterns that can break the carefully orchestrated control flow of protected game executables like Endfield.

While the dw-proton patches solve the Linux-side issues, macOS requires additional platform-specific fixes to handle:
1. Rosetta 2 translation artifacts
2. Mach exception delivery differences
3. CrossOver's win32on64 architecture
4. D3DMetal translation layer interactions

Understanding these differences is essential for developing effective cross-platform compatibility solutions.

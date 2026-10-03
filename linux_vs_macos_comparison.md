# Linux vs macOS Comparison

## Overview

This document provides a comprehensive comparison of running **Arknights: Endfield** on Linux versus macOS through CrossOver Wine. Understanding these differences is crucial for troubleshooting compatibility issues and optimizing performance.

## Key Differences at a Glance

| Aspect | Linux (dw-proton) | macOS (CrossOver) |
|--------|-------------------|-------------------|
| **Wine Base** | Proton-dw (custom fork) | CrossOver 26.x (Wine 11.0) |
| **Architecture** | Native x86_64 | x86_64 under Rosetta 2 |
| **Graphics Backend** | DXVK → Vulkan → MoltenVK | D3DMetal / DXMT / DXVK |
| **Anti-Cheat Path** | User-mode only | User-mode only |
| **Kernel Interface** | Emulated ntoskrnl.exe | Emulated ntoskrnl.exe |

## Failure Signatures Comparison

### Linux (dw-proton) - Working Path

On Linux with dw-proton patches applied, Endfield progresses through the following stages:

```javascript
1. Protector (EndfieldBase.dll) → PASSES
2. ACE Anti-Cheat initialization → PASSES
3. DXVK/Vulkan initialization → PASSES
4. Game launch → SUCCESS
```javascript

**Typical Linux failure (before patches):**
```log
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

### macOS (CrossOver) - Current State

On macOS with stock CrossOver, the failure occurs earlier:

```text
1. Protector (EndfieldBase.dll) → FAILS at 0x6CD268
  - EXCEPTION_ACCESS_VIOLATION (c0000005)
  - Execute fault triggers collided unwind loop
  - Stack overflow after ~273 iterations
2. ACE Anti-Cheat → NEVER REACHED
```text

**macOS-specific failure signature:**
```log
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```bash

## Critical Path Analysis

### Stage 1: Protector Execution (tpshell/EndfieldBase.dll)

**Linux Behavior:**
- Protector executes correctly under Wine
- Exception-based control flow works as expected
- Proceeds to ACE initialization

**macOS Behavior:**
- Protector fails at constant address `0x6CD268`
- Execute fault triggers exception handler
- Handler re-enters itself causing infinite loop
- Stack exhaustion terminates process

**Root Cause Hypothesis:**
The failure is likely related to how Rosetta 2 translates the protector's exception-based obfuscation, or how macOS handles the exception delivery compared to Linux.

### Stage 2: ACE Anti-Cheat Initialization

**Linux Behavior (with dw-proton patches):**
- ACE kernel driver shim loads successfully
- `KiUser*Dispatcher` detection bypassed via int3 spoof
- Timing-sensitive operations handled via QPC

**macOS Behavior:**
- Never reached due to Stage 1 failure
- Would require same dw-proton patches if Stage 1 were resolved

## Patch Requirements Comparison

### Linux (dw-proton) - Complete Patch Set

| Patch | Purpose | Required for macOS? |
|-------|---------|---------------------|
| int3 spoof (`KiUser*Dispatcher`) | Bypass tpshell detection | ✅ Likely |
| ntoskrnl em-backports | Kernel API emulation | ✅ Yes |
| NtDelayExecution QPC | Timing compatibility | ✅ Yes |
| wintrust bypass | Signature check (removed) | ❌ No |

### macOS-Specific Considerations

1. **Architecture Constraint**: The int3 hack is `#ifdef __x86_64__` guarded, which compiles in CrossOver's x86_64-under-Rosetta build.

2. **Rosetta 2 Translation**: The protector's self-modifying code and exception handling may behave differently under Rosetta 2 translation.

3. **Exception Delivery**: macOS's Mach exception handling vs Linux's signal-based approach may affect the protector's control flow.

## Practical Implications

### For Troubleshooting

When debugging Endfield on macOS:

1. **Check Stage 1 First**: Look for the `0x6CD268` execute fault and collided unwind
2. **Verify Patch Application**: Ensure the int3 spoof is correctly applied
3. **Monitor Timing**: Watch for ACE timing issues after Stage 1 is resolved

### For Development

```bash

# Debug logging for macOS

CX_LOG=debug ./scripts/launch-endfield.sh

# Check for collided unwind

grep -i "collided unwind" ~/endfield-debug/*/cxlog.txt

# Verify ntoskrnl patches

grep -i "ntoskrnl" ~/endfield-debug/*/cxlog.txt
```text

## Performance Considerations

### CPU Architecture Impact

**Linux:**
- Native x86_64 execution
- Direct hardware access
- Lower translation overhead

**macOS:**
- x86_64 → arm64 translation via Rosetta 2
- Additional translation layer overhead
- Potential timing discrepancies

### Graphics Pipeline Differences

| Backend | Linux Path | macOS Path |
|---------|------------|------------|
| DX11 | DXVK → Vulkan → MoltenVK | D3DMetal / DXMT |
| DX12 | vkd3d-proton → Vulkan | D3DMetal |
| Vulkan | Native Vulkan | MoltenVK |

## Recommendations

### For Current macOS Users

1. **Focus on Stage 1**: The protector fault is the immediate blocker
2. **Apply int3 spoof**: This is the most likely fix for the `0x6CD268` issue
3. **Prepare for Stage 2**: Once Stage 1 is resolved, apply full dw-proton patch set

### For Cross-Platform Development

1. **Architecture Awareness**: macOS builds must be x86_64 for the int3 hack to compile
2. **Exception Handling**: Test exception-based code paths thoroughly on macOS
3. **Timing Sensitivity**: Validate timing-critical operations under Rosetta 2

## Related Documentation

- [Stage 1 Protector Fault Analysis](12-stage1-protector-fault.md) - Detailed investigation of the macOS-specific failure
- [Working Solution](13-working-solution.md) - The implemented fixes for both stages
- [ACE Anti-Cheat Details](01-ace-anticheat-and-endfield.md) - Anti-cheat architecture
- [dw-proton Patches](02-dwproton-ace-patches.md) - Patch-level details
- [Graphics Performance](graphics-performance.md) - Backend selection and optimization

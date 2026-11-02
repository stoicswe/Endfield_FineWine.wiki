# Spoofing and Detection Engineering Reference

## Overview

This document details the comprehensive anti-cheat detection mechanisms and spoofing techniques implemented in the Endfield_FineWine project. The project addresses the challenge of running Arknights: Endfield on Apple Silicon macOS through CrossOver Wine, which previously failed due to sophisticated anti-cheat systems.

## Key Components

### 1. Anti-Cheat Detection Mechanisms

#### ACE (Anti-Cheat Expert) Detection

The ACE anti-cheat system employs multiple detection layers:

**Kernel-Level Detection:**
- Process enumeration and validation
- System call monitoring
- Driver-level integrity checks
- Memory protection verification

**User-Mode Detection:**
- Stack trace analysis
- Exception handling monitoring
- API call pattern recognition
- Timing-based checks

#### VMProtect/TenProtect Detection

The game uses VMProtect/TenProtect for code obfuscation and anti-tampering:

**Static Analysis:**
- Import table inspection
- Section header analysis
- String obfuscation detection
- Control flow integrity checks

**Dynamic Analysis:**
- Exception handling monitoring
- Memory access pattern analysis
- API call hooking detection
- Runtime integrity verification

### 2. Spoofing Techniques

#### Environment Spoofing

**Windows Version Spoofing:**
```bash

# Set Windows version to bypass ACE checks

winecfg → Windows Version → Windows 11 Pro
```bash

**Wine Export Hiding:**
```bash

# Hide Wine-specific exports from ACE

reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f
```javascript

#### Process and Thread Spoofing

**KiUser*Dispatcher Spoofing:**
- Intercept `GetProcAddress` calls for dispatcher functions
- Return controlled `int3` stubs instead of real addresses
- Prevent ACE from hooking legitimate dispatcher functions

**Thread Context Spoofing:**
- Manipulate thread context structures
- Fake stack traces to avoid detection
- Simulate legitimate Windows thread behavior

### 3. Technical Implementation Details

#### Rosetta 2 Bug Fixes

**Bug 1: Multi-byte NOP Exception Handling**
```c
// In ntdll.so signal_x86_64.c
if (is_multibyte_nop(instruction)) {
    decode_nop_length(instruction);
    advance_rip(instruction_length);
    continue;
}
```text

**Bug 2: Privileged Instruction Classification**
```c
// In segv_handler
if (is_privileged_instr(faulting_opcode)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
} else {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION);
}
```javascript

#### Kernel Module Backports

The project implements 17 kernel function backports in `ntoskrnl.exe`:

**Critical Functions:**
- `KeAcquireGuardedMutex` and related synchronization primitives
- `PsGetProcessSessionId` and process metadata access
- `KeRegisterBugCheckCallback` for error handling
- `MmGetVirtualForPhysical` for memory management
- `ObDereferenceObjectDeferDelete` for object lifecycle management

### 4. Detection Bypass Strategies

#### Timing Attack Mitigation

**QPC-based NtDelayExecution:**
```c
// Replace relative waits with high-resolution QPC
LARGE_INTEGER start, end, freq;
NtQueryPerformanceFrequency(&freq);
NtQueryPerformanceCounter(&start, NULL);
// Busy wait with QPC
while (1) {
    NtQueryPerformanceCounter(&end, NULL);
    if ((end.QuadPart - start.QuadPart) >= target_delay.QuadPart) break;
}
```html

#### Exception Handling Manipulation

**Controlled Exception Delivery:**
```c
// In segv_handler
switch (exception_code) {
    case EXCEPTION_ILLEGAL_INSTRUCTION:
        if (is_privileged_instr(opcode)) {
            deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
        } else {
            // Handle illegal instruction normally
        }
        break;
    // ... other exception cases
}
```json

### 5. Detection Evasion Techniques

#### API Call Spoofing

**Dispatcher Interception:**
```c
// In kernel32.dll module.c
FARPROC spoofed_getprocaddress(LPCSTR name) {
    if (strcmp(name, "KiUserApcDispatcher") == 0 ||
        strcmp(name, "KiUserCallbackDispatcher") == 0) {
        return (FARPROC)&int3_stub;
    }
    return original_getprocaddress(name);
}
```text

#### Memory Protection Spoofing

**DEP Bypass:**
```c
// In EndfieldBase.dll protection
DWORD old_protect;
VirtualProtect(&protector_region, size, PAGE_EXECUTE_READWRITE, &old_protect);
// Allow execution in protected regions
```bash

### 6. Testing and Validation

#### Detection Bypass Testing

**Test Framework:**
```bash

# !/bin/bash

# Test script for spoofing effectiveness

./scripts/test_spoofing.sh {
    "test_name": "ace_detection_bypass",
    "expected_result": "success",
    "validation_method": "process_continues_after_ace_init"
}
```text

**Validation Metrics:**
- Process startup time
- Memory usage patterns
- System call frequency
- Exception handling behavior

#### Compatibility Testing

**CrossOver Integration:**
```bash

# Test spoofing in CrossOver bottle

./scripts/test_crossover_spoofing.sh {
    "bottle_name": "Arknights Endfield",
    "backend": "d3dmetal",
    "graphics": "dxmt",
    "validation": "game_reaches_login_screen"
}
```text

### 7. Advanced Spoofing Techniques

#### Driver-Level Spoofing

**ACE-CORE Driver Compatibility:**
```c
// In ntoskrnl.exe patches
NTSTATUS spoof_ke_bugcheck_ex(ULONG code, ...) {
    // Intercept ACE bug checks
    if (code == ACE_DRIVER_ERROR_CODE) {
        return STATUS_SUCCESS;
    }
    return original_ke_bugcheck_ex(code, ...);
}
```html

#### Memory Layout Manipulation

**Process Address Space Spoofing:**
```c
// Manipulate process environment block
PPEB spoof_peb() {
    PPEB original = NtCurrentTeb()->Peb;
    PPEB spoofed = allocate_fake_peb();
    memcpy(spoofed, original, sizeof(PEB));
    // Modify spoofed fields to appear legitimate
    spoofed->OSMajorVersion = 10;
    spoofed->OSMinorVersion = 0;
    spoofed->ServicePackMajor = 19045;
    return spoofed;
}
```bash

### 8. Troubleshooting Common Issues

#### Detection Failure Diagnosis

**Symptom: ACE Force-Quit**
```bash

# Debug ACE initialization

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh

# Look for: "driver error 13" or "ACE initialization failed"

```bash

**Symptom: Process Crash**
```bash

# Check for exception handling issues

./scripts/debug_spoofing.sh {
    "check": "exception_handling",
    "log_file": "cxlog.txt",
    "pattern": "collided unwind"
}
```bash

#### Spoofing Effectiveness Testing

**Test Suite:**
```bash

# !/bin/bash

# Comprehensive spoofing test

./scripts/test_spoofing_comprehensive.sh {
    "tests": [
        "ace_initialization",
        "vmprotect_bypass",
        "kernel_function_backports",
        "exception_handling",
        "timing_attack_mitigation"
    ],
    "validation": "all_tests_pass"
}
```text

### 9. Future Enhancements

#### Emerging Detection Techniques

**Machine Learning-Based Detection:**
- Behavioral pattern analysis
- Anomaly detection in system calls
- Process tree analysis
- Resource usage monitoring

**Advanced Anti-Tampering:**
- Control flow integrity verification
- Memory integrity checks
- Hardware-based attestation
- Side-channel analysis

#### Counter-Evasion Measures

**Adaptive Spoofing:**
```c
// Dynamic spoofing based on environment
void adaptive_spoofing() {
    if (is_ace_present()) {
        enable_kernel_backports();
    }
    if (is_vmprotect_active()) {
        apply_nop_skipping();
    }
    if (is_timing_sensitive()) {
        enable_qpc_timing();
    }
}
```text

## Conclusion

The spoofing and detection engineering reference provides comprehensive coverage of the techniques used to bypass anti-cheat systems in the Endfield_FineWine project. The implementation combines multiple layers of spoofing, from environment manipulation to kernel-level backports, ensuring compatibility with the game's anti-cheat while maintaining system stability.

The project demonstrates that sophisticated anti-cheat systems can be bypassed through careful analysis of detection mechanisms and targeted spoofing techniques, enabling the game to run on unsupported platforms like macOS through CrossOver Wine.

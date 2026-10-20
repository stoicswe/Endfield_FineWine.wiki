# Spoofing and Detection Engineering Reference

## Overview

This document provides comprehensive technical details about how the Endfield_FineWine project handles anti-cheat detection and spoofing mechanisms to enable Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine.

## Table of Contents

1. [Anti-Cheat Architecture Overview](#anti-cheat-architecture-overview)
2. [Detection Mechanisms](#detection-mechanisms)
3. [Spoofing Techniques](#spoofing-techniques)
4. [Rosetta 2 Compatibility Fixes](#rosetta-2-compatibility-fixes)
5. [Module Replacement Strategy](#module-replacement-strategy)
6. [Graphics Backend Integration](#graphics-backend-integration)
7. [Implementation Details](#implementation-details)
8. [Troubleshooting](#troubleshooting)
9. [References](#references)

## Anti-Cheat Architecture Overview

### ACE (Anti-Cheat Expert) System

The Endfield game employs a sophisticated anti-cheat system consisting of:

```c
// ACE Component Structure
typedef struct _ACE_COMPONENTS {
    HMODULE hACEBase64;        // ACE-Base64.dll (user-mode)
    HMODULE hACEService64;     // ACE-Service64.exe (user-mode)
    HMODULE hACECore;          // ACE-CORE*.sys (kernel driver)
    HMODULE hEndfieldBase;     // EndfieldBase.dll (protector)
} ACE_COMPONENTS;
```text

**Key Characteristics:**
- **Dual-layer protection**: User-mode components + kernel driver
- **Tencent proprietary**: ACE is a rebranded TenProtect system
- **VMProtect integration**: Uses VMProtect/TenProtect for code obfuscation
- **Environment fingerprinting**: Detects Wine/CrossOver environments

### Detection Vectors

The anti-cheat employs multiple detection strategies:

1. **Process Environment Detection**
   ```c
   // NtQueryInformationProcess variants
   PROCESSDEBUGINFO     // Anti-debug check
   PROCESSWOW64INFO    // Architecture detection
   PROCESSEXECUTEFLAGS // DEP state verification
```text

2. **System Call Pattern Analysis**
   ```c
   // ACE kernel driver checks
   KeAcquireGuardedMutex
   PsGetProcessImageFileName
   MmGetVirtualForPhysical
```python

3. **Module Import Verification**
   ```c
   // Checks for expected Windows kernel exports
   ntoskrnl.exe.PsGetProcessSessionId
   ntoskrnl.exe.KeIpiGenericCall
   ntoskrnl.exe.KeTryToAcquireGuardedMutex
```text

## Detection Mechanisms

### 1. Environment Fingerprinting

#### Wine Detection

```c
// Wine-specific exports that ACE checks for
const char* wine_exports[] = {
    "wine_get_version",
    "wine_get_build_id",
    "wine_get_host_version",
    "__wine_enter_vm86",
    "__wine_set_signal_handler"
};

// ACE checks for these via GetProcAddress
BOOL ACE_DetectWine(HMODULE hModule) {
    for (int i = 0; i < sizeof(wine_exports)/sizeof(wine_exports[0]); i++) {
        if (GetProcAddress(hModule, wine_exports[i]) != NULL) {
            return TRUE; // Wine detected
        }
    }
    return FALSE;
}
```text

#### Rosetta 2 Detection

```c
// Rosetta-specific detection mechanisms
BOOL ACE_DetectRosetta(void) {
    // Check CPUID brand string for "VirtualApple"
    char cpuBrand[48];
    GetCPUIDBrand(cpuBrand, sizeof(cpuBrand));
    
    if (strstr(cpuBrand, "VirtualApple") != NULL) {
        return TRUE; // Rosetta detected
    }
    
    // Check AVX/AVX2 support (Rosetta limitations)
    if (!CheckAVXSupport()) {
        return TRUE; // AVX limitations suggest Rosetta
    }
    
    return FALSE;
}
```python

### 2. System Call Pattern Analysis

#### Kernel API Verification

```c
// ACE kernel driver validation checks
typedef struct _ACE_KERNEL_CHECKS {
    const char* function_name;
    BOOL (*check_function)(void);
    const char* description;
} ACE_KERNEL_CHECKS;

ACE_KERNEL_CHECKS ace_kernel_checks[] = {
    {"KeAcquireGuardedMutex", CheckKeAcquireGuardedMutex, "Mutex acquisition tracking"},
    {"PsGetProcessImageFileName", CheckPsGetProcessImageFileName, "Process name verification"},
    {"MmGetVirtualForPhysical", CheckMmGetVirtualForPhysical, "Memory mapping validation"},
    {"KeIpiGenericCall", CheckKeIpiGenericCall, "Inter-processor interrupt handling"},
    {"KeTryToAcquireGuardedMutex", CheckKeTryToAcquireGuardedMutex, "Guarded mutex attempts"}
};
```python

#### Timing Sensitivity Checks

```c
// ACE timing validation
typedef struct _ACE_TIMING_CHECKS {
    LARGE_INTEGER qpcFrequency;
    ULONGLONG expected_wait_time;
    ULONGLONG tolerance;
} ACE_TIMING_CHECKS;

BOOL ACE_ValidateTiming(ACE_TIMING_CHECKS* checks) {
    LARGE_INTEGER current_qpc;
    NtQueryPerformanceCounter(&current_qpc, NULL);
    
    ULONGLONG elapsed = (current_qpc.QuadPart - checks->qpcFrequency.QuadPart) *
                       1000000 / checks->qpcFrequency.LowPart;
    
    return (elapsed >= checks->expected_wait_time - checks->tolerance) &&
           (elapsed <= checks->expected_wait_time + checks->tolerance);
}
```bash

## Spoofing Techniques

### 1. KiUser*Dispatcher Int3 Spoof

#### Original Problem

ACE's TenProtect shell hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debuggers and intercept dispatcher calls.

#### Spoof Implementation

```c

# ifdef __x86_64__

// Original dispatcher addresses (what ACE expects)
typedef VOID (WINAPI *KiUserApcDispatcher_t)(VOID);
typedef VOID (WINAPI *KiUserCallbackDispatcher_t)(VOID);

// Spoofed int3 stubs
VOID WINAPI KiUserApcDispatcher_Spoof(VOID) {
    __asm__("int3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3\nint3

# Spoofing and Detection Engineering Reference

## Overview

This document covers the technical aspects of anti-cheat (ACE) detection mechanisms and the spoofing techniques used to bypass them in the Endfield_FineWine project. This is essential for understanding how Arknights: Endfield runs on Apple Silicon macOS through CrossOver Wine.

## Table of Contents

- [Introduction](#introduction)
- [ACE Anti-Cheat Architecture](#ace-anti-cheat-architecture)
- [Detection Mechanisms](#detection-mechanisms)
  - [Process Inspection](#process-inspection)
  - [Module Verification](#module-verification)
  - [System Call Monitoring](#system-call-monitoring)
- [Spoofing Techniques](#spoofing-techniques)
  - [KiUser*Dispatcher Hooking](#kiuser-dispatcher-hooking)
  - [NtDelayExecution QPC Timing](#ntdelayexecution-qpc-timing)
  - [Rosetta 2 Signal Handling Fixes](#rosetta-2-signal-handling-fixes)
- [Technical Implementation](#technical-implementation)
  - [Code Examples](#code-examples)
  - [Patch Application](#patch-application)
  - [Testing and Validation](#testing-and-validation)
- [Advanced Topics](#advanced-topics)
  - [ACE-CORE Regression](#ace-core-regression)
  - [Module Identity Verification](#module-identity-verification)
  - [Cross-Process Communication](#cross-process-communication)
- [Troubleshooting](#troubleshooting)
- [References](#references)

## Introduction

The Endfield_FineWine project enables Arknights: Endfield to run on Apple Silicon macOS by bypassing the game's anti-cheat system (ACE - Anti-Cheat Expert). This requires sophisticated spoofing techniques to make Wine appear as a legitimate Windows environment to the anti-cheat system.

### Key Concepts

- **ACE (Anti-Cheat Expert)**: Tencent's anti-cheat system that monitors processes, modules, and system calls
- **Spoofing**: Making Wine appear as a legitimate Windows environment
- **Detection**: ACE's mechanisms for identifying non-Windows environments or tampering
- **Compatibility**: Maintaining functionality while bypassing anti-cheat checks

## ACE Anti-Cheat Architecture

### ACE Components

ACE consists of several layers that work together to prevent cheating:

```c
// ACE Component Structure
typedef struct _ACE_COMPONENTS {
    ACE_USER_MODE ace_user_mode;      // User-mode anti-cheat
    ACE_KERNEL_MODE ace_kernel_mode;  // Kernel driver
    ACE_PROTECTION ace_protection;    // Protection mechanisms
} ACE_COMPONENTS;
```python

### User-Mode Components

- **ACE-Base64.dll**: Core anti-cheat logic
- **ACE-Service64.exe**: Service management
- **ACE-Setup64.exe**: Installation and configuration
- **ACE-CORE*.sys**: Kernel driver (newer versions)

### Kernel-Mode Components

The kernel driver provides:
- Process monitoring
- Module verification
- System call interception
- Anti-debugging capabilities

## Detection Mechanisms

### Process Inspection

ACE inspects processes for suspicious characteristics:

```c
// Example: Process inspection logic
BOOL IsProcessLegitimate(PEPROCESS_OBJECT Process) {
    // Check process image
    if (Process->ImageFileName contains "wine") return FALSE;
    
    // Check parent process
    if (Process->ParentProcess->ImageFileName contains "explorer") return TRUE;
    
    // Check command line arguments
    if (Process->CommandLine contains "--cx-app") return FALSE;
    
    return TRUE;
}
```bash

### Module Verification

ACE verifies loaded modules against a whitelist:

```c
// Module verification example
BOOL VerifyModule(PVOID BaseAddress, PUNICODE_STRING ModuleName) {
    // Check if module is in ACE's whitelist
    if (IsInACEWhitelist(ModuleName)) {
        return TRUE;
    }
    
    // Check for known Wine modules
    if (IsWineModule(ModuleName)) {
        return FALSE;
    }
    
    return TRUE;
}
```text

### System Call Monitoring

ACE monitors critical system calls:

```c
// System call monitoring
VOID MonitorSystemCalls(VOID) {
    // Hook NtQueryInformationProcess
    HookSystemCall(NtQueryInformationProcess, ProcessDebugInfoHook);
    
    // Hook NtQuerySystemInformation
    HookSystemCall(NtQuerySystemInformation, SystemInfoHook);
    
    // Hook NtDeviceIoControlFile
    HookSystemCall(NtDeviceIoControlFile, DeviceIoControlHook);
}
```text

## Spoofing Techniques

### KiUser*Dispatcher Hooking

ACE hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debuggers:

```c
// KiUser*Dispatcher spoofing implementation

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

static BOOL needs_int3_hack(void) {
    const WCHAR *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    WCHAR env[8];
    
    // Check if process is Endfield.exe or EM-Win64-Shipping.exe
    if ((!wcsicmp(name, L"Endfield.exe")) ||
        (!wcsicmp(name, L"EM-Win64-Shipping.exe"))) {
        return TRUE;
    }
    
    // Check environment variable override
    if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env))) {
        if (_wtoi(env) == 1) return TRUE;
    }
    
    return FALSE;
}

# endif

// GetProcAddress hook
FARPROC GetProcAddressHook(LPCSTR dllName, LPCSTR procName) {
    if (needs_int3_hack() &&
        (!strcmp(procName, "KiUserApcDispatcher") ||
         !strcmp(procName, "KiUserCallbackDispatcher"))) {
        return (FARPROC)&int3_stub;
    }
    
    return OriginalGetProcAddress(dllName, procName);
}

# endif

```html

### NtDelayExecution QPC Timing

ACE performs timing checks that require precise wait handling:

```c
// NtDelayExecution QPC timing implementation
NTSTATUS NtDelayExecutionSpoof(PLARGE_INTEGER DelayInterval) {
    if (DelayInterval->QuadPart < 0) {
        // Relative wait - use QPC for high-resolution timing
        LARGE_INTEGER now;
        LARGE_INTEGER target;
        
        NtQueryPerformanceCounter(&now, NULL);
        target.QuadPart = now.QuadPart + (-DelayInterval->QuadPart);
        
        while (TRUE) {
            LARGE_INTEGER current;
            NtQueryPerformanceCounter(&current, NULL);
            
            if (current.QuadPart >= target.QuadPart) {
                break;
            }
            
            // Yield CPU to prevent excessive usage
            NtYieldExecution();
        }
        
        return STATUS_SUCCESS;
    }
    
    // Absolute wait - use original implementation
    return OriginalNtDelayExecution(DelayInterval);
}
```text

### Rosetta 2 Signal Handling Fixes

Two critical Rosetta 2 bugs that affect ACE:

#### Bug 1: Multi-byte NOP Faults

```c
// Handle multi-byte NOP instructions (0F 1F) that Rosetta faults on
NTSTATUS HandleRosettaNopFault(CONTEXT *context) {
    UINT8 opcode1 = *(UINT8*)context->Rip;
    UINT8 opcode2 = *(UINT8*)(context->Rip + 1);
    
    if (opcode1 == 0x0F && opcode2 == 0x1F) {
        // Decode multi-byte NOP length
        UINT32 nopLength = DecodeMultiByteNop(context->Rip);
        context->Rip += nopLength;
        return STATUS_SUCCESS;
    }
    
    return STATUS_NOT_IMPLEMENTED;
}
```html

#### Bug 2: Privileged Instruction Classification

```c
// Fix privileged instruction classification for mov cr3
EXCEPTION_DISPOSITION HandleRosettaPrivilegedInstruction(CONTEXT *context) {
    UINT8 *instruction = (UINT8*)context->Rip;
    UINT32 instructionLength = GetInstructionLength(instruction);
    
    if (IsPrivilegedInstruction(instruction, instructionLength)) {
        // Deliver EXCEPTION_PRIV_INSTRUCTION instead of EXCEPTION_ILLEGAL_INSTRUCTION
        return DeliverException(EXCEPTION_PRIV_INSTRUCTION, context);
    }
    
    return EXCEPTION_CONTINUE_SEARCH;
}
```text

## Technical Implementation

### Code Examples

#### Complete Spoofing Implementation

```c
// Complete spoofing implementation for Endfield

# include <windows.h>

# include <winternl.h>

// Global variables for spoofing state
static BOOL g_int3_hack_enabled = FALSE;
static BOOL g_qpc_timing_enabled = FALSE;
static BOOL g_rosetta_fixes_enabled = FALSE;

// Initialize all spoofing components
BOOL InitializeSpoofing(VOID) {
    // Enable KiUser*Dispatcher spoofing
    if (!InitializeInt3Hack()) {
        return FALSE;
    }
    
    // Enable NtDelayExecution QPC timing
    if (!InitializeQPCTiming()) {
        return FALSE;
    }
    
    // Enable Rosetta 2 fixes
    if (!InitializeRosettaFixes()) {
        return FALSE;
    }
    
    return TRUE;
}

// KiUser*Dispatcher spoofing initialization
BOOL InitializeInt3Hack(VOID) {

# ifdef __x86_64__

    // Register GetProcAddress hook
    if (!HookGetProcAddress(GetProcAddressHook)) {
        return FALSE;
    }
    
    g_int3_hack_enabled = TRUE;
    return TRUE;

# else

    return TRUE; // Not needed on non-x86_64 platforms

# endif

}

// NtDelayExecution QPC timing initialization
BOOL InitializeQPCTiming(VOID) {
    // Replace NtDelayExecution with QPC version
    if (!HookNtDelayExecution(NtDelayExecutionSpoof)) {
        return FALSE;
    }
    
    g_qpc_timing_enabled = TRUE;
    return TRUE;
}

// Rosetta 2 fixes initialization
BOOL InitializeRosettaFixes(VOID) {

# ifdef __x86_64__

    // Install signal handler for multi-byte NOPs
    if (!InstallSignalHandler(HandleRosettaNopFault)) {
        return FALSE;
    }
    
    // Install privileged instruction handler
    if (!InstallPrivilegedInstructionHandler(HandleRosettaPrivilegedInstruction)) {
        return FALSE;
    }
    
    g_rosetta_fixes_enabled = TRUE;
    return TRUE;

# else

    return TRUE; // Not needed on non-x86_64 platforms

# endif

}
```bash

### Patch Application

#### Applying Patches to CrossOver Wine

```bash

# !/bin/bash

# Apply spoofing patches to CrossOver Wine

# Build patched Wine

./scripts/build-wine.sh all

# Apply stage 1 patches (Rosetta fixes)

git apply patches/stage1-macos/

# Apply stage 2 patches (dw-proton)

git apply patches/stage2-dwproton/

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

echo "Spoofing patches applied successfully!"
```javascript

### Testing and Validation

#### Test Suite for Spoofing

```c
// Test suite for spoofing functionality

# include <windows.h>

# include <stdio.h>

void TestInt3Hack(VOID) {

# ifdef __x86_64__

    printf("Testing KiUser*Dispatcher spoofing...\n");
    
    // Test that GetProcAddress returns int3 stub for Endfield.exe
    FARPROC dispatcher = GetProcAddress("ntdll.dll", "KiUserApcDispatcher");
    if (dispatcher == (FARPROC)&int3_stub) {
        printf("✓ KiUserApcDispatcher spoofing works\n");
    } else {
        printf("✗ KiUserApcDispatcher spoofing failed\n");
    }
    
    FARPROC callback = GetProcAddress("ntdll.dll", "KiUserCallbackDispatcher");
    if (callback == (FARPROC)&int3_stub) {
        printf("✓ KiUserCallbackDispatcher spoofing works\n");
    } else {
        printf("✗ KiUserCallbackDispatcher spoofing failed\n");
    }

# endif

}

void TestQPCTiming(VOID) {
    printf("Testing NtDelayExecution QPC timing...\n");
    
    LARGE_INTEGER start, end, freq;
    NtQueryPerformanceFrequency(&freq);
    NtQueryPerformanceCounter(&start);
    
    // Test relative wait
    LARGE_INTEGER delay;
    delay.QuadPart = -freq.QuadPart / 100; // 10ms
    
    NtDelayExecutionSpoof(&delay);
    
    NtQueryPerformanceCounter(&end);
    
    LONGLONG elapsed = end.QuadPart - start.QuadPart;
    LONGLONG expected = freq.QuadPart / 100;
    
    if (abs(elapsed - expected) < freq.QuadPart / 200) {
        printf("✓ NtDelayExecution QPC timing works (error: %lld ticks)\n", abs(elapsed - expected));
    } else {
        printf("✗ NtDelayExecution QPC timing failed (expected: %lld, got: %lld)\n", expected, elapsed);
    }
}

void TestRosettaFixes(VOID) {

# ifdef __x86_64__

    printf("Testing Rosetta 2 fixes...\n");
    
    // Test multi-byte NOP handling
    CONTEXT context;
    memset(&context, 0, sizeof(CONTEXT));
    context.Rip = (ULONG64)MultiByteNopInstruction;
    
    NTSTATUS status = HandleRosettaNopFault(&context);
    if (status == STATUS_SUCCESS) {
        printf("✓ Multi-byte NOP handling works\n");
    } else {
        printf("✗ Multi-byte NOP handling failed\n");
    }
    
    // Test privileged instruction classification
    EXCEPTION_DISPOSITION disposition = HandleRosettaPrivilegedInstruction(&context);
    if (disposition == EXCEPTION_CONTINUE_SEARCH) {
        printf("✓ Privileged instruction classification works\n");
    } else {
        printf("✗ Privileged instruction classification failed\n");
    }

# endif

}

int main(VOID) {
    printf("Running spoofing tests...\n\n");
    
    TestInt3Hack();
    printf("\n");
    
    TestQPCTiming();
    printf("\n");
    
    TestRosettaFixes();
    printf("\n");
    
    printf("All tests completed!\n");
    return 0;
}
```text

## Advanced Topics

### ACE-CORE Regression

The newer ACE-CORE driver introduced additional challenges:

```c
// ACE-CORE regression handling
typedef struct _ACE_CORE_CHECKS {
    BOOLEAN check_driver_init_return_address;
    BOOLEAN check_lsass_process;
    BOOLEAN check_kernel_image_integrity;
    BOOLEAN check_system_table_access;
} ACE_CORE_CHECKS;

VOID HandleACECoreRegression(VOID) {
    // Check DriverInit return address bits
    if (ACE_CORE_CHECKS.check_driver_init_return_address) {
        SpoofDriverInitReturnAddress();
    }
    
    // Ensure lsass.exe exists
    if (ACE_CORE_CHECKS.check_lsass_process) {
        EnsureLsassProcess();
    }
    
    // Verify kernel image integrity
    if (ACE_CORE_CHECKS.check_kernel_image_integrity) {
        SpoofKernelImage();
    }
    
    // Handle system table access
    if (ACE_CORE_CHECKS.check_system_table_access) {
        SpoofSystemTableAccess();
    }
}
```python

### Module Identity Verification

```c
// Module identity verification for backend chaining
typedef struct _MODULE_IDENTITY {
    UINT64 image_base;
    UINT32 image_size;
    UINT32 checksum;
    FILETIME timestamp;
    WCHAR file_path[MAX_PATH];
} MODULE_IDENTITY;

BOOL VerifyModuleIdentity(PVOID module_base, LPCWSTR module_path) {
    MODULE_IDENTITY identity;
    
    // Get module information
    if (!GetModuleInformation(GetCurrentProcess(), module_base, &identity, sizeof(MODULE_IDENTITY))) {
        return FALSE;
    }
    
    // Verify file hash
    if (!VerifyFileHash(module_path, identity.checksum)) {
        return FALSE;
    }
    
    // Verify timestamp
    if (!VerifyFileTimestamp(module_path, identity.timestamp)) {
        return FALSE;
    }
    
    return TRUE;
}
```python

### Cross-Process Communication

```c
// Cross-process communication for ACE notifications
typedef struct _ACE_NOTIFICATION {
    ACE_NOTIFICATION_TYPE type;
    HANDLE process_handle;
    PVOID buffer;
    SIZE_T buffer_size;
} ACE_NOTIFICATION;

VOID SendAceNotification(ACE_NOTIFICATION *notification) {
    // Send notification to ACE driver
    NTSTATUS status = NtDeviceIoControlFile(
        notification->process_handle,
        NULL,
        NULL,
        NULL,
        NULL,
        IOCTL_ACE_SEND_NOTIFICATION,
        notification->buffer,
        notification->buffer_size,
        NULL,
        NULL
    );
    
    if (!NT_SUCCESS(status)) {
        // Handle error
    }
}
```text

## Troubleshooting

### Common Issues and Solutions

#### Issue: KiUser*Dispatcher Spoofing Not Working

**Symptoms:**
- ACE still detects Wine environment
- GetProcAddress returns real dispatcher addresses

**Solution:**
```bash

# Check if int3 hack is enabled

grep -r "PROTON_ENABLE_INT3_HACK" ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Enable int3 hack if not present

echo "PROTON_ENABLE_INT3_HACK=1" >> ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```html

#### Issue: NtDelayExecution Timing Inaccurate

**Symptoms:**
- ACE timing checks fail
- Game crashes with timing-related errors

**Solution:**
```c
// Verify QPC timing implementation
LARGE_INTEGER start, end, freq;
NtQueryPerformanceFrequency(&freq);
NtQueryPerformanceCounter(&start);

// Test with various delay values
for (int delay_ms = 1; delay_ms <= 1000; delay_ms += 100) {
    LARGE_INTEGER delay;
    delay.QuadPart = -(freq.QuadPart * delay_ms) / 1000;
    
    LARGE_INTEGER before, after;
    NtQueryPerformanceCounter(&before);
    NtDelayExecutionSpoof(&delay);
    NtQueryPerformance

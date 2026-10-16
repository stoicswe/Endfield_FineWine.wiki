# Spoofing and Detection — Engineering Reference

## Overview

This document covers the technical aspects of anti-cheat systems in Arknights: Endfield, focusing on detection mechanisms, spoofing techniques, and the engineering solutions developed to bypass these protections. The content is organized to provide comprehensive coverage for developers and researchers interested in compatibility work and anti-cheat bypass techniques.

## Table of Contents

- [Anti-Cheat Systems in Endfield](#anti-cheat-systems-in-endfield)
- [ACE (Anti-Cheat Expert) Architecture](#ace-anti-cheat-expert-architecture)
- [VMProtect/TenProtect Protector Layer](#vmprotecttenprotect-protector-layer)
- [Detection Mechanisms](#detection-mechanisms)
  - [Process Environment Detection](#process-environment-detection)
  - [API Call Pattern Analysis](#api-call-pattern-analysis)
  - [Memory Signature Detection](#memory-signature-detection)
  - [System Call Monitoring](#system-call-monitoring)
- [Spoofing Techniques](#spoofing-techniques)
  - [Dispatcher Hook Spoofing](#dispatcher-hook-spoofing)
  - [NtDelayExecution QPC Timing](#ntdelayexecution-qpc-timing)
  - [Rosetta 2 Signal Handling Fixes](#rosetta-2-signal-handling-fixes)
  - [Kernel API Emulation](#kernel-api-emulation)
- [Implementation Details](#implementation-details)
  - [Code Structure](#code-structure)
  - [Patch Application](#patch-application)
  - [Testing and Verification](#testing-and-verification)
- [Advanced Topics](#advanced-topics)
  - [ACE-CORE Regression](#ace-core-regression)
  - [Cross-Process Notification Handling](#cross-process-notification-handling)
  - [Device IRP Path Analysis](#device-irp-path-analysis)
- [Troubleshooting](#troubleshooting)
- [References](#references)

## Anti-Cheat Systems in Endfield

Arknights: Endfield employs a multi-layered anti-cheat system designed to detect and prevent cheating, modding, and unauthorized modifications. The system combines user-mode and kernel-mode components to provide comprehensive protection.

### Key Components

1. **ACE (Anti-Cheat Expert)** - User-mode anti-cheat system
2. **ACE-BASE.sys** - Kernel driver for low-level monitoring
3. **VMProtect/TenProtect** - Code obfuscation and protection layer
4. **Dispatcher Hooks** - Process/thread monitoring
5. **Timing Checks** - Anti-tampering mechanisms

## ACE (Anti-Cheat Expert) Architecture

### ACE System Overview

The ACE anti-cheat system in Endfield consists of several key components:

```python

# ACE process tree (observed under Wine)

ACE-Service64.exe      # Main ACE service
ACE-Setup64.exe        # ACE installer/updater
ACE-Base64.dll         # ACE core library
ACE-CORE*.sys          # Kernel driver (newer versions)
```text

### ACE Detection Methods

ACE employs multiple detection strategies:

1. **Process Environment Detection**
  - Checks for Wine-specific exports
  - Verifies system information consistency
  - Monitors process creation patterns

2. **API Call Pattern Analysis**
  - Tracks unusual API usage patterns
  - Monitors for anti-debugging calls
  - Analyzes memory access patterns

3. **Memory Signature Detection**
  - Scans for known Wine artifacts
  - Verifies module integrity
  - Checks for suspicious memory regions

### ACE Detection Code Example

```c
// ACE environment detection example
typedef struct _ACE_DETECTION {
    BOOL wine_exports_detected;
    BOOL system_info_anomaly;
    BOOL api_pattern_suspicious;
    DWORD wine_version;
    LPCSTR cpu_vendor;
} ACE_DETECTION, *PACE_DETECTION;

// Detection function
ACE_DETECTION ace_detect_environment() {
    ACE_DETECTION detection = {0};
    
    // Check for Wine exports
    detection.wine_exports_detected = check_wine_exports();
    
    // Verify system information
    detection.system_info_anomaly = verify_system_info();
    
    // Analyze API patterns
    detection.api_pattern_suspicious = analyze_api_patterns();
    
    // Get Wine version
    detection.wine_version = get_wine_version();
    
    // Get CPU vendor (Rosetta detection)
    detection.cpu_vendor = get_cpu_vendor();
    
    return detection;
}
```text

## VMProtect/TenProtect Protector Layer

### Protector Architecture

The VMProtect/TenProtect layer in Endfield provides:

1. **Code Obfuscation** - VMProtect virtualization
2. **Anti-Debugging** - Multiple anti-debug techniques
3. **Integrity Checks** - Code integrity verification
4. **Environment Detection** - System fingerprinting

### Protector Detection

```c
// VMProtect detection example
typedef struct _VMPROTECT_INFO {
    DWORD vmprotect_version;
    DWORD protector_base;
    DWORD vm_entry_point;
    DWORD obfuscated_functions_count;
    BYTE signature[64];
} VMPROTECT_INFO, *PVMPROTECT_INFO;

// Detection function
VMPROTECT_INFO detect_vmprotect() {
    VMPROTECT_INFO info = {0};
    
    // Find VMProtect module
    info.protector_base = find_vmprotect_module();
    if (info.protector_base == 0) return info;
    
    // Get VMProtect version
    info.vmprotect_version = get_vmprotect_version(info.protector_base);
    
    // Count obfuscated functions
    info.obfuscated_functions_count = count_obfuscated_functions(info.protector_base);
    
    // Generate signature
    generate_vmprotect_signature(info.protector_base, info.signature);
    
    return info;
}
```html

### Protector Exception Handling

The VMProtect layer uses exception-based control flow:

```c
// Protector exception handling
void handle_protector_exception(EXCEPTION_POINTERS* ep) {
    DWORD exception_code = ep->ExceptionRecord->ExceptionCode;
    DWORD exception_address = (DWORD)ep->ExceptionRecord->ExceptionAddress;
    
    switch (exception_code) {
        case EXCEPTION_ACCESS_VIOLATION:
            // Handle access violation (execute fault)
            if (is_execute_fault(ep)) {
                handle_execute_fault(ep);
            }
            break;
            
        case EXCEPTION_ILLEGAL_INSTRUCTION:
            // Handle illegal instruction
            handle_illegal_instruction(ep);
            break;
            
        case EXCEPTION_PRIV_INSTRUCTION:
            // Handle privileged instruction
            handle_privileged_instruction(ep);
            break;
    }
}

// Execute fault handler (Rosetta 2 specific)
void handle_execute_fault(EXCEPTION_POINTERS* ep) {
    DWORD fault_address = (DWORD)ep->ExceptionRecord->ExceptionAddress;
    
    // Check for Rosetta 2 NOP fault
    if (is_rosetta_nop_fault(fault_address)) {
        skip_rosetta_nop(fault_address);
        return;
    }
    
    // Check for privileged instruction fault
    if (is_privileged_instruction_fault(fault_address)) {
        deliver_privileged_instruction_exception(ep);
        return;
    }
    
    // Default handling
    default_exception_handler(ep);
}
```text

## Detection Mechanisms

### Process Environment Detection

ACE and VMProtect perform comprehensive environment detection:

```c
// Process environment detection
typedef struct _PROCESS_ENV_INFO {
    BOOL is_wine;
    BOOL is_rosetta;
    BOOL is_vm;
    DWORD wine_version;
    LPCSTR cpu_vendor;
    DWORD process_count;
    DWORD thread_count;
    LPCSTR module_paths[64];
    DWORD module_count;
} PROCESS_ENV_INFO, *PPROCESS_ENV_INFO;

// Detection implementation
PROCESS_ENV_INFO detect_process_environment() {
    PROCESS_ENV_INFO env = {0};
    
    // Check for Wine
    env.is_wine = check_wine_presence();
    env.wine_version = get_wine_version();
    
    // Check for Rosetta
    env.is_rosetta = check_rosetta_presence();
    env.cpu_vendor = get_cpu_vendor();
    
    // Check for VMProtect
    env.is_vm = check_vmprotect_presence();
    
    // Get process/thread counts
    env.process_count = get_process_count();
    env.thread_count = get_thread_count();
    
    // Enumerate loaded modules
    env.module_count = enumerate_loaded_modules(env.module_paths);
    
    return env;
}
```python

### API Call Pattern Analysis

ACE monitors API call patterns for anomalies:

```c
// API call pattern analyzer
typedef struct _API_PATTERN {
    DWORD call_count;
    LPCSTR api_name;
    DWORD call_frequency;
    DWORD average_interval;
    DWORD peak_frequency;
} API_PATTERN, *PAPI_PATTERN;

// Pattern analysis
API_PATTERN analyze_api_pattern(LPCSTR api_name, DWORD call_count) {
    API_PATTERN pattern = {0};
    
    pattern.api_name = api_name;
    pattern.call_count = call_count;
    pattern.call_frequency = calculate_call_frequency(api_name);
    pattern.average_interval = calculate_average_interval(api_name);
    pattern.peak_frequency = calculate_peak_frequency(api_name);
    
    return pattern;
}

// Suspicious pattern detection
BOOL is_suspicious_pattern(API_PATTERN pattern) {
    // Check for unusual frequency
    if (pattern.call_frequency > THRESHOLD_FREQUENCY) {
        return TRUE;
    }
    
    // Check for irregular intervals
    if (pattern.average_interval < MIN_INTERVAL) {
        return TRUE;
    }
    
    // Check for peak patterns
    if (pattern.peak_frequency > PEAK_THRESHOLD) {
        return TRUE;
    }
    
    return FALSE;
}
```python

### Memory Signature Detection

ACE scans memory for known signatures:

```c
// Memory signature scanner
typedef struct _MEMORY_SIGNATURE {
    BYTE signature[32];
    DWORD signature_length;
    DWORD scan_start;
    DWORD scan_end;
    DWORD found_address;
    BOOL is_valid;
} MEMORY_SIGNATURE, *PMEMORY_SIGNATURE;

// Signature scanning
MEMORY_SIGNATURE scan_memory_for_signature(BYTE* signature, DWORD length) {
    MEMORY_SIGNATURE result = {0};
    
    result.signature_length = length;
    memcpy(result.signature, signature, length);
    
    // Scan process memory
    result.scan_start = get_process_memory_start();
    result.scan_end = get_process_memory_end();
    
    // Perform scan
    result.found_address = scan_memory(
        result.scan_start,
        result.scan_end,
        signature,
        length
    );
    
    result.is_valid = (result.found_address != 0);
    
    return result;
}
```python

### System Call Monitoring

ACE monitors system calls for anti-cheat evasion attempts:

```c
// System call monitor
typedef struct _SYSTEM_CALL_MONITOR {
    DWORD call_count;
    LPCSTR call_name;
    DWORD call_parameters[4];
    DWORD call_timestamp;
    DWORD thread_id;
} SYSTEM_CALL_MONITOR, *PSYSTEM_CALL_MONITOR;

// System call monitoring
void monitor_system_call(LPCSTR call_name, DWORD param1, DWORD param2, DWORD param3, DWORD param4) {
    SYSTEM_CALL_MONITOR monitor = {0};
    
    monitor.call_count++;
    monitor.call_name = call_name;
    monitor.call_parameters[0] = param1;
    monitor.call_parameters[1] = param2;
    monitor.call_parameters[2] = param3;
    monitor.call_parameters[3] = param4;
    monitor.call_timestamp = get_timestamp();
    monitor.thread_id = get_current_thread_id();
    
    // Store monitor data
    store_system_call_monitor(&monitor);
    
    // Check for suspicious patterns
    if (is_suspicious_system_call(&monitor)) {
        handle_suspicious_system_call(&monitor);
    }
}
```text

## Spoofing Techniques

### Dispatcher Hook Spoofing

The int3 dispatcher hook spoofing technique intercepts ACE's dispatcher hooks:

```c
// Dispatcher hook spoofing
typedef struct _DISPATCHER_HOOK {
    LPCSTR hook_name;
    DWORD hook_address;
    DWORD original_address;
    DWORD stub_address;
    BOOL is_hooked;
} DISPATCHER_HOOK, *PDISPATCHER_HOOK;

// Dispatcher hook spoofing implementation
DISPATCHER_HOOK spoof_dispatcher_hook(LPCSTR hook_name) {
    DISPATCHER_HOOK hook = {0};
    
    hook.hook_name = hook_name;
    hook.hook_address = get_dispatcher_hook_address(hook_name);
    
    if (hook.hook_address == 0) {
        return hook;
    }
    
    // Create int3 stub
    hook.stub_address = create_int3_stub();
    
    // Replace original dispatcher
    hook.original_address = hook.hook_address;
    hook.hook_address = hook.stub_address;
    hook.is_hooked = TRUE;
    
    return hook;
}

// Int3 stub implementation
DWORD create_int3_stub() {
    // Allocate executable memory
    DWORD stub_address = VirtualAlloc(NULL, STUB_SIZE,
                                     MEM_COMMIT | MEM_RESERVE,
                                     PAGE_EXECUTE_READWRITE);
    
    if (stub_address == 0) {
        return 0;
    }
    
    // Create int3 instructions
    BYTE stub[STUB_SIZE] = {0xCC, 0xCC, 0xCC, 0xCC, 0xCC, 0x90};
    
    // Write stub to memory
    DWORD bytes_written;
    WriteProcessMemory(GetCurrentProcess(),
                      (LPVOID)stub_address,
                      stub,
                      STUB_SIZE,
                      &bytes_written);
    
    // Make memory executable
    DWORD old_protect;
    VirtualProtect((LPVOID)stub_address, STUB_SIZE,
                  PAGE_EXECUTE_READ, &old_protect);
    
    return stub_address;
}
```python

### NtDelayExecution QPC Timing

The NtDelayExecution QPC timing technique bypasses ACE timing checks:

```c
// NtDelayExecution QPC timing
typedef struct _QPC_TIMING {
    LARGE_INTEGER qpc_frequency;
    LARGE_INTEGER qpc_start;
    LARGE_INTEGER qpc_target;
    DWORD wait_time;
    BOOL is_using_qpc;
} QPC_TIMING, *PQPC_TIMING;

// QPC timing implementation
QPC_TIMING setup_qpc_timing(DWORD milliseconds) {
    QPC_TIMING timing = {0};
    
    // Get QPC frequency
    QueryPerformanceFrequency(&timing.qpc_frequency);
    
    // Get current QPC
    QueryPerformanceCounter(&timing.qpc_start);
    
    // Calculate target QPC
    timing.qpc_target.QuadPart = timing.qpc_start.QuadPart +
                                 (ULONGLONG)milliseconds *
                                 timing.qpc_frequency.QuadPart / 1000;
    
    // Convert to wait time
    timing.wait_time = milliseconds;
    timing.is_using_qpc = TRUE;
    
    return timing;
}

// QPC wait implementation
VOID wait_with_qpc(QPC_TIMING* timing) {
    if (!timing->is_using_qpc) {
        return;
    }
    
    LARGE_INTEGER current_qpc;
    QueryPerformanceCounter(&current_qpc);
    
    while (current_qpc.QuadPart < timing->qpc_target.QuadPart) {
        // Yield to other threads
        YieldProcessor(0);
        
        // Check QPC again
        QueryPerformanceCounter(&current_qpc);
    }
}
```python

### Rosetta 2 Signal Handling Fixes

Rosetta 2 signal handling fixes address multi-byte NOP and privileged instruction issues:

```c
// Rosetta 2 signal handling fixes
typedef struct _ROSETTA_FIXES {
    BOOL nop_skip_enabled;
    BOOL privileged_instruction_fix;
    DWORD exception_handling_count;
} ROSETTA_FIXES, *PROSETTA_FIXES;

// Rosetta fixes implementation
ROSETTA_FIXES apply_rosetta_fixes() {
    ROSETTA_FIXES fixes = {0};
    
    // Enable NOP skip
    fixes.nop_skip_enabled = enable_nop_skip();
    
    // Enable privileged instruction fix
    fixes.privileged_instruction_fix = enable_privileged_instruction_fix();
    
    fixes.exception_handling_count = 0;
    
    return fixes;
}

// NOP skip implementation
BOOL enable_nop_skip() {
    // Patch signal_x86_64.c to handle 0F 1F multi-byte NOPs
    // This prevents Rosetta 2 from raising illegal instruction faults
    // on valid NOP instructions
    
    // Implementation details would be in the actual patch
    return TRUE;
}

// Privileged instruction fix implementation
BOOL enable_privileged_instruction_fix() {
    // Patch segv_handler to properly classify privileged instructions
    // This ensures mov cr3 instructions are handled correctly
    
    // Implementation details would be in the actual patch
    return TRUE;
}
```python

### Kernel API Emulation

Kernel API emulation provides missing ntoskrnl exports:

```c
// Kernel API emulation
typedef struct _KERNEL_API_EMULATION {
    BOOL guarded_mutex_enabled;
    BOOL process_session_id_enabled;
    BOOL process_image_name_enabled;
    BOOL primary_token_enabled;
    BOOL bug_check_callback_enabled;
    BOOL physical_memory_ranges_enabled;
    BOOL context_thread_enabled;
    BOOL processor_number_enabled;
    BOOL ipi_generic_call_enabled;
    BOOL group_affinity_enabled;
} KERNEL_API_EMULATION, *PKERNEL_API_EMULATION;

// Kernel API emulation implementation
KERNEL_API_EMULATION setup_kernel_api_emulation() {
    KERNEL_API_EMULATION emulation = {0};
    
    // Enable guarded mutex APIs
    emulation.guarded_mutex_enabled = setup_guarded_mutex_apis();
    
    // Enable process information APIs
    emulation.process_session_id_enabled = setup_process_session_id_api();
    emulation.process_image_name_enabled = setup_process_image_name_api();
    
    // Enable security APIs
    emulation.primary_token_enabled = setup_primary_token_api();
    
    // Enable bug check APIs
    emulation.bug_check_callback_enabled = setup_bug_check_callback_api();
    
    // Enable memory APIs
    emulation.physical_memory_ranges_enabled = setup_physical_memory_ranges_api();
    
    // Enable thread APIs
    emulation.context_thread_enabled = setup_context_thread_api();
    
    // Enable processor APIs
    emulation.processor_number_enabled = setup_processor_number_api();
    emulation.ipi_generic_call_enabled = setup_ipi_generic_call_api();
    emulation.group_affinity_enabled = setup_group_affinity_api();
    
    return emulation;
}
```json

## Implementation Details

### Code Structure

The spoofing and detection implementation

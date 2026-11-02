# Spoofing and Detection — Engineering Reference

## Overview

This document covers the technical aspects of anti-cheat (AC) detection and spoofing techniques used in Arknights: Endfield compatibility work on Apple Silicon. It provides comprehensive coverage of detection mechanisms, spoofing strategies, and technical implementation details for bypassing anti-cheat systems while maintaining compatibility with CrossOver Wine.

## Table of Contents

- [Introduction](#introduction)
- [Anti-Cheat Systems Overview](#anti-cheat-systems-overview)
  - [ACE (Anti-Cheat Expert)](#ace-anti-cheat-expert)
  - [VMProtect/TenProtect](#vmprotector-tenprotect)
  - [Graphics Anti-Cheat](#graphics-anti-cheat)
- [Detection Mechanisms](#detection-mechanisms)
  - [Process Inspection](#process-inspection)
  - [Memory Scanning](#memory-scanning)
  - [API Hooking](#api-hooking)
  - [Timing Checks](#timing-checks)
  - [Graphics API Detection](#graphics-api-detection)
- [Spoofing Techniques](#spoofing-techniques)
  - [Process Spoofing](#process-spoofing)
  - [Module Spoofing](#module-spoofing)
  - [System Information Spoofing](#system-information-spoofing)
  - [Graphics Backend Spoofing](#graphics-backend-spoofing)
- [Technical Implementation](#technical-implementation)
  - [Wine Integration](#wine-integration)
  - [Rosetta 2 Compatibility](#rosetta-2-compatibility)
  - [Graphics Translation](#graphics-translation)
- [Detection Tools and Methods](#detection-tools-and-methods)
  - [System Monitoring](#system-monitoring)
  - [Debug Logging](#debug-logging)
  - [Network Analysis](#network-analysis)
- [Troubleshooting](#troubleshooting)
  - [Common Detection Failures](#common-detection-failures)
  - [False Positives](#false-positives)
  - [Performance Impact](#performance-impact)
- [References and Further Reading](#references-and-further-reading)

## Introduction

Arknights: Endfield employs multiple layers of anti-cheat protection to prevent cheating and maintain fair gameplay. These systems include:

- **ACE (Anti-Cheat Expert)**: Tencent's kernel-level anti-cheat system
- **VMProtect/TenProtect**: Anti-tampering and anti-debugging protection
- **Graphics API Detection**: Verification of supported graphics APIs

The goal of this documentation is to provide technical insights into how these detection systems work and how they can be spoofed or bypassed in a compatibility environment like CrossOver Wine on Apple Silicon.

## Anti-Cheat Systems Overview

### ACE (Anti-Cheat Expert)

ACE is Tencent's anti-cheat system that operates at both user-mode and kernel-mode levels. It includes:

#### ACE Components

- **ACE-Base64.dll**: User-mode anti-cheat component
- **ACE-Service64.exe**: Anti-cheat service
- **ACE-BASE.sys**: Kernel driver for advanced anti-cheat features

#### ACE Detection Mechanisms

ACE uses multiple detection methods to identify cheating:

1. **Process Inspection**: Checks process properties and modules
2. **Memory Scanning**: Scans memory for known cheating tools
3. **API Hooking**: Monitors API calls for suspicious patterns
4. **Timing Checks**: Verifies system timing and performance
5. **System Fingerprinting**: Collects system information for verification

#### ACE Spoofing Techniques

To bypass ACE detection, several spoofing techniques are employed:

```python

# Example: ACE environment spoofing

def spoof_ace_environment():

# Spoof Windows version

    os.environ['PROTON_VERSION'] = '10.0.19045'
    
# Spoof process name

    original_name = get_process_name()
    set_process_name('Endfield.exe')
    
# Spoof module signatures

    spoof_module_signatures()
    
# Spoof timing information

    spoof_timing_data()
```text

### VMProtect/TenProtect

VMProtect and TenProtect are anti-tampering systems that protect against reverse engineering and debugging.

#### Protection Mechanisms

- **Code Obfuscation**: Encrypts and obfuscates critical code sections
- **Anti-Debugging**: Detects and responds to debugging attempts
- **VM Instructions**: Uses virtual machine instructions to protect sensitive code
- **Memory Protection**: Prevents unauthorized memory access

#### Detection Bypass

The following techniques are used to bypass VMProtect/TenProtect:

1. **Rosetta 2 Signal Handling**: Fix multi-byte NOP exceptions
2. **Privileged Instruction Classification**: Correct misclassified privileged instructions
3. **Exception Handler Spoofing**: Intercept and handle exceptions appropriately

```c
// Example: Rosetta 2 signal handling fix
void handle_rosetta_signal(int sig, siginfo_t *si, void *context) {
    if (si->si_code == ILL_ILLOPC) {
        // Check for multi-byte NOP (0F 1F)
        if (is_multibyte_nop(si->si_addr)) {
            // Skip the NOP instruction
            advance_rip(context, get_nop_length(si->si_addr));
            return;
        }
    }
    // Handle other signals normally
}
```json

### Graphics Anti-Cheat

Graphics anti-cheat systems verify that the game is running in a supported graphics environment.

#### Detection Methods

- **API Version Checking**: Verifies DirectX/Vulkan API versions
- **Driver Information**: Checks graphics driver details
- **Hardware Capabilities**: Validates GPU features and extensions
- **Graphics Backend Detection**: Identifies the active graphics backend

## Detection Mechanisms

### Process Inspection

Anti-cheat systems inspect process properties to identify potential cheating:

```python
def inspect_process(pid):
    process = psutil.Process(pid)
    
# Check process name

    if process.name() not in ['Endfield.exe', 'EM-Win64-Shipping.exe']:
        return False
    
# Check command line arguments

    cmdline = process.cmdline()
    if any(arg in ['-force-d3d11', '--dxmt'] for arg in cmdline):
        return True
    
# Check parent process

    parent = process.parent()
    if parent and 'Gryphlink' in parent.name():
        return True
    
    return False
```python

### Memory Scanning

Memory scanning looks for known cheating tools and modifications:

```python
def scan_memory_for_cheating(pid):
    process = psutil.Process(pid)
    memory_info = process.memory_info()
    
# Check for known cheating tool signatures

    cheating_patterns = [
        b'cheatengine',
        b'processhacker',
        b'x64dbg',
        b'windbg'
    ]
    
# Scan process memory (simplified example)

    for pattern in cheating_patterns:
        if pattern in process.memory_info().rss.to_bytes():
            return True
    
    return False
```python

### API Hooking

API hooking monitors system calls for suspicious patterns:

```c
// Example: API hooking for anti-cheat detection
typedef NTSTATUS (*NtQueryInformationProcess_t)(
    HANDLE ProcessHandle,
    PROCESSINFOCLASS ProcessInformationClass,
    PVOID ProcessInformation,
    ULONG ProcessInformationLength,
    PULONG ReturnLength
);

NTSTATUS NTAPI HookNtQueryInformationProcess(
    HANDLE ProcessHandle,
    PROCESSINFOCLASS ProcessInformationClass,
    PVOID ProcessInformation,
    ULONG ProcessInformationLength,
    PULONG ReturnLength
) {
    NTSTATUS status = original_NtQueryInformationProcess(
        ProcessHandle, ProcessInformationClass,
        ProcessInformation, ProcessInformationLength, ReturnLength
    );
    
    if (status == STATUS_SUCCESS &&
        ProcessInformationClass == ProcessImageFileName) {
        // Check for Wine-specific paths
        if (is_wine_path((wchar_t*)ProcessInformation)) {
            // Trigger anti-cheat response
            trigger_ace_response();
        }
    }
    
    return status;
}
```python

### Timing Checks

Timing checks verify system performance and detect anomalies:

```python
def check_timing_anomalies(pid):
    process = psutil.Process(pid)
    
# Get process CPU times

    cpu_times = process.cpu_times()
    
# Check for unusually high CPU usage

    if cpu_times.user > 3600:  # More than 1 hour CPU time
        return True
    
# Check for rapid context switches

    ctx_switches = process.num_ctx_switches()
    if ctx_switches > 100000:  # Arbitrary threshold
        return True
    
    return False
```python

### Graphics API Detection

Graphics API detection verifies the active graphics backend:

```python
def detect_graphics_backend():

# Check environment variables

    backend = os.environ.get('CX_GRAPHICS_BACKEND', 'unknown')
    
# Check for DXMT

    if 'dxmt' in backend.lower():
        return 'dxmt'
    
# Check for D3DMetal

    if 'd3dmetal' in backend.lower():
        return 'd3dmetal'
    
# Check for DXVK

    if 'dxvk' in backend.lower():
        return 'dxvk'
    
    return 'unknown'
```python

## Spoofing Techniques

### Process Spoofing

Process spoofing involves making the anti-cheat system believe the process is running in a legitimate environment:

```python
def spoof_process():

# Set process name to match expected values

    set_process_name('Endfield.exe')
    
# Set parent process information

    set_parent_process('Gryphlink.exe')
    
# Set command line arguments

    set_command_line(['Endfield.exe', '-force-d3d11'])
    
# Set process environment

    set_environment_variable('PROTON_VERSION', '10.0.19045')
```bash

### Module Spoofing

Module spoofing involves making loaded modules appear legitimate:

```c
// Example: Module spoofing in ntdll.so
void spoof_ntdll_modules() {
    // Spoof kernel32.dll exports
    spoof_kernel32_exports();
    
    // Spoof ntoskrnl.exe exports
    spoof_ntoskrnl_exports();
    
    // Spoof ACE modules
    spoof_ace_modules();
}
```python

### System Information Spoofing

System information spoofing involves providing false system information to anti-cheat systems:

```python
def spoof_system_information():

# Spoof CPU information

    spoof_cpu_info()
    
# Spoof memory information

    spoof_memory_info()
    
# Spoof driver information

    spoof_driver_info()
    
# Spoof process list

    spoof_process_list()
```python

### Graphics Backend Spoofing

Graphics backend spoofing involves making the anti-cheat system believe the correct graphics backend is active:

```python
def spoof_graphics_backend(backend):

# Set environment variables

    os.environ['CX_GRAPHICS_BACKEND'] = backend
    
# Set active graphics backend

    os.environ['CX_ACTIVE_GRAPHICS_BACKEND'] = backend
    
# Set backend-specific variables

    if backend == 'dxmt':
        os.environ['DXMT_ENABLE_NVEXT'] = '1'
    elif backend == 'd3dmetal':
        os.environ['D3DM_ENABLE_METALFX'] = '1'
    elif backend == 'dxvk':

# DXVK specific settings

        pass
```text

## Technical Implementation

### Wine Integration

Integration with Wine involves modifying core Wine components to support anti-cheat spoofing:

```c
// Example: Wine integration for ACE spoofing
void integrate_with_wine() {
    // Patch ntdll.so for Rosetta 2 fixes
    patch_ntdll_signal_handling();
    
    // Patch kernel32.dll for dispatcher spoofing
    patch_kernel32_dispatcher();
    
    // Patch ntoskrnl.exe for ACE backports
    patch_ntoskrnl_ace();
    
    // Set up graphics backend redirection
    setup_graphics_backend_redirection();
}
```text

### Rosetta 2 Compatibility

Rosetta 2 compatibility fixes are essential for Apple Silicon:

```c
// Example: Rosetta 2 compatibility fixes
void apply_rosetta_fixes() {
    // Fix multi-byte NOP handling
    fix_multibyte_nop_handling();
    
    // Fix privileged instruction classification
    fix_privileged_instruction_classification();
    
    // Fix signal handling
    fix_signal_handling();
}
```python

### Graphics Translation

Graphics translation involves converting DirectX calls to Metal:

```python
def setup_graphics_translation():

# Configure DXMT for DirectX 11 to Metal translation

    configure_dxmt_backend()
    
# Configure D3DMetal for DirectX 12 to Metal translation

    configure_d3dmetal_backend()
    
# Configure DXVK for DirectX to Vulkan translation

    configure_dxvk_backend()
    
# Set up MoltenVK for Vulkan to Metal translation

    setup_moltenvk_backend()
```python

## Detection Tools and Methods

### System Monitoring

System monitoring tools help identify anti-cheat detection:

```python
def monitor_system_for_ace():

# Monitor process creation

    monitor_process_creation()
    
# Monitor memory usage

    monitor_memory_usage()
    
# Monitor CPU usage

    monitor_cpu_usage()
    
# Monitor network activity

    monitor_network_activity()
```python

### Debug Logging

Debug logging provides detailed information about anti-cheat interactions:

```python
def enable_debug_logging():

# Enable Wine debug logging

    os.environ['WINEDEBUG'] = 'err+all'
    
# Enable CrossOver debug logging

    os.environ['CX_LOG'] = '1'
    
# Enable ACE debug logging

    os.environ['ACE_DEBUG'] = '1'
```python

### Network Analysis

Network analysis helps identify anti-cheat communication:

```python
def analyze_network_traffic():

# Monitor network connections

    monitor_network_connections()
    
# Analyze network packets

    analyze_network_packets()
    
# Check for ACE communication

    check_ace_communication()
```text

## Troubleshooting

### Common Detection Failures

Common issues when spoofing anti-cheat systems:

1. **Process Name Mismatch**: Anti-cheat systems check for exact process names
2. **Module Signature Verification**: Anti-cheat systems verify module signatures
3. **Timing Anomalies**: Unusual timing patterns trigger anti-cheat responses
4. **Graphics Backend Detection**: Incorrect graphics backend information

### False Positives

Tips for avoiding false positives:

1. **Consistent Process Names**: Use consistent process names across all launches
2. **Accurate System Information**: Provide accurate system information
3. **Proper Graphics Backend Configuration**: Configure the correct graphics backend
4. **Regular Updates**: Keep anti-cheat systems updated

### Performance Impact

Performance considerations when spoofing anti-cheat systems:

1. **CPU Usage**: Anti-cheat detection can increase CPU usage
2. **Memory Usage**: Anti-cheat systems consume additional memory
3. **Graphics Performance**: Graphics translation can impact performance
4. **Network Overhead**: Network monitoring can impact network performance

## References and Further Reading

### Related Documentation

- [Installation Guide](docs/installation.md) - Setup and configuration
- [Graphics Performance](docs/graphics-performance.md) - Graphics backend optimization
- [Technical Architecture](docs/technical.md) - Technical implementation details
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions

### External Resources

- [ACE Anti-Cheat Documentation](https://www.tencentgames.com/ace/)
- [VMProtect Documentation](https://vmpsoft.com/)
- [WineHQ Anti-Cheat Bug Reports](https://bugs.winehq.org/)
- [CrossOver Anti-Cheat Support](https://www.codeweavers.com/support/)

### Research Papers

- "Anti-Cheat Systems in Modern Gaming" - IEEE Gaming Research
- "Anti-Cheat Evasion Techniques" - Black Hat Proceedings
- "Graphics API Detection and Bypass" - ACM SIGGRAPH

This document provides a comprehensive overview of anti-cheat detection and spoofing techniques for Arknights: Endfield compatibility work on Apple Silicon. It covers the technical aspects of detection mechanisms, spoofing strategies, and implementation details needed to bypass anti-cheat systems while maintaining compatibility with CrossOver Wine.

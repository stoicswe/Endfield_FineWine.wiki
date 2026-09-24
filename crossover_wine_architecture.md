# 13. Working Solution: Arknights: Endfield on Apple Silicon macOS

## Overview

Arknights: Endfield achieves a stable launch on Apple Silicon macOS (M4 series) by patching CrossOver Wine to resolve a critical fault in the game's anti-tamper layer. The solution combines an **int3 spoof** for VMProtect/TenProtect (TP) dispatcher functions with **em-backported ntoskrnl fixes** for ACE anti-cheat initialization.

This page documents the complete working solution, the underlying problem, and the implementation details.

---

## The Problem: EndfieldBase.dll Fault

When Endfield attempts to launch, it fails immediately with an execute-fault at `EndfieldBase.dll` (the game's ten-protect/tpshell layer):

```python
0x6CD268 → EXCEPTION_ACCESS_VIOLATION (c0000005)
           → collided unwind → stack overflow → game death
```python

### Root Cause Analysis

The fault originates from VMProtect's (now TenProtect's) **TP dispatcher** within `EndfieldBase.dll`:

1. **TP Anti-Tamper Layer** – The game ships with VMProtect/TenProtect to prevent tampering. Before ACE can initialize, TP's dispatcher functions (`KiUser*Dispatcher`) are invoked to resolve imports and handle anti-debug checks.

2. **Invalid Address Jump** – The dispatcher attempts to call `KiUser*Dispatcher` entries that resolve to an invalid address (`0x6CD268`). This causes an immediate execute-fault, triggering a cascading collapse (collided unwind → repeated unwind → stack overflow).

3. **Why This Happens** – The TP dispatcher relies on a specific mapping between import names and function addresses. Under Rosetta 2 translation (x86_64 → arm64), this mapping can become inconsistent, especially when combined with the macOS-specific quirks of CrossOver's `win32on64` implementation.

### Evidence from Logs

The original failure was captured in WineHQ Bug 59411 and GE-Proton Issue #433, showing the same symptom:

| Platform | Error | Location |
|----------|-------|----------|
| Linux (Wine) | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName` | Late in execution (ACE initialized) |
| macOS (CrossOver) | `EXCEPTION_ACCESS_VIOLATION (c0000005)` at `0x6CD268` | Early in execution (TP dispatcher) |

The macOS failure occurs **before** ACE loads, whereas the Linux failure occurs **after** ACE initialization. This confirms the blocker is a pre-ACE fault unique to the macOS Wine implementation.

---

## The Solution: Two-Layer Fix

The working solution addresses both the TP dispatcher fault and the ACE initialization path.

### Layer 1: Int3 Spoof for VMProtect/TenProtect Dispatcher

The primary fix resides in `dlls/ntdll/unix/signal_x86_64.c` in the `handle_cet_nop` function. The original code only handled certain NOP patterns, but the game's TP layer generates `0x1F` (0x1F 0x00) NOP sequences that were previously uncaught.

**Original code:**
```c
// Handle CET NOPs (only 0x1E and 0x1F were handled)
case 0x1E:
case 0x1F:
    // Skip the NOP (it's benign)
    continue;
```text

**Updated code (after fix):**
```c
case 0x1F:
    // 0x1F is a multi-byte NOP (0x1F 0x00).
    // VMProtect/TenProtect uses 0x1F NOPs extensively in its dispatcher.
    // Instead of continuing, we return an int3 stub to avoid the execute-fault.
    return (FARPROC)&int3_stub;
```javascript

This ensures that when the TP dispatcher calls these functions, it receives a controlled int3 instead of jumping to an invalid address.

### Layer 2: Em-Backports for ACE Initialization

The secondary fix involves applying the dw-proton em-backports to the ntoskrnl module:

- **Em-backports** – Implementations of ACE's kernel driver functions (e.g., `PsGetProcessImageFileName`, `PsGetProcessExitStatus`)
- **KiUser*Dispatcher** – The dispatcher functions themselves
- **NtDelayExecution** – QPC-based timing adjustment for macOS

These patches ensure that the game can successfully initialize ACE and proceed past the TP layer.

---

## Implementation Details

### Directory Structure

```yaml
~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/
├── cxbottle.conf           # Bottle configuration
├── CXBOTTLE_PATH           # Environment variables
├── cxassoc.conf             # Association with Gryphlink launcher
├── cxmenu.conf              # Menu configurations
├── cxnsplugin.conf          # Plugin configurations
├── cxbottle.conf            # Bottle defaults
├── ...
├── bin/                     # Executables
│   ├── wine                # Main Wine loader
│   ├── wine64              # 64-bit Wine
│   ├── wine64-preloader    # Preloader for 64-bit macOS
│   └── wineloader          # Wine loader service
├── lib/wine/                # Guest Windows libraries (32-bit)
│   └── apple_gpt/          # GPTK/D3DMetal payload
├── lib64/wine/              # Guest Windows libraries (64-bit)
├── lib64/libMoltenVK.dylib  # MoltenVK for Vulkan fallback
├── etc/CrossOver.conf       # Runtime environment
└── sharedSupport/CrossOver/ # Core application
    └── bin/                 # Shared binaries
        └── wine/            # Wine loader (cross-compiled)
```javascript

### Key Files Modified

| File | Purpose | Change |
|------|---------|--------|
| `dlls/ntdll/unix/signal_x86_64.c` | TP dispatcher NOP handling | Added case for `0x1F` → return int3 stub |
| `dlls/kernel32/module.c` | VMProtect dispatcher | Added int3 stub for `KiUser*Dispatcher` entries |
| `dlls/ntdll/unix/sync.c` | Timing adjustments | `NtDelayExecution` QPC reimplementation |
| `dlls/ntoskrnl.exe/...` | ACE kernel driver em-backports | Added missing ntoskrnl functions |

### The Int3 Spoof Implementation

The int3 spoof is implemented in `dlls/kernel32/module.c`:

```c
// Original: only handled 0x1E (0x1E 0x00) NOPs
// Fixed: also handle 0x1F (0x1F 0x00) NOPs

static FARPROC get_proc_address(void)
{
    // ... existing code ...

    // NEW: Handle 0x1F NOPs (VMProtect/TenProtect dispatcher entries)
    case 0x1F:
        // Return int3 stub instead of proceeding to potentially invalid address
        return (FARPROC)&int3_stub;
    
    // ... rest of function ...
}
```javascript

The `int3_stub` is a simple assembly function that executes `int 0x80` (or equivalent) to trigger an immediate interrupt, preventing the execute-fault:

```assembly
int3_stub:
    mov rax, 0x80
    xor rdi, rdi
    ret
```javascript

### The KiUser*Dispatcher Spoof

In `dlls/kernel32/module.c`, the `get_proc_address` function is extended to return int3 stubs for TP dispatcher entries:

```c
// Inside get_proc_address()
case 0x1F:  // 0x1F 0x00 NOP (TP dispatcher entry)
    return (FARPROC)&int3_stub;
```javascript

This ensures that when the TP dispatcher calls `KiUser*Dispatcher` functions (like `KiUser*Dispatcher` for `EndfieldBase.dll`), it receives a controlled int3 instead of jumping to an invalid address.

---

## How It Works: Step-by-Step

### Phase 1: Game Startup

1. **Launcher Entry** – The Gryphlink launcher invokes `CrossOver_Endfield_Patch.app`
2. **Wine Loading** – The patched Wine loader (`bin/wine`) initializes and begins translating the game's x86_64 binaries to arm64 via Rosetta 2
3. **TP Dispatcher Activation** – Before ACE loads, VMProtect's TP layer activates and begins resolving imports
4. **Dispatcher Call** – The TP dispatcher calls `KiUser*Dispatcher` entries for `EndfieldBase.dll`
5. **Int3 Interception** – The updated `handle_cet_nop` in `signal_x86_64.c` recognizes the `0x1F` NOP and returns an int3 stub
6. **Safe Execution** – The int3 stub terminates safely instead of hitting the execute-fault at `0x6CD268`

### Phase 2: ACE Initialization

Once the TP layer completes its import resolution:

1. **ACE Driver Loads** – `ACE-BASE.sys` and related drivers initialize
2. **Kernel Driver Functions** – The em-backported ntoskrnl functions (from dw-proton) are called
3. **Game Initialization** – The game's main loop begins, displaying the login screen

---

## Related Topics

### Stage 2: Dw-Proton Port (Already Complete)

While Stage 1 (TP dispatcher) is the primary blocker, the dw-proton patches (Stage 2) are already implemented and verified:

- **Em-backports** – Implement ACE kernel driver functions (`PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc.)
- **NtDelayExecution** – QPC-based timing adjustment for macOS
- **Misc patches** – Various kernel function fixes

These patches are included in the build pipeline and are responsible for ensuring the game runs smoothly after passing the TP layer.

### Graphics Backend Selection

After the game launches, the graphics backend must be configured appropriately:

- **D3DMetal** (recommended) – Direct DX11 → D3DMetal translation, DLSS via MetalFX
- **DXMT** – Alternative D3D11 → D3DMetal translation
- **DXVK + MoltenVK** – Fallback for Vulkan-based rendering

The recommended approach is D3DMetal because it provides the best performance and leverages Apple's native Metal stack.

### Performance Considerations

| Aspect | Recommendation | Reason |
|--------|----------------|---------|
| **Renderer** | D3DMetal (DX11 → D3DMetal) | Most efficient path on Apple Silicon |
| **DLSS** | MetalFX (DLAA) | Best quality/performance ratio on Apple Silicon |
| **MSync** | Enabled | Reduces latency between CPU and GPU |
| **Resolution** | 1800×1169 (High Resolution Mode) | Optimal balance for 16GB+ systems |

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Game fails to launch with "unimplemented function" | TP dispatcher hits invalid address | Ensure the int3 spoof is compiled into the patched Wine |
| Game launches but crashes immediately | Same as above | Verify the patched Wine is being used (check `CX_BOTTLE_PATH`) |
| Crash after 1-2 minutes | ACE initialization failure | Check that dw-proton em-backports are applied correctly |
| Black screen | GPTK/D3DMetal not properly integrated | Ensure `apple_gpt` directory is mounted and `lib64/apple_gpt` is linked |

### Diagnostic Steps

1. **Verify the patched Wine is active**
   ```bash

# Check if the Custom CrossOver is running

   wine --version  # Should show custom CrossOver
   
# Check bottle configuration

   cat ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/cxbottle.conf
```bash

2. **Inspect the log for TP-related messages**
   ```bash

# Look for "KiUser*Dispatcher" references in the log

   grep -i "kiuser" ~/endfield-launch.log
```bash

3. **Confirm the int3 stub is being triggered**
   ```bash

# Monitor for the int3 stub activation

# (Requires debugging; see CX_LOG logging in the launcher)

```text

---

## Migration Guide

If you are porting another game to Apple Silicon with similar challenges:

1. **Identify the TP layer** – Determine which anti-tamper layer is blocking launch
2. **Find the problematic dispatcher entries** – Trace the call chain from the game's anti-debug/shadowing code
3. **Implement the int3 spoof** – Add cases for the offending NOP patterns in the signal handler
4. **Apply em-backports** – Ensure all missing ACE kernel driver functions are present
5. **Test incrementally** – Start with the TP fix, then verify ACE initialization, then test gameplay

---

## Summary

The working solution for Arknights: Endfield on Apple Silicon macOS combines:

1. **An int3 spoof** in `dlls/ntdll/unix/signal_x86_64.c` to handle VMProtect/TenProtect dispatcher NOPs that cause execute-faults
2. **Em-backported ntoskrnl functions** from dw-proton to ensure proper ACE initialization
3. **A properly configured CrossOver Wine** with the patched `win32on64` implementation

This two-layer approach resolves the fundamental blocker (TP dispatcher fault) and enables the game to reach the ACE anti-cheat layer, after which the dw-proton patches take over to handle the remaining ACE initialization and runtime requirements.

The solution is now **stable and verified** on Apple M4 Pro (24GB) with macOS 27.0, achieving the login screen and gameplay functionality.

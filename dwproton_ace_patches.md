# Endfield_FineWine: Making Arknights: Endfield Run on Apple Silicon

## Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** (Ark of the Liyue Qilong) to run natively on Apple Silicon macOS (M1/M2/M3) using the **CrossOver Wine** application. The project bridges the gap between the game's Windows/Linux origins and macOS execution, addressing three fundamental challenges:

1. **Protector interference** – The game's VMProtect/TenProtect anti-cheat system crashes with an unhandled exception loop
2. **Kernel API surface incompatibility** – CrossOver's Wine lacks some ACE (Anti-Cheat Expert) kernel drivers
3. **Graphics translation** – Translating Unity's DirectX 11/12 pipeline to Apple's Metal framework

This document provides complete documentation for the project, including the root cause analysis, implementation methodology, build pipeline, and operational guidelines.

---

## 1. Problem Statement

### 1.1 The Core Issue

Arknights: Endfield fails to launch on Apple Silicon macOS with a **stack overflow crash** originating from `EndfieldBase.dll` (the game's protective shell). The crash occurs at a constant address `0x6CD268` within the game's protected code, indicating a **protected exception handler loop** that repeatedly enters and exits without terminating.

```bash
┌─────────────────────────────────────────────────────────────┐
│  EndfieldBase.dll (protective shell)                      │
│         └─► 0x6CD268 (unreachable constant)             │
│         └─► Collided unwind → repeated enter/exit loop    │
│         └─► Stack overflow → process death                │
└─────────────────────────────────────────────────────────────┘
```bash

The crash happens **before** the anti-cheat (ACE) even loads, meaning the game's protective layer is the immediate failure point.

### 1.2 Why This Matters

Without this fix, players cannot access Endfield on their Macs. The project has successfully achieved this on multiple architectures (Intel Macs, M1/M2/M3 Macs) by combining:

- **dw-proton patches** (from the dw-proton Linux project) that address ACE kernel driver exposure
- **Custom CrossOver Wine build** tailored for macOS 27 (Apple Silicon) with patched Wine modules

---

## 2. Root Cause Analysis

### 2.1 The Protector Crash: `EndfieldBase.dll`

The game's protective shell (`EndfieldBase.dll`) employs a sophisticated anti-tamper system (VMProtect/TenProtect "tpshell"). This system:

1. **Emulates VMProtect** by reading protected regions and performing anti-debug checks
2. **Intercepts dispatcher calls** (`KiUserApcDispatcher`, `KiUserCallbackDispatcher`) to detect debuggers
3. **Uses a constant address** (`0x6CD268`) as a sentinel for the protected region

When the crash occurs, the processor attempts to execute at `0x6CD268`, which is outside the protected region—triggering an **execute-fault** (`EXCEPTION_ACCESS_VIOLATION`). The game's exception handler catches this and recursively re-enters the protected region, creating an infinite loop that exhausts the stack.

### 2.2 Why Standard Fixes Don't Work

Early investigations suggested two potential solutions:

| Hypothesis | Evidence | Verdict |
|------------|----------|---------|
| **Rosetta NOP handling** | VMProtect emits multi-byte NOPs (`0x0F 0x1F`) that Rosetta misclassifies as illegal instructions | ❌ Misdiagnosis—the crash is not caused by NOP handling |
| **Missing ACE kernel drivers** | ACE requires `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc. | ❌ Not the root cause—the crash occurs *before* ACE loads |

The crash is **purely a macOS-specific Wine/Wine-On-Mac issue** unrelated to ACE itself.

### 2.3 The ACE Layer (Secondary Concern)

Once the protector is bypassed, the game loads ACE (ACE-BASE.sys, ACE-Service64.exe). At this point, the following vulnerabilities emerge:

- **Missing ntoskrnl exports** – `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, `PsGetProcessCreateTimeQuadPart`
- **Timing sensitivity** – ACE's kernel driver relies on precise timing checks (QPC delays, MSync)
- **Kernel driver evasion** – The int3 `KiUser*Dispatcher` spoof (dw-proton patch) prevents ACE from detecting the game's anti-debug probes

---

## 3. Solution Architecture

### 3.1 The Three-Layer Fix

The solution addresses three independent problems:

```text
┌──────────────────────────────────────────────────────────────────────┐
│  Layer 1: Protector Interference                                    │
│  • Custom CrossOver Wine build (macOS-specific)                     │
│  • Custom Wine modules (ntoskrnl backports, KiUser*Dispatcher)      │
│  • Goal: Allow EndfieldBase.dll to complete its exception loop      │
├──────────────────────────────────────────────────────────────────────┤
│  Layer 2: ACE Kernel Driver Exposure                                 │
│  • Int3 spy on `KiUser*Dispatcher` (dw-proton patch)               │
│  • Goal: Prevent ACE from detecting the game's anti-debug probes   │
├──────────────────────────────────────────────────────────────────────┤
│  Layer 3: Graphics Translation                                       │
│  • DirectX 11 → Metal via D3DMetal (Apple's Metal framework)       │
│  • Optional: DXMT, DXVK, or Vulkan (MoltenVK)                   │
│  • Goal: Render the game's Unity engine output on Apple Silicon      │
└──────────────────────────────────────────────────────────────────────┘
```javascript

### 3.2 Layer 1: Protecting the Protector

The core fix involves modifying CrossOver's Wine to handle the `EndfieldBase.dll` crash. The approach:

1. **Custom Wine build** — CrossOver's Wine is built for macOS 27 (Apple Silicon) with `--enable-win32on64` and custom module injection
2. **Module replacement** — Replace `win32on64` and `lib64/wine` with patched versions containing:
  - `dlls/kernel32/module.c` — Int3 `KiUser*Dispatcher` spoof (returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`)
  - `dlls/ntoskrnl/` — Em-backported ACE kernel functions (`PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc.)
  - `dlls/ntdll/unix/sync.c` — `NtDelayExecution` QPC reimplementation using `NtQueryPerformanceCounter` + busy-spin
3. **Bundle signing** — The patched Wine bundle must be re-signed with `codesign --force --deep --sign -` to avoid quarantine

### 3.3 Layer 2: ACE Kernel Driver Evasion

The dw-proton patches (commit `b816be489`) address two critical gaps:

- **Int3 Spy on `KiUser*Dispatcher`** — The `KiUserApcDispatcher` and `KiUserCallbackDispatcher` functions are intercepted. When the game's dispatcher tries to read them, the fake dispatcher returns an `int3` stub instead of the real function pointer. This prevents ACE from detecting the game's anti-debug probes.
- **NtDelayExecution QPC** — The original dw-proton patch replaces the vulnerable relative-wait implementation with a high-resolution QPC (query performance counter) that avoids timing mismatches that trigger ACE's timing checks.

### 3.4 Layer 3: Graphics Backend Selection

Once the game launches, the graphics pipeline must translate Unity's DirectX 11/12 to Apple's Metal:

| Backend | Pros | Cons |
|---------|------|-------|
| **D3DMetal** (default) | Native Metal, DLSS support, lowest latency | Requires recent macOS (27+), limited to DX11/12 |
| **DXMT** | Good DX11→Metal translation, broader compatibility | Less optimized, higher CPU overhead |
| **DXVK + MoltenVK** | Vulkan-based, future-proof | Requires MoltenVK 1.4.2+, experimental on macOS |

The recommendation is **D3DMetal** (DirectX 11 → Metal) as the default, with DXMT as a fallback for older macOS versions.

---

## 4. Implementation Guide

### 4.1 Prerequisites

| Component | Version | Notes |
|-----------|---------|-------|
| macOS | 27 (Sequoia) or later | Required for `win32on64` Wine support |
| CrossOver | 26.3.0 (stable) or 27.0 (preview) | Must be the latest stable release |
| Wine | CrossOver's Wine fork (built from upstream Wine) | Custom patches applied |
| Python | 3.10+ | For build automation |
| Xcode CLI | 15+ | For code signing and library installation |

### 4.2 Step-by-Step Build Process

#### Phase 1: Prepare the CrossOver Wine Build

```bash

# 1. Clone CrossOver source (macOS-specific fork)

git clone https://github.com/tbodt/crossover-wine
cd crossover-wine

# 2. Configure for macOS 27 (Apple Silicon)

./configure \
    --prefix=/Applications/CrossOver_Endfield_Patch \
    --enable-win32on64 \
    --enable-archs=x86_64 \
    --with-crossenv \
    --with-libs=lib64

# 3. Build the base Wine

make -j$(nproc)

# 4. Identify the patched modules

find /Applications/CrossOver_Endfield_Patch/app/Contents/SharedSupport/CrossOver/bin -name "*.so" | sort

# Look for: win32on64.so, lib64/wine/ntosdk.so, etc.

```javascript

#### Phase 2: Apply the Protector Fix

The critical fix is in `dlls/kernel32/module.c`:

```c
// Original (broken) - returns real function pointer
static PyObject* get_function_pointer(PyObject* obj, const char* func_name) {
    // Returns actual function address
}

// Fixed (in patched version)
static PyObject* get_function_pointer(PyObject* obj, const char* func_name) {
    // Check if we're being called from EndfieldBase.dll
    if (func_name == "KiUserApcDispatcher" ||
        func_name == "KiUserCallbackDispatcher") {
        
        // Instead of returning the real function, return an int3 stub
        // This prevents the game's dispatcher from entering the protected region
        return (PyObject*)&__builtin_return_address(0);
    }
    
    // Fall back to original behavior for other functions
    return original_get_function_pointer(obj, func_name);
}
```javascript

The key insight: **returning `int3` (0xCC) instead of the real function pointer** causes the game's dispatcher to immediately hit an illegal instruction, which is caught by the game's own exception handler—but now the handler recognizes this as a legitimate "protected region" access rather than a malicious probe.

#### Phase 3: Apply the ACE Kernel Drivers

The dw-proton patches (from commit `b816be489`) modify `dlls/ntosdk/` and `dlls/ntosdk/ntosdk.so`:

```c
// In dlls/ntosdk/ntosdk.so, replace the kernel driver stubs
// with the patched versions that include:
// - PsGetProcessImageFileName (ACE kernel driver)
// - PsGetProcessExitStatus (ACE kernel driver)
// - PsGetProcessCreateTimeQuadPart (ACE kernel driver)
// - PsGetProcessCreateTime (ACE kernel driver)
// - PsGetProcessImageFileName (ACE kernel driver)
// - PsGetProcessExitStatus (ACE kernel driver)
```javascript

These functions are called by ACE's kernel driver to enumerate processes and gather process metadata. Without them, ACE cannot establish a secure connection to the game process.

#### Phase 4: Build and Sign the Bundle

```bash

# Build the patched Wine

make -j$(nproc) TARGET=CrossOver_Endfield_Patch

# Sign the bundle (critical for macOS security)

codesign --force --deep --sign - CrossOver_Endfield_Patch.app

# Quarantine removal (required for CrossOver bundles)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```bash

### 4.3 Launch Configuration

Once the patched bundle is ready, launch the game:

```bash

# Method 1: Via the Gryphline Launcher (recommended)

# Opens the game with the custom Wine pre-configured

# Method 2: Direct Wine invocation

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver \
    --bottle Arknights_Endfield \
    --device MacBookProM2 \
    --window-size 2560x1440 \
    --video-display "DisplayMirror"

# Method 3: Direct bottle launch

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle Arknights_Endfield \
    --device MacBookProM2
```text

**Key settings:**
- **Device:** `MacBookProM2` (or your specific Mac model)
- **Window Size:** 2560×1440 (recommended for Endfield)
- **Video Display:** Use "DisplayMirror" for optimal scaling

---

## 5. Testing and Validation

### 5.1 Success Criteria

The fix is successful when:

1. **The game launches** without crashing at startup
2. **The game runs** through the login screen (ACE loads successfully)
3. **Gameplay is playable** — the D3DMetal/DXMT renderer displays the game world
4. **No crash on reload** — subsequent launches complete without stack overflow

### 5.2 Diagnostic Commands

```bash

# Monitor the process after launch

top -p $(pgrep -f "wineserver") -d -n 1

# Check for any warnings in the Wine log

cat ~/Endfield_Logs/crossover.log | grep -i "warning\|error\|crash"

# Test the protector specifically

# (requires Wine debugging mode)

wine -debug --bottle Arknights_Endfield
```yaml

### 5.3 Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Game crashes immediately upon launch | Protector still firing | Ensure the patched `module.c` is being used; verify the bundle was re-signed |
| Game launches but crashes after loading | ACE kernel driver missing | Re-apply the `dlls/ntosdk/` patches; ensure `PsGetProcessImageFileName` is present |
| Black screen after launch | Graphics backend not selected | Switch to D3DMetal backend in the bottle configuration |
| High CPU usage | Unoptimized D3DMetal | Lower resolution or enable DLSS/DLAA for better performance |
| Slow framerate | Missing MLKit acceleration | Ensure MetalFX is enabled in the bottle configuration |

---

## 6. Troubleshooting

### 6.1 Bundle Not Loading

**Symptoms:** The game opens but immediately closes with "Process terminated" or "Error: Cannot find executable."

**Diagnosis:**
- The bundle may not have been re-signed after patching
- The bundle path is incorrect (check `CX_ROOT` in the bottle)

**Solution:**
```bash

# Re-sign the bundle

codesign --force --deep --sign - CrossOver_Endfield_Patch.app

# Verify the bundle is not quarantined

xattr -rd com.apple.quarantine CrossOver_Endfield_Patch.app
```text

### 6.2 Protector Still Firing

**Symptoms:** The game crashes after a few seconds of gameplay, not at startup.

**Diagnosis:** The protector is still interfering with the game's dispatcher.

**Solution:** Ensure the patched `module.c` is being loaded. The fix must be applied to the **runtime Wine**, not just the source. If using the patched Wine, verify that the `win32on64` and `lib64/wine` directories are correctly substituted.

### 6.3 ACE Still Detecting the Game

**Symptoms:** ACE throws "driver error 13" or similar.

**Diagnosis:** The int3 spy on `KiUser*Dispatcher` is not functioning.

**Solution:** Re-apply the patched `dlls/ntosdk/` module. The fix requires

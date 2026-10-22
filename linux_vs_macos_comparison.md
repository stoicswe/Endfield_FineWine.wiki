# Linux vs macOS Comparison

> **Status:** Research-phase analysis. This document compares how Arknights: Endfield behaves on Linux (via dw-proton) versus macOS (via CrossOver), and what that means for the porting strategy.

## Overview

This comparison is critical for understanding whether the Linux dw-proton fixes can be directly ported to macOS, or whether macOS-specific issues require additional work. The analysis draws from primary sources, log comparisons, and architectural differences between the two platforms.

## The Linux Success Story

### dw-proton on Linux

On Linux, Arknights: Endfield runs successfully under **dw-proton** (Dawn Winery's Proton fork). The fix was identified in dw-proton commit `b816be489049a10453b470c6a12dcf552ea41773`, described as "4 misc patches imported from upstream wine."

### What Works on Linux

| Component | Status |
|-----------|--------|
| VMProtect/TenProtect protector (`EndfieldBase.dll`) | ✅ Passes |
| ACE anti-cheat kernel driver (`ACE-BASE.sys`) | ✅ Loads successfully |
| Graphics (DXVK/Vulkan) | ✅ Initializes on GPU |
| Game launch | ✅ Reaches login screen |

### Linux Failure Signatures (Pre-fix)

Before the dw-proton patches, Linux users encountered clean, diagnosable failures:

```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

These are **graceful Wine relay aborts** — single-thread failures that drop into winedbg, making them easy to diagnose and fix.

## The macOS Challenge

### Current macOS Status

On macOS with CrossOver, Endfield fails **much earlier** in the launch sequence — before ACE even loads.

### macOS Failure Signature

```javascript
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```javascript

This is a **protector exception-handling loop** in `EndfieldBase.dll` (the VMProtect/TenProtect anti-tamper layer), not a missing ntoskrnl function.

## Key Differences: Linux vs macOS

### 1. Failure Stage

| Aspect | Linux (Pre-fix) | macOS |
|--------|-----------------|-------|
| **Failure point** | After protector runs, after ACE loads | Before ACE loads — inside `EndfieldBase.dll` |
| **Failure type** | Clean `unimplemented function` abort | Execute-fault → collided unwind → stack overflow |
| **ACE involvement** | ACE loads, then fails on missing export | ACE never loads |
| **Fix applicability** | dw-proton patches directly address | dw-proton patches may not help |

### 2. Exception Handling

| Aspect | Linux | macOS |
|--------|-------|-------|
| **Exception delivery** | POSIX signals | Mach exceptions + BSD signals |
| **DEP handling** | Hardware-managed | Synthesized by Rosetta 2 |
| **Self-modifying code** | Native x86_64 | Translated by Rosetta 2 |

### 3. Address Space Layout

| Aspect | Linux | macOS |
|--------|-------|-------|
| **Relocation** | `EndfieldBase.dll` relocated to `0x6FFFxxxx` | Same relocation pattern |
| **Preferred base** | `0x180000000` (not granted) | Same |
| **Constant fault address** | Not observed | `0x6CD268` (consistent across runs) |

### 4. Wine Architecture

| Aspect | Linux (Proton) | macOS (CrossOver) |
|--------|----------------|-------------------|
| **Wine base** | Upstream Wine + Proton patches | CrossOver's `winecx` fork |
| **32-bit support** | Classic WoW64 | `win32on64` (macOS-specific) |
| **Graphics** | DXVK/VKD3D over Vulkan | D3DMetal/DXMT/DXVK over Metal |
| **Sync** | esync/fsync | MSync (Mach semaphores) |

## Why dw-proton Patches May Not Suffice

### The Two-Stage Model

The dw-proton fix actually spans two stages:

1. **Stage 1 — Protector self-check** (`EndfieldBase.dll` / tpshell):
  - The int3 `KiUser*Dispatcher` spoof targets the VMProtect/TenProtect protector
  - This is potentially our stage-1 fix candidate

2. **Stage 2 — ACE init** (kernel driver + timing):
  - The `ntoskrnl.exe` em-backports target the ACE kernel shim
  - This is unreached until stage 1 clears

### macOS-Specific Complications

1. **Rosetta 2 translation**: The protector's exception-based control flow may not translate correctly through Rosetta 2's x86_64→arm64 translation
2. **Exception delivery path**: macOS's Mach exception handling may mishandle the protector's rapid re-faults
3. **DEP synthesis**: Rosetta 2 synthesizes the `ERROR_sig` byte that determines execute-fault handling

## Practical Implications

### For the Porting Strategy

1. **Stage 1 must be solved first** — the dw-proton patches for stage 2 are irrelevant until the protector runs
2. **The int3 spoof is the primary candidate** — it targets the same tpshell protector that fails on macOS
3. **Exception handling may need macOS-specific fixes** — the collided unwind loop suggests Wine's macOS exception delivery differs from Linux

### Build Requirements

| Requirement | Linux | macOS |
|-------------|-------|-------|
| Compiler | Standard GCC/Clang | CodeWeavers' patched Clang (for `win32on64`) |
| Architecture | Native x86_64 | x86_64 under Rosetta 2 |
| Wine base | Proton Wine | CrossOver `winecx` |

## Next Steps

Based on this comparison:

1. **Apply the int3 `KiUser*Dispatcher` spoof** — this is the most direct attempt to fix our stage-1 failure
2. **If that fails**, investigate macOS-specific exception handling differences
3. **Port the ntoskrnl em-backports** — but only after stage 1 is cleared
4. **Test timing-sensitive patches** (QPC busy-wait) under Rosetta 2

## Related Documentation

- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) — Detailed patch inventory
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — Stage 1 investigation
- [13-working-solution.md](13-working-solution.md) — The complete solution
- [10-milestone-1-results.md](10-milestone-1-results.md) — Failure signature capture

## Sources

- WineHQ Bug 59411 — Linux failure signature
- dw-proton commit `b816be489` — The fix
- GE-Proton Issue #433 — Community confirmation
- Wine 5.10 changelog — Collided unwind handling
- CrossOver documentation — macOS architecture details

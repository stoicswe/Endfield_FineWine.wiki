# Linux vs macOS Failure Comparison

> **This answers the key question: was there a log that prompted the dw-proton fix, and does that fix address OUR macOS crash?** Researched 2026-07-14 from primary sources (one agent solved WineHQ's anti-bot wall to recover the actual bug + attached log). **Verdict: the dw-proton patches are NECESSARY-BUT-NOT-SUFFICIENT — our macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.**

## Executive Summary

The Endfield anti-cheat (ACE) presents different failure points on Linux versus macOS when running through Wine/CrossOver:
- **Linux failures** occur *after* ACE initialization, typically involving missing `ntoskrnl.exe` functions or timing issues
- **macOS failures** occur *before* ACE loads, during the VMProtect/TenProtect protector phase, involving exception handling loops

This distinction is critical because it means the dw-proton patches that solved Linux issues only address part of the macOS problem. The macOS-specific failure must be resolved first before the dw-proton patches can be effective.

## Linux Failure Samples

On Linux systems with dw-proton or similar patches, Endfield progresses far enough to initialize ACE and begin GPU work before failing. The failures are clean, single-threaded aborts due to missing Windows kernel functions.

| Source | Failure Details | Stage |
|--------|----------------|-------|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded, GPU initialized) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late (ACE loaded) |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE initialization |

**Key observations from Linux logs:**
- ACE kernel driver loads successfully (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`)
- DXVK/Vulkan initializes on the GPU
- Failures are clean `unimplemented function ... aborting` messages that trigger winedbg
- These are precisely what dw-proton commit `b816be489` fixes:
  - ntoskrnl em-backports include `PsGetProcessImageFileName` (fixing WineHQ 59411)
  - int3 `KiUser*Dispatcher` spoof handles tpshell Wine-detection stage

## macOS Failure Case

On macOS through CrossOver, Endfield fails much earlier—during the VMProtect/TenProtect protector phase—before ACE even begins to load.

| Aspect | Linux (dw-proton fixes) | **macOS (CrossOver 26/27)** |
|--------|-------------------------|-----------------------------|
| **Where it dies** | After protector runs and after ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before ACE loads at all** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**Critical evidence:** No public Linux/Proton report shows the macOS signature:
- No `EndfieldBase.dll` jump to `0x6CD268`
- No
# Executive Summary

> ⚠️ **Historical document — the 2026-07-14 research phase, written before implementation.** The project has since **succeeded**; what actually worked is in [13-working-solution.md](13-working-solution.md), and the observed failure signature is in [10-milestone-1-results.md](10-milestone-1-results.md). Known correction: Endfield is **Unity IL2CPP**, not Unreal Engine 5 as stated below.

This document captures the initial research phase of the Endfield_FineWine project, outlining the problem, proposed solution, risks, and implementation roadmap before any development began. It serves as a historical record of how the project was de-risked and planned.

## Project Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine implementation. The project focuses on overcoming the game's anti-cheat protections and VMProtect/TenProtect safeguards to achieve a near-native macOS gaming experience.

### Key Objectives

- Bypass VMProtect/TenProtect anti-tamper protections in `EndfieldBase.dll`
- Enable the ACE (Anti-Cheat Expert) anti-cheat system to function properly
- Achieve stable graphics rendering through Apple's D3DMetal framework
- Provide a working solution that doesn't violate the game's terms of service (compatibility work only)

## The Problem

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat system (a rebrand of TenProtect, "TP"). When attempting to run the game on macOS through CrossOver:

1. CodeWeavers' compatibility test shows the Gryphlink launcher rendering **a single ~1 ms frame** before the application is force-quit by ACE
2. CodeWeavers rates the game as **"Installs, Will Not Run"** due to anti-cheat incompatibility
3. Official support does not exist for this configuration

### Technical Breakdown

ACE employs a layered protection approach:
- **Kernel driver** (`ACE-BASE.sys`) for low-level protection
- **User-mode components** (`ACE-Service64.exe`, `ACE-Setup64.exe`) for application-level checks
- **Environment probing** to detect Wine/CrossOver and virtualization
- **Timing-sensitive checks** that are sensitive to emulation artifacts

While Wine/CrossOver cannot load real Windows kernel drivers, Endfield's ACE can operate in a user-mode-capable path—but this still requires stubbing Windows kernel APIs (`ntoskrnl.exe`) and evading environment detection.

## Why Linux Solved It

On Linux, the [dw-proton](https://dawn.wine/) project (a Proton fork focused on gacha games) made Endfield launchable with four key Wine patches, identified by GE-Proton's maintainer as commit `b816be489`:

### 1. Int3-Stub Hack (`dlls/kernel32/module.c`)

- Intercepts `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
- Returns a naked `int3` (`0xCC`) stub instead of the real function address
- Defeats ACE's TenProtect dispatcher-hook and environment probe
- **Guarded by `#ifdef __x86_64__`** (only compiles in x86_64 builds)
- Gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`
- Force-enable via `PROTON_ENABLE_INT3_HACK=1`

### 2. Ntoskrnl.exe "Em-Backports" (Etaash Mathamsetty)

- Implements/stubs kernel functions ACE calls:
  - `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`
  - `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`
  - Approximately a dozen additional functions
- Addresses ACE's kernel-driver (`ACE-BASE.sys`) probing of `ntoskrnl.exe` exports

### 3. NtDelayExecution via QPC (`dlls/ntdll/unix/sync.c`)

- Reimplements relative waits using `QueryPerformanceCounter` + busy-select
- Addresses timing-sensitive applications that require precise wait implementations
- Uses performance counters instead of system time for better accuracy under emulation

### 4. Wintrust Signature-Check Bypass (Historical)

- Hid `winex11`/`winewayland` from ACE's signature verification
- **Since removed** from dw-proton and **macOS-irrelevant** (CrossOver uses `winemac.drv`)

> ✅ **Verification**: GamingOnLinux / AreWeAntiCheatYet confirm Endfield works on current dw-proton for Linux.

## Why macOS Presents Additional Challenges

CrossOver's Wine on Apple Silicon introduces several layers not present in standard Linux Wine:

| Challenge | Description | Impact |
|-----------|-------------|--------|
| **Rosetta 2 Translation** | x86_64 Wine translated to arm64 CPU | Adds translation overhead and potential fingerprints |
| **win32on64 Scheme** | 32-bit Windows code in 64-bit process | Requires custom compiler/thunking |
| **Metal Graphics Stack** | D3DMetal/DXMT/DXVK+MoltenVK instead of native Vulkan | Different graphics pipeline behavior |
| **Mach-Based Sync** | MSync (kqueue/Mach semaphores) vs Linux futex/eventfd | Synchronization timing differences |

### Specific macOS Obstacles

1. **Int3 Hack Compilation Guard**  
   The `#ifdef __x86_64__` guard means the int3 stub only compiles in x86_64 Wine builds. Future native arm64 CrossOver would exclude this fix entirely.

2. **win32on64 Compiler Requirements**  
   Building 32-on-64 support requires CodeWeavers' patched clang/LLVM, which may not be available in newer CrossOver tarballs.

3. **Timing Sensitivity Under Rosetta**  
   ACE's timing checks (validated on Linux x86_64) may be perturbed by Rosetta 2 translation overhead.

4. **Rosetta Environment Fingerprinting**  
   ACE could potentially detect:
  - CPUID brand string `VirtualApple` (strongest Rosetta indicator)
  - Missing AVX-512 support (still unsupported in macOS 15+)
  - Other translation-specific behaviors

## The Critical Open Question

> **Nobody has captured the *actual* failure signature of Endfield on stock CrossOver/macOS.**

The only documented stock-Proton abort (GE-Proton issue #433) was:
```javascript
unimplemented function msimg32

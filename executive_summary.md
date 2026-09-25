# Executive Summary

> ⚠️ **Historical document — the 2026-07-14 research phase, written before implementation.** The project has since **succeeded**; what actually worked is documented in [13-working-solution.md](13-working-solution.md), and the observed failure signature is in [10-milestone-1-results.md](10-milestone-1-results.md). Known correction: Endfield is **Unity IL2CPP**, not Unreal Engine 5 as stated in this early document.

## Project Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine implementation. The project provides patches, scripts, and documentation to overcome the game's anti-cheat and protection mechanisms, allowing near-native macOS gaming performance without modifying the game itself or violating its terms of service (beyond running in an unsupported configuration).

This repository does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — users must provide their own licensed copies of each component.

## The Problem

Arknights: Endfield employs Tencent's **ACE (Anti-Cheat Expert)** anti-cheat system (a rebrand of TenProtect/"TP"), which presents two significant barriers on macOS through CrossOver:

1. **Kernel Driver Dependency**: ACE includes a Windows kernel driver (`ACE-BASE.sys`) that Wine/CrossOver cannot load, though Endfield can operate in a user-mode-capable path
2. **Environment Detection**: The user-mode ACE component probes for Windows kernel APIs (`ntoskrnl.exe`) and environmental fingerprints to detect Wine/virtualization

CodeWeavers' official compatibility testing showed the Gryphlink launcher rendering a single ~1ms frame before being force-quit by ACE, resulting in their "Installs, Will Not Run" rating.

## Why Linux Solved It

On Linux, the [dw-proton (Dawn Winery)](https://dawn.wine/) project made Endfield launchable with four key Wine patches (commit `b816be489...`):

1. **Int3-stub Hook Defeat** (`dlls/kernel32/module.c`): 
   - Intercepts `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
   - Returns naked `int3` (`0xCC`) stubs instead of real dispatcher addresses
   - Defeats ACE's TenProtect dispatcher-hooking and environment probing
   - Guarded by `#ifdef __x86_64__`; gated to `Endfield.exe`/`EM-Win64-Shipping.exe` processes
   - Force-enable via `PROTON_ENABLE_INT3_HACK=1`

2. **NT Kernel Backports** (`ntoskrnl.exe` em-backports):
   - Implements/stubs kernel functions ACE calls (e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `MmGetPhysicalMemoryRanges`)
   - Based on Etaash Mathamsetty's work

3. **High-Resolution Timing** (`dlls/ntdll/unix/sync.c`):
   - Reimplements `NtDelayExecution` using `QueryPerformanceCounter` + busy-select
   - Addresses ACE's timing sensitivity

4. **WinTrust Signature Bypass** (historical):
   - Hid `winex11`/`winewayland` from ACE's signature checks
   - Since removed and macOS-irrelevant (CrossOver uses `winemac.drv`)

On Linux, these patches are sufficient — GamingOnLinux and AreWeAntiCheatYet confirm Endfield works with current dw-proton.

## Why macOS is Harder Than Linux

CrossOver's Wine on Apple Silicon introduces additional complexity that the Linux fix doesn't address:

- **Rosetta 2 Translation Layer**: 
  - CrossOver Wine is an x86_64 build translated by Rosetta 2 to arm64
  - The int3-stub hack's `#ifdef __x86_64__` guard means it only compiles in x86_64 Wine
  - Future native arm64 CrossOver would exclude this critical fix
  - CrossOver is actively moving toward native arm64 (dropping Rosetta ahead of ~macOS 28)

- **Win32on64 Requirement**:
  - Building requires CodeWeavers' patched clang/LLVM
  - Source may have been removed from CrossOver tarballs after v20.0.1
  - `gcenx/wine/cx-llvm` Homebrew bottle became unavailable (GabLeRoux issue #51)

- **Timing Sensitivity**:
  - ACE's QPC busy-wait validation on Linux x86_64 may not translate correctly under Rosetta 2
  - CrossOver's MSync (Mach semaphores) differs from Linux futex/eventfd

- **Environment Fingerprinting**:
  - ACE may detect Rosetta-specific traits (CPUID `VirtualApple`, missing AVX-512)
  - These vectors don't exist on Linux

## The Critical Open Question

The single most important unresolved issue at this research stage was: **What is the actual failure signature of Endfield on stock CrossOver/macOS?**

The only documented stock-Proton abort (GE issue #433) was `unimplemented function msimg32.dll.AlphaBlend` — not an `ntoskrnl.exe` function. This meant it was unproven whether:
- The ntoskrnl backports were the relevant fix on macOS
- ACE was force-quitting categorically (no user-space patch could fix)
- The failure was elsewhere entirely

Resolving this was prerequisite to any build effort — it was free to determine and would indicate whether the project was viable.

## Decision Framework
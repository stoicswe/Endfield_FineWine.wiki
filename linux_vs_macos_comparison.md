# Linux vs macOS Comparison: Arknights: Endfield Failure Analysis

## Overview

This document provides a detailed comparison between the Linux and macOS failure signatures when running **Arknights: Endfield** through Wine/CrossOver. Understanding this comparison was critical to identifying that the macOS blocker is a **different, earlier failure** than what the dw-proton patches address on Linux.

> **Key Finding**: The dw-proton patches are **necessary but not sufficient** for macOS. The macOS failure occurs at **Stage 1** (protector/anti-tamper), while dw-proton primarily fixes **Stage 2** (ACE anti-cheat initialization).

---

## Failure Signature Comparison

### Linux Failure (What dw-proton Fixes)

On Linux with stock Wine/Proton, the game progresses significantly further before failing:

| Source | Failure Message | Stage |
|--------|-----------------|-------|
| **WineHQ Bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton Issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton Issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Linux Execution Flow:**
1. ✅ `Endfield.exe` and `EndfieldBase.dll` load
2. ✅ VMProtect/TenProtect protector executes successfully
3. ✅ ACE kernel driver loads (`\\Device\\ACE-BASE` created)
4. ✅ DXVK/Vulkan initializes on GPU
5. ❌ **Clean abort**: `unimplemented function ntoskrnl.exe.<X>, aborting` → winedbg

### macOS Failure (Our Actual Blocker)

On macOS with CrossOver 26.3/27 Preview, the game fails **much earlier**:

| Aspect | Details |
|--------|---------|
| **Where it dies** | Inside `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") — **before ACE loads** |
| **Failure type** | `EXCEPTION_ACCESS_VIOLATION (c0000005)` **execute-fault** at constant address `0x6CD268` |
| **Exception behavior** | Protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but **re-enters itself repeatedly** |
| **Log signature** | `unwind_exception_handler detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **Process behavior** | Process relaunches (fresh `Endfield.exe` PID) — anti-tamper watchdog loop |
| **ACE modules loaded** | **None** — `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` never reach initialization |
| **ntoskrnl calls** | **Never emitted** — we die before any kernel API is reached |

**macOS Execution Flow:**
1. ✅ `Endfield.exe` and `EndfieldBase.dll` load (both relocated to `0x6FFFxxxx` region)
2. ✅ Heavy anti-debug probing via `NtQueryInformationProcess` (hundreds of calls)
3. ❌ **Execute-fault** at `0x6CD268` (unmapped, constant across runs)
4. ❌ **Collided unwind loop** → stack overflow (273 iterations)
5. ❌ Process relaunches → infinite loop

---

## Two-Stage Failure Model

This comparison reveals a critical **two-stage model** for Endfield's launch sequence:

```mermaid
flowchart TD
    A[Game Launch] --> B[STAGE 1: Protector Self-Check<br/>EndfieldBase.dll / VMProtect / TenProtect]
    B -->|Linux| C[✅ PASSES<br/>Exception-based control flow works]
    B -->|macOS| D[❌ FAILS HERE<br/>Execute-fault at 0x6CD268<br/>Collided unwind → Stack overflow]
    C --> E[STAGE 2: ACE Initialization<br/>ace-base.sys shim + KiUser* detection + Timing]
    E -->|Linux Stock Wine| F[❌ FAILS<br/>Missing ntoskrnl exports<br/>KiUser*Dispatcher detection<br/>Timing sensitivity]
    E -->|Linux + dw-proton| G[✅ FIXED by b816be489<br/>int3 spoof + em-backports + QPC]
    D -.->|Unreached| E
```bash

### Stage 1: Protector Self-Check (tpshell / EndfieldBase.dll)

| Platform | Outcome | Details |
|----------|---------|---------|
| **Linux** | ✅ **Passes** | Relocated protector executes exception-based control flow correctly, proceeds to ACE init |
| **macOS** | ❌ **Fails** | Execute-fault at constant `0x6CD268` → SEH handler re-entry → collided unwind → stack overflow |

**Critical Insight**: The dw-proton commit `b816be489` actually spans **both stages**:
- **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) → Targets **tpshell = Stage 1 protector**
- **`ntoskrnl.exe` em-backports** → Target **Stage 2** ACE kernel shim

### Stage 2: ACE Initialization

| Platform | Outcome | Details |
|----------|---------|---------|
| **Linux (stock)** | ❌ Fails | Missing `ntoskrnl` exports, `KiUser*Dispatcher` detection, timing issues |
| **Linux (dw-proton)** | ✅ Fixed | All three issues addressed by `b816be489` patches |
| **macOS** | ❓ **Unreached** | Stage 1 blocks entirely; Stage 2 never executes |

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate `EndfieldBase.dll` into the `0x6FFFxxxx` region (Linux abort callers at `0x6FFFFFBFD887`, macOS at `0x6FFFEE950000`). **Relocation alone is not the differentiator.** The macOS-specific factors:

### Hypothesis 1: Rosetta 2 Translation of Exception-Based Code (Leading)

VMProtect/TenProtect deliberately triggers execute-faults and drives control flow through SEH/VEH handlers. Rosetta 2's x86_64→arm64 translation of:
- Self-modifying code
- DEP/execute faults  
- Exception delivery

...may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2: Wine Exception Delivery Path Differences (Leading)

The `collided unwind` loop is generic Wine ntdll code (Wine 5.10 changelog). macOS's exception delivery through `winemac.drv`/Mach signals may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3: Preferred-Base Contention (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it. **But Linux relocates too and passes.**

---

## dw-proton Patch Coverage Analysis

| Patch Component | Target Stage | macOS Relevance |
|-----------------|--------------|-----------------|
| **int3 `KiUser*Dispatcher` spoof** (`kernel32/module.c`) | **Stage 1** (tpshell) | ⭐ **Primary candidate** for macOS Stage 1 fix |
| **`ntoskrnl.exe` em-backports** (18 functions) | Stage 2 (ACE kernel shim) | Needed **after** Stage 1 clears |
| **`NtDelayExecution` QPC reimplementation** | Stage 2 (timing) | Needed **after** Stage 1 clears |
| **Wintrust bypass** (removed) | Detection evasion | macOS-irrelevant (targeted `winex11.drv`) |

**Key Realization**: The int3 spoof — historically described as an "ACE fix" — actually targets the **tpshell protector** (Stage 1), which is exactly where macOS fails. This makes it the **#1 experimental candidate** for the macOS blocker.

---

## Experimental Validation Plan

### Experiment E1: `+relay` Trace (No Build Required)

```bash

# Capture GetProcAddress calls for KiUser*Dispatcher

RELAY=1 WINEDEBUG=+seh,+virtual,+relay scripts/01-capture-failure.sh

# Filter for: GetProcAddress("KiUserApcDispatcher") / GetProcAddress("KiUserCallbackDispatcher")

```bash
**Goal**: Confirm whether tpshell resolves these dispatchers before the `0x6CD268` fault.

### Experiment E2: Apply int3 Spoof + Test (First Build Experiment)

1. Build 64-bit CrossOver Wine (`scripts/build-wine.sh`)
2. Apply `patches/stage2-dwproton/misc/0009` + `0010` (int3 spoof + gate)
3. Swap into CrossOver (`scripts/swap-into-crossover.sh`)
4. Launch Endfield

**Expected Outcomes**:
- ✅ **Passes `0x6CD268`** → Root cause was dispatcher-readback branch computation; proceed to Stage 2
- ❌ **Still loops** → Isolated genuine macOS residual (exception delivery / memory layout); report to CodeWeavers with Bug 45083 reference

### Experiment E3: Memory Layout Fix (If E2 Fails)

Map the `0x6CD268` page as executable — test if protector's absolute jump target is valid on Linux but not macOS due to address space layout differences.

---

## Prior Art: WineHQ Bug 45083

A near-exact, documented-but-unfixed analog exists:

- **Bug 45083**: VMProtect 3.x 64-bit app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine with **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- **Status**: NEW, empty "Fixed by" field
- **Analyst conclusion**: *"incompatibility of the software protection scheme with Wine on macOS"*

This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly**.

---

## Implications for Project Roadmap

### Stage 1 (Critical Path — macOS Specific)

- **Blocker**: `EndfieldBase.dll` protector fault at `0x6CD268`
- **Fix Candidate**: dw-proton int3 `KiUser*Dispatcher` spoof
- **Status**: Under investigation ([12-stage1-protector-fault.md](12-stage1-protector-fault.md))

### Stage 2 (Deferred — dw-proton Port)

- **Blockers**: Missing `ntoskrnl` exports, timing, `KiUser*` detection
- **Fix**: Full dw-proton patch set (`b816be489`)
- **Status**: Staged in `patches/stage2-dwproton/`, **blocked behind Stage 1**

### Revised Milestone Order

1. ✅ Milestone 0: Environment inventory
2. ✅ Milestone 1: Capture real failure signature
3. ✅ Milestone 1b: Launcher path confirmation
4. 🔄 **Stage 1 experiments** (E1→E2→E3) — **CURRENT FOCUS**
5. ⏳ Milestone 4: Build/swap/sign pipeline proof
6. ⏳ Milestone 6: Port dw-proton patches (Stage 2)
7. ⏳ Milestone 7: Graphics/timing tuning

---

## Sources

| Source | Description |
|--------|-------------|
| [WineHQ Bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | Linux failure log with `ntoskrnl.exe.PsGetProcessImageFileName` |
| [dwproton Issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield CN failure with `PsGetProcessExitStatus` |
| [GE-Proton Issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | Fix identification commit `b816be489` |
| [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) | Prior art: VMProtect on macOS Wine |
| [Wine 5.10 Changelog](https://www.winehq.org/announce/5.10) | "Collided unwind" implementation |
| [TenProtect Detection Rules](https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md) | Protector identification |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [10-milestone-1-results.md](10-milestone-1-results.md) | Actual failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Deep dive into Stage 1 fault: hypotheses, experiments, root cause |
| [13-working-solution.md](13-working-solution.md) | Complete working solution (post-fix) |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of dw-proton fix |
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | ACE anti-cheat and Endfield specifics |

---

## Summary

| Question | Answer |
|----------|--------|
| **Does a Linux log exist that prompted the dw-proton fix?** | Yes — WineHQ 59411, dwproton #30, GE #433 |
| **Does that fix address OUR macOS crash?** | **No** — dw-proton fixes Stage 2; macOS fails at Stage 1 |
| **What is the macOS-specific blocker?** | `EndfieldBase.dll` execute-fault at `0x6CD268` → collided unwind → stack overflow |
| **Is there a known fix candidate?** | Yes — dw-proton's int3 `KiUser*Dispatcher` spoof (targets tpshell/Stage 1) |
| **Is this a kernel anti-cheat wall?** | **No** — downgraded by Milestone 1 evidence; it's a user-space protector compatibility bug |

---

*Last updated: 2026-07-14 | Based on primary source analysis from WineHQ, dw-proton, and GE-Proton issue trackers*

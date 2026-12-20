# FineWine — dwproton ACE Patches Documentation

## Overview

This documentation covers the **dwproton ACE patches** implementation for FineWine, enabling Arknights: Endfield to run on Apple Silicon Macs. These patches address the anti-cheat system (ACE — Anti-Cheat Expert) that blocks Windows games from running under Wine on macOS.

> **Status**: ✅ Implemented and verified. The patches enable Endfield to reach the login screen on macOS.

## Table of Contents

- [Overview](#overview)
- [ACE Anti-Cheat System](#ace-anti-cheat-system)
- [Patch Structure](#patch-structure)
- [Stage 1 Protector Fixes](#stage-1-protector-fixes)
- [Stage 2 dw-proton Patches](#stage-2-dwproton-patches)
- [Graphics and Performance](#graphics-and-performance)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

FineWine consists of two projects:

1. **FineWine (standalone)** — A menu bar app with its own Wine runtime. Runs many Windows games without CrossOver or Rosetta 2.
2. **FineWine Patcher** — Patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS.

The **dwproton patches** are the core technical solution that makes Endfield launchable on macOS. These patches were originally developed for Linux Proton (dwproton/Dawn Winery) and have been ported to CrossOver's Wine on macOS.

> **Note**: The patches enable the game to *launch* and reach the login screen. Full gameplay may require additional configuration.

---

## ACE Anti-Cheat System

### What is ACE?

- **ACE = Anti-Cheat Expert**, Tencent Games' anti-cheat system
- A **rebrand of TenProtect ("TP")**, renamed in 2021
- Ships with a **kernel driver** (`ACE-BASE.sys`) plus user-mode components
- Endfield uses a **user-mode-capable path** — the kernel driver is not hard-required, but ACE still probes the environment

### Architecture

```text
ACE Kernel Driver (ACE-BASE.sys)
       │
       ├──→ User-Mode Components (ACE-Service64.exe, ACE-Base64.dll)
       │
       └──→ Environment Probes (detects Wine/CrossOver)
```python

### Why macOS Was Harder Than Linux

| Factor | Linux (Proton) | macOS (CrossOver) |
|--------|----------------|-------------------|
| Wine Build | Native x86_64 | x86_64 under Rosetta 2 |
| ACE Detection | Tolerates Wine fingerprints | May fingerprint Rosetta environment |
| Kernel Driver | Not required (user-mode path) | Same user-mode path, different translation |
| int3 Hack | Compiles with `#ifdef __x86_64__` | Same guard, works on Rosetta build |

---

## Patch Structure

The dwproton patches are organized into families, each targeting specific ACE obstacles:

### Patch Family 1: em-backports (`ntoskrnl.exe` implementations)

**Author**: Etaash Mathamsetty  
**Purpose**: Implement/stub kernel functions ACE calls that stock Wine leaves unimplemented  
**Status**: ✅ All 18 functions confirmed present in Wine 11.0-7's `ntoskrnl.exe.spec`

| # | Function | Status |
|---|----------|--------|
| 0001 | `KeAcquireGuardedMutex` | implement |
| 0002 | `KeReleaseGuardedMutex` | implement |
| 0003 | `PsGetProcessSessionId` | implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `PsGetThreadProcess` | implement |
| 0006 | `KeRegisterBugCheckCallback` | stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub |
| 0009 | `MmGetVirtualForPhysical` | semi-stub |
| 0010 | `PsGetProcessImageFileName` | implement |
| 0011 | `SeLocateProcessImageName` | implement |
| 0012 | `PsReferencePrimaryToken` | implement |
| 0013 | `PsGetContextThread` | implement (no arch `#ifdef`) |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

### Patch Family 2: misc-dw (the HACKs)

**Mixed authors** — larger than earlier drafts stated

| # | Patch | Author | Purpose | Arch |
|---|-------|--------|---------|------|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| **0002** | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | **Ziia Shi** | **defeat ACE dispatcher probe** | **⚠️ x86_64 only** |
| **0003** | **gate the int3 hack** (`needs_int3_hack()`) | **NelloKudo** | **limit to Endfield procs + env override** | **⚠️ x86_64 only** |
| 0004 | `NtDelayExecution` relative-wait via QPC | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

### Critical Architecture Note

> **The int3 hack (patches 0002/0003) only compiles with `#ifdef __x86_64__`** — it works on x86_64 Wine under Rosetta 2 but would need a `brk #0`-style ARM equivalent for native arm64 CrossOver.

---

## Stage 1 Protector Fixes

### The VMProtect/TenProtect Protector Fault

**Problem**: Endfield's `EndfieldBase.dll` (Tencent TenProtect "tpshell") runs anti-debug/environment probes, then triggers an execute-fault at constant address `0x6CD268` inside its SEH handler. Under Wine on macOS, this creates a **collided unwind loop** → stack overflow → game relaunches.

**Root Cause** (from docs/12):

1. VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch)
2. Rosetta 2 raises an illegal-instruction fault on plain NOPs
3. CrossOver's `handle_cet_nop` had no `0F 1F` case
4. Each NOP fault re-enters the SEH handler repeatedly

### The Fix (patches/x64/stage1-macos/)

Two Rosetta 2 bug fixes in `dlls/ntdll/unix/signal_x86_64.c`:

#### Fix 1: `0F 1F` NOP Skip

```c
// Added case 0x1F to handle_cet_nop that decodes the multi-byte NOP's length
// and advances RIP past it. A 0F 1F /0 NOP has zero side effects, so skipping it
// is semantically exact and safe.
```text

**Result**: `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads.

#### Fix 2: Privileged Instruction (`mov rbx, cr3`) Classification

**Problem**: ACE kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. Under Rosetta 2, this raises an *invalid opcode* fault instead of the expected General Protection Fault (`#GP`), so Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE got the wrong exception code and aborted with "driver error 13".

**Fix**: In the illegal-instruction path, check the faulting instruction with Wine's `is_privileged_instr()`. If it's privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`, as on Linux.

**Result**: ACE's anti-VM check passes.

### Prior Art

- **WineHQ Bug 45083** — identical exception family on MetaTrader 5, runs fine on Linux Wine but faults on macOS Wine
- **Bug 34254** — same terminal signature, different root cause

---

## Stage 2 dw-proton Patches

### Applied Patch Set

The complete patch set applied to CrossOver 26.3's Wine 11.0:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

### The int3-stub Hack (Patch 0002/0003)

**Location**: `dlls/kernel32/module.c`

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/'))) name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\t\tint3\t\tint3\t\tint3");
}

# endif

```python

And in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```bash

**Mechanism**: ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them/probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

> **Note**: The `/* workaround for tpshell */` comment was in the *original* spoof patch and was **deleted** when the gate patch replaced it with `needs_int3_hack()`.

### The QPC Timing Fix (Patch 0004)

**Location**: `dlls/ntdll/unix/sync.c`

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

**Commit message**: *"Some applications are very timing sensitive."*  
**macOS concern**: Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in docs/08).

### em-backports Implementation

The 18 ntoskrnl functions are implemented in `dlls/ntoskrnl.exe/ntoskrnl.c` and exported via `dlls/ntoskrnl.exe/ntoskrnl.exe.spec`. Key implementations include:

- `KeAcquireGuardedMutex` → non-blocking acquire via `InterlockedCompareExchange`
- `PsGetCurrentThreadTeb` → `return NtCurrentTeb()`
- `KeGetProcessorNumberFromIndex` → validates against `KeQueryActiveProcessorCountEx`
- `ObDereferenceObjectDeferDelete` → `ObDereferenceObject(obj)` (direct deref is faithful semi-stub)

---

## Graphics and Performance

### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch flag** | `-force-d3d11` (the launcher's **Launch with DirectX 11**) |
| **GPTK4** | Optional; upgrades D3DMetal backend only, DXMT doesn't use it |
| **Upscaling** | **TAAU** or

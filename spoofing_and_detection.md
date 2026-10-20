# Spoofing & Detection — Engineering Reference

> **Status:** ✅ Working solution documented. This page covers the anti-cheat compatibility layer that lets **Arknights: Endfield** pass ACE (Anti-Cheat Expert) on Apple Silicon macOS under CrossOver Wine.

---

## Table of Contents

1. [Overview](#overview)
2. [The Three Blockers](#the-three-blockers)
3. [Rosetta 2 Signal Handling Fixes](#rosetta-2-signal-handling-fixes)
4. [dw-proton Anti-Cheat Port](#dwproton-anti-cheat-port)
5. [ACE-CORE Regression Handling](#acecore-regression-handling)
6. [Surgical Module Swap Architecture](#surgical-module-swap-architecture)
6. [Dynamic Linker RPATH Correction](#dynamic-linker-rpath-correction)
7. [Graphics Translation Pipeline](#graphics-translation-pipeline)
8. [Practical Deployment Guide](#practical-deployment-guide)
9. [Troubleshooting](#troubleshooting)
10. [References](#references)

---

## Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS through CrossOver. Three independent layers blocked it:

| Layer | What blocks it | How we solve it |
|---|---|---|
| **Protector armor** (`EndfieldBase.dll`) | VMProtect/TenProtect "tpshell" emits multi-byte `0F 1F` NOPs that Rosetta 2 rejects as illegal instructions | Rosetta 2 NOP-skip fix in `signal_x64.c` |
| **ACE anti-cheat** (`ACE-BASE.sys`) | Reads `mov rbx, cr3` as an anti-VM probe; mis-classifies under Rosetta → driver error 13 | Rosetta privileged-instruction fix + int3 dispatcher spoof + ntoskrnl backports + QPC timing |
| **Graphics translation** | Unity IL2CPP rendering via D3DMetal/DXMT | Surgical module swap + LC_RPATH injection |

This page documents the **anti-cheat spoofing and detection** work in detail — the Rosetta 2 fixes, the dw-proton port, the ACE-CORE regression handling, and the surgical module swap architecture.

> **Scope note:** This project does **NOT** bypass anticheat. It adjusts the CrossOver environment so Endfield's own ACE services run uninterrupted. See [13-working-solution.md](project-information/13-working-solution.md) for the full solution narrative.

---

## The Three Blockers

### Blocker 1: VMProtect / TenProtect Protector Armor

`EndfieldBase.dll` (the game's protected base, ~35 MB image with a 27 MB VM section) runs heavy anti-debug probes via `NtQueryInformationProcess`, then jumps to a constant absolute address `0x6CD268` that is **unmapped on macOS**. Under Wine's exception dispatch, the protector's SEH handler re-enters itself repeatedly — collided unwind loop → stack overflow → infinite relaunch loop.

**Root cause:** Rosetta 2 raises an illegal-instruction fault on a plain multi-byte `0F 1F` NOP. Wine's `segv_handler` already has a hack (`handle_cet_nop`) for `0F 1E` (CET-space NOPs) but **no case for `0F 1F`**.

### Blocker 2: ACE Anti-Cheat Expert

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`), which expects standard NT kernel exports. On real x86 hardware or Linux KVM/Wine, executing `mov rbx, cr3` (CR3 read) causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, however, `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`, so Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` — ACE receives the wrong exception code and aborts with **"driver error 13"**.

Additionally, ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QPC spin loops avoids anti-cheat timeouts.

### Blocker 3: Graphics Translation

Unity IL2CPP rendering requires DirectX 11 → Metal translation. CrossOver's graphics backend selection mechanism (`cxcompatdb.so`) must load correctly, which depends on `ntdll.so` carrying the proper `@rpath` so `libgnutls.30.dylib` resolves. Without this, D3DMetal silently fails and the game falls back to wined3d (Vulkan renderer), producing error `80004005`.

---

## Rosetta 2 Signal Handling Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This results in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loads.

- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// In segv_handler(), TRAP_x86_PRIVINFLT case:
if (faulting_opcode == 0x0F && faulting_opcode2 == 0x1F) {
    // Decode instruction length: modrm + optional SIB + displacement
    // Advance RIP past the full instruction
    // Skip the fault — the NOP has no side effects
}
```text

- **Result:** VMProtect executes smoothly without crashing. This is exact parity with working Linux/dw-proton.

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** ACE's kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In segv_handler(), TRAP_x86_PRIVINFLT case:
if (is_privileged_instr(faulting_opcode)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION (matching Linux behavior)
    // instead of EXCEPTION_ILLEGAL_INSTRUCTION
} else {
    // Default path: existing handling
}
```python

- **Result:** ACE's anti-VM check passes completely.

> **Prior art:** WineHQ Bug 45083 — a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the identical exception family. This confirms our fault is a known class (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and never solved publicly.

---

## dw-proton Anti-Cheat Port

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0. The fix commit is `b816be489049a10453b470c6a12dcf552ea41773` ("4 misc patches imported from upstream wine").

### Patch Family 1: `ntoskrnl.exe` Backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| Function | Implementation |
|---|---|
| `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` | Real implementation (non-blocking acquire via `InterlockedCompareExchange`) |
| `PsGetProcessSessionId` | Real implementation |
| `PsGetProcessCreateTimeQuadPart` | Real implementation |
| `PsGetThreadProcess` | Real implementation |
| `PsGetProcessImageFileName` | Real implementation |
| `SeLocateProcessImageName` | Real implementation |
| `PsReferencePrimaryToken` | Real implementation (open token + `ObReferenceObjectByHandle`) |
| `KeRegisterBugCheckCallback` / `KeRegisterBugCheckReasonCallback` / `KeDeregisterBugCheckReasonCallback` | Stubs |
| `MmGetVirtualForPhysical` | Semi-stub |
| `MmGetPhysicalMemoryRanges` | Real implementation (2-range array with byte base address) |
| `PsGetContextThread` | Thunk around helper |
| `KeCapturePersistentThreadState` | Stub |
| `PsGetCurrentThreadTeb` | Returns `NtCurrentTeb()` |
| `KeTryToAcquireGuardedMutex` | Non-blocking acquire |
| `KeSetSystemGroupAffinityThread` / `KeRevertToUserGroupAffinityThread` | Query/set thread group affinity via `NtQuery/SetInformationThread` |
| `KeIpiGenericCall` | Synchronous fallback `return fn(ctx)` |
| `ObDereferenceObjectDeferDelete` | `ObDereferenceObject(obj)` |
| `KeGetCurrentIrql` | Returns `0` |

### Patch Family 2: `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c
// In dlls/kernel32/module.c, get_proc_address():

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
    asm("int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Mechanism:** tpshell reads the dispatcher addresses and computes a branch target from their contents/address. Under Wine, the derived target is wrong (the shape of `0x6CD268`). The int3 stub short-circuits that computation with a controlled breakpoint the protector expects to catch in its own SEH.

> **Architecture portability:** This patch is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build. A native arm64 CrossOver would not include it. Target an x86_64 CrossOver base under Rosetta 2.

### Patch Family 3: `NtDelayExecution` via QPC (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

```c
// In dlls/ntdll/unix/sync.c, relative-wait branch:
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  /* QPC 100ns ticks -> us */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

> **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md)).

---

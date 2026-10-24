# dwproton ACE Patches

> **Status:** Research & inventory — patch-level reference for the dw-proton anti-cheat port.
> This page documents the **exact Wine patches** that make Arknights: Endfield launch under Linux dw-proton, and what this project ports from them. For the macOS-specific stage-1 protector fix, see [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

## Overview

The dw-proton project (Dawn Winery) solved Arknights: Endfield's ACE anti-cheat execution under Proton. This project ports those patches to CrossOver's Wine 11.0. The fix was identified by GE-Proton's maintainer as dw-proton commit `b816be489049a10453b470c6a12dcf552ea41773` — described as "4 misc patches imported from upstream wine."

## Patch Inventory

The dw-proton fix consists of three patch families:

### 1. ntoskrnl.exe em-backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. These backports implement/stub the missing functions:

| # | Function | Status | Purpose |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex primitives |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex primitives |
| 0003 | `PsGetProcessSessionId` | implement | Process metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process metadata |
| 0005 | `PsGetThreadProcess` | implement | Thread/process tracking |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check callbacks |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check callbacks |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Bug check callbacks |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Memory management |
| 0010 | `PsGetProcessImageFileName` | implement | Process identification |
| 0011 | `SeLocateProcessImageName` | implement | Process identification |
| 0012 | `PsReferencePrimaryToken` | implement | Token & security |
| 0013 | `PsGetContextThread` | implement | Thread context |
| 0014 | `create_process_object` fix | fix | Process creation |
| 0015 | `SeLocateProcessImageName` follow-up | fix | Process identification |
| 0016 | `KeCapturePersistentThreadState` | stub | Thread state |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Memory ranges |
| 0018 | `PsGetProcessPeb` | implement | Process environment block |

### 2. KiUser*Dispatcher int3 spoof (kernel32.dll)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1)
    {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/')))  name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

**Key details:**
- Guarded by `#ifdef __x86_64__` — only compiles into x86_64 Wine builds
- Gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`
- Can be force-enabled with `PROTON_ENABLE_INT3_HACK=1`

### 3. NtDelayExecution via QPC timing (ntdll.so)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```python

## Architecture Portability

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|---|---|---|
| int3 hack | ✅ compiles (`#ifdef __x86_64__` satisfied) | ❌ compiles out entirely |
| `NtDelayExecution` QPC | ✅ portable | ✅ portable |
| em-backports (all 18) | ✅ portable C | ✅ portable C |
| wdfldr / KeGetCurrentIrql / misc | ✅ portable | ✅ portable |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists.

## Patch Locations

The patches are staged in this project at:

- **Stage 1 (macOS-specific):** [`patches/stage1-macos/`](../patches/stage1-macos/) — the two Rosetta 2 signal handling fixes
- **Stage 2 (dw-proton port):** [`patches/stage2-dwproton/`](../patches/stage2-dwproton/) — the em-backports and misc patches

## Key Identifiers

```text
Fix commit:      dwproton b816be489049a10453b470c6a12dcf552ea41773
Wine fork:        dawn.wine/dawn-winery/wine-dwproton.git (branch: base)
Release pin:      11.0-7 → wine submodule e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
Env override:     PROTON_ENABLE_INT3_HACK=1
Files:            dlls/kernel32/module.c        (int3 hack)
                  dlls/ntdll/unix/sync.c        (NtDelayExecution QPC)
                  dlls/ntoskrnl.exe/ntoskrnl.c  (em-backports)
                  dlls/ntoskrnl.exe/ntoskrnl.exe.spec  (exports)
Contributors:     Etaash Mathamsetty (em-backports, NtDelayExecution QPC);
                  Ziia Shi / mkrsym1 (int3 spoof); NelloKudo (gating, wintrust, reorg)
```text

## Related Documentation

- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) — What ACE is and how Endfield ships it
- [13-working-solution.md](13-working-solution.md) — The complete working solution with all patches applied
- [14-ace-core-regression.md](14-ace-core-regression.md) — The Oct 2026 ACE-CORE regression and its fix
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — The macOS-specific stage-1 protector fault
- [patches/README.md](../patches/README.md) — Full patch inventory and licensing information

## Sources

- dw-proton fix commit: <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch>
- dw-proton Wine fork: <https://dawn.wine/dawn-winery/wine-dwproton>
- dw-proton GitHub mirror: <https://github.com/dawn-winery/dwproton-mirror>
- Wine-fork proxy mirror: <https://github.com/NelloKudo/wine-dwproton>
- GE-Proton issue #433: <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- Etaash-mathamsetty/wine-ntoskrnl: <https://github.com/Etaash-mathamsetty/wine-ntoskrnl>
- Valve Proton issue #9331: <https://github.com/ValveSoftware/Proton/issues/9331>
- Wine MR 2044: <https://gitlab.winehq.org/wine/wine/-/merge_requests/2044>
- Wine bug 49224: <https://bugs.winehq.org/show_bug.cgi?id=49224>
- dw-proton issue #30: <https://dawn.wine/dawn-winery/dwproton/issues/30>
- xia0ji233 ACE RE: <https://xia0ji233.github.io/2026/03/05/Game7/index.html>
- LaggyTMD/nte-driver-analysis: <https://github.com/LaggyTMD/nte-driver-analysis>

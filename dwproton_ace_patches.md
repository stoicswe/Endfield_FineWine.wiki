# dw-proton ACE Patches — Technical Reference

> **Part of:** [How It Works](../README.md#how-it-works) → [Technical Architecture](technical.md#3-the-anti-cheat-port-from-linux-dw-proton)
>
> This page documents the exact Wine patches ported from the **dw-proton (Dawn Winery)** project that enable the **ACE (Anti-Cheat Expert)** anti-cheat to initialize under Wine. These patches form **Stage 2** of the Endfield_FineWine compatibility layer.

---

## Overview

The [dw-proton](https://dawn.wine/) project (Dawn Winery) maintains a Proton fork focused on gacha/anti-cheat titles. Their fix for **Arknights: Endfield** was identified by GE-Proton maintainers in [issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) as commit **`b816be489049a10453b470c6a12dcf552ea41773`** — *"4 misc patches imported from upstream wine"* (actually 12+ patches across two families).

Endfield_FineWine ports these patches to **CrossOver's Wine 11.0** (CrossOver 26.3), resolving conflicts against the `win32on64` fork and adapting them for **x86_64 under Rosetta 2** on Apple Silicon.

> **Source location in this repo:** `patches/x64/stage2-dwproton/`
>
> **Upstream Wine fork:** `dawn.wine/dawn-winery/wine-dwproton.git` (branch `base`, submodule pinned at `e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6` for release `11.0-7`)

---

## Patch Family 1 — `em-backports` (ntoskrnl.exe implementations)

**Author:** Etaash Mathamsetty  
**Characteristics:** Plain portable C, **no architecture guards** — compiles on x86_64 and arm64 alike.  
**Purpose:** Implement/stub the `ntoskrnl.exe` kernel exports that ACE's driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls during initialization. Stock Wine leaves these unimplemented, causing `"wine: Call from … to unimplemented function ntoskrnl.exe.<name>, aborting"`.

All 18 patches confirmed present in dw-proton `11.0-7`'s `ntoskrnl.exe.spec`.

| # | Patch File | Function | Type | Notes |
|---|---|---|---|---|
| 0001 | `0001-ntoskrnl-Implement-KeAcquireGuardedMutex.patch` | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire |
| 0002 | `0002-ntoskrnl-Implement-KeReleaseGuardedMutex.patch` | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| 0003 | `0003-ntoskrnl-Implement-PsGetProcessSessionId.patch` | `PsGetProcessSessionId` | Implement | Session ID query |
| 0004 | `0004-ntoskrnl-Implement-PsGetProcessCreateTimeQuadPart.patch` | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `0005-ntoskrnl-Implement-PsGetThreadProcess.patch` | `PsGetThreadProcess` | Implement | Thread → process |
| 0006 | `0006-ntoskrnl-Stub-KeRegisterBugCheckCallback.patch` | `KeRegisterBugCheckCallback` | Stub | Bug check callback |
| 0007 | `0007-ntoskrnl-Stub-KeRegisterBugCheckReasonCallback.patch` | `KeRegisterBugCheckReasonCallback` | Stub | Reason callback |
| 0008 | `0008-ntoskrnl-Stub-KeDeregisterBugCheckReasonCallback.patch` | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister callback |
| 0009 | `0009-ntoskrnl-Semi-stub-MmGetVirtualForPhysical.patch` | `MmGetVirtualForPhysical` | Semi-stub | Physical → virtual |
| 0010 | `0010-ntoskrnl-Implement-PsGetProcessImageFileName.patch` | `PsGetProcessImageFileName` | Implement | **Exact 59411 blocker** |
| 0011 | `0011-ntoskrnl-Implement-SeLocateProcessImageName.patch` | `SeLocateProcessImageName` | Implement | Image name lookup |
| 0012 | `0012-ntoskrnl-Implement-PsReferencePrimaryToken.patch` | `PsReferencePrimaryToken` | Implement | Token reference |
| 0013 | `0013-ntoskrnl-Implement-PsGetContextThread.patch` | `PsGetContextThread` | Implement | No `#ifdef __x86_64__` |
| 0014 | `0014-ntoskrnl-Fix-create_process_object.patch` | `create_process_object` | Fix | **Only process-creation patch** — most likely to conflict with CrossOver's tree |
| 0015 | `0015-ntoskrnl-Fix-SeLocateProcessImageName-followup.patch` | `SeLocateProcessImageName` | Fix | Follow-up fix |
| 0016 | `0016-ntoskrnl-Stub-KeCapturePersistentThreadState.patch` | `KeCapturePersistentThreadState` | Stub | Thread state capture |
| 0017 | `0017-ntoskrnl-Implement-MmGetPhysicalMemoryRanges.patch` | `MmGetPhysicalMemoryRanges` | Implement | Memory ranges |
| 0018 | `0018-ntoskrnl-Implement-PsGetProcessPeb.patch` | `PsGetProcessPeb` | Implement | PEB pointer |

> **Superset reference:** The related [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all present in dw-proton. If milestone testing reveals a missing ntoskrnl function, pull from there.

### Key Implementation: `create_process_object` Fix (0014)

This is the **only process-creation patch** in the set and the most likely to conflict with CrossOver's `winecx` tree. It modifies `dlls/ntoskrnl.exe/ntoskrnl.c` to adjust how the kernel process object is initialized for ACE's driver.

```c
// Simplified representation of the fix
NTSTATUS create_process_object(PEPROCESS *Process, ...)
{
    // ... existing setup ...
    
    // dw-proton addition: ensure fields ACE's driver expects are populated
    Process->Peb = PsGetProcessPeb(Process);
    Process->SessionId = PsGetProcessSessionId(Process);
    
    // ... rest of initialization ...
}
```html

---

## Patch Family 2 — `misc-dw` (the HACKs)

**Mixed authors.** Larger than earlier documentation stated — not just the int3 hack + `NtDelayExecution`. These are **runtime behavior modifications** gated to Endfield processes.

| # | Patch File | Author | Purpose | Architecture |
|---|---|---|---|---|
| 0001 | `0001-mmdevapi-Allow-winealsa-under-PROTON_USE_WINE.patch` | dw | ALSA driver under env flag | Portable |
| 0002 | `0002-kernel32-Int3-stub-spoof-of-KiUserApcDispatcher-KiUserCallbackDispatcher.patch` | Ziia Shi | **Defeat ACE dispatcher probe** | ⚠️ **x86_64 only** |
| 0003 | `0003-kernel32-Gate-the-int3-hack-needs_int3_hack.patch` | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | `0004-ntdll-NtDelayExecution-relative-wait-via-QPC.patch` | Etaash Mathamsetty | Timing sensitivity fix | Portable |
| 0005 | `0005-wdfldr-Add-stub-dll.patch` | dw | WDF loader stub | Portable |
| 0006 | `0006-wdfldr-Semi-implement-WdfVersionBind.patch` | dw | WDF bind | Portable |
| 0007 | `0007-wdfldr-Populate-WdfDriverMiniportUnload-table.patch` | dw | WDF table | Portable |
| 0008 | `0008-ntoskrnl-Stub-KeGetCurrentIrql.patch` | dw | IRQL stub | Portable |
| 0009 | `0009-win32u-Fix-NtUserEnableMouseInPointer.patch` | dw | Mouse-in-pointer | Portable |
| 0010 | `0010-kernelbase-HACK-delay-return-for-VersionService.exe.patch` | dw | Timing HACK (process-gated) | Portable |
| 0011 | `0011-ntdll-Stop-unwinding-on-access-violation.patch` | dw | AV unwind fix | Portable |
| 0012 | `0012-winex11-Skip-some-overlay-windows.patch` | dw | Overlay skip | Portable (X11-only, **macOS-irrelevant**) |

> **Note on `wdfldr.sys` stubs (0005–0007):** The Windows Driver Framework loader is what a driver like `ace-base.sys` would bind against. These stubs provide the minimal WDF surface ACE expects.

---

## Patch A — The int3-Stub Hack (Verbatim from `11.0-7`) ⭐

**File:** `dlls/kernel32/module.c`  
**Status:** **Load-bearing, architecture-fragile** — the single most Endfield-specific fix.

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
        if ((p = wcsrchr(name, L'/')))  name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;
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

**Hook point in `get_proc_address()`:**

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```javascript

### Mechanism

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them / probe the environment (the original patch carried the comment `/* workaround for tpshell */` — **removed in current code** when the gate patch replaced it). Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

### Gating (Critical for Porting)

| Gate | Value |
|---|---|
| Process name match | `Endfield.exe` **OR** `EM-Win64-Shipping.exe` (via `wcsicmp`) |
| Environment override | `PROTON_ENABLE_INT3_HACK=1` |
| Architecture guard | `#ifdef __x86_64__` — **only compiles into x86_64 Wine** |

> ⚠️ **Corrections vs. earlier drafts:**
> - The `/* workaround for tpshell */` comment is **NOT in current code** — it was in the original spoof patch (Ziia Shi, 2026-01-20) and **deleted** when the gate patch (NelloKudo, 2026-01-24) introduced `needs_int3_hack()`.
> - The very first `b816` version gated on `Endfield.exe` only with no env override; both were added later.

---

## Patch C — `NtDelayExecution` via QPC (Verbatim)

**File:** `dlls/ntdll/unix/sync.c`  
**Author:** Etaash Mathamsetty  
**Commit message:** *"Some applications are very timing sensitive."*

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
```sql

Replaces relative (negative) waits with a high-resolution **QueryPerformanceCounter busy-wait** instead of `NtQuerySystemTime`. Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [risks](../project-information/08-risks-unknowns-open-questions.md)).

---

## The Wintrust Bypass — Real, But Removed (and macOS-Irrelevant)

**Historical patch:** `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch` (author NelloKudo, 2025-12-31, *"based on a patch from Lily; fixes DNA crashing at startup"*)

- Added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`
- In `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `...winewayland.drv`, **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.
- **This was the only anti-cheat *detection-evasion* patch dwproton ever carried.**
- Renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified **absent** in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches for `needs_wintrust_fixes`/`winewayland`).
- ⚠️ **macOS-irrelevant regardless:** targets `winex11.drv` / `winewayland.drv`. CrossOver on macOS uses **`winemac.drv`**. If an analogous

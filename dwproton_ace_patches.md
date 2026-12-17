# dw-proton ACE Patches

> **Status:** ✅ Ported and integrated into FineWine
> **Location:** `patches/x64/stage2-dwproton/` and `patches/ARM/stage2-dwproton/`
> **Upstream:** [dw-proton (Dawn Winery)](https://dawn.wine/dawn-winery/dwproton) — Linux Proton fork for gacha games

---

## Overview

The **dw-proton ACE patches** are a set of Wine patches originally developed for the [dw-proton](https://dawn.wine/dawn-winery/dwproton) project (a Proton fork by Dawn Winery) that enable **Arknights: Endfield** to run under Wine on Linux by satisfying the **ACE (Anti-Cheat Expert)** anti-cheat's kernel API requirements and defeating its environment probes.

FineWine ports these patches to **CrossOver on macOS** (x86_64 under Rosetta 2 and experimental ARM64) so that Endfield's ACE anti-cheat initializes and runs uninterrupted.

> [!NOTE]
> These patches **do not bypass anti-cheat**. They implement missing Windows kernel functions and adjust exception delivery so that ACE's own checks pass — the same compatibility approach as Valve's Proton on Linux.

---

## Patch Families

The dw-proton fix (commit [`b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773)) consists of three load-bearing patch families, plus a historical fourth that was removed.

| Family | Folder | Patches | Purpose |
|--------|--------|---------|---------|
| **em-backports** | `stage2-dwproton/em-backports/` | 17 | Implement/stub `ntoskrnl.exe` exports ACE's kernel driver calls |
| **misc-dw** | `stage2-dwproton/misc/` | 12 | Int3 dispatcher spoof, `NtDelayExecution` QPC timing, WDF stubs, other HACKs |
| **ace-core** | `stage2-dwproton/ace-core/` | 20 | Support for the October 2026 `ACE-CORE*.sys` driver (added later) |
| ~~wintrust bypass~~ | *(removed)* | 1 | Signature-check bypass for `winex11.drv`/`winewayland.drv` — **dropped upstream, macOS-irrelevant** |

---

## 1. em-backports — `ntoskrnl.exe` Implementations

**Author:** Etaash Mathamsetty  
**Architecture:** Portable C (no `#ifdef __x86_64__` guards)  
**Target:** ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) probes `ntoskrnl.exe` for standard NT kernel exports that stock Wine leaves unimplemented.

| # | Patch | Function | Type |
|---|-------|----------|------|
| 0001 | `KeAcquireGuardedMutex` | Guarded mutex acquire | Implement |
| 0002 | `KeReleaseGuardedMutex` | Guarded mutex release | Implement |
| 0003 | `PsGetProcessSessionId` | Process session ID | Implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Process creation time | Implement |
| 0005 | `PsGetThreadProcess` | Thread → process | Implement |
| 0006 | `KeRegisterBugCheckCallback` | Bug check callback | Stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | Bug check reason callback | Stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Deregister reason callback | Stub |
| 0009 | `MmGetVirtualForPhysical` | Virtual for physical | Semi-stub |
| 0010 | `PsGetProcessImageFileName` | Process image name | Implement |
| 0011 | `SeLocateProcessImageName` | Locate process image name | Implement |
| 0012 | `PsReferencePrimaryToken` | Reference primary token | Implement |
| 0013 | `PsGetContextThread` | Get thread context | Implement |
| 0014 | `create_process_object` fix | Process object creation | Fix |
| 0015 | `SeLocateProcessImageName` follow-up | Locate process image name | Fix |
| 0016 | `KeCapturePersistentThreadState` | Capture thread state | Stub |
| 0017 | `MmGetPhysicalMemoryRanges` | Physical memory ranges | Implement |
| 0018 | `PsGetProcessPeb` | Process PEB | Implement |

> **Key conflict point:** Patch 0014 (`create_process_object` fix) modifies `dlls/ntoskrnl.exe/ntoskrnl.c` and is the **most likely to conflict** with CrossOver's `win32on64` fork.

---

## 2. misc-dw — The HACKs

**Mixed authors** — includes the two most Endfield-specific fixes.

| # | Patch | Author | Purpose | Architecture |
|---|-------|--------|---------|--------------|
| 0001 | `mmdevapi` allow winealsa | dw | ALSA driver under env flag | Portable |
| 0002 | **int3-stub spoof** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` QPC** | Etaash Mathamsetty | Timing sensitivity | Portable |
| 0005 | `wdfldr.sys` stub dll | dw | WDF loader stub | Portable |
| 0006 | `wdfldr.sys` `WdfVersionBind` | dw | WDF bind | Portable |
| 0007 | `wdfldr.sys` miniport table | dw | WDF table | Portable |
| 0008 | `ntoskrnl.exe` `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| 0009 | `win32u` `NtUserEnableMouseInPointer` | dw | Mouse in pointer | Portable |
| 0010 | `kernelbase` delay for `VersionService.exe` | dw | Timing HACK (process-gated) | Portable |
| 0011 | `ntdll` stop unwinding on AV | dw | AV unwind fix | Portable |
| 0012 | `winex11` skip overlay windows | dw | Overlay (X11-only, **macOS-irrelevant**) | Portable |

---

### Patch A — int3-Stub Spoof (Verbatim from dw-proton 11.0-7) ⭐

**File:** `dlls/kernel32/module.c`  
**Mechanism:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe.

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
{ asm("int3\n\t" "int3\n\t" "int3\n\t" "int3\n\t"); }

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```python

**Gate:** Matches `Endfield.exe` **OR** `EM-Win64-Shipping.exe` plus `PROTON_ENABLE_INT3_HACK=1`.

> ⚠️ **Critical macOS caveat:** Guarded by `#ifdef __x86_64__` — **only compiles into an x86_64 Wine build**. A native arm64 CrossOver Wine would **not** contain this fix. FineWine's x86_64-under-Rosetta build satisfies this.

---

### Patch C — `NtDelayExecution` Relative Wait via QPC (Verbatim)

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

> ⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge.

---

## 3. ace-core — ACE-CORE Driver Support (October 2026+)

**Added after** the October 2026 game update replaced `ACE-BASE.sys` with `ACE-CORE*.sys`.  
**Location:** `patches/x64/stage2-dwproton/ace-core/` (20 patches, 0001–0020)

Key patches ported from the downstream fork [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield):

| # | Ported As | Downstream ID | What It Fixes |
|---|-----------|---------------|---------------|
| 1 | `ace-core/0003` | `dwproton/0004` (`09a9cb034e`) | **`KeBugCheckEx 0x65636157`** — sets bits 48–63 of `DriverInit` return address so ACE's "invoked by kernel?" check passes |
| 2 | `ace-core/0007` | `macos/0007` | ACE-CORE scans for `lsass.exe`; adds stub `lsass.exe` + starts it from `wineboot` |
| 3 | `ace-core/0005` | `dwproton/0006` | `MmCopyMemory` stub + `MM_COPY_ADDRESS` |
| 4 | `ace-core/0004` | `dwproton/0005` | `DriverExtension->ServiceKeyName` = bare service name |
| 5 | `ace-core/0002` | `upstream/0006` | Driver security cookie after relocation |
| 6 | `ace-core/0006` | `macos/0005` | Real `PsGetProcessExitStatus` (was `@ stub`) |
| 7 | `ace-core/0010` | `dwproton/0007` | Keep section views mapped while locked MDL uses them |
| 8 | `ace-core/0014` | `dwproton/0008` | `PsGetContextThread` thunk (without it: bugcheck before login) |
| 9 | `ace-core/0015` | — | Real `ObRegisterCallbacks` dispatch (cross-process handle ops) |
| 10 | `ace-core/0017` | — | Process/thread notify routines (experimental) |
| … | … | … | Parity stubs, em-backports alignment, load-image notify, etc. |

> **Status (2026-12-10):** Game playable; the background `"Tace"` watchdog (`KeBugCheckEx 0x65636154`) still fires but is cosmetic — user-mode ACE keeps the game running. See [14-ace-core-regression.md](14-ace-core-regression.md).

---

## 4. The Removed Wintrust Bypass (Historical)

**Patch:** `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`  
**Author:** NelloKudo (based on a patch from Lily)  
**Action:** In `WINTRUST_DefaultVerify`, when the verified file was `winex11.drv` or `winewayland.drv`, forced `err = 0` — skipping signature verification.

- **Renamed** to `0002-misc/0008` in commit `b816`
- **Dropped entirely** — verified absent in dw-proton 11.0-7
- **macOS-irrelevant:** Targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv`
- **Significance:** This was dw-proton's **only** detection-evasion patch. Its removal means dw-proton does **no** `wine_get_version`/registry hiding — ACE tolerates Wine's fingerprints on Linux.

---

## Architecture Portability

| Patch | x86_64 under Rosetta (CrossOver) | Native arm64 CrossOver |
|-------|----------------------------------|------------------------|
| int3 hack (misc 0002/0003) | ✅ Compiles (`#ifdef __x86_64__` satisfied) | ❌ **Compiles out entirely** — `asm("int3")` meaningless on ARM |
| `NtDelayExecution` QPC (misc 0004) | ✅ Portable | ✅ Portable |
| em-backports (all 18) | ✅ Portable C | ✅ Portable C |
| wdfldr / KeGetCurrentIrql / misc | ✅ Portable | ✅ Portable (winex11 overlay moot) |
| ace-core series | ✅ Portable | ✅ Portable (but int3 hack missing) |

**Bottom line:** Target **x86_64 CrossOver under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. Native arm64 keeps em-backports and QPC fix but **loses the int3 spoof**, which may be essential for ACE.

---

## Integration in FineWine

### Patch Application Order

`scripts/build-wine.sh apply` applies patches in this sequence:

1. `stage2-dwproton

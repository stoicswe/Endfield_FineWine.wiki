# dw-proton ACE Patches — Technical Documentation

> **Part of the [How It Works](../How-It-Works) section** | **Source:** [`project-information/02-dwproton-ace-patches.md`](../../project-information/02-dwproton-ace-patches.md)

---

## Overview

The **dw-proton** project (Dawn Winery) is a Linux Proton fork that solved **Anti-Cheat Expert (ACE)** execution for *Arknights: Endfield* on Linux. This document provides a complete patch-level inventory of the dw-proton ACE fixes that were ported to CrossOver Wine for macOS.

**Key facts:**
- **Source:** dw-proton release `11.0-7` (Wine submodule pinned at commit `e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6`)
- **Fix commit:** `b816be489049a10453b470c6a12dcf552ea41773` (NelloKudo, 2026-01-26)
- **Wine fork:** `dawn.wine/dawn-winery/wine-dwproton.git` (branch: `base`)
- **Accessible mirrors:** [dawn-winery/dwproton-mirror](https://github.com/dawn-winery/dwproton-mirror) · [NelloKudo/wine-dwproton](https://github.com/NelloKudo/wine-dwproton)

> ⚠️ **Important:** The `patches/wine/` folder **no longer exists** in dw-proton (deleted between releases `11.0-1` and `11.0-2`). All Wine patches were baked as commits into the `wine-dwproton` submodule fork. To get the patches, diff the `wine-dwproton` `base` branch against its upstream Wine base.

---

## Patch Families

### Family 1: `em-backports` — `ntoskrnl.exe` Implementations

**Author:** Etaash Mathamsetty  
**Characteristics:** Plain portable C, no architecture guards. These satisfy ACE's kernel driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented.

All 18 confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`.

| # | Function | Type | Notes |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | Implement | Guarded mutex primitive |
| 0002 | `KeReleaseGuardedMutex` | Implement | Guarded mutex primitive |
| 0003 | `PsGetProcessSessionId` | Implement | Process/session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `PsGetThreadProcess` | Implement | Thread → process lookup |
| 0006 | `KeRegisterBugCheckCallback` | Stub | Bug check callbacks |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callbacks |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister reason callbacks |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub | Memory translation |
| 0010 | `PsGetProcessImageFileName` | Implement | Process image name |
| 0011 | `SeLocateProcessImageName` | Implement | Locate process image |
| 0012 | `PsReferencePrimaryToken` | Implement | Token & security |
| 0013 | `PsGetContextThread` | Implement | Thread context (no arch `#ifdef`) |
| 0014 | `create_process_object` fix | Fix | In `dlls/ntoskrnl.exe/ntoskrnl.c` — **only process-creation patch** |
| 0015 | `SeLocateProcessImageName` follow-up | Fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | Stub | Thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | Implement | Process PEB access |

> **Superset reference:** The related [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all in dw-proton. If milestone 1 reveals an ntoskrnl function dw-proton doesn't cover, pull from there.

---

### Family 2: `misc-dw` — The HACKs

**Mixed authors.** Larger than earlier drafts stated — not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Architecture |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | Portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing-sensitivity | Portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | Portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | Portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | Portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | Portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | Portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | Portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | Overlay | Portable (X11-only, **macOS-irrelevant**) |

> **Note:** The `wdfldr.sys` stubs (0005–0007) are the WDF loader that a driver like `ace-base.sys` would bind against. The second process-gated timing HACK (`VersionService.exe`, 0010) alongside the int3 gate is worth watching if ACE stalls under CrossOver.

---

## Critical Patches — Verbatim Source

### Patch A: int3-Stub Hack (Most Endfield-Specific)

**File:** `dlls/kernel32/module.c`  
**Architecture:** ⚠️ **x86_64 only** (`#ifdef __x86_64__`)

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

**In `get_proc_address()`:**
```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```javascript

**Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

> ⚠️ **Corrections vs. earlier drafts:**
> - The `/* workaround for tpshell */` comment is **NOT in current code** — it was in the original spoof patch (Ziia Shi, 2026-01-20) and **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`.
> - The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**.

---

### Patch C: `NtDelayExecution` via QPC

**File:** `dlls/ntdll/unix/sync.c`  
**Author:** Etaash Mathamsetty  
**Architecture:** Portable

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

**Commit message:** *"Some applications are very timing sensitive."*  
⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge.

---

### The Wintrust Bypass — Real, But Removed (macOS-Irrelevant)

**Historical patch:** `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`  
**Author:** NelloKudo (2025-12-31), based on a patch from Lily

- Added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`
- In `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

**Status:**
- This was **the only anti-cheat detection-evasion patch dw-proton ever carried**
- Renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified **absent** in `11.0-7`
- ⚠️ **macOS-irrelevant regardless:** targets `winex11.drv` / `winewayland.drv`; CrossOver uses **`winemac.drv`**

---

## What dw-proton Does NOT Have

| Missing Feature | Status |
|---|---|
| Wine-export hiding (`wine_get_version` etc.) | ❌ Not present — on Linux, ACE tolerates Wine's telltale exports |
| Registry hiding | ❌ Not present |
| Wine-presence environment-detection patch | ❌ Not present (other than removed wintrust bypass) |
| Graphics/DXVK/VKD3D/GPTK/Apple/MoltenVK patches | ❌ Not ACE-related — dw-proton is a Linux Proton fork |

> **Implication:** Whether macOS/CrossOver needs the separate `Hide_Wine_Exports` lever is an empirical question — dw-proton is **not evidence** that it's required.

---

## Architecture Portability (Critical for macOS)

| Patch | x86_64 under Rosetta (CrossOver) | Native arm64 CrossOver |
|---|---|---|
| int3 hack (misc 0002/0003) | ✅ **Compiles** (`#ifdef __x86_64__` satisfied by DIY x86_64 build) | ❌ **Compiles out entirely** — `needs_int3_hack`, `int3_stub`, spoof branch vanish; `asm("int3")` meaningless on ARM. Would need `brk #0`-style ARM equivalent written from scratch. **Most arch-fragile patch.** |
| `NtDelayExecution` QPC (misc 0004) | ✅ Portable | ✅ Portable |
| em-backports (all 18) | ✅ Portable C | ✅ Portable C (`PsGetContextThread`/`create_process_object` use Wine's arch-abstracted types) |
| wdfldr / KeGetCurrentIrql / misc | ✅ Portable | ✅ Portable (winex11 overlay HACK is X11-only, moot on macOS) |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and QPC fix but **loses the int3 spoof**, which may be essential for ACE.

---

## Identifiers for Grepping / Porting

```bash

# Fix commit

b816be489049a10453b470c6a12dcf552ea41773  (NelloKudo, 2026-01-26)

# Wine fork

dawn.wine/dawn-winery/wine-dwproton.git   branch: base

# Release pin

11.0-7 → wine submodule e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6

# Environment override

PROTON_ENABLE_INT3_HACK=1

# Key files

dlls/kernel32/module.c        # int3 hack
dlls/ntdll/unix/sync.c        # NtDelayExecution QPC
dlls/ntoskrnl.exe/ntoskrnl.c  # create_process_object fix + em-backports
dlls/ntoskrnl.exe/ntoskrnl.exe.spec  # exports
dlls/wintrust/wintrust_main.c # historical wintrust bypass — now removed

# Contributors

Etaash Mathamsetty (em-backports, NtDelayExecution QPC)
Ziia Shi / mkrsym1 (int3 spoof)
NelloKudo (gating, wintrust, reorg)
"Lily" (wintrust idea)

# Accessible mirrors (dawn.wine is Anubis-walled)

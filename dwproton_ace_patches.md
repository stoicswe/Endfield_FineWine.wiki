# dw-proton ACE Patches — Technical Deep Dive

> **Part of:** [How It Works](../README.md#how-it-works) → [Technical Architecture](technical.md)
>
> This document provides a patch-level inventory of the **dw-proton (Dawn Winery)** anti-cheat patches that make Arknights: Endfield launch on Linux, and which this project ports to CrossOver's Wine on macOS. For the macOS-specific Rosetta 2 fixes, see [Technical Architecture → Rosetta 2 Bug Fixes](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes).

---

## Overview

The **dw-proton** project (a Proton fork maintained by Dawn Winery for gacha games) solved Endfield's ACE (Anti-Cheat Expert) initialization on Linux through a set of Wine patches. GE-Proton's maintainer identified the fix as commit **`b816be489049a10453b470c6a12dcf552ea41773`** — *"4 misc patches imported from upstream wine"* (GE-Proton issue [#433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)).

> ⚠️ **Structural note:** dw-proton **deleted the `patches/wine/` folder** between releases `11.0-1` and `11.0-2`. The Wine patches now live as commits in a **submodule fork**: `dawn.wine/dawn-winery/wine-dwproton.git` (branch `base`). The file-based layout below (`em-backports/`, `misc-dw/`) is from the last snapshot that still had it (`10.0-26`); every patch was confirmed still applied in `11.0-7`.

---

## Patch Families

### 1. `em-backports` — `ntoskrnl.exe` Kernel Function Implementations

**Author:** Etaash Mathamsetty  
**Characteristics:** Plain portable C, **no architecture guards** — these compile on both x86_64 and ARM64.  
**Purpose:** ACE's kernel driver (`ACE-BASE.sys`) probes `ntoskrnl.exe` for standard NT kernel exports that stock Wine leaves unimplemented. These backports satisfy those probes.

| # | Function | Type | Notes |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | Implement | Guarded mutex primitive |
| 0002 | `KeReleaseGuardedMutex` | Implement | Guarded mutex primitive |
| 0003 | `PsGetProcessSessionId` | Implement | Process/session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `PsGetThreadProcess` | Implement | Thread → process linkage |
| 0006 | `KeRegisterBugCheckCallback` | Stub | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub | Bug check reason deregistration |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub | Physical → virtual address translation |
| 0010 | `PsGetProcessImageFileName` | Implement | Process image path |
| 0011 | `SeLocateProcessImageName` | Implement | Process image name lookup |
| 0012 | `PsReferencePrimaryToken` | Implement | Token reference |
| 0013 | `PsGetContextThread` | Implement | Thread context (no `#ifdef __x86_64__`) |
| 0014 | `create_process_object` fix | Fix | `dlls/ntoskrnl.exe/ntoskrnl.c` — **only process-creation patch** |
| 0015 | `SeLocateProcessImageName` follow-up | Fix | |
| 0016 | `KeCapturePersistentThreadState` | Stub | Thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | Implement | PEB pointer |

> **Superset reference:** The related [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all present in dw-proton. If milestone testing reveals a missing `ntoskrnl` function, pull from there.

---

### 2. `misc-dw` — The HACKs (Anti-Cheat Specific)

**Mixed authors.** This family is **larger than earlier documentation stated** — it's not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Architecture |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | Portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing sensitivity | Portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | Portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | Portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | Portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | Portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | Portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | Portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | Overlay | Portable (X11-only, **macOS-irrelevant**) |

> **Note on `wdfldr.sys` stubs (0005–0007):** The WDF loader is what a driver like `ace-base.sys` would bind against. Worth watching if ACE stalls under CrossOver.

---

## Patch A — The int3-Stub Hack (Verbatim, Current `11.0-7`) ⭐

**File:** `dlls/kernel32/module.c`  
**The single most Endfield-specific and most architecture-fragile fix.**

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

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```javascript

### Mechanism

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

> **Comment history:** The original spoof patch (Ziia Shi, 2026-01-20) carried `/* workaround for tpshell */`. This comment was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`. Don't grep current sources for it.

### Gate Conditions

The hack activates for processes named:
- `Endfield.exe` **OR**
- `EM-Win64-Shipping.exe`

Plus force-enable via environment variable:
```bash
PROTON_ENABLE_INT3_HACK=1
```bash

---

## Patch C — `NtDelayExecution` via QPC (Verbatim)

**File:** `dlls/ntdll/unix/sync.c`  
**Author:** Etaash Mathamsetty  
**Purpose:** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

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

> ⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [Risks & Unknowns](project-information/08-risks-unknowns-open-questions.md#risk-4-rosetta-2-timing--sync-mismatch)).

---

## The Wintrust Bypass — Real, But Removed (and macOS-Irrelevant)

**Historical patch:** `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`  
**Author:** NelloKudo (2025-12-31), *"based on a patch from Lily; fixes DNA crashing at startup"*

Added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`; in `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

- This was **the only anti-cheat detection-evasion patch dwproton ever carried**.
- It was renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified **absent** in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches for `needs_wintrust_fixes`/`winewayland`).
- ⚠️ **macOS-irrelevant regardless:** It targets `winex11.drv` / `winewayland.drv`. CrossOver on macOS uses **`winemac.drv`**, so this exact patch does nothing here. If an analogous "hide the graphics driver from ACE's signature check" is ever needed on macOS, it would have to target `winemac.drv` — but there is **no evidence** ACE performs this check on macOS, and dwproton itself dropped it on Linux.

---

## What dw-proton Does NOT Have (Important Context)

| Missing Feature | Evidence | Implication for macOS |
|---|---|---|
| **Wine export hiding** (`wine_get_version`, etc.) | dw-proton's ACE set includes **no** `Hide_Wine_Exports` patch | On Linux, ACE tolerates Wine's telltale exports. Export-hiding ([Rosetta & Windows Spoofing](project-information/07-rosetta-and-windows-spoofing.md)) is a *try-it* lever for macOS, **not a known requirement**. |
| **Registry hiding** | No registry-hiding patches | Same as above |
| **Graphics/GPTK/DXVK/MoltenVK patches** | dw-proton is a Linux Proton fork; its graphics patches (DXVK HDR, llasync, low-latency) don't touch anti-cheat | The macOS graphics stack ([Graphics & GPTK](project-information/06-graphics-and-gptk.md)) is an entirely separate concern |

---

## Architecture Portability — The Crux for macOS

| Patch | x86_64-under-Rosetta CrossOver | Native arm64 CrossOver |
|---|---|---|
| **int3 hack** (misc 0002/0003) | ✅ **Compiles** (`#ifdef __x86_64__` satisfied by DIY x86_64 build) | ❌ **Compiles out entirely** — `needs_int3_hack`, `int3_stub`, and the spoof branch vanish; `asm("int3")` is meaningless on ARM. Would need a `brk #0`-style ARM equivalent written from scratch. **Most arch-fragile patch.** |
| `NtDelayExecution` QPC (misc 0004) | ✅ Portable | ✅ Portable |
| **em-backports** (all 18) | ✅ Portable C | ✅ Portable C (`PsGetContextThread`/`create_process_object` use Wine's arch-abstracted types) |
| `wdfldr` / `KeGetCurrentIrql` / misc | ✅ Portable | ✅ Portable (winex11 overlay HACK is X11-only, moot on macOS) |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and the QPC fix but **loses the int3 spoof**, which may be essential for ACE. This is compatible with today's DIY FOSS build ([Building CrossOver Wine](project-information/04-building-crossover-wine.md)) but collides with CrossOver's native-arm64 direction.

---

## Identifiers (for Grepping / Porting)

```text
Fix commit:   b816be489049a10453b470c6a12dcf552ea41773  (NelloKudo, 2026-01-26)
Wine fork:    dawn.wine/dawn-winery/wine-dwproton.git   branch: base
Release pin:  11.0-7 → wine submodule e75e5bd2bc5a0eb70852d0081485c

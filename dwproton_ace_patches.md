# dw-proton ACE Patches — Technical Reference

> **Part of:** [How It Works](../README.md#how-it-works) → [Technical Architecture](technical.md)  
> **Source document:** [`project-information/02-dwproton-ace-patches.md`](../project-information/02-dwproton-ace-patches.md)  
> **Status:** ✅ Ported and working in Endfield_FineWine (CrossOver 26.3, Wine 11.0)

---

## Overview

The **dw-proton** project (Dawn Winery) maintains a Wine/Proton fork focused on gacha-game anti-cheat compatibility. Their patches for **ACE (Anti-Cheat Expert)** — Tencent's kernel-level anti-cheat used by Arknights: Endfield — are the foundation of the stage-2 fixes in this repository.

> **Key insight:** On Linux, Endfield launches under dw-proton because these patches satisfy ACE's user-mode kernel-API requirements and defeat its TenProtect ("tpshell") dispatcher probes. We ported the **minimal load-bearing subset** to CrossOver's Wine 11.0 on macOS.

---

## Patch Inventory (dw-proton 11.0-7)

> ⚠️ **Structural note:** dw-proton **deleted `patches/wine/` between releases 11.0-1 and 11.0-2**. The Wine patches now live as commits in a submodule fork:  
> `dawn.wine/dawn-winery/wine-dwproton.git` (branch `base`, pinned at `e75e5bd2` for 11.0-7).  
> **Do not look for `patches/wine/`** — diff the fork instead.

The fix commit identified by GE-Proton maintainers is **`b816be489049a10453b470c6a12dcf552ea41773`** (NelloKudo, 2026-01-26), described as *"4 misc patches imported from upstream wine"* — actually **3 load-bearing patches + 1 since-removed wintrust bypass**.

---

## Patch Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

**Author:** Etaash Mathamsetty  
**Portability:** Plain portable C, no arch guards  
**Purpose:** Implement/stub the `ntoskrnl.exe` kernel exports that ACE's driver (`ACE-BASE.sys`) probes. Stock Wine leaves these unimplemented, causing `wine: Call from … to unimplemented function ntoskrnl.exe.<name>, aborting`.

All 18 confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`:

| # | Function | Type | Notes |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement | Core synchronization |
| 0002 | `KeReleaseGuardedMutex` | implement | Core synchronization |
| 0003 | `PsGetProcessSessionId` | implement | Process metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process metadata |
| 0005 | `PsGetThreadProcess` | implement | Thread → process linkage |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check infrastructure |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check infrastructure |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Bug check infrastructure |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Memory translation |
| 0010 | `PsGetProcessImageFileName` | implement | **Exact blocker in WineHQ 59411** |
| 0011 | `SeLocateProcessImageName` | implement | Security / image lookup |
| 0012 | `PsReferencePrimaryToken` | implement | Token reference |
| 0013 | `PsGetContextThread` | implement | Thread context (no `#ifdef`) |
| 0014 | `create_process_object` fix | fix | `dlls/ntoskrnl.exe/ntoskrnl.c` — **most likely to conflict with CrossOver** |
| 0015 | `SeLocateProcessImageName` follow-up | fix | |
| 0016 | `KeCapturePersistentThreadState` | stub | |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Dated July 2025 |
| 0018 | `PsGetProcessPeb` | implement | Dated July 2025 |

> **Superset:** The related [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation). If milestone 1 reveals an ntoskrnl function dw-proton doesn't cover, pull from there.

---

## Patch Family 2 — `misc-dw` (the HACKs)

**Mixed authors.** Larger than earlier drafts stated — not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | WDF loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

> **Note the `wdfldr.sys` stubs (0005–0007)** — the WDF loader is what a driver like `ace-base.sys` would bind against.  
> **Second process-gated timing HACK (`VersionService.exe`, 0010)** alongside the int3 gate — worth watching if ACE stalls under CrossOver.

---

## Patch A — The int3-Stub Hack (verbatim, current `11.0-7`) ⭐

**File:** `dlls/kernel32/module.c`  
**The single most Endfield-specific and most arch-fragile fix.**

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

> **Original comment:** `/* workaround for tpshell */` — **removed in current code** when the gate patch replaced it with `needs_int3_hack()`. Don't grep live sources for it.

### Gate Details

- Matches process image name ending in **`Endfield.exe` OR `EM-Win64-Shipping.exe`** (via `wcsicmp`)
- Force-enable with **`PROTON_ENABLE_INT3_HACK=1`**
- **Guarded by `#ifdef __x86_64__`** — compiles **only into an x86_64 Wine build**. A native arm64 CrossOver would **not** include it.

---

## Patch C — `NtDelayExecution` via QPC (verbatim)

**File:** `dlls/ntdll/unix/sync.c`  
**Author:** Etaash Mathamsetty  
**Portability:** Portable C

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
⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08-risks-unknowns-open-questions.md](../project-information/08-risks-unknowns-open-questions.md)).

---

## The Wintrust Bypass — Real, But Removed (and macOS-Irrelevant)

**Historical patch:** `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`  
**Author:** NelloKudo (2025-12-31), *"based on a patch from Lily; fixes DNA crashing at startup"*

- Added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`
- In `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

**Status:**
- ✅ Was the **only anti-cheat detection-evasion patch** dw-proton ever carried
- ✅ Renamed to `0002-misc/0008` in commit `b816`
- ✅ **Dropped entirely** — verified **absent** in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches for `needs_wintrust_fixes`/`winewayland`)
- ⚠️ **macOS-irrelevant regardless:** targets `winex11.drv` / `winewayland.drv`. CrossOver on macOS uses **`winemac.drv`**. No evidence ACE performs this check on macOS.

---

## What dw-proton Does NOT Have (for ACE)

| Missing | Implication |
|---|---|
| `wine_get_version` export hiding | On Linux, ACE tolerates Wine's telltale exports; dw-proton doesn't bother hiding them |
| Registry hiding (`HKCU\Software\Wine`) | Same — not needed on Linux |
| Graphics/GPTK/MoltenVK patches | dw-proton is a Linux Proton fork; its graphics patches (DXVK HDR, llasync) don't touch anti-cheat |
| Wine-presence environment-detection patches | Other than the (removed) wintrust one, none |

> **Conclusion:** Whether macOS/CrossOver needs the separate `Hide_Wine_Exports` lever ([07-rosetta-and-windows-spoofing.md](../project-information/07-rosetta-and-windows-spoofing.md)) is an empirical question for milestone 2 — **dw-proton is not evidence that it's required**.

---

## Architecture Portability (the crux for macOS)

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|---|---|---|
| int3 hack (misc 0002/0003) | ✅ **compiles** (`#ifdef __x86_64__` satisfied by DIY x86_64 build) | ❌ **compiles out entirely** — `needs_int3_hack`, `int3_stub`, and the spoof branch vanish; `asm("int3")` meaningless on ARM. Would need `brk #0`-style ARM equivalent from scratch. **Most arch-fragile patch.** |
| `NtDelayExecution` QPC (misc 0004) | ✅ portable | ✅ portable |
| em-backports (all 18) | ✅ portable C | ✅ portable C (`PsGetContextThread`/`create_process_object` use Wine's arch-abstracted types) |
| wdfldr / KeGetCurrentIrql / misc | ✅ portable | ✅ portable (winex11 overlay HACK is X11-only, moot on macOS) |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and QPC fix but **loses the int3 spoof**, which may be essential for ACE. Compatible with today's DIY FOSS build ([04-building-crossover-wine.md](../project-information/04-building-crossover-wine.md)) but collides with CrossOver's native-arm64 direction.

---

## Identifiers (for grepping / porting)

```text
Fix commit:   b816be489049a10453b470c

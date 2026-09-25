# dw-proton ACE Patches

The **dw-proton** (Dawn Winery) project provides the anti-cheat patches that allow **Arknights: Endfield**'s **ACE (Anti-Cheat Expert)** to run under Wine on Linux. This document explains how those patches work, what they do, and how they were ported to CrossOver on macOS.

> **Not a bypass:** These patches do **not** bypass anticheat. They adjust the Wine environment so Endfield's anticheat services can run uninterrupted — the same category as Valve's Proton on Linux.

---

## Table of Contents

1. [Overview](#overview)
2. [Patch Family 1: `em-backports` (ntoskrnl.exe)](#patch-family-1-em-backports-ntoskwnlexe)
3. [Patch Family 2: `misc-dw` (the HACKs)](#patch-family-2-misc-dw-the-hacks)
4. [The int3-Stub Hack](#the-int3-stub-hack)
5. [NtDelayExecution QPC Timing](#ntdelayexecution-qpc-timing)
6. [Architecture Portability](#architecture-portability)
7. [The Wintrust Bypass (Removed)](#the-wintrust-bypass-removed)
8. [Primary Sources](#primary-sources)

---

## Overview

ACE (Anti-Cheat Expert) is Tencent's rebrand of **TenProtect** ("TP"). It ships a Windows kernel driver (`ACE-BASE.sys`) plus user-mode components. Wine cannot load a real Windows kernel driver, so Endfield's live ACE runs in a **user-mode-capable path** — but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement.

The dw-proton project solved this on Linux with a set of Wine patches. These were ported to CrossOver's Wine 11.0 for macOS. The fix was identified by GE-Proton's maintainer as commit [`b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch), described as "4 misc patches imported from upstream wine."

> ⚠️ **Structural note:** As of release `11.0-2`, dw-proton moved all Wine patches out of `patches/wine/` and into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). The file-based layout below is from the last snapshot that still had it (`10.0-26`), but every patch was confirmed still applied in `11.0-7`.

---

## Patch Family 1: `em-backports` (ntoskrnl.exe)

Author: **Etaash Mathamsetty**. Plain portable C, **no architecture guards**. These satisfy ACE's kernel driver probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented.

All 18 functions confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`:

| # | Function | Status |
|---|---|---|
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
| 0013 | `PsGetContextThread` | implement |
| 0014 | `create_process_object` fix | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

> ⚠️ **`create_process_object` (0014) is the *only* process-creation patch** — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.

### Related: `wine-ntoskrnl` companion project

The [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements *additional* kernel exports not all of which are in dwproton:

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`
- `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation; the **`INT` instruction (`int 0x80`) is emulated and ignored** as an anti-VM check

If milestone 1 reveals an ntoskrnl function dwproton doesn't cover, pull it from there.

---

## Patch Family 2: `misc-dw` (the HACKs)

Mixed authors. This is **larger than earlier drafts stated** — it's not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

Note the **`wdfldr.sys` stubs** (0005–0007) — the WDF loader is what a driver like `ace-base.sys` would bind against — and a **second process-gated timing HACK** (`VersionService.exe`, 0010).

---

## The int3-Stub Hack ⭐

The single most Endfield-specific and most architecture-fragile fix. In `dlls/kernel32/module.c`:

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

And in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```javascript

### How it works

ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

### Gating

The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**. Under CrossOver, set the environment variable if the process-name gate doesn't match:

```bash

# Inside the bottle, via CrossOver → Run Command:

set PROTON_ENABLE_INT3_HACK=1
```python

### ⚠️ macOS caveat

The hack is `#ifdef __x86_64__`-guarded — it **only compiles into an x86_64 Wine build**. CrossOver on Apple Silicon is an x86_64 build under Rosetta 2, so the hack **will** compile in. A future native arm64 CrossOver would **not** include it.

---

## NtDelayExecution QPC Timing

`dlls/ntdll/unix/sync.c`, relative-wait (negative-timeout) branch. Author: Etaash Mathamsetty. Uses `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`:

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
        if ( select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

Commit message: *"Some applications are very timing sensitive."*

> ⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge.

---

## Architecture Portability

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|---|---|---|
| int3 hack (misc 0002/0003) | ✅ **compiles** (`#ifdef __x86_64__` satisfied) | ❌ **compiles out entirely** |
| `NtDelayExecution` QPC (misc 0004) | ✅ portable | ✅ portable |
| em-backports (all 18) | ✅ portable C | ✅ portable C |
| wdfldr / KeGetCurrentIrql / misc | ✅ portable | ✅ portable |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists.

---

## The Wintrust Bypass (Removed)

The historical patch `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch` (author NelloKudo, 2025-12-31) added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`; in `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

- This was **the only anti-cheat *detection-evasion* patch dwproton ever carried.**
- It was renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified **absent** in `11.0-7`.
- ⚠️ **macOS-irrelevant regardless:** it targets `winex11.drv` / `winewayland.drv`. CrossOver on macOS uses **`winemac.drv`**.

---

## Primary Sources

- GE-Proton issue #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- dw-proton fix commit — <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch>
- dw-proton GitHub mirror — <https://github.com/dawn-winery/dwproton-mirror>
- Wine-fork proxy mirror — <https://github.com/NelloKudo/wine-dwproton>
- Historical `patches/wine/` tree mirror — <https://github.com/TomerGamerTV/dwproton>
- `Etaash-mathamsetty/wine-ntoskrnl` — <https://github.com/Etaash-mathamsetty/wine-ntoskrnl>
- PCGamingWiki: Anti-Cheat Expert — <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert>
- AreWeAntiCheatYet #1905 — <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905>

---

## See Also

- **[01 — ACE Anti-Cheat and Endfield Analysis](01-ace-anticheat-and-endfield.md)** — What ACE is and how Endfield ships it
- **[13 — The Working Solution](13-working-solution.md)** — How these patches were deployed in the working CrossOver build
- **[12 — Stage 1 Protector Fault](12-stage1-protector-fault.md)** — The macOS-specific fault these patches address
- **[07 — Rosetta 2 and Windows Spoofing](07-rosetta-and-windows-spoofing.md)** — Additional Wine-hiding levers
- **[patches/README.md](../patches/README.md)** — The full patch inventory and licensing
- **[installation.md](installation.md)** — How to build and deploy the patched Wine

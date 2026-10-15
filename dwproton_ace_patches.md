# dw-proton ACE Patches

> **Part of the [How It Works](../README.md#how-it-works) documentation.** This page provides a comprehensive technical inventory of the **dw-proton (Dawn Winery)** anti-cheat patches that enable **Arknights: Endfield** to run on Apple Silicon via CrossOver Wine. These patches are ported in [`patches/stage2-dwproton/`](../../patches/stage2-dwproton/) and applied during the build process.

---

## Overview

The **dw-proton** project (Dawn Winery) is a Proton fork maintained by the gacha-gaming community that carries Wine patches specifically for anti-cheat titles like **Arknights: Endfield**, **Nikke**, **Duet Night Abyss**, and others using **ACE (Anti-Cheat Expert)** — Tencent's rebrand of **TenProtect**.

> **Key fact:** GE-Proton's maintainer identified the Endfield fix as dw-proton commit [`b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773) — *"4 misc patches imported from upstream wine"* (GE issue [#433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)).

This project **ports those patches** from dw-proton's Wine 11.0 base onto **CrossOver 26.3's Wine 11.0** (`winecx` fork), resolving rebase conflicts against CrossOver's `win32on64` architecture.

---

## Patch Inventory (dw-proton 11.0-7)

> ⚠️ **Structural note:** dw-proton **deleted `patches/wine/` between releases 11.0-1 and 11.0-2**. The patches now live as commits in a **submodule Wine fork**: `dawn-winery/wine-dwproton.git` (branch `base`). The file-based layout below (`em-backports/`, `misc-dw/`) is from the last snapshot that still had it (`10.0-26`); every patch was confirmed still applied in `11.0-7`.

### Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

**Author:** Etaash Mathamsetty  
**Portability:** Plain portable C, no arch guards  
**Purpose:** Implement/stub the kernel functions ACE's driver (`ACE-BASE.sys`) calls via `ntoskrnl.exe` imports that stock Wine leaves unimplemented.

| # | Function | Type | Notes |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire |
| 0002 | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | Implement | Process session ID |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `PsGetThreadProcess` | Implement | Thread → process |
| 0006 | `KeRegisterBugCheckCallback` | Stub | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister reason callback |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub | Virtual ↔ physical mapping |
| 0010 | `PsGetProcessImageFileName` | Implement | **Exact blocker in WineHQ bug 59411** |
| 0011 | `SeLocateProcessImageName` | Implement | Locate process image name |
| 0012 | `PsReferencePrimaryToken` | Implement | Reference primary token |
| 0013 | `PsGetContextThread` | Implement | Get thread context (no `#ifdef`) |
| 0014 | `create_process_object` fix | Fix | In `ntoskrnl.c` — **most likely to conflict with CrossOver** |
| 0015 | `SeLocateProcessImageName` follow-up | Fix | |
| 0016 | `KeCapturePersistentThreadState` | Stub | Capture thread state |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | Implement | Get process PEB |

> **Superset:** The related [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all in dw-proton. If milestone 1 reveals an ntoskrnl function dw-proton doesn't cover, pull from there.

---

### Family 2 — `misc-dw` (the HACKs)

**Mixed authors** — larger than earlier drafts stated.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | Portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing-sensitivity | Portable |
| 0005 | `wdfldr.sys` add stub dll | dw | WDF loader stub | Portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | Portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | Portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | Portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | Portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | Portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | Overlay | Portable (X11-only, **macOS-irrelevant**) |

> **Note the `wdfldr.sys` stubs (0005–0007)** — the WDF loader is what a driver like `ace-base.sys` would bind against.  
> **Note the second process-gated timing HACK (`VersionService.exe`, 0010)** alongside the int3 gate — both worth watching if ACE stalls under CrossOver.

---

## Patch A — The int3-Stub Hack (Verbatim, Current `11.0-7`) ⭐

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

> **⚠️ Corrections vs. earlier drafts:**
> - The `/* workaround for tpshell */` comment is **NOT in current code** — it was in the original spoof patch (Ziia Shi, 2026-01-20) and **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`.
> - The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**.

### Architecture Portability — The Crux for macOS

| Patch | x86_64-under-Rosetta CrossOver | Native arm64 CrossOver |
|---|---|---|
| int3 hack (misc 0002/0003) | ✅ **Compiles** (`#ifdef __x86_64__` satisfied by DIY x86_64 build) | ❌ **Compiles out entirely** — `asm("int3")` meaningless on ARM. Would need `brk #0`-style ARM equivalent written from scratch. **Most arch-fragile patch.** |
| `NtDelayExecution` QPC (misc 0004) | ✅ Portable | ✅ Portable |
| em-backports (all 18) | ✅ Portable C | ✅ Portable C |
| wdfldr / KeGetCurrentIrql / misc | ✅ Portable | ✅ Portable (winex11 overlay HACK is X11-only, moot on macOS) |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and QPC fix but **loses the int3 spoof**, which may be essential for ACE.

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

> ⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)).

---

## The Wintrust Bypass — Real, But Removed (and macOS-Irrelevant)

**Historical patch:** `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`  
**Author:** NelloKudo, 2025-12-31, *"based on a patch from Lily; fixes DNA crashing at startup"*

Added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`; in `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

- This was **the only anti-cheat detection-evasion patch dw-proton ever carried**.
- It was renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified **absent** in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches for `needs_wintrust_fixes`/`winewayland`).
- ⚠️ **macOS-irrelevant regardless:** It targets `winex11.drv` / `winewayland.drv`. CrossOver on macOS uses **`winemac.drv`**, so this exact patch does nothing here.

---

## What dw-proton Does NOT Have (Important for Scope)

| Missing | Implication |
|---|---|
| **No `wine_get_version` export hiding** | On Linux, ACE tolerates Wine's telltale exports; dw-proton doesn't bother hiding them. Whether macOS/CrossOver needs the separate `Hide_Wine_Exports` lever ([07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)) is an empirical question for milestone 2 — dw-proton is **not evidence it's required**. |
| **No registry hiding** | Same as above. |
| **No graphics/DXVK/VKD3D/GPTK/Apple/MoltenVK patch is ACE-related** | dw-proton is a Linux Proton/CachyOS fork; its graphics patches (DXVK HDR, llasync, low-latency) don't touch anti-cheat. The macOS graphics stack ([06-graphics-and-gptk.md](06-graphics-and-gptk.md)) is an entirely separate concern. |

---

## How This Project Uses These Patches

### In the Repository

```text
patches/
└── stage2-dwproton/
    ├── em-backports/          # 18 ntoskrnl.exe patches
    │   ├── 0001-KeAcquireGuardedMutex.patch
    │   ├── 0002-KeReleaseGuardedMutex.patch
    │   └── ... (through 0018)
    └── misc-dw/               # The HACKs
        ├── 0002-int3-stub-spoof.patch
        ├── 0003-int3-gate.patch
        ├── 0004-NtDelayExecution-QPC.patch
        └── ... (through 0012)
```bash

### Build Integration

The patches are applied by [`scripts/build-wine.sh`](../../scripts/build-wine.sh) during the `apply` phase:

```bash
./scripts/build-wine.sh apply   # git apply all

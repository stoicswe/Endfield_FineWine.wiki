# dwproton ACE Patches — How It Works

> **Section:** How It Works · **Project:** Endfield_FineWine · **Page:** dwproton_ace_patches
>
> This page documents the **dw-proton (Dawn Winery) ACE anti-cheat patches** that form the foundation of the Endfield_FineWine compatibility layer. It covers what the patches are, where they come from, how they work under the hood, and how they are ported into CrossOver's Wine for Apple Silicon macOS.

---

## Table of Contents

- [Overview](#overview)
- [The dw-proton Project](#the-dw-proton-project)
- [Patch Family 1 — em-backports (`ntoskrnl.exe`)](#patch-family-1---em-backports-ntoskrnlexe)
- [Patch Family 2 — misc-dw (the HACKs)](#patch-family-2---misc-dw-the-hacks)
- [Patch A — int3-stub Dispatcher Spoof](#patch-a---int3-stub-dispatcher-spoof)
- [Patch C — `NtDelayExecution` via QPC](#patch-c---ntdelayexecution-via-qpc)
- [The wintrust Bypass (Historical, Removed)](#the-wintrust-bypass-historical-removed)
- [Architecture & Portability](#architecture--portability)
- [Identifiers for Porting](#identifiers-for-porting)
- [Step-by-Step: Applying the Patches](#step-by-step-applying-the-patches)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [References](#references)

---

## Overview

**ACE (Anti-Cheat Expert)** is Tencent Games' anti-cheat solution, a rebrand of **TenProtect ("TP")**. Arknights: Endfield ships ACE alongside its game client, and ACE communicates with Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement. Under CrossOver on Apple Silicon, this causes the game to abort before reaching the login screen.

The **dw-proton** project (Dawn Winery) solved this on Linux with a set of Wine patches. Endfield_FineWine ports those patches to CrossOver's Wine 11.0 so that ACE can run uninterrupted on macOS.

> **What this project does NOT do:** It does not bypass anti-cheat, modify game logic, or circumvent DRM. It adjusts the CrossOver/Wine environment so that Endfield's ACE services can run as intended. See the [project scope note](../README.md#scope--ethics) for details.

---

## The dw-proton Project

dw-proton is a Proton fork focused on gacha games and anti-cheat compatibility. Its Wine patches were historically distributed in a `patches/wine/` folder, but that structure changed between releases.

### Structural Finding: `patches/wine/` No Longer Exists

Older writeups and the GE-Proton issue tracker reference a `patches/wine/` folder in dw-proton. **That folder was deleted between releases `11.0-1` and `11.0-2`.** The Wine patches are now baked directly into a **submodule Wine fork**:

```text
Wine fork:      dawn.wine/dawn-winery/wine-dwproton.git   (branch: base)
Release 11.0-7: wine submodule pinned at commit e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
```text

**Implication:** To obtain the patches, diff the `wine-dwproton` `base` branch against its upstream Wine base. Do **not** look for `patches/wine/`. The file-based layout below (`0001-em-backports/`, `0002-misc-dw/`) is from the last snapshot that still had it (`10.0-26`); every patch was confirmed still applied in `11.0-7`.

### The Fix Commit

GE-Proton's maintainer identified the Endfield fix as dw-proton commit **`b816be489049a10453b470c6a12dcf552ea41773`** (author NelloKudo, 2026-01-26, "add more timing compatibility patches, re-organize folders"). Despite being described as "4 misc patches," the commit actually:

1. Added the **int3 spoof** patch
2. Added the **int3 gate** patch
3. Added the **`NtDelayExecution` QPC** patch
4. Renamed the wintrust patch (`0003-dna/0018` → `0002-misc/0008`) and renamed the em-backports folder

The "fourth patch" mystery from earlier drafts is resolved: it was the **wintrust signature-check bypass**, which has since been **removed** from the tree.

---

## Patch Family 1 — em-backports (`ntoskrnl.exe`)

Author: **Etaash Mathamsetty**. Plain portable C, no arch guards. These satisfy ACE's kernel-driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented. All 18 are confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`.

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
| 0014 | `create_process_object` fix | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

Some carry 2023-dated headers (backports of Etaash's older work); `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and the `create_process_object` fixup are dated July 2025. **`create_process_object` (0014) is the only process-creation patch — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.**

> **Superset menu:** The related [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all of which are in dw-proton. If milestone 1 reveals an `ntoskrnl` function dw-proton doesn't cover, pull it from there.

---

## Patch Family 2 — misc-dw (the HACKs)

Mixed authors. This family is larger than earlier drafts stated — it is not just the int3 hack plus `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|-------|--------|---------|------|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi (`mkrsym1@gmail.com`) | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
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

Note the **`wdfldr.sys` stubs** (0005–0007) — the WDF loader is what a driver like `ace-base.sys` would bind against — and a **second process-gated timing HACK** (`VersionService.exe`, 0010), alongside the int3 gate. Both are worth watching if ACE stalls under CrossOver.

---

## Patch A — int3-stub Dispatcher Spoof

The single most Endfield-specific and most arch-fragile fix. In `dlls/kernel32/module.c`:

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
{
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```bash

### Mechanism

ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

### Corrections vs. Earlier Drafts

- The **`/* workaround for tpshell */` comment is NOT in the current code.** It was in the original spoof patch (Ziia Shi, 2026-01-20) and was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`. Do not grep current sources for it.
- The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**. (The very first `b816` version gated on `Endfield.exe` only with no env override; both were added later.)

---

## Patch C — `NtDelayExecution` via QPC

`dlls/ntdll/unix/sync.c`, relative-wait (negative-timeout) branch, author Etaash Mathamsetty. Uses `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when

# dw-proton ACE Patches — Patch-Level Inventory

> **Section:** How It Works  
> **Project:** Endfield_FineWine  
> **Status:** Core porting reference — these are the actual Wine patches that make Arknights: Endfield launch on Linux; porting them (and resolving conflicts against CrossOver's `win32on64` fork) is the central engineering task of this project.  
> **Confidence:** High — verified against dw-proton release `11.0-7` via GitHub mirrors sharing the same git objects.

---

## 1. Overview

The dw-proton (Dawn Winery) project solved ACE (Anti-Cheat Expert) anti-cheat execution under Proton on Linux. This page provides a **patch-level inventory** of those fixes so they can be ported to CrossOver's Wine 11.0 on Apple Silicon.

The patches address three independent layers that block Endfield:

1. **VMProtect / TenProtect ("tpshell") protector layer** — dispatcher hooking and environment probes.
2. **ACE kernel-driver shim** — missing `ntoskrnl.exe` exports that the driver expects.
3. **Timing sensitivity** — ACE performs timing checks that fail under Wine's default wait implementation.

This project does **not** bypass anti-cheat; it adjusts the CrossOver/Wine environment so Endfield's ACE services can run uninterrupted, in the same compatibility category as Valve's Proton on Linux.

---

## 2. Structural Finding: `patches/wine/` No Longer Exists

Older writeups and the GE-Proton issue link reference a `patches/wine/` folder in dw-proton. **That folder was deleted between releases `11.0-1` and `11.0-2`.** The Wine patches were baked directly as commits into a **submodule Wine fork**:

```html
Wine fork:      dawn.wine/dawn-winery/wine-dwproton.git   (branch: base)
Release 11.0-7: wine submodule pinned at commit e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
```html

### Implication for the implementer

To get the patches, **diff the `wine-dwproton` `base` branch against its upstream Wine base** — do **not** look for `patches/wine/`. The file-based layout below (`0001-em-backports/`, `0002-misc-dw/`) is from the last snapshot that still had it (`10.0-26`); it is the cleanest representation, and **every patch was confirmed still applied in `11.0-7`** (verified in `ntoskrnl.exe.spec`, `module.c`, `sync.c`, `wintrust_main.c`).

> **Access note:** dawn.wine is behind an Anubis proof-of-work wall for plain HTTP fetches. Use the GitHub Wine mirror or a blob-less git clone (`git clone --filter=blob:none --no-checkout`) of `wine-dwproton` to search history.

---

## 3. The Fix Commit, and the "4 Patches" Resolved

GE-Proton's maintainer identified the fix (issue #433) as dw-proton commit **`b816be489049a10453b470c6a12dcf552ea41773`** — *"just 4 misc patches imported from upstream wine."* That was a loose count. The commit (author **NelloKudo**, 2026-01-26, "add more timing compatibility patches, re-organize folders") actually:

- Added the **int3 spoof** patch.
- Added the **int3 gate** patch.
- Added the **`NtDelayExecution` QPC** patch.
- Renamed the wintrust patch (`0003-dna/0018` → `0002-misc/0008`) and renamed the em-backports folder.

So the "4th patch" mystery from earlier drafts is **resolved**: the fourth item was the **wintrust signature-check bypass** — which has since been **removed** from the tree (see §8).

---

## 4. Patch Family 1 — `em-backports` (`ntoskrnl.exe` Implementations)

**Author:** Etaash Mathamsetty.  
**Nature:** Plain portable C, **no arch guards**. These satisfy ACE's kernel-driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented (the documented "unimplemented function in ntoskrnl.exe" hang). All 18 confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`.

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
| 0014 | **`create_process_object` fix** | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

Some carry 2023-dated headers (backports of Etaash's older work); `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and the `create_process_object` fixup are dated July 2025. **`create_process_object` (0014) is the *only* process-creation patch — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.**

### Superset menu

The related **`Etaash-mathamsetty/wine-ntoskrnl`** project implements *additional* functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all of which are in dwproton. If milestone 1 reveals an ntoskrnl function dwproton doesn't cover, pull it from there.

---

## 5. Patch Family 2 — `misc-dw` (the HACKs)

**Authors:** Mixed. This is **larger than earlier drafts stated** — it's not just the int3 hack + `NtDelayExecution`.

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

## 6. Patch A — The int3-Stub Hack (verbatim, current `11.0-7`)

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
    asm("int3\t\n"
        "int3\t\n"
        "int3\t\n"
        "int3\t\n");
}

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```bash

### Mechanism

ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

### ⚠️ Corrections vs. earlier drafts

- The **`/* workaround for tpshell */` comment is NOT in the current code.** It was in the *original* spoof patch (Ziia Shi, 2026-01-20) and was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`. Don't grep current sources for it.
- The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**. (The very first b816 version gated on `Endfield.exe` only with no env override; both were added later.)

---

## 7. Patch C — `NtDelayExecution` via QPC (verbatim)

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
        diff = (when - now.QuadPart + 9) / 10

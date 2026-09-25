# dwproton_ace_patches — The Anti-Cheat Patch Set

> **Section:** How It Works
> **Status:** ✅ Ported, tested, and working on Apple Silicon (CrossOver 26.3 / macOS 27.0 / M4 Pro)
> **Source:** dw-proton (Dawn Winery) — the Linux Proton fork that first made Arknights: Endfield launchable

---

## Table of Contents

- [What Are the dw-proton ACE Patches?](#what-are-the-dwproton-ace-patches)
- [Why They Exist: The ACE Anti-Cheat Problem](#why-they-exist)
- [Patch Family 1: `em-backports` (ntoskrnl.exe Kernel Routines)](#patch-family-1-em-backports)
- [Patch Family 2: `misc-dw` (The Hacks)](#patch-family-2-miscdw)
- [Patch A: The `KiUser*Dispatcher` int3 Spoof](#patch-a-the-kiuserdispatcher-int3-spoof)
- [Patch C: `NtDelayExecution` via QPC](#patch-c-ntdelayexecution-via-qpc)
- [The Removed Patch: wintrust Signature Bypass](#the-removed-patch-wintrust-signature-bypass)
- [Complete Patch Inventory (dw-proton release 11.0-7)](#complete-patch-inventory)
- [Architecture Portability: x86_64 vs. arm64](#architecture-portability)
- [How the Patches Were Identified](#how-the-patches-were-identified)
- [Applying the Patches to CrossOver Wine](#applying-the-patches)
- [Verification: Did the Patches Work?](#verification)
- [Related Documentation](#related-documentation)

---

## What Are the dw-proton ACE Patches?

The **dw-proton ACE patches** are a set of modifications to Wine's source code that allow **Arknights: Endfield** to pass its **ACE (Anti-Cheat Expert)** anti-cheat system. ACE is Tencent's anti-cheat (a rebrand of TenProtect / "TP"), and it is the primary blocker preventing Endfield from launching on macOS through CrossOver Wine.

These patches were originally developed for Linux by the **dw-proton** project (Dawn Winery), a Proton fork focused on gacha games. They were identified by GE-Proton's maintainer as commit `b816be489…` — described as *"4 misc patches imported from upstream wine"* — and have since been ported to CrossOver's Wine 11.0 as part of the Endfield_FineWine project.

**What the patches do, in plain terms:**

| Problem | Patch | Effect |
|---|---|---|
| ACE probes Wine via `GetProcAddress` for dispatcher entry points | **int3 spoof** | Returns a controlled `int3` breakpoint instead of real addresses, defeating the probe |
| ACE's kernel driver (`ACE-BASE.sys`) calls Windows NT kernel APIs Wine doesn't implement | **em-backports** | Implements or stubs 17+ `ntoskrnl.exe` functions ACE needs |
| ACE is timing-sensitive and checks sleep granularity | **QPC reimplementation** | Replaces relative waits with high-resolution `QueryPerformanceCounter` busy-loops |
| (Historical) ACE flagged Wine's graphics driver as unsigned | **wintrust bypass** | **Removed** — no longer in the tree, and macOS-irrelevant anyway |

---

## Why They Exist: The ACE Anti-Cheat Problem

ACE ships as a **Windows kernel driver** (`ACE-BASE.sys`) plus a **user-mode orchestrator** (`ACE-Service64.exe`, `ACE-Setup64.exe`). Wine cannot load a real Windows kernel driver, so any ACE title that *hard-requires* the driver is a dead end under Wine.

Endfield is launchable because its live ACE can run in a **user-mode-capable path** — but that user-mode code still:

1. **Calls into `ntoskrnl.exe` kernel APIs** that stock Wine leaves unimplemented
2. **Probes the environment** to detect Wine (via `GetProcAddress` for `KiUser*Dispatcher` symbols, checking for Wine-specific exports, etc.)

On Linux, dw-proton solved both problems. On macOS through CrossOver, an **additional stage-1 blocker** exists (the VMProtect/TenProtect protector in `EndfieldBase.dll` faulting on a Rosetta-rejected NOP), but the dw-proton patches are still required to get past ACE once stage 1 is cleared.

> **Key insight:** The dw-proton patches are **necessary but not sufficient** on macOS. They fix the stage-2 ACE problems, but a separate macOS-specific stage-1 fault (the `0x6CD268` protector loop) must be cleared first. See [12-stage1-protector-fault.md](12-stage1-protector-fault.md) and [13-working-solution.md](13-working-solution.md).

---

## Patch Family 1: `em-backports` (`ntoskrnl.exe` Implementations)

**Author:** Etaash Mathamsetty

These are **plain portable C** functions with **no architecture guards**. They satisfy ACE's kernel-driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented.

All 18 functions were confirmed present in dw-proton release `11.0-7`'s `ntoskrnl.exe.spec`.

### Complete Function List

| # | Function | Status | Purpose |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | **implement** | Guarded mutex primitive |
| 0002 | `KeReleaseGuardedMutex` | **implement** | Guarded mutex primitive |
| 0003 | `PsGetProcessSessionId` | **implement** | Process session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | **implement** | Process creation timestamp |
| 0005 | `PsGetThreadProcess` | **implement** | Thread-to-process mapping |
| 0006 | `KeRegisterBugCheckCallback` | **stub** | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | **stub** | Bug check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | **stub** | Bug check reason deregistration |
| 0009 | `MmGetVirtualForPhysical` | **semi-stub** | Virtual-to-physical address mapping |
| 0010 | `PsGetProcessImageFileName` | **implement** | Process image name (the documented Linux blocker) |
| 0011 | `SeLocateProcessImageName` | **implement** | Locate process image by name |
| 0012 | `PsReferencePrimaryToken` | **implement** | Token reference (security context) |
| 0013 | `PsGetContextThread` | **implement** | Thread context retrieval |
| 0014 | `create_process_object` fix | **fix** | Process creation object fixup |
| 0015 | `SeLocateProcessImageName` follow-up fix | **fix** | Follow-up correction |
| 0016 | `KeCapturePersistentThreadState` | **stub** | Persistent thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | **implement** | Physical memory range enumeration |
| 0018 | `PsGetProcessPeb` | **implement** | Process PEB (Process Environment Block) |

> **Note:** `create_process_object` (#0014) is the **only** process-creation patch — there is no wineserver patch. It is the one most likely to conflict with CrossOver's tree.

### Superset: `Etaash-mathamsetty/wine-ntoskrnl`

The related [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements *additional* functions not all present in dw-proton:

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`
- `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation (including `INT` instruction emulation)

If milestone testing reveals an `ntoskrnl` function dw-proton doesn't cover, pull from there.

---

## Patch Family 2: `misc-dw` (The Hacks)

**Mixed authors.** This family is larger than earlier drafts stated — it's not just the int3 hack and `NtDelayExecution`.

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

> **Note:** The `wdfldr.sys` stubs (#0005–0007) are what a driver like `ace-base.sys` would bind against. The second process-gated timing HACK (`VersionService.exe`, #0010) is also worth watching if ACE stalls.

---

## Patch A: The `KiUser*Dispatcher` int3 Spoof

This is the **single most Endfield-specific and most architecture-fragile** fix. It lives in `dlls/kernel32/module.c`.

### The Problem

ACE resolves the `KiUserApcDispatcher` and `KiUserCallbackDispatcher` entry points via `GetProcAddress` to install hooks and probe the environment. Wine's implementations differ from Windows in **both address and prologue bytes**. tpshell (the VMProtect/TenProtect runtime in `EndfieldBase.dll`) reads these and **computes a branch target from their contents/address** — under Wine it derives a wrong constant target, causing the protector to jump to unmapped memory.

### The Fix (verbatim, dw-proton `11.0-7`)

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

And in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```text

### How It Works

1. **`needs_int3_hack()`** checks if the running process is `Endfield

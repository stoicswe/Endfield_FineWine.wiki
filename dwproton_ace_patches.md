# dw-proton ACE Patches — Technical Deep Dive

> **Part of the [How It Works](../README.md#how-it-works) section.** This page documents the exact Wine patches ported from the **dw-proton (Dawn Winery)** project that enable the **ACE (Anti-Cheat Expert)** anti-cheat to function under CrossOver Wine on Apple Silicon. These patches form **Stage 2** of the FineWine fix — the Stage 1 Rosetta 2 fixes are documented in [Rosetta 2 Bug Fixes](rosetta2-bug-fixes.md).

---

## Overview

The **dw-proton** project (Dawn Winery) maintains a Wine fork that solves anti-cheat compatibility for gacha games on Linux. Their patches for **Arknights: Endfield** were identified by the GE-Proton maintainer as the minimal set required to launch the game ([GE-Proton #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)).

FineWine ports these patches to **CrossOver's Wine 11.0** (CrossOver 26.3), resolving conflicts against CrossOver's `win32on64` fork and adapting them for the **x86_64-under-Rosetta 2** execution environment.

> **Key insight:** The dw-proton patches span **two distinct failure stages**:
> - **Stage 1 (Protector):** `KiUser*Dispatcher` int3 spoof — targets the VMProtect/TenProtect "tpshell" in `EndfieldBase.dll`
> - **Stage 2 (ACE Kernel Shim):** `ntoskrnl.exe` em-backports + `NtDelayExecution` QPC — targets the ACE kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) user-mode shim

---

## Patch Inventory (Ported to FineWine)

All patches are applied to `build/wine-src` (CrossOver 26.3 Wine 11.0 source) via `scripts/build-wine.sh`. The patch files live in [`patches/x64/stage2-dwproton/`](../../patches/x64/stage2-dwproton/).

### Family 1: `em-backports` — `ntoskrnl.exe` Kernel Function Implementations

**Author:** Etaash Mathamsetty  
**Files:** `dlls/ntoskrnl.exe/{ntoskrnl.c, ntoskrnl.exe.spec, _private.h, sync.c}`  
**Architecture:** Portable C (no `#ifdef __x86_64__` guards) — works on both x86_64 and ARM64

| # | Function | Type | Purpose |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire (ACE driver synchronization) |
| 0002 | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | Implement | Process session ID query (anti-VM/environment check) |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time (timing/integrity) |
| 0005 | `PsGetThreadProcess` | Implement | Thread → process pointer (object tracking) |
| 0006 | `KeRegisterBugCheckCallback` | Stub | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister bug check reason callback |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub | Physical → virtual address translation (signature scanning) |
| 0010 | `PsGetProcessImageFileName` | Implement | Process image name (process identification) |
| 0011 | `SeLocateProcessImageName` | Implement | Locate process image name (path resolution) |
| 0012 | `PsReferencePrimaryToken` | Implement | Token reference (security context) |
| 0013 | `PsGetContextThread` | Implement | Thread context capture (debugging/inspection) |
| 0014 | `create_process_object` fix | Fix | Process object creation (in `ntoskrnl.c`) |
| 0015 | `SeLocateProcessImageName` follow-up | Fix | Additional fix for image name resolution |
| 0016 | `KeCapturePersistentThreadState` | Stub | Persistent thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges (anti-emulator check) |
| 0018 | `PsGetProcessPeb` | Implement | Process PEB pointer (environment inspection) |

> **Note:** `create_process_object` (0014) is the **only process-creation patch** — there is no wineserver patch. This is the most likely to conflict with CrossOver's tree.

#### ACE-CORE Additions (Late 2026 Regression Fix)

When Endfield updated to `ACE-CORE*.sys` drivers (Oct 2026), **7 new imports** were required. These are in `patches/x64/stage2-dwproton/ace-core/0001`:

| Function | Implementation |
|---|---|
| `PsGetCurrentThreadTeb` | Returns `NtCurrentTeb()` |
| `KeIpiGenericCall` | Synchronous fallback `fn(ctx)` |
| `KeTryToAcquireGuardedMutex` | Non-blocking acquire via `InterlockedCompareExchange` |
| `KeSetSystemGroupAffinityThread` | Thread group affinity via `NtSetInformationThread` |
| `KeRevertToUserGroupAffinityThread` | Restore previous affinity |
| `KeGetProcessorNumberFromIndex` | Validate index, fill `GROUP_AFFINITY` |
| `ObDereferenceObjectDeferDelete` | Direct `ObDereferenceObject` (deferral is optimization) |

Plus supporting patches:
- `ace-core/0003` (`dwproton/0004`): **DriverInit return-address kernel bits** — ORs `0xFFFF800000000000` into return address so ACE-CORE's entry check passes
- `ace-core/0007` (`macos/0007`): **`lsass.exe` stub** — ACE-CORE scans process list for `lsass.exe`; stock CrossOver has none
- `ace-core/0010` (`dwproton/0007` + upstream MDL impls): **MDL/section-view fix** — keeps views mapped while locked MDL uses them
- `ace-core/0014` (`dwproton/0008`): `PsGetContextThread` thunk
- `ace-core/0015`/`0016`: Real `ObRegisterCallbacks` + `IoThreadToProcess` (cross-process handle notifications)
- `ace-core/0017`: Process/thread notify routine implementations
- `ace-core/0019`: Cross-process load-image notifications

---

### Family 2: `misc-dw` — The HACKs

**Mixed authors.** These are **process-gated** and **architecture-sensitive**.

| # | Patch | Author | Purpose | Arch Guard |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa | dw | ALSA driver under env flag | Portable |
| **0002** | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **`#ifdef __x86_64__`** |
| **0003** | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **`#ifdef __x86_64__`** |
| **0004** | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing sensitivity | Portable |
| 0005 | `wdfldr.sys` add stub dll | dw | WDF loader stub | Portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | Portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` | dw | WDF table | Portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | Portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | Portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | Portable |
| 0012 | HACK `winex11` skip overlay windows | dw | Overlay (X11-only) | Portable (macOS-irrelevant) |

---

## Critical Patch Details

### The int3-Stub Hack (misc-dw 0002/0003) ⭐

**File:** `dlls/kernel32/module.c`  
**Guard:** `#ifdef __x86_64__` — **only compiles in x86_64 builds**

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

**Mechanism:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them / probe the environment. Wine's dispatchers differ from Windows in both address and prologue bytes. The tpshell (VMProtect/TenProtect) reads them and computes a branch target from their contents/address — under Wine it derives a wrong constant target (`0x6CD268`). The int3 stub (four `0xCC` breakpoints) short-circuits that computation with a controlled breakpoint the protector expects to catch in its own SEH.

> **Correction vs. earlier docs:** The `/* workaround for tpshell */` comment was in the *original* spoof patch (Ziia Shi, 2026-01-20) and was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`. Don't grep current sources for it.

**Gate matches:** `Endfield.exe` **OR** `EM-Win64-Shipping.exe` + `PROTON_ENABLE_INT3_HACK=1` env override.

---

### NtDelayExecution QPC Timing (misc-dw 0004)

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

**Purpose:** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

> ⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge.

---

### Wintrust Signature Bypass — Removed & macOS-Irrelevant

The historical patch `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch` (NelloKudo, 2025-12-31) forced `err = 0` when verifying `winex11.drv`/`winewayland.drv` so ACE couldn't flag the Wine graphics driver as unsigned.

- This was **dw-proton's only detection-evasion patch**
- It was renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified absent in `11.0-7`
- ⚠️ **macOS-irrelevant regardless:** Targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv`

---

## Architecture Portability Matrix

| Patch | x86_64 under Rosetta 2 (Current FineWine) | Native ARM64 CrossOver (Future) |
|---|---|---|
| int3 hack (misc 0002/0003) | ✅ **Compiles** (`#ifdef __x86_64__` satisfied) | ❌ **Compiles out entirely** — `needs_int3_hack`, `int3_stub`, spoof branch vanish; `asm("int3")` meaningless on ARM. Needs `brk #0`-style ARM equivalent written from scratch. **Most arch-fragile patch.** |
| `NtDelayExecution` QPC (misc 0004) | ✅ Portable | ✅ Portable |
| em-backports (all 18) | ✅ Portable C | ✅ Portable C (`PsGetContextThread`/`create_process_object` use Wine's arch-abstracted types) |
| wdfldr / KeGetCurrentIrql / misc | ✅ Portable | ✅ Portable (winex11 overlay HACK is X11-only, moot on macOS) |
| ACE-CORE additions | ✅ Portable | ✅ Portable |

**Bottom line:** FineWine targets **x86_64 CrossOver under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and QPC fix but **loses the int3 spoof**, which may be essential for ACE.

---

## Integration into FineWine Build

### Patch Application Order (in `scripts/build-wine.sh`)

```bash

# 1. Stage 1: Rosetta 2 fixes (our patches)

git apply patches/x64/stage1-macos/*.patch

# 2. Stage 2: dw-proton ACE patches

# em-backports (ntos

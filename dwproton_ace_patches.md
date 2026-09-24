# How It Works: dwproton_ace_patches

> **Page:** `How It Works → dwproton_ace_patches`  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Last Updated:** 2026-09-23  
> **Status:** ✅ Working — verified on M4 Pro (24 GB, macOS 27.0), M3 (macOS 26.5), and M4 with 16 GB

This page explains the **dw-proton ACE patches** that form the foundation of running Arknights: Endfield on CrossOver for macOS. It covers what the patches are, how they fix anti-cheat compatibility, how they're adapted from the Linux dw-proton project to CrossOver on Apple Silicon, and the engineering considerations for porting them.

---

## 1. Overview

**dw-proton** (Dawn Winery) is a Proton fork that enables Arknights: Endfield to launch on Linux. The project identified four key Wine patches (commit `b816be489`) that defeat TenProtect/ACE anti-cheat and provide missing kernel exports. These same patches must be ported to CrossOver's Wine on Apple Silicon to achieve a working macOS setup.

> **Confidence:** `[confidence: high]` — All patch descriptions verified against `11.0-7` sources and the GE-Proton issue #433.

| Aspect | Linux (dw-proton) | macOS (CrossOver) |
|---|---|---|
| Wine build | `win64` + `win32on64` (if needed) | `x86_64` under Rosetta 2 |
| Graphics | DXVK/MoltenVK / D3DMetal | D3DMetal 3.0 (bundled) / GPTK4 (optional) |
| Anti-cheat | User-mode ACE + kernel driver `ACE-BASE.sys` | User-mode ACE only (no real kernel driver) |
| Rosetta 2 | N/A | x86_64 → arm64 translation affects exception handling |

---

## 2. The Core Patch Set

The dw-proton fix commit `b816be489049a10453b470c6a12dcf552ea41773` (author **NelloKudo**, 2026-01-26) contains four essential patches. Below is the current-tree inventory verified against `11.0-7`.

### Patch A — int3-stub `KiUser*Dispatcher` spoof ⭐

**File:** `dlls/kernel32/module.c`  
**Purpose:** Defeats ACE's probe of `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress`. Returning four `int3` (`0xCC`) breakpoints prevents ACE from hooking these dispatcher entry points.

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

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\t\nint3\t\nint3\t\nint3\t\n");
}

# endif

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

> **⚠️ VERIFIER CAUTION:** The `/* workaround for tpshell */` comment was removed between `11.0-1` and `11.0-2`. The current code uses `needs_int3_hack()` with `PROTON_ENABLE_INT3_HACK=1` override. Do not grep for the old comment.

> **Architecture note:** `#ifdef __x86_64__` means this patch **only compiles into an x86_64 Wine build**. A native arm64 CrossOver Wine would not include it. The DIY FOSS build (`04-building-crossover-wine.md`) produces exactly this configuration.

### Patch B — `NtDelayExecution` via QPC

**File:** `dlls/ntdll/unix/sync.c`  
**Purpose:** Reimplements relative (negative-timeout) waits using `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`. Some applications (including Endfield) are timing-sensitive.

```c
else if (timeout->QuadPart < 0)
{
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;)
    {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10; /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec  = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

> **⚠️ macOS concern:** Validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, timing may diverge (risk #4 in [08](08-risks-unknowns-open-questions.md)).

### Patch C — `ntoskrnl.exe` em-backports

**File:** `dlls/ntoskrnl.exe/{ntoskrnl.c, .spec, _private.h, sync.c}`  
**Purpose:** Implements 18 kernel functions that ACE's user-mode code calls. Stock Wine leaves these unimplemented, causing `wine: Call from ... to unimplemented function ntoskrnl.exe.<name>, aborting`.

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
| 0013 | `PsGetContextThread` | implement (no arch `#ifdef`) |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

> **Note:** `create_process_object` (0014) is the only process-creation patch — no wineserver patch is needed. Some functions carry 2023-dated headers; `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and the `create_process_object` fixup are dated July 2025.

### Patch D — (Removed) wintrust signature-check bypass

**Historical:** `dlls/wintrust/wintrust_main.c`  
**Status:** Removed from `11.0-7`. Previously forced `err = 0` when verifying `winex11.drv`/`winewayland.drv`. **macOS-irrelevant** — CrossOver uses `winemac.drv`, not X11/Wayland drivers.

> **⚠️ VERIFIER CORRECTION:** This was dw-proton's *only* detection-evasion patch. It has been dropped, and there is **no evidence** ACE performs this check on macOS.

---

## 3. Architecture Portability

The dw-proton patches were written for **upstream/Proton Wine**, not CrossOver's `winecx` fork. Porting requires addressing several divergences.

### 3.1 x86_64 under Rosetta 2 vs native arm64

| Patch | x86_64 under Rosetta 2 | native arm64 CrossOver |
|---|---|---|
| int3 hack (`KiUser*Dispatcher`) | ✅ Compiles (`#ifdef __x86_64__` satisfied) | ❌ Compiles out entirely |
| `NtDelayExecution` QPC | ✅ Portable | ✅ Portable |
| em-backports (`ntoskrnl.exe`) | ✅ Portable C | ✅ Portable C |
| wdfldr / `KeGetCurrentIrql` | ✅ Portable | ✅ Portable |

> **Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. CrossOver is moving toward native arm64 (dropping Rosetta ahead of ~macOS 28), which would

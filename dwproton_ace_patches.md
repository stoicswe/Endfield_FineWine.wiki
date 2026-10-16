# dwproton ACE Patches — How It Works

> **Section:** How It Works · **Project:** Endfield_FineWine · **Status:** Stable (ported and verified)
>
> This page explains the **dw-proton (Dawn Winery) ACE anti-cheat patches** that the Endfield_FineWine project ports to CrossOver's Wine. It covers what the patches are, why they are necessary for *Arknights: Endfield* on Apple Silicon macOS, how they are architected, and how they are applied and deployed.

---

## 1. Overview

### What dw-proton is

**dw-proton** (Dawn Winery) is a Proton fork focused on making gacha and online games with aggressive anti-cheat run under Wine on Linux. It carries a set of Wine patches that implement missing Windows kernel APIs, spoof dispatcher entry points, and adjust timing-sensitive waits — the exact surface area that *Arknights: Endfield*'s **ACE (Anti-Cheat Expert)** anti-cheat requires.

### What ACE is

ACE = **Anti-Cheat Expert**, Tencent Games' anti-cheat. It is a rebrand of **TenProtect ("TP")**, renamed in 2021. ACE ships:

| Component | Role |
|-----------|------|
| `ACE-BASE.sys` | Windows kernel driver (NT driver) |
| `ACE-Base64.dll` / `ACE-Service64.exe` | User-mode ACE components |
| `ACE-Setup64.exe` | Installer / service setup |

Wine cannot load a real Windows kernel driver. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

### Why these patches matter for Endfield_FineWine

CodeWeavers rated Endfield *"Installs, Will Not Run"* on macOS. The community consensus was that CrossOver + Endfield was impossible. Endfield_FineWine is the first known working setup, and the dw-proton ACE patches are the core of that solution — they let ACE's user-mode initialization proceed under CrossOver's Wine on Apple Silicon.

> **Scope & ethics:** This is compatibility work (same category as Valve's Proton on Linux). It does **not** bypass anti-cheat, modify game logic, or circumvent DRM. It adjusts the CrossOver/Wine environment so Endfield's ACE services can run uninterrupted. Running in an unsupported configuration may violate the game's Terms of Service; that risk is yours.

---

## 2. The ACE Anti-Cheat Challenge on macOS

### Why Linux solved it and macOS is harder

On Linux, dw-proton's patches are enough for Endfield to launch. On macOS through CrossOver, several extra layers exist:

| Layer | Linux (Proton) | macOS (CrossOver) |
|-------|---------------|-------------------|
| Wine build | Native x86_64 | x86_64 translated by **Rosetta 2** → arm64 |
| 32-bit support | Classic multilib / WoW64 | `win32on64` (macOS-specific, custom Clang) |
| Graphics | DXVK / VKD3D over native Vulkan | D3DMetal / DXMT / DXVK+MoltenVK → Metal |
| Sync | esync/fsync (eventfd/futex) | **MSync** (kqueue / Mach semaphores) |
| Anti-cheat patches | dw-proton applies cleanly | Must be ported to CrossOver's `winecx` fork |

The dw-proton int3 hack is guarded by `#ifdef __x86_64__` — it compiles into an x86_64 Wine build (which is what CrossOver on Apple Silicon uses under Rosetta 2), but would **not** compile into a future native arm64 CrossOver Wine.

---

## 3. Patch Inventory

The dw-proton ACE fix is organized into two families. The current-tree layout (release `11.0-7`) lives in the **wine-dwproton submodule fork** (`dawn-winery/wine-dwproton`, branch `base`). The older `patches/wine/` folder was deleted between releases `11.0-1` and `11.0-2`.

> **Fix commit:** `b816be489049a10453b470c6a12dcf552ea41773` (NelloKudo, 2026-01-26) — reorganized the patches and added the int3 spoof + gate.

### Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

Author: **Etaash Mathamsetty**. Plain portable C, no arch guards. These satisfy ACE's kernel-driver probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented.

| # | Function | Status | Purpose |
|---|----------|--------|---------|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex acquire |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | implement | Process session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation time |
| 0005 | `PsGetThreadProcess` | implement | Thread → process mapping |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check reason registration |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Deregister bug check reason |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Virtual address for physical page |
| 0010 | `PsGetProcessImageFileName` | implement | Process image file name |
| 0011 | `SeLocateProcessImageName` | implement | Security image name location |
| 0012 | `PsReferencePrimaryToken` | implement | Primary token reference |
| 0013 | `PsGetContextThread` | implement | Thread context retrieval |
| 0014 | `create_process_object` fix | fix | Process creation object fixup |
| 0015 | `SeLocateProcessImageName` follow-up | fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | stub | Persistent thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Physical memory range enumeration |
| 0018 | `PsGetProcessPeb` | implement | Process PEB access |

> `create_process_object` (0014) is the only process-creation patch — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.

### Family 2 — `misc-dw` (the HACKs)

| # | Patch | Author | Purpose | Arch |
|---|-------|--------|---------|------|
| 0001 | `mmdevapi` winealsa allow | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing-sensitivity | portable |
| 0005–0007 | `wdfldr.sys` stubs | dw | Windows Driver Framework loader | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | portable |
| 0010 | HACK `kernelbase` delay return for `VersionService.exe` | dw | Timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip overlay windows | dw | Overlay | portable (X11-only, macOS-irrelevant) |

The `wdfldr.sys` stubs matter because a driver like `ace-base.sys` binds against the Windows Driver Framework loader.

---

## 4. Patch A — The int3-Stub Hack (Verbatim)

This is the single most Endfield-specific and most architecture-fragile fix. It lives in `dlls/kernel32/module.c`.

### The code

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

And in `get_proc_address()`:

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

### How it works

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. The original patch carried the comment `/* workaround for tpshell */` — tying it directly to the TenProtect "TPShell" — but that comment was removed in current code when the patch was refactored.

### Gate and override

- **Process gate:** matches image names ending in `Endfield.exe` or `EM-Win64-Shipping.exe`.
- **Environment override:** `PROTON_ENABLE_INT3_HACK=1` force-enables it for any process.
- **Arch guard:** `#ifdef __x86_64__` — compiles only into x86_64 Wine. On ARM64, `asm("int3")` is meaningless and the whole block vanishes.

---

## 5. Patch C — `NtDelayExecution` via QPC (Verbatim)

Lives in `dlls/ntdll/unix/sync.c`, author Etaash Mathamsetty.

### The code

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
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

### How it works

ACE performs timing checks sensitive to sleep granularity. The standard relative-wait path uses `NtQuerySystemTime`; this patch replaces it with high-resolution `NtQueryPerformanceCounter` spin loops, avoiding anti-cheat timeouts. Commit message: *"Some applications are very timing sensitive."*

> **macOS concern:** validated on Linux x86_64; under Rosetta 2 + CrossOver MSync, timing may diverge. This is a known

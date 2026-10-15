# dwproton ACE Patches

> **Section:** How It Works · **Project:** Endfield_FineWine · **Status:** Implemented and verified
>
> This page documents the **dw-proton (Dawn Winery) anti-cheat patches** that make Arknights: Endfield's ACE (Anti-Cheat Expert) anti-cheat run under CrossOver Wine on Apple Silicon macOS. It covers the patch inventory, how each patch works, architecture considerations for porting to CrossOver, and step-by-step instructions for applying and verifying them.

---

## 1. Overview

### What dw-proton is

[dw-proton](https://dawn.wine/) (also known as Dawn Winery) is a Linux-focused Proton fork optimized for gacha games. It carries a set of Wine patches that allow **Arknights: Endfield** — and other ACE-protected titles — to launch on Linux where stock Wine/Proton fails.

### What ACE is

**ACE = Anti-Cheat Expert**, Tencent Games' anti-cheat solution. It is a rebrand of **TenProtect ("TP")**, renamed in 2021. ACE ships:

| Component | Role |
|-----------|------|
| `ACE-BASE.sys` | Windows kernel driver (NT driver) |
| `ACE-Base64.dll` | User-mode ACE component |
| `ACE-Service64.exe` / `ACE-Setup64.exe` | Service orchestration |
| `gsp` / `gsp_core.dll` | VMProtect/TenProtect shell (historical beta client) |

> **Important:** Wine cannot load a real Windows kernel driver. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

### Why these patches matter

On Linux, dw-proton's patches are sufficient for Endfield to launch. On macOS under CrossOver, they form the **stage-2** layer of the fix:

1. **Stage 1** (project-specific): Rosetta 2 signal-handling fixes for VMProtect/TenProtect (`0F 1F` NOP skip, `mov cr3` privileged-instruction classification).
2. **Stage 2** (this page): The dw-proton ACE patch port — `ntoskrnl.exe` backports, dispatcher int3 spoof, and QPC timing.

Without stage 2, the game reaches ACE init and aborts on missing `ntoskrnl.exe` exports or dispatcher-detection failures.

---

## 2. Patch Inventory

The dw-proton fix commit is **`b816be489049a10453b470c6a12dcf552ea41773`** (author: NelloKudo, 2026-01-26). The patches live in the **`wine-dwproton`** submodule fork (branch `base`), not in a `patches/wine/` folder (that folder was deleted between releases `11.0-1` and `11.0-2`).

### Patch family 1 — `em-backports` (`ntoskrnl.exe` implementations)

Author: **Etaash Mathamsetty**. Plain portable C, no arch guards. These satisfy ACE's kernel-driver probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented.

| # | Function | Status | Purpose |
|---|----------|--------|---------|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex acquire |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | implement | Process session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation time |
| 0005 | `PsGetThreadProcess` | implement | Thread → process lookup |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug-check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug-check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Deregister bug-check callback |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Virtual address for physical page |
| 0010 | `PsGetProcessImageFileName` | implement | Process image file name |
| 0011 | `SeLocateProcessImageName` | implement | Security image-name lookup |
| 0012 | `PsReferencePrimaryToken` | implement | Primary token reference |
| 0013 | `PsGetContextThread` | implement | Thread context capture |
| 0014 | `create_process_object` fix | fix | Process creation object fixup |
| 0015 | `SeLocateProcessImageName` follow-up | fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | stub | Thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Physical memory range enumeration |
| 0018 | `PsGetProcessPeb` | implement | Process PEB access |

> **Note:** `create_process_object` (0014) is the only process-creation patch — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.

### Patch family 2 — `misc-dw` (the HACKs)

Mixed authors. Larger than earlier drafts suggested — not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|-------|--------|---------|------|
| 0001 | `mmdevapi` allow winealsa | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing-sensitive applications | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip overlay windows | dw | Overlay | portable (X11-only, macOS-irrelevant) |

> The `wdfldr.sys` stubs (0005–0007) matter because the WDF loader is what a driver like `ace-base.sys` would bind against. The `VersionService.exe` timing HACK (0010) is worth watching if ACE stalls under CrossOver.

---

## 3. Deep Dive: The int3-stub Hack

This is the single most Endfield-specific and most architecture-fragile fix. It lives in `dlls/kernel32/module.c`.

### The code (verbatim, current `11.0-7`)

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

```python

### How it works

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

- **`tpshell`** = Tencent/ACE `tp` shell loader (the original patch carried the comment `/* workaround for tpshell */`, which was removed when the gate patch replaced it).
- **Gate:** matches process image name ending in `Endfield.exe` OR `EM-Win64-Shipping.exe`, or force-enabled via `PROTON_ENABLE_INT3_HACK=1`.
- **Arch guard:** `#ifdef __x86_64__` — compiles only into an x86_64 Wine build. On native arm64, the hack compiles out entirely.

### Corrections vs. earlier drafts

- The `/* workaround for tpshell */` comment is **not** in current code. It was in the original spoof patch (Ziia Shi, 2026-01-20) and was deleted when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`.
- The gate matches **both** `Endfield.exe` and `EM-Win64-Shipping.exe`, plus the env override.

---

## 4. Deep Dive: `NtDelayExecution` via QPC

Located in `dlls/ntdll/unix/sync.c`, author Etaash Mathamsetty. ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

### The code (verbatim)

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

Commit message: *"Some applications are very timing sensitive."*

> **macOS concern:** validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge. This is a known risk to verify during testing.

---

## 5. The Wintrust Bypass (Historical)

The historical patch `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch` (author NelloKudo, 2025-12-31) added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`. In `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it forced `err = 0` — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

| Property | Detail |
|----------|--------|
| Status | **Removed** from dw-proton `11.0-7` |
| macOS relevance | **None** — targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv` |
| Significance | It was dw-proton's **only** detection-evasion patch |

dw-proton does **not** hide Wine exports (`wine_get_version`, etc.) or perform registry hiding for Endfield. On Linux, ACE tolerates Wine's fingerprints. Whether macOS/CrossOver needs the separate `Hide_Wine_Exports` lever is an empirical question — dw-proton is not evidence that it's required.

---

## 6. Porting to CrossOver: Architecture Considerations

CrossOver's Wine is **not** Proton's Wine. Key differences:

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | D3DMetal, DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | MSync (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| Anti

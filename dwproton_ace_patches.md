# dw-proton ACE Patches

## Overview

The **dw-proton** (Dawn Winery) project provides the Linux-side patches that make **Arknights: Endfield**'s **ACE anti-cheat** work under Wine. This document details how those patches are ported into the CrossOver Wine build used by Endfield_FineWine, enabling the game to run on Apple Silicon macOS.

> **What this covers:** the patch-level inventory of the dw-proton ACE fixes, their exact code shape, how they apply to CrossOver's Wine 11.0 fork, and the architecture decisions that make them work under Rosetta 2.

For the full story of how these patches fit into the working solution, see [13-working-solution.md](13-working-solution.md). For the Rosetta 2 signal fixes that work alongside them, see the stage-1 patches documentation.

---

## Why dw-proton?

**ACE (Anti-Cheat Expert)** — Tencent's rebrand of **TenProtect ("TP")** — ships a Windows kernel driver (`ACE-BASE.sys`) plus user-mode components. Wine/CrossOver cannot load a real Windows kernel driver, so any ACE title that *hard-requires* the `.sys` driver is a dead end under Wine.

Endfield is launchable because its live ACE runs in a **user-mode-capable path**, but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

**dw-proton** (the "gacha games" Proton fork) solved this on Linux. The fix was identified by GE-Proton's maintainer as commit [`b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773) — "4 misc patches imported from upstream wine." This repository ports those patches (plus the full dw-proton patch set) into CrossOver's Wine 11.0.

---

## Patch Architecture

The dw-proton ACE patches span **three Wine modules** and address **three distinct problem areas**:

| Module | Patch | Problem Solved |
|---|---|---|
| `dlls/ntoskrnl.exe/` | 17 `ntoskrnl.exe` em-backports | ACE's kernel driver calls unimplemented NT kernel exports |
| `dlls/kernel32/module.c` | `KiUser*Dispatcher` int3 spoof | tpshell (VMProtect/TenProtect) hooks dispatcher entry points to detect debuggers |
| `dlls/ntdll/unix/sync.c` | `NtDelayExecution` QPC timing | ACE performs timing checks sensitive to sleep granularity |

Additionally, the stage-1 Rosetta 2 fixes in `dlls/ntdll/unix/signal_x86_64.c` handle two macOS-specific bugs that occur *before* the ACE patches even matter.

---

## Patch Family 1 — `ntoskrnl.exe` Em-Backports

### What They Solve

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`), which expects standard NT kernel exports. Stock Wine leaves many of these unimplemented. When ACE calls an unimplemented `ntoskrnl.exe` function, Wine aborts with:

```javascript
wine: Call from <addr> to unimplemented function ntoskrnl.exe.<name>, aborting
```javascript

The documented Linux failure (WineHQ bug 59411) was specifically `PsGetProcessImageFileName`. The em-backports implement or stub the functions ACE's driver calls.

### The 17 Backported Functions

All confirmed present in dw-proton release `11.0-7`. Author: **Etaash Mathamsetty**. Plain portable C — no architecture guards.

| # | Function | Status | Purpose |
|---|---|---|---|
| 1 | `KeAcquireGuardedMutex` | implement | Guarded mutex acquisition |
| 2 | `KeReleaseGuardedMutex` | implement | Guarded mutex release |
| 3 | `PsGetProcessSessionId` | implement | Process session metadata |
| 4 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation timing |
| 5 | `PsGetThreadProcess` | implement | Thread→process mapping |
| 6 | `KeRegisterBugCheckCallback` | stub | Bug check callback registration |
| 7 | `KeRegisterBugCheckReasonCallback` | stub | Bug check reason callback |
| 8 | `KeDeregisterBugCheckReasonCallback` | stub | Bug check reason deregistration |
| 9 | `MmGetVirtualForPhysical` | semi-stub | Virtual↔physical address translation |
| 10 | `PsGetProcessImageFileName` | implement | Process image name (the 59411 blocker) |
| 11 | `SeLocateProcessImageName` | implement | Process image name lookup |
| 12 | `PsReferencePrimaryToken` | implement | Process primary token reference |
| 13 | `PsGetContextThread` | implement | Thread context retrieval |
| 14 | `create_process_object` fix | fix in `ntoskrnl.c` | Process creation fixup |
| 15 | `SeLocateProcessImageName` follow-up | fix | Follow-up correction |
| 16 | `KeCapturePersistentThreadState` | stub | Persistent thread state capture |
| 17 | `MmGetPhysicalMemoryRanges` | implement | Physical memory range enumeration |
| 18 | `PsGetProcessPeb` | implement | Process Environment Block lookup |

> **Note:** `create_process_object` (#14) is the *only* process-creation patch in the set — there is no wineserver patch. It is the one most likely to conflict with CrossOver's `win32on64` tree and should be reviewed carefully during porting.

### Superset Source

The related **[wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)** project implements *additional* kernel exports not all present in dw-proton:

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`
- `KeIpiGenericCall`
- `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation (PF/SF/OF; AF was a TODO)

If milestone diagnostics reveal an `ntoskrnl` function that dw-proton doesn't cover, pull it from there.

---

## Patch Family 2 — `KiUser*Dispatcher` int3 Spoof

### What It Solves

**tpshell** (the VMProtect/TenProtect protector in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. On Linux, this is the patch that makes the protector run.

The patch spoofs `GetProcAddress` for these two symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses. The original patch (Ziia Shi, 2026-01-20) carried the comment `/* workaround for tpshell */` — note this comment was **removed** in later refactors, so don't grep for it in current sources.

### Code Shape

In `dlls/kernel32/module.c`:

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
        (strcmp(function, "KiUserApcDispatcher") == 0 || strcmp(function, "KiUserCallbackDispatcher") == 0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```text

### Gate Conditions

The hack is active when **all** of the following are true:

1. **Architecture:** `__x86_64__` is defined (satisfied by the Rosetta-translated build)
2. **Process name:** The process image name ends in `Endfield.exe` **or** `EM-Win64-Shipping.exe`
3. **Environment override:** `PROTON_ENABLE_INT3_HACK=1` can force-enable it regardless of process name

### ⚠️ Architecture Portability

This is the **most arch-fragile patch** in the set:

| Build Target | int3 Hack Compiles? |
|---|---|
| x86_64 under Rosetta 2 (current) | ✅ Yes — `#ifdef __x86_64__` satisfied |
| Native arm64 CrossOver | ❌ No — `needs_int3_hack`, `int3_stub`, and the spoof branch all vanish; `asm("int3")` is meaningless on ARM |

This is why Endfield_FineWine targets an **x86_64 CrossOver base under Rosetta 2** — it is the only configuration where the load-bearing int3 dispatcher spoof exists.

---

## Patch Family 3 — `NtDelayExecution` QPC Timing

### What It Solves

ACE performs timing checks sensitive to sleep granularity. The standard Wine `NtDelayExecution` implementation uses `clock_nanosleep` for relative waits, which under Rosetta 2 + MSync may not provide the timing precision ACE expects.

### Code Shape

In `dlls/ntdll/unix/sync.c`, the relative-wait (negative-timeout) branch:

```c
else if (timeout->QuadPart < 0)
{
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;)
    {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if ( select( 0, NULL, NULL, NULL, &tv ) != -1 ) break;
    }
}
```sql

Commit message: *"Some applications are very timing sensitive."*

### ⚠️ macOS Concern

This busy-wait was validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, the timing may diverge. If ACE stalls intermittently under CrossOver, this is the first patch to investigate.

---

## Additional dw-proton Patches (Non-ACE)

The dw-proton tree also carries several other patches that are part of the port:

### `wdfldr.sys` Stubs

The Windows Driver Framework loader that `ace-base.sys` would bind against:

| Patch | Purpose |
|---|---|
| `wdfldr.sys` add stub dll | WDF loader stub |
| `wdfldr.sys` semi-implement `WdfVersionBind` | WDF version binding |
| `wdfldr.sys` populate `WdfDriverMiniportUnload` table | WDF miniport unload table |

### Other Misc Patches

| # | Patch | Purpose | macOS Relevance |
|---|---|---|---|
| 1 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | ALSA driver under env flag | macOS-irrelevant (no ALSA) |
| 5-7 | `wdfldr.sys` stubs | WDF loader | ✅ Ported |
| 8 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | IRQL stub | ✅ Ported |
| 9 | `win32u` fix `NtUserEnableMouseInPointer` | Mouse-in-pointer | ✅ Ported |
| 10 | `kernelbase` delay return for `VersionService.exe` | Timing HACK (process-gated) | ✅ Ported |
| 11 | `ntdll` stop unwinding on access violation | AV unwind fix | ✅ Ported |
| 12 | `winex11` skip some overlay windows | Overlay HACK | ❌ X11-only, macOS-irrelevant |

---

## The Wintrust Bypass — Removed

The historical **fourth patch** in commit `b816be489` was a **wintrust signature-check bypass** that hid `winex11.drv` / `winewayland.drv` from ACE's signature verification. It was:

- **Real historically** — dw-proton's *only* detection-evasion patch
- **Removed** from the tree before release `11.0-7`
- **macOS-irrelevant** — it targets `winex11.drv`/`winewayland.drv`; CrossOver on macOS uses `winemac.drv`

No Wine-export hiding, registry hiding, or Wine-presence environment-detection patches are part of the dw-proton ACE set. On Linux, ACE tolerates Wine's telltale exports.

---

## How the Patches Are Applied

The patches are applied to CrossOver 26.3's Wine 11.0 source tree during the build process:

```bash
./scripts/build-wine.sh apply    # git apply all patches (verified to apply cleanly)
```bash

### Patch Layout

```text
patches/
├── stage1-macos/                  # Our Rosetta 2 signal fixes
│   └── signal_x86_64.c            # 0F 1F NOP-skip + privileged instr → PRIV_INSTRUCTION
└── stage2-dwproton/               # dw-proton ACE patches
    ├── ntoskrnl.exe/              # 17 em-backports
    ├── kernel32/module.c          # KiUser*Dispatcher int3 spoof
    └── ntdll/unix/sync.c          # NtDelayExecution QPC timing
```text

### Module Swap

After building, only **three core modules** are swapped into a copy of `CrossOver.app`:

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries. The swap is automated by [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh).

---

## The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap script bakes `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This ensures D3DMetal initializes correctly and the graphics backend is applied per

# dwproton ACE Patches

## Overview

The **dw-proton (Dawn Winery)** project provides the foundation for running Arknights: Endfield on Linux via Proton. This documentation covers the specific ACE (Anti-Cheat Expert) patches that enable Endfield to launch, how they were ported to CrossOver on macOS, and the technical details of each patch.

> **Note:** The dw-proton patches span **two stages** of the Endfield_FineWine project. Stage 1 fixes the `EndfieldBase.dll` VMProtect/TenProtect protector fault (Rosetta 2 NOP handling). Stage 2 applies the dw-proton ACE patches (int3 spoof, ntoskrnl em-backports, QPC timing). Both are required for a working setup.

---

## The ACE Anti-Cheat System

### Architecture

ACE consists of two primary components:

| Component | Description |
|---|---|
| **Kernel Driver** (`ACE-BASE.sys`) | Real Windows kernel driver installed under `System32\drivers`. ACE communicates with its driver to perform integrity checks and environment probing. |
| **User-Mode** (`ACE-Base64.dll`, `ACE-Service64.exe`) | Runs in user space but calls into Windows kernel APIs via `ntoskrnl.exe`. ACE resolves dispatcher entry points (`KiUserApcDispatcher`, `KiUserCallbackDispatcher`) to install hooks and detect the environment. |

> **Critical:** Wine cannot load a real Windows kernel driver. Endfield launches under dw-proton because its ACE takes a **user-mode-capable path** that doesn't hard-require the `.sys` driver, but it still calls into `ntoskrnl.exe` functions that stock Wine leaves unimplemented.

### Why Linux Works, macOS Fails

| Platform | Failure Point | What dw-proton Fixes |
|---|---|---|
| **Linux** | After ACE loads: `unimplemented function ntoskrnl.exe.<X>, aborting` | Em-backports + int3 spoof |
| **macOS (CrossOver)** | **Before ACE loads**: protector loop in `EndfieldBase.dll` (0x6CD268 execute-fault → collided unwind → stack overflow) | Stage 1 Rosetta fixes + Stage 2 dw-proton patches |

The macOS blocker is **two stages deep**: first the VMProtect/TenProtect protector (`EndfieldBase.dll`), then ACE. The dw-proton patches address Stage 2, but Stage 1 must be cleared first.

---

## Patch Inventory

### Patch Family 1: `em-backports` (`ntoskrnl.exe` implementations)

Author: **Etaash Mathamsetty**. These implement/stub the kernel functions ACE calls. All 18 confirmed present in dwproton `11.0-7`'s `ntoskrnl.exe.spec`.

| # | Function | Status | Purpose |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex primitives for ACE |
| 0002 | `KeReleaseGuardedMutex` | implement | Release guarded mutex |
| 0003 | `PsGetProcessSessionId` | implement | Process session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation time |
| 0005 | `PsGetThreadProcess` | implement | Thread-to-process mapping |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check reason registration |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Bug check reason deregistration |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Virtual-to-physical address translation |
| 0010 | `PsGetProcessImageFileName` | implement | Process image file name |
| 0011 | `SeLocateProcessImageName` | implement | Locate process image name |
| 0012 | `PsReferencePrimaryToken` | implement | Primary token reference |
| 0013 | `PsGetContextThread` | implement (no arch `#ifdef`) | Thread context |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` | Process creation object fix |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | stub | Persistent thread state |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | implement | PEB retrieval |

> **Key file:** `dlls/ntoskrnl.exe/ntoskrnl.c` — contains the `create_process_object` fixup (the only process-creation patch; no wineserver patch).

### Patch Family 2: `misc-dw` (the HACKs)

Mixed authors. Larger than earlier drafts stated — not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005–0007 | `wdfldr.sys` stubs | dw | WDF loader stubs | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

### Patch A — the int3-stub hack (verbatim, current `11.0-7`)

Located in `dlls/kernel32/module.c`. The single most Endfield-specific and arch-fragile fix.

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
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```python

...and in `get_proc_address()`:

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

**Mechanism:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

**Corrections vs. earlier drafts:**
- The `/* workaround for tpshell */` comment was **removed** from current code (it was in the original spoof patch and deleted when the gate patch replaced it with `needs_int3_hack()`).
- The gate matches `Endfield.exe` **OR** `EM-Win64-Shipping.exe` plus `PROTON_ENABLE_INT3_HACK=1`.

### Patch C — `NtDelayExecution` via QPC (verbatim)

`dlls/ntdll/unix/sync.c`, relative-wait (negative-timeout) branch, author Etaash Mathamsetty. Uses `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

Commit message: *"Some applications are very timing sensitive."* ⚠️ **macOS concern:** validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge.

### The wintrust bypass — real, but removed (and macOS-irrelevant)

Historical patch `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch` (author NelloKudo, 2025-12-31) added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`; in `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `...winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

- **Removed** from the tree in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches for `needs_wintrust_fixes`/`winewayland`).
- **macOS-irrelevant** regardless: it targets `winex11.drv`/`winewayland.drv`. CrossOver on macOS uses `winemac.drv`.

---

## Porting to CrossOver on macOS

### Architecture Differences

| Aspect | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **Wine fork** | `winecx` + `win32on64` | Upstream Wine + multilib / WoW64 |
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI driver** | `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | D3DMetal, DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | MSync (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **Anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

**dw-proton patches cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

### The `#ifdef __x86_64__` Guard

The int3 hack only compiles into an **x86_64 Wine build**. A native arm64 CrossOver Wine would **not** contain it — the `asm("int3")` is meaningless on ARM. This is why the DIY FOSS build ([04](04-building-crossover-wine.md)) that produces x86_64 Wine under Rosetta 2 is the required path.

### Rebase Conflicts

- dw-proton patches target **upstream/Proton Wine**, not CrossOver's `winecx` + `win32on64` fork.
- The `patches/wine/` folder was **deleted** between dwproton releases `11.0-1` and `11.0-2`; patches now live as commits in the `wine-dwproton` submodule fork (`dawn-winery/wine-dwproton`, branch `base`).
- **Implementer must diff the `wine-dwproton` `base` branch against its upstream Wine base** — do **not** look for `patches/wine/`.

---

## Porting Workflow

### Step 1

# dw-proton ACE Patches

How the **dw-proton** anti-cheat patches from Linux are ported into FineWine's patched CrossOver build, what each patch family does, and how they let **Arknights: Endfield**'s ACE anti-cheat run on Apple Silicon.

> [!NOTE]
> This page is part of the **[How It Works](../README.md)** section. It covers the patch-level details behind the patched CrossOver path (FineWine Patcher). For installation steps, see [installation.md](../installation.md). For the standalone FineWine app, see [finewine-app/README.md](../../finewine-app/README.md).

---

## Contents

- [Overview](#overview)
- [What dw-proton is](#what-dw-proton-is)
- [ACE architecture on Windows](#ace-architecture-on-windows)
- [Patch inventory](#patch-inventory)
  - [em-backports (ntoskrnl.exe implementations)](#em-backports-ntoskrnlexe-implementations)
  - [misc-dw (int3 spoof, QPC timing, and helpers)](#misc-dw-int3-spoof-qpc-timing-and-helpers)
  - [ace-core (ACE-CORE driver support)](#ace-core-ace-core-driver-support)
- [How the patches are applied](#how-the-patches-are-applied)
- [Relationship with the Rosetta 2 fixes](#relationship-with-the-rosetta-2-fixes)
- [Architecture diagram](#architecture-diagram)
- [Limitations and known issues](#limitations-and-known-issues)
- [Troubleshooting](#troubleshooting)
- [Related documentation](#related-documentation)

---

## Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, Tencent's anti-cheat system. On Linux, the dw-proton project (Dawn Winery) made Endfield launch under Wine/Proton by porting a small set of Wine patches that satisfy ACE's kernel-driver probes, dispatcher hooks, and timing checks.

FineWine ports those same patches to **CrossOver 26.3's Wine** on Apple Silicon. They are applied during the build (`scripts/build-wine.sh apply`) and then swapped into a copy of CrossOver (`scripts/swap-into-crossover.sh`). Without them, ACE aborts before the game reaches its login screen.

> [!WARNING]
> These patches are **compatibility work**, not cheats. They let ACE's own code run uninterrupted in Wine; they do not bypass, disable, or modify anti-cheat logic. Using FineWine to run Endfield is your choice and the risk is yours. See the [repository scope note](../../README.md#scope--ethics).

---

## What dw-proton is

**dw-proton** (also written **dwproton**, "Dawn Winery") is a Proton fork focused on gacha and anti-cheat-heavy games. Its maintainer identified the fix that makes Endfield launch on Linux as commit `b816be489…` — described loosely as "4 misc patches imported from upstream wine," but in reality a larger set spanning:

| Patch family | What it addresses |
|---|---|
| **int3 dispatcher spoof** | ACE's TenProtect ("tpshell") probe of `KiUserApcDispatcher` / `KiUserCallbackDispatcher` |
| **ntoskrnl.exe em-backports** | Missing kernel exports ACE's driver calls |
| **`NtDelayExecution` via QPC** | ACE's timing-sensitive sleep behavior |
| **ace-core series** | The late-2026 `ACE-CORE*.sys` driver that replaced `ACE-BASE.sys` |

The patches live in this repository under:

- `patches/x64/stage2-dwproton/em-backports/` — 17 patches
- `patches/x64/stage2-dwproton/misc/` — 4 patches (int3 spoof, gate, QPC timing, plus helpers)
- `patches/x64/stage2-dwproton/ace-core/` — 20 patches (ACE-CORE support)

> [!NOTE]
> dw-proton moved its Wine patches out of a `patches/wine/` folder (deleted between releases `11.0-1` and `11.0-2`) into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). FineWine's inventory is verified against dw-proton release `11.0-7` (Wine submodule `e75e5bd2…`).

---

## ACE architecture on Windows

ACE has two parts that both matter under Wine:

| Component | File(s) | Role |
|---|---|---|
| **Kernel driver** | `ACE-BASE.sys` (older), `ACE-CORE*.sys` (late-2026 update) | Installs under `System32\drivers`, registers device objects, performs integrity checks |
| **User-mode service** | `ACE-Service64.exe`, `ACE-Setup64.exe` | Installs/starts the driver, talks to the game client |
| **Game client** | `ACE-Base64.dll` | Loaded by `Endfield.exe`, handshakes with the service |

Wine cannot load a real Windows kernel driver. Endfield is launchable because its live ACE can take a **user-mode-capable path** — but that user-mode code still calls `ntoskrnl.exe` kernel APIs that stock Wine leaves unimplemented, and it probes the environment to detect Wine.

The dw-proton patches close those gaps so ACE initialization proceeds.

---

## Patch inventory

### em-backports (ntoskrnl.exe implementations)

Author: **Etaash Mathamsetty**. Plain portable C, no architecture guards. These implement or stub the NT kernel exports that ACE's driver probes and that stock Wine leaves unimplemented (the documented "unimplemented function in ntoskrnl.exe" hang).

All 18 are confirmed present in dw-proton `11.0-7`'s `ntoskrnl.exe.spec`.

| # | Function | Kind |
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
| 0013 | `PsGetContextThread` | implement |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

> [!NOTE]
> `create_process_object` (0014) is the **only** process-creation patch in this family — there is no wineserver patch — and it is the one most likely to conflict with CrossOver's tree during rebasing.

### misc-dw (int3 spoof, QPC timing, and helpers)

Mixed authors. Larger than earlier drafts suggested — not just the int3 hack plus `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under env flag | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher` / `KiUserCallbackDispatcher`** | Ziia Shi | defeat ACE dispatcher probe | ⚠️ x86_64 only |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ x86_64 only |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | mouse-in-pointer | portable |
| 0010 | HACK `kernelbase` delay return for `VersionService.exe` | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, macOS-irrelevant) |

#### Patch A — the int3-stub hack (verbatim)

The single most Endfield-specific and architecture-fragile fix. In `dlls/kernel32/module.c`:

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

```python

**Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

> [!WARNING]
> This patch is `#ifdef __x86_64__`-guarded. It **only compiles into an x86_64 Wine build** — exactly what FineWine's DIY build produces under Rosetta 2. A native arm64 CrossOver Wine would compile it out entirely, losing the spoof.

#### Patch C — `NtDelayExecution` via QPC (verbatim)

In `dlls/ntdll/unix/sync.c`, relative-wait (negative-timeout) branch:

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

> [!CAUTION]
> Validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, the busy-wait timing may diverge. This is a known risk area.

### ace-core (ACE-CORE driver support)

The late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that bug-checked at entry under Wine. The `ace-core` series (20 patches) adds the missing exports and plumbing:

| # | Ported as | Downstream id | What it fixes |
|---|---|---|---|
| 1 | `ace-core/0003` | `dwproton/0004` (`09a9cb034e`) | **`KeBugCheckEx 0x65636157`** — sets bits 48–63 of the `DriverInit` return address so ACE's "invoked by the kernel?" check passes |
| 2 | `ace-core/0007` | `macos/0007` | ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` without one. Adds `programs/lsass` + starts it from `wineboot` |
| 3 | `ace-core/0005` | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` must be the bare service name, not the full registry path |
| 3 | `ace-core/0004` | `dwproton/0005` (`593daa15ba`) | `M

# dwproton ACE Patches

> **Section:** How It Works · **Project:** Endfield_FineWine · **Status:** Core compatibility layer
>
> This page documents the **dw-proton ACE anti-cheat patches** — the Wine patches that allow Arknights: Endfield's Anti-Cheat Expert (ACE) protection to initialize and run under Wine on Apple Silicon macOS. It covers what the patches are, how they work, how they are ported to CrossOver, and how to apply and verify them.

---

## 1. Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, Tencent's anti-cheat system (a rebrand of TenProtect, "TP"). ACE consists of:

- A **user-mode component** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`)
- A **kernel driver** (`ACE-BASE.sys`, and newer `ACE-CORE*.sys` variants)
- A **protector layer** (`EndfieldBase.dll`, VMProtect/TenProtect "tpshell")

Wine cannot load a real Windows kernel driver, so Endfield can only run if ACE takes its **user-mode-capable path**. Even then, that user-mode code calls Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

The **dw-proton** project (Dawn Winery, a Proton fork for gacha games) solved this on Linux with a set of Wine patches. This project **ports those patches to CrossOver's Wine 11.0** so Endfield can launch on Apple Silicon.

> [!NOTE]
> These patches do **not** bypass or disable ACE. They make Wine look and behave enough like Windows that ACE's own initialization proceeds uninterrupted. This is compatibility work in the same category as Valve's Proton on Linux.

---

## 2. Patch Inventory

The dw-proton fix commit is **`b816be489049a10453b470c6a12dcf552ea41773`** (NelloKudo, 2026-01-26). Despite early descriptions as "4 misc patches," it actually reorganizes and adds several patch families.

> [!IMPORTANT]
> Structural finding: dw-proton **deleted the `patches/wine/` folder** between releases `11.0-1` and `11.0-2`. The Wine patches now live as commits in a submodule fork: `dawn-winery/wine-dwproton.git` (branch `base`). To obtain the patches, diff that fork against its upstream Wine base — do not look for `patches/wine/`.

### Patch Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

Author: **Etaash Mathamsetty**. Plain portable C, no architecture guards. These satisfy ACE's kernel-driver probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented.

All 18 are confirmed present in dw-proton release `11.0-7`'s `ntoskrnl.exe.spec`:

| # | Function | Status | Purpose |
|---|----------|--------|---------|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex acquire |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | implement | Process session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation time |
| 0005 | `PsGetThreadProcess` | implement | Thread → process lookup |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Deregister bug check callback |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Memory translation |
| 0010 | `PsGetProcessImageFileName` | implement | Process image name |
| 0011 | `SeLocateProcessImageName` | implement | Security image name lookup |
| 0012 | `PsReferencePrimaryToken` | implement | Token reference |
| 0013 | `PsGetContextThread` | implement | Thread context |
| 0014 | `create_process_object` fix | fix | Process creation fix |
| 0015 | `SeLocateProcessImageName` follow-up | fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | stub | Thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | implement | Process PEB access |

> `create_process_object` (0014) is the **only** process-creation patch — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.

### Patch Family 2 — `misc-dw` (the HACKs)

Mixed authors. Larger than early drafts suggested:

| # | Patch | Author | Purpose | Arch |
|---|-------|--------|---------|------|
| 0001 | `mmdevapi` ALSA allow | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ x86_64 only |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ x86_64 only |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip overlay windows | dw | Overlay | X11-only, macOS-irrelevant |

The `wdfldr.sys` stubs (0005–0007) matter because a driver like `ace-base.sys` would bind against the WDF loader. The second process-gated timing HACK (`VersionService.exe`, 0010) is worth watching if ACE stalls under CrossOver.

---

## 3. Patch A — The int3-Stub Hack (Verbatim)

This is the single most Endfield-specific and architecture-fragile fix. It lives in `dlls/kernel32/module.c`:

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

ACE resolves these two `ntdll` dispatcher entry points via `GetProcAddress` to hook them or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. The original patch carried the comment `/* workaround for tpshell */` — tying it directly to the TenProtect "TPShell" — but that comment was **removed** in current code when the gate patch replaced it with `needs_int3_hack()`.

### Gate conditions

The hack activates when the process image name ends in **`Endfield.exe`** OR **`EM-Win64-Shipping.exe`**, or when the environment variable **`PROTON_ENABLE_INT3_HACK=1`** is set.

> [!WARNING]
> This patch is guarded by `#ifdef __x86_64__`. It **only compiles into an x86_64 Wine build**. A native arm64 CrossOver Wine would compile it out entirely. The project targets x86_64 CrossOver under Rosetta 2 for this reason.

---

## 4. Patch C — `NtDelayExecution` via QPC (Verbatim)

Located in `dlls/ntdll/unix/sync.c`, in the relative-wait (negative-timeout) branch:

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

Commit message: *"Some applications are very timing sensitive."*

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

> [!CAUTION]
> Validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, busy-wait timing may diverge. This is a known risk to monitor during testing.

---

## 5. The Wintrust Bypass — Historical, Removed, macOS-Irrelevant

The historical patch `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch` (author NelloKudo) added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`. In `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it forced `err = 0` — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

- This was **dw-proton's only detection-evasion patch**.
- It was renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified absent in `11.0-7`.
- **macOS-irrelevant:** it targets `winex11.drv`/`winewayland.drv`. CrossOver on macOS uses `winemac.drv`, so this patch does nothing here.

dw-proton carries **no** `wine_get_version` export hiding, no registry hiding, and no Wine-presence environment-detection patch (other than the removed wintrust one). On Linux, ACE tolerates Wine's telltale exports. Export/OS spoofing is a *try-it* lever for macOS, not a known requirement.

---

## 6. Architecture Portability

| Patch | x86_64 under Rosetta (CrossOver) | Native arm64 CrossOver |
|-------|----------------------------------|------------------------|
| int3 hack (misc 0002/0003) | ✅ Compiles (`#ifdef __x86_64__`) | ❌ Compiles out entirely |
| `NtDelayExecution` QPC (misc 0004) | ✅ Portable | ✅ Portable |
| em-backports (all 18) | ✅ Portable C | ✅ Portable C |
| wdfldr / `KeGetCurrentIrql` / misc | ✅ Portable | ✅ Portable |

**Bottom line:** target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and QPC fix but **loses the int3 spoof**, which may be essential for ACE.

---

## 7. How the Patches Work Together

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Protector["Protector Armor (VMProtect / TenProtect)"]
    Protector -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Protector|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
```javascript

1. **Protector stage:** VMProtect emits `0F 1F` NOPs pervasively. Rosetta 2 faults on them. The NOP-skip fix lets the protector run.
2. **ACE driver stage:** ACE's driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. Rosetta mis-classifies this as an illegal instruction instead of a general-protection fault. The

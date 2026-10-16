# dw-proton ACE Patches

> **Section:** How It Works · **Project:** Endfield_FineWine · **Status:** Core porting target
>
> This page documents the **dw-proton (Dawn Winery) Wine patches** that make Arknights: Endfield launch on Linux, and which this project ports to CrossOver's Wine 11.0 for Apple Silicon macOS. These patches are the technical heart of the compatibility layer — without them, ACE anti-cheat aborts before the game reaches the login screen.

---

## 1. Overview

The dw-proton patches are a set of Wine modifications originally developed for Linux Proton to get ACE (Anti-Cheat Expert, Tencent's rebrand of TenProtect/"TP")-protected games running. Endfield is one of the titles that requires them.

On Linux, dw-proton makes Endfield launch with four logical patch areas:

| Patch area | File(s) | Purpose |
|---|---|---|
| **int3 dispatcher spoof** | `dlls/kernel32/module.c` | Defeats ACE's TenProtect dispatcher-hook / environment probe |
| **ntoskrnl.exe em-backports** | `dlls/ntoskrnl.exe/*` | Implements/stubs kernel functions ACE's driver calls |
| **NtDelayExecution QPC timing** | `dlls/ntdll/unix/sync.c` | Replaces relative waits with high-resolution QPC spin loops |
| **wintrust signature bypass** | `dlls/wintrust/wintrust_main.c` | *(Historical — removed; macOS-irrelevant)* |

> **Important:** These patches do **not** bypass anti-cheat. They adjust the Wine environment so ACE's own user-mode and kernel-mode components can run uninterrupted, exactly as the project's ethics statement requires.

---

## 2. Structural Layout — Where the Patches Live

### ⚠️ `patches/wine/` No Longer Exists

Older documentation and the GE-Proton issue #433 reference a `patches/wine/` folder in dw-proton. **That folder was deleted between releases `11.0-1` and `11.0-2`.** The Wine patches are now baked directly as commits into a **submodule Wine fork**:

```text
Wine fork:      dawn.wine/dawn-winery/wine-dwproton.git   (branch: base)
Release 11.0-7: wine submodule pinned at commit e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
```text

**Implication for implementers:** To obtain the patches, diff the `wine-dwproton` `base` branch against its upstream Wine base. Do **not** look for `patches/wine/`.

The file-based layout below (`0001-em-backports/`, `0002-misc-dw/`) is from the last snapshot that still had it (`10.0-26`). It remains the cleanest representation, and **every patch was confirmed still applied in `11.0-7`** (verified in `ntoskrnl.exe.spec`, `module.c`, `sync.c`, `wintrust_main.c`).

---

## 3. The Fix Commit

GE-Proton's maintainer identified the Endfield fix as dw-proton commit:

```python
b816be489049a10453b470c6a12dcf552ea41773
Author: NelloKudo, 2026-01-26
Message: "add more timing compatibility patches, re-organize folders"
```python

Earlier drafts described this as "just 4 misc patches imported from upstream wine." That was a loose count. The commit actually:

1. Added the **int3 spoof** patch
2. Added the **int3 gate** patch
3. Added the **`NtDelayExecution` QPC** patch
4. Renamed the wintrust patch (`0003-dna/0018` → `0002-misc/0008`) and renamed the em-backports folder

The "4th patch" mystery is resolved: the fourth item was the **wintrust signature-check bypass**, which has since been **removed** from the tree.

---

## 4. Patch Family 1 — em-backports (`ntoskrnl.exe` Implementations)

**Author:** Etaash Mathamsetty  
**Characteristics:** Plain portable C, **no arch guards**.  
**Status:** All 18 confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`. `[confidence: high]`

These satisfy ACE's kernel-driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented — the documented "unimplemented function in ntoskrnl.exe" hang.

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
| 0014 | `create_process_object` fix | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

Some carry 2023-dated headers (backports of Etaash's older work); `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and the `create_process_object` fixup are dated July 2025.

> **`create_process_object` (0014) is the only process-creation patch** — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.

### Superset Reference

The related **`Etaash-mathamsetty/wine-ntoskrnl`** project implements additional functions not all present in dwproton (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation). If milestone 1 reveals an ntoskrnl function dwproton doesn't cover, pull it from there.

---

## 5. Patch Family 2 — misc-dw (the HACKs)

**Mixed authors.** This family is larger than earlier drafts stated — it is not just the int3 hack + `NtDelayExecution`. `[confidence: high]`

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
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

Notable items:
- The **`wdfldr.sys` stubs** (0005–0007) — the WDF loader is what a driver like `ace-base.sys` would bind against.
- A **second process-gated timing HACK** (`VersionService.exe`, 0010), alongside the int3 gate. Both are worth watching if ACE stalls under CrossOver.

---

## 6. Patch A — The int3-Stub Hack (Verbatim)

The single most Endfield-specific and most architecture-fragile fix. In `dlls/kernel32/module.c`:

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

ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to install hooks or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

### ⚠️ Corrections vs. Earlier Drafts

- The **`/* workaround for tpshell */` comment is NOT in the current code.** It was in the original spoof patch (Ziia Shi, 2026-01-20) and was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`. Do not grep current sources for it.
- The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**. (The very first b816 version gated on `Endfield.exe` only with no env override; both were added later.)

---

## 7. Patch C — `NtDelayExecution` via QPC (Verbatim)

`dlls/ntdll/unix/sync.c`, relative-wait (negative-timeout) branch, author Etaash Mathamsetty. Uses `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`: `[confidence: high]`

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

### ⚠️ macOS Concern

Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge. This is risk #4 in the project's risk register.

---

## 8. The Wintrust Bypass — Real, But Removed

The historical patch **`0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`** (author NelloKudo, 2025-12-31, "based on a patch from Lily; fixes DNA crashing at startup") added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`; in `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned. `[confidence: high]`

- This was **the only anti-cheat detection-evasion patch dwproton ever carried.**
- It was renamed to `0002-misc/0008` in commit `b816`, then

# dw-proton ACE Patches

> **Section:** How It Works
> **Related:** [ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) · [Technical Architecture](../technical.md) · [The Working Solution](13-working-solution.md) · [Risks & Unknowns](08-risks-unknowns-open-questions.md)

This page is the **patch-level inventory** of the Linux [dw-proton (Dawn Winery)](https://dawn.wine/) patches that make **Arknights: Endfield** launch under Wine, and of how Endfield_FineWine ports them onto CrossOver's Wine 11.0.

It is the reference for anyone who needs to know *exactly* which functions, files, and code shapes are load-bearing — not just "there are four patches."

> [!NOTE]
> **Scope.** These patches change the Wine environment so the game's own anti-cheat services run uninterrupted. They do not disable, bypass, or modify ACE. See the [repository scope & ethics note](../../README.md) for the full statement.

---

## 1. Why these patches exist

Endfield is blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell")** — the protector in `EndfieldBase.dll`
2. **ACE (Anti-Cheat Expert)** — `ACE-Base64.dll`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys`
3. **Graphics translation** — Unity IL2CPP rendering through D3DMetal / DXMT

dw-proton solved layers 1 and 2 on Linux. Layer 3 is a separate, downstream concern covered in [Graphics & Performance](../graphics-performance.md).

The patches fall into two families:

| Family | Target | What it fixes |
|---|---|---|
| **`em-backports`** | `ntoskrnl.exe` | ACE's kernel driver calls NT kernel exports that stock Wine leaves unimplemented |
| **`misc-dw`** | `kernel32`, `ntdll`, `wdfldr.sys`, … | The `KiUser*Dispatcher` probe, timing sensitivity, WDF loader stubs |

---

## 2. Structural finding: `patches/wine/` no longer exists

Older write-ups (and the GE-Proton issue link) reference a `patches/wine/` folder in dw-proton. **That folder was deleted between releases `11.0-1` and `11.0-2`.** The Wine patches were baked directly as commits into a **submodule Wine fork**:

```python
Wine fork:      dawn.wine/dawn-winery/wine-dwproton.git   (branch: base)
Release 11.0-7: wine submodule pinned at commit e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
```python

> [!IMPORTANT]
> **To get the patches, diff the `wine-dwproton` `base` branch against its upstream Wine base.** Do **not** look for `patches/wine/`. The file-based layout shown below (`0001-em-backports/`, `0002-misc-dw/`) is from the last snapshot that still had it (`10.0-26`); it is the cleanest representation, and **every patch was confirmed still applied in `11.0-7`** (verified in `ntoskrnl.exe.spec`, `module.c`, `sync.c`, `wintrust_main.c`).

---

## 3. The fix commit, and the "4 patches" resolved

GE-Proton's maintainer identified the fix (issue #433) as dw-proton commit **`b816be489049a10453b470c6a12dcf552ea41773`** — *"just 4 misc patches imported from upstream wine."* That was a loose count.

The commit (author **NelloKudo**, 2026-01-26, *"add more timing compatibility patches, re-organize folders"*) actually:

- added the **int3 spoof** patch,
- added the **int3 gate** patch,
- added the **`NtDelayExecution` QPC** patch,
- **renamed** the wintrust patch (`0003-dna/0018` → `0002-misc/0008`) and renamed the em-backports folder.

So the "4th patch" mystery is resolved: the fourth item was the **wintrust signature-check bypass**, which has since been **removed** from the tree (see [§7](#7-the-wintrust-bypass--real-but-removed)).

---

## 4. Patch family 1 — `em-backports` (`ntoskrnl.exe`)

Author **Etaash Mathamsetty**. Plain portable C, **no architecture guards**. These satisfy ACE's kernel-driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented — the documented *"unimplemented function in ntoskrnl.exe"* hang.

All 18 are confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`.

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
| 0014 | **`create_process_object` fix** | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

Some carry 2023-dated headers (backports of Etaash's older work); `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and the `create_process_object` fixup are dated July 2025.

> [!WARNING]
> **`create_process_object` (0014) is the *only* process-creation patch — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.**

### Superset menu

The related **[`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)** project implements *additional* functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all of which are in dw-proton. If a diagnostic run reveals an `ntoskrnl` function dw-proton doesn't cover, pull it from there.

---

## 5. Patch family 2 — `misc-dw` (the HACKs)

Mixed authors. This is **larger than earlier drafts stated** — it is not just the int3 hack plus `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi (`mkrsym1@gmail.com`) | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

Note the **`wdfldr.sys` stubs** (0005–0007) — the WDF loader is what a driver like `ace-base.sys` would bind against — and a **second process-gated timing HACK** (`VersionService.exe`, 0010), alongside the int3 gate. Both are worth watching if ACE stalls under CrossOver.

---

## 6. The int3-stub hack (verbatim, current `11.0-7`) ⭐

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

```javascript

### Mechanism

ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

> [!CAUTION]
> **Corrections vs. earlier drafts:**
> - The **`/* workaround for tpshell */` comment is NOT in the current code.** It was in the *original* spoof patch (Ziia Shi, 2026-01-20) and was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`. Don't grep current sources for it.
> - The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**. (The very first `b816` version gated on `Endfield.exe` only with no env override; both were added later.)

---

## 7. The `NtDelayExecution` QPC patch (verbatim)

`dlls/ntdll/unix/sync.c`, relative-wait (negative-timeout) branch, author Etaash Mathamsetty. Uses `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`:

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

> [!WARNING]
> **macOS concern:** validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge. This is risk #4 in [Risks & Unknowns](08-risks-unknowns-open-questions.md).

---

## 8. The wintrust bypass — real, but removed

The historical patch **`0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`** (author NelloKudo, 2025-12-31, *"based on a patch from Lily; fixes DNA crashing at startup"*) added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`. In `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

- This was **the only anti-cheat *detection-evasion* patch dw-proton ever carried.**
- It was renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified **absent** in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches for `needs_wintrust_fixes`/`winewayland`).

> [!NOTE]
> **macOS-irrelevant regardless:** it targets `winex11.drv` / `winewayland.drv`. CrossOver on macOS uses **`winemac.drv`**, so this exact patch does nothing here. If an analogous "hide the graphics driver from ACE's signature check" is ever needed on macOS, it would have to target `winemac.drv` — but there is **no evidence** ACE performs this check on macOS, and dw-proton itself dropped it on Linux.

---

## 9. What dw-proton does *not* do

- **No Wine-export hiding, no registry hiding, no Wine-presence environment-detection patch** — other than the (removed) wintrust one. On Linux, ACE tolerates Wine's telltale exports, so dw-pro

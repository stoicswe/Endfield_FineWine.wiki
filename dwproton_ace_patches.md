# dw-proton ACE Patches

> **Section:** How It Works · **Page:** `dwproton_ace_patches` · **Project:** Endfield_FineWine
>
> This page documents the **dw-proton (Dawn Winery) anti-cheat patches** that allow Arknights: Endfield's **ACE (Anti-Cheat Expert)** anti-cheat to initialize and run under a patched CrossOver Wine on Apple Silicon macOS. It covers the patch inventory, how they are ported, the late-2026 ACE-CORE regression additions, and step-by-step instructions for applying them.

---

## 1. Overview

**dw-proton** is a Proton fork maintained by the Dawn Winery project, focused on making gacha and anti-cheat-protected Windows games run on Linux. Its maintainers reverse-engineered Tencent's **ACE** anti-cheat (a rebrand of TenProtect / "TP") and produced a set of Wine patches that satisfy ACE's kernel-driver interface and environment probes without bypassing the anti-cheat itself.

Endfield_FineWine **ports these patches to CrossOver's Wine 11.0** so that Endfield can launch on macOS. The patches do **not** contain or redistribute CrossOver, Wine, the game, or any kernel driver — you bring your own licensed copies.

> [!IMPORTANT]
> This project does **not** bypass ACE. It adjusts the CrossOver/Wine environment so ACE's own services can run uninterrupted. Using the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).

---

## 2. How the Patches Fit Into FineWine

Endfield's launch failure on macOS happens in **two stages**:

| Stage | Component | What dw-proton fixes |
|-------|-----------|----------------------|
| **Stage 1** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") | The `KiUser*Dispatcher` int3 spoof defeats tpshell's dispatcher-hook / environment probe. (The separate Rosetta 2 NOP and `mov cr3` fixes in `patches/x64/stage1-macos/` clear the protector's exception loop.) |
| **Stage 2** | ACE kernel shim (`ACE-BASE.sys` → `ACE-CORE*.sys`) | The `ntoskrnl.exe` em-backports implement the kernel exports ACE's driver calls, and `NtDelayExecution` QPC timing satisfies ACE's timing checks. |

The dw-proton patches live in:

```javascript
patches/x64/stage2-dwproton/
├── em-backports/      # ntoskrnl.exe implementations (17 functions)
├── misc/              # int3 spoof, NtDelayExecution QPC, etc.
└── ace-core/          # Late-2026 ACE-CORE driver additions (lsass, MDL, etc.)
```javascript

They are applied to a minimal 64-bit-only Wine build and then **surgically swapped** into a copy of CrossOver 26.3 — only three modules are replaced (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`). See [installation.md](../installation.md) and [13-working-solution.md](../project-information/13-working-solution.md) for the full deploy story.

---

## 3. Patch Family 1: em-backports (`ntoskrnl.exe`)

Authored by **Etaash Mathamsetty**, these are plain portable C implementations (no arch guards) of Windows NT kernel exports that ACE's driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) expects but stock Wine leaves unimplemented. Without them, Wine aborts with:

```javascript
wine: Call from ... to unimplemented function ntoskrnl.exe.<name>, aborting
```javascript

All 18 are confirmed present in dw-proton release `11.0-7`'s `ntoskrnl.exe.spec`.

| # | Function | Implementation Type | Purpose |
|---|----------|---------------------|---------|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex acquire |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | implement | Process session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation time |
| 0005 | `PsGetThreadProcess` | implement | Get process from thread |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug-check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug-check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Deregister bug-check callback |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Physical → virtual address |
| 0010 | `PsGetProcessImageFileName` | implement | Process image file name |
| 0011 | `SeLocateProcessImageName` | implement | Locate process image name |
| 0012 | `PsReferencePrimaryToken` | implement | Reference primary token |
| 0013 | `PsGetContextThread` | implement | Get thread context |
| 0014 | `create_process_object` | fix | Process creation fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` | fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | stub | Thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | implement | Process PEB access |

> `create_process_object` (0014) is the **only** process-creation patch in the set and is the one most likely to conflict with CrossOver's `winecx` tree during rebase.

---

## 4. Patch Family 2: misc-dw (HACKs)

This family is larger than early drafts suggested. It contains the int3 dispatcher spoof, the QPC timing reimplementation, WDF loader stubs, and several process-gated timing hacks.

| # | Patch | Author | Purpose | Arch |
|---|-------|--------|---------|------|
| 0001 | `mmdevapi` allow winealsa | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher` / `KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip overlay windows | dw | Overlay | X11-only, macOS-irrelevant |

### 4.1 The int3-stub hack (verbatim)

This is the single most Endfield-specific and most architecture-fragile fix. It lives in `dlls/kernel32/module.c`.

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

```python

**Mechanism:** ACE resolves these two `ntdll` dispatcher entry points via `GetProcAddress` to install hooks or probe the environment. Returning four `int3` (`0xCC`) breakpoints satisfies the probe so ACE initialization proceeds.

**Gate:** matches process names `Endfield.exe` or `EM-Win64-Shipping.exe`, or force-enable with `PROTON_ENABLE_INT3_HACK=1`.

> [!WARNING]
> The int3 hack is guarded by `#ifdef __x86_64__`. It **only compiles into an x86_64 Wine build** (i.e. CrossOver under Rosetta 2 on Apple Silicon). A native arm64 CrossOver build would compile it out entirely, and an ARM equivalent (`brk #0`-style) would need to be written from scratch.

### 4.2 `NtDelayExecution` via QPC (verbatim)

Lives in `dlls/ntdll/unix/sync.c`, in the relative-wait (negative-timeout) branch.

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

> [!CAUTION]
> Validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, busy-wait timing may diverge. This is a known risk for ACE timing checks on macOS.

### 4.3 The wintrust bypass (removed)

The historical patch `0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch` forced signature verification to pass for `w

# dw-proton ACE Patches — How It Works

> **Section:** How It Works · **Project:** Endfield_FineWine · **Status:** Stable (ported and verified)
>
> This page explains the **dw-proton ACE patches**: what they are, why Endfield needs them on Apple Silicon macOS, how each patch family works, and how they are ported into CrossOver's Wine. It is the engineering companion to the [patch inventory](patches/README.md) and the [technical deep dive](technical.md).

---

## 1. Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, Tencent's anti-cheat system — a rebrand of TenProtect ("TP"). ACE consists of:

- A **user-mode component** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`)
- A **kernel driver** (`ACE-BASE.sys`, and on newer builds `ACE-CORE*.sys`)

On Linux, the [dw-proton (Dawn Winery)](https://dawn.wine/) project makes Endfield launchable under Proton by patching Wine. On macOS, CrossOver's Wine lacks the same kernel-surface coverage and exception-delivery behavior, so the same class of patches must be **ported** to CrossOver's Wine 11.0 tree.

> **What this project does:** ports the load-bearing dw-proton patches to CrossOver, rebuilds a minimal 64-bit Wine, and swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver. It does **not** bypass ACE — it adjusts the compatibility environment so ACE's own initialization can proceed uninterrupted.

```mermaid
flowchart TD
    subgraph ACE["ACE Anti-Cheat Stack"]
        ACEUser["ACE-Base64.dll / ACE-Service64.exe (user-mode)"]
        ACEKernel["ACE-BASE.sys / ACE-CORE*.sys (kernel driver)"]
    end

    subgraph Wine["CrossOver Wine (x86_64, Rosetta 2)"]
        Ntoskrnl["ntoskrnl.exe — 17 em-backports"]
        Kernel32["kernel32.dll — KiUser*Dispatcher int3 spoof"]
        Ntdll["ntdll.so — Rosetta signal fixes + NtDelayExecution QPC"]
    end

    ACEUser -->|calls ntoskrnl exports| Ntoskrnl
    ACEUser -->|hooks dispatchers| Kernel32
    ACEKernel -->|timing checks| Ntdll
    ACEUser -->|environment probes| Ntdll
```javascript

---

## 2. Why These Patches Are Needed

Stock Wine (and therefore stock CrossOver) does not implement the full `ntoskrnl.exe` export surface that ACE's driver and user-mode components expect. When ACE calls an unimplemented function, Wine aborts with:

```javascript
wine: Call from <addr> to unimplemented function ntoskrnl.exe.<name>, aborting
```javascript

Additionally, ACE's TenProtect shell (`tpshell`) resolves Windows internal dispatcher entry points (`KiUserApcDispatcher`, `KiUserCallbackDispatcher`) to probe the environment. Wine's real dispatchers differ from Windows in address and prologue bytes, which causes the protector to compute invalid branch targets and crash before ACE even loads.

The dw-proton patches solve both problems:

| Problem | Patch Family | Module |
|---|---|---|
| Missing kernel exports | `em-backports` | `ntoskrnl.exe` |
| Dispatcher hook / environment probe | `misc-dw` (int3 spoof) | `kernel32.dll` |
| Timing-sensitive sleep waits | `misc-dw` (QPC `NtDelayExecution`) | `ntdll.so` |
| (Historical) Graphics driver signature check | `wintrust` bypass | `wintrust.dll` — **removed**, macOS-irrelevant |

---

## 3. Patch Family 1 — `em-backports` (`ntoskrnl.exe`)

Authored by **Etaash Mathamsetty**, these are plain, portable C implementations (no architecture guards) of NT kernel routines that ACE's driver calls. Stock Wine leaves them unimplemented; the backports provide working stubs or full implementations.

### 3.1 Implemented Functions

| # | Function | Implementation Type | Purpose |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire |
| 0002 | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | Implement | Process session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `PsGetThreadProcess` | Implement | Get process from thread |
| 0006 | `KeRegisterBugCheckCallback` | Stub | Bug-check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub | Bug-check reason callback |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister bug-check callback |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub | Virtual address from physical |
| 0010 | `PsGetProcessImageFileName` | Implement | Process image name |
| 0011 | `SeLocateProcessImageName` | Implement | Locate process image name |
| 0012 | `PsReferencePrimaryToken` | Implement | Primary token reference |
| 0013 | `PsGetContextThread` | Implement | Thread context |
| 0014 | `create_process_object` fix | Fix | Process creation object fix |
| 0015 | `SeLocateProcessImageName` follow-up | Fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | Stub | Persistent thread state |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | Implement | Process PEB |

### 3.2 Where They Live

In the CrossOver Wine source tree:

```html
dlls/ntoskrnl.exe/ntoskrnl.c          # implementations
dlls/ntoskrnl.exe/ntoskrnl.exe.spec   # export declarations
dlls/ntoskrnl.exe/_private.h          # internal declarations
dlls/ntoskrnl.exe/sync.c              # synchronization primitives
```html

All 18 are confirmed present in dw-proton release `11.0-7`'s `ntoskrnl.exe.spec`.

> **Note:** `create_process_object` (0014) is the only process-creation patch in the set. There is no `wineserver` patch — this is the patch most likely to conflict with CrossOver's `win32on64` fork during rebasing.

---

## 4. Patch Family 2 — `misc-dw` (The HACKs)

This family is larger than early drafts suggested. It contains the int3 dispatcher spoof, the process-name gate, the QPC timing patch, and several smaller hacks.

### 4.1 Patch Inventory

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa | dw | ALSA driver under env flag | Portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher` / `KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing-sensitive waits | Portable |
| 0005 | `wdfldr.sys` add stub DLL | dw | Windows Driver Framework loader stub | Portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | Portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | Portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | Portable |
| 0010 | HACK `kernelbase` delay return for `VersionService.exe` | dw | Timing HACK (process-gated) | Portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | Portable |
| 0012 | HACK `winex11` skip overlay windows | dw | Overlay | X11-only (macOS-irrelevant) |

The **WDF loader stubs** (0005–0007) matter because a driver like `ace-base.sys` binds against `wdfldr.sys`. The **process-gated timing HACK** (0010) is worth watching if ACE stalls under CrossOver.

---

## 5. Patch A — The int3-Stub Hack (Verbatim)

This is the single most Endfield-specific and architecture-fragile fix. It lives in `dlls/kernel32/module.c`.

### 5.1 The Gate Function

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

# endif

```python

### 5.2 The int3 Stub

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{
    asm("int3\t\n"
        "int3\t\n"
        "int3\t\n"
        "int3\t\n");
}

# endif

```python

### 5.3 The `GetProcAddress` Interception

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

### 5.4 How It Works

ACE resolves these two `ntdll` dispatcher entry points via `GetProcAddress` to install hooks or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

**Important corrections:**
- The comment `/* workaround for tpshell */` was **removed** from current dw-proton code (`11.0-7`) when the gate patch replaced it. Do not grep live sources for it.
- The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**.
- The hack is guarded by `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build (CrossOver on Apple Silicon runs x86_64 under Rosetta 2, so this is satisfied).

---

## 6. Patch C — `NtDelayExecution` via QPC (Verbatim)

Located in `dlls/ntdll/unix/sync.c`, this reimplements relative (negative-timeout) waits using `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`.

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

> **macOS concern:** validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, busy-wait timing may diverge (see risk #4 in [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md)).

---

## 7. The Wintrust Bypass — Historical, Removed, macOS-Irrelevant

The historical patch `0003-dna/0018-wintrust-Prevent-checking-if-winex11-w

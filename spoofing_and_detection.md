# Spoofing & Detection

> **Engineering Reference** — How the Endfield_FineWine patches defeat Arknights: Endfield's anti-tamper protector and ACE (Anti-Cheat Expert) anti-cheat on Apple Silicon macOS.

---

## Table of Contents

1. [Overview: The Detection Problem](#1-overview-the-detection-problem)
2. [The Anti-Cheat Landscape](#2-the-anti-cheat-landscape)
3. [Rosetta 2 Signal Handling Fixes](#3-rosetta-2-signal-handling-fixes)
4. [The KiUser\*Dispatcher Int3 Spoof](#4-the-kiuserdispatcher-int3-spoof)
5. [ntoskrnl.exe Kernel Backports](#5-ntoskrnlexe-kernel-backports)
6. [NtDelayExecution QPC Timing](#6-ntdelayexecution-qpc-timing)
7. [ACE-CORE DriverInit Return-Address Spoof](#7-ace-core-driverinit-return-address-spoof)
8. [lsass.exe Process Stub](#8-lsassexe-process-stub)
9. [Wine & OS Environment Spoofing](#9-wine-and-os-environment-spoofing)
10. [The Complete Spoofing Stack](#10-the-complete-spoofing-stack)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Overview: The Detection Problem

Arknights: Endfield layers **three independent detection systems** that must all be satisfied for the game to launch on macOS:

```mermaid
flowchart LR
    Game["Endfield.exe"] --> Armor["VMProtect / TenProtect<br/>(EndfieldBase.dll)"]
    Armor --> ACE["ACE Anti-Cheat<br/>(ACE-BASE.sys / ACE-CORE.sys)"]
    ACE --> Graphics["Unity Renderer<br/>(DX11 → D3DMetal)"]
    
    RosettaFix1["🪄 Rosetta Fix 1:<br/>0F 1F NOP skip"] -.->|defeats| Armor
    RosettaFix2["🪄 Rosetta Fix 2:<br/>mov cr3 → PRIV_INSTRUCTION"] -.->|defeats| ACE
    Int3Spoof["🪄 int3 stub spoof<br/>KiUser*Dispatcher"] -.->|defeats| Armor
    KernelBackports["🪄 17 ntoskrnl.exe<br/>backports"] -.->|satisfies| ACE
    QPCTiming["🪄 QPC timing<br/>NtDelayExecution"] -.->|satisfies| ACE
    DriverInitSpoof["🪄 DriverInit return<br/>address kernel bits"] -.->|defeats| ACE-CORE
    LsassStub["🪄 lsass.exe stub"] -.->|satisfies| ACE-CORE
```html

**Key principle:** None of these patches *disable* the anti-cheat. They adjust the Wine/CrossOver environment so that Endfield's own anti-cheat services run **uninterrupted** — the same compatibility category as Valve's Proton on Linux.

---

## 2. The Anti-Cheat Landscape

### 2.1 What ACE Is

| Property | Detail |
|---|---|
| **Full name** | Anti-Cheat Expert |
| **Lineage** | Rebrand of **TenProtect ("TP")** (renamed 2021) |
| **Developer** | Tencent Games |
| **Shell identifier** | `tpshell` (TenProtect shell) |
| **Kernel driver** | `ACE-BASE.sys` (legacy) / `ACE-CORE*.sys` (post-Oct 2026) |
| **User-mode components** | `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe` |
| **CVE** | CVE-2024-22830 (LPE via unguarded device I/O) |

### 2.2 The Three-Layer Detection

```bash
Layer 1 — Protector (VMProtect / TenProtect "tpshell")
         File: EndfieldBase.dll (35 MB image, 27 MB .tvm0 VM section)
         Purpose: Anti-tamper, anti-debug, environment probing
         Status: ✅ DEFEATED by Rosetta Fix 1 (0F 1F NOP skip)

Layer 2 — ACE Anti-Cheat (user-mode)
         Files: ACE-Base64.dll, ACE-Service64.exe
         Purpose: Process enumeration, timing checks, dispatcher hooking
         Status: ✅ DEFEATED by int3 spoof + ntoskrnl backports + QPC timing

Layer 3 — ACE Kernel Driver
         File: ACE-BASE.sys (legacy) / ACE-CORE*.sys (newer)
         Purpose: Kernel-level integrity checks, driver init validation
         Status: ✅ DEFEATED by DriverInit return-address spoof + lsass.exe stub
```text

### 2.3 Why macOS Is Harder Than Linux

| Factor | Linux (dw-proton) | macOS (CrossOver) |
|---|---|---|
| **Wine architecture** | Upstream Wine / Proton | CrossOver's `winecx` + `win32on64` fork |
| **CPU translation** | Native x86_64 | x86_64 under **Rosetta 2** → arm64 |
| **Graphics** | DXVK/VKD3D → Vulkan → Metal (MoltenVK) | D3DMetal/DXMT → Metal directly |
| **Sync** | esync/fsync (eventfd/futex) | MSync (kqueue/Mach semaphores) |
| **int3 hack** | ✅ `#ifdef __x86_64__` compiles | ✅ Same, in x86_64 build under Rosetta |
| **Detection surface** | Linux kernel fingerprints | Rosetta fingerprints (`VirtualApple`, AVX-512) |

---

## 3. Rosetta 2 Signal Handling Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They correct bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### 3.1 Bug 1: Rosetta Faults on a Multi-Byte NOP (`0F 1F`)

**Problem:**
VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This caused an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game loaded.

**Fix:**
When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// Simplified representation of the fix in signal_x86_64.c
case 0x1F:  // multi-byte NOP group
    if (handle_cet_nop(ctx, opcode, modrm, sib, disp))
        return;  // RIP advanced past the NOP, continue execution
    break;
```text

**Result:** VMProtect executes smoothly without crashing. `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0.

### 3.2 Bug 2: Rosetta Mis-Classifies Privileged Instructions (`mov reg, cr3`)

**Problem:**
The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:**
In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In segv_handler, TRAP_x86_PRIVINFLT case
if (is_privileged_instr(faulting_bytes))
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION);  // matches Linux #GP behavior
else
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION);  // Rosetta default
```text

**Result:** ACE's anti-VM check passes completely. No more "driver error 13".

### 3.3 Why These Are General Bugs

Both fixes are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title. They are worth upstreaming to CodeWeavers (with WineHQ Bug 45083 as reference).

---

## 4. The KiUser\*Dispatcher Int3 Spoof

### 4.1 What It Defeats

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

### 4.2 The Patch

Located in `dlls/kernel32/module.c`:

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
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```python

### 4.3 Mechanism

ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

**Process-name gate:** The hack activates only for processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or when `PROTON_ENABLE_INT3_HACK=1` is set.

**Architecture guard:** `#ifdef __x86_64__` — only compiles into an x86_64 Wine build. The DIY FOSS build under Rosetta 2 satisfies this. A native arm64 CrossOver build would not include this patch.

---

## 5. ntoskrnl.exe Kernel Backports

### 5.1 What They Do

ACE communicates with its Windows kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) which expects standard NT kernel exports. The backports implement stubs for missing functions so the driver's calls don't abort with "unimplemented function."

### 5.2 The 17 Core Backports (dw-proton origin)

| # | Function | Implementation |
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
| 0014 | `create_process_object` fix | fix in ntoskrnl.c |
| 0015 | `SeLocateProcessImageName` follow-up | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

### 5.3 ACE-CORE Additional Imports (post-Oct 2026)

When the game updated to the hardened `ACE-CORE*.sys` driver, seven additional imports were added:

| Export | Implementation |
|---|---|
| `PsGetCurrentThreadTeb` | `return NtCurrentTeb();` |
| `KeIpiGenericCall` | synchronous fallback `fn(ctx)` |
| `KeTryToAcquireGuardedMutex` | non-blocking `InterlockedCompareExchange` |
| `KeSetSystemGroupAffinityThread` | query/set via `NtQuery/SetInformationThread` |
| `KeRevertToUserGroupAffinityThread` | save/restore previous affinity |
| `KeGetProcessorNumberFromIndex` | validates against `KeQueryActiveProcessorCountEx` |
| `ObDereferenceObjectDeferDelete` | `ObDereferenceObject(obj)` |
| `KeGetCurrentIrql` | `return 0;` (x86_64 only) |

---

## 6. NtDelayExecution QPC Timing

### 6.1 The Problem

ACE performs timing checks sensitive to sleep granularity. Under Rosetta 2 + CrossOver MSync, standard relative waits can diverge enough to trip anti-cheat timeouts.

### 6.2 The Fix

In `dlls/ntdll/unix/sync.c`, the relative-wait (negative-timeout) branch is reimplemented using high-resolution `QueryPerformanceCounter` (QPC) spin loops:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now

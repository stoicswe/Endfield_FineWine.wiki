# Spoofing & Detection Evasion

> **Engineering Reference** — How the patched Wine makes the game's protector and anti-cheat systems believe they are running on legitimate Windows, without disabling or bypassing them.

## Overview

Arknights: Endfield uses two layers of protection that must be satisfied for the game to launch on macOS through CrossOver:

1. **VMProtect / TenProtect ("tpshell")** — `EndfieldBase.dll`, an anti-tamper protector that runs *before* ACE
2. **ACE (Anti-Cheat Expert)** — a kernel driver + user-mode service that validates the runtime environment

Neither of these can be "turned off." Instead, the patched Wine is modified so that the protector and anti-cheat receive the signals they expect — legitimate Windows kernel behavior, valid dispatcher addresses, and a proper kernel return context — while running on Apple Silicon under Rosetta 2.

The spoofing and detection-evasion work falls into four categories:

| Category | What it defeats | Where |
|---|---|---|
| **Rosetta 2 signal fixes** | VMProtect NOP faults, privileged-instruction misclassification | `signal_x86_64.c` |
| **Dispatcher int3 spoof** | tpshell's `KiUser*Dispatcher` hook probe | `kernel32/module.c` |
| **DriverInit return-address spoof** | ACE-CORE's "invoked by kernel?" entry check | `ntoskrnl` / `instr.c` |
| **Kernel backports & stubs** | Missing `ntoskrnl.exe` exports the protector/ACE call | `ntoskrnl.exe` |

---

## 1. Rosetta 2 Signal Handling Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler) and address bugs in how **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### 1.1 The `0F 1F` NOP Skip

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This caused an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
/* patches/stage1-macos/signal_x86_64.c — handle_cet_nop extension */
case 0x1F:  /* 0F 1F — multi-byte NOP */
{
    /* Decode the multi-byte NOP length: mod/rm + optional SIB + displacement */
    BYTE modrm = ...;
    /* ... length calculation ... */
    ctx->Rip += instr_len;
    return TRUE;
}
```html

**Result:** VMProtect executes smoothly without crashing. This is a general CrossOver-on-Apple-Silicon bug affecting any VMProtect/TenProtect-protected game (cf. WineHQ Bug 45083).

### 1.2 The Privileged Instruction Fix

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
/* patches/stage1-macos/signal_x86_64.c — segv_handler fix */
case TRAP_x86_PRIVINFLT:
    /* ... existing CET NOP handling ... */
    if (is_privileged_instr(ctx->Rip))
    {
        /* Rosetta mis-classifies privileged instructions as illegal opcodes.
           Deliver EXCEPTION_PRIV_INSTRUCTION to match Linux/x86 behavior. */
        *exception_code = EXCEPTION_PRIV_INSTRUCTION;
        return;
    }
    /* fallthrough to default EXCEPTION_ILLEGAL_INSTRUCTION */
```text

**Result:** ACE's anti-VM check passes completely. This is also a general CrossOver-on-Apple-Silicon bug.

---

## 2. The `KiUser*Dispatcher` int3 Spoof

**Origin:** dw-proton (Dawn Winery) — `dlls/kernel32/module.c`

**Problem:** tpshell (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. On Linux/Proton, these hooks fail because Wine's dispatchers differ from Windows in both address and prologue bytes. tpshell reads them and computes a branch target from their contents — under Wine it derives a wrong constant target, causing the protector to jump to unmapped memory.

**Fix:** Spoof `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c
/* patches/stage2-dwproton/kernel32/module.c */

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

static void __attribute__((naked)) int3_stub(void)
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

In `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher")==0 || strcmp(function, "KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Gate:** The hack is guarded to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, and can be force-enabled with `PROTON_ENABLE_INT3_HACK=1`.

**⚠️ Architecture note:** This patch is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build. A native arm64 CrossOver would not contain it. The DIY FOSS build produces x86_64 Wine under Rosetta 2, satisfying this guard.

---

## 3. The ACE-CORE DriverInit Return-Address Spoof

**Origin:** dw-proton commit `09a9cb034e` — ported as `patches/stage2-dwproton/ace-core/0003`

**Problem (October 2026):** A late-2026 Endfield update replaced the ACE kernel driver `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver. The new driver's `DriverEntry` inspects its own **return address** on the stack and bugchecks (`KeBugCheckEx 0x65636157` = "Wace") when bits 48–63 are clear — i.e., when it determines it was called from user space rather than from the kernel. Under Wine, `DriverInit` is called from user-mode code, so this check fails.

**Fix:** OR `0xFFFF800000000000` into the return address on the stack before jumping to `DriverInit`, so ACE-CORE's entry check passes.

```c
/* patches/stage2-dwproton/ace-core/0003 — DriverInit return-address fix */
/*
- ACE-CORE inspects the driver-init return address and bugchecks at entry
- when it is not a kernel address (bits 48-63 clear = user space = Wine/emulator).
 *
- Set bits 48-63 of the return address to indicate a kernel caller.
 */
static NTSTATUS DriverInit( DRIVER_OBJECT *driver, UNICODE_STRING *regpath )
{
    /* ... existing init code ... */
    
    /* Spoof: set kernel address bits in the return address */
    PTRUNCATED_ADDRESS ret_addr = /* current return address */;
    *ret_addr |= 0xFFFF800000000000;
    
    return STATUS_SUCCESS;
}
```text

Additionally, a related fix in `instr.c` (`vectored_handler` kernel-bit `Rip` fixup) ensures the vectored exception handler's `Rip` field also carries the kernel-bit indicator.

**Result:** `KeBugCheckEx 0x65636157` no longer appears. The driver loads and proceeds past `DriverEntry`.

---

## 4. The `lsass.exe` Stub

**Origin:** `mary-ext/crossover-wine-endfield` — `macos/0007`

**Problem:** ACE-CORE scans the process list for `lsass.exe` (the Windows Local Security Authority Subsystem Service) and fails `DriverInit` when none exists. Stock CrossOver 26.3 / Wine 11.0 has no `lsass.exe`.

**Fix:** Add a minimal `lsass.exe` stub and start it from `wineboot`. The stub is a small PE executable that registers itself as `lsass.exe` in the process list.

```bash

# The lsass.exe stub is installed as a new file (stock CrossOver has none)

# It is started automatically by wineboot during bottle initialization

```text

**Module changes:** Because ACE-CORE needs `lsass.exe` and the patched `wineboot.exe`, the installers now carry five Wine modules. Updated: `scripts/build-wine.sh` (`MODULES`), `scripts/package.sh`, `scripts/apply-modules.sh`, `scripts/swap-into-crossover.sh`, and the `patcher-app` payload.

---

## 5. Kernel Backports & Stubs

### 5.1 The 17 `ntoskrnl.exe` Em-Backports

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. The backports implement faithful or semi-stub implementations of missing functions:

| # | Function | Type |
|---|---|---|
| 1 | `KeAcquireGuardedMutex` | implement |
| 2 | `KeReleaseGuardedMutex` | implement |
| 3 | `PsGetProcessSessionId` | implement |
| 4 | `PsGetProcessCreateTimeQuadPart` | implement |
| 5 | `PsGetThreadProcess` | implement |
| 6 | `KeRegisterBugCheckCallback` | stub |
| 7 | `KeRegisterBugCheckReasonCallback` | stub |
| 8 | `KeDeregisterBugCheckReasonCallback` | stub |
| 9 | `MmGetVirtualForPhysical` | semi-stub |
| 10 | `PsGetProcessImageFileName` | implement |
| 11 | `SeLocateProcessImageName` | implement |
| 12 | `PsReferencePrimaryToken` | implement |
| 13 | `PsGetContextThread` | implement |
| 14 | `create_process_object` fix | fix |
| 15 | `SeLocateProcessImageName` follow-up | fix |
| 16 | `KeCapturePersistentThreadState` | stub |
| 17 | `MmGetPhysicalMemoryRanges` | implement |

### 5.2 The 7 ACE-CORE New Imports

When the driver switched to `ACE-CORE*.sys`, seven additional `ntoskrnl.exe` imports were requested:

| Export | Implementation |
|---|---|
| `PsGetCurrentThreadTeb` | `return NtCurrentTeb();` |
| `KeIpiGenericCall` | synchronous fallback `fn(ctx)` |
| `KeTryToAcquireGuardedMutex` | non-blocking `InterlockedCompareExchange` |
| `KeSetSystemGroupAffinityThread` | query/set via `ThreadGroupInformation` |
| `KeRevertToUserGroupAffinityThread` | save/restore previous affinity |
| `KeGetProcessorNumberFromIndex` | validate against `KeQueryActiveProcessorCountEx` |
| `ObDereferenceObjectDeferDelete` | `ObDereferenceObject(obj)` |

### 5.3 The `NtDelayExecution` QPC Timing Fix

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts:

```c
/* patches/stage2-dwproton/ntdll/sync.c */
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

---

## 6. The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `patches/stage2-dwproton/ace-core/` | ported from mary-ext | ACE-CORE DriverInit fix, lsass stub, 7 new imports, MDL implementations |

---

## 7. How the Pieces Fit Together

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"] --> Armor["VMProtect / tpshell<br>(EndfieldBase.dll)"]
    
    Armor -->|"0F 1

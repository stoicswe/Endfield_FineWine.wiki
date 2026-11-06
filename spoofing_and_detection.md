# Spoofing & Detection — Endfield_FineWine Engineering Reference

> **Purpose:** This document consolidates the engineering analysis of every *detection surface* that had to be defeated or corrected so **Arknights: Endfield** runs on Apple Silicon macOS under CrossOver Wine. It covers Rosetta 2 CPU fault bugs, ACE anti-cheat spoofing, kernel-driver compatibility, Wine environment fingerprints, graphics-backend routing, and the post-launch `ACE-CORE` watchdog. For setup steps, see [installation.md](installation.md); for performance, see [performance.md](performance.md).

---

## Table of Contents

1. [Overview: The Three Independent Detection Layers](#overview-the-three-independent-detection-layers)
2. [Rosetta 2 Signal Handling Fixes](#rosetta-2-signal-handling-fixes)
3. [Anti-Cheat (ACE) Spoofing](#anti-cheat-ace-spoofing)
4. [Kernel Driver Compatibility](#kernel-driver-compatibility)
5. [Graphics Backend Routing](#graphics-backend-routing)
6. [Wine Environment Fingerprinting](#wine-environment-fingerprinting)
7. [ACE-CORE Regression: New Detection](#ace-core-regression-new-detection)
8. [Mod Injection Spoofing](#mod-injection-spoofing)
9. [Troubleshooting Detection Failures](#troubleshooting-detection-failures)

---

## Overview: The Three Independent Detection Layers

Endfield was previously rated *"Installs, Will Not Run"* on macOS because three independent layers blocked it:

| Layer | Component | What it detects | How we defeat it |
|---|---|---|---|
| **1. Protector** | VMProtect / TenProtect ("tpshell") in `EndfieldBase.dll` | CPU exceptions from self-modifying code; Rosetta 2's fault delivery | Rosetta Fix 1: multi-byte `0F 1F` NOP skip |
| **2. Anti-Cheat** | ACE (Anti-Cheat Expert): `ACE-BASE.sys` kernel driver + user-mode services | Kernel exports missing; dispatcher hooks; timing checks; VM probes | Rosetta Fix 2: privileged instruction exception; dw-proton int3 spoof + ntoskrnl backports + QPC timing |
| **3. Graphics** | Unity IL2CPP rendering via D3DMetal / DXMT | Wrong D3D→Metal backend; rpath breakage | Surgical module swap + `LC_RPATH` injection |

Each layer required a *different* fix, and the fixes interact only after all three are cleared. See [13-working-solution.md](13-working-solution.md) for the complete patch set and deploy recipe.

---

## Rosetta 2 Signal Handling Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They address bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// In segv_handler(), TRAP_x86_PRIVINFLT case:
if (faulting_bytes[0] == 0x0F && faulting_bytes[1] == 0x1F) {
    // Decode length: modrm byte, optional SIB, optional displacement
    int len = decode_multi_byte_nop(faulting_bytes, faulting_bytes_len);
    rip += len;  // skip the NOP entirely
    continue;
}
```text

- **Result:** VMProtect executes smoothly without crashing. This is a general CrossOver-on-Apple-Silicon bug (cf. WineHQ Bug 45083) affecting any VMProtect/TenProtect-protected game.

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// Before the default EXCEPTION_ILLEGAL_INSTRUCTION fallback:
if (is_privileged_instr(faulting_opcode)) {
    // Match Linux #GP → EXCEPTION_PRIV_INSTRUCTION
    return EXCEPTION_PRIV_INSTRUCTION;
}
```html

- **Result:** ACE's anti-VM check passes completely.

> **Why these matter generally:** Both are general CrossOver-on-Apple-Silicon bugs. They affect any VMProtect/TenProtect/kernel-anti-cheat title under Rosetta 2. They belong upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## Anti-Cheat (ACE) Spoofing

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0. The full patch inventory is in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md); the current-tree source is pinned at commit `b816be489…`.

### 1. `ntoskrnl.exe` backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| Function | Status |
|---|---|
| `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex` | Implement |
| `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName` | Implement |
| `PsReferencePrimaryToken` | Implement |
| `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` | Stub |
| `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState` | Semi-stub |
| `PsGetProcessPeb` | Implement |

> **Note:** `create_process_object` (the only process-creation patch) is the most likely to conflict with CrossOver's tree. Superset implementations exist in [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl).

### 2. `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c
// In get_proc_address(), when needs_int3_hack() is true:
if (strcmp(function, "KiUserApcDispatcher") == 0 ||
    strcmp(function, "KiUserCallbackDispatcher") == 0) {
    FIXME("HACK: returning int3 stub instead of %s\n", function);
    return (FARPROC)&int3_stub;  // naked 4× int3 (0xCC)
}
```python

- **Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to install hooks / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.
- **Architecture guard:** `#ifdef __x86_64__` — only compiles into an x86_64 Wine build (i.e., Rosetta-translated). A native arm64 CrossOver Wine would lose this entirely.
- **Gate:** matches `Endfield.exe` OR `EM-Win64-Shipping.exe`, plus `PROTON_ENABLE_INT3_HACK=1` env override.

### 3. `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

```c
// dlls/ntdll/unix/sync.c — relative-wait branch:
else if (timeout->QuadPart < 0) {
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns ticks → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        select(0, NULL, NULL, NULL, &tv) != -1 ? break : continue;
    }
}
```sql

> **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)).

### 4. ACE-CORE Regression (Oct 2026)

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that performs kernel-image integrity checks. The FineWine patch set includes:

| Patch | Purpose |
|---|---|
| `ace-core/0003` | Sets bits 48–63 of `DriverInit` return address so ACE's "invoked by kernel?" check passes |
| `ace-core/0007` | Adds `lsass.exe` stub, starts it from `wineboot` |
| `ace-core/0005` | `MmCopyMemory` export + `MM_COPY_ADDRESS` |
| `ace-core/0006` | Real `PsGetProcessExitStatus` |
| `ace-core/0010` | MDL implementations (`MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, etc.) + keep section views mapped while locked MDL uses them |
| `ace-core/0014` | `PsGetContextThread` as thunk |

See [14-ace-core-regression.md](14-ace-core-regression.md) for the full investigation, hardware test results, and the conclusion that the `Tace` watchdog is a cosmetic timeout (gameplay unaffected).

---

## Kernel Driver Compatibility

ACE ships a real Windows kernel driver (`ACE-BASE.sys`). Wine cannot load a real Windows kernel driver, so we must satisfy ACE's expectations through Wine's emulated kernel surface.

### Key facts

- **ACE-BASE.sys** v1.0.2202.6217, signer "High Morale Developments Limited". CVE-2024-22830 (local privilege escalation to SYSTEM/PPL via unguarded device I/O).
- **Wine cannot load a real Windows kernel driver.** Endfield launches because its live ACE takes the user-mode-capable path.
- **ACE user-mode** still calls into `ntoskrnl.exe` kernel APIs that stock Wine leaves unimplemented.
- **ACE does not hard-require the .sys driver** on native Windows — it silently falls back to user-mode when absent.

### Process tree observed under Wine

```json
Endfield.exe
├── QtWebEngineProcess.exe       (Qt WebEngine, Chromium-based)
├── CefViewWing.exe             (Chromium Embedded Framework)
├── ACE-Service64.exe          (user-mode ACE service)
├── ACE-Setup64.exe             (user-mode ACE installer)
└── winedevice.exe              (driver host — hosts ACE-CORE*.sys)
```python

### What makes it launch (confirmed)

1. **int3-stub `GetProcAddress` hack** — defuses tpshell dispatcher probe.
2. **ntoskrnl.exe backports** — satisfies kernel API calls.
3. **`NtDelayExecution` QPC reimplementation** — avoids timing-sensitive timeouts.
4. **wintrust bypass** (historical, removed) — dw-proton's only detection-evasion patch; targets `winex11.drv`/`winewayland.drv`, not `winemac.drv` (macOS-irrelevant).

> **Important:** dw-proton itself does **no** `wine_get_version`/registry hiding. On Linux, ACE tolerates Wine's telltale exports. Export-hiding ([07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)) is a *try-it* lever for macOS, not a known requirement.

---

## Graphics Backend Routing

The graphics translation pipeline must route D3D11 calls to the correct Metal backend. This requires understanding how CrossOver selects per-process backends.

### How a backend is selected

`lib/wine

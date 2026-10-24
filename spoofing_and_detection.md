# Spoofing & Detection — Engineering Reference

> **Scope:** This document covers the detection surfaces presented by Wine/CrossOver on Apple Silicon, the anti-cheat (ACE) detection vectors, and the spoofing/mitigation techniques employed or available in the Endfield_FineWine patch set. It is written for engineers who need to understand, extend, or debug the compatibility layer's evasion strategies.

---

## Table of Contents

1. [Detection Surface Overview](#detection-surface-overview)
2. [Rosetta 2 Fingerprinting](#rosetta-2-fingerprinting)
3. [Wine Environment Fingerprints](#wine-environment-fingerprints)
4. [ACE Anti-Cheat Detection Vectors](#ace-anti-cheat-detection-vectors)
5. [Spoofing Techniques Implemented](#spoofing-techniques-implemented)
6. [Available but Unused Spoofs](#available-but-unused-spoofs)
7. [Kernel-Mode Detection & Mitigation](#kernel-mode-detection--mitigation)
8. [Testing & Verification](#testing--verification)
9. [Related Documentation](#related-documentation)

---

## Detection Surface Overview

Running Windows applications on macOS via CrossOver Wine presents **three distinct detection layers** that anti-cheat systems like ACE (Anti-Cheat Expert) can probe:

| Layer | Origin | Examples |
|-------|--------|----------|
| **Hardware/Translation** | Rosetta 2 x86_64→ARM64 translation | CPUID `VirtualApple`, missing AVX-512, timing side-channels |
| **Wine Implementation** | Wine's Windows API emulation | Exported symbols (`wine_get_version`), registry keys (`HKCU\Software\Wine`), `Z:` drive mapping |
| **OS/Environment** | CrossOver/macOS specifics | `winemac.drv` vs `winex11.drv`, D3DMetal backend, Mach semaphores (MSync) |

**Critical architectural fact:** The Endfield_FineWine build is an **x86_64 Wine running under Rosetta 2** — not a native ARM64 Wine. This means:
- The `#ifdef __x86_64__` guarded patches (int3 dispatcher spoof) **compile and function**
- Rosetta 2's translation behavior is part of the detection surface
- A future native ARM64 CrossOver would **lose the int3 spoof** entirely

---

## Rosetta 2 Fingerprinting

Rosetta 2 translates x86_64 instructions to ARM64 at runtime. While it presents a `GenuineIntel` CPUID vendor string, several tells exist that ACE could exploit:

### 1. CPUID Brand String (`VirtualApple`)

```c
// CPUID leaves 0x80000002–0x80000004
// Returns: "VirtualApple @ 2.50GHz" (example)
// This is the single strongest Rosetta tell an x86 process can self-detect.
```yaml

**Mitigation status:** **Not currently spoofed.** Wine does not virtualize CPUID brand strings. Spoofing would require a Wine-side CPUID hook or a Rosetta configuration profile (not available).

### 2. AVX/AVX2/AVX-512 Support

| Instruction Set | Rosetta 2 Support | Detection Method |
|-----------------|-------------------|------------------|
| AVX | ✅ macOS 15+ | `CPUID.01H:ECX[28]` |
| AVX2 | ✅ macOS 15+ | `CPUID.07H:EBX[5]` |
| AVX-512 | ❌ **Unsupported** | `CPUID.07H:EBX[16]` (AVX-512F) |

**Behavior:** Executing AVX-512 instructions raises `SIGILL` (illegal instruction). A binary probing for AVX-512 (present on any real gaming CPU since Skylake-X/Ice Lake) can detect translation or crash.

**Mitigation status:** **Not spoofed.** The `emulate_xgetbv` hack in CrossOver's `signal_x86_64.c` advertises XSAVE features but does not fake AVX-512 CPUID bits.

### 3. Memory Ordering & Timing Side-Channels

- **Apple TSO (Total Store Order)** mode differs from x86's strong ordering
- Instruction timing under translation differs from native execution
- **No evidence ACE uses these** for Endfield, but theoretically exploitable

### 4. `sysctl.proc_translated` (macOS-only)

```bash
sysctl -n sysctl.proc_translated  # Returns 1 for Rosetta-translated processes
```bash

**Relevance:** This is a **macOS syscall** — ACE's Windows-side code cannot reach it through Wine. It matters to CrossOver's tooling, not to ACE.

---

## Wine Environment Fingerprints

These are the classic "Wine tells" that any Windows application can detect without kernel privileges.

### 1. Exported Wine Symbols (Primary Fingerprint)

Real Windows **never** exports these; their presence in `ntdll.dll`/`kernel32.dll` betrays Wine:

```c
// ntdll.dll
wine_get_version
wine_get_build_id
wine_get_host_version
wine_server_call
wine_nt_to_unix_file_name
wine_server_fd_to_handle
__wine_enter_vm86
__wine_set_signal_handler

// kernel32.dll
wine_get_unix_file_name
wine_get_dos_file_name
__wine_dll_register_16
__wine_dll_unregister_16
__wine_kernel_init

// Legacy Win9x/ME APIs (never on NT+)
RegisterServiceProcess
OpenVxDHandle
```json

### 2. The `HideWineExports` Patch (wine-staging → Proton)

**Mechanism:** Filters telltale exports out of `LdrGetProcedureAddress`/`GetProcAddress`.

**Gate:** Registry value `HKCU\Software\Wine\HideWineExports` (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>\HideWineExports`)
- True values: `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`)

**Current status in Endfield_FineWine:** **Not enabled by default.**
- dw-proton **does not hide Wine exports** for Endfield — on Linux, ACE tolerates the telltale exports
- Export-hiding is a **cheap thing to try** (milestone 2 in roadmap), not a known requirement
- CrossOver's Wine tree may or may not carry this patch; verify per build

### 3. Registry & Filesystem Tells

| Tell | Description | Spoofable? |
|------|-------------|------------|
| `HKCU\Software\Wine` key | Wine's configuration root | Yes (delete/hide) |
| `Z:` drive → `/` | Default Wine prefix maps Unix root | Yes (remap/remove) |
| `C:\windows\system32\winex11.drv` | X11 driver (Linux only) | N/A on macOS |
| `C:\windows\system32\winemac.drv` | **macOS driver** — identifies platform | Hard to hide |

---

## ACE Anti-Cheat Detection Vectors

ACE (Anti-Cheat Expert) is Tencent's rebrand of **TenProtect ("TP"/"tpshell")**. The Endfield_FineWine project's patches directly address ACE's known detection vectors.

### 1. TenProtect "tpshell" Dispatcher Probe (Stage 1)

**Mechanism:** ACE's protector (`EndfieldBase.dll`, VMProtect/TenProtect) resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to:
- Hook them for control-flow obfuscation
- Probe the environment (Wine's dispatchers differ from Windows in address and prologue bytes)

**Fix (dw-proton → Endfield_FineWine):** **int3-stub spoof** in `dlls/kernel32/module.c`

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    // Matches Endfield.exe OR EM-Win64-Shipping.exe
    // Force-enable: PROTON_ENABLE_INT3_HACK=1
}
static void __attribute__((naked)) int3_stub(void) {
    asm("int3\n\tint3\n\tint3\n\tint3\n\t");
}
// In get_proc_address():
if (needs_int3_hack() &&
    (strcmp(function,"KiUserApcDispatcher")==0 ||
     strcmp(function,"KiUserCallbackDispatcher")==0)) {
    FIXME("HACK: returning int3 stub instead of %s\n", function);
    return (FARPROC)&int3_stub;
}

# endif

```python

**Why it works:** Returns four `0xCC` (INT3) breakpoints instead of real dispatcher addresses. The protector's SEH handler expects/catches INT3, so initialization proceeds.

**Architecture guard:** `#ifdef __x86_64__` — **only compiles in x86_64 Wine**. A native ARM64 CrossOver would **not** include this fix.

### 2. Kernel API Surface (Stage 2 — `ntoskrnl.exe` Exports)

ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls Windows kernel APIs that stock Wine leaves unimplemented. The dw-proton "em-backports" implement/stub 17+ functions:

| Function | Type | Purpose |
|----------|------|---------|
| `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` | Implement | Mutex primitives |
| `PsGetProcessSessionId` | Implement | Session ID query |
| `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| `PsGetThreadProcess` | Implement | Thread→Process |
| `PsGetProcessImageFileName` | Implement | Image path (WineHQ 59411 blocker) |
| `SeLocateProcessImageName` | Implement | Image name lookup |
| `PsReferencePrimaryToken` | Implement | Token reference |
| `KeRegisterBugCheckCallback` | Stub | Bug check registration |
| `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason |
| `KeDeregisterBugCheckReasonCallback` | Stub | Deregistration |
| `MmGetVirtualForPhysical` | Semi-stub | Physical→Virtual |
| `MmGetPhysicalMemoryRanges` | Implement | Memory ranges |
| `PsGetContextThread` | Implement | Thread context |
| `KeCapturePersistentThreadState` | Stub | Thread state capture |
| `PsGetProcessPeb` | Implement | PEB access |
| `create_process_object` fix | Fix | Process object creation |

### 3. Timing Sensitivity (`NtDelayExecution`)

**Mechanism:** ACE performs timing checks sensitive to sleep granularity.

**Fix (dw-proton):** `dlls/ntdll/unix/sync.c` — Relative waits reimplemented via high-resolution `QueryPerformanceCounter` (QPC) spin loops:

```c
else if (timeout->QuadPart < 0) {  // Relative wait
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns → µs
        if (diff <= 0) break;
        struct timeval tv = { diff / 1000000, diff % 1000000 };
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

**macOS concern:** Validated on Linux x86_64; under Rosetta 2 + MSync, busy-wait timing may diverge.

### 4. ACE-CORE Regression (Oct 2026) — New Detection Vectors

A late-2026 Endfield update replaced `ACE-BASE.sys` with **`ACE-CORE<version>.sys`** (e.g., `ACE-CORE106010071.sys`). This driver introduces **new detection vectors**:

#### A. DriverInit Return Address Check (FIXED)

```c
// ACE-CORE inspects DriverInit return address
// Bug-checks at entry when bits 48-63 are clear (user space = Wine/emulator)
// Fix: OR 0xFFFF800000000000 into return address on stack before jumping to DriverInit
// Patch: dwproton/0004 (commit 09a9cb034e)
```text

#### B. `lsass.exe` Process Enumeration (FIXED)

```c
// ACE-CORE scans process list for lsass.exe; fails DriverInit if absent
// Stock CrossOver 26.3 / Wine 11.0 has no lsass.exe
// Fix: Add programs/lsass stub + start from wineboot
// Patch: macos/0007
```text

#### C. Kernel Image Integrity Checks (ONGOING)

The "Neac"-generation ACE driver performs:
1. **Signature-scan `MmGetVirtualForPhysical`** against real Windows prologue bytes
2. **Parse `ntoskrnl.exe` PE headers** (`RtlImageNtHeader`)
3. **Read `KeServiceDescriptorTableShadow+0x10`** (SSDT size)
4. **Read IDT entry `0xE`** (`KiPageFault`) and verify bytes
4. **IPI-broadcast memory scans** via `KeIpiGenericCall`

**Status:** Wine's `ntoskrnl.exe` is a Wine-built PE — it **cannot** satisfy these checks. The `0x65636157` ("Wace") and `0x65636154` ("Tace") bugchecks are deliberate ACE aborts when checks fail.

#### D. Kernel Object Support (PARTIAL)

ACE-CORE opens kernel objects for process tokens. Stock CrossOver's `wineserver` refuses:
```text
fixme:ntoskrnl:kernel_object_from_handle No constructor for type L"Token"
fixme:ntoskrnl:alloc_kernel_object set_object_reference failed: 0xc0000008
```text
**Fix:** `server/token.c`, `server/change.c` — `get_kernel_obj_list` instead of `no_kernel_obj_list` (patches `ace-core/0008`, `0009`). Requires shipping patched `wineserver`.

#### E. MDL/Section View Mapping (FIXED)

```c
// ACE-CORE: MmProbeAndLockPages → MmMapLockedPagesSpecifyCache (returns NULL stub)
// Dereferences NULL → "exception in security component"
// Fix: Implement MDL locking/mapping + dwproton/0007 (defer unmapping while MDL locked)
// Patches: upstream/0037,0039,0040,0042 + dwproton/0007 → ace-core/0010
```text

#### F. Notify Routine Handshake (COSMETIC — "Tace" Bugcheck)

After all above fixes, ACE-CORE still raises `KeBugCheckEx 0x65636154` ("Tace") from a worker thread ~1s after init:

```text
582.686 PsSetCreateProcessNotifyRoutineEx   stub
582.686 PsSetCreateThreadNotifyRoutine      stub
582.686 PsSetLoadImageNotifyRoutineEx       semi-stub
582.725 [new thread] KeWaitForMultipleObjects (1s timeout)
583.727 KeBugCheckEx 65636154
```text

**Root cause:** ACE arms three notify routines (process/thread/image create) that Wine accepts but **never delivers**. The 1s watchdog times out → deliberate bugcheck.

**Impact:** **Cosmetic for gameplay.** The kernel component (`winedevice.exe` host) kills itself (exit 1067 = `ERROR_PROCESS_ABORT

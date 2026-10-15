# Spoofing & Detection — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Active research / partially implemented
>
> This page documents the spoofing and detection landscape for running **Arknights: Endfield** under a patched CrossOver Wine on Apple Silicon. It covers the detection vectors ACE (Anti-Cheat Expert / TenProtect) uses, the spoofing techniques this project implements to satisfy them, and how to verify or troubleshoot each layer.
>
> **Scope & ethics:** This is compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention. The goal is to let ACE's own services run uninterrupted, not to disable or bypass them. Running in an unsupported configuration may violate the game's Terms of Service; that risk is yours (see [LICENSE](../LICENSE)).

---

## Table of Contents

1. [Overview](#overview)
2. [Detection Layers](#detection-layers)
  - [Layer A — Rosetta 2 Detection Surface](#layer-a---rosetta-2-detection-surface)
  - [Layer B — Wine Fingerprints & Environment Tells](#layer-b---wine-fingerprints--environment-tells)
  - [Layer C — ACE-Specific Runtime Checks](#layer-c---ace-specific-runtime-checks)
3. [Implemented Spoofing & Fixes](#implemented-spoofing--fixes)
  - [Rosetta 2 Signal-Handling Fixes](#rosetta-2-signal-handling-fixes)
  - [Dispatcher Spoof — `KiUser*Dispatcher` int3 Stub](#dispatcher-spoof---kiuserdispatcher-int3-stub)
  - [ntoskrnl.exe Backports](#ntoskrnlexe-backports)
  - [QPC Timing — `NtDelayExecution`](#qpc-timing---ntdelayexecution)
  - [OS Version Spoofing](#os-version-spoofing)
  - [Hiding Wine Exports — `HideWineExports`](#hiding-wine-exports---hidewineexports)
  - [ACE-CORE Specific Spoofing](#ace-core-specific-spoofing)
4. [Detection → Spoofing Matrix](#detection--spoofing-matrix)
5. [Implementation Reference](#implementation-reference)
6. [Verification & Log Signatures](#verification--log-signatures)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

This page focuses on layers 1 and 2 — the **detection** mechanisms ACE uses to identify Wine/Rosetta environments, and the **spoofing** techniques this project applies so those checks pass. Graphics tuning is covered separately in [graphics-performance.md](graphics-performance.md).

The solution combines:

- Two novel **Rosetta 2 signal-handling fixes** (not spoofing, but detection-adjacent — they prevent Rosetta from misreporting CPU faults that ACE's SEH handlers interpret as tampering).
- A port of the Linux **dw-proton** anti-cheat patches (dispatcher spoof, `ntoskrnl.exe` backports, QPC timing).
- Surgical module replacement into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
- ACE-CORE-specific spoofing (kernel return-address bits on `DriverInit`, `lsass.exe` stub).

---

## Detection Layers

ACE detection is best understood as three layers. Not every check is confirmed to fire against Endfield on macOS, but each is a known ACE/TenProtect technique documented in the research sources.

### Layer A — Rosetta 2 Detection Surface

On Apple Silicon, CrossOver's Wine is an **x86_64 build translated by Rosetta 2** to arm64. Rosetta reports CPUID vendor `GenuineIntel` (Family 6), so naive vendor checks pass. However, there are concrete tells an x86 process can self-detect:

| Tell | Description | Reachable from Wine? | Confidence |
|------|-------------|----------------------|------------|
| **CPUID brand string** | Leaves `0x80000002`–`0x80000004` contain `VirtualApple @ 2.50GHz` | Yes (via CPUID) | High |
| **AVX / AVX2** | Unsupported under Rosetta 2 before macOS 15; macOS 15+ adds AVX/AVX2 | Yes (via CPUID / `XGETBV`) | High |
| **AVX-512** | Still unsupported under Rosetta 2 | Yes (via CPUID) | High |
| **`sysctl.proc_translated == 1`** | macOS syscall indicating Rosetta translation | **No** — Windows-side code under Wine cannot reach macOS syscalls | N/A |
| **Memory ordering / timing** | Apple TSO mode and instruction-timing side channels | Theoretically | Low (no evidence ACE uses them) |

> **Verifier caution:** Much primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and `/proc/cpuinfo` — a Linux surface not reachable by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**. The `sysctl.proc_translated` form is a macOS syscall ACE's Windows-side code cannot reach through Wine — it matters to CrossOver's own tooling, not to ACE.

**Net:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today.

### Layer B — Wine Fingerprints & Environment Tells

Real Windows never exports certain symbols; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```text

Other environment tells:

- The `HKCU\Software\Wine` registry key itself.
- The `Z:` drive mapping the Unix root (default Wine prefix behavior).
- OS version values read by `RtlGetVersion` / `RtlGetNtVersionNumbers` from `HKLM\Software\Microsoft\Windows NT\CurrentVersion`.

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### Layer C — ACE-Specific Runtime Checks

These are the checks most directly tied to Endfield's launch failure:

| Check | Component | Purpose |
|-------|-----------|---------|
| `KiUserApcDispatcher` / `KiUserCallbackDispatcher` resolution | `kernel32.dll` → `GetProcAddress` | tpshell (TenProtect shell) hooks these to detect debugger presence and intercept dispatchers. Returning real addresses fails the probe. |
| `ntoskrnl.exe` exports | `ACE-BASE.sys` / `ACE-CORE*.sys` driver | The driver calls kernel routines stock Wine does not implement (e.g. `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`). Missing exports abort init. |
| `DriverInit` return address | `ACE-CORE*.sys` (late-2026 driver) | ACE-CORE inspects the return address on the stack when entering `DriverInit`. If bits 48–63 are clear (user space = Wine/emulator), it bugchecks `0x65636157`. |
| `lsass.exe` process scan | `ACE-CORE*.sys` | The driver scans the process list for `lsass.exe` and fails `DriverInit` when none exists. Stock CrossOver 26.3 / Wine 11.0 has no `lsass.exe`. |
| Kernel image integrity | `ACE-CORE*.sys` | Signature-scans `MmGetVirtualForPhysical`, parses `ntoskrnl.exe`, reads `KeServiceDescriptorTableShadow`, reads IDT entry `0xE` (`KiPageFault`). Wine's ntoskrnl PE does not match real Windows patterns. |

---

## Implemented Spoofing & Fixes

### Rosetta 2 Signal-Handling Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case). They are **not** spoofing in the traditional sense, but they prevent Rosetta from delivering exception codes that ACE's SEH handlers interpret as evidence of a virtualized or tampered environment.

#### Fix 1 — Multi-byte NOP (`0F 1F`) skip

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware these are valid no-ops. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH handling and an infinite collided-unwind / stack-overflow loop before the game loads.

**Fix:** When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

**Result:** VMProtect executes smoothly without crashing. Cleared stage 1 — the protector runs and ACE loads.

#### Fix 2 — Privileged instruction classification (`mov reg, cr3`)

**Problem:** ACE's kernel driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely. No more driver-error-13.

> Both fixes are general CrossOver-on-Apple-Silicon bugs (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

### Dispatcher Spoof — `KiUser*Dispatcher` int3 Stub

**File:** `dlls/kernel32/module.c`  
**Origin:** dw-proton (Dawn Winery)  
**Guard:** `#ifdef __x86_64__` — only compiles into an x86_64 Wine build (i.e. the Rosetta-translated build).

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
        if (GetEnvironmentVariableW

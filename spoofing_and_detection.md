# Spoofing and Detection

> **Section:** Engineering Reference  
> **Page:** `spoofing_and_detection`  
> **Project:** Endfield_FineWine  
> **Status:** Active — documents the spoofing and detection mechanisms used to run Arknights: Endfield on Apple Silicon macOS under patched CrossOver Wine.

---

## Table of Contents

- [Overview](#overview)
- [Detection Layers](#detection-layers)
  - [Layer 1 — Rosetta 2 Detection Surface](#layer-1---rosetta-2-detection-surface)
  - [Layer 2 — Wine Environment Fingerprints](#layer-2---wine-environment-fingerprints)
  - [Layer 3 — OS and Version Spoofing](#layer-3---os-and-version-spoofing)
  - [Layer 4 — ACE / TenProtect Specific Detection](#layer-4---ace--tenprotect-specific-detection)
- [Implementation Reference](#implementation-reference)
  - [Rosetta 2 Signal Handling Fixes](#rosetta-2-signal-handling-fixes)
  - [Dispatcher Spoof (`KiUser*Dispatcher`)](#dispatcher-spoof-kiuserdispatcher)
  - [ntoskrnl.exe Kernel API Backports](#ntoskrnlexe-kernel-api-backports)
  - [Timing Spoof (`NtDelayExecution`)](#timing-spoof-ntdelayexecution)
- [Configuration](#configuration)
- [Testing and Verification](#testing-and-verification)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

Arknights: Endfield is protected by **ACE (Anti-Cheat Expert)**, a rebrand of Tencent's TenProtect ("TP") anti-cheat system. ACE operates in multiple layers:

1. A **protector / anti-tamper layer** (`EndfieldBase.dll`, VMProtect/TenProtect "tpshell") that runs before the game proper.
2. A **user-mode ACE component** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`).
3. A **kernel driver** (`ACE-BASE.sys`, newer `ACE-CORE*.sys` variants) that Wine cannot load natively.

Because Wine/CrossOver runs in user space on macOS, it cannot satisfy a real Windows kernel driver. Endfield is playable because its live ACE can take a **user-mode-capable path**, but that path still calls Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine, Rosetta 2, and virtualization.

**Spoofing and detection** is the work of making Wine's environment look enough like a genuine Windows installation that ACE's probes pass, while fixing the specific places where Rosetta 2 and Wine diverge from real Windows behavior.

> **Scope and ethics:** This is compatibility work in the same category as Valve's Proton on Linux. It does not bypass anti-cheat; it changes the Wine environment so the game's own anti-cheat services run uninterrupted. It provides no in-game advantage, modifies no game logic, and circumvents no DRM. Running a game in an unsupported configuration may violate its Terms of Service. The risk is yours.

---

## Detection Layers

ACE and its protector probe the environment at several independent layers. Each layer must be addressed for the game to launch and remain stable.

### Layer 1 — Rosetta 2 Detection Surface

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** to ARM64. Rosetta reports CPUID vendor `GenuineIntel` (Family 6), so naive vendor checks pass, but there are concrete tells ACE *could* use:

| Tell | Source | Relevance to ACE |
|------|--------|------------------|
| CPUID brand string contains `VirtualApple` | CPUID leaves `0x80000002`–`0x80000004`; `machdep.cpu.brand_string` → "VirtualApple @ 2.50GHz" | Strongest x86-visible Rosetta tell |
| AVX / AVX2 support | macOS 15+ adds AVX/AVX2; AVX-512 remains unsupported | A binary probing for AVX may detect translation or crash on AVX-512 |
| Memory ordering | Apple TSO mode; instruction-timing side channels | Theoretically usable; no evidence ACE uses them |
| `sysctl.proc_translated == 1` | macOS syscall | Not reachable from ACE's Windows-side code through Wine |

**Net:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today. The actual blocker is earlier: a protector exception-handling loop inside `EndfieldBase.dll` (see [Milestone 1 results](10-milestone-1-results.md)).

### Layer 2 — Wine Environment Fingerprints

Real Windows never exports certain symbols; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```text

Other tells include the `HKCU\Software\Wine` registry key itself and the `Z:` drive mapping the Unix root. Whether ACE enumerates these for Endfield is unproven — no ACE disassembly confirms which checks fire.

### Layer 3 — OS and Version Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

| Value | Example |
|-------|---------|
| `CurrentMajorVersionNumber` | 10 |
| `CurrentMinorVersionNumber` | 0 |
| `CurrentBuild` / `CurrentBuildNumber` | 22000 (Windows 11) |
| `ProductName` | Windows 11 Pro |
| `CSDVersion` | Service Pack |

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. This is free to try (no rebuild required) and is documented in [Rosetta and Windows Spoofing](project-information/07-rosetta-and-windows-spoofing.md).

### Layer 4 — ACE / TenProtect Specific Detection

ACE's protector (`tpshell` / VMProtect in `EndfieldBase.dll`) performs environment probes:

- `NtQueryInformationProcess` with classes `ProcessDebugPort` (`0x07`), `ProcessWow64Information` (`0x1a`), `ProcessExecuteFlags` (`0x22`) — anti-debug and architecture detection.
- Resolution of `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks or detect the environment.
- Timing checks sensitive to sleep granularity.

The **int3 dispatcher spoof** (dw-proton patch) defeats the dispatcher probe by returning a controlled `int3` stub instead of the real dispatcher addresses. See [Dispatcher Spoof](#dispatcher-spoof-kiuserdispatcher).

---

## Implementation Reference

### Rosetta 2 Signal Handling Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler, `segv_handler`, `TRAP_x86_PRIVINFLT` case).

#### Fix 1 — Multi-byte NOP (`0F 1F`) skip

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (e.g. `0F 1F C1` = `nop ecx`). Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH handling and an infinite collided-unwind / stack-overflow loop.

**Fix:** When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (modrm, optional SIB, displacement) and advance `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

**Result:** `c000001d` faults drop to zero; the protector runs and ACE loads.

#### Fix 2 — Privileged instruction classification (`mov cr3`)

**Problem:** ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On real x86 / Linux KVM this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler expects that code and continues. Under Rosetta 2, `mov rbx, cr3` generates an *invalid opcode* fault instead, which Wine reported as `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE failed verification and aborted with **driver error 13**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

Both are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect or kernel-anti-cheat title (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

### Dispatcher Spoof (`KiUser*Dispatcher`)

From dw-proton patch family `misc-dw` (patches `0002`/`0003`), in `dlls/kernel32/module.c`:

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
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```python

And in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

**Properties:**
- Guarded by `#ifdef __x86_64__` — compiles only into an x86_64 Wine build (the Rosetta-translated build used by FineWine).
- Gated to process names `Endfield.exe` or `EM-Win64-Shipping.exe`, or force-enabled with `PROTON_ENABLE_INT3_HACK=1`.
- **x86_64 only.** A native arm64 CrossOver Wine would compile this out entirely; an ARM equivalent would need to be written from scratch.

### ntoskrnl.exe Kernel API Backports

ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) expects NT kernel exports that stock Wine leaves unimplemented. The dw-proton **em-backports** set implements or stubs 17 functions in `dlls/ntoskrnl.exe/`:

| # | Function | Status |
|---|----------|--------|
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
| 12

# Spoofing & Detection — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Active research / implemented
>
> This page documents the detection surfaces that Arknights: Endfield's ACE (Anti-Cheat Expert) anti-cheat and its TenProtect/tpshell protector use to identify Wine, CrossOver, and Rosetta 2 environments — and the spoofing mechanisms FineWine employs to defeat them. It covers Rosetta 2 fingerprints, Wine export hiding, OS version spoofing, the `KiUser*Dispatcher` int3 stub, and the ACE-CORE kernel-driver regression.

---

## Table of Contents

1. [Overview](#overview)
2. [Detection Surfaces](#detection-surfaces)
  - [Rosetta 2 Fingerprints](#rosetta-2-fingerprints)
  - [Wine Environment Fingerprints](#wine-environment-fingerprints)
  - [ACE / TenProtect Detection](#ace-tenprotect-detection)
3. [Spoofing Mechanisms](#spoofing-mechanisms)
  - [OS Version & Build Spoofing](#os-version--build-spoofing)
  - [Hiding Wine Exports](#hiding-wine-exports)
  - [KiUser*Dispatcher int3 Stub](#kiuserdispatcher-int3-stub)
  - [Process-Name Gating](#process-name-gating)
4. [ACE-CORE Regression & Kernel Detection](#ace-core-regression--kernel-detection)
5. [Configuration & Usage](#configuration--usage)
  - [Environment Variables](#environment-variables)
  - [Registry Spoofs](#registry-spoofs)
  - [Verification](#verification)
6. [Troubleshooting](#troubleshooting)
7. [Related Documentation](#related-documentation)

---

## Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, Tencent's anti-cheat (a rebrand of TenProtect / "TP"). ACE operates in two layers:

1. **User-mode protector (tpshell / `EndfieldBase.dll`)** — VMProtect/TenProtect-based anti-tamper that runs before ACE proper. It performs anti-debug and environment probing via `NtQueryInformationProcess`, and drives control flow through exception-based obfuscation.
2. **Kernel-capable ACE (`ACE-BASE.sys` / `ACE-CORE*.sys`)** — a Windows kernel driver that, when present, performs deeper integrity checks. Wine cannot load a real Windows kernel driver, so Endfield's live ACE takes a **user-mode-capable path** that still calls into `ntoskrnl.exe` kernel APIs that stock Wine leaves unimplemented.

FineWine does **not** bypass or disable ACE. Instead, it adjusts the CrossOver/Wine environment so ACE's own initialization proceeds uninterrupted — the same compatibility category as Valve's Proton on Linux.

> [!WARNING]
> Running the game in an unsupported configuration may violate its Terms of Service. Use of this tool is at your own risk. See the [project README](../README.md) for the full scope and ethics statement.

---

## Detection Surfaces

ACE and its protector probe the environment at multiple layers. Understanding each surface is necessary before applying spoofs.

### Rosetta 2 Fingerprints

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** to arm64. Rosetta reports CPUID vendor `GenuineIntel` (Family 6), so naive vendor checks pass — but there are concrete tells an x86 process can self-detect:

| Surface | Detail | Relevance to ACE |
|---|---|---|
| **CPUID brand string** | Leaves `0x80000002`–`0x80000004` report `VirtualApple @ 2.50GHz` (via `machdep.cpu.brand_string`). | Strongest Rosetta tell an x86 process can self-detect. |
| **AVX / AVX2 / AVX-512** | AVX and AVX2 are supported on macOS 15+; **AVX-512 is still unsupported** and raises `SIGILL`. A binary probing for AVX-512 can detect translation or crash. | Residual SIGILL on some AVX2 binaries persists (Stockfish #5707). |
| **Memory ordering** | Apple TSO mode and instruction-timing side channels are theoretically usable. | No evidence ACE uses them. |
| **`sysctl.proc_translated`** | macOS syscall reporting translation status. | **Not reachable** by ACE's Windows-side code through Wine; matters to CrossOver tooling, not ACE. |

> [!NOTE]
> Much primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** (`/proc/cpuinfo`) — a Linux surface not reachable by ACE's Windows x86 code under Wine. On macOS the tell surfaces via CPUID leaves; do not conflate the two.

Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today.

### Wine Environment Fingerprints

Real Windows never exports these symbols; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler

kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init

legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```text

Other environment tells not covered by export hiding:

- The `HKCU\Software\Wine` registry key itself.
- The `Z:` drive mapping the Unix root (default Wine prefix behavior).
- Whether ACE enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### ACE / TenProtect Detection

ACE's protector (`tpshell`, inside `EndfieldBase.dll`) performs:

- **Anti-debug probes** via `NtQueryInformationProcess` (handle `-1`):
  - `0x07` — `ProcessDebugPort` (anti-debug)
  - `0x1a` — `ProcessWow64Information` (arch/env detection)
  - `0x22` — `ProcessExecuteFlags` (DEP state)
  - `0x0c` — debug/priority-related (350 hits observed)
- **Dispatcher hooking** — resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks or probe the environment.
- **Exception-based control flow** — deliberately triggers execute-faults and drives control through SEH/VEH handlers. Under Wine, mismatched exception dispatch can cause collided-unwind loops and stack overflows (see [Milestone 1 results](../project-information/10-milestone-1-results.md)).

The original dw-proton patch that makes Endfield launch carried the comment `/* workaround for tpshell */` — tying the fix directly to the TenProtect "TPShell." That comment was **removed from current code** (`11.0-7`) when the patch was refactored; do not grep live sources for it.

---

## Spoofing Mechanisms

FineWine applies several spoofing layers, from free configuration changes to compiled Wine patches.

### OS Version & Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

| Value | Purpose |
|---|---|
| `CurrentMajorVersionNumber` | OS major version |
| `CurrentMinorVersionNumber` | OS minor version |
| `CurrentVersion` | Display version string |
| `CurrentBuild` / `CurrentBuildNumber` | Build number |
| `ProductName` | Product name (e.g. `Windows 11 Pro`) |
| `CSDVersion` | Service pack string |

Wine built-in tables: `WIN10 = 10.0 build 19045` · `WIN11 = 10.0 build 22000`. `RtlGetNtVersionNumbers` applies `(0xF0000000 \| dwBuildNumber)`.

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. This is free to try (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

### Hiding Wine Exports

The `ntdll-Hide_Wine_Exports` patch (wine-staging → Proton) filters telltale exports out of `LdrGetProcedureAddress`:

- **Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`).
- The current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), not the inline triple-comparison older drafts quoted. Behavior is identical.

> [!CAUTION]
> dw-proton itself does **not** hide Wine exports for Endfield ([patch inventory](../project-information/02-dwproton-ace-patches.md)) — on Linux, ACE tolerates the telltale exports. Export-hiding is **not proven necessary**; it is a cheap thing to *try*, not a known requirement.

### KiUser*Dispatcher int3 Stub

This is the single most Endfield-specific and most architecture-fragile fix. In `dlls/kernel32/module.c`:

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

```python

**Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them or probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

**Corrections vs. earlier drafts:**
- The `/* workaround for tpshell */` comment is **not** in current code. It was in the original spoof patch (Ziia Shi, 2026-01-20) and was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`.
- The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**. The very first version gated on `Endfield.exe` only with no env override; both were added later.
- **Guarded by `#ifdef __x86_64__`.** This is the pivotal macOS caveat: the hack only compiles into an **x86_64** Wine build. A native arm64 CrossOver Wine would **not** contain it; an x86_64 Wine under Rosetta 2 **would**.

### Process-Name Gating

The int3 hack is process-gated to avoid side effects on other programs:

| Process name | Matched? |
|---|---|
| `Endfield.exe` | ✅ Yes |
| `EM-Win64-Shipping.exe` | ✅ Yes |
| Other processes | ❌ No (unless `PROTON_ENABLE_INT3_HACK=1`) |

The gate uses `wcsicmp` on the final path component of `ImagePathName`. If the process name does not match and the env var is not set, the real dispatcher address is returned.

---

## ACE-CORE Regression & Kernel Detection

A late-2026 Endfield update replaced the ACE kernel driver `ACE-BASE.sys` with a new `ACE-CORE<build>.sys` (observed: `ACE-CORE106010071.sys`). This introduced a new detection wall.

### The Failure

The new driver's `DriverEntry` maps and enters, then calls `KeBugCheckEx 0x65636157` — ACE deliberately aborts. Seven `ntoskrnl.exe` imports are reported unimplemented at load:

- `PsGetCurrentThreadTeb`
- `KeIpiGenericCall`
- `KeTryToAcquireGuardedMutex`
- `KeSetSystemGroupAffinityThread`
- `KeRevertToUserGroupAffinityThread`
- `KeGetProcessorNumberFromIndex`
- `ObDereferenceObjectDeferDelete`

> [!WARNING]
> The unimplemented imports are **probably not the trigger**. The same reporter tested an older CORE build that imports none of the seven and still bugchecks identically, while an older BASE build that imports six of them initialises and reaches `RUNNING`. The stop code is hit during `DriverEntry`.

### What the New Driver Actually Does

Independent reverse-engineering of a newer-generation ACE ("Neac") kernel driver shows `DriverEntry` performs, in order:

1. **Signature-scan `MmGetVirtualForPhysical`** and `RtlCompareMemory` it against the real-kernel prologue `48 8B 04 D0 48 C1 E0 19 48 BA` — an anti-hook / anti-emulator check.
2. `MmGetSystemRoutineAddress` the API list above.
3. **Get the ntoskrnl image base and parse it** (walk the module list, `RtlImageNtHeader`).
4. **Read `KeServiceDescriptorTableShadow+0x10`** (the SSDT size field).
5. **Read IDT entry `0xE`** (`KiPageFault`) and verify its bytes.
6. Read assorted kernel flags, logging

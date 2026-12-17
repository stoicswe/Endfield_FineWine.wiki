# Spoofing and Detection

FineWine runs Windows games on Apple Silicon macOS through Wine compatibility layers. Because many games—especially those with anti-cheat—probe the environment to detect Wine, emulation, or non-Windows systems, FineWine applies a set of spoofing and detection-avoidance techniques. This page documents what is spoofed, what is detected, how the patches work, and how to configure or troubleshoot them.

> [!NOTE]
> This page is part of the **Engineering Reference**. For user-facing setup, see the [main README](../README.md) and [installation.md](../installation.md). For the engineering history behind these techniques, see the [engineering write-ups index](../project-information/README.md).

---

## Contents

- [Overview](#overview)
- [Layer A: Rosetta 2 Detection Surface](#layer-a-rosetta-2-detection-surface)
- [Layer B: Wine Fingerprints and OS Spoofing](#layer-b-wine-fingerprints-and-os-spoofing)
- [ACE Anti-Cheat Detection and Countermeasures](#ace-anti-cheat-detection-and-countermeasures)
- [Hardware and GPU Identity Spoofing](#hardware-and-gpu-identity-spoofing)
- [Configuration Examples](#configuration-examples)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

FineWine operates in two modes:

| Mode | What it is | Spoofing relevance |
|------|-----------|-------------------|
| **FineWine (standalone)** | Menu bar app with its own ARM64 Wine runtime + FEX for x64/x86 code | No Rosetta 2; spoofing targets Wine detection and hardware identity |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 copy for Arknights: Endfield | Runs x86_64 Wine under Rosetta 2; spoofing targets Rosetta fingerprints, Wine detection, and ACE |

Games with anti-cheat (such as ACE in Arknights: Endfield) typically check:

1. **Whether the process is running under Wine** (exported symbols, registry keys, drive mappings).
2. **Whether the CPU is emulated** (Rosetta 2 brand string, missing instruction sets).
3. **Whether the OS version is plausible** (Windows build numbers, product names).
4. **Whether the hardware matches expectations** (GPU vendor IDs for DLSS, etc.).

FineWine addresses these in two layers, described below.

---

## Layer A: Rosetta 2 Detection Surface

This layer applies only to the **FineWine Patcher** path, where x86_64 Windows code runs under Apple's Rosetta 2 translator on Apple Silicon.

### What Rosetta 2 reveals

x86_64 code (Wine's x86_64 build and ACE's obfuscated user-mode modules) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. However, there are concrete tells ACE *could* use:

| Tell | Detail | Relevance to FineWine |
|------|--------|----------------------|
| **CPUID brand string** | Leaves `0x80000002`–`0x80000004` report `VirtualApple @ 2.50GHz` | The strongest Rosetta tell an x86 process can self-detect |
| **AVX / AVX2** | Unsupported under Rosetta 2 before macOS 15; macOS 15+ adds AVX/AVX2 but **AVX-512 remains unsupported** | A binary probing for AVX (present on real gaming CPUs) can detect translation or crash |
| **Memory ordering / timing** | Apple TSO mode and instruction-timing side channels are theoretically usable | No evidence ACE uses them |

> [!NOTE]
> Much public write-up about `VirtualApple` concerns Rosetta 2 **for Linux VMs** and `/proc/cpuinfo`—a Linux surface not reachable by ACE's Windows x86 code under Wine. On macOS, the tell surfaces via CPUID leaves. The `sysctl.proc_translated == 1` form is a macOS syscall ACE's Windows-side code cannot reach through Wine.

### Current status

Rosetta 2 fingerprinting is a **modest, real surface**, but it is **not** why Endfield fails to launch on stock CrossOver. The actual blocker was a protector fault in `EndfieldBase.dll` (VMProtect/TenProtect), fixed by the Rosetta signal-handling patches in `patches/x64/stage1-macos/`.

See [07 — Rosetta 2 detection surface & Windows/OS spoofing](../project-information/07-rosetta-and-windows-spoofing.md) for the full research.

---

## Layer B: Wine Fingerprints and OS Spoofing

This layer applies to both FineWine modes. It hides the presence of Wine and makes the environment look like a genuine Windows installation.

### Wine-only exported symbols

Real Windows never exports these; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```javascript

### The `HideWineExports` patch

`ntdll-Hide_Wine_Exports` (from wine-staging, adopted by Proton) filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`, `Y`, `t`, `T`, `1`.
- **Behavior:** when enabled, `GetProcAddress` for hidden exports returns `NULL` instead of the Wine function address.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified—check the bottle and the CrossOver Wine tree.

> [!CAUTION]
> dw-proton itself does **not** hide Wine exports for Endfield ([02](../project-information/02-dwproton-ace-patches.md))—on Linux, ACE tolerates the telltale exports. Export-hiding is **not proven necessary**; it is a cheap thing to *try*, not a known requirement.

### Other environment tells

| Tell | Detail |
|------|--------|
| `HKCU\Software\Wine` registry key | Its mere existence suggests Wine |
| `Z:` drive mapping | Maps the Unix root; default Wine prefix behavior |

Whether ACE enumerates these for Endfield is **unproven**—no ACE disassembly confirms which checks fire.

### OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 \| dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. This is free to try (roadmap milestone 2).

Open question: which exact build does ACE minimally accept—is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

---

## ACE Anti-Cheat Detection and Countermeasures

ACE (Anti-Cheat Expert, Tencent's rebrand of TenProtect/"TP") is the anti-cheat in Arknights: Endfield. It combines a kernel driver (`ACE-BASE.sys`, later `ACE-CORE*.sys`) with user-mode components (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`).

### The tpshell / VMProtect layer

`EndfieldBase.dll` (35 MB image, 27 MB `.tvm0` VM section) runs VMProtect/TenProtect anti-tamper **before** ACE loads. It performs anti-debug/environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

| Class | Meaning | Hits (observed) |
|-------|---------|-----------------|
| `0x07` | ProcessDebugPort (anti-debug) | 21 |
| `0x1a` | ProcessWow64Information (arch/env detection) | 71 |
| `0x22` | ProcessExecuteFlags (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24`/`0x25` | ProcessCookie / image info | few |

### The int3 dispatcher spoof (dw-proton patch)

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks / probe the environment. The dw-proton patch returns a naked `int3` (`0xCC`) stub for these two names instead of Wine's real dispatchers.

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
```python

In `get_proc_address()`:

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

- **Guarded by `#ifdef __x86_64__`** — only compiles into an x86_64 Wine build.
- **Gated** to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or force-enabled with `PROTON_ENABLE_INT3_HACK=1`.
- **Arch-fragile:** on native ARM64 Wine, this compiles out entirely; an ARM equivalent would need to be written from scratch.

### ntoskrnl.exe backports (em-backports)

ACE's kernel driver expects standard NT kernel exports that stock Wine leaves unimplemented. FineWine ports the dw-proton em-backports set (17 patches):

| Function | Status |
|----------|--------|
| `KeAcquireGuardedMutex` | implement |
| `KeReleaseGuardedMutex` | implement |
| `PsGetProcessSessionId` | implement |
| `PsGetProcessCreateTimeQuadPart` | implement |
| `PsGetThreadProcess` | implement |
| `KeRegisterBugCheckCallback` | stub |
| `KeRegisterBugCheckReasonCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `PsGetProcessImageFileName` | implement |
| `SeLocateProcessImageName` | implement |
| `PsReferencePrimaryToken` | implement |
| `PsGetContextThread` | implement |
| `KeCapturePersistentThreadState` | stub |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |

### NtDelayExecution timing fix

ACE's timing checks are sensitive to sleep accuracy. A relative wait now computes its deadline from `NtQueryPerformanceCounter`, yields once, and sleeps until the counter reaches that deadline, instead of converting against the system clock.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

### What is NOT spoofed

FineWine does **not** implement:

- Easy Anti-Cheat's or BattlEye's Proton runtimes (Linux kernel features; impossible on macOS)
- `wine_get_version` export hiding beyond the optional `HideWineExports` lever
- Registry hiding beyond OS version keys
- Graphics/DXVK/vkd3d/GPTK/Apple/MoltenVK patches for anti-cheat (graphics is a separate concern)

See [01 — ACE Anti-Cheat & Arknights: Endfield specifics](../project-information/01-ace-anticheat-and-endfield.md) and [02 — The dw-proton ACE patches](../project-information/02-dwproton-ace-patches.md).

---

## Hardware and GPU Identity Spoofing

Some games (and DLSS) only enable features on NVIDIA adapters. FineWine can report a spoofed NVIDIA GPU while keeping the real Apple GPU name and memory.

### "Report an NVIDIA GPU" setting

| Setting | Variable | Effect

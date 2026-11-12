# Spoofing & Detection — Engineering Reference

> **Part of the Endfield_FineWine Engineering Reference.** This document details the detection surfaces presented by Rosetta 2 and Wine on Apple Silicon, the anti-cheat (ACE) checks they trigger, and the spoofing/mitigation techniques employed in this project.

---

## Table of Contents

1. [Overview](#overview)
2. [Rosetta 2 Detection Surface](#rosetta-2-detection-surface)
3. [Wine Environment Fingerprints](#wine-environment-fingerprints)
4. [OS Version Spoofing](#os-version-spoofing)
5. [The int3 Dispatcher Spoof (KiUser*Dispatcher)](#the-int3-dispatcher-spoof-kiuserdispatcher)
6. [HideWineExports Patch](#hidewineexports-patch)
7. [Process Name Gating & Environment Overrides](#process-name-gating--environment-overrides)
8. [Historical: Wintrust Signature Bypass](#historical-wintrust-signature-bypass)
9. [What ACE Actually Checks vs. Speculation](#what-ace-actually-checks-vs-speculation)
10. [Implementation in FineWine](#implementation-in-finewine)
11. [Related Documentation](#related-documentation)

---

## Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, a rebrand of **TenProtect ("TP")**, which includes a VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) and a kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`). On Linux, the [dw-proton](https://dawn.wine/) project identified the patches needed to satisfy ACE's initialization checks. On macOS under CrossOver (x86_64 Wine translated by Rosetta 2), additional detection surfaces exist:

| Layer | Source | Mitigation in FineWine |
|-------|--------|------------------------|
| **Rosetta 2 CPU fingerprint** | CPUID brand string `VirtualApple`, missing AVX-512 | None (hardware-level); not the current blocker |
| **Wine exported symbols** | `wine_get_version`, `wine_server_call`, etc. | `HideWineExports` registry value (optional, not proven required) |
| **Wine registry/fs artifacts** | `HKCU\Software\Wine`, `Z:` drive mapping | Not actively hidden; dw-proton doesn't hide them |
| **OS version mismatch** | `RtlGetVersion`/`RtlGetNtVersionNumbers` | Bottle set to Windows 11 Pro via `winecfg` |
| **Dispatcher probe** | `GetProcAddress("KiUserApcDispatcher")` | **int3 stub spoof** (load-bearing, x86_64-only) |
| **Timing sensitivity** | `NtDelayExecution` relative waits | QPC busy-wait reimplementation |
| **Kernel API surface** | `ntoskrnl.exe` exports | 17 em-backports + ACE-CORE fixes |

> **Key finding:** The dw-proton patches are **necessary but not sufficient** on macOS. The macOS-specific blocker is a **Rosetta 2 exception-handling bug** in the VMProtect/TenProtect protector (`EndfieldBase.dll`), fixed by two novel patches in `signal_x86_64.c`. See [Stage 1 Protector Fault](../project-information/12-stage1-protector-fault.md).

---

## Rosetta 2 Detection Surface

Rosetta 2 translates x86_64 → arm64. An x86_64 process (Wine + game) can self-detect translation via:

### 1. CPUID Brand String (`VirtualApple`)

```c
// CPUID leaves 0x80000002–0x80000004
// On Rosetta 2: "VirtualApple @ 2.50GHz" (example)
// On native: "Intel(R) Core(TM) i7-XXXXXX @ X.XXGHz"
```html

- **Strongest Rosetta tell** an x86 process can observe directly via `CPUID`.
- **Not reachable via `sysctl.proc_translated`** — that is a macOS syscall Windows code cannot call through Wine.
- **No evidence ACE reads this for Endfield.** The blocker precedes ACE initialization.

### 2. AVX / AVX2 / AVX-512 Support

| Instruction Set | Rosetta 2 (macOS < 15) | Rosetta 2 (macOS 15+) | Native x86_64 |
|-----------------|------------------------|----------------------|---------------|
| AVX             | ❌ SIGILL              | ✅ Supported         | ✅            |
| AVX2            | ❌ SIGILL              | ✅ Supported         | ✅            |
| AVX-512         | ❌ SIGILL              | ❌ SIGILL            | ✅ (modern CPUs) |

- A binary probing for AVX-512 (present on any real gaming CPU since Skylake-X / Zen 4) can detect translation or crash.
- **Residual SIGILL on some AVX2 binaries persists** (e.g., Stockfish #5707).
- CrossOver's `bin/wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1` by default (advertises AVX/AVX2 via CPUID).

### 3. Memory Ordering & Timing Side Channels

- Apple Silicon runs in **TSO (Total Store Order)** mode when executing translated code.
- Instruction timing differs due to translation overhead.
- **No evidence ACE uses these for Endfield.**

---

## Wine Environment Fingerprints

### Exported Symbols (Primary Fingerprint)

Real Windows never exports these; their presence in `ntdll.dll`/`kernel32.dll` betrays Wine:

| DLL | Telltale Exports |
|-----|------------------|
| `ntdll.dll` | `wine_get_version`, `wine_get_build_id`, `wine_get_host_version`, `wine_server_call`, `wine_nt_to_unix_file_name`, `wine_server_fd_to_handle`, `__wine_enter_vm86`, `__wine_set_signal_handler` |
| `kernel32.dll` | `wine_get_unix_file_name`, `wine_get_dos_file_name`, `__wine_dll_register_16`, `__wine_dll_unregister_16`, `__wine_kernel_init` |
| Legacy (Win9x/ME) | `RegisterServiceProcess`, `OpenVxDHandle` |

### Registry & Filesystem Artifacts

| Artifact | Description |
|----------|-------------|
| `HKCU\Software\Wine` | Wine configuration root; exists in every prefix |
| `Z:` drive | Default mapping to Unix root (`/`); visible to Windows apps |
| `wine_get_version` | Callable via `GetProcAddress`; returns Wine version string |

> **Critical context:** dw-proton **does not hide Wine exports** for Endfield on Linux. On Linux, ACE tolerates Wine's fingerprints. Export hiding is **not proven necessary** for Endfield; it's a cheap thing to try, not a known requirement.

---

## OS Version Spoofing

ACE reads Windows version via `RtlGetVersion` / `RtlGetNtVersionNumbers`, which consult:

```text
HKLM\Software\Microsoft\Windows NT\CurrentVersion
  → CurrentMajorVersionNumber
  → CurrentMinorVersionNumber
  → CurrentVersion
  → CurrentBuild / CurrentBuildNumber
  → ProductName
  → CSDVersion
```bash

**Wine built-in tables:**
- Windows 10: `10.0` build `19045`
- Windows 11: `10.0` build `22000`

### Free Spoof (No Rebuild)

```bash

# Inside the bottle, via winecfg or reg:

winecfg  # GUI → Windows Version → Windows 11

# Or via registry:

wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v ProductName /t REG_SZ /d "Windows 11 Pro" /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentBuild /t REG_SZ /d "22631" /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentBuildNumber /t REG_SZ /d "22631" /f
```text

The FineWine bottle (`Arknights Endfield`) is created with **Windows 11 64-bit** as the base, so `ProductName` is already spoofed.

---

## The int3 Dispatcher Spoof (KiUser*Dispatcher)

**This is the single most Endfield-specific and architecture-fragile fix.**

### Mechanism

ACE's TenProtect "tpshell" protector (`EndfieldBase.dll`) resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to:
1. Hook them for anti-debug/control-flow obfuscation
2. Probe the environment (Wine's dispatchers differ from Windows in address and prologue bytes)

The patch intercepts `GetProcAddress` for these two symbols and returns a **naked `int3` (`0xCC`) stub** instead of the real dispatcher address. The protector's SEH handler expects to catch `int3` breakpoints, so initialization proceeds.

### Source Location

`dlls/kernel32/module.c` — in `get_proc_address()`:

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

static void __attribute__((naked)) int3_stub(void)
{ asm("int3\n\tint3\n\tint3\n\tint3\n\t"); }

# endif

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

### Architecture Guard

`#ifdef __x86_64__` — **only compiles into an x86_64 Wine build.**

| Build Type | int3 Hack Present? |
|------------|-------------------|
| x86_64 Wine under Rosetta 2 (current FineWine) | ✅ Yes |
| Native arm64 Wine (CrossOver 27+ direction) | ❌ Compiles out entirely |
| arm64EC / FEX | ❌ Would need ARM equivalent (`brk #0`) written from scratch |

> **Strategic risk:** CrossOver is moving to native arm64 (dropping Rosetta ahead of macOS 28 ~2027). The int3 hack **will not exist** in that build. See [Risks & Unknowns](../project-information/08-risks-unknowns-open-questions.md#risk-2).

### Process Name Gate

The hack activates only for processes named:
- `Endfield.exe` (main game)
- `EM-Win64-Shipping.exe` (alternate game binary name observed in process tree)

Force-enable via environment variable:
```bash
PROTON_ENABLE_INT3_HACK=1
```bash

---

## HideWineExports Patch

### What It Does

The `ntdll-Hide_Wine_Exports` patch (from wine-staging, bundled in Proton) filters telltale exports out of `LdrGetProcedureAddress`.

**Gate:** Registry value `HKCU\Software\Wine\HideWineExports` (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>\HideWineExports`). True values: `y`, `Y`, `t`, `T`, `1`.

### Current Implementation (wine-staging)

```c
// Helper-based, not inline triple-comparison
if (proc && !is_hidden_export(proc))
    return proc;
```bash

### Status in FineWine

- **Not applied by default.** CrossOver's Wine tree may or may not carry this patch; unverified.
- **Not proven necessary.** dw-proton doesn't use it for Endfield on Linux.
- **Cheap to try** (roadmap milestone 2): set the registry value and retest.

```bash

# Enable for the bottle:

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app:

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```text

---

## Process Name Gating & Environment Overrides

### The `needs_int3_hack()` Gate

As shown above, the int3 spoof is gated by:
1. **Process image name** matches `Endfield.exe` OR `EM-Win64-Shipping.exe` (case-insensitive, basename only)
2. **Environment variable** `PROTON_ENABLE_INT3_HACK=1` forces it on

### Second Timing HACK (VersionService.exe)

dw-proton also carries a **second process-gated timing hack** in `misc-dw/0010`:

```c
// kernelbase: delay return for VersionService.exe
// Another process-gated timing workaround alongside the int3 gate
```text

Worth watching if ACE stalls under CrossOver.

---

## Historical: Wintrust Signature Bypass

### What It Was

A patch (`0003-dna/0018` → renamed to `0002-misc/0008` in commit `b816be489`) that added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`. In `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned.

### Status

| Aspect | Status |
|--------|--------|
| **Only detection-evasion patch** dw-proton ever carried | ✅ Confirmed |
| **Removed from tree** | ✅ Verified absent in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches) |
| **macOS-relevant?** | ❌ No — targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv` |
| **Analogous macOS need?** | No evidence ACE performs this check on macOS |

---

## What ACE Actually Checks vs. Speculation

### Confirmed (Primary Sources)

| Check | Evidence | Status |
|-------|----------|--------|
| `GetProcAddress("KiUserApcDispatcher")` / `KiUserCallbackDispatcher` | dw-pro

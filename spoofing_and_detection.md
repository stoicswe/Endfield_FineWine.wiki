# Spoofing and Detection

> **Engineering Reference** — How Endfield's anti-cheat and protector are fooled into accepting a
> CrossOver Wine environment on Apple Silicon.

---

## 1. Introduction

Arknights: Endfield uses two layers of protection that must be satisfied before the game will run:

1. **VMProtect / TenProtect ("tpshell")** — an anti-tamper protector embedded in `EndfieldBase.dll`.
2. **ACE (Anti-Cheat Expert)** — Tencent's kernel-mode anti-cheat, consisting of `ACE-BASE.sys` and
   user-mode components.

Both systems actively probe their execution environment for signs of virtualization, Wine, and
debuggers. Running the game on macOS through CrossOver means running x86_64 Wine under Rosetta 2,
which introduces additional fingerprint surface. This document describes every spoofing and
detection-evasion technique the project employs to make the game believe it is running on a
legitimate Windows host.

**Bottom line:** the game reaches the login screen because we spoof the Windows version, hide
Wine's exported symbols, short-circuit the protector's dispatcher hook, emulate missing kernel
functions, and work around Rosetta 2's exception-delivery bugs. Each technique is described below
with its purpose, mechanism, and practical application.

---

## 2. Detection Surfaces (What We Are Hiding From)

### 2.1 Rosetta 2 Fingerprint Surface

x86_64 Wine runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID vendor
`GenuineIntel`, so a naive vendor check passes, but there are concrete tellss:

| Tell | How ACE *could* use it | Status |
|---|---|---|
| CPUID brand string contains `VirtualApple` | Single strongest Rosetta tell | Not observed in ACE |
| AVX-512 unsupported (SIGILL) | Binary probing for AVX can detect translation | Confirmed, but ACE not known to use it |
| Memory-ordering / instruction-timing side channels | Theoretically usable | No evidence ACE uses them |

> **Practical relevance:** Rosetta adds a modest fingerprint surface, but it is **not** why the
> game fails to launch today. The actual blocker was the protector's exception loop (see §3.6).

### 2.2 Wine Environment Fingerprints

Real Windows never exports certain symbols; their presence betrays Wine. The telltale exports
include:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME only)
```text

Additionally, the mere existence of the `HKCU\Software\Wine` registry key and the `Z:` drive
mapping the Unix root are environment tells.

### 2.3 Windows Version Checks

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion`.
Wine's built-in tables report Windows 10 (build 19045) or Windows 11 (build 22000). A game or
anti-cheat may compare the reported version and build against an expected value.

### 2.4 Anti-Debug Probes

The protector (`EndfieldBase.dll`) runs hundreds of `NtQueryInformationProcess` calls, focusing
on these classes:

| Class | Meaning | Hits |
|---|---|---|
| `0x07` | ProcessDebugPort (anti-debug) | 21 |
| `0x1a` | ProcessWow64Information (arch/env detection) | 71 |
| `0x22` | ProcessExecuteFlags (DEP state) | 137 |
| `0x0c` | Debug/priority-related | 350 |

---

## 3. Spoofing Techniques

### 3.1 Windows Version Spoofing

**Purpose:** Make ACE read a plausible Windows build instead of Wine's default.

**Mechanism:** `RtlGetVersion` reads the registry values `CurrentMajorVersionNumber`,
`CurrentMinorVersionNumber`, `CurrentVersion`, `CurrentBuild`, `CurrentBuildNumber`,
`ProductName`, and `CSDVersion` from `HKLM\Software\Microsoft\Windows NT\CurrentVersion`
(mirrored under `Wow6432Node`). Setting the bottle's Windows version in winecfg writes these
values.

**Practical application — no rebuild required:**

```bash

# Via CrossOver GUI: right-click the bottle → Configuration → Windows Version → Windows 11

# Or via the registry (inside the bottle):

wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentMajorVersionNumber /d 10 /t REG_DWORD /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentMinorVersionNumber /d 0 /t REG_DWORD /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentBuild /d 22000 /t REG_SZ /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v ProductName /d "Windows 11" /t REG_SZ /f
```text

The `create-bottle.sh` script already sets the bottle to **Windows 11 64-bit**.

### 3.2 Hiding Wine Exports (`HideWineExports`)

**Purpose:** Filter the telltale Wine exports out of `LdrGetProcedureAddress` so that
applications resolving those symbols receive an error instead of a Wine address.

**Mechanism:** This is a wine-staging patch (`ntdll-Hide_Wine_Exports`) that is bundled in Proton.
It is gated by a registry value:

- **Key:** `HKCU\Software\Wine` value `HideWineExports`
- **Per-app:** `HKCU\Software\Wine\AppDefaults\<app.exe>`
- **True values:** `y`, `Y`, `t`, `T`, `1` (checked via `IS_OPTION_TRUE`)

> ⚠️ **Note:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates
> the telltale exports. Whether CrossOver's Wine carries this patch and whether it is on by default
> is unverified. It is a cheap thing to try, not a known requirement.

**Practical application — no rebuild required:**

```bash

# Inside the bottle, via wine reg:

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app:

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```javascript

### 3.3 int3 Dispatcher Spoof (tpshell Workaround)

**Purpose:** Defeat the protector's hook on `KiUserApcDispatcher` and `KiUserCallbackDispatcher`.
These two ntdll dispatcher entry points are resolved via `GetProcAddress` by the tpshell
(`EndfieldBase.dll`) to install hooks and probe the environment. Returning a controlled breakpoint
stub short-circuits that computation.

**Mechanism:** In `dlls/kernel32/module.c`, the `get_proc_address()` function is patched to return
a naked `int3` (`0xCC`) stub when the calling process is `Endfield.exe` (or `EM-Win64-Shipping.exe`)
and the requested function is one of the two dispatcher names. The stub is defined as:

```c
static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }
```javascript

The gate function `needs_int3_hack()` matches the process image name and also honours an environment
override `PROTON_ENABLE_INT3_HACK=1`.

>

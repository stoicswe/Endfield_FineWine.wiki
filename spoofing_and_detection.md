# Spoofing & Detection — Engineering Reference

> **Part of the Endfield_FineWine Engineering Reference** — This document details the environment detection surfaces that Arknights: Endfield and its ACE anti-cheat use to identify Wine/CrossOver/Rosetta 2, and the spoofing/mitigation techniques implemented in this project.

---

## Table of Contents

1. [Overview](#overview)
2. [Detection Layers](#detection-layers)
3. [Rosetta 2 Detection Surface](#rosetta-2-detection-surface)
4. [Wine Environment Fingerprints](#wine-environment-fingerprints)
5. [OS Version & Build Spoofing](#os-version--build-spoofing)
6. [Anti-Cheat Kernel Detection](#anti-cheat-kernel-detection)
7. [Protector (VMProtect/TenProtect) Detection](#protector-vmprotecttenprotect-detection)
8. [Implemented Spoofing Mitigations](#implemented-spoofing-mitigations)
9. [Detection Vectors Not Yet Addressed](#detection-vectors-not-yet-addressed)
10. [Testing & Verification](#testing--verification)

---

## Overview

Arknights: Endfield employs multiple independent detection layers to identify whether it is running in a genuine Windows environment or under a compatibility layer (Wine/CrossOver/Proton) on macOS. The anti-cheat system (ACE — Anti-Cheat Expert, a rebrand of TenProtect) operates at both user-mode and kernel-mode levels, while the game's VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) performs its own anti-tamper and environment checks before ACE even loads.

**The detection stack (in execution order):**

```bash
┌─────────────────────────────────────────────────────────────────┐
│ 1. VMProtect/TenProtect (EndfieldBase.dll) — Stage 1           │
│    • Anti-debug probes (NtQueryInformationProcess)             │
│    • Exception-based control flow obfuscation                  │
│    • Rosetta 2 instruction translation faults                  │
├─────────────────────────────────────────────────────────────────┤
│ 2. ACE User-Mode (ACE-Base64.dll, ACE-Service64.exe) — Stage 2 │
│    • KiUser*Dispatcher hooking detection                       │
│    • Wine export enumeration (wine_get_version, etc.)          │
│    • Timing sensitivity (NtDelayExecution precision)           │
├─────────────────────────────────────────────────────────────────┤
│ 3. ACE Kernel Driver (ACE-BASE.sys / ACE-CORE*.sys) — Stage 3  │
│    • ntoskrnl.exe export validation                            │
│    • Kernel memory/image integrity checks                      │
│    • CPUID/hypervisor bit inspection                           │
│    • DriverEntry return address validation                     │
└─────────────────────────────────────────────────────────────────┘
```text

Each layer must be satisfied for the game to launch and remain running. The FineWine patches address all three stages.

---

## Detection Layers

### Layer 1: VMProtect/TenProtect Protector (`EndfieldBase.dll`)

**What it checks:**
- `NtQueryInformationProcess` with classes:
  - `ProcessDebugPort` (0x07) — anti-debug
  - `ProcessWow64Information` (0x1A) — architecture/env detection
  - `ProcessExecuteFlags` (0x22) — DEP state
  - `ProcessCookie` / image info (0x24/0x25)
- Exception-based obfuscation: deliberately triggers `EXCEPTION_ACCESS_VIOLATION` (execute faults) and drives control flow through SEH handlers
- Multi-byte NOP (`0F 1F`) instruction streams — Rosetta 2 faults on these

**Failure signature (macOS CrossOver, pre-fix):**
```text
EXCEPTION_ILLEGAL_INSTRUCTION (c000001d) on 0F 1F NOP
  → SEH handler at EndfieldBase.dll+0x4b02d0
  → Jumps to unmapped 0x6CD268
  → EXCEPTION_ACCESS_VIOLATION (c0000005, info[0]=8)
  → Collided unwind loop (273 iterations)
  → Stack overflow → process relaunch
```text

**Fix:** Rosetta 2 signal handler patches in `ntdll.so` (see [Implemented Spoofing Mitigations](#implemented-spoofing-mitigations)).

---

### Layer 2: ACE User-Mode

**What it checks:**

| Check | Mechanism | FineWine Mitigation |
|-------|-----------|---------------------|
| **KiUser*Dispatcher hooks** | `GetProcAddress("KiUserApcDispatcher")`, `GetProcAddress("KiUserCallbackDispatcher")` | `kernel32.dll` int3 stub spoof |
| **Wine exports** | `wine_get_version`, `wine_get_build_id`, `wine_server_call`, etc. | `HideWineExports` registry + runtime patch |
| **Timing sensitivity** | `NtDelayExecution` relative waits | QPC busy-wait reimplementation |
| **Process environment** | `HKCU\Software\Wine`, `Z:` drive, `winecfg` version | Per-bottle spoofing (winecfg → Windows 11) |

**Key insight from dw-proton:** On Linux, ACE *tolerates* Wine's telltale exports — the only detection-evasion patch dw-proton ever carried was a `wintrust` signature-check bypass for `winex11.drv`/`winewayland.drv`, which was **removed** and is **macOS-irrelevant** (CrossOver uses `winemac.drv`). Export hiding is a *try-it* lever, not a proven requirement.

---

### Layer 3: ACE Kernel Driver (`ACE-BASE.sys` / `ACE-CORE*.sys`)

**What it checks:**

| Check | Mechanism | FineWine Mitigation |
|-------|-----------|---------------------|
| **ntoskrnl.exe exports** | `PsGetProcessImageFileName`, `KeAcquireGuardedMutex`, `MmGetVirtualForPhysical`, etc. | 17 em-backports in `ntoskrnl.exe` |
| **Kernel image integrity** | Signature-scan `MmGetVirtualForPhysical`, parse `ntoskrnl.exe` headers, read `KeServiceDescriptorTableShadow`, verify IDT `KiPageFault` | `DriverInit` return address spoof (bits 48-63) |
| **Process list** | Scans for `lsass.exe` | `lsass.exe` stub started from `wineboot` |
| **Kernel callbacks** | `PsSetCreateProcessNotifyRoutineEx`, `PsSetCreateThreadNotifyRoutine`, `PsSetLoadImageNotifyRoutineEx` | Real callback implementations + cross-process routing |
| **Control device** | `IoCreateDeviceSecure` → `\\Device\\df91a73d…` + symlink `\\??\\ef8d11ed…` | Functional in Wine (IRP path works) |
| **MDL/section views** | `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnmapLockedPages` | Full MDL implementation + section view pinning |

**The ACE-CORE regression (Oct 2026):** The game switched from `ACE-BASE.sys` to a hardened `ACE-CORE<version>.sys` driver that performs kernel-image integrity checks at `DriverEntry`. The `KeBugCheckEx 0x65636157` ("Wace") was fixed by spoofing the `DriverInit` return address to appear as a kernel address. A later `KeBugCheckEx 0x65636154` ("Tace") is a timed notify-routine handshake timeout — cosmetic, gameplay unaffected.

---

## Rosetta 2 Detection Surface

Apple's Rosetta 2 (x86_64 → ARM64 translation) exposes several fingerprints that anti-cheat can detect:

### 1. CPUID Brand String (`VirtualApple`)

```c
// CPUID leaves 0x80000002–0x80000004
// Returns: "VirtualApple @ 2.50GHz"
```text

**Strongest Rosetta tell.** An x86 process can self-detect this via CPUID. No mitigation implemented — the int3 hack and em-backports work *despite* this fingerprint.

### 2. AVX/AVX2/AVX-512 Support

| Instruction Set | Rosetta 2 (macOS 15+) | Real Hardware |
|-----------------|----------------------|---------------|
| AVX | ✅ Supported | ✅ |
| AVX2 | ✅ Supported | ✅ |
| AVX-512 | ❌ SIGILL | ✅ (modern CPUs) |

**Mitigation:** CrossOver's `bin/wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1` by default. No further action needed for AVX/AVX2.

### 3. Memory Ordering & Timing Side Channels

- Apple TSO mode vs. x86 TSO
- Instruction timing differences under translation
- **No evidence ACE uses these** — theoretical only.

### 4. `sysctl.proc_translated == 1`

- macOS syscall, **not reachable** by Windows x86 code under Wine
- Matters to CrossOver tooling, not to ACE

---

## Wine Environment Fingerprints

### Primary Fingerprints (Exported Symbols)

Real Windows never exports these; their presence betrays Wine:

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

// Legacy (Win9x/ME-only, never on NT+)
RegisterServiceProcess
OpenVxDHandle
```text

### The `HideWineExports` Patch

**Mechanism:** Filters telltale exports out of `LdrGetProcedureAddress`.

```c
// Registry gate: HKCU\Software\Wine\HideWineExports = "Y"
// Per-app: HKCU\Software\Wine\AppDefaults\Endfield.exe\HideWineExports = "Y"
// True values: y, Y, t, T, 1 (via IS_OPTION_TRUE)
```text

**Current wine-staging implementation:** Uses helper `is_hidden_export(proc)` rather than inline triple-comparison.

**Status in FineWine:** Available as prefix setting "Hide Wine from programs" (off by default). Not proven necessary for Endfield (dw-proton doesn't use it), but cheap to enable.

### Secondary Fingerprints

| Fingerprint | Description | Mitigation |
|-------------|-------------|------------|
| `HKCU\Software\Wine` registry key | Wine configuration store | Not hidden by export patch |
| `Z:` drive mapping | Maps Unix root (`/`) to `Z:\` | Per-bottle `dosdevices` control |
| `winecfg` Windows version | Default: Windows 7 | Set to Windows 11 (build 22000) via winecfg |

---

## OS Version & Build Spoofing

ACE reads OS version via `RtlGetVersion` / `RtlGetNtVersionNumbers`, which source from:

```text
HKLM\Software\Microsoft\Windows NT\CurrentVersion
  (mirrored under Wow6432Node)
```text

**Key values:**
- `CurrentMajorVersionNumber`
- `CurrentMinorVersionNumber`
- `CurrentVersion`
- `CurrentBuild`
- `CurrentBuildNumber`
- `ProductName`
- `CSDVersion`

**Wine built-in tables:**
- `WIN10` = 10.0 build 19045
- `WIN11` = 10.0 build 22000
- `RtlGetNtVersionNumbers` applies `(0xF0000000 | dwBuildNumber)`

**FineWine configuration:** Bottle set to **Windows 11 Pro** (build 22000) via `winecfg`. This is applied per-bottle in `cxbottle.conf` and registry.

**Open question:** Which exact build ACE minimally accepts — is 19045 enough, or does it require a specific 22H2/Win11 build + matching `ProductName`?

---

## Anti-Cheat Kernel Detection

### ACE-BASE.sys (Original Driver)

- Installs as `\\Device\\ACE-BASE`
- Communicates with user-mode via named pipe `\\.\pipe\48f6…`
- Expects standard NT kernel exports (see em-backports list)
- Performs timing checks via `NtDelayExecution`

### ACE-CORE*.sys (Hardened Driver, Oct 2026+)

**New behaviors:**
1. **DriverInit return address validation** — Checks bits 48-63 are set (kernel space). Wine's user-space return address fails.
  - **Fix:** `dwproton/0004` ORs `0xFFFF800000000000` into return address on stack before `DriverInit` call.

2. **`lsass.exe` process scan** — Fails `DriverInit` if `lsass.exe` not found.
  - **Fix:** `macos/0007` adds `lsass.exe` stub started from `wineboot`.

3. **Kernel image integrity checks** (Neac-generation):
  - Signature-scan `MmGetVirtualForPhysical` against real Windows prologue
  - Parse `ntoskrnl.exe` headers (`RtlImageNtHeader`)
  - Read `KeServiceDescriptorTableShadow+0x10` (SSDT size)
  - Read IDT entry `0xE` (`KiPageFault`) and verify bytes
  - IPI-broadcast cross-processor memory scans via `KeIpiGenericCall`

4. **Notify routine handshake** — Registers process/thread/image callbacks, spawns worker thread waiting 1s on auto-reset event. Wine's callbacks are stubs → timeout → `KeBugCheckEx 0x65636154` ("Tace").
  - **Status:** Cosmetic — user-mode ACE keeps game playable. Kernel component not running.

---

## Protector (VMProtect/TenProtect) Detection

The `EndfieldBase.dll` protector (tpshell) uses **exception-based obfuscation**:

1. Deliberately triggers execute faults (`EXCEPTION_ACCESS_VIOLATION`, `info[0]=8`)
2. Drives control flow through SEH/VEH handlers
3. Computes branch targets from dispatcher addresses/prologue bytes

**macOS-specific failure:** Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION` on multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Wine's `handle_cet_nop` only handled `0F 1E` (CET RDSSP), not `0F 1F`.

**Root cause:** The protector's SEH handler reads the faulting dispatcher address, computes a recovery target, and jumps to `0x6CD268` — which is unmapped on Wine/macOS but valid on Windows/Linux.

**Fix:** Two patches in `dlls/ntdll/unix/signal_x86_64.c`:
1. **NOP skip:** Decode `0F 1F` length (modrm + optional SIB + displacement) and advance `RIP`
2. **Privileged instruction fix:** On `mov reg, cr3` (anti-VM probe

# Spoofing and Detection

> **Section:** Engineering Reference · **Project:** FineWine · **Status:** Reference documentation
>
> This page documents the detection surfaces that Arknights: Endfield's ACE anti-cheat (and its TenProtect/tpshell protector) can use to identify Wine running under Rosetta 2 on Apple Silicon, and the spoofing techniques FineWine uses—or that you can try—to reduce them. It synthesizes the research notes in [`project-information/07-rosetta-and-windows-spoofing.md`](../project-information/07-rosetta-and-windows-spoofing.md) and [`project-information/01-ace-anticheat-and-endfield.md`](../project-information/01-ace-anticheat-and-endfield.md).

---

## Contents

- [Overview](#overview)
- [Layer A — Rosetta 2 Detection Surface](#layer-a---rosetta-2-detection-surface)
- [Layer B — Wine Fingerprints & OS Spoofing](#layer-b---wine-fingerprints--os-spoofing)
- [ACE Detection Mechanisms](#ace-detection-mechanisms)
- [Practical Spoofs to Try (No Rebuild)](#practical-spoofs-to-try-no-rebuild)
- [What FineWine Does Automatically](#what-finewine-does-automatically)
- [Troubleshooting Detection Failures](#troubleshooting-detection-failures)
- [Related Documentation](#related-documentation)

---

## Overview

FineWine runs Windows games on Apple Silicon through one of two paths:

| Path | Translation | Detection surface |
|------|-------------|-------------------|
| **FineWine Patcher** (CrossOver 26.3) | x86_64 Wine under Rosetta 2 | Rosetta 2 fingerprints + Wine environment fingerprints |
| **FineWine (standalone)** | ARM64 Wine + FEX for x64 code | FEX/Wine environment fingerprints (no Rosetta) |

ACE (Anti-Cheat Expert, Tencent's rebrand of TenProtect/"tpshell") probes the environment at several layers before it decides whether to initialize its kernel driver. The project's working assumption—confirmed by the [milestone 1 capture](../project-information/10-milestone-1-results.md)—is that Endfield's first macOS blocker is a **protector exception-dispatch loop** in `EndfieldBase.dll`, not a categorical ACE force-quit. That means spoofing and detection-avoidance are **relevant but not sufficient by themselves**; the real fix is the patched Wine described in [technical.md](../technical.md).

> [!WARNING]
> Spoofing is compatibility work, not anti-cheat circumvention. FineWine does not disable ACE; it changes the Wine environment so ACE's own services can run. Running a game in an unsupported configuration may violate its Terms of Service. The risk is yours.

---

## Layer A — Rosetta 2 Detection Surface

When FineWine Patcher runs Endfield, the game's x86_64 code (including ACE's obfuscated user-mode module) is translated by Apple's Rosetta 2 from x86_64 to arm64. Rosetta reports a mostly-plausible Intel CPU, but there are concrete tells ACE *could* use:

| Tell | What it is | Reachable from Windows code? | Notes |
|------|------------|------------------------------|-------|
| **CPUID vendor string** | `GenuineIntel`, Family 6 | ✅ Yes | Passes a naive vendor check. |
| **CPUID brand string** | Contains `VirtualApple` (leaves `0x80000002`–`0x80000004`) | ✅ Yes | The single strongest Rosetta tell an x86 process can self-detect. |
| **AVX / AVX2** | Supported on macOS 15+ | ✅ Yes | Present on any real gaming CPU; absence would be suspicious. |
| **AVX-512** | **Not supported** under Rosetta 2 | ✅ Yes | A binary probing for AVX-512 can detect translation or crash. |
| `sysctl.proc_translated` | macOS syscall reporting translation | ❌ No | ACE's Windows-side code cannot reach this through Wine. It matters to CrossOver's own tooling, not to ACE. |
| Memory ordering / timing side channels | Apple TSO mode, instruction timing | ⚠️ Theoretical | No evidence ACE uses them. |

**Net assessment:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why Endfield fails to launch today. The actual blocker is earlier: Rosetta 2 faulting on a plain `0F 1F` NOP and mis-classifying `mov reg, cr3` as an invalid-opcode fault instead of a general-protection fault. Those are fixed by the [Rosetta signal patches](../project-information/12-stage1-protector-fault.md), not by spoofing.

---

## Layer B — Wine Fingerprints & OS Spoofing

This is the layer you can actually pull levers on *without a rebuild*. Real Windows never exports the following symbols; their presence betrays Wine:

### Wine-only exported symbols

```text
ntdll:
  wine_get_version, wine_get_build_id, wine_get_host_version,
  wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
  __wine_enter_vm86, __wine_set_signal_handler

kernel32:
  wine_get_unix_file_name, wine_get_dos_file_name,
  __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init

legacy (Win9x/ME-only; never on NT+):
  RegisterServiceProcess, OpenVxDHandle
```python

### The `HideWineExports` patch

`ntdll-Hide_Wine_Exports` (from wine-staging, carried by Proton) filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values are `y`, `Y`, `t`, `T`, `1`.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it is on by default, is unverified—check the bottle and the CrossOver Wine tree.
- **Important context:** dw-proton itself does **not** hide Wine exports for Endfield. On Linux, ACE tolerates the telltale exports. Export-hiding is therefore **not proven necessary**; it is a cheap thing to *try*, not a known requirement.

### Other environment tells

| Tell | Confidence | Notes |
|------|------------|-------|
| `HKCU\Software\Wine` registry key itself | Medium | Existence of the key is a Wine fingerprint. |
| `Z:` drive mapping the Unix root | Medium | Default Wine prefix behavior. |
| ACE enumerating these for Endfield | Unproven | No ACE disassembly confirms which checks fire. |

### OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. This is free to try (roadmap milestone 2). Open question: which exact build ACE minimally accepts—is 19045 enough, or does it want a specific 22H2 / Win11 build plus matching `ProductName`?

---

## ACE Detection Mechanisms

ACE's detection is not a single check. Based on the dw-proton research and the Neac-generation ACE reverse-engineering (xia0ji233, 2026-03-05), a modern ACE kernel driver's `DriverEntry` performs, in order:

1. **Signature-scan `MmGetVirtualForPhysical`** and compare it against the real-kernel prologue (`48 8B 04 D0 48 C1 E0 19 48 BA`)—an anti-hook / anti-emulator check.
2. `MmGetSystemRoutineAddress` to resolve a list of kernel APIs.
3. **Get the ntoskrnl image base and parse it** (walk the module list, `RtlImageNtHeader`).
4. **Read `KeServiceDescriptorTableShadow+0x10`** (the SSDT size field).
5. **Read IDT entry `0xE`** (`KiPageFault`) and verify its bytes.
6. Read assorted kernel flags, logging anomalies.
7. Register object/process/thread/load-image callbacks and a minifilter port; spawn threads that do IPI-broadcast cross-processor memory scans.

Wine's `ntoskrnl.exe` is a Wine-built PE: its `MmGetVirtualForPhysical` does **not** contain the real Windows prologue, it does **not** expose `KeServiceDescriptorTableShadow`/an IDT the way the checks expect, and a parse/pattern-scan of its headers will not match. Any of those is a plausible trigger for a deliberate `KeBugCheck`.

### The int3 dispatcher spoof (stage 2)

The dw-proton patch that makes Endfield launch on Linux carries the comment `/* workaround for tpshell */` (removed from current code). In `dlls/kernel32/module.c`, `get_proc_address()` returns a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` when the process name matches `Endfield.exe` or `EM-Win64-Shipping.exe`, or when `PROTON_ENABLE_INT3_HACK=1`.

- ACE resolves these two ntdll dispatcher entry points to install hooks / probe the environment; the int3 stub defuses that.
- Guarded by `#ifdef __x86_64__`—it only compiles into an **x86_64** Wine build (i.e. the Rosetta-translated build used by FineWine Patcher).
- This is the most arch-fragile patch; a native arm64 port would need an ARM equivalent written from scratch.

---

## Practical Spoofs to Try (No Rebuild)

These are the "free levers" from roadmap milestone 2. Try them in order and compare the failure signature to the milestone-1 baseline.

### 1. Set the Windows version in winecfg

```bash

# Inside the patched CrossOver bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg

# GUI → Windows Version → Windows 10 (or Windows 11)

```bash

This writes `CurrentVersion`, `CurrentBuild`, `CurrentBuildNumber`, `ProductName`, and `CSDVersion` under `HKLM\Software\Microsoft\Windows NT\CurrentVersion`.

### 2. Hide Wine exports

```bash

# Global for the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Per-app (Endfield only)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```bash

### 3. Retest and compare

Launch Endfield through the patched CrossOver and capture the failure signature:

```bash
CX_LOG="$HOME/endfield-spoof-test/cxlog.txt" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+module,+ntoskrnl,+loaddll" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```json

**Decision matrix:**

| Result | Interpretation |
|--------|----------------|
| ACE gets further than before | Blocker is environment detection; spoofs help. |
| Aborts identically | Blocker is the kernel-API surface; you need the [dw-proton port patches](../project-information/02-dwproton-ace-patches.md). |
| Categorical force-quit with no abort | Likely fatal; see risk #1 in [08-risks](../project-information/08-risks-unknowns-open-questions.md). |

---

## What FineWine Does Automatically

FineWine applies several spoofing-related settings by default where they are known to help:

| Setting | What it does | Source |
|---------|--------------|--------|
| **Windows version spoof** | Bottle reports `Windows 11 Pro` | Patcher / bottle creation |
| **AVX advertisement** | `ROSETTA_ADVERTISE_AVX=1` exported by CrossOver's `wine` wrapper | CrossOver 26.3 |
| **MSync** | Mach-semaphore sync (performance, not detection) | Enabled by default in bottle creation |
| **GPU identity** | Optional "Report an NVIDIA GPU" prefix setting | FineWine app / `FINEWINE_GPU_*` variables |
| **Hide Wine exports** | Not enabled by default | Available as a prefix toggle |

FineWine does **not** attempt to hide the `Z:` drive, the `HKCU\Software\Wine` key, or the Rosetta `VirtualApple` brand string, because there is no evidence ACE checks those for Endfield on macOS.

---

## Troubleshooting Detection Failures

### Symptom: ACE "driver error 13"

This was the historical symptom of Rosetta mis-classifying `mov rbx, cr3` as `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`. It is fixed by the Rosetta signal patch (bug 2 in the technical architecture). If you still see it:

1. Confirm you are launching the **patched** app, not stock CrossOver.
2. Verify the patched `ntdll.so` and `kernel32.dll` are in place (`swap-into-crossover.sh`

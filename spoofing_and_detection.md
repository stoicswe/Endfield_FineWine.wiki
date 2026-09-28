# Spoofing & Detection — Engineering Reference

> **Part of the Endfield_FineWine Engineering Reference.** This document consolidates the detection surfaces, spoofing mechanisms, and evasion strategies relevant to running Arknights: Endfield under CrossOver Wine on Apple Silicon. For the implementation roadmap, see [09-implementation-roadmap.md](09-implementation-roadmap.md); for the working solution summary, see [13-working-solution.md](13-working-solution.md).

---

## Table of Contents

1. [Overview](#overview)
2. [Layer A — Rosetta 2 Detection Surface](#layer-a--rosetta-2-detection-surface)
3. [Layer B — Wine Fingerprints & Environment Tells](#layer-b--wine-fingerprints--environment-tells)
4. [Layer C — OS Version & Build Spoofing](#layer-c--os-version--build-spoofing)
5. [The `HideWineExports` Patch](#the-hidewineexports-patch)
6. [Kernel-Side: `wine-ntoskrnl` Companion](#kernel-side-wine-ntoskrnl-companion)
7. [Cheap Spoofs to Try (No Rebuild)](#cheap-spoofs-to-try-no-rebuild)
8. [Verification & Testing](#verification--testing)
9. [Primary Sources](#primary-sources)

---

## Overview

Anti-cheat systems like **ACE (Anti-Cheat Expert)** employ multi-layered environment detection to identify Wine/Proton/CrossOver. For Arknights: Endfield on macOS, the detection surface splits into three distinct layers:

| Layer | What It Detects | Mitigation Difficulty | Status |
|-------|-----------------|----------------------|--------|
| **A** | Rosetta 2 translation artifacts (CPUID, instruction faults, timing) | Hard (requires Wine/OS changes) | Partially mitigated by signal fixes |
| **B** | Wine-specific exports, registry keys, filesystem layout (`Z:` drive) | Easy (registry/config) | `HideWineExports` patch available |
| **C** | Windows version/build mismatch | Trivial (winecfg/registry) | Free to configure |

> **Critical distinction:** Layer A is a **hardware/translation artifact** — ACE's Windows-side code can only reach it via CPUID/instruction behavior. Layer B and C are **Wine-environment artifacts** fully controllable from user space. Do not conflate them.

---

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE *could* use:

### 1. CPUID Brand String Contains `VirtualApple`

- **Leaves:** `0x80000002`–`0x80000004`
- **Value:** `"VirtualApple @ 2.50GHz"` (via `machdep.cpu.brand_string`)
- **Confidence:** High — single strongest Rosetta tell an x86 process can self-detect
- **Verifier caution:** Much primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and `/proc/cpuinfo` — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves** only.

### 2. AVX / AVX2 / AVX-512 Support

| Instruction Set | Rosetta 2 Support | Detection Vector |
|-----------------|-------------------|------------------|
| AVX | ✅ macOS 15+ | Probe via `cpuid` / `xgetbv` |
| AVX2 | ✅ macOS 15+ | Probe via `cpuid` |
| AVX-512 | ❌ **Unsupported** | SIGILL on execution |

- **macOS 15 (Sequoia)** added AVX and AVX2 support — but **AVX-512 remains unsupported**, and residual SIGILL on some AVX2 binaries persists (Stockfish #5707).
- A binary probing for AVX-512 (present on any real gaming CPU since Ice Lake) can detect translation or crash.
- **Confidence:** High — confirmed with AVX-512 caveat.

### 3. Memory Ordering & Timing Side Channels

- Apple TSO mode and instruction-timing side channels are theoretically usable.
- **No evidence ACE uses them** for Endfield.
- **Confidence:** Low — speculative.

### Net Assessment

Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today. The actual launch blocker was the **VMProtect/TenProtect exception-handling loop** (fixed by the two Rosetta signal-handling patches in `signal_x86_64.c` — see [13-working-solution.md](13-working-solution.md#the-two-novel-discoveries-the-parts-nobody-had-solved)).

---

## Layer B — Wine Fingerprints & Environment Tells

These are the "free levers" — configurable without rebuilding Wine.

### Wine-Only Exported Symbols (Primary Fingerprint)

Real Windows never exports these; their presence betrays Wine. **Confirmed against hexacorn research.**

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

// Legacy Win9x/ME-only (never on NT+)
RegisterServiceProcess
OpenVxDHandle
```html

### The `HideWineExports` Patch (wine-staging → Proton)

`ntdll-Hide_Wine_Exports` filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** Registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`)
- **True values:** `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`)
- **Implementation:** Current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), **not** the inline triple-comparison quoted in older research. Behavior identical.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check the bottle and the CrossOver Wine tree.
- **Important context:** dw-proton itself does **not** hide Wine exports for Endfield ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)) — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try* (milestone 2), not a known requirement.

### Other Environment Tells (Not Covered by Export-Hiding)

| Tell | Description | Confidence |
|------|-------------|------------|
| `HKCU\Software\Wine` registry key | Root Wine config key | Medium |
| `Z:` drive mapping unix root | Default Wine prefix behavior | Medium |
| `wine_get_*` exports (if not hidden) | Direct API probes | High |

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

---

## Layer C — OS Version / Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```c
// Values read (dlls/ntdll/version.c)
CurrentMajorVersionNumber
CurrentMinorVersionNumber
CurrentVersion
CurrentBuild
CurrentBuildNumber
ProductName
CSDVersion

// Wine built-in tables:
WIN10 = 10.0 build 19045   (21H2/22H2)
WIN11 = 10.0 build 22000   (21H2+)
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2).

**Open question:** Which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

---

## The `HideWineExports` Patch

### Patch Details

- **Source:** wine-staging `patches/ntdll-Hide_Wine_Exports/`
- **File modified:** `dlls/ntdll/loader.c` (export filtering in `LdrGetProcedureAddress`)
- **Registry key:** `HKCU\Software\Wine\HideWineExports` (global) or `HKCU\Software\Wine\AppDefaults\<exe>\HideWineExports` (per-app)
- **Activation:** Any of `y`, `Y`, `t`, `T`, `1`

### Enabling It (No Rebuild Required)

```bash

# Global (affects all apps in the bottle)

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Per-app (Endfield.exe only)

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# Also for the shipping executable name ACE checks

wine reg add "HKCU\Software\Wine\AppDefaults\EM-Win64-Shipping.exe" /v HideWineExports /d Y /f
```bash

### Verification

```bash

# Check if exports are hidden

wine reg query "HKCU\Software\Wine" /v HideWineExports

# Test from inside the bottle

wine cmd /c "echo %HideWineExports%"
```text

---

## Kernel-Side: `wine-ntoskrnl` Companion Project

`Etaash-mathamsetty/wine-ntoskrnl` — the basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation anti-cheats need:

### Implemented Exports

```c
// Synchronization barriers
InitializeSynchronizationBarrier
EnterSynchronizationBarrier
DeleteSynchronizationBarrier

// Inter-processor interrupts
KeIpiGenericCall

// Memory management
MmMapLockedPagesSpecifyCache
```javascript

### Instruction/Flag Emulation

- x86 instruction/flag emulation
- **`INT` instruction (`int 0x80`) is emulated and ignored** as an anti-VM check
- **Verifier correction:** README implemented flags **PF/SF/OF** but **AF was still a TODO** — the research's "PF/SF/OF/AF" overstates by listing AF as done. These are TODO/"needs tests" notes, not a guarantee the barrier functions are fully functional.

### Status

- Got "some XignCode3 games working"
- Project marked **dead / being upstreamed**
- dw-proton's em-backports (17 functions) are a **subset** of this — see [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md#patch-family-1--em-backports-ntoskrexe-implementations)

---

## Cheap Spoofs to Try with NO Rebuild (Roadmap Milestone 2)

```bash

# 1. Set Windows version to Windows 10 or 11 (writes CurrentVersion keys)

winecfg  # GUI → Applications → Windows Version → Windows 10 (or 11)

# 2. Hide Wine exports (global)

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# 3. Hide Wine exports (per-app — more targeted)

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
wine reg add "HKCU\Software\Wine\AppDefaults\EM-Win64-Shipping.exe" /v HideWineExports /d Y /f

# 4. Retest Endfield; compare failure signature to the milestone-1 baseline

# (capture logs with scripts/01-capture-failure.sh)

```json

**Decision matrix:**

| Result | Interpretation |
|--------|----------------|
| ACE progresses further (new failure) | Blocker was environment detection |
| Aborts identically (same `0x6CD268` loop) | Blocker is kernel-API surface (needs [02](02-dwproton-ace-patches.md) patches) |

---

## Verification & Testing

### Capture Failure Logs

Use the project's capture script to get comparable logs:

```bash

# Light debug (errors only — cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with specific channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+seh,+unwind,+process,+module,+loaddll,+ntoskrnl" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```javascript

### Key Log Signatures to Compare

| Signature | Meaning |
|-----------|---------|
| `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268` + `collided unwind` × N → `stack overflow` | Stage 1: VMProtect/TenProtect protector fault (macOS-specific, **fixed by Rosetta signal patches**) |
| `unimplemented function ntoskrnl.exe.<X>, aborting` | Stage 2: Missing kernel export (fixed by dw-proton em-backports) |
| `unimplemented function msimg32.dll.AlphaBlend, aborting` | Separate GE-Proton regression (not the core ACE blocker) |
| `driver error 13` / `ACE-BASE.sys` registration failure | ACE kernel driver probe failed (fixed by `mov cr3` → `PRIV_INSTRUCTION` fix) |

### Test Matrix

| Config | Expected Result |
|--------|-----------------|
| Stock CrossOver 26.3, no spoofs | Stage 1 loop (pre-fix) / Stage 2 ntoskrnl abort (post Rosetta fixes) |
| + `HideWineExports=Y` | Same as above (dw-proton doesn't use it) |
| + Windows 11 spoof | Same as above |
| + Rosetta signal patches (this repo) | Passes Stage 1 → reaches Stage 2 |
| + dw-proton em-backports + int3 hack | Passes Stage 2 → login screen |

---

## Primary Sources

| Source | URL |
|--------|-----|
| wine-staging `ntdll-Hide_Wine_Exports` | <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch> |
| Wine `dlls/ntdll/version.c` |

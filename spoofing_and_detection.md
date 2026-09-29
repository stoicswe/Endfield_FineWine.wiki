# Spoofing and Detection

> **Engineering Reference** | Endfield_FineWine Wiki  
> *Last updated: 2026-09-28*  
> *Source: [07-rosetta-and-windows-spoofing.md](../docs/07-rosetta-and-windows-spoofing.md)*

This document details the techniques used to spoof Windows environment characteristics and avoid detection by Arknights: Endfield's ACE (Anti-Cheat Expert) anti-cheat system when running under CrossOver Wine on Apple Silicon macOS. It covers both Rosetta 2-specific detection surfaces and Wine environment fingerprints that ACE might use to identify non-native execution environments.

## Overview

ACE employs multiple detection techniques to identify when it's running in a non-native Windows environment (such as Wine/CrossOver). These fall into two distinct layers:

1. **Layer A — Rosetta 2 detection surface**: Hardware/firmware tells specific to Apple's Rosetta 2 translation layer
2. **Layer B — Wine fingerprints & OS spoofing**: Software-level tells that reveal the Wine environment

While Layer A represents a real fingerprint surface, it is **not** the primary reason Endfield fails to launch on stock CrossOver. Layer B contains the actionable levers we can manipulate to satisfy ACE's environment checks without rebuilding Wine.

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. However, there are concrete tells ACE *could* use:

### 1. CPUID Brand String Contains `VirtualApple`

- **CPUID leaves**: `0x80000002`–`0x80000004`
- **macOS equivalent**: `machdep.cpu.brand_string` → `"VirtualApple @ 2.50GHz"`
- **Confidence**: `[confidence: high]`
- **Significance**: This is the **single strongest Rosetta tell** an x86 process can self-detect.

> **⚠️ VERIFIER CAUTION**: Much readily-available primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS, the tell surfaces via **CPUID leaves**; don't conflate the two. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code can't reach through Wine — it matters to CrossOver's own tooling, not to ACE.

### 2. AVX / AVX2 / AVX-512 Support

- **Pre-macOS 15**: AVX/AVX2/AVX-512 were unsupported under Rosetta 2, raising `SIGILL` ("illegal hardware instruction")
- **macOS 15+ (Sequoia)**: Added **AVX and AVX2** support
- **Current limitation**: **AVX-512 is still unsupported**, and residual SIGILL on some AVX2 binaries persists (Stockfish #5707)
- **Confidence**: `[confidence: high — CONFIRMED, with the AVX-512 caveat added by verifier]`
- **Significance**: A binary probing for AVX (present on any real gaming CPU) can detect translation or crash.

### 3. Memory-Ordering and Instruction-Timing Side Channels

- **Theoretical usability**: Memory-ordering (Apple TSO mode) and instruction-timing side channels could potentially be used for detection
- **Evidence**: **No evidence ACE uses them**
- **Confidence**: `[confidence: low]`

**Net assessment**: Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today.

## Layer B — Wine Fingerprints & OS Spoofing (The Free Levers)

These are software-level tells that can be manipulated without rebuilding Wine, making them ideal first attempts to satisfy ACE's environment checks.

### Wine-Only Exported Symbols (The Primary Wine Fingerprint)

Real Windows never exports these; their presence betrays Wine: `[confidence: high — CONFIRMED against hexacorn]`

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```python

#### The `HideWineExports` Patch (wine-staging → Proton)

The `ntdll-Hide_Wine_Exports` patch filters the telltale exports out of `LdrGetProcedureAddress`: `[confidence: high — CONFIRMED]`

- **Gate**: Registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`,`Y`,`t`,`T`,`1` (via `IS_OPTION_TRUE`)
- **⚠️ VERIFIER CORRECTION**: Current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), **not** the inline `if (proc == &wine_get_version || …)` triple-comparison the research quoted. Behavior identical; the inline snippet is an older/paraphrased form.
- **Proton bundles this patch**: Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check the bottle and the CrossOver Wine tree.
- **⚠️ Important context**: dw-proton itself does **not** hide Wine exports for Endfield ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)) — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try* (milestone 2), not a known requirement.

### Other Environment Tells (Not Covered by Export-Hiding)

- The `HKCU\Software\Wine` registry key itself: `[confidence: medium]`
- The **`Z:` drive** mapping the unix root (default Wine prefix behavior): `[confidence: medium]`
- Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### OS Version / Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`): `[confidence: high — CONFIRMED in dlls/ntdll/version.c]`

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

### The `wine-ntoskrnl` Companion Project (For the Kernel Side)

`Etaash-mathamsetty/wine-ntoskrnl` — the basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation anti-cheats need: `[confidence: high — CONFIRMED against README]`

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation; the **`INT` instruction (`int 0x80`)** is emulated and ignored as an anti-VM check
- Got "some XignCode3 games working." Project is marked **dead / being upstreamed**
- **⚠️ VERIFIER CORRECTION**: The README implemented flags **PF/SF/OF** but **AF was still a TODO** — the research's "PF/SF/OF/AF" overstates by listing AF as done. These are TODO/"needs tests" notes, not a guarantee the barrier functions are fully functional.

## ⚠️ Critical Caveat Threaded Through This Whole Area

For **Arknights: Endfield specifically**, the only documented stock-Proton abort (GE #433) is **`unimplemented function msimg32.dll.AlphaBlend`** — **not** an `ntoskrnl.exe` function. So "ntoskrnl is *the* Endfield blocker" is **inference, not established**; the specific ACE-triggering export is unidentified. **This is why roadmap milestone 1 (capture the real failure) precedes everything.**

Also: the "ACE has a Steam Deck + Wine hardware allowlist" claim is **UNVERIFIABLE** — no primary source supports it; AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

## Cheap Spoofs to Try with NO Rebuild (Roadmap Milestone 2)

These are the first things to try before investing in a Wine rebuild:

```bash

# 1. Set Windows version to Windows 10 or 11 (writes CurrentVersion keys)

winecfg  →  Windows Version → Windows 10 (or 11)

# 2. Hide Wine exports (inside the bottle, via wine reg)

reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# or per-app:

reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# 3. Retest Endfield; compare failure signature to the milestone-1 baseline

```json

**Decision framework**:
- If ACE progresses further → blocker is environment detection
- If it aborts identically → blocker is the kernel-API surface (needs the [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) patches)

## Practical Implementation Examples

### Checking Current Wine Environment

Before applying spoofs, verify your current Wine environment:

```bash

# Check Wine version

wine --version

# Check registered Windows version

reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName
reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuild

# Check if HideWineExports is set

reg query "HKCU\Software\Wine" /v HideWineExports
```bash

### Applying Spoofs via Command Line

```bash

# Set Windows 11 environment (recommended for Endfield)

reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName /d "Windows 11 Pro" /f
reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuild /d "22000" /f
reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuildNumber /d "22000" /f

# Hide Wine exports globally

reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or hide Wine exports for Endfield only

reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# Remove the Z: drive mapping (if ACE checks for it)

reg delete "HKCU\Software\Wine\Drive Z" /f
```bash

### Verifying Spoofs Took Effect

```bash

# Verify Windows version spoof

reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName
reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuild

# Verify HideWineExports

reg query "HKCU\Software\Wine" /v HideWineExports

# Check if Z: drive was removed

reg query "HKCU\Software\Wine\Drive Z" 2>nul || echo "Z: drive successfully removed"
```json

## Related Documentation

- [Installation Guide](../installation.md) - Complete setup instructions
- [dw-proton ACE Patches](../02-dwproton-ace-patches.md) - Details on the kernel API patches
- [Technical Architecture](../technical.md) - Deep dive into how the solution works
- [Troubleshooting Guide](../troubleshooting.md) - Common issues and solutions
- [Milestone 1 Results](../10-milestone-1-results.md) - The actual failure signature captured
- [Rosetta 2 and Windows Spoofing Research](../07-rosetta-and-windows-spoofing.md) - Original research document

## Primary Sources

- [wine-staging ntdll-Hide_Wine_Exports](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch)
- [Wine dlls/ntdll/version.c](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c)
- [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)
- [hexacorn: Detecting Wine via internal and legacy APIs](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/)
- [Apple: Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)
- [GE-Proton #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)

> **Note**: This documentation is part of the Engineering Reference section. For user-facing guides, see the [User Guides section](../README.md#user-guides---start-here-to-get-the-game-running).

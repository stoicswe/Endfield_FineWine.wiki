# Spoofing and Detection in Endfield_FineWine

> **Engineering Reference** - This document details the spoofing and detection mechanisms relevant to running Arknights: Endfield on Apple Silicon macOS through the patched CrossOver Wine build. It covers both the detection surfaces that could trigger anti-cheat measures and the spoofing techniques employed to bypass them.

## Overview

Arknights: Endfield employs ACE (Anti-Cheat Expert) which utilizes multiple detection layers to identify and block execution in non-native environments like Wine/CrossOver. The Endfield_FineWine project addresses these through:

1. **Rosetta 2-specific fixes** for x86_64→arm64 translation artifacts
2. **Wine environment spoofing** to hide telltale signs of the compatibility layer
3. **Kernel API backports** to satisfy ACE's ntoskrnl.exe dependencies
4. **Timing-sensitive adjustments** to prevent anti-cheat timeouts
5. **Module swapping** to inject patched components while maintaining CrossOver integrity

ACE detection operates in stages:
- **Stage 1**: VMProtect/TenProtect protector (`EndfieldBase.dll`) - executes before ACE
- **Stage 2**: ACE kernel driver (`ACE-BASE.sys`/`ACE-CORE*.sys`) and user-mode components

This document focuses on the spoofing and detection mechanisms relevant to both stages, with particular attention to the macOS-specific challenges introduced by Rosetta 2 translation.

## Rosetta 2 Detection Surface

When running x86_64 code under Rosetta 2 on Apple Silicon, several detectable artifacts exist that ACE could potentially use to identify a virtualized/emulated environment:

### VirtualApple CPUID Brand String

- **Detection**: CPUID leaves `0x80000002`–`0x80000004` return a brand string containing `VirtualApple` (e.g., `"VirtualApple @ 2.50GHz"`)
- **Relevance**: This is the single strongest Rosetta tell an x86 process can self-detect
- **Project Status**: Not directly patched in Endfield_FineWine as ACE does not appear to check this in practice for Endfield
- **Verification Note**: macOS-specific detection via CPUID leaves (not reachable through Wine's Linux VM paths)

### Missing AVX-512 Support

- **Detection**: AVX-512 instructions raise `SIGILL` ("illegal hardware instruction") under Rosetta 2
- **Relevance**: macOS 15+ added AVX/AVX2 support but AVX-512 remains unsupported
- **Project Status**: Not directly addressed as Endfield does not appear to use AVX-512 instructions
- **Verification**: Confirmed that AVX/AVX2 work correctly under Rosetta 2 on macOS 15+

### Memory-Ordering and Instruction-Timing Side Channels

- **Detection**: Apple TSO (Total Store Order) memory model and instruction timing differences
- **Relevance**: Theoretically usable for detection but no evidence ACE employs these
- **Project Status**: No specific countermeasures implemented as not observed in ACE behavior

> **Key Insight**: While Rosetta 2 presents a detectable surface, milestone 1 analysis ([10-milestone-1-results.md](10-milestone-1-results.md)) showed the initial blocker was not ACE detection but a VMProtect/TenProtect protector fault in `EndfieldBase.dll`. Rosetta-specific spoofing remains relevant for later ACE stages.

## Wine Environment Fingerprints

Wine exports specific symbols and maintains registry keys that can reveal its presence. ACE checks for these to detect Wine environments.

### Wine-Only Exported Symbols

Real Windows never exports these; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```text

#### The HideWineExports Patch

- **Mechanism**: Filters telltale exports out of `LdrGetProcedureAddress`
- **Activation**: Registry value `HKCU\Software\Wine\HideWineExports` (values: `y`,`Y`,`t`,`T`,`1`)
- **Implementation**:
  ```c
  if (proc && !is_hidden_export(proc))  // Helper-based check in wine-staging
```text
- **Project Status**:
  - dw-proton does **not** hide Wine exports for Endfield (ACE tolerates them on Linux)
  - Considered a "try-it" lever for macOS (milestone 2 in [09-implementation-roadmap.md](09-implementation-roadmap.md))
  - Not a known requirement but useful for isolation testing

### Other Environment Tells

- **Z: drive mapping**: Default Wine prefix behavior mapping Unix root to `Z:\`
- **HKCU\Software\Wine registry key**: Presence indicates Wine environment
- **Project Status**: These are not actively hidden in Endfield_FineWine as ACE does not appear to check them for Endfield detection

## OS Version and Build Spoofing

ACE checks Windows version via `RtlGetVersion` / `RtlGetNtVersionNumbers` to detect suspicious builds.

### Version Information Structure

```c
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
```text

### Spoofing Method

- **Tool**: `winecfg` → Windows Version tab
- **Effect**: Sets `CurrentVersion` keys so ACE reads a plausible build
- **Values Set**:
  - Windows 10: `WIN10 = 10.0 build 19045`
  - Windows 11: `WIN11 = 10.0 build 22000`
- **Verification**:
  ```c
  RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```json

### Project Implementation

- Bottle pre-spoofed to `Windows 11 Pro` (confirmed in [10-milestone-1-results.md](10-milestone-1-results.md))
- No additional spoofing typically required as this matches ACE's expectations
- **Limitation**: Does not resolve kernel-API surface detection (requires [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) patches)

## Kernel-Level Spoofing

ACE's kernel driver (`ACE-BASE.sys`/`ACE-CORE*.sys`) calls numerous `ntoskrnl.exe` functions unimplemented in stock Wine.

### The wine-ntoskrnl Companion Project

- **Source**: [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)
- **Purpose**: Implements kernel exports and CPU-flag/instruction emulation anti-cheats need
- **Functions Implemented**:
  - Synchronization: `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`, `KeIpiGenericCall`
  - Memory: `MmMapLockedPagesSpecifyCache`
  - CPU Flag/Instruction Emulation:
    - `INT` instruction (`int 0x80`) emulated and ignored (anti-VM check)
    - PF/SF/OF flags (AF was TODO in original implementation)

### Project Integration

- Endfield_FineWine ports relevant functions from dw-proton's backports
- Specific implementations in [patches/stage2-dwproton/](patches/stage2-dwproton/):
  - `ntoskrnl.exe` em-backports (17 functions from dw-proton)
  - Additional ACE-CORE.* imports for late-2026 driver ([14-ace-core-regression.md](14-ace-core-regression.md))
  - Kernel object support for tokens/directories ([12.2](14-ace-core-regression.md#122-new-fix-ported-kernel-objects-for-tokens-and-directories-confirmed))

> **Note**: The `wine-ntoskrnl` project implements additional functions not in dw-proton (e.g., `MmMapLockedPagesSpecifyCache`), which may be relevant for future ACE versions.

## Practical Spoofing Techniques (No Rebuild Required)

These techniques can be applied immediately to test if detection is environment-based:

### Step 1: Set Windows Version

```bash

# Launch winecfg for the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg

# Navigate to Applications → Windows Version → Select Windows 10 or 11

```bash

### Step 2: Hide Wine Exports

```bash

# Per-bottle (affects all apps in bottle)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Per-app (recommended for Endfield only)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```html

### Step 3: Test and Compare

1. Capture baseline failure: `scripts/01-capture-failure.sh`
2. Apply spoofs above
3. Retest: `scripts/01-capture-failure.sh`
4. Compare logs for progression beyond initial failure point

> **Decision Guide** ([09-implementation-roadmap.md](09-implementation-roadmap.md) Milestone 2):
> - If ACE progresses further → blocker is environment detection (spoofs help)
> - If aborts identically → blocker is kernel-API surface (need dw-proton patches)

## Detection Mechanisms in ACE

Understanding what ACE checks helps inform spoofing strategy.

### VMProtect/TenProtect Protector (Stage 1)

- **Checks**:
  - `NtQueryInformationProcess` (ProcessDebugPort, ProcessWow64Information, ProcessExecuteFlags)
  - CPUID-based VM detection (hypervisor bits, Vendor strings)
  - Timing-sensitive execution via SEH/VEH handlers
- **Failure Mode**: Exception dispatch loop (`0x6CD268` execute fault → collided unwind → stack overflow)
- **Relevance**: Addressed by Rosetta 2 NOP-skip and privileged instruction fixes ([12-stage1-protector-fault.md](12-stage1-protector-fault.md))

### ACE Kernel Driver (Stage 2)

- **Checks**:
  - `ntoskrnl.exe` exports (via `MmGetSystemRoutineAddress`)
  - Kernel image integrity (signature scan of `MmGetVirtualForPhysical`)

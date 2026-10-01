# Spoofing and Detection

## Overview

This document details the detection surfaces and spoofing techniques used to satisfy ACE (Anti-Cheat Expert) in Arknights: Endfield when running under CrossOver Wine on Apple Silicon. Understanding these mechanisms is crucial for successfully running the game without triggering anti-cheat violations.

## Layer A — Rosetta 2 Detection Surface

### CPUID Brand String: The Strongest Tell

The most definitive indicator that a process is running under Rosetta 2 is the CPUID brand string containing `VirtualApple`:

```bash

# Check CPUID brand string

sysctl machdep.cpu.brand_string

# Output: "VirtualApple @ 2.50GHz"

```python

**Important Note:** This detection method is primarily relevant for Linux VMs. On macOS, the telltale sign surfaces via CPUID leaves (0x80000002–0x80000004), not through `/proc/cpuinfo` as in Linux environments.

### AVX Instruction Support

Before macOS 15, Rosetta 2 raised SIGILL (illegal hardware instruction) exceptions when encountering AVX, AVX2, or AVX-512 instructions:

- **AVX and AVX2**: Unsupported before macOS 15
- **AVX-512**: Still unsupported as of macOS 15

A binary probing for AVX instructions can detect translation or cause crashes. While macOS 15 added AVX and AVX2 support, the lack of AVX-512 remains a potential detection vector.

### Memory Ordering and Timing

Apple Silicon's memory ordering model (TSO mode) and instruction-timing side channels could theoretically be exploited, but there is currently no evidence that ACE uses these methods.

## Layer B — Wine Fingerprints & OS Spoofing

### Wine-Only Exported Symbols

Real Windows never exports these functions. Their presence in a process indicates Wine usage:

```c
// ntdll exports
wine_get_version, wine_get_build_id, wine_get_host_version,
wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
__wine_enter_vm86, __wine_set_signal_handler

// kernel32 exports
wine_get_unix_file_name, wine_get_dos_file_name,
__wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init

// legacy exports (Win9x/ME only)
RegisterServiceProcess, OpenVxDHandle
```text

### The HideWineExports Patch

The `ntdll-Hide_Wine_Exports` patch filters out telltale exports from `LdrGetProcedureAddress`:

```registry
[HKEY_CURRENT_USER\Software\Wine]
"HideWineExports"="Y"

; Or per-app:
[HKEY_CURRENT_USER\Software\Wine\AppDefaults\Endfield.exe]
"HideWineExports"="Y"
```text

**Verification Note:** Current wine-staging code uses a helper-based approach (`if (proc && !is_hidden_export(proc))`) rather than the inline comparison mentioned in some documentation.

### Other Environment Tells

Additional detection vectors include:

- The `HKCU\Software\Wine` registry key itself
- The `Z:` drive mapping to the Unix root directory
- Various environment variables and process metadata

## OS Version / Build Spoofing

ACE can read Windows version information through `RtlGetVersion` and `RtlGetNtVersionNumbers`:

```c
// Registry path for version spoofing
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion
```text

Key values to spoof:
- `CurrentMajorVersionNumber`
- `CurrentMinorVersionNumber`
- `CurrentVersion`
- `CurrentBuild`
- `CurrentBuildNumber`
- `ProductName`
- `CSDVersion`

Wine built-in tables:
- **WIN10**: 10.0 build 19045
- **WIN11**: 10.0 build 22000

Setting the Windows version in winecfg writes these values so ACE reads a plausible build.

## The wine-ntoskrnl Companion Project

The `Etaash-mathamsetty/wine-ntoskrnl` project implements kernel exports and CPU-flag/instruction emulation that anti-cheats need:

### Implemented Functions

```c
// Synchronization primitives
KeAcquireGuardedMutex, KeReleaseGuardedMutex
KeRegisterBugCheckCallback, KeRegisterBugCheckReasonCallback
KeDeregisterBugCheckReasonCallback

// Process information
PsGetProcessSessionId, PsGetProcessCreateTimeQuadPart
PsGetThreadProcess, PsGetProcessImageFileName
PsReferencePrimaryToken, PsGetProcessPeb

// Memory management
MmGetPhysicalMemoryRanges, MmGetVirtualForPhysical

// Other
KeGetCurrentIrql, KeCapturePersistentThreadState
```javascript

**Verification Note:** The README implementation covers PF/SF/OF flags, but AF (Adjust Flag) was still a TODO at the time of verification.

## Critical Caveat

For Arknights: Endfield specifically, the documented stock-Proton abort (GE #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. The specific ACE-triggering export remains unidentified, making it unclear whether the ntoskrnl backports are the primary requirement.

Additionally, claims about ACE having a Steam Deck + Wine hardware allowlist are **unverifiable** — no primary source supports this assertion.

## Cheap Spoofs to Try (No Rebuild Required)

Before attempting complex patches, try these simple environment modifications:

### 1. Set Windows Version

```bash

# Using winecfg GUI

winecfg  # Set Windows version to Windows 10 or 11

# Or via registry

reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentVersion /d "10.0" /f
reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuild /d "22000" /f
```bash

### 2. Hide Wine Exports

```bash

# Inside the CrossOver bottle

reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app

reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```json

### 3. Retest and Compare

After applying these spoofs, test Endfield and compare the failure signature to your baseline. This helps determine if the blocker is environment detection versus kernel-API surface issues.

## Primary Sources

- Wine-staging `ntdll-Hide_Wine_Exports` patch: https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch
- Wine `dlls/ntdll/version.c`: https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c
- `Etaash-mathamsetty/wine-ntoskrnl`: https://github.com/Etaash-mathamsetty/wine-ntoskrnl
- hexacorn "Detecting Wine via internal and legacy APIs": https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/
- Apple: Rosetta translation environment: https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment
- GE-Proton #433: https://github.com/GloriousEggroll/proton-ge-custom/issues/433

## Related Documentation

- [01-ACE Anti-Cheat and Endfield Analysis](01-ace-anticheat-and-endfield.md) - Detailed analysis of ACE and Endfield's anti-cheat implementation
- [02-dwproton-ACE Patches](02-dwproton-ace-patches.md) - Patch-level inventory of the dw-proton fix
- [07-Rosetta and Windows Spoofing](07-rosetta-and-windows-spoofing.md) - Comprehensive guide to detection surfaces
- [Installation Guide](installation.md) - Complete setup instructions for running Endfield
- [Troubleshooting Guide](troubleshooting.md) - Common issues and solutions

# Spoofing & Detection — Engineering Reference

> **Engineering Reference** • *Endfield_FineWine*  
> This document details the environment detection surfaces present when running Arknights: Endfield under CrossOver Wine on Apple Silicon, and the spoofing mechanisms available to mitigate them. It covers Rosetta 2 fingerprinting, Wine export detection, OS version spoofing, and kernel-level anti-cheat validation.

---

## Table of Contents

1. [Overview](#overview)
2. [Rosetta 2 Detection Surface](#rosetta-2-detection-surface)
3. [Wine Fingerprinting & Export Hiding](#wine-fingerprinting--export-hiding)
4. [OS Version & Build Spoofing](#os-version--build-spoofing)
5. [Kernel-Level Anti-Cheat Validation](#kernel-level-anti-cheat-validation)
6. [Practical Spoofing Procedures](#practical-spoofing-procedures)
7. [Verification & Testing](#verification--testing)
8. [Related Documentation](#related-documentation)

---

## Overview

When running Windows applications through Wine on macOS (particularly on Apple Silicon via Rosetta 2), multiple detection vectors exist that anti-cheat systems like **ACE (Anti-Cheat Expert)** can use to identify the non-Windows environment. Understanding these vectors is critical for compatibility engineering.

**Key Principle:** The goal is not to "bypass" anti-cheat, but to provide a sufficiently complete Windows API surface that the anti-cheat's own validation logic passes — the same approach used by Valve's Proton on Linux.

### Detection Vector Categories

| Category | Source | Mitigation Difficulty |
|----------|--------|----------------------|
| **Rosetta 2 CPU/ISA Fingerprinting** | Apple's x86_64→ARM64 translation layer | Medium (requires Wine patches) |
| **Wine Export Symbols** | Wine's own exported functions | Low (registry toggle) |
| **Registry & Filesystem Artifacts** | Wine's `HKCU\Software\Wine`, `Z:` drive | Low (registry/config) |
| **OS Version/Build Mismatch** | `RtlGetVersion`, `RtlGetNtVersionNumbers` | Low (winecfg) |
| **Kernel API Surface Gaps** | Missing `ntoskrnl.exe` exports | High (requires kernel backports) |

---

## Rosetta 2 Detection Surface

Apple's Rosetta 2 translates x86_64 instructions to ARM64 at runtime. While it presents a `GenuineIntel` CPUID vendor string, several tells remain detectable by x86_64 code running under translation.

### 1. CPUID Brand String — `VirtualApple`

**The strongest Rosetta tell.** CPUID leaves `0x80000002`–`0x80000004` return a brand string containing `VirtualApple`:

```c
// Example detection code (x86_64)
char brand[48];
__cpuid(0x80000002, (int*)&brand[0]);
__cpuid(0x80000003, (int*)&brand[16]);
__cpuid(0x80000004, (int*)&brand[32]);
// brand contains "VirtualApple @ 2.50GHz" on Rosetta 2
```text

**Confidence:** High — confirmed on macOS 15+ (Sequoia).  
**Mitigation:** No known Wine-level mitigation; requires CPU-level virtualization (not available on macOS).

### 2. AVX/AVX2/AVX-512 Support

| ISA Extension | Rosetta 2 Support | Detection Method |
|---------------|-------------------|------------------|
| **AVX** | ✅ Supported (macOS 15+) | `CPUID.01H:ECX[28]` |
| **AVX2** | ✅ Supported (macOS 15+) | `CPUID.07H:EBX[5]` |
| **AVX-512** | ❌ **Not supported** | `CPUID.07H:EBX[16]` |

**Behavior:** Executing AVX-512 instructions raises `SIGILL` (illegal instruction). Residual `SIGILL` on some AVX2 binaries has been observed (e.g., Stockfish #5707).

**Confidence:** High — confirmed with macOS 15+ AVX2 support and persistent AVX-512 gap.  
**Mitigation:** Wine's `emulate_xgetbv` can advertise AVX/AVX2; AVX-512 cannot be emulated performantly.

### 3. Memory Ordering & Timing Side Channels

- **Apple TSO (Total Store Order)** mode differs from x86's strong ordering
- Instruction timing varies under JIT translation
- **No evidence** ACE currently uses these for Endfield

**Confidence:** Low — theoretical only, no observed usage.

---

## Wine Fingerprinting & Export Hiding

Wine exports numerous internal symbols that **never exist on real Windows**. Their presence is a definitive Wine fingerprint.

### Telltale Wine Exports

| Module | Exported Symbols (Partial) |
|--------|---------------------------|
| **ntdll.dll** | `wine_get_version`, `wine_get_build_id`, `wine_get_host_version`, `wine_server_call`, `wine_nt_to_unix_file_name`, `wine_server_fd_to_handle`, `__wine_enter_vm86`, `__wine_set_signal_handler` |
| **kernel32.dll** | `wine_get_unix_file_name`, `wine_get_dos_file_name`, `__wine_dll_register_16`, `__wine_dll_unregister_16`, `__wine_kernel_init` |
| **Legacy (Win9x/ME)** | `RegisterServiceProcess`, `OpenVxDHandle` — never present on NT+ |

### The `HideWineExports` Patch

**Origin:** wine-staging → Proton  
**Mechanism:** Filters telltale exports from `LdrGetProcedureAddress`/`GetProcAddress` results.

**Registry Gate:**
```reg
; Per-user (all apps in bottle)
[HKEY_CURRENT_USER\Software\Wine]
"HideWineExports"="Y"

; Per-application (recommended for Endfield)
[HKEY_CURRENT_USER\Software\Wine\AppDefaults\Endfield.exe]
"HideWineExports"="Y"
```html

**Valid Values:** `y`, `Y`, `t`, `T`, `1` (parsed via `IS_OPTION_TRUE`)

**Implementation Note:** Current wine-staging uses a helper `is_hidden_export(proc)` rather than inline comparisons — behavior is identical.

### Critical Context for Endfield

> **dw-proton does NOT hide Wine exports for Endfield.** On Linux, ACE tolerates the telltale exports. Export hiding is **not proven necessary** for Endfield specifically — it is a cheap mitigation to try (milestone 2), not a known requirement.

### Other Environment Tells (Not Covered by Export Hiding)

| Tell | Description | Mitigation |
|------|-------------|------------|
| `HKCU\Software\Wine` registry key | Wine's configuration root | Difficult to hide without breaking Wine |
| `Z:` drive mapping | Maps to Unix root (`/`) | Can be removed/remapped in bottle config |
| `wine_get_version` in PEB | Accessible via `NtQueryInformationProcess` | Covered by `HideWineExports` |

---

## OS Version & Build Spoofing

ACE and other anti-cheats read Windows version information via `RtlGetVersion` / `RtlGetNtVersionNumbers`, which source from the registry.

### Registry Keys (Wine Implementation)

**Location:** `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`)

| Value | Type | Description |
|-------|------|-------------|
| `CurrentMajorVersionNumber` | DWORD | Major version (10) |
| `CurrentMinorVersionNumber` | DWORD | Minor version (0) |
| `CurrentVersion` | STRING | "10.0" |
| `CurrentBuild` | STRING | Build number string |
| `CurrentBuildNumber` | STRING | Build number string |
| `ProductName` | STRING | "Windows 10 Pro" / "Windows 11 Pro" |
| `CSDVersion` | STRING | Service pack / update identifier |

**Wine Built-in Tables:**
- **Windows 10:** 10.0 build 19045 (22H2)
- **Windows 11:** 10.0 build 22000 (21H2)

**`RtlGetNtVersionNumbers`** applies `(0xF0000000 | dwBuildNumber)` to the build.

### Spoofing Procedure (No Rebuild Required)

```bash

# 1. Open winecfg for the target bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg --bottle "Arknights Endfield"

# 2. In the GUI: Applications tab → Windows Version → Select "Windows 10" or "Windows 11"

# This writes the registry keys above automatically.

# 3. Verify via registry query:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine reg query \
  "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuildNumber
```json

**Open Question:** Which exact build ACE minimally accepts — is 19045 (Win10 22H2) sufficient, or does it require a specific 22H2/Win11 build + matching `ProductName`?

---

## Kernel-Level Anti-Cheat Validation

ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) performs validation that cannot be spoofed from user mode. These require **kernel API surface implementation** in Wine's `ntoskrnl.exe`.

### The `wine-ntoskrnl` Companion Project

**Repository:** `Etaash-mathamsetty/wine-ntoskrnl`  
**Purpose:** Implements kernel exports and CPU-flag/instruction emulation for anti-cheat drivers.

**Implemented Exports:**
- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`
- `KeIpiGenericCall`
- `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation (PF, SF, OF — **AF was still TODO** per README)
- **`INT` instruction (`int 0x80`) emulated and ignored** as anti-VM check

**Status:** Marked **dead / being upstreamed**. Got "some XignCode3 games working."

### Critical Caveat for Endfield

> The only documented stock-Proton abort for Endfield (GE #433) is **`unimplemented function msimg32.dll.AlphaBlend`** — **not** an `ntoskrnl.exe` function.  
> So "ntoskrnl is *the* Endfield blocker" is **inference, not established**. The specific ACE-triggering export is unidentified.  
> **This is why capturing the real failure signature (milestone 1) precedes everything.**

### ACE Steam Deck / Wine Allowlist Claim

> **UNVERIFIABLE** — no primary source supports it. AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW."  
> **Do not build a strategy around ACE tolerating Wine by design.**

---

## Practical Spoofing Procedures

### Procedure 1: Basic Environment Spoofing (No Rebuild)

**Prerequisites:** Patched CrossOver app (`CrossOver_Endfield_Patch.app`), bottle `Arknights Endfield`

```bash

# !/bin/bash

# spoof-environment.sh — Apply basic spoofs to the Endfield bottle

BOTTLE="Arknights Endfield"
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINE="$CXR/bin/wine"

# 1. Set Windows version to Windows 11 (writes version keys)

echo "Setting Windows version to Windows 11..."
"$WINE" --bottle "$BOTTLE" winecfg -v win11 2>/dev/null || {

# Fallback: direct registry writes

    "$WINE" --bottle "$BOTTLE" reg add \
      "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
      /v CurrentMajorVersionNumber /t REG_DWORD /d 10 /f
    "$WINE" --bottle "$BOTTLE" reg add \
      "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
      /v CurrentMinorVersionNumber /t REG_DWORD /d 0 /f
    "$WINE" --bottle "$BOTTLE" reg add \
      "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
      /v CurrentBuildNumber /t REG_SZ /d 22621 /f  # Win11 22H2
    "$WINE" --bottle "$BOTTLE" reg add \
      "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
      /v ProductName /t REG_SZ /d "Windows 11 Pro" /f
}

# 2. Enable HideWineExports (per-app)

echo "Enabling HideWineExports for Endfield.exe..."
"$WINE" --bottle "$BOTTLE" reg add \
  "HKCU\Software\Wine\AppDefaults\Endfield.exe" \
  /v HideWineExports /t REG_SZ /d Y /f

# 3. Verify

echo "Verification:"
"$WINE" --bottle "$BOTTLE" reg query \
  "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentBuildNumber /v ProductName
"$WINE" --bottle "$BOTTLE" reg query \
  "HKCU\Software\Wine\AppDefaults\Endfield.exe" \
  /v HideWineExports
```bash

### Procedure 2: Advanced — Remove `Z:` Drive Mapping

```bash

# Remove the default Z: -> / mapping (may break some installers)

"$WINE" --bottle "$BOTTLE" reg delete \
  "HKLM\System\CurrentControlSet\Services\winevd\Devices\Z:" /f 2>/dev/null

# Or remap to a safe location

mkdir -p "$HOME/.wine-z-drive"
ln -sf "$HOME/.wine-z-drive" \
  "$HOME/Library/Application Support/CrossOver/Bottles/$BOTTLE/dosdevices/z:"
```javascript

### Procedure 3: Kernel API Surface (Requires Rebuild)

**Not achievable via configuration.** Requires building patched Wine with `ntoskrnl.exe` backports:

1. Build CrossOver Wine from source ([Building CrossOver Wine](../project-information/04-building-crossover-wine.md))
2. Apply `ntoskrnl.exe` em-backports (17 functions) — see [dw-proton ACE Patches](../project-information/02-dwproton-ace-patches.md)
3. Apply Rosetta 2 signal fixes — see [Stage 1 Protector Fault](../project-information/12-stage1-protector-fault.md)
4. Deploy via module swap — see [Swapping into CrossOver](../project-information/05-swapping-into-crossover.md)

---

## Verification & Testing

### Test 1: Verify Wine Export Hiding

```bash

# Inside the bottle, compile and run this test program

cat > test_wine_exports.c << 'EOF'

# include <windows.h>

# include <stdio.h>

int main() {
    HMODULE ntdll = GetModuleHandleW(L"ntdll.dll");
    FARPROC proc = GetProcAddress(ntdll, "wine_get_version");
    if (proc) {
        printf("FAIL: wine_get_version is VISIBLE at %p\n", proc);
        return 1;
    }
    printf("PASS: wine_get_version is HIDDEN\n");
    return 0;
}
EOF

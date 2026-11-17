# Spoofing & Detection — Engineering Reference

> **Part of the Endfield_FineWine Engineering Reference.** This document details the Rosetta 2 detection surface, Wine environment fingerprints, and OS spoofing levers used to satisfy the ACE (Anti-Cheat Expert) anti-cheat in Arknights: Endfield on Apple Silicon macOS.

---

## Overview

Running Windows games with kernel-level anti-cheat on macOS via CrossOver Wine requires navigating two distinct detection layers:

| Layer | Description | Mitigation Approach |
|-------|-------------|---------------------|
| **A. Rosetta 2 Detection Surface** | Hardware/CPU tells from x86_64→ARM64 translation | Limited mitigation; primarily informational |
| **B. Wine Environment Fingerprints** | Exported symbols, registry keys, filesystem layout | Configurable spoofing via Wine settings |

The **actual launch blocker** is Wine's missing `ntoskrnl.exe` kernel API surface (documented in [ACE Anti-Cheat Patches](../project-information/02-dwproton-ace-patches.md)). The spoofing levers here are **free, no-rebuild mitigations** to try first (Roadmap Milestone 2).

---

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build and ACE's obfuscated user-mode module) runs under Apple's Rosetta 2 translator. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so naive vendor checks pass. However, concrete tells exist:

### 1. CPUID Brand String Contains `VirtualApple`

```bash

# On macOS, visible via:

sysctl machdep.cpu.brand_string

# Output: "VirtualApple @ 2.50GHz"

```text

- **CPUID leaves `0x80000002`–`0x80000004`** return this string
- **Single strongest Rosetta tell** an x86 process can self-detect
- ⚠️ **Not reachable via `sysctl.proc_translated`** — that syscall is macOS-only; ACE's Windows-side code cannot reach it through Wine

### 2. AVX/AVX2/AVX-512 Support

| Instruction Set | Rosetta 2 Support | Notes |
|-----------------|-------------------|-------|
| AVX | ✅ macOS 15+ (Sequoia) | Added in Sequoia |
| AVX2 | ✅ macOS 15+ | Added in Sequoia |
| AVX-512 | ❌ **Unsupported** | Residual SIGILL on some AVX2 binaries persists (e.g., Stockfish #5707) |

A binary probing for AVX-512 (present on any real gaming CPU since Skylake-X) can detect translation or crash.

### 3. Memory Ordering & Timing Side Channels

- Apple's TSO (Total Store Order) mode and instruction-timing side channels are theoretically usable
- **No evidence ACE uses these** for Endfield

### Net Assessment

Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not why the game fails to launch today**. The blocker is Wine's missing kernel API surface.

---

## Layer B — Wine Fingerprints & OS Spoofing (Free Levers)

### Wine-Only Exported Symbols (Primary Fingerprint)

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

// Legacy (Win9x/ME-only; never on NT+)
RegisterServiceProcess
OpenVxDHandle
```html

### The `HideWineExports` Patch

The wine-staging `ntdll-Hide_Wine_Exports` patch filters telltale exports out of `LdrGetProcedureAddress`.

**Gate:** Registry value `HKCU\Software\Wine\HideWineExports` (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>\HideWineExports`)

- True values: `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`)
- Current implementation uses a helper `is_hidden_export()` rather than inline comparisons
- **Proton bundles this patch**; CrossOver's inclusion is unverified — check your bottle
- ⚠️ **Critical context:** dw-proton does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. Export-hiding is **not proven necessary**; it's a cheap thing to try, not a known requirement.

### Other Environment Tells (Not Covered by Export Hiding)

| Tell | Description | Mitigation |
|------|-------------|------------|
| `HKCU\Software\Wine` registry key | Wine's configuration root | Delete/rename (may break Wine) |
| `Z:` drive mapping | Maps Unix root `/` into Wine namespace | Remove `dosdevices/z:` symlink |
| `wine_get_*` function enumeration | Via `GetProcAddress` on `ntdll.dll` | Covered by `HideWineExports` |

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

---

## OS Version / Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```ini
Values:
  CurrentMajorVersionNumber
  CurrentMinorVersionNumber
  CurrentVersion
  CurrentBuild
  CurrentBuildNumber
  ProductName
  CSDVersion

Wine built-in tables:
  WIN10 = 10.0 build 19045
  WIN11 = 10.0 build 22000

RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

**Setting winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (Roadmap Milestone 2).

**Open question:** Which exact build does ACE minimally accept? Is 19045 (Win10 22H2) enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

---

## Cheap Spoofs to Try — NO REBUILD REQUIRED

Run these inside your bottle via CrossOver's `wine` command or `winecfg` GUI:

```bash

# 1. Set Windows version to Windows 10 (or 11)

# Via GUI: winecfg → Applications → Windows Version → Windows 10

# Via CLI:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" winecfg

# Then set version in the GUI, or directly edit registry:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentBuildNumber /t REG_SZ /d 19045 /f

# 2. Hide Wine exports (bottle-wide)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg add "HKCU\Software\Wine" \
  /v HideWineExports /d Y /f

# 3. Hide Wine exports (per-app, Endfield.exe only)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" \
  /v HideWineExports /d Y /f

# 4. Remove Z: drive mapping (may break installers that need Unix paths)

rm ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/dosdevices/z:
```json

**Decision matrix after testing:**

| Result | Interpretation |
|--------|----------------|
| ACE progresses further (new error, further log lines) | Blocker is **environment detection** — spoofs help |
| Aborts identically (same error, same stack) | Blocker is **kernel-API surface** — needs [dw-proton patches](../project-information/02-dwproton-ace-patches.md) |

---

## The `wine-ntoskrnl` Companion Project

[Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) — basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation anti-cheats need:

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`
- `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation; **`INT` instruction (`int 0x80`) emulated and ignored** as anti-VM check
- Got "some XignCode3 games working"
- Project marked **dead / being upstreamed**

⚠️ **Correction:** README implemented flags **PF/SF/OF** but **AF was still a TODO** — the "PF/SF/OF/AF" claim overstates by listing AF as done. These are TODO/"needs tests" notes, not a guarantee the barrier functions are fully functional.

---

## Critical Caveat for Arknights: Endfield

For **Endfield specifically**, the only documented stock-Proton abort (GE-Proton #433) is:

```javascript
unimplemented function msimg32.dll.AlphaBlend
```javascript

**NOT** an `ntoskrnl.exe` function. So "ntoskrnl is *the* Endfield blocker" is **inference, not established**; the specific ACE-triggering export is unidentified.

**This is why Roadmap Milestone 1 (capture the real failure) precedes everything.**

Also: the "ACE has a Steam Deck + Wine hardware allowlist" claim is **UNVERIFIABLE** — no primary source supports it; AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton ACE fix |
| [01-ace-anticheat-and-endfield.md](../project-information/01-ace-anticheat-and-endfield.md) | ACE architecture and Endfield specifics |
| [10-milestone-1-results.md](../project-information/10-milestone-1-results.md) | Real failure signature captured on stock CrossOver |
| [09-implementation-roadmap.md](../project-information/09-implementation-roadmap.md) | Ordered de-risking plan with concrete commands |
| [13-working-solution.md](../project-information/13-working-solution.md) | The complete working solution (Rosetta fixes + dw-proton port) |

---

## Primary Sources

- [wine-staging `ntdll-Hide_Wine_Exports`](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch)
- [Wine `dlls/ntdll/version.c`](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c)
- [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)
- [hexacorn "Detecting Wine via internal and legacy APIs"](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/)
- [Apple: Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)
- [GE-Proton #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)

---

## Conventions Used

- **Confidence** tagged inline as `[confidence: high/medium/low]` where it matters
- **⚠️ VERIFIER CAUTION** marks places where adversarial fact-check downgraded, corrected, or refuted the original finding
- **macOS-specific unknowns** called out explicitly — nearly all primary evidence is from **Linux/Proton**, and Linux→macOS portability was the central risk

---

*Last updated: 2026-09-23 | Part of the Endfield_FineWine Engineering Reference*

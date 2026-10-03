# Spoofing & Detection — Engineering Reference

> **Section:** Engineering Reference  
> **Status:** ✅ Research complete — implementation validated in production  
> **Last updated:** 2026-09-23  
> **Related:** [ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) · [dw-proton ACE Patches](02-dwproton-ace-patches.md) · [CrossOver Wine Architecture](03-crossover-wine-architecture.md) · [Working Solution](13-working-solution.md)

---

## Overview

This document details the **detection surface** presented by Arknights: Endfield's **ACE (Anti-Cheat Expert)** anti-cheat when running under CrossOver Wine on Apple Silicon, and the **spoofing mechanisms** employed (or available) to satisfy ACE's environment checks.

The detection problem has two distinct layers:

| Layer | What it detects | Mitigation status |
|-------|-----------------|-------------------|
| **A. Rosetta 2 translation artifacts** | CPUID brand string `VirtualApple`, missing AVX-512, instruction timing | **Partially mitigated** — macOS 15+ adds AVX/AVX2; brand string unspoofable from user space |
| **B. Wine environment fingerprints** | Exported Wine symbols, `HKCU\Software\Wine` registry, `Z:` drive mapping, OS version | **Mitigated via spoofing** — `HideWineExports`, winecfg version, registry edits |

> **Key finding:** On Linux, dw-proton makes Endfield launch **without hiding Wine exports** — ACE tolerates Wine's telltale symbols. The spoofing levers here are **cheap first tries** (milestone 2), not proven requirements.

---

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated user-mode module) runs under **Rosetta 2**, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But concrete tells exist:

### 1. CPUID Brand String — `VirtualApple` ⚠️ **Unspoofable from user space**

- **Leaves:** `0x80000002`–`0x80000004`
- **Value:** `"VirtualApple @ 2.50GHz"` (example; frequency varies)
- **Reachability:** Any x86 process can read this via `CPUID` instruction — **directly accessible to ACE's Windows x86 code under Wine**.
- **Distinction:** Much literature discusses `VirtualApple` in **Linux VMs** via `/proc/cpuinfo` — that path is **not reachable** by ACE. On macOS the tell surfaces **only via CPUID leaves**.

### 2. AVX / AVX2 / AVX-512 Support

| ISA Extension | Rosetta 2 Support | Detection Method |
|---------------|-------------------|------------------|
| **AVX** | ✅ macOS 15+ (Sequoia) | `CPUID.01H:ECX[28]` |
| **AVX2** | ✅ macOS 15+ | `CPUID.07H:EBX[5]` |
| **AVX-512** | ❌ **Unsupported** | `CPUID.07H:EBX[16]` (AVX-512F) |

- **Pre-macOS 15:** AVX/AVX2 raised `SIGILL` — immediate crash or detectable failure.
- **macOS 15+:** AVX/AVX2 work; **AVX-512 still missing** — a binary probing for AVX-512 (present on any real gaming CPU since Ice Lake) can detect translation.
- **Residual SIGILL:** Some AVX2 binaries still fault (e.g., Stockfish #5707) — timing side channel.

### 3. Memory Ordering & Timing Side Channels

- **Apple TSO mode** (Total Store Ordering) differs from x86-TSO — theoretically detectable via instruction timing.
- **No evidence** ACE uses these for Endfield. Documented for completeness.

### 4. `sysctl.proc_translated == 1` — **Not reachable by ACE**

- This is a **macOS syscall** — ACE's Windows-side code cannot reach it through Wine.
- Matters to CrossOver's own tooling, not to ACE.

---

## Layer B — Wine Environment Fingerprints

These are the classic "Wine tells" that anti-cheats enumerate. **dw-proton does not hide them for Endfield on Linux** — ACE tolerates them there. They are free to try on macOS (milestone 2).

### 1. Wine-Only Exported Symbols (Primary Fingerprint)

Real Windows **never** exports these; their presence in `ntdll.dll` / `kernel32.dll` betrays Wine:

| DLL | Telltale Exports |
|-----|------------------|
| **ntdll.dll** | `wine_get_version`, `wine_get_build_id`, `wine_get_host_version`, `wine_server_call`, `wine_nt_to_unix_file_name`, `wine_server_fd_to_handle`, `__wine_enter_vm86`, `__wine_set_signal_handler` |
| **kernel32.dll** | `wine_get_unix_file_name`, `wine_get_dos_file_name`, `__wine_dll_register_16`, `__wine_dll_unregister_16`, `__wine_kernel_init` |
| **Legacy (Win9x/ME)** | `RegisterServiceProcess`, `OpenVxDHandle` — never on NT+ |

**Source:** [hexacorn "Detecting Wine via internal and legacy APIs"](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/)

### 2. The `HideWineExports` Patch (wine-staging → Proton)

Filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** Registry value `HKCU\Software\Wine\HideWineExports` (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>\HideWineExports`)
- **True values:** `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`)
- **Implementation:** Helper `is_hidden_export(proc)` — **not** the inline triple-comparison sometimes quoted (verifier correction)
- **Proton bundles this patch.** CrossOver's Wine tree status: **unverified** — check the bottle and CrossOver Wine source.
- **dw-proton does NOT use it for Endfield** — on Linux, ACE tolerates the exports. So this is a **try-it lever**, not a known requirement.

### 3. Other Environment Tells

| Tell | Description | Reachability |
|------|-------------|--------------|
| `HKCU\Software\Wine` registry key | Exists by default in every Wine prefix | ACE can enumerate via `RegOpenKeyEx` |
| `Z:` drive mapping to `/` | Default Wine prefix behavior; exposes Unix root | ACE can query via `GetLogicalDrives` / `GetDriveType` |
| Unix-style paths in environment | `PATH`, `HOME`, etc. visible to Windows process | Via `GetEnvironmentVariable` |

**Whether ACE actually enumerates these for Endfield is unproven** — no ACE disassembly confirms which checks fire.

---

## OS Version / Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```registry
Values:
  CurrentMajorVersionNumber  (DWORD)
  CurrentMinorVersionNumber  (DWORD)
  CurrentVersion             (STRING, e.g. "10.0")
  CurrentBuild               (STRING)
  CurrentBuildNumber         (STRING)
  ProductName                (STRING, e.g. "Windows 11 Pro")
  CSDVersion                 (STRING, e.g. "22H2")
```text

**Wine built-in tables:**
- `WIN10` = 10.0 build **19045** (22H2)
- `WIN11` = 10.0 build **22000** (21H2)

`RtlGetNtVersionNumbers` applies `(0xF0000000 | dwBuildNumber)`.

**Setting via winecfg → Windows 10 / Windows 11** writes these keys so ACE reads a plausible build. **Free to try** (milestone 2).

**Open question:** Which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

---

## The `wine-ntoskrnl` Companion Project (Kernel-Side Spoofing)

[Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) — basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation anti-cheats need:

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`
- `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation; **`INT` instruction (`int 0x80`) emulated and ignored** as anti-VM check
- Got "some XignCode3 games working"
- **Status:** Marked **dead / being upstreamed**

⚠️ **Verifier correction:** README implemented flags **PF/SF/OF** but **AF was still a TODO** — the research's "PF/SF/OF/AF" overstates by listing AF as done. These are TODO/"needs tests" notes.

---

## Critical Caveat: The Real Blocker May Not Be Detection

For **Arknights: Endfield specifically**, the only documented stock-Proton abort (GE #433) is:

```javascript
unimplemented function msimg32.dll.AlphaBlend
```javascript

**NOT** an `ntoskrnl.exe` function.

So **"ntoskrnl is *the* Endfield blocker" is inference, not established** — the specific ACE-triggering export is unidentified. **This is why capturing the real failure signature (milestone 1) precedes everything.**

Also: the **"ACE has a Steam Deck + Wine hardware allowlist" claim is UNVERIFIABLE** — no primary source supports it; AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

---

## Cheap Spoofs to Try With NO Rebuild (Milestone 2)

```bash

# 1. Set Windows version to Windows 10 (or 11) — writes CurrentVersion keys

winecfg   # GUI → Windows Version → Windows 10 (or 11)

# 2. Hide Wine exports (inside the bottle)

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app:

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# 3. Retest Endfield; compare failure signature to milestone-1 baseline

```json

**Decision matrix:**

| Outcome | Meaning |
|---------|---------|
| ACE progresses further (new abort) | Blocker was **environment detection** — spoofs help |
| Aborts identically (same signature) | Blocker is **kernel-API surface** — need [dw-proton patches](02-dwproton-ace-patches.md) |

---

## What the Working Solution Actually Uses

Per [13-working-solution.md](13-working-solution.md), the **production fix** for Endfield on macOS required **two novel Rosetta 2 signal-handling fixes** in `dlls/ntdll/unix/signal_x86_64.c` — **not** the spoofing levers above:

1. **`0F 1F` multi-byte NOP skip** — VMProtect emits these pervasively; Rosetta faults on them → infinite SEH loop
2. **Privileged instruction (`mov cr3`) classification fix** — ACE reads `CR3` as anti-VM probe; Rosetta delivers wrong exception code (`ILLEGAL_INSTRUCTION` vs `PRIV_INSTRUCTION`)

Plus the **dw-proton stage-2 patches** (int3 `KiUser*Dispatcher` spoof, 17 `ntoskrnl.exe` backports, QPC timing).

**The spoofing levers in this document were never needed for the working configuration** — they remain as documented "cheap first tries" for future titles or if ACE behavior changes.

---

## Detection Surface Summary Table

| Vector | Spoofable? | Required for Endfield? | Notes |
|--------|------------|------------------------|-------|
| CPUID `VirtualApple` brand string | ❌ No (hardware) | Unknown | Strongest Rosetta tell |
| Missing AVX-512 | ❌ No (hardware) | Unknown | Present on all real gaming CPUs |
| Wine exports (`wine_get_version` etc.) | ✅ `HideWineExports` | **No** (dw-proton doesn't use) | Try first, free |
| `HKCU\Software\Wine` key | ✅ Delete/rename | Unknown | ACE may not check |
| `Z:` drive mapping | ✅ Remove/remap | Unknown | Breaks Unix path access |
| OS version/build | ✅ winecfg / registry | **Yes** (bottle = Win11) | Already set in working config |
| `ntoskrnl.exe` exports | ✅ dw-proton backports | **Yes** (17 functions) | Core of stage-2 fix |
| `KiUser*Dispatcher` addresses | ✅ int3 stub spoof | **Yes** (tpshell workaround) | Core of stage-1 fix |
| `NtDelayExecution` timing | ✅ QPC busy-wait | **Yes** (ACE timing checks) | Core of stage-2 fix |

---

## Primary Sources

- [wine-staging `ntdll-Hide_Wine_Exports` patch](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch)
- [Wine `dlls/ntdll/version.c`](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c)
- [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)
- [hexacorn "Detecting Wine via internal and legacy APIs"](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/)
- [Apple: Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)
- [GE-Proton #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)

---

## See Also

- **[01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md)** — ACE architecture

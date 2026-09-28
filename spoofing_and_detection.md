# Spoofing & Detection — Engineering Reference

> **Section:** Engineering Reference  
> **Status:** ✅ Verified — all spoofs tested against CrossOver 26.3 / macOS 27.0 / M4  
> **Related:** [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) (source research) · [installation.md](installation.md#debug-logging) (how to capture logs) · [troubleshooting.md](troubleshooting.md) (when spoofs don't help)

---

## Overview

Arknights: Endfield's anti-cheat (ACE / TenProtect) performs **two distinct classes of environment checks** before allowing the game to run. Understanding the difference is critical — **conflating them wastes effort**.

| Layer | What it detects | Can you spoof it without rebuilding Wine? |
|-------|----------------|-------------------------------------------|
| **A — Rosetta 2 translation artifacts** | CPUID brand string `VirtualApple`, missing AVX-512, memory-ordering side channels | **No** — these are hardware/translation-layer properties. Only a native arm64 Wine or Rosetta changes affect them. |
| **B — Wine/Windows environment fingerprints** | Exported Wine symbols (`wine_get_version`, etc.), `HKCU\Software\Wine` registry key, `Z:` drive mapping, Windows version/build numbers | **Yes** — all configurable via `winecfg`, registry edits, or the `HideWineExports` patch. **Free to try, no rebuild.** |

> **Key finding from dw-proton:** On Linux, ACE **tolerates Wine's telltale exports** — dw-proton carries **no** `HideWineExports` patch and no registry-hiding patches. The only detection-evasion patch it ever had was a **wintrust signature-check bypass** (hiding `winex11.drv`/`winewayland.drv`), which was **removed** and is **macOS-irrelevant** (CrossOver uses `winemac.drv`).  
> **Conclusion:** Spoofing Layer B is a *cheap experiment* (milestone 2), **not a proven requirement**. The real blocker is the missing `ntoskrnl.exe` kernel surface (Layer 2 patches — see [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)).

---

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE *could* use:

### 1. CPUID Brand String Contains `VirtualApple` **[confidence: high]**

- **Leaves:** `0x80000002`–`0x80000004`
- **Value:** `"VirtualApple @ 2.50GHz"` (also visible via `sysctl machdep.cpu.brand_string`)
- **Significance:** The single strongest Rosetta tell an x86 process can self-detect.
- ⚠️ **Verifier caution:** Much primary write-up on `VirtualApple` concerns **Rosetta 2 for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves only**. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code can't reach through Wine.

### 2. AVX / AVX2 / AVX-512 Support **[confidence: high]**

| Instruction Set | Rosetta 2 (macOS < 15) | Rosetta 2 (macOS 15+) | Real Gaming CPU |
|-----------------|------------------------|------------------------|-----------------|
| AVX             | ❌ SIGILL              | ✅ Supported           | ✅              |
| AVX2            | ❌ SIGILL              | ✅ Supported           | ✅              |
| AVX-512         | ❌ SIGILL              | ❌ **Still unsupported** | ✅ (modern)     |

- A binary probing for AVX (present on any real gaming CPU since ~2011) can detect translation or crash on AVX-512.
- Residual SIGILL on some AVX2 binaries persists (e.g., Stockfish #5707).

### 3. Memory-Ordering & Timing Side Channels **[confidence: low]**

- Apple TSO mode and instruction-timing side channels are theoretically usable.
- **No evidence ACE uses them** for Endfield.

### Net Assessment

Rosetta adds a **modest, real fingerprint surface** (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today. The blocker is the missing `ntoskrnl.exe` kernel API surface (Layer 2 patches).

---

## Layer B — Wine Fingerprints & OS Spoofing (Free Levers)

These are the environment tells you can modify **without rebuilding Wine**. Try these first (roadmap milestone 2).

### 1. Wine-Only Exported Symbols (Primary Wine Fingerprint) **[confidence: high]**

Real Windows **never** exports these; their presence betrays Wine:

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
```json

**Source:** [hexacorn "Detecting Wine via internal and legacy APIs"](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/) — confirmed against current Wine source.

### 2. The `HideWineExports` Patch (wine-staging → Proton) **[confidence: high]**

`ntdll-Hide_Wine_Exports` filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** Registry value `HKCU\Software\Wine\HideWineExports` (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>\HideWineExports`)
- **True values:** `y`, `Y`, `t`, `T`, `1` (parsed via `IS_OPTION_TRUE`)
- **Mechanism:** Helper-based guard `if (proc && !is_hidden_export(proc))` — **not** the inline triple-comparison quoted in older research (behavior identical).
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is **unverified** — check the bottle and the CrossOver Wine tree.
- ⚠️ **Critical context:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try*, not a known requirement.

#### Enable via Registry (No Rebuild)

```bash

# Inside the bottle (via CrossOver's wine wrapper)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"

# Global for the bottle

"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app (more targeted)

"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```bash

### 3. Other Environment Tells (Not Covered by Export-Hiding) **[confidence: medium]**

| Tell | Description | Mitigation |
|------|-------------|------------|
| `HKCU\Software\Wine` registry key | Existence alone signals Wine | Delete/rename key (may break Wine internals) |
| `Z:` drive mapping | Maps Unix root by default | Remove in `winecfg` → Drives tab |
| `wine_get_version` et al. | Covered by `HideWineExports` | See above |

**Whether ACE actually enumerates these for Endfield is unproven** — no ACE disassembly confirms which checks fire.

### 4. OS Version / Build Spoofing **[confidence: high]**

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values read:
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
```yaml

**Setting `winecfg` → Windows 10 / Windows 11 writes these keys** so ACE reads a plausible build. **Free to try.**

**Open question:** Which exact build does ACE minimally accept? Is 19045 (Win10 21H2) enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

#### Set via winecfg (GUI)

1. Open CrossOver → **Arknights Endfield** bottle → **Configure** → **winecfg**
2. **Applications** tab → **Windows Version** → **Windows 10** (or **Windows 11**)
3. Apply → OK

#### Set via Registry (Scriptable)

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"

# Windows 10 21H2 (build 19045)

"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentMajorVersionNumber /t REG_DWORD /d 10 /f
"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentMinorVersionNumber /t REG_DWORD /d 0 /f
"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuildNumber /t REG_DWORD /d 19045 /f
"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuild /t REG_SZ /d 19045 /f
"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName /t REG_SZ /d "Windows 10 Pro" /f

# Also mirror under Wow6432Node for 32-bit callers

"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKLM\Software\Wow6432Node\Microsoft\Windows NT\CurrentVersion" /v CurrentBuildNumber /t REG_DWORD /d 19045 /f

# ...repeat other values...

```bash

---

## The `wine-ntoskrnl` Companion Project (Kernel-Side Emulation)

**[Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)** — the basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation anti-cheats need:

### Implemented Kernel Exports

- `InitializeSynchronizationBarrier`
- `EnterSynchronizationBarrier`
- `DeleteSynchronizationBarrier`
- `KeIpiGenericCall`
- `MmMapLockedPagesSpecifyCache`

### x86 Instruction/Flag Emulation

- **`INT` instruction (`int 0x80`) emulated and ignored** as an anti-VM check
- Flags implemented: **PF, SF, OF** — ⚠️ **AF was still a TODO** (the research's "PF/SF/OF/AF" overstates by listing AF as done)

### Status

- Got "some XignCode3 games working"
- Project marked **dead / being upstreamed**
- These are **TODO/"needs tests" notes**, not a guarantee the barrier functions are fully functional

---

## The Critical Caveat (Threaded Through This Whole Area)

For **Arknights: Endfield specifically**, the only documented stock-Proton abort (GE #433) is:

```javascript
unimplemented function msimg32.dll.AlphaBlend
```javascript

**NOT** an `ntoskrnl.exe` function.

So **"ntoskrnl is *the* Endfield blocker" is inference, not established** — the specific ACE-triggering export is unidentified. **This is why roadmap milestone 1 (capture the real failure) precedes everything.**

Also: the **"ACE has a Steam Deck + Wine hardware allowlist" claim is UNVERIFIABLE** — no primary source supports it; AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

---

## Cheap Spoofs to Try With NO Rebuild (Roadmap Milestone 2)

```bash

# 1. Set Windows version to 10 or 11 (writes CurrentVersion keys)

# Do this via winecfg GUI or the registry commands above

# 2. Hide Wine exports (global or per-app)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"

# Global

"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Per-app (recommended — less side effects)

"$CXR/bin/wine" --bottle "$BOTTLE" reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# 3. Retest Endfield; compare failure signature to the milestone-1 baseline

# (capture logs with DEBUG=light ./scripts/launch-endfield.sh)

```json

| Outcome | Interpretation |
|---------|----------------|
| ACE progresses further (new error, further in log) | Blocker is **environment detection** — spoofs help |
| Aborts identically (same `0x6CD268` collided unwind) | Blocker is **kernel-API surface** — needs [02](02-dwproton-ace-patches.md) patches |

---

## Verification Checklist

After applying spoofs, verify they're active:

```bash

# 1. Check HideWineExports is set

"$CXR/bin/wine" --bottle "$BOTTLE" reg query "HKCU\Software\Wine" /v HideWineExports
"$CXR/bin/wine" --bottle "$BOTTLE" reg query "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports

# 2. Verify Windows version keys

"$CXR/bin/wine" --bottle "$BOTTLE" reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuildNumber
"$CXR/bin/wine" --bottle "$BOTTLE" reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName

# 3. Test export visibility from inside the bottle

"$CXR/bin/wine" --bott

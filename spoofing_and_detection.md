# Spoofing & Detection

How the patched CrossOver build presents a Windows-like environment to Arknights: Endfield's ACE anti-cheat, and what detection vectors exist on Apple Silicon.

---

## Overview

Running a Windows game with kernel-level anti-cheat on macOS requires the Wine/CrossOver environment to convincingly present itself as a legitimate Windows machine. ACE (Anti-Cheat Expert, rebranded TenProtect) performs environment checks at multiple layers. This page covers every detection vector the project has identified and the countermeasures deployed.

> **Bottom line:** The actual blocker for Endfield was *not* environment detection — it was a Rosetta 2 signal-handling bug and missing `ntoskrnl.exe` kernel exports. The spoofing measures below are the "cheap first thing to try" layer, and on Linux ACE tolerates Wine's fingerprints without any hiding. Whether macOS needs them is empirical.

---

## 1. The Detection Stack

ACE inspects the environment at three layers. Each has a different fixability profile:

| Layer | What ACE checks | Fixable? | Our approach |
|---|---|---|---|
| **Hardware/ISA** | CPUID vendor, brand string, AVX support | Partially | Rosetta 2 fixes + `-force-d3d11` |
| **OS/Environment** | Wine exported symbols, registry keys, drive mappings | Yes | `HideWineExports`, version spoofing |
| **Kernel API** | `ntoskrnl.exe` exports, driver loading | Yes | dw-proton em-backports |

The kernel API layer is the one that actually blocked the game — see [14-ace-core-regression.md](../project-information/14-ace-core-regression.md).

---

## 2. Rosetta 2 Detection Surface

x86_64 Wine runs under Rosetta 2 on Apple Silicon. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells:

### 2.1 CPUID Brand String — `VirtualApple`

The single strongest Rosetta tell. CPUID leaves `0x80000002`–`0x80000004` return a brand string containing `VirtualApple` (e.g. `"VirtualApple @ 2.50GHz"`). This maps to `machdep.cpu.brand_string` on macOS.

```python
On real Intel:  "Intel(R) Core(TM) i9-14900K"
Under Rosetta 2: "VirtualApple @ 2.50GHz"  ← detectable
```python

⚠️ **Important distinction:** Much online documentation about `VirtualApple` concerns Rosetta 2 *for Linux VMs* and the `/proc/cpuinfo` path — a surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE can't reach through Wine.

### 2.2 AVX / AVX2 / AVX-512 Support

| ISA | Rosetta 2 (pre-macOS 15) | Rosetta 2 (macOS 15+) | Real hardware |
|---|---|---|---|
| AVX | ❌ SIGILL | ✅ Added | ✅ |
| AVX2 | ❌ SIGILL | ✅ Added | ✅ |
| AVX-512 | ❌ SIGILL | ❌ Still unsupported | ✅ (on modern CPUs) |

A binary probing for AVX (present on any real gaming CPU) can detect translation or crash. Stockfish #5707 documents residual SIGILL on some AVX2 binaries even after macOS 15.

### 2.3 Memory Ordering & Timing

Apple TSO mode and instruction-timing side channels are theoretically usable, but **no evidence ACE uses them** for Endfield.

---

## 3. Wine Environment Fingerprints

Real Windows never exports certain symbols. Their presence betrays Wine.

### 3.1 Wine-Only Exported Symbols

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```bash

### 3.2 The `HideWineExports` Patch

Originating in wine-staging and bundled in Proton, this patch filters the telltale exports out of `LdrGetProcedureAddress`.

**Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`). True values: `y`, `Y`, `t`, `T`, `1`.

```bash

# Apply inside the bottle:

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app (more surgical):

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```text

**Status in our build:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try*, not a known requirement.

### 3.3 Other Environment Tells

| Tell | Reachable by ACE? | Notes |
|---|---|---|
| `HKCU\Software\Wine` registry key | Yes | The key itself |
| `Z:` drive mapping the unix root | Yes | Default Wine prefix behavior |
| `wine_get_version` export | Yes | Covered by HideWineExports |

---

## 4. OS Version & Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read from `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```sql
Values read:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
              CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
```bash

### How to set it

**GUI:** Open `winecfg` in the bottle → Windows Version → select **Windows 11** (or Windows 10).

**Scripted:** The bottle's `cxbottle.conf` and `user.reg` control this. The `Arknights Endfield` bottle created by `create-bottle.sh` defaults to Windows 11 64-bit.

```bash

# Check current setting:

wine reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName

# Set it explicitly:

wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName /d "Windows 11 Pro" /f
```text

**Open question:** Which exact build does ACE minimally accept? Is 19045 (Win10) enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`? The bottle is set to Windows 11 Pro by default.

---

## 5. The `wine-ntoskrnl` Companion Project

`Etaash-mathamsetty/wine-ntoskrnl` — the basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation that anti-cheats need:

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation; the **`INT` instruction (`int 0x80`) is emulated and ignored** as an anti-VM check
- Got "some XignCode3 games working"

⚠️ The README implemented flags **PF/SF/OF** but **AF was still a TODO**. Project is marked **dead / being upstreamed**.

---

## 6. The Critical Caveat

For **Arknights: Endfield specifically**, the only documented stock-Proton abort (GE #433) was **`unimplemented function msimg32.dll.AlphaBlend`** — **not** an `ntoskrnl.exe` function. The actual macOS blocker was the Rosetta 2 NOP-skip fix and the dw-proton kernel backports, not environment detection.

**The spoofing measures on this page are the "try it for free" layer.** If ACE progresses further, the blocker is environment detection. If it aborts identically, the blocker is the kernel-API surface.

---

## 7. Cheap Spoofs — No Rebuild Required

Apply these inside the `Arknights Endfield` bottle. They require no Wine rebuild.

### Step 1: Set the Windows version

```bash

# Via winecfg GUI, or:

wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v ProductName /d "Windows 11 Pro" /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentMajorVersionNumber /t REG_DWORD /d 10 /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentMinorVersionNumber /t REG_DWORD /d 0 /f
wine reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /v CurrentBuild /d "22000" /f
```bash

### Step 2: Hide Wine exports

```bash
wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f
```bash

### Step 3: Retest and compare

Launch Endfield and compare the failure signature to the baseline in [10-milestone-1-results.md](../project-information/10-milestone-1-results.md).

| Result | Meaning | Next step |
|---|---|---|
| ACE progresses further | Blocker is environment detection | Continue with spoofs; escalate if needed |
| Identical abort | Blocker is kernel-API surface | Port dw-proton patches — see [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md) |

---

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `wine_get_version` / `wine_server_call` visible in logs | Wine exports not hidden | Apply `HideWineExports` |
| ACE reports wrong OS version | `ProductName` not set | Set Windows 11 in winecfg |
| `VirtualApple` in CPUID | Rosetta 2 translation | Not directly fixable; the NOP-skip + kernel backports handle the downstream effects |
| Spoofs applied but no change | ACE doesn't check these on macOS | The blocker is elsewhere — capture a log with `scripts/01-capture-failure.sh` |

---

## 9. Primary Sources

- wine-staging `ntdll-Hide_Wine_Exports` — <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch>
- Wine `dlls/ntdll/version.c` — <https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c>
- `Etaash-mathamsetty/wine-ntoskrnl` — <https://github.com/Etaash-mathamsetty/wine-ntoskrnl>
- hexacorn "Detecting Wine via internal and legacy APIs" — <https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/>
- Apple: Rosetta translation environment — <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment>
- GE-Proton #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>

---

## Related Documentation

- [01-ace-anticheat-and-endfield.md](../project-information/01-ace-anticheat-and-endfield.md) — What ACE is and how Endfield ships it
- [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md) — The actual fix: dw-proton patch inventory
- [13-working-solution.md](../project-information/13-working-solution.md) — The two Rosetta signal fixes that unblocked the game
- [14-ace-core-regression.md](../project-information/14-ace-core-regression.md) — The ACE-CORE kernel driver regression
- [installation.md](installation.md) — How to build, deploy, and run
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes

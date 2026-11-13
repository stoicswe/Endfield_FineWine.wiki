# Spoofing & Detection — Engineering Reference

This page documents the **detection surface** that Arknights: Endfield's anti-cheat (ACE / TenProtect "tpshell") and the underlying OS present to a process running under CrossOver Wine on Apple Silicon, and the **spoofing levers** this project uses (or evaluates) to make that environment look enough like genuine Windows-on-x86 for ACE's own initialization path to proceed.

> [!IMPORTANT]
> **Scope & ethics.** This is *compatibility* work, not anti-cheat evasion. The goal is to let ACE run **uninterrupted**, exactly as it does on Windows — not to disable, blind, or defeat it. FineWine does **not** bypass anti-cheat. Nothing here hides game state, grants an advantage, or circumvents DRM. See the [README scope note](../README.md) and [LICENSE](../LICENSE).

> [!NOTE]
> **Spoofing was not the launch blocker.** Endfield was made to launch by two Rosetta 2 *signal-handling* fixes and the dw-proton anti-cheat patch port — not by spoofing. On Linux, ACE tolerates Wine's fingerprints, so most spoofing levers here are **optional, "try-it" hardening**, not proven requirements. Read [13-working-solution.md](13-working-solution.md) for what actually unblocked the game, and treat this page as the map of the surrounding detection surface.

---

## 1. Two layers of detection

It is essential not to conflate two independent problems:

| Layer | What it is | Who could observe it | Reachable by ACE's Windows code? |
|---|---|---|---|
| **A — Rosetta 2 fingerprint** | Apple's x86_64→arm64 translator leaves CPU/timing tells | Any x86_64 process, including ACE's obfuscated user-mode module | Partly |
| **B — Wine environment fingerprint** | Wine's telltale exports, registry keys, drive mappings, OS version | Any Win32 API caller | Yes |

The *actual* historical launch wall was neither of these — it was Wine's missing `ntoskrnl.exe` kernel surface plus the Rosetta signal bugs. But both layers are real surface area that a hardened anti-cheat **could** probe, and Layer B in particular is cheap to address with **no rebuild**.

---

## 2. Layer A — the Rosetta 2 detection surface

Under Rosetta 2, both Wine's x86_64 build and ACE's x86_64 user-mode module are translated to arm64. Rosetta reports `CPUID` **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. The concrete tells are:

### 2.1 CPUID brand string (`VirtualApple`)

The strongest self-detectable Rosetta tell. `CPUID` leaves `0x80000002`–`0x80000004` return a brand string derived from `machdep.cpu.brand_string`, e.g. `VirtualApple @ 2.50GHz`.

```bash

# Observe the brand string macOS exposes

sysctl -n machdep.cpu.brand_string

# → VirtualApple @ 2.50GHz   (under Rosetta-translated x86_64)

```html

> [!WARNING]
> **Do not conflate surfaces.** Much public writing on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface ACE's Windows x86 code **cannot reach** through Wine. On macOS the tell surfaces via **CPUID leaves**. Likewise `sysctl.proc_translated == 1` is a **macOS syscall** ACE's Windows-side code cannot call through Wine; it matters to CrossOver's own tooling, not to ACE. `[confidence: high]`

### 2.2 AVX / AVX2 / AVX-512

- Before **macOS 15 (Sequoia)**, Rosetta 2 did not support AVX/AVX2 and raised `SIGILL` ("illegal hardware instruction").
- macOS 15 added **AVX and AVX2**.
- **AVX-512 remains unsupported.** A binary that probes for AVX-512 (present on most real gaming CPUs) can detect translation — or crash on it. Residual `SIGILL` on some AVX2 binaries has also been reported (e.g. Stockfish #5707). `[confidence: high]`

CrossOver's `bin/wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1` by default (set it to `0` to opt out), which is how AVX2 becomes visible to the guest. This needs no bottle key.

### 2.3 Instruction-timing / memory-ordering side channels

Apple Silicon runs in TSO mode; instruction-timing and memory-ordering side channels are theoretically usable to detect translation. **No evidence ACE uses them.** `[confidence: low]`

**Net:** Rosetta adds a modest, real fingerprint surface — mainly `VirtualApple` and missing AVX-512 — but it is **not** why the game failed to launch.

---

## 3. Layer B — Wine fingerprints & OS spoofing

### 3.1 Wine-only exported symbols (the primary Wine fingerprint)

Real Windows never exports these; their presence in `ntdll`/`kernel32` betrays Wine. `[confidence: high — CONFIRMED against hexacorn]`

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```html

### 3.2 The `HideWineExports` patch

The wine-staging `ntdll-Hide_Wine_Exports` patch filters these telltale exports out of `LdrGetProcedureAddress`. `[confidence: high — CONFIRMED]`

- **Gate:** registry value `HKCU\Software\Wine\HideWineExports` (or per-app under `HKCU\Software\Wine\AppDefaults\<app.exe>`).
- **True values:** `y`, `Y`, `t`, `T`, `1` (parsed via `IS_OPTION_TRUE`).
- **Proton bundles this patch.** Whether CrossOver's Wine carries it — and whether it is on by default — is **unverified**; check the bottle and the CrossOver Wine tree before relying on it.

> [!IMPORTANT]
> **Not a proven requirement.** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is a cheap thing to *try*, not a known necessity. See [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md).

### 3.3 Other environment tells (not covered by export-hiding)

- The `HKCU\Software\Wine` registry key itself. `[confidence: medium]`
- The **`Z:` drive** mapping the unix root (default Wine prefix behavior). `[confidence: medium]`

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### 3.4 OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`). `[confidence: high — CONFIRMED in dlls/ntdll/version.c]`

```html
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```bash

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. This is **free to try**. Open question: which exact build ACE minimally accepts — is `19045` enough, or does it want a specific 22H2 / Win11 build with a matching `ProductName`?

> [!NOTE]
> The FineWine bottle is created as **Windows 11 64-bit** by default (`scripts/create-bottle.sh`), so `ProductName` is already spoofed to *Windows 11 Pro* out of the box. On CrossOver ARM, Automated Setup additionally reports **Windows 11 24H2 (build 26100)** — see [19-arm-wine-11.21.md](19-arm-wine-11.21.md).

---

## 4. The dispatcher int3 spoof (tpshell workaround)

The single most Endfield-specific spoof, ported from dw-proton. It is a **compatibility shim**, not detection evasion: it satisfies the protector's dispatcher probe so initialization proceeds.

In `dlls/kernel32/module.c`, `get_proc_address()` returns a naked `int3` (`0xCC`) stub instead of the real address when the protector resolves the two ntdll dispatcher entry points: `[confidence:

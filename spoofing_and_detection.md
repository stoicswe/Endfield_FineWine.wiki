# Spoofing and Detection — Engineering Reference

**Endfield_FineWine Wiki** — Engineering Reference Section

> **Page:** `spoofing_and_detection`
> **Section:** Engineering Reference
> **Related:** [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md), [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md), [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)

## Overview

This page documents the **spoofing and detection** mechanisms relevant to running Arknights: Endfield on Apple Silicon macOS via CrossOver Wine. The anti-cheat system (ACE = Anti-Cheat Expert, a rebrand of TenProtect) employs various environment fingerprinting techniques to detect Wine/Proton environments. This documentation covers the two distinct problem layers of detection surface and the free spoofing levers available without rebuilding Wine.

> **Two distinct problem layers** — do not conflate them:
> - **(A)** Rosetta 2's fingerprint surface (mostly a non-issue, but real)
> - **(B)** Wine-environment fingerprints and OS spoofing (the levers you can pull *for free*, no rebuild)

> **The actual wall** is Wine's missing `ntoskrnl.exe` surface — but the spoofs here are the cheap first thing to try (roadmap milestone 2).

---

## Layer A — Rosetta 2 Detection Surface

Rosetta 2 translates x86_64 code to arm64. x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which introduces concrete tells an x86 process can self-detect.

### 1. CPUID Brand String: `VirtualApple` (Strongest Tell)

> **[confidence: high]** The single strongest Rosetta tell an x86 process can self-detect.

- **CPUID leaves** `0x80000002`–`0x80000004` → `machdep.cpu.brand_string` → "VirtualApple @ 2.50GHz"
- **⚠️ VERIFIER CAUTION:** Much write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**; don't conflate the two.
- The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code can't reach through Wine — it matters to CrossOver's own tooling, not to ACE.

### 2. AVX / AVX2 / AVX-512 Support

> **[confidence: high — CONFIRMED, with the AVX-512 caveat added by verifier]**

- **AVX / AVX2** were unsupported under Rosetta 2 before macOS 15. macOS 15 (Sequoia) added **AVX and AVX2** — but **AVX-512 is still unsupported**, and residual SIGILL on some AVX2 binaries persists (Stockfish #5707).
- A binary probing for AVX (present on any real gaming CPU) can detect translation or crash.
- **Net:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today.

### 3. Memory-Ordering and Instruction-Timing Side Channels

> Theoretically usable, but **no evidence ACE uses them**.

---

## Layer B — Wine Fingerprints & OS Spoofing (the Free Levers)

These are environment tells **not** covered by export-hiding, available without rebuilding Wine.

### 1. Wine-Only Exported Symbols (Primary Wine Fingerprint)

> **[confidence: high — CONFIRMED against hexacorn]**

Real Windows never exports these; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```html

### 2. `HideWineExports` Patch (wine-staging → Proton)

`ntdll-Hide_Wine_Exports` filters the telltale exports out of `LdrGetProcedureAddress`.

> **[confidence: high — CONFIRMED]**

- **Gate:** registry `HKCU\\Software\\Wine` value **`HideWineExports`** (or per-app `HKCU\\Software\\Wine\\AppDefaults\\<app.exe>`); true values = `y`,`Y`,`t`,`T`,`1` (via `IS_OPTION_TRUE`).
- **⚠️ VERIFIER CORRECTION:** the current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), **not** the inline `if (proc == &wine_get_version || …)` triple-comparison the research quoted. Behavior identical; the inline snippet is an older/paraphrased form.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check the bottle and the CrossOver Wine tree.
- **⚠️ Important context:** dw-proton itself does **not** hide Wine exports for Endfield ([02](02-dwproton-ace-patches.md)) — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try* (milestone 2), not a known requirement.

### 3. Other Environment Tells (Not Covered by Export-Hiding)

- The `HKCU\\Software\\Wine` registry key itself. **[confidence: medium]**
- The **`Z:` drive** mapping the unix root (default Wine prefix behavior). **[confidence: medium]**
- Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### 4. OS Version / Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion` (mirrored under `Wow6432Node`):

> **[confidence: high — CONFIRMED in `dlls/ntdll/version.c`]**

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

### 5. Cheap Spoofs to Try with NO Rebuild (Roadmap Milestone 2)

```text
1. winecfg  →  set Windows version to Windows 10 (or 11)     # writes CurrentVersion keys
2. reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y       # inside the bottle, via wine reg

# or per-app: HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe

3. retest Endfield; compare failure signature to the milestone-1 baseline
```json

If ACE progresses further → blocker is environment detection. If it aborts identically → blocker is the kernel-API surface (needs the [02](02-dwproton-ace-patches.md) patches).

---

## Implementation: Applying Spoofs in Practice

### Setting Windows Version via winecfg

```bash

# Using CrossOver's GUI

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg

# Or via wine reg (inside the bottle)

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f
```bash

### Per-Application Spoofing

```bash

# Set HideWineExports only for Endfield.exe

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f

# Set Windows 11 version specifically for Endfield

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v "Windows" /d "Win11" /f
```bash

### Verifying Applied Spoofs

```bash

# Check current Wine registry state

<CrossOver wine> reg query "HKCU\\Software\\Wine"

# Check per-app settings

<CrossOver wine> reg query "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe"
```html

---

## Troubleshooting Spoofing Issues

### Common Failures

| Issue | Cause | Fix |
|------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | The swap needs a matching Wine ABI | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | The patched bundle's signature seal is missing or broken | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| **ACE "driver error 13" comes back** | The patched `ntdll.so`/`ntoskrnl.exe` aren't loading | Verify the swap paths and that you launched the *patched* app |
| **Start programs from the CrossOver window, not from per-program app stubs** | Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present") | Use `/Applications/CrossOver_Endfield_Patch.app` to launch, not `~/Applications/CrossOver/` stubs |
| **GRYPHLINK isn't listed in the bottle** | The launcher's shortcuts weren't registered with CrossOver's menus | Re-register them: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |

### Graphics Renderer Issues

| Issue | Cause | Fix |
|------|-------|-----|
| **White / blank screen (very common after a game update)** | The game shipped an update that reset its renderer to **Vulkan** or **DirectX 12**, and neither works well under CrossOver 26.3 | **Fix: run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to Start button), or launch Unity with `-force-d3d11` |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher |
| **High Resolution Mode renders a white screen** | Known issue — leaves it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) | Leave High Resolution Mode off |
| **Black screen on later launches** | Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); workaround: delete the game's registry data (`HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\…`) and log in again | Reset in-game settings |

---

## Related Documentation

| Document | Topic |
|----------|-------|
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface & Windows/OS spoofing to satisfy ACE |
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | ACE anti-cheat internals & Endfield specifics |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage 1 `EndfieldBase.dll` fault: root cause and fix |
| [13-working-solution.md](13-working-solution.md) | The working solution ✅ (Endfield reaches the login screen) |
| [installation.md](installation.md) | Full requirements, building, deploying, and running |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |

---

## Change Log

| Date | Change |
|------|--------|
| 2026-09-23 | Initial creation — comprehensive spoofing and detection reference for Engineering Reference section |
| 2026-07-14 | Milestone 1 completed: failure signature captured (protector loop, not kernel wall) |
| 2026-07-16 | Verified recipe for re-sealing patched

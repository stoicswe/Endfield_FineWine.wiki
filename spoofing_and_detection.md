# Spoofing & Detection

Engineering reference for hiding Wine and the Rosetta 2 translation layer from game anti-cheat and protection systems, with a focus on Arknights: Endfield's ACE anti-cheat and TenProtect/VMProtect protectors.

> [!NOTE]
> This page is part of the **Engineering Reference** section. It documents detection surfaces and spoofing techniques used by the FineWine Patcher path (patched CrossOver 26.3). The standalone FineWine app uses its own ARM64 Wine runtime with FEX and does not rely on Rosetta 2 spoofing; see [finewine-app/README.md](../finewine-app/README.md).

> [!WARNING]
> Spoofing is compatibility work, not anti-cheat circumvention. The goal is to let the game's own anti-cheat services run uninterrupted in an unsupported configuration. Running a game this way may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Contents

- [Overview](#overview)
- [Layer A — Rosetta 2 Detection Surface](#layer-a---rosetta-2-detection-surface)
- [Layer B — Wine Fingerprints & OS Spoofing](#layer-b---wine-fingerprints--os-spoofing)
- [ACE-Specific Considerations](#ace-specific-considerations)
- [Practical Implementation](#practical-implementation)
- [Code Examples](#code-examples)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [Ethics & Scope](#ethics--scope)

---

## Overview

FineWine runs Windows games on Apple Silicon through two different architectures:

| Path | CPU translation | Spoofing relevance |
|------|----------------|-------------------|
| **FineWine (standalone)** | ARM64 Wine + FEX (no Rosetta 2) | Minimal; x64 code runs under FEX emulation |
| **FineWine Patcher** | x86_64 Wine under Rosetta 2 | **High**; Rosetta 2 and Wine fingerprints must be managed |

On the patched-CrossOver path, every x86_64 instruction block is translated by Apple's Rosetta 2 before reaching the ARM CPU. Games and their protectors can detect this translation layer, and Wine itself exposes symbols and registry keys that betray its presence. This page documents both detection surfaces and the spoofs used to reduce them.

The mental model is **two layers**:

1. **Layer A — Rosetta 2 detection surface**: tells the game it is running under translation.
2. **Layer B — Wine fingerprints & OS spoofing**: tells the game it is running under Wine rather than native Windows.

> [!TIP]
> The actual wall that stopped Endfield on macOS was not detection but two Rosetta 2 fault-delivery bugs (a plain-NOP fault and a mis-classified privileged instruction), fixed in [`patches/x64/stage1-macos/`](../../patches/x64/stage1-macos/). Spoofing is the **cheap first lever** (roadmap milestone 2), not a substitute for those fixes.

---

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. However, there are concrete tells ACE *could* use:

### 1. CPUID brand string: `VirtualApple`

CPUID leaves `0x80000002`–`0x80000004` return a brand string containing `VirtualApple` (e.g. `VirtualApple @ 2.50GHz`). This is the single strongest Rosetta tell an x86 process can self-detect.

> [!WARNING]
> Much primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**; do not conflate the two. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code cannot reach through Wine.

### 2. AVX / AVX2 / AVX-512 support

Before macOS 15 (Sequoia), Rosetta 2 did not support AVX/AVX2, raising `SIGILL` ("illegal hardware instruction"). macOS 15 added **AVX and AVX2**, but **AVX-512 is still unsupported**, and residual SIGILL on some AVX2 binaries persists.

A binary probing for AVX (present on any real gaming CPU) can detect translation or crash.

> [!NOTE]
> Confirmed: AVX-512 remains unsupported under Rosetta 2. AVX/AVX2 are supported on macOS 15+.

### 3. Memory ordering and timing side channels

Apple TSO mode and instruction-timing side channels are theoretically usable for detection, but **no evidence ACE uses them**.

### Summary table

| Tell | Severity | Reachable by ACE under Wine? | Mitigation |
|------|----------|------------------------------|------------|
| `VirtualApple` CPUID brand | High | Yes (CPUID leaves) | None practical at the Wine layer |
| Missing AVX-512 | Medium | Yes (CPUID feature bits) | None practical |
| AVX/AVX2 SIGILL (pre-15) | High | Yes | Upgrade to macOS 15+ |
| `sysctl.proc_translated` | High | **No** (macOS syscall) | N/A |
| Memory-ordering side channels | Low | Unproven | None |

> [!NOTE]
> Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why Endfield fails to launch on stock CrossOver.

---

## Layer B — Wine Fingerprints & OS Spoofing

Real Windows never exports certain symbols; their presence betrays Wine. These are the **primary Wine fingerprints**:

### Wine-only exported symbols

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler

kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init

legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```python

### The `HideWineExports` patch (wine-staging → Proton)

`ntdll-Hide_Wine_Exports` filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`).
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it is on by default, is unverified — check the bottle and the CrossOver Wine tree.
- **Important context:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it is a cheap thing to *try* (milestone 2), not a known requirement.

### Other environment tells (not covered by export-hiding)

| Tell | Confidence | Notes |
|------|------------|-------|
| The `HKCU\Software\Wine` registry key itself | Medium | May be enumerated by protectors |
| The `Z:` drive mapping the Unix root | Medium | Default Wine prefix behavior |
| `wine_get_version` and siblings | High | Filtered by `HideWineExports` |

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion

Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

---

## ACE-Specific Considerations

ACE (Anti-Cheat Expert, Tencent's rebrand of TenProtect/"TP") ships a Windows **kernel driver** (`ACE-BASE.sys`) plus **user-mode** components (`ACE-Service64.exe`, `ACE-Setup64.exe`, `ACE-Base64.dll`).

### What Wine cannot do

- **Wine cannot load a real Windows kernel driver.** Any ACE title that *hard-requires* the `.sys` driver is a dead end under Wine/CrossOver.
- PCGamingWiki documents that **some** ACE titles ship a **user-mode-only variant** of ACE that runs on Wine Staging 10.5+.

### What Endfield does

Endfield launches under dw-proton with no real kernel driver, which means its live ACE takes the **user-mode-capable path** — but that user-mode code still calls into `ntoskrnl.exe` kernel APIs that stock Wine leaves unimplemented, and it probes the environment to detect Wine.

### Process tree (observed under Wine)

Endfield spawns, among others:
- `QtWebEngineProcess.exe` (Qt WebEngine, Chromium-based)
- `CefViewWing.exe` (Chromium Embedded Framework)
- `ACE-Service64.exe` / `ACE-Setup64.exe`

The launcher is `Program Files/GRYPHLINK/Launcher.exe`; the game is `Endfield.exe`; a shipping game binary named **`EM-Win64-Shipping.exe`** also appears (this matters for the int3 gate — see [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md)).

### What actually makes it launch under Wine

GE-Proton's maintainer identified the fix as dw-proton commit `b816be489049a10453b470c6a12dcf552ea41773` — "4 misc patches imported from upstream wine":

1. **int3-stub `GetProcAddress` hack** (`dlls/kernel32/module.c`): return a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`. ACE resolves these ntdll dispatcher entry points to install hooks / detect the environment; the int3 stub defuses that.
  - **Guarded by `#ifdef __x86_64__`.** This is the pivotal macOS caveat: the hack only compiles into an **x86_64** Wine build. A native arm64 CrossOver Wine would **not** contain it; an x86_64 Wine under Rosetta 2 **would**.
  - Gated by `needs_int3_hack()`, matching a process whose image name ends in **`Endfield.exe` OR `EM-Win64-Shipping.exe`**, or force-enabled with **`PROTON_ENABLE_INT3_HACK=1`**.
2. **`ntoskrnl.exe` backports** (the "em-backports" set): implement/stub the kernel functions ACE calls.
3. **`NtDelayExecution` QPC reimplementation** (`dlls/ntdll/unix/sync.c`): relative waits computed via `NtQueryPerformanceCounter`, for timing-sensitive applications.
4. The "fourth" patch was a **wintrust signature-check bypass** (`wintrust-Prevent-checking-if-winex11-winewayland-are-signed`). It was **real but has since been removed** from the tree, and is **macOS-irrelevant** anyway (it targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv`).

### Endfield timeline of breakage

- A **late-January-2026 Endfield update** changed ACE behavior and broke the game on GE-Proton and stock proton-experimental, while it **kept working on dw-proton** (which carries the anti-cheat patches; GE does not).
- One GE-Proton-10-29/10-30 user reported `unimplemented function msimg32.dll.AlphaBlend`. This may be a separate GE-only regression, not the core anti-cheat blocker — **this ambiguity is why capturing the real macOS failure signature is experiment #1.**

---

## Practical Implementation

The following spoofs require **no rebuild** and can be applied inside an existing bottle:

### Step 1: Set the Windows version

```bash

# Launch winecfg for the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg --bottle "Arknights Endfield"
```bash

In the GUI, set **Windows Version → Windows 10** (or Windows 11). This writes `CurrentVersion`, `CurrentBuild`, `CurrentBuildNumber`, `ProductName`, and `CSDVersion` under `HKLM\Software\Microsoft\Windows NT\CurrentVersion`.

### Step 2: Hide Wine exports

```bash

# Global for the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Per-app (Endfield only)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```json

### Step 3: Retest and compare

Launch Endfield and compare the failure signature to the baseline captured in [10-milestone-1-results.md](../project-information/10-milestone-1-results.md):

| Result | Interpretation |
|--------|---------------|
| ACE gets further | Blocker is environment detection — spoofs help |
| Aborts identically | Blocker is the kernel-API surface — needs the [02

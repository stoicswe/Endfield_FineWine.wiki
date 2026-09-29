# Spoofing & Detection

> **Engineering Reference** — Techniques and levers for satisfying ACE (Anti-Cheat Endfield) by spoofing the environment while running under CrossOver Wine on Apple Silicon.

---

## Table of Contents

1. [Overview](#overview)
2. [The Spoofing Landscape](#the-spoofing-landscape)
3. [Layer A — Rosetta 2 Detection Surface](#layer-a--rosetta-2-detection-surface)
4. [Layer B — Wine Environment Fingerprints](#layer-b--wine-environment-fingerprints)
5. [OS Version & Build Spoofing](#os-version--build-spoofing)
6. [Wine Export Hiding](#wine-export-hiding)
7. [Registry & Filesystem Spoofing](#registry--filesystem-spoofing)
8. [Practical Spoofing Recipes](#practical-spoofing-recipes)
9. [Integration with the Patch Pipeline](#integration-with-the-patch-pipeline)
10. [Troubleshooting](#troubleshooting)
11. [Reference](#reference)

---

## Overview

This document covers the **detection surface** that ACE (Anti-Cheat Expert, a rebrand of TenProtect) may use to identify that Endfield is running under Wine on macOS, and the **spoofing levers** available to satisfy it. It is organized into two distinct layers — do not conflate them:

- **Layer A:** Rosetta 2's fingerprint surface (mostly a non-issue, but real)
- **Layer B:** Wine-environment fingerprints and OS spoofing (the levers you can pull *for free*, no rebuild required)

> **Critical context:** The *actual* wall is Wine's missing `ntoskrnl.exe` kernel surface — addressed by the [dw-proton ACE patches](02-dwproton-ace-patches.md). The spoofs here are the **cheap first thing to try** before any build effort. They are not proven necessary for Endfield specifically, but they are low-cost and worth applying.

---

## The Spoofing Landscape

```text
┌─────────────────────────────────────────────────────────┐
│                    ACE Detection Surface                 │
├─────────────────┬───────────────────────────────────────┤
│   Layer A       │   Layer B                             │
│  Rosetta 2      │   Wine Environment                    │
│  fingerprints   │   fingerprints + OS spoofing          │
├─────────────────┼───────────────────────────────────────┤
│ • VirtualApple  │ • Wine-exported symbols               │
│   CPUID brand   │   (wine_get_version, etc.)            │
│ • AVX-512       │ • HKCU\Software\Wine registry key     │
│   unsupported   │ • Z: drive (unix root mapping)        │
│ • Memory order  │ • OS version/build spoofing           │
│ • Timing side   │ • HideWineExports patch               │
│   channels      │                                       │
└─────────────────┴───────────────────────────────────────┘
         │                       │
         ▼                       ▼
  [confidence: high]     [confidence: high — CONFIRMED]
  Mostly non-issue       Free levers, try first
```yaml

**Key principle:** Layer A spoofs require **no rebuild** — they're about configuration. Layer B export-hiding requires a patched `ntdll.so` (the `HideWineExports` patch from wine-staging → Proton). Both are cheap relative to the full dw-proton port.

---

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE *could* use:

### 1. CPUID Brand String: `VirtualApple`

CPUID leaves `0x80000002`–`0x80000004` report the brand string as `"VirtualApple @ 2.50GHz"` (accessible via `machdep.cpu.brand_string`). **This is the single strongest Rosetta tell** an x86 process can self-detect.

```c
// Example: what an x86 process sees via CPUID
char brand[49] = {0};
// CPUID leaf 0x80000002, 0x80000003, 0x80000004
// Returns: "VirtualApple @ 2.50GHz\0..."
```html

> ⚠️ **Verifier caution:** Much readily-available primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code can't reach through Wine — it matters to CrossOver's own tooling, not to ACE.

### 2. AVX / AVX2 / AVX-512 Support

| Instruction Set | macOS < 15 | macOS 15+ (Sequoia) |
|----------------|-----------|---------------------|
| AVX            | ❌ SIGILL | ✅ Supported         |
| AVX2           | ❌ SIGILL | ✅ Supported         |
| AVX-512        | ❌ SIGILL | ❌ **Still unsupported** |

A binary probing for AVX (present on any real gaming CPU) can detect translation or crash. macOS 15 added AVX and AVX2, but **AVX-512 remains unsupported**, and residual SIGILL on some AVX2 binaries persists.

```bash

# CrossOver's wine wrapper automatically sets this:

export ROSETTA_ADVERTISE_AVX=1

# No manual action needed — the wrapper handles it

```json

### 3. Memory Ordering & Timing

Apple TSO mode and instruction-timing side channels are theoretically usable, but **no evidence ACE uses them** for Endfield.

**Net assessment:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today. The primary blocker is the Wine kernel-API surface.

---

## Layer B — Wine Environment Fingerprints

### Wine-Only Exported Symbols

Real Windows never exports these symbols. Their presence in the PE export table betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```html

These are detectable via `GetProcAddress` / `LdrGetProcedureAddress` by any user-mode anti-cheat.

### The `HideWineExports` Patch

The wine-staging `ntdll-Hide_Wine_Exports` patch (bundled in Proton) filters these telltale exports out of `LdrGetProcedureAddress`.

**Gate:** Registry value `HKCU\Software\Wine` → `HideWineExports` (or per-app: `HKCU\Software\Wine\<app.exe>`). True values: `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`).

```c
// From wine-staging: the guard is helper-based
if (proc && !is_hidden_export(proc))
{
    // normal export resolution
}
```python

> ⚠️ **Verifier correction:** The current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), **not** the inline triple-comparison the research originally quoted. Behavior is identical.

**Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check your bottle and the CrossOver Wine tree.

> ⚠️ **Important context:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try*, not a known requirement.

### Other Environment Tells (Not Covered by Export-Hiding)

| Tell | Confidence | Notes |
|------|-----------|-------|
| `HKCU\Software\Wine` registry key itself | medium | ACE could enumerate this |
| `Z:` drive mapping the unix root | medium | Default Wine prefix behavior |
| Wine's `ntdll.dll` PE header timestamps | low | Less likely to be checked |

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

---

## OS Version & Build Spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read from the registry:

```text
HKLM\Software\Microsoft\Windows NT\CurrentVersion
(mirrored under Wow6432Node)
```text

**Values read:**
```text
CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
```text

**Wine's built-in tables:**
```text
WIN10 = 10.0 build 19045
WIN11 = 10.0 build 22000
```yaml

`RtlGetNtVersionNumbers` applies `(0xF0000000 | dwBuildNumber)`.

### Applying OS Spoofing (No Rebuild)

**Via winecfg GUI:**
1. Open CrossOver → select the **Arknights Endfield** bottle
2. Right-click → **Configure Wine** → **winecfg**
3. **Windows Version** tab → select **Windows 10** or **Windows 11**
4. Click **Apply** → **OK**

**Via registry (command line):**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg \
  add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v ProductName /d "Windows 11 Pro" /f
"$CXR/bin/wine" --bottle "Arknights Endfield" reg \
  add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentBuildNumber /d 22000 /f
```bash

**Open question:** Which exact build does ACE minimally accept? Is 19045 (Win10) enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`? Try Windows 11 first, fall back to Windows 10 if needed.

---

## Wine Export Hiding

### Apply via Registry (No Rebuild)

```bash

# Globally for the bottle

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg \
  add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Per-app (more targeted)

"$CXR/bin/wine" --bottle "Arknights Endfield" reg \
  add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```bash

### Verify It's Working

After setting the registry value, launch Endfield with debug logging and check for the telltale exports:

```bash
CX_LOG="$HOME/endfield-debug/verify.log" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+relay" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

Then grep for `wine_get_version` in the log — if `HideWineExports` is active, `LdrGetProcedureAddress` calls for those symbols should return `STATUS_PROCEDURE_NOT_FOUND` instead of the real address.

---

## Registry & Filesystem Spoofing

### The `Z:` Drive

Default Wine maps the unix root to `Z:`. ACE could detect this. To remove it:

```bash

# Edit the bottle's user.reg — remove or comment the Z: mapping

# File: ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/user.reg

# Look for: [Software\Wine\Driver] or the dosdevices section

```javascript

Alternatively, set `WINEPREFIX`-level configuration to avoid the `Z:` mapping (though this is non-standard and may break other Wine functionality).

### The `HKCU\Software\Wine` Key

If export-hiding alone isn't sufficient, consider removing the key entirely after setting the per-app value:

```bash

# Set per-app HideWineExports first, then:

"$CXR/bin/wine" --bottle "Arknights Endfield" reg \
  delete "HKCU\Software\Wine" /f
```bash

> ⚠️ This is aggressive — it may break Wine configuration tools. Test carefully.

---

## Practical Spoofing Recipes

### Recipe 1: The "Try Everything" Spoof (No Rebuild)

Apply all free spoofs at once, then test Endfield:

```bash

# !/bin/bash

set -euo pipefail

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"
TARGET="C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

# 1. OS version spoof — Windows 11 Pro

"$CXR/bin/wine" --bottle "$BOTTLE" reg \
  add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v ProductName /d "Windows 11 Pro" /f
"$CXR/bin/wine" --bottle "$BOTTLE" reg \
  add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentBuildNumber /d 22000 /f
"$CXR/bin/wine" --bottle "$BOTTLE" reg \
  add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentMajorVersionNumber /d 10 /t REG_DWORD /f
"$CXR/bin/wine" --bottle "$BOTTLE" reg \
  add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v CurrentMinorVersionNumber /d 0 /t REG_DWORD /f

# 2. Hide Wine exports — per-app

"$CXR/bin/wine" --bottle "$BOTTLE" reg \
  add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# 3. Also set globally as fallback

"$CXR/bin/wine" --bottle "$BOTTLE" reg \
  add "HKCU\Software\Wine" /v HideWineExports /d Y /f

echo "Spoofs applied. Launch Endfield and compare failure to baseline."
echo "Baseline failure: see docs/10-milestone-1-results.md"
```bash

### Recipe 2: The "Minimal Viable Spoof" (Quickest)

If Recipe 1 is too aggressive, start with just the OS version:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg \
  add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v ProductName /d "Windows 11 Pro" /f
```bash

### Recipe 3: Verify What ACE Sees

Use Wine's built-in diagnostics to check what a Windows process reports:

```bash

# Check the effective OS version as Wine reports it

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg \
  query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" /s
```bash

Expected output (with Windows 11 spoof):
```bash
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion
ProductName                REG_SZ  Windows 11 Pro
CurrentBuildNumber         REG_SZ  22000
CurrentMajorVersionNumber  REG_DWORD 0x10
CurrentMinorVersionNumber  REG_DWORD 0x0
```python

---

## Integration with the Patch Pipeline

The spoofing levers fit into the

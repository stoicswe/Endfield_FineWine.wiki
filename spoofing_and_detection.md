# Spoofing & Detection — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Reference documentation
>
> This page documents the spoofing and anti-detection techniques used to allow **Arknights: Endfield**'s **ACE (Anti-Cheat Expert)** anti-cheat to run under a patched CrossOver Wine build on Apple Silicon macOS. It covers what ACE detects, how Wine/CrossOver exposes itself, and the spoofing levers available to defeat those detections — without bypassing or disabling the anti-cheat itself.

---

## 1. Overview

ACE is Tencent's anti-cheat solution (a rebrand of TenProtect / "TP"). It operates in two layers:

| Layer | Component | Role |
|-------|-----------|------|
| **User-mode** | `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe` | Orchestrates checks, communicates with the kernel driver |
| **Kernel-mode** | `ACE-BASE.sys` / `ACE-CORE*.sys` | Low-level integrity checks, driver entry validation |

Under Wine/CrossOver, a real Windows kernel driver cannot be loaded. Endfield's ACE can run in a **user-mode-capable path**, but that code still:

1. Calls Windows kernel APIs (`ntoskrnl.exe` exports) that stock Wine does not implement.
2. Probes the environment to detect Wine, virtualization, or emulation.

The spoofing work in this project addresses **(2)** — making the Wine/CrossOver environment look enough like a native Windows system that ACE's user-mode probes pass. The missing API surface is handled separately by the [dw-proton port](02-dwproton-ace-patches.md) and the [Rosetta 2 signal fixes](07-rosetta-and-windows-spoofing.md).

> **Scope & ethics:** This is compatibility work in the same category as Valve's Proton. It does **not** disable ACE, modify game logic, or grant in-game advantage. Running in an unsupported configuration may violate the game's Terms of Service; that risk is yours (see the [README](../README.md)).

---

## 2. Detection Layers

ACE (and the TenProtect shell that wraps it) can detect non-Windows environments through several independent vectors. The table below summarizes what is known, what is inferred, and what this project addresses.

| Detection Vector | What it checks | Relevance to Endfield | Addressed by |
|------------------|----------------|----------------------|--------------|
| **Wine exported symbols** | `wine_get_version`, `wine_server_call`, `RegisterServiceProcess`, etc. | High — real Windows never exports these | `HideWineExports` registry value |
| **OS version / build** | `RtlGetVersion`, `HKLM\...\CurrentVersion` | Medium — ACE may require a plausible build number | `winecfg` → Windows 10/11 |
| **Registry key presence** | `HKCU\Software\Wine` | Medium — a direct Wine fingerprint | Bottle registry edits |
| **Z: drive mapping** | Unix root exposed as `Z:\` | Low–Medium — default Wine prefix behavior | Bottle configuration |
| **Rosetta 2 CPUID** | Brand string `VirtualApple`, missing AVX-512 | Medium — x86_64 code under Rosetta self-detects | Not directly spoofable from user-mode |
| **AVX / AVX-512 support** | CPUID feature bits, runtime `SIGILL` | High — pre-macOS 15 lacked AVX2; AVX-512 still unsupported | macOS 15+ required |
| **ntoskrnl.exe exports** | Missing kernel functions ACE calls | High — causes `unimplemented function ... aborting` | dw-proton em-backports |

### 2.1 Wine-only exported symbols

Real Windows binaries never export the following. Their presence in a process's export table is a direct Wine fingerprint:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler

kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init

legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```json

> **Source:** [hexacorn — Detecting Wine via internal and legacy APIs](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/)

### 2.2 Rosetta 2 detection surface

On Apple Silicon, CrossOver's Wine is an **x86_64 build translated by Rosetta 2** to arm64. Rosetta reports CPUID vendor `GenuineIntel` (Family 6), so naive vendor checks pass. However:

1. **CPUID brand string contains `VirtualApple`** (leaves `0x80000002`–`0x80000004`; `machdep.cpu.brand_string` → `"VirtualApple @ 2.50GHz"`). This is the strongest Rosetta tell an x86 process can self-detect via CPUID.
2. **AVX / AVX2** were unsupported under Rosetta 2 before macOS 15 (Sequoia), raising `SIGILL`. macOS 15 added AVX and AVX2, but **AVX-512 remains unsupported**. A binary probing for AVX-512 can detect translation or crash.
3. Memory-ordering and instruction-timing side channels are theoretically usable, but there is **no evidence ACE uses them**.

> **Verifier caution:** Much public write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS, the tell surfaces via **CPUID leaves**. The `sysctl.proc_translated == 1` form is a macOS syscall ACE's Windows-side code cannot reach through Wine.

---

## 3. Spoofing Techniques

The following levers are available **without rebuilding Wine**. They are "free" mitigations to try before engaging the patch build pipeline.

### 3.1 Hiding Wine exports (`HideWineExports`)

Wine-staging (and by extension some Proton builds) carries the `ntdll-Hide_Wine_Exports` patch, which filters telltale exports out of `LdrGetProcedureAddress`.

**Registry gate:** `HKCU\Software\Wine` value `HideWineExports` (or per-app under `HKCU\Software\Wine\AppDefaults\<app.exe>`). Truthy values: `y`, `Y`, `t`, `T`, `1`.

```reg
[HKEY_CURRENT_USER\Software\Wine]
"HideWineExports"="Y"
```python

**Per-app variant** (recommended for Endfield only):

```reg
[HKEY_CURRENT_USER\Software\Wine\AppDefaults\Endfield.exe]
"HideWineExports"="Y"
```python

> **Important context:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. Export-hiding is therefore **not proven necessary**; it is a cheap thing to try (milestone 2 in the roadmap), not a known requirement.

### 3.2 OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

| Value | Wine default (Win10) | Wine default (Win11) |
|-------|---------------------|---------------------|
| `CurrentMajorVersionNumber` | 10 | 10 |
| `CurrentMinorVersionNumber` | 0 | 0 |
| `CurrentBuild` / `CurrentBuildNumber` | 19045 | 22000 |
| `ProductName` | Windows 10 | Windows 11 |
| `CSDVersion` | (varies) | (varies) |

**How to set (CrossOver bottle):**

1. Open CrossOver → select the **Arknights Endfield** bottle → **Run Command** → `winecfg`.
2. In the **Applications** tab, set **Windows version** to **Windows 10** or **Windows 11**.
3. Apply and close.

This writes the `CurrentVersion` keys so ACE reads a plausible build when it calls `RtlGetVersion`.

> **Open question:** Which exact build does ACE minimally accept? Is Windows 10 build 19045 enough, or does it require a specific Windows 11 build + matching `ProductName`? This is unverified for Endfield.

### 3.3 Bottle registry cleanup

The presence of `HKCU\Software\Wine` itself is a fingerprint. While removing it entirely can break Wine operation, you can audit it:

```bash

# Inside the bottle, list Wine-specific registry keys

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine reg query "HKCU\\Software\\Wine"
```bash

If you see keys that are not needed for your configuration, they can be removed with `wine reg delete`, but **do not remove `HKCU\Software\Wine` wholesale** — Wine expects it.

### 3.4 Z: drive considerations

By default, Wine maps the Unix root as `Z:\`. ACE could enumerate this and infer a non-Windows filesystem. Changing the bottle's `dosdevices` is possible but **not recommended** as a first step — it can break path resolution for CrossOver's own tools. There is no confirmed report that Endfield's ACE checks for `Z:\`.

---

## 4. Implementation: Step-by-Step Spoofing Setup

These steps assume you have already built and deployed the patched CrossOver per [installation.md](installation.md) and have a bottle named `Arknights Endfield`.

### Step 1 — Set the Windows version

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" winecfg
```bash

In the GUI:
- **Applications tab** → Windows version: **Windows 11** (or Windows 10)
- Click **Apply**, then **OK**

### Step 2 — Enable `HideWineExports` (optional, experimental)

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f
```bash

Per-app variant (safer, limits scope to Endfield):

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```bash

Verify:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" reg query "HKCU\\Software\\Wine"
```bash

### Step 3 — Confirm Rosetta 2 is active

The patched Wine is x86_64 and must run under Rosetta 2:

```bash
softwareupdate --install-rosetta --agree-to-license
pgrep -f Endfield.exe | xargs -I{} ps -p {} -o arch=   # should show i386 or x86_64 under Rosetta
```bash

> **Note:** AVX-512 is unsupported under Rosetta 2 on all current macOS versions. If ACE probes for AVX-512 specifically, there is no user-mode spoof for it — this is a known limitation.

### Step 4 — Launch and observe

Use the provided launcher script:

```bash
./scripts/launch-endfield.sh
```javascript

Or with debug logging to watch for detection-related failures:

```bash
DEBUG=light ./scripts/launch-endfield.sh
```javascript

Watch the log for:
- `unimplemented function ntoskrnl.exe.*` → missing API (needs dw-proton patches, not spoofing)
- `wine: Call from ... to unimplemented function ... aborting` → Wine fingerprint or missing export
- `KeBugCheckEx` → ACE kernel driver abort (see [14-ace-core-regression.md](14-ace-core-regression.md))

---

## 5. How Spoofing Fits the Architecture

Spoofing is one layer in a multi-stage compatibility stack. The diagram below shows where it sits relative to the other fixes.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, x86_64)"] --> Armor["VMProtect / TenProtect (tpshell)"]
    Armor -->|0F 1F NOP faults| RosettaFix1["Rosetta Fix 1: NOP skip (signal_x86_64.c)"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (user-mode)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: EXCEPTION_PRIV_INSTRUCTION"]
    ACE -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof (dw-proton)"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backports (dw-proton)"]
    ACE -->|Environment probes| WineSpoof["Wine/OS spoofing (this page)"]
    WineSpoof -->|HideWineExports, version keys| WineEnv["Wine environment looks like Windows"]
    Game -->|DirectX 11 (-force-d3d11)| DXMT["DXMT / D3DMetal → Metal"]
```json

### Relationship to other documentation

| Topic | Document | Relationship |
|-------|----------|--------------|
| dw-proton ACE patches | [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Implements the missing `ntoskrnl.exe` API surface ACE calls |
| Rosetta 2 signal fixes | [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Fixes CPU exception delivery bugs that break the protector and ACE |
| ACE-CORE regression | [14-ace-core-regression.md](14-ace-core-re

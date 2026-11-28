# Spoofing & Detection

> **Engineering Reference — Endfield_FineWine**
>
> How *Arknights: Endfield*'s protection stack (VMProtect/TenProtect "tpshell" + **ACE — Anti-Cheat Expert**) fingerprints the environment it runs in, and which **user-space spoofs** this project uses to make Wine on Apple Silicon look enough like Windows for the game's *own* anti-cheat to run uninterrupted.
>
> **Scope & ethics:** This is compatibility work — the same category as Valve's Proton on Linux. Nothing here disables anti-cheat, grants an in-game advantage, modifies game logic, or circumvents DRM. Every lever below changes *what the environment reports*, so that ACE's own initialisation path proceeds. Whether running a game in an unsupported configuration violates its Terms of Service is the user's decision. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 1. Overview

A protected Windows game does not trust the machine it runs on. Before it will render a single frame, its protection stack asks a series of questions:

1. **Is this a real PC?** (CPU identity, hypervisor presence, timing)
2. **Is this really Windows?** (OS version, kernel exports, the graphics driver's signature)
3. **Is this Wine / a compatibility layer?** (telltale `wine_*` exports, the `Z:` drive, registry keys)
4. **Is a debugger or VM attached?** (dispatcher hooks, control-register probes)

On Linux/Proton, the community answer (dw-proton) is a small set of Wine patches. On macOS the surface is larger, because **Rosetta 2** adds a translation layer with its own fingerprint, and because CrossOver's `win32on64` and Metal graphics stack are themselves detectable.

This page separates the problem into two layers — a distinction that is load-bearing throughout the project:

| Layer | What it is | Can we change it? |
|---|---|---|
| **A — Rosetta 2 fingerprint** | Tells left by x86_64→arm64 translation | Mostly *no* (a few narrow levers) |
| **B — Wine/OS fingerprint** | Tells left by Wine, the OS version, the GPU | **Yes — free, no rebuild** |

The actual launch blocker was never a categorical "Wine detected → quit". It was a set of *fixable* faults (a Rosetta NOP bug, a mis-classified privileged instruction, missing `ntoskrnl.exe` exports). The spoofs on this page are the **cheap, first-line levers** and the **GPU-identity plumbing** that make the game *playable* once it launches.

> [!NOTE]
> **Confidence convention.** Claims are tagged `[confidence: high/medium/low]`. `⚠️ macOS unknown` marks a place where all primary evidence is Linux/Proton and the macOS behaviour is inferred rather than measured. Nearly all primary anti-cheat evidence comes from Linux; Linux→macOS portability is the central risk.

---

## 2. The detection surface at a glance

```mermaid
flowchart TD
    Game["Endfield.exe + EndfieldBase.dll (tpshell / VMProtect)"] --> Probe{"Environment probes"}
    Probe --> CPU["CPUID: vendor, brand string, AVX, hypervisor bit"]
    Probe --> OS["RtlGetVersion / RtlGetNtVersionNumbers"]
    Probe --> Wine["wine_* exports, Z: drive, HKCU\\Software\\Wine"]
    Probe --> Dispatch["KiUser*Dispatcher hook / GetProcAddress"]
    Probe --> Priv["mov reg, cr3 (anti-VM)"]
    Probe --> Timing["Sleep / QPC timing checks"]
    Probe --> GPU["Adapter identity (for DLSS / quality)"]
    Probe --> Sig["Driver signature check (wintrust)"]

    CPU -->|Rosetta: VirtualApple, no AVX-512| A["Layer A: mostly fixed by Rosetta"]
    OS -->|spoof: Windows 11 build| B["Layer B: user-space spoofs"]
    Wine -->|spoof: HideWineExports| B
    Dispatch -->|spoof: int3 stub| B
    Priv -->|fix: PRIV_INSTRUCTION| B
    Timing -->|fix: QPC wait| B
    GPU -->|spoof: report NVIDIA| B
    Sig -->|not needed on macOS| B
```html

---

## 3. Layer A — the Rosetta 2 detection surface

x86_64 code — both Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module — runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports `CPUID` **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells. `[confidence: high]`

### 3.1 The tells

| # | Tell | Detail | Fixable? |
|---|---|---|---|
| 1 | **CPUID brand string contains `VirtualApple`** | Leaves `0x80000002`–`0x80000004`; `machdep.cpu.brand_string` → `"VirtualApple @ 2.50GHz"`. **The single strongest Rosetta tell** an x86 process can self-detect. | No (kernel-provided) |
| 2 | **AVX / AVX2 / AVX-512** | AVX/AVX2 supported since macOS 15 (Sequoia); **AVX-512 still unsupported** → `SIGILL`. A binary probing for AVX-512 (present on any real gaming CPU) can detect translation or crash. | No |
| 3 | **Memory ordering / instruction timing** | Apple TSO mode and translation timing are theoretically usable side-channels. | No |

> [!WARNING]
> **VERIFIER CAUTION — don't conflate two `VirtualApple` surfaces.** Much public write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**. Likewise, `sysctl.proc_translated == 1` is a **macOS syscall** that ACE's Windows-side code cannot reach through Wine — it matters to CrossOver's own tooling, not to ACE.

### 3.2 Why Layer A is *not* the blocker

The two novel Rosetta bugs that actually stopped the game were **not** detection — they were translation *faults*:

- **Bug 1 — Rosetta faults on a plain multi-byte NOP (`0F 1F`).** VMProtect emits these by the hundred-thousand; Rosetta raises an illegal-instruction fault, Wine's SEH loops. Fixed by decoding and skipping the NOP in `dlls/ntdll/unix/signal_x86_64.c`.
- **Bug 2 — Rosetta mis-classifies `mov reg, cr3`.** ACE reads CR3 as an anti-VM probe; on Linux this is `#GP` → `EXCEPTION_PRIV_INSTRUCTION` (which ACE's SEH expects). Under Rosetta it arrives as an *invalid-opcode* fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, and ACE aborts with **"driver error 13"**. Fixed by calling Wine's `is_privileged_instr()` and delivering `EXCEPTION_PRIV_INSTRUCTION`.

Both are general CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083) and are worth reporting to CodeWeavers. Full mechanism: [technical.md → The Novel Discoveries](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes).

---

## 4. Layer B — Wine & OS fingerprints (the free levers)

These are the levers you can pull **with no rebuild** — a `winecfg` setting, a registry value, or an environment variable.

### 4.1 Wine-only exported symbols

Real Windows never exports these; their presence betrays Wine. `[confidence: high]`

```html
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```python

**The `HideWineExports` patch** (wine-staging → Proton) filters these out of `LdrGetProcedureAddress`. It is gated by the registry value `HKCU\Software\Wine` → **`HideWineExports`** (or per-app under `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values are `y`,`Y`,`t`,`T`,`1`.

In FineWine (the standalone app) the equivalent is the prefix setting **"Hide Wine from programs"** (`FINEWINE_HIDE_WINE_EXPORTS=1`, off by default), which removes `wine_get_version` and its two siblings from `ntdll`. See [project-information/34-proton-features.md](project-information/34-proton-features.md).

> [!IMPORTANT]
> **dw-proton does *not* hide Wine exports for Endfield.** On Linux, ACE tolerates the telltale exports. So export-hiding is a **cheap thing to try**, not a proven requirement. `[confidence: medium-high]`

### 4.2 Other environment tells

- The `HKCU\Software\Wine` registry key itself. `[confidence: medium]`
- The **`Z:` drive** mapping the Unix root (default Wine prefix behaviour). `[confidence: medium]`

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### 4.3 OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`). `[confidence: high]`

```bash
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```bash

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. The FineWine Patcher's **Automated Setup** additionally sets ARM bottles to report **Windows 11 24H2 (build 26100)** instead of the template's 22000 (`SetupEngine.armWindowsBuildCommands`), because anti-cheat support on Windows on ARM arrived with 24H2. See [project-information/19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md).

### 4.4 The cheap first test (no rebuild)

```bash

# 1. set Windows version to Windows 10 (or 11)

<CrossOver winecfg>            # GUI → Windows Version → Windows 10/11

# 2. hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\\Software\\Wine\\\\AppDefaults\\\\Endfield.exe" /v HideWineExports /d Y /f

# 3. retest Endfield; compare the failure signature to the baseline

```bash

**Interpretation:** if ACE progresses further → the blocker is environment detection (spoofs help). If it aborts identically → the blocker is the kernel-API surface (needs the [dw-proton patches](project-information/02-dwproton-ace-patches.md)).

---

## 5. The dispatcher spoof (the `int3` hack)

The single most Endfield-specific fix. **tpshell** (VMProtect/T

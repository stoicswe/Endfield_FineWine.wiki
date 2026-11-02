# Endfield_FineWine — Overview

> **Arknights: Endfield on Apple Silicon macOS** — Run the game through a custom-patched CrossOver Wine build, past the VMProtect/TenProtect protector and the ACE anti-cheat, rendering through Apple's D3DMetal / DXMT.

This page is the **home and entry point** for the Endfield_FineWine wiki. It summarizes what the project is, what it requires, how to get started, and where to find the detailed documentation for every stage of setup, tuning, and troubleshooting.

---

## Table of Contents

1. [About the Project](#about-the-project)
2. [Scope & Ethics](#scope--ethics)
3. [What Works](#what-works)
4. [Hardware Requirements & Performance](#hardware-requirements--performance)
5. [Quick Start](#quick-start)
6. [How It Works (Technical Summary)](#how-it-works-technical-summary)
7. [Installation Paths](#installation-paths)
8. [Graphics Backends & Upscaling](#graphics-backends--upscaling)
9. [License & Legal](#license--legal)
10. [Credits & Acknowledgments](#credits--acknowledgments)
11. [Related Documentation](#related-documentation)
12. [Troubleshooting Quick Reference](#troubleshooting-quick-reference)
13. [Contributing](#contributing)

---

## About the Project

**Endfield_FineWine** is a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them, enabling **Arknights: Endfield** to run on Apple Silicon Macs.

| Property | Value |
|---|---|
| **Project** | Endfield_FineWine |
| **Game** | Arknights: Endfield (Gryphline / Hypergryph / Tencent) |
| **Platform** | Apple Silicon (M-series) macOS |
| **Compatibility layer** | CrossOver Wine (licensed, user-supplied) |
| **Latest patcher** | [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Project website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |

### Build Status

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## Scope & Ethics

⚠️ **These patches for CrossOver are provided as-is.** While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, using this tool is your choice, and you take on the risks associated with that.

> **What this is:** a set of **patches** to CrossOver's Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## What Works

| Component | Status |
|---|---|
| VMProtect / TenProtect protector (`EndfieldBase.dll`) | ✅ Bypassed via Rosetta 2 signal fixes |
| ACE anti-cheat (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | ✅ Fully passes — no more "driver error 13" |
| Unity IL2CPP engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ Loads and initializes |
| Graphics via Apple D3DMetal / DXMT | ✅ Renders to login screen and gameplay |
| Game login screen | ✅ Reachable |

> **Engine correction:** Runtime modules prove Endfield is **Unity IL2CPP**, not Unreal Engine 5 as early research suggested.

---

## Hardware Requirements & Real-World Performance

### Minimum Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Measured Performance (Reference: M4 Pro, 24 GB RAM, macOS 27.0)

| Configuration | Expected FPS |
|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)**, Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro, Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core), Custom, 1080p-class, cap 60 FPS | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB), Medium / Low, DXMT + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — no active cooling |

> ⚠️ **MacBook Air is OFF-LIMITS.** Sustained CPU translation under Rosetta 2 generates intense, continuous heat, causing severe thermal throttling, stuttering, freezes, and stalls. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS.** Use **TAAU** or **AMD FSR3** on that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling via MetalFX. FineWine 1.2.3 alone does not install this DXMT fix.

For the full performance breakdown — per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips — see **[docs/performance.md](docs/performance.md)**.

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Option 1: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** — produces the patched CrossOver on its own (with a progress window).
2. **Automated Setup…** — does the whole fresh install from the CrossOver selected on the main page:
  - Creates the patched copy
  - Optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled)
  - Asks you to download the Gryphline installer
  - Lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Creates the bottle in the patched app and starts the installer

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11** ([docs/installation.md](docs/installation.md#5-run-the-game)).

### Option 2: Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine

./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # -> /Applications/CrossOver_Endfield_Patch.app

# 3. Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# 4. Run the game — use the patched app, NOT the stock CrossOver app

open /Applications/CrossOver_Endfield_Patch.app
```javascript

Then install the Gryphline launcher into the bottle via CrossOver's GUI, download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com), and let it download the game.

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## How It Works (Technical Summary)

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### The Two Novel Rosetta 2 Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

| Fix | Problem | Result |
|---|---|---|
| **Multi-byte NOP (`0F 1F`) skip** | VMProtect emits hundreds of thousands of `0F 1F` NOPs. Rosetta 2 erroneously raises illegal-instruction faults on them, causing an infinite SEH recursive fault loop and stack overflow. | Decode the instruction length and increment `RIP` past the NOP. VMProtect executes smoothly. |
| **Privileged instruction (`mov cr3`) classification** | ACE's driver reads `CR3` as an anti-VM probe. Rosetta 2 generates an *invalid opcode* fault instead of `#GP`, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`. ACE aborted with "driver error 13". | Inspect the faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`, matching Linux behavior. ACE's anti-VM check passes. |

### The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

- **`ntoskrnl.exe` backports (17 kernel routines):** Guarded mutex primitives, process/session metadata, token & security functions, bug check callbacks, memory & thread tracking.
- **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** tpshell hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub.
- **`NtDelayExecution` via QPC timing (`ntdll.so`):** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

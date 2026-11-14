# Endfield_FineWine — Overview

> **Run Arknights: Endfield on Apple Silicon macOS** through a custom-patched CrossOver Wine.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## What This Project Is

**Endfield_FineWine** is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It brings *Arknights: Endfield* to a near-native macOS gaming experience on Apple Silicon.

The project solves three independent compatibility layers that previously blocked the game on macOS:

| Layer | Component | What FineWine does |
|---|---|---|
| **Protector** | VMProtect / TenProtect ("tpshell") in `EndfieldBase.dll` | Fixes two Rosetta 2 signal-handling bugs so the protector's exception-based control flow runs |
| **Anti-cheat** | ACE (Anti-Cheat Expert) — `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` | Ports the Linux `dw-proton` kernel backports and dispatcher spoofs |
| **Graphics** | Unity IL2CPP renderer → DirectX 11 → Metal | Documents and configures DXMT / D3DMetal / MoltenVK backends |

> [!NOTE]
> **This project does NOT bypass anti-cheat.** It adjusts the CrossOver environment so Endfield's anti-cheat services can run uninterrupted — the same category of compatibility work as Valve's Proton on Linux. No in-game advantage, no modified game logic, no DRM circumvention.

### What It Is Not

- ❌ It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.
- ❌ It is **not** affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- ❌ It does **not** support Intel Macs (Apple Silicon only).

You bring your own licensed copies of each component.

---

## Why This Exists

CodeWeavers rated Endfield **"Installs, Will Not Run"** and the community consensus was that CrossOver + Endfield was impossible. This repository is the **first known working setup**, plus the full engineering write-up of how it was found.

The breakthrough came from two novel **Rosetta 2 bug fixes** discovered during this work:

1. **Rosetta faults on a plain multi-byte NOP (`0F 1F`).** VMProtect emits these by the hundreds of thousands; Rosetta raises an illegal-instruction fault, causing an infinite SEH unwind loop. Fix: decode the NOP length and skip it.
2. **Rosetta mis-classifies privileged instructions (`mov cr3`).** ACE's anti-VM probe expects `EXCEPTION_PRIV_INSTRUCTION`; Rosetta delivers `EXCEPTION_ILLEGAL_INSTRUCTION`, causing "driver error 13". Fix: inspect the opcode and deliver the correct exception.

Both are **general CrossOver-on-Apple-Silicon bugs** worth reporting upstream to CodeWeavers (see [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as prior art).

---

## Hardware & Performance

> **Tested on:** Apple **M4 Pro** (MacBook Pro, 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **~120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | ~60 FPS |
| M3 (base, 8-core) — 24 GB | Custom, cap 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium/Low, DXMT + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — no active cooling | — |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** No active cooling fans means sustained Rosetta translation causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

Performance is **CPU + RAM bound, not GPU bound** — Rosetta 2 JIT overhead and Unity's single-threaded render dispatch dominate. Expect ~90 °C thermals under sustained play.

➜ Full breakdown: **[Performance guide](performance.md)** · **[16 GB Macs](14-performance-on-16gb-macs.md)**

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

### Option A — Use the Patcher.app (recommended)

Download the latest release from the **[releases page](https://github.com/stoicswe/Endfield_FineWine/releases)**.

The patcher offers two workflows:

- **Create Patched Copy…** — produces the patched CrossOver on its own, with a progress window.
- **Automated Setup…** — does the whole fresh install from the CrossOver selected on the main page:
  1. Creates the patched copy
  2. Optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — never bundled)
  3. Asks you to download the Gryphline installer
  4. Lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  5. Creates the bottle in the patched app and starts the installer

### Option B — Manual build and install

#### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB build tree; ~10 min on a 10-core M4 |

#### Build and deploy

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# …then install the Gryphline launcher into it via CrossOver's GUI

# 4. Run the game — NOT the stock CrossOver app

open /Applications/CrossOver_Endfield_Patch.app
```html

In the launcher, use the dropdown next to **Start** → **Launch with DirectX 11** (or add `-force-d3d11`). Set the bottle backend to **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) for best performance.

> [!TIP]
> The build scripts render a live dashboard in the terminal (step checklist, progress bars, log tail). Full logs land in `build/*.log`. Set `NO_UI=1` to force plain output.

➜ Full requirements, manual deployment, and launch options: **[Installation guide](installation.md)**

---

## How It Works (Under the Hood)

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### The surgical module swap

Instead of rebuilding the entire CrossOver app, FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries. The scripts also inject an `LC_RPATH` (`@loader_path/../../../lib64`) into `ntdll.so` so D3DMetal can load.

➜ Full architectural deep dive: **[Technical architecture](technical.md)**

---

## Graphics Backends at a Glance

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Shader stutter |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!WARNING]
> **DLSS on stock DXMT is broken.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build. DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS through MetalFX.

➜ Backend selection, GPTK4 install, and Vulkan notes: **[Graphics & performance](graphics-performance.md)**

---

## Documentation Map

### User Guides — start here

| Page | What it covers |
|---|---|
| **[Installation](installation.md)** | Requirements, building, deploying, bottle setup, running, debug logging |
| **[Graphics & performance](graphics-performance.md)** | DX11 rule, backend selection, optional GPTK4 upgrade, Vulkan renderer |
| **[Performance](performance.md)** | Per-chip FPS targets, thermals, swap pressure, optimisation tips |
| **[16 GB Macs](14-performance-on-16gb-macs.md)** | Measured memory/CPU/GPU behaviour, the memory-pressure freeze, settings that work |
| **[Troubleshooting](troubleshooting.md)** | Common failures and fixes (damaged bundle, white screen, error 1114, …) |
| **[NotProton integration](notproton.md)** | Running Endfield through Steam with NotProton |

### How It Works — the solution

| Page | What it covers |
|---|---|
| **[Technical architecture](technical.md)** | The two Rosetta fixes, anti-cheat port, module swap, graphics pipeline |
| **[Working solution](project-information/13-working-solution.md)** | ✅ The full patch set and deploy, plus post-success lessons |
| **[ACE-CORE regression](project-information/14-ace-core-regression.md)** | The Oct-2026 `ACE-CORE*.sys` driver bugcheck and its fix |
| **[Launcher QtWebEngine crash](project-information/15-launcher-qtwebengine-crash.md)** | ⚠️ Unresolved Chromium renderer crash; workaround |
| **[Launcher black margin](project-information/16-launcher-black-margin.md)** | ✅ The `winemac` alpha fix |
| **[ARM logo freeze](project-information/17-arm-logo-freeze.md)** | ✅ ARM64EC stack-walk fix |
| **[D3DMetal glue mismatch](project-information/18-d3dmetal-glue-mismatch.md)** | ✅ The CN launcher crash and repair |
| **[ARM Wine 11.21](project-information/19-arm-wine-11.21.md)** | 🔄 CrossOver ARM port status |

### Subsystem Research — engineering reference

| Page | What it covers |
|---|---|
| [ACE anti-cheat & Endfield](project-information/01-ace-anticheat-and-endfield.md) | What ACE is and how Endfield ships it |
| [dw-proton ACE patches](project-information/02-dwproton-ace-patches.md) | Patch-level inventory of the Linux fix |
| [CrossOver Wine architecture](project-information/03-crossover-wine-architecture.md) | `win32on64`, Rosetta 2, bundle layout |
| [Building CrossOver Wine](project-information/04-building-crossover-wine.md) | Toolchain, dependencies, configure flags |
| [Swapping into CrossOver](project-information/05-swapping-into-crossover.md) | Code-signing, SIP, quarantine |
| [Graphics & GPTK](project-information/06-graphics-and-gptk.md) | D3DMetal / DXMT / DXVK, backend keys |
| [Rosetta & Windows spoofing](project-information/07-rosetta-and-windows-spoofing.md) | Detection surface and spoofing levers |

### Modding Research

| Page | What it covers |
|---|---|
| [Mod injection overview](mod-injection/README.md) | XXMI / EFMI research package |
| [Load ordering & chaining](mod-injection/07-load-ordering-and-chaining.md) | Forcing "mod first, CrossOver mapping second" |

---

## Troubleshooting Quick Reference

| Symptom | Likely cause | Fix |
|---|---|---|
| **"CrossOver_Endfield_Patch is damaged"** | Broken signature seal | Re-run `./scripts/swap-into-crossover.sh` |
| **ACE "driver error 13"** | Patched modules not loading | Verify swap paths; launch the *patched* app |
| **White/blank screen** | Game reset to DirectX 12 | Launch with **DirectX 11** (launcher dropdown or `-force-d3d11

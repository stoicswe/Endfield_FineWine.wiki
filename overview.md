# Endfield_FineWine Overview

> **Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay.

---

## Table of Contents

- [Project Summary](#project-summary)
- [Current Status](#current-status)
- [What This Project Does](#what-this-project-does)
- [Key Features](#key-features)
- [How It Works (High Level)](#how-it-works-high-level)
- [Quick Start](#quick-start)
- [System Requirements](#system-requirements)
- [Project Structure](#project-structure)
- [Documentation Guide](#documentation-guide)
- [License & Ethics](#license--ethics)
- [Credits](#credits)

---

## Project Summary

**Endfield_FineWine** is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It enables **Arknights: Endfield** to run on an Apple Silicon Mac through a **custom-patched CrossOver Wine**.

The project addresses three independent layers that previously blocked the game:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

> **What this is:** compatibility work — the same category as Valve's Proton on Linux. It does **not** bypass anticheat, but rather adjusts the crossover environment to allow for Endfield's anticheat services to run uninterrupted.

---

## Current Status

| Status | ✅ Working |
|--------|-----------|
| **Verified on** | Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, base M4 with 16 GB |
| **Performance** | ~60 FPS on Medium at 100% render scale (M4 Pro) |
| **Known issues** | MacBook Air off-limits (no active cooling); Vulkan renderer experimental |

**Status (2026-09-23): ✅ working.** The game reaches the login screen and is playable. See [13 — The Working Solution](13-working-solution.md) for the full story.

---

## What This Project Does

### The Problem

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game was previously rated *"Installs, Will Not Run"* by CodeWeavers. The community consensus was that CrossOver + Endfield was impossible.

### The Solution

This repository is the **first known working setup**, combining:

- **Two novel Rosetta 2 CPU bug fixes** — skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification
- **dw-proton anti-cheat port** — 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops
- **Surgical module swap & dynamic linking** — only 3 Wine modules are swapped into CrossOver
- **Graphics translation mechanics** — Direct DirectX 11 → Metal pipeline via Apple's D3DMetal

### What's Included

| Component | Description |
|-----------|-------------|
| `patches/` | Wine patch inventory (LGPL-2.1-or-later, dw-proton provenance) |
| `scripts/` | Build, swap, bottle, launch, and capture scripts |
| `docs/` | Full user guides and engineering write-ups |
| `patcher-app/` | FineWine Patcher.app GUI (SwiftPM) |

> **Note:** This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. You bring your own licensed copies of each.

---

## Key Features

### Rosetta 2 Bug Fixes (Novel Discoveries)

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP skip** — VMProtect emits `0F 1F` NOPs pervasively (100k+ per launch); Rosetta 2 raises an illegal-instruction fault on them. The fix decodes the NOP length and skips it.

2. **Privileged instruction classification** — ACE's driver reads `mov rbx, cr3` as an anti-VM probe. Under Rosetta it arrives as an *invalid-opcode* fault instead of `#GP`, causing Wine to report `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`. The fix calls Wine's `is_privileged_instr()` on the Rosetta path.

### Anti-Cheat Port (from Linux dw-proton)

| Patch | Purpose |
|-------|---------|
| `ntoskrnl.exe` backports (17 functions) | Implement/stub kernel functions ACE's driver calls |
| `KiUser*Dispatcher` int3 spoof | Defeat ACE's TenProtect dispatcher-hook probe |
| `NtDelayExecution` QPC timing | Reimplement relative waits using high-resolution timing |

### Graphics Pipeline

```python
Endfield Engine (DirectX 11)
       │
       ▼
CrossOver D3DMetal (Apple GPTK)
       │ (Direct translation: DX11 → Metal)
       ▼
Metal Framework / Apple Silicon GPU
```text

**DirectX 11 is recommended** — DX12 fails under CrossOver (`vkd3d` can't compile DXIL shaders), and Vulkan needs a newer MoltenVK than CrossOver ships.

---

## How It Works (High Level)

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
    Unity -->|DirectX 11 mode| D3DMetal["Apple D3DMetal (DirectX → Metal)"]
    D3DMetal --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### The Surgical Module Swap

Instead of compiling and replacing the entire CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

---

## Quick Start

### Using the Patcher.app (Easiest)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Manual Build and Installation

#### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

```html

Full requirements and a manual deployment: [docs/installation.md](docs/installation.md).

---

## System Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). The patched Wine is x86_64. |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher. |
| **Disk / time** | ~5 GB for the build tree; the build takes ~20–60 min. |
| **GPTK4** *(optional)* | Apple's Game Porting Toolkit 4 for best performance. |

---

## Performance

### Frame Rate & Quality Settings

| Mac Tier | Recommended Settings | Expected FPS |
|----------|---------------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Low / Very Low | 30–45 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

### Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines.
- **Swap Pressure:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU.

### ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

See [docs/performance.md](docs/performance.md) for the full breakdown.

---

## Project Structure

```text
Endfield_FineWine/
├── patches/                    # Wine patch inventory (LGPL, dw-proton provenance)
│   ├── stage1-macos/           # Our Rosetta 2 signal handling fixes
│   └── stage2-dwproton/        # dw-proton anti-cheat patches
├── scripts/                    # Build/swap/bottle/launch/capture scripts
│   ├── build-wine.sh           # Build the patched Wine
│   ├── swap-into-crossover.sh  # Deploy into CrossOver
│   ├── create-bottle.sh        # Create the game bottle
│   ├── launch-endfield.sh      # Launch the game
│   └── 01-capture-failure.sh   # Capture failure logs
├── docs/                       # User guides and engineering write-ups
│   ├── installation.md         # Full setup guide
│   ├── graphics-performance.md # Graphics backends & GPTK4
│   ├── troubleshooting.md      # Common failures and fixes
│   ├── performance.md          # Hardware specs & real-world performance
│   ├── technical.md            # Technical architecture deep dive
│   └── ...                     # Subsystem research & milestone reports
├── patcher-app/                # FineWine Patcher.app GUI (SwiftPM)
└── .github/workflows/          # CI: Wine builds, nightly, wiki generator
```text

---

## Documentation Guide

The documentation is organized into three tiers:

### User Guides — Start Here

| Doc | What it covers |
|-----|---------------|
| [installation.md](installation.md) | Full requirements, building the patched Wine, deploying it, creating the bottle, installing the game, running it. |
| [graphics-performance.md](graphics-performance.md) | The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), and the optional GPTK4 upgrade. |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …). |
| [performance.md](performance.md) | Hardware specs, thermal behavior, swap pressure, and optimization tips. |

### The Solution — How It Works

| Doc | What it covers |
|-----|---------------|
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned. |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver. |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault investigation. |
| [technical.md](technical.md) | Comprehensive technical architecture overview. |

### Subsystem Research — Engineering Reference

| Doc | What it covers |
|-----|---------------|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine. |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix. |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, building CrossOver's Wine from source. |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting a custom Wine into CrossOver.app: swapping, code-signing, SIP, quarantine. |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys. |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and Wine-hiding / OS-spoofing levers. |

### Project History — Research-Phase Archive

| Doc | What it covers |
|-----|---------------|
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | The pre-work summary (⚠️ historical — some claims superseded). |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | The ranked risk register. |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan. |

### Reference

- [references.md](references.md) — consolidated, deduplicated source list.
- [patches/README.md](../patches/README.md) — the Wine patch inventory + licensing.
- [scripts/README.md](../scripts

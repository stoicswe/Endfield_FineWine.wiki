# Endfield_FineWine — Overview

> **Arknights: Endfield** on Apple Silicon macOS, running through a custom-patched **CrossOver Wine**.  
> This page is the home for the Endfield_FineWine wiki. It covers what the project is, how to get started, the technical architecture, performance expectations, and where to find the detailed documentation.

---

## Project Badges

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## What This Project Is

Endfield_FineWine provides the compatibility patches, scripts, and documentation needed to run **Arknights: Endfield** on Apple Silicon Macs through **CrossOver 26.3**. The project builds a patched Wine from source, swaps the patched modules into a copy of CrossOver, and helps you create a bottle and install the game via the Gryphline launcher.

> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

### What This Is NOT

- It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit (GPTK), or the game — you bring your own licensed copies of each.
- It does **not** bypass anti-cheat. It adjusts the CrossOver/Wine environment so Endfield's ACE anti-cheat services can run uninterrupted.
- It does **not** modify game logic, provide in-game advantages, or circumvent DRM.

> [!IMPORTANT]  
> Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE).  
> Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Quick Start

### Option 1: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

| Action | What it does |
|--------|--------------|
| **Create Patched Copy…** | Produces the patched CrossOver on its own (with a progress window). |
| **Automated Setup…** | Does the whole fresh install: creates the patched copy, optionally installs Apple's GPTK4/D3DMetal 4 (read from a DMG you supply — never bundled), asks you to download the Gryphline installer, lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app, and starts the installer. |

Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11**.  
Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not supported**; it stays available for reference and can stop at a black window on recent game builds.

> [!IMPORTANT]  
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Option 2: Manual Build and Installation

#### Dependencies

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

#### Cloning and Building Locally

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

# GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# In the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

```python

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it. Full output of every step is always written to `build/<step>.log`.

---

## Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

> [!WARNING]  
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| M3 (base, 8-core) — 14" MBP, 24 GB | Custom; D3DMetal or DXMT — **cap 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

> [!IMPORTANT]  
> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

### Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching.
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher).
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure if you experience VRAM-induced stutters.
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.  
➜ See **[docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)** for measured numbers on memory-constrained Macs.

---

## Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive.

### Summary Flow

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

### The Two Novel Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

| Bug | Problem | Fix | Result |
|-----|---------|-----|--------|
| **1: Multi-byte NOP (`0F 1F`)** | VMProtect emits multi-byte `0F 1F` NOPs pervasively. Rosetta 2 erroneously raises an illegal-instruction fault on them, triggering an infinite SEH recursive fault loop and stack overflow. | Decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past the instruction. | VMProtect executes smoothly without crashing. |
| **2: Privileged instruction (`mov reg, cr3`)** | ACE's driver reads `CR3` as an anti-VM probe. On Linux this is `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it arrives as an invalid-opcode fault → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE aborts with "driver error 13". | In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. | ACE's anti-VM check passes completely. |

### The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. These patches were ported to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines):** Guarded mutex primitives, process/session metadata, token & security functions, bug check callbacks, memory & thread tracking.
2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** tpshell hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub.
3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

### Surgical Module Swap Architecture

Instead of replacing the entire CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NO

# Executive Summary — Endfield_FineWine Project History

> **Project:** Endfield_FineWine  
> **Section:** Project History  
> **Status:** ✅ Working (verified 2026-09-23)  
> **Maintainer:** [stoicswe](https://github.com/stoicswe)  
> **Repository:** [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)

This page is the executive summary for the **Project History** section of the Endfield_FineWine wiki. It provides a high-level overview of what the project is, why it exists, how it works, and where to find the detailed engineering documentation. For the full step-by-step setup guide, see [installation.md](../installation.md).

---

## Current Status

| Milestone | Status | Details |
|-----------|--------|---------|
| **Game launch** | ✅ Working | Arknights: Endfield launches and reaches the login screen on Apple Silicon macOS under patched CrossOver Wine. |
| **VMProtect/TenProtect ("tpshell")** | ✅ Bypassed | Two novel Rosetta 2 signal-handling fixes allow the protector to execute without crashing. |
| **ACE anti-cheat** | ✅ Passing | `ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` load and initialize. No more "driver error 13". |
| **Graphics rendering** | ✅ Working | DirectX 11 via DXMT (`-force-d3d11`) renders correctly through Apple's Metal framework. |
| **ACE-CORE regression** | ✅ Fixed | Late-2026 `ACE-CORE*.sys` driver regression resolved via `DriverInit` return-address bits and `lsass.exe` stub. |
| **Gryphline launcher** | ⚠️ Workaround | The launcher's QtWebEngine renderer crashes under Wine's GUI path. Use the direct `wine --cx-app` path or `scripts/launch-endfield.sh`. |

> **Tested hardware:** Apple M4 Pro (MacBook Pro, 24 GB unified memory, macOS 27.0, CrossOver 26.3). Also verified on M3 / macOS 26.5 and base M4 with 16 GB (playable, memory-limited).

---

## Overview

**Endfield_FineWine** is a compatibility project that brings **Arknights: Endfield** to Apple Silicon Macs through a custom-patched **CrossOver Wine** build. It does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself — users bring their own licensed copies of each.

The project provides:

1. **Patches** to CrossOver's (LGPL) Wine — primarily two novel Rosetta 2 bug fixes and a port of the Linux dw-proton anti-cheat patches.
2. **Scripts** to build the patched Wine, swap the modules into a copy of CrossOver, create the game bottle, and launch the game.
3. **Documentation** covering the full engineering story, from the initial failure signature to the working solution.

> **What this is:** compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## The Problem

Before this project, CodeWeavers rated Arknights: Endfield **"Installs, Will Not Run"**, and the community consensus was that CrossOver + Endfield was impossible. The game was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`) — emitted multi-byte `0F 1F` NOPs that Rosetta 2 mis-handled, causing an infinite SEH exception loop and stack overflow before the game even loaded.
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`) — probed the environment via `KiUser*Dispatcher` hooks and called Windows kernel APIs (`ntoskrnl.exe`) that stock Wine did not implement.
3. **Graphics translation pipeline** — Endfield defaults to Vulkan/DirectX 12, neither of which renders correctly under CrossOver 26.3 without additional configuration.

The repository is the **first known working setup**, plus the full engineering write-up of how each blocker was found and resolved.

---

## The Solution

The solution combines **two novel Rosetta 2 discoveries**, a **port of the Linux dw-proton anti-cheat patches**, and **surgical module replacement** into CrossOver.

### 1. Rosetta 2 Signal-Handling Fixes (`signal_x86_64.c`)

Both fixes reside in Wine's x86_64 Unix signal handler and address bugs in how Apple's Rosetta 2 translates and raises CPU exceptions on ARM64 hardware.

| Fix | Problem | Result |
|-----|---------|--------|
| **Multi-byte NOP skip** (`0F 1F`) | VMProtect emits `0F 1F` NOPs pervasively; Rosetta 2 raises illegal-instruction faults on them, triggering a collided-unwind stack-overflow loop. | Decode the NOP length and advance `RIP` past it. VMProtect executes smoothly. |
| **Privileged instruction classification** (`mov cr3`) | ACE's driver reads `CR3` as an anti-VM probe. Rosetta 2 generates an invalid-opcode fault instead of `#GP`, so Wine delivered the wrong exception code and ACE aborted with "driver error 13". | Inspect the faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`, matching Linux behavior. ACE's anti-VM check passes. |

Both are **general CrossOver-on-Apple-Silicon bugs** and are worth upstreaming to CodeWeavers (see WineHQ Bug 45083 as reference).

### 2. dw-proton Anti-Cheat Port

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE execution under Proton. The project ports these to CrossOver's Wine 11.0:

- **17 `ntoskrnl.exe` kernel backports** — guarded mutex primitives, process/session metadata, token & security functions, bug-check callbacks, memory & thread tracking.
- **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — satisfies tpshell's dispatcher hooks without exposing real dispatcher addresses.
- **`NtDelayExecution` via QPC timing** (`ntdll.so`) — high-resolution QueryPerformanceCounter spin loops avoid anti-cheat timeouts.

### 3. Surgical Module Swap

Instead of replacing the entire CrossOver app, only **three core modules** are swapped into a copy of CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

An `LC_RPATH` injection (`@loader_path/../../../lib64`) ensures `cxcompatdb.so` and D3DMetal initialize correctly.

### 4. Graphics Configuration

The recommended setup (October 2026):

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (optional, highly recommended) |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX fix |

> **Important:** Endfield must run in **DirectX 11** mode. It defaults to Vulkan/DX12, which fail under CrossOver 26.3. Use the launcher's "Launch with DirectX 11" or pass `-force-d3d11`.

---

## Project History & Milestones

The documentation is organized into research-phase archives (`00`–`09`) and implementation results (`10`–`14`). The unnumbered pages are user-facing guides.

### Research Phase (Superseded but Preserved)

| Doc | Description |
|-----|-------------|
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | Pre-work summary: blocker, Linux fix, macOS obstacles, go/no-go framework. ⚠️ Superseded — incorrectly states Unreal Engine 5; the engine is **Unity IL2CPP**. |
| [01-ACE-Anticheat-and-Endfield.md](01-ACE-Anticheat-and-Endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine. |
| [02-dwproton-ACE-Patches.md](02-dwproton-ACE-Patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape. |
| [03-CrossOver-Wine-Architecture.md](03-CrossOver-Wine-Architecture.md) | CrossOver's Wine on macOS: `win32on64`, Rosetta 2, arm64 transition, bundle layout. |
| [04-Building-CrossOver-Wine.md](04-Building-CrossOver-Wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source. |
| [05-Swapping-into-CrossOver.md](05-Swapping-into-CrossOver.md) | Getting a custom Wine into `CrossOver.app`: CXPatcher's mechanism, swapping, code-signing, SIP, quarantine. |
| [06-Graphics-and-GPTK.md](06-Graphics-and-GPTK.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys. |
| [07-Rosetta-and-Windows-Spoofing.md](07-Rosetta-and-Windows-Spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever. |
| [08-Risks-Unknowns-Open-Questions.md](08-Risks-Unknowns-Open-Questions.md) | Ranked risk register and contradictions between sources. |
| [09-Implementation-Roadmap.md](09-Implementation-Roadmap.md) | Ordered, de-risking milestone plan with concrete commands. |

### Implementation Results

| Doc | Description |
|-----|-------------|
| [10-Milestone-1-Results.md](10-Milestone-1-Results.md) | The real failure signature captured on stock CrossOver — the stage-1 protector loop. |
| [11-Linux-vs-macOS-Comparison.md](11-Linux-vs-macOS-Comparison.md) | Linux vs macOS log comparison: why dw-proton patches were necessary-but-not-sufficient. |
| [12-Stage1-Protector-Fault.md](12-Stage1-Protector-Fault.md) | The stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ Solved. |
| [13-Working-Solution.md](13-Working-Solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and graphics/rpath lessons learned. |
| [14-ACE-CORE-Regression.md](14-ACE-CORE-Regression.md) | Root cause found (Oct 2026): the new `ACE-CORE*.sys` driver bugcheck and the downstream fix to port. |
| [15-Launcher-QtWebEngine-Crash.md](15-Launcher-QtWebEngine-Crash.md) | ⚠️ Unresolved: Gryphline launcher Chromium renderer crash. Workaround: direct wine path. |

### User Guides

| Doc | Description |
|-----|-------------|
| [installation.md](../installation.md) | Full requirements, building, deploying, bottle creation, installation, running, debug logging. |
| [graphics-performance.md](../graphics-performance.md) | DirectX-11 rule, backend selection, optional GPTK4 upgrade. |
| [troubleshooting.md](../troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.). |
| [14-Performance-on-16GB-Macs.md](14-Performance-on-16GB-Macs.md) | Measured memory/CPU/GPU behavior on 16 GB Macs, memory-pressure freeze, settings that play well. |

---

## Technical Architecture at a Glance

```mermaid
flowchart TD
    Game["Endfield.exe
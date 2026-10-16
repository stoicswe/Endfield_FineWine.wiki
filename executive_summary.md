# Executive Summary — Endfield_FineWine (Project History)

> **Project:** Endfield_FineWine  
> **Section:** Project History  
> **Status:** ✅ Working — login screen and gameplay achieved on Apple Silicon macOS  
> **Last Updated:** 2026-10-15  
> **Maintainer:** [stoicswe](https://github.com/stoicswe)  

This page is the high-level executive summary of the Endfield_FineWine project. It explains what the project is, why it exists, what was solved, how it works, and where things stand today. For step-by-step setup instructions, see the [Installation Guide](installation.md). For deep technical details, see the [Technical Architecture](technical.md) document.

---

## 1. What This Project Is

**Endfield_FineWine** is a set of compatibility patches, build scripts, and deployment tooling that allows **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched **CrossOver Wine** build.

It is **not** a game client, a crack, or a redistributed copy of CrossOver, Wine, or the game. You must bring your own licensed copies of CrossOver and Arknights: Endfield. The project provides:

- **Patches** to CrossOver's Wine (LGPL-2.1-or-later) that fix Rosetta 2 signal handling and port Linux anti-cheat compatibility work.
- **Scripts** to build the patched Wine, swap the patched modules into a copy of CrossOver, re-sign the bundle, create the game bottle, and launch the game.
- **Documentation** covering the full engineering investigation, from the initial failure capture to the working solution.

> **What this is:** compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 2. The Problem We Solved

Before this project, CodeWeavers rated Arknights: Endfield as **"Installs, Will Not Run"**, and the community consensus was that CrossOver + Endfield was impossible. The game was blocked by three independent layers:

| Blocker | Component | What it does |
|---------|-----------|--------------|
| **Protector layer** | VMProtect / TenProtect ("tpshell") in `EndfieldBase.dll` | Anti-tamper obfuscation that runs before the game and ACE |
| **Anti-cheat** | ACE (Anti-Cheat Expert) by Tencent | User-mode + kernel driver components that call Windows kernel APIs Wine does not implement |
| **Graphics** | Unity IL2CPP renderer | Defaults to Vulkan/DirectX 12, neither of which renders correctly under stock CrossOver 26.3 |

On Linux, the [dw-proton](https://dawn.wine/) project solved the anti-cheat layer with four Wine patches. On macOS, the situation was harder because CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2**, adding exception-delivery, memory-layout, and timing divergence that the Linux fixes did not address.

---

## 3. The Solution (Technical Highlights)

The project combines **two novel Rosetta 2 bug fixes**, a port of the Linux **dw-proton** anti-cheat patches, and a **surgical module swap** into CrossOver.

### 3.1 Two Novel Rosetta 2 Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

1. **Multi-byte NOP skip (`0F 1F`)** — VMProtect emits hundreds of thousands of `0F 1F` NOPs. Rosetta 2 erroneously raises an illegal-instruction fault on them, causing an infinite SEH "collided unwind" loop and stack overflow. The fix decodes the instruction length and advances `RIP` past the NOP.
2. **Privileged instruction classification (`mov reg, cr3`)** — ACE's kernel driver reads the `CR3` control register as an anti-VM probe. On Linux this produces `EXCEPTION_PRIV_INSTRUCTION`; under Rosetta 2 it arrives as `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to abort with "driver error 13". The fix inspects the faulting opcode and delivers the correct exception code.

### 3.2 Anti-Cheat Port (from dw-proton)

Ported from the Linux dw-proton project to CrossOver's Wine 11.0:

- **17 `ntoskrnl.exe` kernel backports** — functions ACE's driver calls, including guarded mutexes, process/session metadata, token/security routines, and memory/thread tracking.
- **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — satisfies tpshell's dispatcher hooking by returning an `int3` stub instead of real dispatcher addresses.
- **`NtDelayExecution` QPC timing** (`ntdll.so`) — high-resolution spin loops to avoid anti-cheat timing timeouts.

### 3.3 Surgical Module Swap

Instead of replacing the entire CrossOver app, only **three core modules** are swapped into a copy of `CrossOver.app`:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

An `LC_RPATH` fix (`@loader_path/../../../lib64`) is injected into `ntdll.so` so that CrossOver's `cxcompatdb.so` loads correctly and the D3DMetal graphics backend initializes.

### 3.4 Graphics Pipeline

The recommended configuration is **DXMT (`-force-d3d11`)**:

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (D3D11 → Metal translation layer)
       │
       ▼
Apple Silicon GPU (Metal)
```text

- **DXMT** is thinner and faster than D3DMetal, uses ~8–12 GB RAM vs ~16 GB, and is the path that achieves 120 FPS on Max settings.
- **GPTK4** is optional and upgrades the separate D3DMetal backend; it is **not** required for DXMT.
- DirectX 12 and native Vulkan do not render correctly under stock CrossOver 26.3; DirectX 11 is required.

---

## 4. Current Capabilities & Limitations

### ✅ What Works

- VMProtect/TenProtect protector (`EndfieldBase.dll`) runs without crashing
- **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`; no more "driver error 13"
- Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- Graphics via Apple D3DMetal / DXMT
- **Login screen renders** — the game is playable to account login and beyond
- Tested on **M4 Pro** (24 GB, macOS 27.0, CrossOver 26.3) and **M3** (macOS 26.5)

### ⚠️ Known Limitations

| Issue | Status | Workaround |
|-------|--------|------------|
| **Gryphline launcher crash** (QtWebEngine renderer) | Unresolved | Use the direct `wine --cx-app` path via the `Arknights Endfield.app` alias, or `scripts/launch-endfield.sh` |
| **ACE-CORE watchdog** (`KeBugCheckEx 0x65636154 "Tace") | Cosmetic — gameplay unaffected | None needed; user-mode ACE path stays connected |
| **Graphics renderer resets after game updates** | Recurring | Re-select DirectX 11 in the launcher or use `-force-d3d11` |
| **MacBook Air** | Not supported | No active cooling; severe thermal throttling |

---

## 5. Hardware & Performance

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB Unified Memory), macOS 27.0, CrossOver 26.2/26.3:

| Setting | Value |
|---------|-------|
| **Configuration** | DXMT + `-force-d3d11` + TAAU |
| **Max Settings FPS** | ~120 FPS (occasional minor stutters) |
| **RAM Usage** | ~8–12 GB |
| **GPU Bound?** | No — CPU + RAM bound |
| **Thermals** | ~90 °C under sustained play (actively cooled Macs only) |

> **⚠️ MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

For 16 GB Macs, see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md). The game runs at Low/Medium settings but memory is the limiting factor.

---

## 6. Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| Fix1["Rosetta Fix 1: Decode & skip NOP faults"]
    Fix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| Fix2["Rosetta Fix 2: EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 (-force-d3d11)| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```javascript

All other CrossOver libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

---

## 7. Quick Start

### Using the Patcher (Recommended)

Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Releases also ship `Arknights.Endfield.app.zip` — the double-clickable launcher alias.

### Manual Build & Install

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app
```text

Then install the Gryphline launcher into the "Arknights Endfield" bottle and launch via the double-clickable **`Arknights Endfield.app`** created next to the patched CrossOver.

Full requirements and instructions: **[Installation Guide](installation.md)**.

---

## 8. Project History & Milestones

The project followed a

# Endfield_FineWine — The Working Solution  
**How It Works (Section of the Endfield_FineWine Wiki)**  

---

## Table of Contents
1. [Overview](#overview)  
2. [Why Was It Previously “Installs, Will Not Run”?](#why-was-it-previously-installs-will-not-run)  
3. [The Two Novel Discoveries: Rosetta 2 Bugs](#the-two-novel-discoveries-rosetta-2-bugs)  
4. [The Anti‑Cheat Port (dw‑proton)](https://dawn.wine/dawn-winery/dwproton)  
5. [Surgical Module Swap Architecture](https://docs/03-crossover-wine-architecture.md)  
6. [Graphics Translation Pipeline](#graphics-translation-pipeline)  
7. [Quick Start – Manual Build & Installation](#quick-start–manual-build-and-installation)  
8. [Step‑by‑Step Workflow](#step-by-step-workflow)  
9. [Hardware Specs & Real‑World Performance](#hardware-specs--real-world-performance)  
10. [Technical Deep Dive – Under the Hood](#technical-deep-dive-under-the-hood)  
11. [Performance Notes & Tuning](#performance-tuning)  
12. [Troubleshooting Common Failures](#troubleshooting-common-failures)  
13. [Licensing, Credits & Contributing](#licensing-credits-contributing)  
14. [Related Documentation](#related-documentation)  

---

## 1. Overview

**Endfield_FineWine** brings *Arknights: Endfield* (Unity IL2CPP) to run smoothly on **Apple Silicon macOS** using **CrossOver Wine**. After years of being rated **“Installs, Will Not Run”**—blocked by three independent layers—the project has finally made it playable again.

> **What this is:** A set of **patches** to CrossOver’s LGPL Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game. You bring your own licensed copies of each.

### ⚠️ Scope & Ethics
- Own the game; this is compatibility work (same category as Valve’s Proton on Linux)—no in-game advantage, no modified logic, no DRM circumvention.
- Running unsupported configurations may violate Terms of Service; you take the associated risks.

> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  

---

## 2. Why Was It Previously “Installs, Will Not Run”?

Three independent layers were blocking Endfield on macOS:

| Layer | What it blocks |
|-------|----------------|
| **1. VMProtect / TenProtect (“tpshell”) protector** (`EndfieldBase.dll`) | Anti-debug/obfuscation triggers execute faults before ACE even loads. |
| **2. ACE Anti‑Cheat Expert (ACE)** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`) | Kernel driver checks fail because Wine cannot load real Windows kernel exports. |
| **3. Graphics translation pipeline** (Unity IL2CPP → DirectX 11/Vulkan → Metal) | Unity engine uses D3DMetal/DXMT/MoltenVK incorrectly on macOS. |

This combination was deemed impossible until the following engineering breakthroughs were discovered and implemented.

---

## 3. The Two Novel Discoveries: Rosetta 2 Bugs

Both fixes reside in **`dlls/ntdll/unix/signal_x86_64.c`** (Wine’s x86_64 Unix signal handler).

### 🔹 Bug 1: Rosetta faults on a multi‑byte NOP (`0F 1F`)
- **Problem:** VMProtect emits hundreds of thousands of multi‑byte `0F 1F` NOPs (e.g., `0F 1F C1 = nop ecx`). Under standard hardware they’re harmless no‑ops. Under Rosetta 2 some forms raise an illegal‑instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine’s SEH exception handling → infinite recursive fault loop (“collided unwind”) and stack overflow before the game loads.
- **Fix:** When an illegal instruction fault arrives on `0x0F 0x1F`, decode the instruction length (modrm/SIB/offset) and increment `RIP` past the instruction.  
- **Result:** VMProtect executes smoothly without crashing.

### 🔹 Bug 2: Rosetta mis‑classifies privileged instructions (`mov reg, cr3`)
- **Problem:** ACE’s kernel driver reads `mov rbx, cr3` as an anti‑virtual‑machine probe. On real hardware/Linux it causes a General Protection Fault (#GP); Wine translates to `EXCEPTION_ILLEGAL_INSTRUCTION`. Under Rosetta 2 it becomes an *invalid opcode* fault, so Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE fails with **driver error 13**.
- **Fix:** Inspect the faulting opcode with Wine’s `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE’s anti‑VM check passes completely.

> These are general CrossOver‑on‑Apple‑Silicon bugs worth reporting upstream to CodeWeavers (see [Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)).

---

## 4. The Anti‑Cheat Port (from Linux dw‑proton)

Linux’s **dw‑proton (Dawn Winery)** solved ACE execution under Proton. The same patches were ported to CrossOver’s Wine 11.0:

1. **17 `ntoskrnl.exe` kernel backports** – guarded mutex primitives, process/session metadata, token security, bug‑check callbacks, memory tracking.
2. **KiUser\*Dispatcher int3 spoof** (`kernel32.dll`) – defeats tpshell’s hook detection.
3. **NtDelayExecution via QPC timing** (`ntdll.so`) – replaces relative waits with high‑resolution QueryPerformanceCounter spin loops.

These patches fix:
- Memory protection page‑faults loops,
- Timing‑sensitive sleep granulary checks,
- Driver entry abort checks (CVE‑2024‑22830).

> Source: [02‑dwproton‑ace-patches.md](02-dwproton-ace-patches.md), [14‑ace-core-regression.md](14-ace-core-regression.md).

---

## 5. Surgical Module Swap Architecture

Instead of rebuilding the entire monolithic CrossOver app, only **three core modules** are swapped into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|-----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes + NOP skip + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em‑backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

### The `@loader_path` / `cxcompatdb.so` Dependency
`nxdll.so` dynamically loads `cxcompatdb.so` at startup to configure graphics backends. Because our minimal build lacked the custom rpath, `cxcompatdb.so` silently failed to load → fallback to WineD3D → error `80004005`.  
Our scripts bake `@loader_path/../../../lib64` into `ntdll.so`’s `LC_RPATH` using `install_name_tool`.

---

## 6. Graphics Translation Pipeline

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) – highly recommended |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; **DLSS via MetalFX** with NGX resource‑parameter fix below |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Smooth, fast (~8–12 GB RAM) |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but slower |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compile stutter |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | ❌ White screen | `vkd3d` can’t compile DXIL |

#### DLSS under DXMT
- Stock CrossOver 26.3’s bundled DXMT 0.80 has an NGX resource‑parameter bug → black screen. Use **TAAU** or **AMD FSR3** unless you apply the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).
- With the NGX fix, enable **DLSS (MetalFX)** via `DXMT_ENABLE_NVEXT=1`.
- **GPTK4** (Apple’s Game Porting Toolkit 4) is **highly recommended** for best performance (≈120 fps, ~50% less RAM). It upgrades the separate D3DMetal backend; do not expect it to change DXMT FPS.

### Why DXMT + `-force-d3d11` Wins
1. Thinner translation layer (almost 1:1 D3D11→Metal mapping).
2. GPTK4 synergy improves Metal shader compilation.
3. EFMI mod compatibility.
4. Stable frame pacing (no shader compilation stutter).
5. **~8–12 GB RAM vs 16 GB** → up to **50% reduction**.

> ⚠️ **Important:** GPTK4 is macOS 27‑era software; treat as optional advanced upgrade.

---

## 7. Quick Start

> **[!IMPORTANT]** Fresh installs: order matters. Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with its bundle identifier, so a bottle or launcher made in the stock app keeps opening the stock CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re‑create them from the patched copy.

### Using the Patcher.app
- **Create Patched Copy…** produces the patched CrossOver on its own.
- **Automated Setup…** does the whole fresh install: creates patched copy, optionally installs Apple’s GPTK4/D3DMetal, asks to download the Gryphline installer, reviews bottle settings (Windows 11 64‑bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle and starts the installer.

### Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # build the patched Wine (deps → fetch → patch → configure → build)
./scripts/swap-into-crossover.sh     # deploy into a copy of CrossOver → /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
open /Applications/CrossOver_Endfield_Patch.app
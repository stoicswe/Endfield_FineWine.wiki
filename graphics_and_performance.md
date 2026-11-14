# Graphics & Performance — Endfield_FineWine User Guide

## Overview

This page covers the graphics backend configuration, performance optimization, and rendering pipeline for **Arknights: Endfield** running on Apple Silicon macOS via the patched CrossOver Wine build. After successfully launching the game past the anti-cheat protections, this guide helps you optimize the rendering experience for your specific hardware configuration.

> **Note:** Graphics optimization is only relevant **after** the game passes the anti-cheat and reaches the login screen. The anti-cheat fixes are covered in other documentation sections.

---

## Renderer Selection

Endfield defaults to **Vulkan**, but under CrossOver on macOS, the rendering path depends heavily on your chosen backend. The game's renderer choice and the bottle's graphics backend are **two independent dials**.

### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended for best performance on Apple Silicon |
| **Launch Flag** | `-force-d3d11` | Required — DX12 white-screens under CrossOver 26.3 |
| **GPTK Patch** | Optional (see below) | GPTK4 upgrades D3DMetal, not DXMT |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT 0.80 | DLSS requires NGX fix (see below) |
| **MSync** | `on` (default) | Reduces latency; disable if experiencing stalls |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

> **GPTK4 Note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

---

## Graphics Backend Details

### DXMT (D3D11 → Metal Translation)

**DXMT** is CrossOver's own D3D11→Metal translation layer. It maps DirectX 11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces.

**Key advantages:**
- Thinner translation layer → better FPS
- GPTK4 synergy: GPTK4 patch improves Metal shader compilation, benefiting DXMT more than D3DMetal
- Mod compatibility: EFMI's 3DMigoto `d3d11.dll` wrapper chains through DXMT's D3D11 implementation
- Dramatically lower memory usage: ~8–12 GB RAM vs D3DMetal's ~16 GB (up to 50% reduction)

**DLSS under DXMT:**
- **Stock CrossOver 26.3 / DXMT 0.80:** Use **TAAU** or **AMD FSR3**. The bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen.
- **DXMT with the NGX fix (3Shain/dxmt#235):** DLSS upscaling works through MetalFX. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

### D3DMetal (Apple's Game Porting Toolkit)

D3DMetal is Apple's direct DirectX → Metal translation layer, included in CrossOver as D3DMetal 3.0 (equivalent to GPTK 3.0).

**When to use:**
- If you prefer the D3DMetal path over DXMT
- For GPTK4 upgrades (see "Installing GPTK4" below)
- When DXMT-specific features aren't needed

**Performance:** Generally slower than DXMT, with higher RAM usage (~16 GB vs ~8–12 GB).

### Vulkan Renderer

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

**Important notes:**
- **CrossOver's stock MoltenVK (1.2.10)** has a swapchain recreation bug — changing FPS or V-Sync turns the window black.
- **Patched MoltenVK 1.4.2** (bundled by the Patcher) fixes this black-screen issue.
- **Vulkan + FSR3** can outperform DX11 on base M-series Macs (better frame pacing, ~half the GPU memory).
- **No DLSS under Vulkan** — the game offers TAAU and AMD FSR3 instead.

**To launch with Vulkan:**
```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

---

## Performance Optimization

### Hardware Specs & Real-World Performance

**Tested Machine:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.2.0 / 26.3.0.

Also tested on M3 / macOS 26.5.

#### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom; D3DMetal or DXMT — **cap 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — see below | — |

> **WARNING:** CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS. Use **TAAU** or **AMD FSR3** on that build.

#### Base M3 / 8-core Macs (measured)

> **Measured on:** MacBook Pro 14" (Mac15,3), Apple **M3** — **8-core CPU (4 P + 4 E)**, 10-core GPU, **24 GB** unified memory, macOS 27.2, patched CrossOver 26.3 with **GPTK 4 (D3DMetal backend)**, 2026-10-16. The game was rendering at **2560×1600**, Custom quality, Volumetric Fog/Cloud high.

| Metric (observed in play) | Value |
|---|---|
| GPU utilisation (`ioreg` "Device Utilization %") | **67–99 %** |
| GPU memory in use | ~6.2 GB |
| `Endfield.exe` physical footprint | **~11.8 GB** |
| Free memory / compressor | **~32–151 MB free**, **~9.3 GB** compressed |
| Page-ins | ~1,300/s sustained |
| Load average | **13–16** on 8 cores |
| Game CPU (`ps`) | 265–352 % |
| `MTLCompilerService` | **126–218 % CPU, continuous** |

**What helps, in order of impact:**
1. **Cap the frame rate.** Set in-game **60 FPS**; with D3DMetal you can also export `D3DM_MAX_FPS=60`.
2. **Lower the render load.** Drop to **1080p-class resolution** (or ~70–80% render scale) and lower **Texture Quality**.
3. **Prefer the DXMT backend for memory headroom.** On DXMT the game uses roughly **half the RAM** of the D3DMetal path.
4. **Close background apps.** On this 24 GB machine the launcher's own `Games.exe` (~1 GB) and `PlatformProcess.exe` (~1.16 GB) stayed resident alongside Discord, Apple Music, LM Studio and Safari.
5. **Watch for the permanent freeze.** If swap climbs to several GB with free memory near zero and the picture freezes while sound keeps playing, force-quit and relaunch.

#### Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.
- **Swap Pressure:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. Unified memory means GPU VRAM allocations (5–6 GB) and system RAM share the same pool.

### Memory-Constrained Macs (16 GB)

> **TL;DR:** Endfield runs on a 16 GB Mac, and at mostly Low settings it is very playable — but memory is the limit, not the GPU. Quit other apps before playing.

**What was measured on a 16 GB M4 (10-core CPU):**

| | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|---|---|---|
| Endfield.exe memory (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| GPU memory in use (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs) | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| `kernel_task` (includes the memory compressor) | 47% CPU | not measured |

**The memory-pressure freeze:** In session 1, teleporting into a large area froze the picture while **the sound kept playing**. The machine looked like:
- One game thread (the Unity main/render thread) at ~99–100% CPU for 5+ minutes
- GPU memory in use collapsed from 5.4 GB to 0.4 GB, GPU mostly idle
- No `Player.log` output after the new area's assets finished loading
- Disk paging had calmed down to a few MB/s — the stall persisted after swapping did

**Settings that work on 16 GB:**
- Graphics Quality *Very Low*, then customised
- Resolution 1800×1169 fullscreen; FPS 120, V-Sync off
- Global and Teammate Skill Effects *Low*
- Shadow Quality *Very Low*
- **Texture Quality *Medium***
- Volumetric Fog off, Volumetric Cloud *Very Low*
- Anisotropic ×4
- Ambient Occlusion *Very Low*
- Scene / Ambient Details and Vegetation Density *Low*
- Screen Space Reflections off
- Image Enhancement **NVIDIA DLSS → DLAA**, Sharpening 0
- NVIDIA Reflex on
- Contact Shadows on

### Vulkan Renderer (16 GB Macs)

Same Mac, 2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh`:

| | Vulkan, CrossOver's MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (session 2) |
|---|---|---|---|
| Endfield.exe memory (`top` MEM) | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | smooth until an FPS change turned it black | smooth; FPS, V-Sync and frame-generation changes were fine | "seriously very playable" |

Vulkan felt smoother than DX11, with better frame pacing. The main thread is still at ~100% under Rosetta, but the GPU is busier and uses about half the memory.

**Settings that played best (stock 1.4.2):**
- Graphics Quality *Custom*; Fullscreen 1800×1169
- **FPS 60, V-Sync off**
- Global and Teammate Skill Effects *Low*
- Shadow Quality *Very Low*
- **Texture Quality *High***
- Volumetric Fog off, Volumetric Cloud *Very Low*
- Anisotropic ×1
- Ambient Occlusion *Very Low*
- Scene / Ambient Details and Vegetation Density *Low*
- Chromatic Aberration off
- Screen Space Reflections off
- Image Enhancement **AMD FSR3 → Native AA

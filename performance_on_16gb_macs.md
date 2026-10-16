# Performance on 16 GB Macs

> **⚠️ Important:** This documentation covers performance characteristics for Arknights: Endfield on Apple Silicon Macs with 16 GB unified memory. Performance is heavily dependent on memory management, not GPU capability. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for measured data and [graphics-performance.md](graphics-performance.md) for graphics backend configuration.

## Overview

Running Arknights: Endfield on a 16 GB Apple Silicon Mac is feasible but memory-constrained. The game's GPU allocations (5–6 GB) share unified memory with the OS and other applications, meaning a 16 GB Mac has less effective graphics memory than a PC with 16 GB RAM + 8 GB graphics card.

**Key constraint:** Unified memory architecture means GPU VRAM and system RAM compete for the same physical pool. Even high-end M-series chips experience significant swap pressure under sustained gameplay.

## Hardware Considerations

| Mac Tier | Configuration | Expected FPS |
|----------|--------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

> **⚠️ MacBook Air is OFF-LIMITS:** No active cooling fans. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

## Performance Characteristics

### CPU & Thermal Behavior

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.
- **Swap Pressure:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. Even an M4 Pro experiences significant swap pressure under sustained play.

### Memory Behavior (Measured on M4, 16 GB)

| Metric | Value |
|--------|-------|
| Endfield.exe memory (`top` MEM) | 8.9 GB (Session 1, D3DMetal 3.0, other apps open) → 7.7 GB → 11 GB (Session 2, GPTK 4.0b2, browsers/chat closed) |
| GPU memory in use (AGX "In use system memory") | 5.4 GB → 5.3 → 6.2 GB |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages → 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% → ~100%, 27–36%, 20–26% |
| `kernel_task` (includes memory compressor) | 47% CPU |

### Memory-Pressure Freeze

In sustained play, teleporting into large areas can cause a freeze where:
- One game thread (Unity main/render) stays at ~99–100% CPU for 5+ minutes
- GPU memory collapses from 5.4 GB to 0.4 GB, GPU mostly idle
- Sound continues playing while picture is frozen
- Never recovers — force-quit `Endfield.exe`, free memory, and relaunch

**Early warning:** Swap climbing past ~6 GB with free memory near zero.

## Settings That Work on 16 GB Macs

### Recommended Starting Point (Very Playable)

| Setting | Value |
|---------|-------|
| Graphics Quality | Very Low → customize |
| Resolution | 1800×1169 fullscreen |
| FPS | 120, V-Sync off |
| Global & Teammate Skill Effects | Low |
| Shadow Quality | Very Low |
| **Texture Quality** | **Medium** (main memory lever) |
| Volumetric Fog | Off |
| Volumetric Cloud | Very Low |
| Anisotropic | ×4 |
| Ambient Occlusion | Very Low |
| Scene / Ambient Details & Vegetation Density | Low |
| Screen Space Reflections | Off |
| Image Enhancement | **NVIDIA DLSS → DLAA**
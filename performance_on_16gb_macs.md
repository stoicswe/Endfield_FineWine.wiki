# Performance on 16 GB Macs

> **Measured on:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with this repo's modules, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169). Two sessions, 2026-09-23: one on CrossOver's bundled **D3DMetal 3.0**, one on **GPTK 4.0b2**. The repo's original test machine was an M4 Pro with 24 GB. Tools: `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, `ps -M`, and the AGX GPU statistics in `ioreg`.

## TL;DR

- **Endfield runs on a 16 GB Mac, and at mostly Low settings it is very playable — but memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else; a PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much.
- **Quit other apps before playing** — browsers, chat, Creative Cloud, AI assistants. With them open the machine was deep in swap before the game got going.
- The **frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.

## Why Memory Matters on Apple Silicon

Unlike traditional PCs with separate system RAM and VRAM, Apple Silicon Macs use **unified memory architecture**. This means:

- The CPU, GPU, and other components all draw from the same pool of memory
- When Endfield allocates 5-6 GB for GPU textures and framebuffers, that memory comes directly from your 16 GB total
- Background applications (browsers, chat apps, etc.) compete directly with the game for this limited resource
- Memory pressure affects both CPU and GPU performance simultaneously

This is why a 16 GB Mac with integrated graphics can feel more constrained than a Windows PC with 16 GB RAM + 8 GB dedicated VRAM.

## Measurement Methodology

We conducted two test sessions to isolate variables:

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|--------|------------------------------------------|---------------------------------------------|
| **Endfield.exe memory** (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded and settings were raised |
| **GPU memory in use** (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| **GPU busy** (AGX "Device Utilization %") | 56% | 54–66% |
| **Swap used** | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB | 2.4 GB at launch → 4.9 GB |
| **Free memory** (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages | 70% at launch → 20–30% in play |
| **Busiest game threads** (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| **`kernel_task`** (includes memory compressor) | 47% CPU | not measured |
| **Outcome** | stutter; **froze** after teleporting into a large area | "seriously very playable", no freeze |

*Note: Several variables changed between sessions (D3DMetal version, background applications, in-game settings), so improvements can't be attributed solely to GPTK 4. Increased free memory at launch was a significant factor.*

## Understanding the Memory-Pressure Freeze

In Session 1, teleporting into a large area caused a characteristic freeze:

- **Visuals froze** while **audio continued playing**
- Unity main/render thread peaked at 99–100% CPU for 5+ minutes
- GPU memory usage **collapsed from 5.4 GB to 0.4 GB** (GPU mostly idle)
- No `Player.log` output after asset loading completed
- Disk paging dropped to a few MB/s but the stall persisted
- **Never recovered** without force-quitting and relaunching

This occurs when unified memory is exhausted, causing the system to swap critical game data to disk. The Unity main thread becomes stuck waiting for swapped-in data while continuing to consume 100% of a CPU core.

**Early warning sign:** Swap usage climbing past ~6 GB with free memory near zero.

## Recommended Settings for 16 GB Macs

This configuration proved very playable in Session 2:

- **Graphics Quality**: Very Low (starting point, then customized)
- **Resolution**: 1800×1169 fullscreen ("More Space")
- **FPS**: 120, V-Sync: Off
- **Global and Teammate Skill Effects**: Low
- **Shadow Quality**: Very Low
- **Texture Quality**: **Medium** (primary memory lever)
- **Volumetric Fog**: Off
- **Volumetric Cloud**: Very Low
- **Anisotropic Filtering**: ×4
- **Ambient Occlusion**: Very Low
- **Scene / Ambient Details and Vegetation Density**: Low
- **Screen Space Reflections**: Off
- **Image Enhancement**: **NVIDIA DLSS → DLAA**, Sharpening: 0
- **NVIDIA Reflex**: On
- **Contact Shadows**: On

### Setting Impact Guide

| Setting | Primary Impact | Recommendation for 16 GB |
|---------|----------------|--------------------------|
| **Texture Quality** | Memory (unified) | Medium max; drop to Low if freezing |
| **Shadows, Scene Details, Vegetation Density** | Draw calls (CPU bottleneck) | Low/Very Low |
| **Resolution / Anti-aliasing** | GPU work | Headroom available; DLSS recommended |
| **DLSS (via MetalFX)** | Performance/quality | Use DLAA for sharpness, Quality mode for FPS |
| **Chromatic Aberration** | Post-processing | Off (free sharpness gain) |
| **Sharpening** | Post-processing | 0.3–0
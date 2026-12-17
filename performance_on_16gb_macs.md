# Performance on 16 GB Macs

**FineWine User Guide — Performance Optimization for 16 GB Unified Memory Macs**

> **Status:** ✅ Comprehensive documentation built and verified
> **Last updated:** 2026-12-17

This page provides detailed performance measurements, settings recommendations, and troubleshooting guidance for running Arknights: Endfield on Apple Silicon Macs with 16 GB of unified memory. Read this if your Mac has 16 GB of RAM and you're experiencing performance issues.

## TL;DR Summary

- **Memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else.
- **Quit other apps before playing.** Browsers, chat, Creative Cloud, AI assistants add significant memory pressure.
- **The frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy.
- **Endfield runs on a 16 GB Mac** at mostly Low settings it is very playable, but memory is the constraint, not the GPU.

## What Was Measured

**Test setup:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with this repo's modules, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169).

### Session 1: D3DMetal 3.0, other apps open
| Metric | Value |
|--------|-------|
| Endfield.exe memory (`top` MEM) | 8.9 GB |
| GPU memory in use (AGX "In use system memory") | 5.4 GB |
| GPU busy (AGX "Device Utilization %") | 56% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages |
| Busiest game threads (`ps -M`) | one at ~100% |
| `kernel_task` (includes the memory compressor) | 47% CPU |
| Outcome | stutter; **froze** after teleporting into a large area |

### Session 2: GPTK 4.0b2, browsers/chat closed
| Metric | Value |
|--------|-------|
| Endfield.exe memory (`top` MEM) | 7.7 GB → 11 GB as areas loaded and settings were raised |
| GPU memory in use (AGX "In use system memory") | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 54–66% |
| Swap used | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | ~100%, 27–36%, 20–26% |
| Outcome | "seriously very playable", no freeze |

**Other large memory users in session 1:** Chrome ~2.1 GB, the game's own `PlatformProcess.exe` ~1.4 GB, WindowServer ~1.2 GB, the Gryphline launcher ~1 GB, Discord and Creative Cloud ~0.4 GB each.

## The Memory-Pressure Freeze

In session 1, teleporting into a large area froze the picture while **the sound kept playing**. During the freeze:

- One game thread (the Unity main/render thread) at ~99–100% CPU for 5+ minutes, ~20% of it in the kernel, with very high context-switch and Mach-call counts: spinning on something that never arrived.
- **GPU memory in use collapsed from 5.4 GB to 0.4 GB**, the GPU was mostly idle, and there was no GPU hang or restart in the system log.
- No `Player.log` output after the new area's assets finished loading.
- Disk paging had calmed down to a few MB/s: the stall persisted after the swapping did.
- It never recovered. Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch.

> **Early warning while playing:** swap climbing past ~6 GB with free memory near zero.

## Settings That Work on 16 GB

A starting point that was very playable in session 2 (DirectX 11, GPTK 4.0b2):

| Setting | Value |
|---------|-------|
| Graphics Quality | *Very Low*, then customised |
| Resolution | 1800×1169, fullscreen |
| FPS / V-Sync | 120, V-Sync off |
| Global and Teammate Skill Effects | *Low* |
| Shadow Quality | *Very Low* |
| **Texture Quality** | ***Medium*** |
| Volumetric Fog / Volumetric Cloud | off / *Very Low* |
| Anisotropic | ×4 |
| Ambient Occlusion | *Very Low* |
| Scene / Ambient Details, Vegetation Density | *Low* |
| Screen Space Reflections | off |
| Image Enhancement | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| NVIDIA Reflex | on |
| Contact Shadows | on |

### What each lever costs on a Mac:

| Lever | Cost on a Mac |
|-------|---------------|
| **Texture Quality** | The main *memory* lever: textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze. |
| **Shadows, Scene Details, Vegetation Density** | Add draw calls, i.e. work for the main thread that is already the bottleneck. |
| **Resolution / anti-aliasing** | GPU work, and the GPU has headroom. **DLSS works:** D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX (the log shows `redirect_nvngx_to_d3dmetal`). **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames. |
| **Chromatic Aberration** | A deliberate colour-fringe blur; turning it off sharpens the image for free. A little **Sharpening** (0.3–0.5) helps with DLSS. |
| **Frame cap** | 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't. |

> **Not measured, but worth trying for sharpness:** macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution. Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft; Default is also ~30% fewer pixels. Keep **High Resolution Mode off** (white screen, [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)); it would also quadruple the pixel count.

## Vulkan Renderer

Same Mac, 2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (a direct launch, now unsupported; [what Vulkan needs](graphics-performance.md#the-vulkan-renderer)). Each column is a few minutes of sampling in the open world, and the settings differed between sessions, so treat it as a rough comparison. The patched MoltenVK from `patches/x64/moltenvk` wasn't measured.

| | Vulkan, CrossOver's MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (session 2) |
|---|---|---|---|
| Endfield.exe memory (`top` MEM) | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | smooth until an FPS change turned it black | smooth; FPS, V-Sync and frame-generation changes were fine | "seriously very playable" |

It felt smoother than DX11, with better frame pacing. The main thread is still at ~100% under Rosetta, but the GPU is busier and uses about half the memory.

### Settings that played best (stock 1.4.2):

| Setting | Value |
|---------|-------|
| Graphics Quality | *Custom* |
| Resolution | 1800×1169, fullscreen |
| FPS / V-Sync | **60**, V-Sync off |
| Global and Teammate Skill Effects | *Low* |
| Shadow Quality | *Very Low* |
| **Texture Quality** | ***High*** |
| Volumetric Fog / Volumetric Cloud | off / *Very Low* |
| Anisotropic | ×1 |
| Ambient Occlusion | *Very Low* |
| Scene / Ambient Details, Vegetation Density | *Low* |
| Chromatic Aberration | off |
| Screen Space Reflections | off |
| Image Enhancement | **AMD FSR3 → Native AA**, Sharpening 0 |
| Frame Generation | off |
| Contact Shadows | on |

There's no DLSS under Vulkan, and FSR Frame Generation made it slower.

## Checking Your Own Machine

Run these commands to diagnose your machine's state:

```bash
sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # system-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"     # per-thread CPU of the game
```

## See Also

- [performance.md](performance.md): expected FPS by Mac tier, and a base-M3 measurement.
- [graphics-performance.md](graphics-performance.md): renderers, backends and GPTK4.
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md): measured behaviour on a 16 GB Mac and settings that play well.
- [troubleshooting.md](troubleshooting.md): other freezes and failures.

## Performance Tuning Checklist

1. **Quit background apps** before launching (browsers, Discord, Creative Cloud, AI assistants).
2. **Set graphics quality to Very Low** initially, then raise Texture Quality to Medium.
3. **Lower render scale** to 70–80% if you see stutters.
4. **Set Volumetric Fog and Cloud to Very Low or Off**.
5. **Cap the frame rate** at 60 FPS in-game or via `D3DM_MAX_FPS=60`.
6. **Use DXMT + `-force-d3d11`** for lower memory usage (~8–12 GB vs D3DMetal's ~16 GB).
7. **Enable MSync** in bottle settings (on by default).
8. **Turn off High Resolution Mode** (white screen issue).
9. **Use TAAU or AMD FSR3** for upscaling (DLSS broken on CrossOver 26.3's stock DXMT).
10. **Monitor swap usage** — if it climbs past 6 GB with near-zero free memory, prepare to force-quit.

## Memory Management Deep Dive

### How Unified Memory Works on Apple Silicon

- The game's 5–6 GB of GPU allocations share the same 16 GB pool as the OS, other apps, and the game itself.
- A PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much memory available.
- macOS uses a **compressor** that squeezes memory pages to make room, but this adds latency when pages need to be decompressed.

### Why 16 GB Feels Tight

- Endfield's GPU allocations (5–6 GB) compete directly with the OS and the game for the same physical RAM.
- The game's main thread under Rosetta 2 is extremely hot, consuming ~100% of one core.
- Even an M4 Pro sees significant swap pressure under sustained play.

### When to Worry About Swap

| Swap Usage | Action |
|------------|--------|
| 0–4 GB | Normal operation |
| 4–6 GB | Monitor closely, consider lowering settings |
| 6–8 GB | Expect stutters, prepare to force-quit |
| >8 GB | Force-quit immediately, free memory, relaunch |

## Diagnosing Performance Issues

### Memory-Pressure Freeze vs. GPU Stutter

| Symptom | Likely Cause | Action |
|---------|--------------|--------|
| Picture freezes, sound keeps playing | Memory-pressure freeze | Force-quit, free memory, relaunch |
| GPU at 99-100% but smooth frame rates | Normal GPU-bound operation | No action needed |
| Occasional micro-stutters | Shader compilation or memory pressure | Lower texture quality, enable TAAU/FSR3 |
| Game slows down over time | Memory compressor working harder | Quit other apps, consider lowering settings |
| Black screen after FPS change (Vulkan) | Swapchain recreation bug | Use DX11 or update MoltenVK |

### Using the Metal Performance HUD

- **Patcher:** Tools → Metal HUD…
- **Script:** `UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh` for an existing bottle
- Restart the bottle after toggling it.

Shows real-time FPS, frame timing, and Metal memory on screen.

## Performance by Mac Tier

| Mac Tier | Expected FPS (DX11, DXMT, Max Settings) | Notes |
|----------|----------------------------------------|-------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | ~120 FPS | Occasional minor stutters |
| M4 Pro / M3 Pro (D3DMetal fallback) | ~60 FPS | Medium, 100% render scale, D3DMetal |
| **M3 (base, 8-core), 14" MBP, 24 GB** | ~45–60 FPS | Custom; cap at 60 FPS, 1080p-class |
| **Base M1 / M2 / M3 / M4 (16 GB)** | ~45–60 FPS | Medium/Low, DXMT + `-force-d3d11` + TAAU |
| MacBook Air (any chip) | **Not recommended** | No fan, thermal-throttles quickly |

## Memory Growth Issue (Fixed)

A program can now be started with a memory log: its "…" menu, Diagnostics, Play with Memory Log (runtime patch 0034, `FINEWINE_MEMORY_TRACE`). The log has a line for each memory operation of 8 MB or more with its likely callers, and totals with the process's footprint every five seconds.

**What the log and `
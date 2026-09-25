# Performance on 16 GB Macs

> **Measured on:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.3.0 with this repo's modules, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169). Two sessions, 2026-09-23: one on CrossOver's bundled **D3DMetal 3.0**, one on **GPTK 4.0b2**. The repo's original test machine was an M4 Pro with 24 GB. Tools: `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, `ps -M`, and the AGX GPU statistics in `ioreg`.

---

## TL;DR

- **Endfield runs on a 16 GB Mac, and at mostly Low settings it is very playable — but memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else; a PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much.
- **Quit other apps before playing** — browsers, chat, Creative Cloud, AI assistants. With them open the machine was deep in swap before the game got going.
- The **frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.

---

## What Was Measured

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|--------|------------------------------------------|---------------------------------------------|
| Endfield.exe memory (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded and settings were raised |
| GPU memory in use (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| `kernel_task` (includes the memory compressor) | 47% CPU | not measured |
| Outcome | stutter; **froze** after teleporting into a large area (below) | "seriously very playable", no freeze |

**Other large memory users in session 1:** Chrome ~2.1 GB, the game's own `PlatformProcess.exe` ~1.4 GB, WindowServer ~1.2 GB, the Gryphline launcher ~1 GB, Discord and Creative Cloud ~0.4 GB each.

⚠️ **Several things changed between the sessions** — the D3DMetal version, how much else was running, and later the in-game settings — so the improvement can't be pinned on GPTK 4 alone. More free memory at launch was certainly a large part of it.

---

## The Memory-Pressure Freeze

In session 1, teleporting into a large area froze the picture while **the sound kept playing**. What the machine looked like during the freeze:

- one game thread (the Unity main/render thread) at ~99–100% CPU for 5+ minutes, ~20% of it in the kernel, with very high context-switch and Mach-call counts — spinning on something that never arrived;
- **GPU memory in use collapsed from 5.4 GB to 0.4 GB**, GPU mostly idle, and no GPU hang/restart in the system log;
- no `Player.log` output after the new area's assets finished loading;
- disk paging had calmed down to a few MB/s — the stall persisted after the swapping did.

It never recovered. Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch. A useful early warning while playing: swap climbing past ~6 GB with free memory near zero.

---

## Settings That Work on 16 GB

A starting point that was very playable in session 2:

| Setting | Value |
|---------|-------|
| Graphics Quality | *Very Low*, then customised |
| Resolution | 1800×1169 fullscreen |
| FPS | 120, V-Sync off |
| Global and Teammate Skill Effects | *Low* |
| Shadow Quality | *Very Low* |
| **Texture Quality** | ***Medium*** |
| Volumetric Fog | off |
| Volumetric Cloud | *Very Low* |
| Anisotropic | ×4 |
| Ambient Occlusion | *Very Low* |
| Scene / Ambient Details and Vegetation Density | *Low* |
| Screen Space Reflections | off |
| Image Enhancement | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| NVIDIA Reflex | on |
| Contact Shadows | on |

### What Each Lever Costs on a Mac

| Setting | Impact |
|---------|--------|
| **Texture Quality** | Main *memory* lever — textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze. |
| **Shadows, Scene Details, Vegetation Density** | Add draw calls, i.e. work for the main thread that is already the bottleneck. |
| **Resolution / anti-aliasing** | GPU work, and the GPU has headroom. **DLSS works**: D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX (the log shows `redirect_nvngx_to_d3dmetal`). **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames. |
| **Chromatic Aberration** | A deliberate colour-fringe blur — turning it off sharpens the image for free; a little **Sharpening** (0.3–0.5) helps with DLSS. |
| **Frame cap** | 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't. |
| **Device Load warning** | The in-game **"Device Load: Hardware overloaded"** warning can be ignored: the game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread. |

### Display Scaling Note

Not measured, but worth trying for sharpness: macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution; Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft — and Default is ~30% fewer pixels. Keep **High Resolution Mode off** (white screen, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); it would also quadruple the pixel count).

---

## Checking Your Own Machine

Run these commands in Terminal to monitor your system while playing:

```bash

# Swap usage

sysctl vm.swapusage

# System-wide free percentage

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization and memory (AGX)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game process

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Quick Reference: Memory Management Checklist

Before launching Endfield on a 16 GB Mac:

- [ ] Close all browsers (Chrome, Safari, Firefox)
- [ ] Quit Discord, Slack, and other chat apps
- [ ] Close Creative Cloud, AI assistants, and other background services
- [ ] Ensure at least 4–5 GB free memory before launch (`memory_pressure` > 50%)
- [ ] Set Texture Quality to **Medium** or **Low**
- [ ] Use **DLSS → DLAA** for best image quality/performance balance
- [ ] Keep **High Resolution Mode OFF** in CrossOver bottle settings
- [ ] Enable **MSync** in bottle settings (done automatically by `create-bottle.sh`)

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [performance.md](performance.md) | General hardware specs, thermal behavior, and performance overview for all Mac tiers |
| [graphics-performance.md](graphics-performance.md) | Graphics backend selection (D3DMetal, DXMT, DXVK), GPTK4 installation, and the DirectX 11 requirement |
| [troubleshooting.md](troubleshooting.md) | Common failures including the memory-pressure freeze, white screen, and error 1114 |
| [installation.md](installation.md) | Full setup guide including bottle creation with optimal settings |
| [13-working-solution.md](13-working-solution.md) | Technical deep-dive of the working solution including the rpath fix for D3DMetal |

---

## Summary

| Factor | 16 GB Mac Reality |
|--------|-------------------|
| **Playable?** | ✅ Yes, at Low/Medium settings |
| **Primary bottleneck** | Unified memory pressure (CPU + GPU share 16 GB) |
| **Secondary bottleneck** | Unity main thread under Rosetta 2 (~100% single core) |
| **GPU headroom** | Plenty (55–65% utilization) |
| **Critical setting** | Texture Quality (memory), Shadows/Details (CPU draw calls) |
| **Must-do** | Quit background apps before playing |
| **Warning sign** | Swap > 6 GB with near-zero free memory → imminent freeze |

The game is fully playable on 16 GB Apple Silicon Macs **if you manage memory pressure**. The GPU is not the limiting factor — the unified memory architecture means every GB used by Chrome or Discord is a GB the game can't use for textures and frame buffers.

# 14 — Performance on 16 GB Macs (Measured)

> **Measured on:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with this repo's modules, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169). Two sessions, 2026-09-23: one on CrossOver's bundled **D3DMetal 3.0**, one on **GPTK 4.0b2**. The repo's original test machine was an M4 Pro with 24 GB. Tools: `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, `ps -M`, and the AGX GPU statistics in `ioreg`.

## TL;DR

- **Endfield runs on a 16 GB Mac, and at mostly Low settings it is very playable — but memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else; a PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much.
- **Quit other apps before playing** — browsers, chat, Creative Cloud, AI assistants. With them open the machine was deep in swap before the game got going.
- The **frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.

## What was measured

| | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|---|---|---|
| Endfield.exe memory (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded and settings were raised |
| GPU memory in use (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| `kernel_task` (includes the memory compressor) | 47% CPU | not measured |
| Outcome | stutter; **froze** after teleporting into a large area (below) | "seriously very playable", no freeze |

Other large memory users in session 1: Chrome ~2.1 GB, the game's own `PlatformProcess.exe` ~1.4 GB, WindowServer ~1.2 GB, the Gryphline launcher ~1 GB, Discord and Creative Cloud ~0.4 GB each.

> ⚠️ **Several things changed between the sessions** — the D3DMetal version, how much else was running, and later the in-game settings — so the improvement can't be pinned on GPTK 4 alone. More free memory at launch was certainly a large part of it.

## The memory-pressure freeze

In session 1, teleporting into a large area froze the picture while **the sound kept playing**. What the machine looked like during the freeze:

- one game thread (the Unity main/render thread) at ~99–100% CPU for 5+ minutes, ~20% of it in the kernel, with very high context-switch and Mach-call counts — spinning on something that never arrived;
- **GPU memory in use collapsed from 5.4 GB to 0.4 GB**, GPU mostly idle, and no GPU hang/restart in the system log;
- no `Player.log` output after the new area's assets finished loading;
- disk paging had calmed down to a few MB/s — the stall persisted after the swapping did.

It never recovered. Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch. A useful early warning while playing: swap climbing past ~6 GB with free memory near zero.

## Settings that work on 16 GB

A starting point that was very playable in session 2: Graphics Quality *Very Low*, then customised; Resolution 1800×1169 fullscreen; FPS 120, V-Sync off; Global and Teammate Skill Effects *Low*; Shadow Quality *Very Low*; **Texture Quality *Medium***; Volumetric Fog off, Volumetric Cloud *Very Low*; Anisotropic ×4; Ambient Occlusion *Very Low*; Scene / Ambient Details and Vegetation Density *Low*; Screen Space Reflections off; Image Enhancement **NVIDIA DLSS → DLAA**, Sharpening 0; NVIDIA Reflex on; Contact Shadows on.

What each lever costs on a Mac:

- **Texture Quality** is the main *memory* lever — textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze.
- **Shadows, Scene Details, Vegetation Density** add draw calls, i.e. work for the main thread that is already the bottleneck.
- **Resolution / anti-aliasing** is GPU work, and the GPU has headroom. **DLSS works**: D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX (the log shows `redirect_nvngx_to_d3dmetal`). **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames.
- **Chromatic Aberration** is a deliberate colour-fringe blur — turning it off sharpens the image for free; a little **Sharpening** (0.3–0.5) helps with DLSS.
- **Frame cap:** 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't.
- The in-game **"Device Load: Hardware overloaded"** warning can be ignored: the game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread.

Not measured, but worth trying for sharpness: macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution; Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft — and Default is ~30% fewer pixels. Keep **High Resolution Mode off** (white screen, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)); it would also quadruple the pixel count.

## Vulkan renderer

Same Mac, 2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh` ([what it needs](graphics-performance.md#the-vulkan-renderer)). Each column is a few minutes of sampling in the open world, and the settings differed between sessions, so treat it as a rough comparison. The patched MoltenVK from `patches/x64/moltenvk` wasn't measured.

| | Vulkan, CrossOver's MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (session 2) |
|---|---|---|---|
| Endfield.exe memory (`top` MEM) | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | smooth until an FPS change turned it black | smooth; FPS, V-Sync and frame-generation changes were fine | "seriously very playable" |

It felt smoother than DX11, with better frame pacing. The main thread is still at ~100% under Rosetta, but the GPU is busier and uses about half the memory.

Settings that played best (stock 1.4.2): Graphics Quality *Custom*; Fullscreen 1800×1169; **FPS 60, V-Sync off**; Global and Teammate Skill Effects *Low*; Shadow Quality *Very Low*; **Texture Quality *High***; Volumetric Fog off, Volumetric Cloud *Very Low*; Anisotropic ×1; Ambient Occlusion *Very Low*; Scene / Ambient Details and Vegetation Density *Low*; Chromatic Aberration off; Screen Space Reflections off; Image Enhancement **AMD FSR3 → Native AA**, Sharpening 0; Frame Generation off; Contact Shadows on. There's no DLSS under Vulkan, and FSR Frame Generation made it slower.

## Checking your own machine

```bash
sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # system-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"     # per-thread CPU of the game
sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1   # 5 s of call stacks (look for MTLCompiler / AGXMetal)
```

You can also view real-time FPS, frame timing, and Metal memory directly on screen using Apple's **Metal Performance HUD**: enable it via **Tools → Metal HUD…** in the patcher app, or set `METAL_HUD=1` when running `scripts/create-bottle.sh` (or `UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh`). Restart the bottle after toggling.

## Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.
- **Swap Pressure:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. Unified memory means GPU VRAM allocations (5–6 GB) and system RAM share the same pool. Even an M4 Pro experiences significant swap pressure under sustained play. **Quit background applications** (browsers, Discord, heavy apps) before launching.

## ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

## Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

## Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching.
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher). Vulkan is also supported.
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure if you experience VRAM-induced stutters.
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).
- Use **TAAU** or **AMD FSR3** upscalers on stock DXMT. DLSS upscaling works through MetalFX when DXMT includes the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).
- Cap the frame rate in-game at **60 FPS** or export `D3DM_MAX_FPS=60` to pace more evenly and lower sustained heat and memory-bandwidth contention.
- Lower render load: drop to a **1080p-class resolution** (or ~70–80% render scale) and lower **Texture Quality** — resolution/AA is GPU work and textures are the main *memory* lever. **Volumetric Fog and Volumetric Cloud** are the most expensive GPU effects here; set them low or off.
- On DXMT the game uses roughly **half the RAM** of the D3DMetal path, which directly relieves the compressor/page-in pressure. Note that CrossOver 26.3's stock DXMT still needs **TAAU** or **AMD FSR3** — DLSS is broken until the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) — so DXMT trades DLSS for memory. GPTK4 does not affect the DXMT path.

## Diagnosing live hitches

These commands help distinguish a shader-compile hitch from a memory-reclaim hitch on your own machine:

```bash
sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # system-wide free %
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"     # per-thread CPU of the game
sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1   # 5 s of call stacks (look for MTLCompiler / AGXMetal)
```

## Performance comparison table (October 2026)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **12
# Performance on 16 GB Macs

> **User Guide** — Getting **Arknights: Endfield** running well on a 16 GB Apple Silicon Mac through the FineWine-patched CrossOver.

Endfield **does** run on a 16 GB Mac, and at mostly Low settings it is very playable — but on these machines **memory is the limit, not the GPU**. This page collects the measured numbers, the settings that play well, and how to recognise (and recover from) the memory-pressure freeze.

> [!NOTE]
> This page covers the memory-constrained case specifically. For the full hardware picture (per-chip FPS targets, thermals, bottleneck analysis), see **[Hardware Specs & Real-World Performance](performance.md)**. For backend selection and the optional GPTK4 upgrade, see **[Graphics & performance](graphics-performance.md)**.

---

## TL;DR

- **Endfield runs on a 16 GB Mac, and at mostly Low settings it is very playable — but memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else; a PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much.
- **Quit other apps before playing** — browsers, chat, Creative Cloud, AI assistants. With them open, the machine was deep in swap before the game got going.
- The **frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.
- **Prefer the DXMT backend for memory headroom.** On DXMT the game uses roughly **half the RAM** of the D3DMetal path — the single biggest lever on a 16 GB machine.

---

## What was measured

> **Measured on:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with this repo's modules, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169). Two sessions, 2026-09-23: one on CrossOver's bundled **D3DMetal 3.0**, one on **GPTK 4.0b2**. The repo's original test machine was an M4 Pro with 24 GB. Tools: `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, `ps -M`, and the AGX GPU statistics in `ioreg`.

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

> [!WARNING]
> **Several things changed between the sessions** — the D3DMetal version, how much else was running, and later the in-game settings — so the improvement can't be pinned on GPTK 4 alone. More free memory at launch was certainly a large part of it.

---

## The memory-pressure freeze

The most important failure mode to recognise on a 16 GB machine. In session 1, teleporting into a large area **froze the picture while the sound kept playing**. What the machine looked like during the freeze:

- one game thread (the Unity main/render thread) at ~99–100% CPU for 5+ minutes, ~20% of it in the kernel, with very high context-switch and Mach-call counts — spinning on something that never arrived;
- **GPU memory in use collapsed from 5.4 GB to 0.4 GB**, GPU mostly idle, and no GPU hang/restart in the system log;
- no `Player.log` output after the new area's assets finished loading;
- disk paging had calmed down to a few MB/s — the stall persisted after the swapping did.

**It never recovers.** The picture stays frozen while audio continues.

### How to recover

1. **Force-quit `Endfield.exe`** (progress is saved server-side, so you won't lose account progress).
2. Free memory — quit the background apps you were running.
3. Relaunch.

### Early warning while playing

Watch for **swap climbing past ~6 GB with free memory near zero**. When you see that, you're on the edge — ease off (close apps, or lower Texture Quality) before teleporting into a large area.

---

## Settings that work on 16 GB

A starting point that was very playable in session 2:

| Setting | Value |
|---|---|
| Graphics Quality | *Very Low*, then customised |
| Resolution | 1800×1169 fullscreen |
| FPS / V-Sync | 120, V-Sync off |
| Global & Teammate Skill Effects | *Low* |
| Shadow Quality | *Very Low* |
| **Texture Quality** | **Medium** |
| Volumetric Fog | Off |
| Volumetric Cloud | *Very Low* |
| Anisotropic | ×4 |
| Ambient Occlusion | *Very Low* |
| Scene / Ambient Details, Vegetation Density | *Low* |
| Screen Space Reflections | Off |
| Image Enhancement | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| NVIDIA Reflex | On |
| Contact Shadows | On |

### What each lever costs on a Mac

- **Texture Quality** is the main *memory* lever — textures live in unified memory. Low or Medium on 16 GB; **drop it first** if large areas hitch or freeze.
- **Shadows, Scene Details, Vegetation Density** add draw calls, i.e. work for the main thread that is already the bottleneck.
- **Resolution / anti-aliasing** is GPU work, and the GPU has headroom. **DLSS works**: D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX (the log shows `redirect_nvngx_to_d3dmetal`). **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames.
- **Chromatic Aberration** is a deliberate colour-fringe blur — turning it off sharpens the image for free; a little **Sharpening** (0.3–0.5) helps with DLSS.
- **Frame cap:** 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't.
- The in-game **"Device Load: Hardware overloaded"** warning can be ignored: the game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread.

> [!TIP]
> **Not measured, but worth trying for sharpness:** macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution; Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft — and Default is ~30% fewer pixels. Keep **High Resolution Mode off** (it causes a white screen — see [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2), and it would also quadruple the pixel count).

---

## The Vulkan renderer on 16 GB

The game's Vulkan renderer (through MoltenVK) is a genuine alternative on 16 GB Macs — it uses **about half the GPU memory** of the DX11/D3DMetal path and felt smoother, with better frame pacing.

> **Measured:** same 16 GB M4, 2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh`. Each column is a few minutes of sampling in the open world, and settings differed between sessions, so treat it as a rough comparison. The patched MoltenVK from `patches/x64/moltenvk` wasn't measured.

| | Vulkan, MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (session 2) |
|---|---|---|---|
| Endfield.exe memory (`top` MEM) | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | smooth until an FPS change turned it black | smooth; FPS, V-Sync and frame-generation changes were fine | "seriously very playable" |

The main thread is still at ~100% under Rosetta, but the GPU is busier and uses about half the memory.

**Settings that played best (stock 1.4.2):** Graphics Quality *Custom*; Fullscreen 1800×1169; **FPS 60, V-Sync off**; Global and Teammate Skill Effects *Low*; Shadow Quality *Very Low*; **Texture Quality *High***; Volumetric Fog off, Volumetric Cloud *Very Low*; Anisotropic ×1; Ambient Occlusion *Very Low*; Scene / Ambient Details and Vegetation Density *Low*; Chromatic Aberration off; Screen Space Reflections off; Image Enhancement **AMD FSR3 → Native AA**, Sharpening 0; Frame Generation off; Contact Shadows on.

> [!NOTE]
> There's **no DLSS under Vulkan** — the game offers TAAU and AMD FSR3 instead. **FSR Frame Generation made it slower**, not faster. For how to launch the Vulkan renderer and what it needs, see **[Graphics & performance → The Vulkan renderer](graphics-performance.md#the-vulkan-renderer)**.

---

## Checking your own machine

These commands tell you whether you're GPU-bound, main-thread-bound, or running out of memory:

```bash
sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # system-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"     # per-thread CPU of the game
```

You can also view real-time FPS, frame timing, and Metal memory on screen with Apple's **Metal Performance HUD**: enable it via **Tools → Metal HUD…** in the patcher app, or set `METAL_HUD=1` when running `scripts/create-bottle.sh`. Restart the bottle after toggling.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Picture freezes, sound keeps playing** | Memory-pressure freeze (above) | Force-quit `Endfield.exe`, free memory, relaunch. See [Troubleshooting → General](troubleshooting.md#general). |
| Large areas hitch or stutter | Memory pressure / paging | Drop **Texture Quality** first, then close background apps. |
| Frame pacing is uneven | Main thread saturated under Rosetta | Cap FPS (60), lower draw-call-heavy settings (Shadows, Scene Details, Vegetation). |
| White / blank screen | Game reset its renderer to DirectX 12 | Relaunch with **Launch with DirectX 11**. See [Troubleshooting → In-game graphics](troubleshooting.md#in-game-graphics). |
| DLSS turns the scene black (`NGX: missing evaluation parameter Color`) | CrossOver 26.3's stock DXMT 0.80 NGX bug | Use **TAAU** or **AMD FSR3**. See [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds). |

For anything else, capture a failure log with `scripts/01-capture-failure.sh` and open an issue — see **[Troubleshooting](troubleshooting.md)**.

---

## See also

- **[Hardware Specs & Real-World Performance](performance.md)** — per-chip FPS targets, thermals, and the bottleneck breakdown.
- **[Graphics & performance](graphics-performance.md)** — backend selection (D3DMetal / DXMT / DXVK), the DirectX-11 rule, and the optional GPTK4 upgrade.
- **[Installation & setup](installation.md)** — building the patched Wine, creating the bottle, and launching the game.
- **[Troubleshooting](troubleshooting.md)** — common failures and fixes.

---

*Source measurements: [`docs/14-performance-on-16gb-macs.md`](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/14-performance-on-16gb-macs.md).*
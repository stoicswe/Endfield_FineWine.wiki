# Performance on 16 GB Macs

> **Applies to:** Apple Silicon Macs with **16 GB unified memory** running Arknights: Endfield through the FineWine-patched CrossOver build.
>
> **Short version:** the game **runs** on a 16 GB Mac and is very playable at mostly Low settings — but **memory, not the GPU, is the limit**. This page covers what was measured, which settings work, how to recognise the memory-pressure freeze, and how to monitor your own machine.

For the general performance picture (all chips, thermal behaviour, backend comparison), see **[performance.md](performance.md)**. For backend selection and the optional GPTK4 upgrade, see **[graphics-performance.md](graphics-performance.md)**.

---

## 1. TL;DR

- **Endfield fits in 16 GB — just barely.** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as macOS, the launcher, and everything else. A PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much.
- **Quit other apps before playing.** With browsers, chat, Creative Cloud and AI assistants open, the machine was deep into swap before the game even got going.
- **The frame-rate limit is the Unity main thread under Rosetta** (~100% of one core), not the GPU. The GPU sat at 55–66% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.
- **Texture Quality is the main memory lever.** Drop it first if large areas hitch or freeze.
- **Watch for the memory-pressure freeze:** swap climbing past ~6 GB with free memory near zero. If the picture freezes while the sound keeps playing, it will not recover — force-quit and relaunch (progress is saved server-side).

---

## 2. Why 16 GB is the constraint

On Apple Silicon, the GPU and CPU share one pool of memory. There is no separate VRAM. That changes the arithmetic:

| Resource | 16 GB Mac | Typical gaming PC |
|---|---|---|
| System RAM | 16 GB (shared) | 16 GB |
| GPU memory | **0 GB dedicated** — drawn from the same 16 GB | 8 GB dedicated |
| Effective total for a game | ~16 GB minus macOS, launcher, and every other app | ~24 GB |

Endfield's GPU allocations alone are **5–6 GB**. Add the game's own working set (7–11 GB observed), the Gryphline launcher (~1 GB), `PlatformProcess.exe` (~1.4 GB), WindowServer (~1.2 GB), and whatever else is open, and the machine is at or past its limit before gameplay starts.

The result is **swap pressure**: macOS compresses and pages memory continuously, and that work lands as micro-stalls. Under enough pressure it becomes the permanent freeze described in [§4](#4-the-memory-pressure-freeze).

> [!NOTE]
> The GPU is *not* the bottleneck on 16 GB. In the measured sessions it was 54–66% busy. The main thread — Unity's IL2CPP render dispatch, translated by Rosetta 2 — was pinned at ~100% of one core. That is the frame-rate ceiling.

---

## 3. What was measured

> **Measured on:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with this repo's modules, Endfield 1.5.3 in **DirectX 11** mode, display at "More Space" (1800×1169).
>
> Two sessions, 2026-09-23: one on CrossOver's bundled **D3DMetal 3.0**, one on **GPTK 4.0b2**. Tools: `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, `ps -M`, and the AGX GPU statistics in `ioreg`.

| | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|---|---|---|
| `Endfield.exe` memory (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded and settings were raised |
| GPU memory in use (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| `kernel_task` (includes the memory compressor) | 47% CPU | not measured |
| Outcome | stutter; **froze** after teleporting into a large area | "seriously very playable", no freeze |

Other large memory users in session 1: Chrome ~2.1 GB, the game's own `PlatformProcess.exe` ~1.4 GB, WindowServer ~1.2 GB, the Gryphline launcher ~1 GB, Discord and Creative Cloud ~0.4 GB each.

> [!IMPORTANT]
> **Several things changed between the sessions** — the D3DMetal version, how much else was running, and later the in-game settings — so the improvement **cannot be pinned on GPTK 4 alone**. More free memory at launch was certainly a large part of it. Treat the two columns as "before and after a cleanup", not as a controlled GPTK4 benchmark.

---

## 4. The memory-pressure freeze

This is the failure mode specific to memory-constrained Macs. It is **not** a crash and **not** a GPU hang.

### What it looks like

- The picture freezes, but **the sound keeps playing**.
- It happens most often when **teleporting into a large area** or loading a new region.
- It **never recovers** on its own.

### What the machine looks like during the freeze

- One game thread (the Unity main/render thread) at **~99–100% CPU for 5+ minutes**, ~20% of it in the kernel, with very high context-switch and Mach-call counts — spinning on something that never arrives.
- **GPU memory in use collapses** from 5.4 GB to 0.4 GB, GPU mostly idle, and **no GPU hang/restart** in the system log.
- No `Player.log` output after the new area's assets finished loading.
- Disk paging has **calmed down** to a few MB/s — the stall persists after the swapping did.

### What to do

1. **Force-quit `Endfield.exe`.** Progress is saved server-side, so you lose nothing but time.
2. **Free memory** — quit browsers, chat, and anything heavy.
3. **Relaunch.**

### Early warning

While playing, watch for **swap climbing past ~6 GB with free memory near zero**. That is the state that precedes the freeze. If you see it, get out of the large area or quit and relaunch before it locks up.

---

## 5. Recommended settings for 16 GB

### 5.1 Start here

A starting point that was **very playable** in the measured session:

| Setting | Value |
|---|---|
| Graphics Quality | **Very Low**, then customise |
| Resolution | 1800×1169 fullscreen (or 1080p-class) |
| FPS | **120** (drop to 60 if it doesn't hold) |
| V-Sync | Off |
| Global / Teammate Skill Effects | Low |
| Shadow Quality | **Very Low** |
| **Texture Quality** | **Medium** |
| Volumetric Fog | **Off** |
| Volumetric Cloud | Very Low |
| Anisotropic Filtering | ×4 |
| Ambient Occlusion | Very Low |
| Scene / Ambient Details | Low |
| Vegetation Density | Low |
| Screen Space Reflections | Off |
| Image Enhancement | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| NVIDIA Reflex | On |
| Contact Shadows | On |

> [!TIP]
> The in-game **"Device Load: Hardware overloaded"** warning can be ignored. The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread — neither reflects real headroom.

### 5.2 Step-by-step

1. **Quit everything you are not using.** Browsers, Discord, Creative Cloud, AI assistants, music apps. This is the single most effective zero-risk action.
2. **Launch the game in DirectX 11** — from the Gryphline launcher, choose **Launch with DirectX 11** in the dropdown next to Start. (See [installation.md §5](installation.md#5-run-the-game).)
3. **Open the graphics settings** and set Graphics Quality to **Very Low** as a base.
4. **Set Texture Quality to Medium.** This is the main memory lever — see [§6](#6-what-each-setting-costs).
5. **Turn Volumetric Fog off and Volumetric Cloud to Very Low.** These are the most expensive GPU effects.
6. **Set the frame cap to 120** (or 60 if pacing is uneven).
7. **Play for a few minutes**, then check swap with `sysctl vm.swapusage` (see [§8](#8-monitoring-your-own-machine)). If swap is climbing past ~6 GB, drop Texture Quality to Low.
8. **If large areas hitch or freeze**, drop Texture Quality first, then resolution.

### 5.3 Display sharpness (optional)

Not measured, but worth trying for sharpness: set macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution; Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft — and Default is **~30% fewer pixels**.

> [!WARNING]
> Keep **High Resolution Mode off** in the bottle's Advanced Settings. It renders a white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) and would also quadruple the pixel count.

---

## 6. What each setting costs

On a Mac, settings do not cost what they cost on a PC. Here is the mapping:

| Setting | What it costs | Guidance on 16 GB |
|---|---|---|
| **Texture Quality** | **Memory** — textures live in unified memory | **The main lever.** Low or Medium.
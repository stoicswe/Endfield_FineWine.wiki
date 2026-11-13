# Performance on 16 GB Macs

This page covers what to expect when running **Arknights: Endfield** through the FineWine-patched CrossOver on an Apple Silicon Mac with **16 GB of unified memory** — measured numbers, the settings that actually play well, how to recognise the memory-pressure freeze, and how to check your own machine.

> **Short version:** Endfield **does** run on a 16 GB Mac, and at mostly Low settings it is genuinely playable. But **memory — not the GPU — is the limit.** Quit everything else before you launch, keep Texture Quality modest, and know what the freeze looks like so you don't wait for a recovery that never comes.

If you have 24 GB or more, see [performance.md](performance.md) instead — that page targets the reference M4 Pro machine.

---

## Why 16 GB is different

On Apple Silicon, the GPU has no dedicated VRAM. The game's **5–6 GB of GPU allocations come out of the same 16 GB pool** as macOS, the launcher, your browser, and everything else.

A Windows PC with "16 GB of RAM plus an 8 GB graphics card" has effectively half again as much memory available to the game. A 16 GB Mac does not have that headroom, so the system compensates by **compressing and swapping** — and that work shows up as stutter.

Two consequences follow from this:

1. **The frame-rate limit is the CPU, not the GPU.** The Unity main thread under Rosetta 2 sits at roughly **100% of one core**, while the GPU idles at **55–65% busy**. You have spare GPU capacity; spend it on image quality, not on settings that add draw calls or memory.
2. **Every gigabyte another app holds is a gigabyte the memory compressor has to juggle.** Closing background apps is the single most effective zero-risk action available.

---

## What was measured

> **Test machine:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with this repo's modules, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169).
>
> Two sessions on 2026-09-23: one on CrossOver's bundled **D3DMetal 3.0**, one on **GPTK 4.0b2**. Tools used: `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, `ps -M`, and the AGX GPU statistics in `ioreg`.

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|---|---|---|
| `Endfield.exe` memory (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded and settings were raised |
| GPU memory in use (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| `kernel_task` (includes the memory compressor) | 47% CPU | not measured |
| **Outcome** | stutter; **froze** after teleporting into a large area | "seriously very playable", no freeze |

Other large memory users during session 1:

| Process | Memory |
|---|---|
| Chrome | ~2.1 GB |
| `PlatformProcess.exe` (the game's own login panel) | ~1.4 GB |
| WindowServer | ~1.2 GB |
| Gryphline launcher | ~1 GB |
| Discord | ~0.4 GB |
| Creative Cloud | ~0.4 GB |

> [!NOTE]
> **Several things changed between the two sessions** — the D3DMetal version, how much else was running, and later the in-game settings. The improvement therefore **cannot be pinned on GPTK 4 alone**. Having more free memory at launch was certainly a large part of it.

---

## The memory-pressure freeze

This is the failure mode to watch for on a 16 GB machine. In session 1, teleporting into a large area **froze the picture while the sound kept playing**.

What the machine looked like during the freeze:

- One game thread (the Unity main/render thread) at **~99–100% CPU for 5+ minutes**, about 20% of it in the kernel, with very high context-switch and Mach-call counts — spinning on something that never arrived.
- **GPU memory in use collapsed from 5.4 GB to 0.4 GB**, the GPU went mostly idle, and there was **no GPU hang or restart** in the system log.
- No `Player.log` output after the new area's assets finished loading.
- Disk paging had calmed down to a few MB/s — **the stall persisted after the swapping did.**

**It never recovers.** Force-quit `Endfield.exe`, free up memory, and relaunch. Progress is saved server-side, so you lose nothing.

> [!TIP]
> **Early warning while playing:** watch for swap climbing past **~6 GB** with free memory near zero. If you see that, get out of the large area or restart the game before it locks up.

---

## Settings that work on 16 GB

This is a starting point that was **very playable** in session 2. Start from Graphics Quality **Very Low**, then customise:

| Setting | Value |
|---|---|
| Resolution | 1800×1169, fullscreen |
| FPS cap | 120 (drop to 60 if it doesn't hold) |
| V-Sync | Off |
| Global / Teammate Skill Effects | Low |
| Shadow Quality | Very Low |
| **Texture Quality** | **Medium** |
| Volumetric Fog | Off |
| Volumetric Cloud | Very Low |
| Anisotropic Filtering | ×4 |
| Ambient Occlusion | Very Low |
| Scene / Ambient Details | Low |
| Vegetation Density | Low |
| Screen Space Reflections | Off |
| Image Enhancement | NVIDIA DLSS → **DLAA**, Sharpening 0 |
| NVIDIA Reflex | On |
| Contact Shadows | On |

### What each lever actually costs

Understanding *why* each setting matters lets you tune for your own machine:

- **Texture Quality is the main *memory* lever.** Textures live in unified memory. Use **Low or Medium** on 16 GB, and **drop it first** if large areas hitch or freeze.
- **Shadows, Scene Details, and Vegetation Density add draw calls** — i.e. work for the main thread that is already the bottleneck. Lowering these helps frame pacing more than it helps memory.
- **Resolution and anti-aliasing are GPU work**, and the GPU has headroom. You can afford to keep these higher than you'd expect.
- **DLSS works on the D3DMetal path.** D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS through MetalFX (the log shows `redirect_nvngx_to_d3dmetal`). **DLAA** (native-resolution AA) looked sharpest; switch to a DLSS Quality mode if you need more frames.
- **Chromatic Aberration** is a deliberate colour-fringe blur — turning it off sharpens the image for free. A little **Sharpening** (0.3–0.5) helps compensate for DLSS.
- **Frame cap:** 120 is fine if it holds; a **60 cap gives steadier pacing** when it doesn't.
- The in-game **"Device Load: Hardware overloaded"** warning can be ignored — the game is judging a spoofed NVIDIA adapter and a Rosetta-bound main thread, not real hardware.

### A note on display scaling

Not measured, but worth trying for sharpness: set macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution:

- **Default** maps 2:1 onto the Retina panel — crisp, and about **30% fewer pixels** than "More Space".
- **"More Space"** (1800×1169) is stretched 1.68×, which looks soft.

> [!WARNING]
> Keep **High Resolution Mode off** in the bottle's Advanced Settings. It renders a white screen ([issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) and would also quadruple the pixel count.

---

## The DXMT option: roughly half the RAM

The measurements above are all on the **D3DMetal** path. If memory pressure is your problem, **DXMT
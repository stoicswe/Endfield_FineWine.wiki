# Performance on 16 GB Macs

> **Applies to:** FineWine Patcher (patched CrossOver) running Arknights: Endfield  
> **Tested on:** MacBook Pro 14" (M4, 10-core CPU), 16 GB unified memory, macOS 27.0, CrossOver 26.2.0/26.3.0  
> **Last updated:** 2026-09-23

---

## TL;DR

- **Endfield runs on 16 GB Macs** and is very playable at mostly Low settings, but **memory is the limit, not the GPU**.
- Unified memory means the game's 5–6 GB of GPU allocations come from the same 16 GB pool as everything else—a PC with 16 GB RAM + 8 GB VRAM has effectively 50% more usable memory.
- **Quit other apps before playing** (browsers, chat, Creative Cloud, AI assistants). With them open, the machine enters heavy swap before the game even loads.
- The frame-rate bottleneck is the **Unity main thread under Rosetta 2** (~100% of one core); the GPU sits at 55–65% busy. Spend spare GPU capacity on image quality, not settings that add draw calls or memory.

---

## Measured Sessions

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|--------|------------------------------------------|---------------------------------------------|
| **Endfield.exe memory** (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| **GPU memory in use** (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| **GPU busy** (AGX "Device Utilization %") | 56% | 54–66% |
| **Swap used** | 6.8 GB of 8 GB (1.1M swap-outs); compressor holding 8.9 GB in 4.8 GB | 2.4 GB at launch → 4.9 GB |
| **Free memory** (`memory_pressure`) | ~23% reported, ~80 MB truly free pages | 70% at launch → 20–30% in play |
| **Busiest game threads** (`ps -M`) | One at ~100% | ~100%, 27–36%, 20–26% |
| **kernel_task** (includes memory compressor) | 47% CPU | Not measured |
| **Outcome** | Stutter; **froze** after teleporting into large area | "Seriously very playable", no freeze |

> **⚠️ Several things changed between sessions:** D3DMetal version, background apps, and later in-game settings. The improvement can't be pinned on GPTK 4 alone—more free memory at launch was certainly a large factor.

### Other Large Memory Users (Session 1)

- Chrome: ~2.1 GB
- `PlatformProcess.exe` (game's own): ~1.4 GB
- WindowServer: ~1.2 GB
- Gryphline launcher: ~1 GB
- Discord & Creative Cloud: ~0.4 GB each

---

## The Memory-Pressure Freeze

In Session 1, teleporting into a large area **froze the picture while sound kept playing**. During the freeze:

- One game thread (Unity main/render thread) at ~99–100% CPU for 5+ minutes, ~20% in kernel, with very high context-switch and Mach-call counts—spinning on something that never arrived.
- **GPU memory collapsed from 5.4 GB to 0.4 GB**, GPU mostly idle, no GPU hang or restart in system log.
- No `Player.log` output after the new area's assets finished loading.
- Disk paging calmed to a few MB/s: the stall persisted after swapping did.

**It never recovered.** Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch.

> **💡 Early warning while playing:** Swap climbing past ~6 GB with free memory near zero.

---

## Settings That Work on 16 GB

A starting point that was **very playable in Session 2** (DirectX 11, GPTK 4.0b2):

| Setting | Value |
|---------|-------|
| **Graphics Quality** | *Very Low*, then customised |
| **Resolution** | 1800×1169, fullscreen |
| **FPS / V-Sync** | 120, V-Sync off |
| **Global & Teammate Skill Effects** | *Low* |
| **Shadow Quality** | *Very Low* |
| **Texture Quality** | ***Medium*** |
| **Volumetric Fog / Volumetric Cloud** | Off / *Very Low* |
| **Anisotropic** | ×4 |
| **Ambient Occlusion** | *Very Low* |
| **Scene / Ambient Details, Vegetation Density** | *Low* |
| **Screen Space Reflections** | Off |
| **Image Enhancement** | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| **NVIDIA Reflex** | On |
| **Contact Shadows** | On |

### What Each Lever Costs on a Mac

| Lever | Cost on a Mac |
|-------|---------------|
| **Texture Quality** | **Main *memory* lever**: textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze. |
| **Shadows, Scene Details, Vegetation Density** | Add draw calls → work for the main thread (already the bottleneck). |
| **Resolution / Anti-aliasing** | GPU work; GPU has headroom. **DLSS works**: D3DMetal presents the GPU as NVIDIA and CrossOver serves DLSS via MetalFX. **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames. |
| **Chromatic Aberration** | Deliberate colour-fringe blur; turning it off sharpens the image for free. A little **Sharpening** (0.3–0.5) helps with DLSS. |
| **Frame Cap** | 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't. |

> **ℹ️ The in-game "Device Load: Hardware overloaded" warning can be ignored**—the game judges the spoofed NVIDIA adapter and a Rosetta-bound main thread.

### Not Measured, But Worth Trying for Sharpness

macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution. Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft. Default is also ~30% fewer pixels. **Keep High Resolution Mode off** (white screen, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); it would also quadruple the pixel count).

---

## Vulkan Renderer Comparison

Same Mac, 2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (direct launch, now unsupported; see [Graphics & Performance](../graphics-performance.md#the-vulkan-renderer)). Each column is a few minutes of sampling in the open world; settings differed between sessions—treat as rough comparison.

| Metric | Vulkan, CrossOver's MoltenVK 1.2.10 | Vulkan, Stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (Session 2) |
|--------|-------------------------------------|------------------------------|------------------------------|
| **Endfield.exe memory** | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| **GPU memory in use** | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| **GPU busy** | 26–94% | 39–98% | 54–66% |
| **Swap used** | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| **Outcome** | Smooth until FPS change turned it black | Smooth; FPS/V-Sync/frame-gen changes fine | "Seriously very playable" |

**Observations:**
- Felt smoother than DX11, with better frame pacing.
- Main thread still ~100% under Rosetta, but GPU busier and uses **~half the memory**.
- **No DLSS under Vulkan**; game offers TAAU and AMD FSR3 instead. FSR3 *Native AA* looked best; FSR Frame Generation made it slower.

### Best Vulkan Settings (Stock 1.4.2)

| Setting | Value |
|---------|-------|
| **Graphics Quality** | *Custom* |
| **Resolution** | 1800×1169, fullscreen |
| **FPS / V-Sync** | **60**, V-Sync off |
| **Global & Teammate Skill Effects** | *Low* |
| **Shadow Quality** | *Very Low* |
| **Texture Quality** | ***High*** |
| **Volumetric Fog / Volumetric Cloud** | Off / *Very Low* |
| **Anisotropic** | ×1 |
| **Ambient Occlusion** | *Very Low* |
| **Scene / Ambient Details, Vegetation Density** | *Low* |
| **Chromatic Aberration** | Off |
| **Screen Space Reflections** | Off |
| **Image Enhancement** | **AMD FSR3 → Native AA**, Sharpening 0 |
| **Frame Generation** | Off |
| **Contact Shadows** | On |

---

## Checking Your Own Machine

Run these commands in Terminal while playing to diagnose performance:

```bash

# Swap usage

sysctl vm.swapusage

# System-wide free memory percentage

memory_pressure | tail -1

# Top memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilisation and VRAM

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Key Takeaways for 16 GB Macs

1. **Memory is the hard limit** — not GPU compute. The unified memory architecture means every GB the game's VRAM uses is a GB less for the OS and other apps.
2. **Close everything before launching** — browsers, Discord, Creative Cloud, AI tools, etc. Each background app steals from the same 16 GB pool.
3. **Texture Quality is your primary memory knob** — keep it at Medium or Low. Drop it first if you see hitches in large areas.
4. **DLSS/DLAA works and helps** — it reduces the render resolution while keeping sharpness, lowering both GPU memory and bandwidth pressure.
5. **Vulkan uses half the GPU memory** of DX11/D3DMetal, but lacks DLSS and has some stability quirks (swapchain recreation bugs on older MoltenVK).
6. **The memory-pressure freeze is unrecoverable** — if the picture freezes but sound continues, force-quit and relaunch. Progress is saved server-side.

---

## Related Documentation

- [Performance Overview](../performance.md) — Expected FPS by Mac tier, thermals, and general tuning
- [Graphics & Performance](../graphics-performance.md) — Choosing renderers, backends, and GPTK4
- [Troubleshooting](../troubleshooting.md) — Other freezes, crashes, and failures
- [Installation & Setup](../installation.md) — Bottle creation, backend selection, and launch options

---

## See Also

- [Engineering Note 14: Performance on 16 GB Macs (measured)](../../project-information/14-performance-on-16gb-macs.md) — Full technical measurements and analysis
- [Engineering Note 29: Performance Analysis](../../project-information/29-performance-analysis.md) — Genshin Impact and Endfield deep-dive measurements
- [Engineering Note 30: Emulator Memory on macOS](../../project-information/30-emulator-memory-on-macos.md) — FEX memory behaviour and mitigation strategies

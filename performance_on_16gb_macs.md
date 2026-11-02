# Performance on 16 GB Macs — Endfield_FineWine User Guide

Running **Arknights: Endfield** on an Apple Silicon Mac with **16 GB of unified memory** is entirely possible, but it requires different expectations and tuning than on a 24 GB+ machine. On a 16 GB Mac, **memory is the limit, not the GPU**.

This guide covers measured performance, optimal settings, the memory-pressure freeze, and how to monitor your own machine. All numbers below were measured on a real 16 GB MacBook Pro.

---

## 1. Overview & Expectations

| | |
|---|---|
| **Tested machine** | MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory |
| **macOS** | 27.0 |
| **CrossOver** | 26.2.0 with FineWine patches |
| **Game** | Endfield 1.5.3, DirectX 11 mode |
| **Display** | "More Space" (1800×1169) |

### TL;DR

- ✅ **Endfield runs on 16 GB Macs** and is very playable at Low/Medium settings.
- ⚠️ **Memory is the bottleneck**, not the GPU. Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as macOS and everything else running.
- 🛑 **Quit background apps** before playing — browsers, chat clients, Creative Cloud, AI assistants. With them open, the machine was deep in swap before the game even started.
- 🎮 The frame-rate limit is the **Unity main thread under Rosetta 2** (~100% of one core); the GPU sat at 55–66% busy, so it has headroom.

> **PC comparison:** A PC with 16 GB of system RAM *plus* an 8 GB graphics card effectively has more memory available to a game than a 16 GB Mac, because the Mac's GPU and CPU share the same pool.

---

## 2. Measured Performance

Two sessions were measured on 2026-09-23:

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|---|---|---|
| `Endfield.exe` memory | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| GPU memory in use | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB | 2.4 GB → 4.9 GB |
| Free memory | ~23% reported, ~80 MB truly free | 70% at launch → 20–30% in play |
| Busiest game thread | one at ~100% | ~100%, 27–36%, 20–26% |
| Outcome | stutter; **froze** after teleporting | "seriously very playable", no freeze |

Other large memory users in Session 1: Chrome (~2.1 GB), `PlatformProcess.exe` (~1.4 GB), WindowServer (~1.2 GB), Gryphline launcher (~1 GB), Discord and Creative Cloud (~0.4 GB each).

> ⚠️ Several things changed between sessions (D3DMetal version, background apps, in-game settings), so the improvement cannot be pinned on GPTK 4 alone. More free memory at launch was certainly a large part of it.

---

## 3. Optimal Settings for 16 GB Macs

A starting point that was **very playable** in Session 2:

| Setting | Value |
|---|---|
| Graphics Quality | Very Low → Custom |
| Resolution | 1800×1169 fullscreen |
| FPS Cap | 120 (or 60 for steadier pacing) |
| V-Sync | Off |
| Global / Teammate Skill Effects | Low |
| Shadow Quality | Very Low |
| **Texture Quality** | **Medium** (main memory lever) |
| Volumetric Fog | Off |
| Volumetric Cloud | Very Low |
| Anisotropic Filtering | ×4 |
| Ambient Occlusion | Very Low |
| Scene / Ambient Details | Low |
| Vegetation Density | Low |
| Screen Space Reflections | Off |
| Image Enhancement | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| NVIDIA Reflex | On |
| Contact Shadows | On |

### What each lever costs on a Mac

- **Texture Quality** — the main *memory* lever. Textures live in unified memory. Use Low or Medium on 16 GB; drop it first if large areas hitch or freeze.
- **Shadows, Scene Details, Vegetation Density** — add draw calls, i.e. work for the main thread that is already the bottleneck.
- **Resolution / anti-aliasing** — GPU work, and the GPU has headroom. **DLSS works** on D3DMetal (MetalFX). **DLAA** (native-resolution AA) looked sharpest; switch to DLSS Quality if you need frames.
- **Chromatic Aberration** — turning it off sharpens the image for free. A little **Sharpening** (0.3–0.5) helps with DLSS.
- **Frame cap** — 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't.
- **"Device Load: Hardware overloaded"** warning — can be ignored; the game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread.

### Display resolution tip

Not measured, but worth trying for sharpness: macOS **Displays → Default** size (1512×982 on a 14"). With High Resolution Mode off, CrossOver renders at the "looks like" resolution; Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft — and Default is ~30% fewer pixels. Keep **High Resolution Mode off** (it causes a white screen and would quadruple the pixel count).

---

## 4. Vulkan Renderer on 16 GB

Vulkan was also measured on the same Mac (2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh`).

| | Vulkan, MoltenVK 1.2.10 | Vulkan, MoltenVK 1.4.2 | DX11, GPTK 4.0b2 |
|---|---|---|---|
| `Endfield.exe` memory | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | smooth until FPS change → black | smooth; FPS/V-Sync/frame-gen fine | "seriously very playable" |

Vulkan felt smoother than DX11 with better frame pacing, and used about half the GPU memory. However, there is **no DLSS under Vulkan** — the game offers TAAU and AMD FSR3 instead (FSR3 Native AA looked best; FSR Frame Generation made it slower).

**Settings that played best (stock MoltenVK 1.4.2):**

- Graphics Quality: Custom
- Fullscreen: 1800×1169
- FPS: 60, V-Sync: off
- Global / Teammate Skill Effects: Low
- Shadow Quality: Very Low
- **Texture Quality: High**
- Volumetric Fog: off, Volumetric Cloud: Very Low
- Anisotropic: ×1
- Ambient Occlusion: Very Low
- Scene / Ambient Details, Vegetation Density: Low
- Chromatic Aberration: off
- Screen Space Reflections: off
- Image Enhancement: **AMD FSR3 → Native AA**, Sharpening 0
- Frame Generation: off
- Contact Shadows: on

> **Note:** The patched MoltenVK from `patches/moltenvk` was not measured in these sessions.

---

## 5. The Memory-Pressure Freeze

In Session 1, teleporting into a large area **froze the picture while the sound kept playing**. What the machine looked like during the freeze:

- One game thread (Unity main/render thread) at ~99–100% CPU for 5+ minutes, ~20% in the kernel, with very high context-switch and Mach-call counts — spinning on something that never arrived.
- **GPU memory in use collapsed from 5.4 GB to 0.4 GB**, GPU mostly idle, and no GPU hang/restart in the system log.
- No `Player.log` output after the new area's assets finished loading.
- Disk paging had calmed down to a few MB/s — the stall persisted after the swapping did.

**It never recovered.** Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch.

### Early warning signs

While playing, watch for:

- Swap climbing past ~6 GB with free memory near zero.
- `memory_pressure` reporting critically low free pages.
- Stuttering that gets progressively worse before a freeze.

If you see these, **save and restart the game** before the hard freeze happens.

---

## 6. Monitoring & Diagnostics

Run these commands in Terminal while playing to check your own machine:

```bash

# Swap usage

sysctl vm.swapusage

# System-wide free memory percentage

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU busy / VRAM (in use system memory)

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5 seconds of call stacks (look for MTLCompiler / AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

### Interpreting the output

| Signal | Meaning | Action |
|---|---|---|
| Swap used > 6 GB | Deep memory pressure | Quit background apps |
| Free memory near 0% | System is compressing/paging | Restart the game soon |
| GPU busy 55–66% | GPU has headroom | You can raise image quality settings |
| One thread at ~100% CPU | Unity main thread bottleneck | Cap FPS to 60 for steadier pacing |
| `MTLCompilerService` high CPU | Shader compilation stutter | Let the game warm up; avoid area teleports |

---

## 7. Step-by-Step Optimization Guide

Follow these steps in order for the best 16 GB experience:

### Step 1: Prepare the system

1. **Quit all background applications** — especially browsers (Chrome, Safari), Discord, Slack, Creative Cloud, AI assistants (LM Studio, etc.).
2. **Ensure Rosetta 2 is installed:**
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
3. **Use the patched CrossOver app** (`CrossOver_Endfield_Patch.app`), not the stock app.

### Step 2: Configure the bottle

1. Create or update the bottle with the recommended settings:
   ```bash
   ./scripts/create-bottle.sh
```bash
   This sets: Windows 11 64-bit, D3DMetal + DLSS + MSync.

2. Optionally enable the Metal Performance HUD for on-screen FPS and memory:
   ```bash
   METAL_HUD=1 ./scripts/create-bottle.sh
```bash
   Restart the bottle after toggling.

### Step 3: Launch with DirectX 11

Start the game from the Gryphline launcher and choose **Launch with DirectX 11** from the dropdown next to Start (passes `-force-d3d11`).

### Step 4: Apply in-game settings

Use the settings table in Section 3 as your starting point. Adjust based on what you observe:

- If you get stutters in large areas → lower **Texture Quality** first.
- If frame pacing is uneven → cap FPS at **60**.
- If you want sharper image → turn off Chromatic Aberration, add slight Sharpening.

### Step 5: Monitor during play

Keep Terminal open with `sysctl vm.swapusage` and `memory_pressure` running, or use Activity Monitor. If swap climbs past 6 GB, consider restarting the game before a freeze.

---

## 8. Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| Game freezes, sound keeps playing | Memory-pressure freeze | Force-quit `Endfield.exe`, quit background apps, relaunch |
| Stuttering when entering new areas | Shader compilation + memory reclaim | Cap FPS to 60, lower Texture Quality, let shader cache warm up |
| Black/white screen after game update | Renderer reset to DirectX 12 | Launch with **DirectX 11** (`-force-d3d11`) |
| Vulkan black screen after FPS change | Old MoltenVK (1.2.10) swapchain bug | Use MoltenVK 1.4.2+ (bundled by the Patcher) |
| Bushes/grass stretched after MoltenVK update | Stale Vulkan pipeline cache | Delete `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` |
| `unityplayer.dll` missing/corrupt (error 1114) | D3D DLLs overwritten manually | Restore stock DLLs; launch via Gryphline launcher |
| High Resolution Mode = white screen | Bottle setting incompatibility | Leave High Resolution Mode **off** |

### Capturing logs for bug reports

If something goes wrong, capture a failure log:

```bash
./scripts/01-capture-failure.sh
```bash

Or with specific debug channels:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

See [Debug logging](../installation.md#debug-logging) for more details.

---

## 9. Related Documentation

| Document | Relevance |
|---|---|
| [Installation & setup](../installation.md) | Full requirements, building, bottle creation, and launch instructions |
| [Graphics & performance](../graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade, DLSS notes |
| [Troubleshooting](../troubleshooting.md) | Common failures and fixes across the whole project

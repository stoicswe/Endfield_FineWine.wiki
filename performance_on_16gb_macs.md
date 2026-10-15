# Performance on 16 GB Macs

Arknights: Endfield runs on Apple Silicon Macs with **16 GB of unified memory**, but memory — not the GPU — is the limiting factor. This page documents measured real-world performance, the settings that play well, how to recognize and recover from memory-pressure freezes, and how to monitor your own machine while playing.

> **Tested machine:** Apple MacBook Pro 14", **Apple M4** (10-core CPU), **16 GB unified memory**, macOS 27.0, CrossOver 26.2.0 with this repo's patched Wine modules, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169).
>
> The reference machine for the rest of this project is an **M4 Pro with 24 GB**. Expect 16 GB machines to be more constrained, especially in large open areas.

---

## 1. Key Takeaway

**Endfield runs on 16 GB Macs, and at Low–Medium settings it is very playable — but memory is the limit, not the GPU.**

Apple Silicon uses **unified memory**: the GPU and CPU share the same pool of RAM. Endfield allocates roughly **5–6 GB of GPU memory** for textures, framebuffers, and shader data. On a PC with 16 GB of system RAM *plus* a discrete 8 GB graphics card, the game effectively has 24 GB available. On a 16 GB Mac, those 5–6 GB come out of the same 16 GB that macOS, the game, CrossOver, Rosetta 2, and any background apps all share.

> **Bottom line:** quit browsers, Discord, Creative Cloud, and other heavy apps before launching. With them open, a 16 GB Mac can be deep in swap before the game even starts.

---

## 2. Tested Hardware & Methodology

Two 20-minute sessions were recorded on 2026-09-23:

| | Session 1 | Session 2 |
|---|---|---|
| **Graphics backend** | CrossOver bundled D3DMetal 3.0 | GPTK 4.0b2 |
| **Background apps** | Chrome, Discord, Creative Cloud open | Browsers/chat closed |
| **Endfield.exe memory** | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| **GPU memory in use** | 5.4 GB | 5.3 → 6.2 GB |
| **GPU busy** | 56% | 54–66% |
| **Swap used** | 6.8 GB of 8 GB | 2.4 GB → 4.9 GB |
| **Free memory** | ~23% reported (~80 MB truly free) | 70% at launch → 20–30% in play |
| **Outcome** | Stutter; **froze** after teleporting into a large area | "Seriously very playable", no freeze |

> ⚠️ Several things changed between sessions (D3DMetal version, background apps, in-game settings), so the improvement cannot be pinned on GPTK 4 alone. More free memory at launch was certainly a large part of it.

Other large memory users observed in Session 1:

- Chrome: ~2.1 GB
- `PlatformProcess.exe` (game helper): ~1.4 GB
- WindowServer: ~1.2 GB
- Gryphline launcher: ~1.0 GB
- Discord + Creative Cloud: ~0.4 GB each

---

## 3. How Unified Memory Impacts Gameplay

| Factor | What it means on a 16 GB Mac |
|---|---|
| **GPU allocations** | 5–6 GB of the 16 GB pool is reserved for graphics. |
| **Rosetta 2 overhead** | The x86_64→arm64 translation layer consumes additional RAM for code caches. |
| **Unity IL2CPP** | The game's main render thread is memory-hungry and CPU-bound. |
| **Swap pressure** | When physical RAM fills, macOS compresses memory and writes pages to disk (swap). Disk is orders of magnitude slower than RAM, causing stutters and freezes. |

Performance is **CPU and RAM bound**, not GPU bound. The GPU sat at 55–65% busy during testing, while one CPU core was pegged at ~100% under Rosetta.

---

## 4. The Memory-Pressure Freeze

In Session 1, teleporting into a large area caused the picture to freeze while **the sound kept playing**. The machine never recovered.

### What the freeze looks like

- One game thread (Unity main/render thread) at ~99–100% CPU for 5+ minutes, with ~20% in the kernel and very high context-switch counts — spinning on something that never arrives.
- **GPU memory in use collapses** (e.g., from 5.4 GB to 0.4 GB), GPU mostly idle, no GPU hang in the system log.
- No new output in `Player.log` after the new area's assets finish loading.
- Disk paging calms down to a few MB/s — the stall persists after swapping stops.

### Recovery

1. Force-quit `Endfield.exe` (progress is saved server-side).
2. Free memory: quit browsers and other apps.
3. Relaunch the game.

### Early warning signs

While playing, watch for:
- Swap climbing past ~6 GB with free memory near zero.
- Increasing frame-time stutters when entering new areas.
- Fans spinning up and staying high (thermal pressure compounds memory pressure).

---

## 5. Recommended Settings for 16 GB

A starting point that was **very playable in Session 2**:

| Setting | Recommended Value | Why |
|---|---|---|
| Graphics Quality | Very Low, then customized | Base starting point |
| Resolution | 1800×1169 fullscreen ("More Space") | Native-ish resolution on 14" MacBook Pro |
| FPS cap | 120 (or 60 for steadier pacing) | 120 is fine if it holds; 60 is more stable |
| V-Sync | Off | Reduces input latency and frame pacing issues |
| Global / Teammate Skill Effects | Low | Reduces particle and draw-call load |
| Shadow Quality | Very Low | Shadows add draw calls for the CPU-bound main thread |
| **Texture Quality** | **Medium** (drop to Low first if hitching) | **Main memory lever** — textures live in unified memory |
| Volumetric Fog | Off | Expensive post-processing |
| Volumetric Cloud | Very Low | |
| Anisotropic Filtering | ×4 | |
| Ambient Occlusion | Very Low | |
| Scene / Ambient Details | Low | Reduces draw calls |
| Vegetation Density | Low | Reduces draw calls |
| Screen Space Reflections | Off | |
| Image Enhancement | **NVIDIA DLSS → DLAA** (or AMD FSR3 Native AA) | DLSS works under D3DMetal via MetalFX spoof |
| Sharpening | 0 (or 0.3–0.5 with DLSS) | |
| NVIDIA Reflex | On | |
| Contact Shadows | On | |

### What each lever costs on a Mac

- **Texture Quality** — the main *memory* lever. Low or Medium on 16 GB; drop it first if large areas hitch or freeze.
- **Shadows, Scene Details, Vegetation Density** — add draw calls, i.e. work for the main thread that is already the bottleneck.
- **Resolution / anti-aliasing** — GPU work, and the GPU has headroom. **DLSS works**: D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX. **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames.
- **Chromatic Aberration** — turning it off sharpens the image for free.
- **Frame cap** — 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't.
- **High Resolution Mode** — leave it **off** (causes a white screen and would quadruple the pixel count).

> **In-game "Device Load: Hardware overloaded" warning** — can be ignored. The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread, not your actual Mac.

---

## 6. Step-by-Step Optimization Guide

### Step 1: Free memory before launching

```bash

# Quit browsers, Discord, Spotify, Creative Cloud, etc.

# Then check your starting memory:

memory_pressure | tail -1
sysctl vm.swapusage
```bash

You want as much free memory as possible before the game starts.

### Step 2: Configure the bottle

Use the scripted bottle creation with MSync enabled (already the default):

```bash
./scripts/create-bottle.sh
```bash

If you experience launcher crashes under Rosetta with leftover Wine processes, disable MSync for that bottle:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Step 3: Launch in DirectX 11

Endfield defaults to Vulkan/DX12, which do not render well under CrossOver 26.3. Force DirectX 11:

```bash
./scripts/launch-endfield.sh
```bash

This script appends `-force-d3d11` automatically. Or use the Gryphline launcher's **"Launch with DirectX 11"** dropdown.

> **Do NOT enable NVIDIA DLSS** in the in-game graphics settings when using DXMT — it causes a black screen. Use **TAAU** or **AMD FSR3** instead. DLSS/DLAA works under the D3DMetal backend.

### Step 4: Monitor during play

Open a second Terminal window and watch memory:

```bash

# Swap usage

watch -n 5 'sysctl vm.swapusage'

# System-wide memory pressure

watch -n 5 'memory_pressure | tail -1'

# Top memory consumers

top -l 1 -o mem -n 10 -stats command,mem

# Per-thread CPU of the game (find the PID first)

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

If swap climbs past ~6 GB and free memory nears zero, lower Texture Quality and quit background apps.

---

## 7. Monitoring Your Machine (Reference Commands)

```bash

# Swap used / total

sysctl vm.swapusage

# System-wide free memory percentage

memory_pressure | tail -1

# Largest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization and memory (Apple Silicon AGX)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game process

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## 8. Vulkan Renderer (Experimental)

Vulkan runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. On a 16 GB M4 with CrossOver 26.2 and stock MoltenVK 1.4.2:

| | Vulkan, CrossOver MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (Session 2) |
|---|---|---|---|
| Endfield.exe memory | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | Smooth until an FPS change turned it black | Smooth; FPS/V-Sync changes fine | "Seriously very playable" |

Vulkan uses about **half the GPU memory** of DX11 and can feel smoother, but it is experimental:

- CrossOver's bundled MoltenVK 1.2.10 goes black after changing FPS or V-Sync (swapchain recreation bug).
- Stock MoltenVK 1.4.2 fixes the black screen, but teleporting to Snowy Forest can hang the GPU (macOS kills WindowServer, logging you out).
- The repo's patched MoltenVK (`patches/moltenvk`) targets remaining issues.

Launch Vulkan with:

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

**Vulkan settings that played best (stock 1.4.2):**

- Graphics Quality: Custom
- Fullscreen: 1800×1169
- **FPS 60, V-Sync off**
- Global / Teammate Skill Effects: Low
- Shadow Quality: Very Low
- **Texture Quality: High** (Vulkan uses less GPU memory, so textures can be higher)
- Volumetric Fog: off, Volumetric Cloud: Very Low
- Anisotropic: ×1
- Ambient Occlusion: Very Low
- Scene / Ambient Details and Vegetation Density: Low
- Chromatic Aberration: off
- Screen Space Reflections: off
- Image Enhancement: **AMD FSR3 → Native AA**, Sharpening 0
- Frame Generation: off

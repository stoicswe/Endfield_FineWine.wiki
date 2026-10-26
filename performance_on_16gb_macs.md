# Performance on 16 GB Macs — User Guide

Running **Arknights: Endfield** on an Apple Silicon Mac with **16 GB of unified memory** is entirely possible, but memory — not the GPU — is the limiting factor. This guide covers measured performance, recommended settings, the memory-pressure freeze, and step-by-step optimization for 16 GB MacBook Pro, Mac mini, Mac Studio, and iMac models.

> **⚠️ MacBook Air is off-limits.** MacBook Air models have no active cooling. Sustained Rosetta 2 CPU translation generates intense heat and causes severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini, or iMac).

---

## 1. TL;DR — The 16 GB Reality

| Factor | What it means for you |
|--------|----------------------|
| **Unified memory** | The game's 5–6 GB GPU allocations come out of the same 16 GB pool as macOS and every background app. A PC with 16 GB RAM *plus* a discrete graphics card effectively has more available memory. |
| **CPU bound** | Rosetta 2 x86_64 translation + Unity IL2CPP main thread pegs at least one core near 100%. |
| **Playable?** | **Yes.** At Low/Medium settings with background apps closed, 16 GB Macs are "seriously very playable." |
| **The freeze** | If swap climbs past ~6 GB with free memory near zero, the picture can freeze while audio keeps playing. Force-quit, free memory, relaunch. |

---

## 2. Tested Hardware & Measured Results

The data below comes from two measured sessions on a **MacBook Pro 14" (Apple M4, 10-core CPU, 16 GB unified memory), macOS 27.0, CrossOver 26.2.0**, Endfield 1.5.3 in DirectX 11 mode at "More Space" (1800×1169).

### Session comparison

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|--------|------------------------------------------|---------------------------------------------|
| `Endfield.exe` memory | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| GPU memory in use | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (Device Utilization) | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB | 2.4 GB → 4.9 GB |
| Free memory | ~23% reported (~80 MB truly free) | 70% at launch → 20–30% in play |
| Busiest game thread | ~100% of one core | ~100%, 27–36%, 20–26% |
| Outcome | Stutter; **froze** after teleporting | "Seriously very playable", no freeze |

> ⚠️ Several variables changed between sessions (D3DMetal version, background apps, in-game settings), so the improvement cannot be pinned on GPTK 4 alone. However, **having more free memory at launch was a large part of it.**

### Other large memory users observed (Session 1)

- Chrome: ~2.1 GB
- `PlatformProcess.exe` (game): ~1.4 GB
- WindowServer: ~1.2 GB
- Gryphline launcher: ~1.0 GB
- Discord + Creative Cloud: ~0.4 GB each

---

## 3. Performance Expectations by Chip Tier

These targets assume **DirectX 11** (`-force-d3d11`) with **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) unless noted.

| Mac Tier | Recommended Settings | Expected FPS |
|----------|---------------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + TAAU | ~120 FPS |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100% render scale | ~60 FPS |
| **Base M3 (8-core), 24 GB** | Custom, cap 60 FPS, 1080p-class | ~45–60 FPS |
| **Base M1 / M2 / M3 / M4, 16 GB** | Medium / Low, DXMT + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ Not recommended | — |

> **GPU headroom on 16 GB machines:** On the measured M4 16 GB, the GPU sat at 54–66% busy. The bottleneck is the **Unity main thread under Rosetta** (~100% of one core) and **unified memory pressure**, not raw GPU power.

---

## 4. Why 16 GB Macs Behave Differently

### Unified memory architecture

Apple Silicon uses **unified memory**: the CPU, GPU, and Neural Engine all draw from the same pool of RAM. When Endfield allocates 5–6 GB of GPU memory, that memory is unavailable to macOS and other applications.

- **PC comparison:** A Windows PC with 16 GB system RAM + an 8 GB discrete GPU effectively has ~24 GB of addressable memory for gaming.
- **Mac comparison:** A 16 GB Mac has 16 GB total, shared between the game, macOS, the launcher, browsers, and everything else.

### Bottleneck hierarchy

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime. VMProtect obfuscation dramatically increases unique blocks requiring JIT compilation.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot (~100% of one core).
3. **Unified memory pressure** — GPU VRAM and system RAM compete for the same physical pool.

---

## 5. Recommended Settings for 16 GB Macs

### Starting point (Session 2, "very playable")

| Setting | Value |
|---------|-------|
| Graphics Quality | Very Low → Custom |
| Resolution | 1800×1169 fullscreen (or Default 1512×982 for sharper image) |
| FPS Cap | 120 (or 60 for steadier pacing) |
| V-Sync | Off |
| Global / Teammate Skill Effects | Low |
| Shadow Quality | Very Low |
| **Texture Quality** | **Medium** (main memory lever — drop to Low first if hitching) |
| Volumetric Fog | Off |
| Volumetric Cloud | Very Low |
| Anisotropic Filtering | ×4 |
| Ambient Occlusion | Very Low |
| Scene / Ambient Details | Low |
| Vegetation Density | Low |
| Screen Space Reflections | Off |
| Image Enhancement | NVIDIA DLSS → DLAA (or AMD FSR3 → Native AA under Vulkan) |
| Sharpening | 0 (or 0.3–0.5 with DLSS) |
| NVIDIA Reflex | On |
| Contact Shadows | On |

### What each lever costs on a Mac

| Setting | Primary cost | Recommendation for 16 GB |
|---------|-------------|--------------------------|
| **Texture Quality** | **Memory** (textures live in unified memory) | Medium or Low; drop first if large areas hitch |
| Shadows / Scene Details / Vegetation | Draw calls (main thread bottleneck) | Very Low / Low |
| Resolution / Anti-aliasing | GPU work (GPU has headroom) | 1080p-class or "Default" Retina scaling |
| Volumetric Fog / Cloud | GPU + memory | Off / Very Low |
| Chromatic Aberration | Post-processing (free to disable) | Off — sharpens image for free |

> **High Resolution Mode:** Leave it **off**. It causes a white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) and would quadruple the pixel count, destroying performance on 16 GB.

---

## 6. Step-by-Step Optimization Guide

### Step 1: Close background applications

Before launching Endfield, quit everything you are not actively using:

- Web browsers (Chrome, Safari, Firefox, etc.)
- Discord, Slack, Teams
- Adobe Creative Cloud
- AI assistants / local LLMs (LM Studio, Ollama, etc.)
- Music streaming apps

> On the measured 16 GB machine, simply closing browsers and chat freed enough memory to move from "froze after teleporting" to "seriously very playable."

### Step 2: Use the DXMT backend with DirectX 11

DXMT uses roughly **half the RAM** of the D3DMetal path, directly relieving compressor/page-in pressure.

```bash

# Set the bottle backend to DXMT

CX_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11

./scripts/launch-endfield.sh

# or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that breaks DLSS (black screen). Use **TAAU** or **AMD FSR3** on that build. DLSS requires the DXMT NGX fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).

### Step 3: Enable MSync

MSync is already enabled by `scripts/create-bottle.sh`. Verify it in CrossOver:

1. Open `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. **Advanced Settings → Graphics**
4. Ensure **MSync** is enabled

### Step 4: Cap the frame rate

At 67–99% GPU utilization, an uncapped frame loop causes uneven pacing and higher heat/memory bandwidth contention.

- In-game: set **FPS cap to 60** (or 120 if it holds steadily)
- D3DMetal backend: export `D3DM_MAX_FPS=60` before launching

### Step 5: Lower resolution if needed

If you experience stutters in large areas:

- Drop to **1080p-class resolution** (or ~70–80% render scale)
- On a 14" MacBook Pro, macOS **Displays → Default** (1512×982) maps 2:1 onto the Retina panel and is ~30% fewer pixels than "More Space" (1800×1169), which is stretched 1.68× and looks soft.

---

## 7. The Memory-Pressure Freeze

### What it looks like

In Session 1, teleporting into a large area caused:

- **The picture froze** while **the sound kept playing**
- One game thread (Unity main/render thread) at ~99–100% CPU for 5+ minutes
- GPU memory in use collapsed from 5.4 GB to 0.4 GB; GPU mostly idle
- No `Player.log` output after the new area's assets finished loading
- Disk paging calmed to a few MB/s — the stall persisted after swapping stopped

It **never recovered**. Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch.

### Early warning signs

While playing, watch for:

- Swap climbing past **~6 GB**
- Free memory near **zero**
- `kernel_task` eating high CPU (includes the memory compressor)

### Recovery

```bash

# Force-quit the frozen game

pkill -9 Endfield.exe

# Check memory pressure

memory_pressure | tail -1

# Check swap usage

sysctl vm.swapusage
```text

Then relaunch. Consider closing additional background apps before restarting.

---

## 8. Vulkan vs. DX11 vs. DXMT on 16 GB

### Vulkan renderer (measured on 16 GB M4)

| | Vulkan, CrossOver MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 |
|---|---|---|---|
| `Endfield.exe` memory | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | Smooth until FPS change turned it black | Smooth; FPS/V-Sync changes fine | "Seriously very playable" |

**Vulkan uses about half the GPU memory** of DX11 and felt smoother with better frame pacing, but:
- No DLSS under Vulkan (TAAU or AMD FSR3 only)
- FSR Frame Generation made it slower
- CrossOver's stock MoltenVK 1.2.10 goes black after swapchain recreation (FPS/V-Sync changes) — upgrade to 1.4.2+

Launch Vulkan with:
```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

### Recommendation for 16 GB

| Priority | Backend | Why |
|----------|---------|-----|
| 1st | **DXMT + DX11** | Best balance of FPS and memory (~8–12 GB RAM vs ~16 GB for D3DMetal) |
| 2nd | **Vulkan** | Lowest GPU memory usage, smooth frame pacing, but no DLSS |
| 3rd | **D3DMetal + DX11

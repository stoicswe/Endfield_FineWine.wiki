# Performance on 16 GB Macs — User Guide

> **Section:** User Guide · **Project:** Endfield_FineWine · **Applies to:** Apple Silicon Macs with 16 GB unified memory running Arknights: Endfield through the patched CrossOver build.

This page is a practical, step-by-step guide to getting **playable performance on 16 GB Macs** (M1, M2, M3, M4 base models). It covers why memory is the limiting factor, which settings to change, how to monitor your system while playing, and how to recognize and recover from the memory-pressure freeze.

For the raw engineering measurements and session-by-session data, see the companion research document: **[14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md)**. For general performance targets across all Mac tiers, see **[Hardware Specs & Real-World Performance](performance.md)**.

---

## TL;DR: The 16 GB Reality

- **Endfield runs on 16 GB Macs, and at Low/Medium settings it is very playable — but memory is the limit, not the GPU.**
- Apple Silicon uses **unified memory**: the game's 5–6 GB of GPU allocations come out of the same 16 GB pool as macOS and every background app. A PC with 16 GB RAM *plus* a discrete 8 GB graphics card effectively has more memory available to the game.
- **Quit browsers, Discord, and other heavy apps before launching.** With them open, a 16 GB Mac can be deep in swap before the game even starts.
- The **frame-rate limit is the Unity main thread under Rosetta 2** (~100% of one core). The GPU typically sits at 55–65% busy, so it has headroom — spend that headroom on image quality, not on settings that add draw calls or memory.

---

## 1. Before You Launch: Preparation

### 1.1 Close Background Applications

Every gigabyte another app holds is a gigabyte macOS must compress, decompress, or page out while Endfield is running.

**Quit before launching:**
- Web browsers (Chrome, Safari, Firefox, Arc, etc.)
- Discord, Slack, Messages
- Adobe Creative Cloud, Spotify, Apple Music
- AI/local LLM applications (LM Studio, Ollama, etc.)
- Any other game or heavy utility

### 1.2 Verify Your Setup

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M1/M2/M3/M4). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed), patched with Endfield_FineWine modules |
| **Bottle** | `Arknights Endfield`, Windows 11 64-bit |
| **Graphics backend** | D3DMetal or DXMT (see below) |

If you haven't built and deployed the patched CrossOver yet, follow **[Installation & setup](installation.md)** first.

---

## 2. Why 16 GB Is Tight: Unified Memory Explained

On Apple Silicon, the CPU and GPU share the same pool of RAM. There is no separate video memory (VRAM).

| Component | Typical usage during Endfield |
|-----------|------------------------------|
| macOS + WindowServer | ~1–2 GB |
| Endfield.exe (game process) | ~7.7–11 GB |
| GPU allocations (textures, framebuffers) | ~5.3–6.2 GB |
| Gryphline launcher / PlatformProcess | ~1–1.5 GB |
| Background apps (browser, Discord, etc.) | 1–4 GB+ |
| **Total** | **Easily exceeds 16 GB** |

When physical RAM fills up, macOS:
1. **Compresses** memory (the memory compressor, seen as `kernel_task` CPU usage).
2. **Swaps** to disk (SSD), which is much slower than RAM.

This creates **swap pressure**: stutters, hitches, and eventually the **memory-pressure freeze** (see §5).

---

## 3. Measured Performance on 16 GB

The following data comes from two measured sessions on a **MacBook Pro 14", Apple M4 (10-core CPU), 16 GB unified memory, macOS 27.0, CrossOver 26.2.0**, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169).

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|--------|------------------------------------------|---------------------------------------------|
| Endfield.exe memory | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| GPU memory in use | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (Device Utilization) | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB | 2.4 GB → 4.9 GB |
| Free memory | ~23% (~80 MB truly free) | 70% at launch → 20–30% in play |
| Busiest game thread | ~100% (one core) | ~100%, 27–36%, 20–26% |
| `kernel_task` (compressor) | 47% CPU | not measured |
| Outcome | Stutter; **froze** after teleporting | "Seriously very playable", no freeze |

> ⚠️ Several things changed between sessions (D3DMetal version, background apps, in-game settings), so the improvement cannot be pinned on GPTK 4 alone. **More free memory at launch was certainly a large part of it.**

### Vulkan Renderer (Alternative)

On the same Mac with CrossOver 26.2 and stock MoltenVK 1.4.2, Vulkan felt smoother than DX11 with better frame pacing, used about half the GPU memory, but had no DLSS. See **[Graphics & performance](graphics-performance.md#the-vulkan-renderer)** for details.

---

## 4. The Memory-Pressure Freeze

This is the most important failure mode to understand on 16 GB Macs.

### What It Looks Like

In one measured session, teleporting into a large area caused:
- The **picture froze** while **the sound kept playing**.
- One game thread (Unity main/render thread) at ~99–100% CPU for 5+ minutes.
- **GPU memory in use collapsed** from 5.4 GB to 0.4 GB; GPU mostly idle.
- No `Player.log` output after the new area's assets finished loading.
- Disk paging had calmed down — the stall persisted after swapping did.

**It never recovered.** Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch.

### Early Warning Signs

While playing, watch for:
- Swap climbing past ~6 GB with free memory near zero.
- Increasingly frequent micro-stutters or hitches.
- `kernel_task` consuming high CPU (memory compressor working hard).

If you see these, **save and consider restarting the game** before a hard freeze occurs.

---

## 5. Recommended Settings for 16 GB Macs

### 5.1 Starting Point (Session 2, "Very Playable")

| Setting | Value |
|---------|-------|
| Graphics Quality | Very Low, then customised |
| Resolution | 1800×1169 fullscreen ("More Space") |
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
| Image Enhancement | NVIDIA DLSS → **DLAA**, Sharpening 0 |
| NVIDIA Reflex | On |
| Contact Shadows | On |

### 5.2 What Each Lever Costs

| Setting | Primary Cost | Guidance for 16 GB |
|---------|--------------|--------------------|
| **Texture Quality** | **Memory** (textures live in unified memory) | Low or Medium. Drop this first if large areas hitch or freeze. |
| Shadows, Scene Details, Vegetation Density | **CPU / draw calls** (main thread is already the bottleneck) | Keep Very Low / Low. |
| Resolution / Anti-aliasing | **GPU** (GPU has headroom on M-series) | 1800×1169 is fine; "Default" (1512×982) is ~30% fewer pixels and sharper. |
| Volumetric Fog / Cloud | GPU + memory | Off or Very Low. |
| DLSS / DLAA / FSR3 | GPU + minor memory | DLAA looked sharpest; switch to Quality/Performance if you need frames. |

### 5.3 Display Resolution Tip

With **High Resolution Mode off** (leave it off — it causes a white screen and quadruples pixel count), CrossOver renders at the macOS "looks like" resolution:
- **Default (1512×982 on 14"):** Maps 2:1 onto the Retina panel; ~30% fewer pixels than "More Space"; sharper image.
- **More Space (1800×1169):** Stretched 1.68×; looks softer.

If performance is poor, switch to **Default** in macOS Displays settings.

---

## 6. Step-by-Step Optimization Guide

### Step 1: Close Everything Unnecessary

Quit all background apps. This is the single most effective zero-risk action.

### Step 2: Configure the Bottle

Ensure your bottle is set up correctly:

```bash

# Re-apply recommended bottle settings (Windows 11, D3DMetal, DLSS, MSync)

./scripts/create-bottle.sh
```bash

Or edit manually in CrossOver → **Arknights Endfield** → **Advanced Settings → Graphics**:
- **Backend:** D3DMetal (or DXMT if you prefer lower memory usage — see note below)
- **MSync:** Enabled
- **DLSS (MetalFX):** Enabled (if using D3DMetal)

> **DXMT note:** DXMT uses roughly half the RAM of D3DMetal, which directly relieves compressor/page-in pressure. However, CrossOver 26.3's stock DXMT 0.80 needs **TAAU** or **AMD FSR3** — DLSS is broken until the NGX resource-parameter fix. GPTK4 does not affect the DXMT path. See [DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### Step 3: Set In-Game Graphics

Apply the settings from §5.1. Start with Very Low and customise upward, watching memory usage.

### Step 4: Launch with the Correct Flags

Use the provided

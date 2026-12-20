# Graphics & Performance — User Guide

FineWine runs Windows games on Apple Silicon by translating Windows graphics APIs (DirectX, Vulkan) to Apple's Metal graphics framework. This page explains how to choose the best graphics backend and renderer for your Mac, how to configure performance settings, and how to troubleshoot common graphics issues.

> [!NOTE]
> This page covers the **FineWine Patcher** path (patched CrossOver 26.3 for Arknights: Endfield). The standalone **FineWine** app manages its own graphics stack per prefix in its settings window; see the [FineWine standalone README](../finewine-app/README.md) for that path.

---

## Contents

- [Quick Reference](#quick-reference)
- [Graphics Backends Explained](#graphics-backends-explained)
- [Renderer: DirectX 11 vs Vulkan vs DirectX 12](#renderer-directx-11-vs-vulkan-vs-directx-12)
- [Step-by-Step: Configure Graphics Settings](#step-by-step-configure-graphics-settings)
- [Performance by Mac Tier](#performance-by-mac-tier)
- [Memory & Thermal Management](#memory--thermal-management)
- [Upscaling: DLSS, TAAU, and FSR3](#upscaling-dlss-tau-and-fsr3)
- [Installing GPTK4 (Optional)](#installing-gptk4-optional)
- [CrossOver ARM (Experimental)](#crossover-arm-experimental)
- [Troubleshooting Graphics Issues](#troubleshooting-graphics-issues)
- [Measuring Performance](#measuring-performance)
- [Related Documentation](#related-documentation)

---

## Quick Reference

| Goal | Recommended Setting |
|------|---------------------|
| **Best overall performance** | DXMT backend + DirectX 11 (`-force-d3d11`) |
| **Best compatibility with mods** | DXMT backend + DirectX 11 |
| **Lowest memory use (16 GB Macs)** | DXMT backend + DirectX 11 |
| **Smoothest frame pacing (base M3)** | Vulkan renderer + MoltenVK 1.4.2 |
| **Maximum image quality** | DirectX 11 + DLSS via MetalFX (requires patched DXMT) |
| **Fallback if DXMT fails** | D3DMetal backend + DirectX 11 |

> [!TIP]
> The single most impactful setting is **DXMT + `-force-d3d11`**. On the reference M4 Pro this delivers ~120 FPS at Max settings with 8–12 GB of RAM, versus ~16 GB and lower FPS on D3DMetal.

---

## Graphics Backends Explained

CrossOver translates Windows graphics calls to Metal using one of several backends. You choose the backend per bottle in CrossOver's Advanced Settings → Graphics, or via the FineWine Patcher's **Tools → Bottle Settings…**.

| Backend | Translation Path | Best For | Notes |
|---------|-----------------|----------|-------|
| **DXMT** | DirectX 10/11 → Metal (direct) | **Recommended** for Endfield | Thinnest layer, best FPS, lowest RAM (~8–12 GB), mod-friendly |
| **D3DMetal** | DirectX 11/12 → Metal (via GPTK/D3DMetal.framework) | Fallback, DirectX 12 | Heavier abstraction, ~16 GB RAM, slower than DXMT |
| **DXVK** | DirectX 9/10/11 → Vulkan → Metal | Compatibility fallback | Extra translation hop, shader-compilation stutter, no DLSS |
| **WineD3D** | DirectX → OpenGL → Metal | Legacy only | Slowest, not recommended for modern games |

### Why DXMT Is Recommended for Endfield

1. **Thinner translation layer:** DXMT maps D3D11 calls nearly 1:1 to Metal, avoiding the heavier abstraction D3DMetal adds.
2. **Mod compatibility:** EFMI/3DMigoto's `d3d11.dll` wrapper chains cleanly through DXMT's D3D11 implementation.
3. **Stable frame pacing:** No DXVK-style shader-compilation stutter; frame times are consistent.
4. **Lower memory use:** DXMT uses roughly half the RAM of D3DMetal, making the game viable on 16 GB Macs.

```text
Endfield engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (D3D11 → Metal translation layer)
       │  (thin, direct mapping)
       ▼
Metal framework → Apple Silicon GPU
```text

---

## Renderer: DirectX 11 vs Vulkan vs DirectX 12

The backend setting controls *how* graphics are translated, but the game itself must also be using a compatible renderer. Endfield offers Vulkan (default), DirectX 12, and DirectX 11.

| Game Renderer | Status Under CrossOver | Recommendation |
|---------------|----------------------|----------------|
| **DirectX 11** | Works; most-tested path | ✅ **Use this** |
| **Vulkan** | Works via MoltenVK | ⚠️ Good alternative, smoother pacing on some Macs |
| **DirectX 12** | **Fails** (white screen) | ❌ Avoid |

### How to Force DirectX 11

Endfield defaults to Vulkan/DirectX 12. To run DirectX 11:

1. Open the Gryphline launcher from the patched CrossOver bottle.
2. Click the dropdown next to **Start** and choose **Launch with DirectX 11** (passes `-force-d3d11`).
3. Start the game.

> [!WARNING]
> A game update can reset the renderer back to DirectX 12. If you suddenly get a white/blank screen, re-select DirectX 11 in the launcher.

### DirectX 12 Warning

Do **not** try to fix DirectX 12 white screens by overwriting CrossOver's `d3d11.dll`, `d3d12.dll`, or `dxgi.dll` with Apple's GPTK copies. That breaks `unityplayer.dll` initialization (Windows error 1114). Those DLLs are only meant to load through CrossOver's own backend mechanism.

### The Vulkan Renderer

Vulkan runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

| MoltenVK Build | Behavior |
|----------------|----------|
| CrossOver stock 1.2.10 | Renders, but window goes black after swapchain recreation (FPS/V-Sync changes) |
| Stock 1.4.2 | Fixes black window; some GPU hangs and artifacts remain |
| FineWine patched 1.4.2 | Fixes remaining issues; ships with the Patcher |

To use Vulkan, start the game with the launcher's plain **Start** (Vulkan is the default unless an update switched it to DirectX 12).

---

## Step-by-Step: Configure Graphics Settings

### Using the FineWine Patcher (Recommended)

1. Open the **FineWine Patcher** app.
2. Go to **Tools → Bottle Settings…**.
3. Select the **Arknights Endfield** bottle.
4. Set **Graphics Backend** to `dxmt`.
5. Enable **MSync**.
6. For DLSS upscaling, enable **DLSS (MetalFX)** — note this only works with a DXMT build that includes the NGX resource-parameter fix (see [Upscaling](#upscaling-dlss-tau-and-fsr3)).
7. Click **Apply** and restart the bottle.

### Using CrossOver Manually

1. Open CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**.
2. Set **Graphics** to **DXMT**.
3. Enable **DLSS-powered-by-MetalFX** (if available).
4. Enable **MSync**.
5. Leave **High Resolution Mode** off (it causes a white screen).

### Using the Command Line

```bash

# Re-apply settings to an existing bottle with DXMT and DLSS

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# With a frame cap of 60 FPS (D3DMetal backend)

UPDATE=1 MAX_FPS=60 ./scripts/create-bottle.sh

# Turn on Metal Performance HUD

UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh
```yaml

---

## Performance by Mac Tier

Measured on Arknights: Endfield with DXMT + `-force-d3d11` unless noted.

| Mac Tier | Configuration | Expected FPS |
|----------|--------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | ~60 FPS |
| Base M3 (8-core), 14" MBP, 24 GB | Custom, cap at 60 FPS, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | Not recommended | — |

> [!WARNING]
> **MacBook Air is not recommended** for sustained play. It has no fan, so it thermal-throttles quickly under Rosetta 2 translation, causing heavy stuttering and frame-rate drops after several minutes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

### Base M3 / 8-Core Macs

On the 8-core M3, the GPU becomes a co-bottleneck above roughly 1440p, on top of CPU and memory limits.

**What helps, in order of impact:**

1. **Cap the frame rate at 60 FPS.** At 67–99% GPU utilization, a capped frame loop paces more evenly and lowers heat.
2. **Lower render load.** Drop to 1080p-class resolution or 70–80% render scale. Lower Texture Quality first (textures are the main memory lever).
3. **Prefer DXMT for memory headroom.** DXMT uses roughly half the RAM of D3DMetal. Stock DXMT in CrossOver 26.3 needs TAAU or FSR3 (DLSS is broken until the NGX fix).
4. **Close background apps.** Browsers, Discord, and other heavy apps compete for unified memory.

---

## Memory & Thermal Management

### Unified Memory Reality

Apple Silicon uses **unified memory**: the GPU and CPU share the same pool of RAM. Endfield allocates 5–6 GB of GPU memory, which comes out of the same 16 GB (or 24 GB) as everything else. A PC with 16 GB RAM plus an 8 GB graphics card effectively has more available memory.

### 16 GB Macs

Endfield runs on 16 GB Macs, but memory is the limit, not the GPU.

**Recommended settings for 16 GB:**

| Setting | Value |
|---------|-------|
| Graphics Quality | Very Low → customized |
| Texture Quality | Medium (drop to Low if large areas hitch) |
| Shadow Quality | Very Low |
| Global/Teammate Skill Effects | Low |
| Volumetric Fog / Cloud | Off / Very Low |
| Resolution | 1800×1169 (or lower) |
| Upscaling | TAAU or AMD FSR3 |
| FPS Cap | 60 |

> [!WARNING]
> **Memory-pressure freeze:** If swap climbs past ~6 GB with free memory near zero, the picture may freeze while sound keeps playing. It will not recover. Force-quit `Endfield.exe`, free memory, and relaunch. Progress is saved server-side.

### Thermal Expectations

- Actively cooled Macs reach **~90 °C** under sustained play. This is normal; Apple Silicon throttles at 100–105 °C.
- The CPU is often maxed at ~100% of one core due to Rosetta 2 translation overhead and Unity's single-threaded render dispatch.
- **Quit browsers, Discord, and other heavy apps before launching.**

---

## Upscaling: DLSS, TAAU, and FSR3

Upscaling renders the game at a lower resolution and upscales to your display resolution, improving FPS with minimal quality loss.

| Upscaler | Backend | Status | Notes |
|----------|---------|--------|-------|
| **TAAU** | DXMT | ✅ Recommended on stock DXMT | Temporal anti-aliasing upscaling, built into DXMT |
| **AMD FSR3** | DXMT | ✅ Works well | Good alternative to TAAU |
| **DLSS (MetalFX)** | DXMT + NGX fix | ⚠️ Requires patched DXMT | Stock DXMT 0.80 has a black-screen bug |
| **DLSS (MetalFX)** | D3DMetal | ✅ Works | Available with D3DMetal backend |

### DLSS on Stock DXMT (CrossOver 26.3)

CrossOver 26.3 bundles DXMT 0.80, which has an NGX parameter-conversion bug. Enabling DLSS produces:

```text
NGX: missing evaluation parameter Color
```text

and a black scene.

**Workaround:** Use **TAAU** or **AMD FSR3** instead.

**Fix:** A patched DXMT build (see [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) enables DLSS upscaling through MetalFX. The FineWine Patcher keeps the source CrossOver

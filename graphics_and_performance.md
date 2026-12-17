# FineWine — Graphics & Performance

## Overview

This page provides comprehensive guidance on graphics configuration and performance optimization for running Windows games on Apple Silicon Macs using FineWine. It covers the two primary paths: the **FineWine standalone app** (menu bar application with its own Wine runtime) and the **FineWine Patcher** (patches a copy of CrossOver 26.3 for ACE anti-cheat support).

> **Note:** This documentation focuses on the patched CrossOver path for Arknights: Endfield. For the standalone FineWine app, refer to the [finewine-app/README.md](../finewine-app/README.md) and [finewine-runtime-format.md](finewine-runtime-format.md).

---

## Performance by Mac Tier

### Patched CrossOver (x86_64 under Rosetta 2)

| Mac Tier | Chip | Memory | Expected FPS (DX11, Max Settings) | Notes |
|----------|------|--------|-----------------------------------|-------|
| **M4 Pro / M3 Pro / M4 Max** | 12-core / 8-core CPU | 24 GB+ | **~120 FPS** | DXMT + `-force-d3d11` + TAAU |
| **M4 Pro / M3 Pro** | 10-core / 8-core CPU | 16 GB | ~60 FPS | D3DMetal fallback, 100% render scale |
| **M3 (base, 8-core)** | M3, 8-core CPU | 24 GB | ~45–60 FPS | GPU-bound above ~1440p |
| **Base M1/M2/M3/M4** | Any chip | 16 GB | ~45–60 FPS | Medium/Low settings, DXMT + TAAU |
| **MacBook Air** | Any chip | 8–16 GB | **Not recommended** | Thermal throttling, no fan |

> **Key insight:** Performance is **CPU and RAM bound**, not GPU bound. Unified memory means the game's 5–6 GB GPU allocations share the same pool as the OS and other apps.

### FineWine Standalone

The standalone app uses its own Wine runtime (ARM64EC with FEX) and doesn't require Rosetta 2 or CrossOver. Performance varies by game and configuration, but generally:

- Many games run well, including Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, and Roblox
- 32-bit Windows programs run too, though 32-bit games have lower compatibility
- No CrossOver or Rosetta 2 needed; macOS 26 or newer required

---

## Graphics Backends & Renderers

### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---------|-------|-------|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Direct3D 11 → Metal translation layer |
| **Launch flag** | `-force-d3d11` (launcher's **Launch with DirectX 11**) | Most-tested renderer for Endfield |
| **GPTK4** | Optional; upgrades D3DMetal only, not DXMT | See [Installing GPTK4](#installing-gptk4-optional) |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix | DLSS broken on CrossOver 26.3's DXMT 0.80 without fix |
| **Mods (EFMI)** | ✅ Loads and works | Character mods need shader override triggering |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth and fast; ~50% lower RAM use vs D3DMetal |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Works, but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader-compilation stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library`: white screen |

### DLSS Under DXMT: Stock and Patched Builds

| DXMT build | What to use |
|------------|-------------|
| **Stock CrossOver 26.3 / DXMT 0.80** | **TAAU** or **AMD FSR3**. The FineWine Patcher updates Wine and MoltenVK but keeps the source CrossOver's DXMT modules, so patching alone leaves this bug in place. |
| **DXMT with the NGX fix** | DLSS upscaling has been tested working in Endfield's D3D11 path. Turn on the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings. |

> **Important:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield. Use **TAAU** or **AMD FSR3** with it. A fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) addresses this, but the FineWine Patcher keeps the source CrossOver's DXMT, so patching alone does not install this fix.

### Vulkan Renderer

The game's Vulkan renderer runs through MoltenVK (Vulkan → Metal), not the bottle's D3DMetal setting. The Patcher bundles a patched MoltenVK, so **Vulkan works out of the box**.

| MoltenVK build | Behaviour |
|----------------|-----------|
| **CrossOver's stock 1.2.10** | Renders, but once the game recreates its swapchain (changing FPS or V-Sync) the window stays black and the game has to be force-closed. |
| **Stock 1.4.2** | Fixes the black window. The Patcher downloads it by default. |
| **This repo's patched 1.4.2** | Fixes three remaining problems: teleporting to Snowy Forest can hang the GPU, TAAU/FSR3 artifacts near Recycling Stations, and stutter until Metal's pipeline cache is built. |

> **Note:** After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache (`.../LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin`) to avoid wrong shader or descriptor data.

### Picking the Graphics Backend

In CrossOver, select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Translates | Notes |
|---------|------------|-------|
| **D3DMetal** | DirectX 11/12 → Metal | DLSS upscaling served by MetalFX. GPTK updates replace this backend's D3DMetal payload. |
| **DXMT** | DirectX 11 → Metal | DLSS upscaling through MetalFX only with the NGX resource-parameter fix. |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | Fallback; an extra hop, no DLSS. |

Then:
- **Enable MSync** (bottle setting)
- **For DLSS upscaling**, enable **DLSS (MetalFX)** with D3DMetal, or with a DXMT build that has the [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). With CrossOver 26.3's stock DXMT 0.80, use **TAAU** or **AMD FSR3**.
- **Scripted:** `scripts/create-bottle.sh` sets the backend and its DLSS toggle (`BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh`). The `cxbottle.conf` keys are listed in [06-graphics-and-gptk.md → Selecting a backend](project-information/06-graphics-and-gptk.md#selecting-a-backend-in-crossover-26).

---

## Performance Tuning

### 16 GB Macs: Critical Considerations

> **Memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB GPU allocations come out of the same 16 GB as everything else; a PC with 16 GB RAM *plus* an 8 GB graphics card has effectively half again as much.

#### What to Quit Before Playing
- Browsers (Chrome ~2.1 GB)
- Chat apps (Discord ~0.4 GB)
- Creative Cloud
- AI assistants (LM Studio)
- Other heavy apps

#### Settings That Work Well on 16 GB

| Setting | Value |
|---------|-------|
| Graphics Quality | Very Low, then customised |
| Resolution | 1800×1169, fullscreen |
| FPS / V-Sync | 120, V-Sync off |
| Global and Teammate Skill Effects | Low |
| Shadow Quality | Very Low |
| **Texture Quality** | **Medium** |
| Volumetric Fog / Volumetric Cloud | off / Very Low |
| Anisotropic | ×4 |
| Ambient Occlusion | Very Low |
| Scene / Ambient Details, Vegetation Density | Low |
| Screen Space Reflections | off |
| Image Enhancement | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| NVIDIA Reflex | on |
| Contact Shadows | on |

#### Lever Costs on a Mac

| Lever | Cost |
|-------|------|
| **Texture Quality** | The main *memory* lever: textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze. |
| **Shadows, Scene Details, Vegetation Density** | Add draw calls, i.e. work for the main thread that is already the bottleneck. |
| **Resolution / anti-aliasing** | GPU work, and the GPU has headroom. **DLSS works:** D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX. **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames. |
| **Chromatic Aberration** | A deliberate colour-fringe blur; turning it off sharpens the image for free. A little **Sharpening** (0.3–0.5) helps with DLSS. |
| **Frame cap** | 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't. |

#### Memory-Pressure Freeze

On 16 GB Macs, if swap climbs past ~6 GB with free memory near zero, the picture may freeze while sound keeps playing. This is the **memory-pressure freeze**:

- One game thread (the Unity main/render thread) at ~99–100% CPU for 5+ minutes
- GPU memory in use collapses from 5.4 GB to 0.4 GB
- The stall never recovers; force-quit `Endfield.exe` and relaunch

**Early warning:** swap climbing past ~6 GB with free memory near zero.

### Vulkan Renderer (16 GB Macs)

Same Mac, 2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (a direct launch, now unsupported):

| | Vulkan, CrossOver's MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (session 2) |
|---|---|---|---|
| Endfield.exe memory (`top` MEM) | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | smooth until an FPS change turned it black | smooth; FPS, V-Sync and frame-generation changes were fine | "seriously very playable" |

It felt smoother than DX11, with better frame pacing. The main thread is still at ~100% under Rosetta, but the GPU is busier and uses about half the memory.

**Best settings for Vulkan (stock 1.4.2):**
- Graphics Quality: Custom
- Resolution: 1800×1169, fullscreen
- FPS / V-Sync: **60**, V-Sync off
- Global and Teammate Skill Effects: Low
- Shadow Quality: Very Low
- **Texture Quality: High**
- Volumetric Fog / Volumetric Cloud: off / Very Low
- Anisotropic: ×1
- Ambient Occlusion: Very Low
- Scene / Ambient Details, Vegetation Density: Low
- Chromatic Aberration: off
- Screen Space Reflections: off
- Image Enhancement: **AMD FSR3 → Native AA**, Sharpening 0
- Frame Generation: off
- Contact Shadows: on

> **Note:** There's no DLSS under Vulkan, and FSR Frame Generation made it slower.

### Checking Your Own Machine

```bash
sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # system-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield\.
# Graphics & Performance Guide

Complete guide to graphics backends, renderer selection, performance tuning, and troubleshooting for **Arknights: Endfield** on Apple Silicon Macs using FineWine-patched CrossOver.

---

## Quick Reference: Recommended Configuration (2026)

| Setting | Recommended Value | Why |
|---------|-------------------|-----|
| **Game Renderer** | DirectX 11 (`-force-d3d11`) | Only DX11 path works reliably; DX12 white-screens, Vulkan has caveats |
| **CrossOver Backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Best FPS, lowest RAM (~8–12 GB), mod-compatible |
| **Upscaling** | **TAAU** or **AMD FSR3** (stock DXMT) | DLSS broken on CrossOver 26.3's DXMT 0.80; see [DLSS Note](#dlss-compatibility) |
| **MSync** | **Enabled** (`WINEMSYNC=1`) | 23× faster mutex, 4× faster events |
| **GPTK4** | **Optional** (see below) | Upgrades D3DMetal backend only; DXMT doesn't use it |

> **Start here:** Use the Gryphline launcher's **Launch with DirectX 11** dropdown. This sets `-force-d3d11` automatically.

---

## Graphics Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Arknights: Endfield (Unity IL2CPP)           │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
            ┌───────────────┐         ┌───────────────┐
            │ DirectX 11    │         │ Vulkan        │
            │ (-force-d3d11)│         │ (default)     │
            └───────┬───────┘         └───────┬───────┘
                    │                         │
        ┌───────────┼───────────┐             │
        ▼           ▼           ▼             ▼
   ┌────────┐  ┌────────┐  ┌────────┐  ┌──────────┐
   │ DXMT   │  │D3DMetal│  │ DXVK   │  │ MoltenVK │
   │(Rec.)  │  │(GPTK)  │  │        │  │(Vulkan→  │
   │        │  │        │  │        │  │ Metal)   │
   └────┬───┘  └────┬───┘  └────┬───┘  └────┬─────┘
        │           │           │           │
        └───────────┼───────────┼───────────┘
                    ▼           ▼
             ┌───────────────────────┐
             │   Apple Silicon GPU   │
             │     (Metal 3 / 4)     │
             └───────────────────────┘
```json

### Key Insight: Two Independent Choices

1. **Game Renderer** — What API the *game* speaks (set via `-force-d3d11` or launcher)
2. **CrossOver Backend** — How CrossOver *translates* that API to Metal (bottle setting)

They are **not** the same thing. Setting the backend to D3DMetal does **not** force the game to use DirectX 11.

---

## Renderer Selection

### DirectX 11 (Recommended) ✅

**How to enable:** Gryphline launcher → dropdown next to **Start** → **Launch with DirectX 11**

| Backend | Performance | Mods (EFMI) | Notes |
|---------|-------------|-------------|-------|
| **DXMT** | ⭐ Best (120 FPS on M4 Pro) | ✅ Works | **Recommended**. Thinnest translation layer. |
| **D3DMetal** | Good (~60 FPS) | ✅ Works | Higher RAM (~16 GB). GPTK4 improves this path. |
| **DXVK** | Poor | ❌ Fails | Heavy shader stutter, EFMI won't load. |

> **Why DX11 wins:** Endfield's Unity IL2CPP renderer has a mature DX11 path. DX12 fails (`vkd3d` can't compile DXIL shaders → white screen). Vulkan works but has caveats below.

### Vulkan (Alternative) ⚠️

**How to enable:** Use launcher's plain **Start** button (default), or `GFXARGS=-force-vulkan scripts/launch-endfield.sh`

| Aspect | Details |
|--------|---------|
| **Translation** | MoltenVK (Vulkan → Metal), **not** the bottle's D3DMetal setting |
| **MoltenVK Version** | **Must use 1.4.2+** (CrossOver 26.2 bundles 1.2.10 — has swapchain bug). FineWine patches bundle 1.4.2. |
| **Upscaling** | TAAU, AMD FSR3 only — **no DLSS** |
| **Known Issues** | • Snowy Forest can hang GPU (macOS kills WindowServer) — fixed in patched MoltenVK<br>• TAAU/FSR3 artifacts near Recycling Stations<br>• First launch compiles shaders ~10 min |
| **Performance** | On 16 GB M4: ~8–9 GB RAM, smoother frame pacing than DX11, ~half GPU memory |

> **Pipeline cache:** After changing MoltenVK version or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` or you'll see stretched/broken meshes.

### DirectX 12 ❌

**Does not work.** `vkd3d` cannot compile Endfield's DXIL/SM6 shaders → `Cannot load DXIL conversion library` → white screen.

---

## CrossOver Backend Selection

### DXMT (`CX_GRAPHICS_BACKEND=dxmt`) — **Recommended**

| Property | Value |
|----------|-------|
| **API** | DirectX 11 → Metal (direct, thin layer) |
| **DXMT Version** | CrossOver 26.3 bundles **0.80** |
| **RAM Usage** | ~8–12 GB (50% less than D3DMetal) |
| **Max Settings FPS** | **120 FPS** (M4 Pro, 24 GB) |
| **Upscaling** | TAAU, AMD FSR3; DLSS via MetalFX *with NGX fix* |
| **Mods (EFMI)** | ✅ Works — 3DMigoto chains correctly |
| **Shader Stutters** | Occasional (diminish as cache warms) |

**Bottle config** (`cxbottle.conf`):
```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"      # Enable DLSS/MetalFX (needs NGX fix)
"WINEMSYNC" = "1"
```json

### D3DMetal (`CX_GRAPHICS_BACKEND=d3dmetal`) — Fallback

| Property | Value |
|----------|-------|
| **API** | DirectX 11/12 → Metal (via GPTK/D3DMetal framework) |
| **Version** | CrossOver 26.3 bundles **D3DMetal 3.0** (GPTK 3.0) |
| **RAM Usage** | ~16 GB |
| **Max Settings FPS** | ~60 FPS (M4 Pro) |
| **Upscaling** | DLSS via MetalFX (works on stock) |
| **Mods (EFMI)** | ✅ Works |
| **GPTK4 Upgrade** | **Highly recommended** — see [Installing GPTK4](#installing-gptk4-optional) |

**Bottle config**:
```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"D3DM_ENABLE_METALFX" = "1"    # Enable DLSS/MetalFX
"WINEMSYNC" = "1"
```json

### DXVK (`CX_GRAPHICS_BACKEND=dxvk`) — Not Recommended

| Property | Value |
|----------|-------|
| **API** | DirectX 10/11 → Vulkan → MoltenVK → Metal |
| **RAM Usage** | High |
| **Performance** | Slow, heavy shader compilation stutter |
| **Mods (EFMI)** | ❌ Fails to load |
| **Upscaling** | TAAU, FSR3 only |

---

## Installing GPTK4 (Optional)

> **GPTK4 upgrades the D3DMetal backend only.** It does **not** affect DXMT. Install only if you plan to use D3DMetal backend.

### Requirements

- macOS 27 (beta) or later — GPTK4 requires Metal 4
- Apple Developer account (free tier works)
- CrossOver 26.3 patched with FineWine

### Via FineWine Patcher (Easiest)

1. Download **"Evaluation environment for Windows games 4.x"** from [Apple Developer Downloads](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
2. Mount the DMG
3. In FineWine Patcher: **Automated Setup…** → enable **GPTK4 / D3DMetal** step → select mounted DMG
4. Patcher installs matching framework + DLLs, re-seals bundle

### Manual Installation

```bash

# Mount GPTK4 DMG first, then:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Version Compatibility Matrix

| GPTK/D3DMetal | CrossOver 26.3 DLLs | Works? | Notes |
|---------------|---------------------|--------|-------|
| 3.0 (stock) | 3.0 | ✅ | Baseline |
| 4.0b1, 4.0b2 | 3.0 | ✅ | Tested working |
| **4.0b3+** | 3.0 | ❌ | **Crashes** — DLLs use jump table, 3.0 DLLs pass garbage |
| 4.0b3+ | 4.0b3+ (matched) | ✅ | Must install **both** framework and DLLs from same DMG |

> **FineWine Patcher and `swap-into-crossover.sh` refuse 4.0b3+ without matching DLLs** and install them automatically.

---

## DLSS Compatibility

### Stock CrossOver 26.3 (DXMT 0.80) ❌

**DLSS is broken** on stock DXMT 0.80 due to an NGX resource-parameter bug:
- Game stores textures via `SetVoidPointer`
- `NVSDK_NGX_D3D11_EvaluateFeature` retrieves as `ID3D11Resource*`
- Missing conversion in `castable()` → `NGX: missing evaluation parameter Color` → **black screen**

**Workaround:** Use **TAAU** or **AMD FSR3** in game settings.

### Fixed DXMT Build ✅

DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS via MetalFX:
- Enable bottle toggle: `DXMT_ENABLE_NVEXT=1`
- Select **DLSS** in game graphics settings
- FineWine 1.2.3 does **not** include this fix (preserves source CrossOver's DXMT)

> **D3DMetal backend:** DLSS works on stock D3DMetal 3.0 and GPTK4. Enable `D3DM_ENABLE_METALFX=1`.

---

## Performance Expectations by Hardware

### Tested Baseline: M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3

| Configuration | FPS (Max Settings) | RAM Usage | Notes |
|---------------|-------------------|-----------|-------|
| **DXMT + `-force-d3d11` + TAAU** | **~120 FPS** | 8–12 GB | **Best overall** |
| D3DMetal + `-force-d3d11` | ~60 FPS | ~16 GB | GPTK4 improves to ~80 FPS |
| Vulkan (MoltenVK 1.4.2) + FSR3 | ~70 FPS | ~8–9 GB | Smoother frame pacing |

### By Mac Tier

| Mac Tier | Expected FPS (DXMT, Max Settings) | Recommended Settings |
|----------|-----------------------------------|---------------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | **120 FPS** | Max, TAAU |
| **M3 Base (8-core, 24 GB)** | 45–60 FPS | Cap 60 FPS, 1080p, Custom quality |
| **M1/M2/M3/M4 Base (16 GB)** | 45–60 FPS | Medium/Low, TAAU, **see 16 GB guide** |
| **MacBook Air (any chip)** | ❌ **Not recommended** | No active cooling → thermal throttle |

> **⚠️ MacBook Air is OFF-LIMITS.** Sustained Rosetta 2 translation generates intense heat → severe throttling, stutters, freezes. **Actively cooled Mac required.**

### 16 GB Macs — Memory is the Limit

On unified memory Macs, GPU allocations (5–6 GB) share RAM with everything else. A 16 GB Mac has effectively **half the usable memory** of a PC with 16 GB RAM + 8 GB VRAM.

**Key settings for 16 GB:**
- **Texture Quality: Medium** (main memory lever)
- **Resolution: 1080p or 70–80% render scale**
- **Volumetric Fog: Off, Volumetric Cloud: Very Low**
- **Shadow Quality: Very Low**
- **Cap FPS at 60** (reduces memory bandwidth contention)
- **Quit all background apps** (browsers, Discord, etc.)

**Memory-pressure freeze warning:** If swap >6 GB and free memory ~0, the game will freeze (sound continues). Force-quit and relaunch. Progress is server-side saved.

📖 **Full 16 GB guide:** [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)

---

## Thermal & CPU Behavior

| Metric | Expectation |
|--------|-------------|
| **CPU Utilization** | 100%+ on 1–2 cores (Rosetta 2 JIT + Unity main thread) |
| **Temperature** | **~90 °C** sustained on MacBook Pro (normal for this workload) |
| **Swap Pressure** | Significant even on 24 GB — **quit background apps** |
| **Bottleneck** | **CPU single-core + RAM**, not GPU |

> Apple Silicon chips operate up to 100–105 °C before hard throttling. 90 °C is expected.

---

## Bottle Configuration

### Via `create-bottle.sh` (Recommended)

```bash

# Creates "Arknights Endfield" bottle with optimal defaults

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync if launcher crashes

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-b

# Graphics & Performance

Comprehensive guide to graphics backends, performance tuning, and optimization for running Arknights: Endfield on Apple Silicon Macs with FineWine.

---

## Overview

FineWine provides multiple graphics translation paths for running Windows games on Apple Silicon. Understanding these backends and how to configure them is essential for achieving optimal performance in Arknights: Endfield.

### Graphics Architecture at a Glance

```yaml
┌─────────────────────────────────────────────────────────────────┐
│                    Windows Game (Endfield)                      │
│              DirectX 11 / DirectX 12 / Vulkan                   │
└──────────────────────────┬──────────────────────────────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
    ┌─────────┐       ┌─────────┐       ┌─────────┐
    │ DXMT    │       │ D3DMetal│       │ DXVK +  │
    │(D3D11→  │       │(DX11/12 │       │ MoltenVK│
    │ Metal)  │       │→ Metal) │       │(Vulkan→ │
    └────┬────┘       └────┬────┘       │ Metal)  │
         │                 │            └────┬────┘
         └─────────────────┼─────────────────┘
                           ▼
                    ┌──────────────┐
                    │ Apple Silicon│
                    │ GPU (Metal)  │
                    └──────────────┘
```json

---

## Graphics Backends

### 1. DXMT (DirectX 11 → Metal) — **Recommended**

DXMT is an open-source Direct3D 11/10 translation layer that maps D3D11 API calls almost 1:1 to Metal. It's the **primary recommended backend** for Endfield.

| Aspect | Details |
|--------|---------|
| **API Support** | Direct3D 10, 11 (feature level 11.1) |
| **Shader Translation** | DXBC → LLVM IR / Apple AIR via `airconv` |
| **DLSS Support** | Via MetalFX (requires NGX fix in DXMT 0.80+) |
| **Performance** | Best FPS, lowest memory usage (~8–12 GB) |
| **Mod Support** | EFMI/3DMigoto works correctly |

**Configuration:**
```bash

# In cxbottle.conf [EnvironmentVariables]

"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"  # Enable DLSS via MetalFX
```text

**Launch Flag Required:** `-force-d3d11` (set via Gryphline launcher → "Launch with DirectX 11")

---

### 2. D3DMetal / GPTK (DirectX 11/12 → Metal)

Apple's proprietary translation layer, bundled with CrossOver and available via Game Porting Toolkit (GPTK).

| Version | CrossOver Bundled | GPTK Version | Metal Version |
|---------|-------------------|--------------|---------------|
| D3DMetal 3.0 | CrossOver 26.3 | GPTK 3.0 | Metal 3 |
| D3DMetal 4.x | CrossOver 27+ | GPTK 4.x | Metal 4 |

**Key Points:**
- GPTK4 upgrades the **separate D3DMetal backend only** — it does not affect DXMT
- D3DMetal has higher CPU overhead than DXMT due to GPU-sync model
- DLSS via MetalFX works on D3DMetal without the NGX bug that affects stock DXMT

**Configuration:**
```bash

# In cxbottle.conf [EnvironmentVariables]

"CX_GRAPHICS_BACKEND" = "d3dmetal"
"D3DM_ENABLE_METALFX" = "1"  # Enable DLSS via MetalFX
```bash

**Installing GPTK4 (Optional but Recommended):**
```bash

# Via FineWine Patcher app (Automated Setup → GPTK4 / D3DMetal 4)

# Or manually:

GPTK_DIR="/Volumes/<GPTK_DMG>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

> **Note:** GPTK4 requires macOS 27 (beta). On macOS 26, stay on bundled D3DMetal 3.0.

---

### 3. DXVK + MoltenVK (DirectX 10/11 → Vulkan → Metal)

Two-hop translation: DirectX → Vulkan (DXVK) → Metal (MoltenVK).

| Aspect | Details |
|--------|---------|
| **API Support** | Direct3D 9, 10, 11 |
| **DLSS Support** | ❌ Not available |
| **Upscaling** | TAAU, AMD FSR3 only |
| **Performance** | Slower, heavy shader compilation stutter |
| **Mod Support** | ❌ EFMI injection fails |

**Use Case:** Fallback only when DXMT/D3DMetal have issues.

---

### 4. Vulkan (Native) → MoltenVK

Endfield's default Vulkan renderer runs through MoltenVK (Vulkan → Metal).

| Aspect | Details |
|--------|---------|
| **MoltenVK Version** | 1.4.2+ required (1.2.10 has swapchain bug) |
| **DLSS Support** | ❌ Not available |
| **Upscaling** | TAAU, AMD FSR3 (FSR3 Native AA recommended) |
| **Performance** | Smoother frame pacing than DX11, ~50% less GPU memory |
| **Known Issues** | Snowy Forest GPU hang (fixed in patched MoltenVK), pipeline cache staleness |

**Launch:** `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (unsupported direct launch)

---

## Renderer Selection: Critical for Endfield

Endfield **defaults to Vulkan/DirectX 12**, but **DirectX 12 does not work** under CrossOver 26.3 (`vkd3d` cannot compile DXIL/SM6 shaders → white screen).

### Required: Force DirectX 11

**Method 1: Gryphline Launcher (Supported)**
1. Open Gryphline launcher from patched CrossOver bottle
2. Click dropdown next to **Start** button
3. Select **"Launch with DirectX 11"** (passes `-force-d3d11`)

**Method 2: Direct Launch (Unsupported)**
```bash
./scripts/launch-endfield.sh  # Includes -force-d3d11

# Or manually:

wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```sql

> ⚠️ **Game updates can reset renderer to DirectX 12** — this is the most common cause of "white screen returns." Re-select "Launch with DirectX 11" after updates.

---

## Upscaling Technologies

| Upscaler | Backend | Quality | Performance | Notes |
|----------|---------|---------|-------------|-------|
| **DLSS via MetalFX** | DXMT (with NGX fix), D3DMetal | ★★★★★ | Best | Requires "Report NVIDIA GPU" + backend toggle |
| **TAAU** | All | ★★★★☆ | Good | Default fallback, temporal AA |
| **AMD FSR3** | All | ★★★★☆ | Good | FSR3 Native AA looks best |
| **FSR3 Frame Gen** | Vulkan | ★★★☆☆ | Variable | Can reduce performance on Mac |
| **DLAA** | D3DMetal | ★★★★★ | Good | Native-resolution AA, sharpest image |

### DLSS on DXMT: Important Caveat

**CrossOver 26.3 bundles DXMT 0.80** which has an NGX bug: `NGX: missing evaluation parameter Color` → black screen when DLSS enabled.

| DXMT Build | DLSS Status | Workaround |
|------------|-------------|------------|
| Stock 0.80 (CX 26.3) | ❌ Broken | Use TAAU or AMD FSR3 |
| With NGX fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) | ✅ Works | Enable `DXMT_ENABLE_NVEXT=1` + DLSS in-game |

FineWine 1.2.3 preserves the source CrossOver's DXMT modules — installing FineWine alone **does not fix this bug**.

---

## Performance by Hardware Tier

> **Tested Configuration:** Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3, DXMT + `-force-d3d11` + TAAU

| Mac Tier | Configuration | Expected FPS | Notes |
|----------|---------------|--------------|-------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max Settings, DXMT + TAAU | **~120 FPS** | Occasional minor stutters |
| **M4 Pro / M3 Pro** | Medium, D3DMetal | ~60 FPS | Higher memory usage (~16 GB) |
| **Base M3 (8-core, 24 GB)** | Custom, cap 60 FPS, 1080p | ~45–60 FPS | GPU-bound above ~1440p |
| **Base M1/M2/M3/M4 (16 GB)** | Medium/Low, DXMT + TAAU | ~45–60 FPS | Memory constrained |
| **MacBook Air (any chip)** | ❌ Not Recommended | — | No active cooling, severe throttling |

### Base M3 / 8-Core Macs (Detailed)

Measured on MacBook Pro 14" (M3, 8-core, 24 GB), 2560×1600, Custom quality:

| Metric | Value |
|--------|-------|
| GPU Utilization | 67–99% |
| GPU Memory | ~6.2 GB |
| `Endfield.exe` RAM | ~11.8 GB |
| Free Memory | 32–151 MB |
| Compressed Memory | ~9.3 GB |
| Page-ins | ~1,300/s sustained |
| Load Average | 13–16 (on 8 cores) |
| Game CPU | 265–352% |
| `MTLCompilerService` | 126–218% continuous |

**Two Main Bottlenecks:**
1. **Pipeline-compilation stutter** — `MTLCompilerService` runs continuously, synchronous shader compilation stalls frames
2. **Memory-reclaim stalls** — macOS continuously compresses/decompresses pages under pressure

---

## Memory Management & 16 GB Macs

Endfield's GPU allocations (5–6 GB) share **unified memory** with system RAM. On 16 GB Macs, memory is the primary constraint.

### The Memory-Pressure Freeze

**Symptoms:** Picture freezes, sound continues, swap >6 GB, free memory near zero. **Never recovers** — force-quit `Endfield.exe` and relaunch.

### Settings for 16 GB Macs (Playable Baseline)

| Setting | Value | Reason |
|---------|-------|--------|
| Graphics Quality | Very Low → Custom | Base |
| Texture Quality | **Medium** | Main memory lever |
| Shadow Quality | Very Low | Reduces draw calls |
| Volumetric Fog | Off | Expensive GPU effect |
| Volumetric Cloud | Very Low | Expensive GPU effect |
| Resolution | 1800×1169 (or 1080p) | Lower = less VRAM |
| Render Scale | 70–80% | Reduces GPU memory |
| DLSS/TAAU | **DLAA** or Quality | Upscaling saves VRAM |
| Anisotropic | ×4 | Minimal cost |
| Ambient Occlusion | Very Low | Reduces draw calls |
| Screen Space Reflections | Off | Reduces GPU work |
| FPS Cap | 60 | Steadier pacing, less heat |

### Memory Optimization Checklist

- [ ] **Quit all background apps** (browsers, Discord, Creative Cloud, AI assistants)
- [ ] Use **DXMT backend** (~50% less RAM than D3DMetal)
- [ ] Set **Texture Quality to Medium or Low**
- [ ] **Cap FPS at 60** (in-game or `D3DM_MAX_FPS=60`)
- [ ] Monitor with: `sysctl vm.swapusage && memory_pressure | tail -1`

---

## Thermal & CPU Behavior

| Aspect | Behavior |
|--------|----------|
| **CPU Utilization** | One core pegged at ~100% (Unity IL2CPP main thread + Rosetta 2 JIT) |
| **Temperatures** | ~90°C sustained on actively cooled Macs (normal, chips rated to 100–105°C) |
| **Throttling** | MacBook Air: severe within minutes; MacBook Pro: sustained performance |
| **Swap Pressure** | Significant even on M4 Pro; quit background apps |

> **MacBook Air:** Not recommended. No active cooling → rapid thermal throttling → heavy stuttering/freezes.

---

## Configuration Guide

### Creating the Bottle (Optimal Settings)

```bash

# Via script (applies optimal defaults)

./scripts/create-bottle.sh

# Or manually in CrossOver_Endfield_Patch.app:

# 1. New Bottle → Windows 11 64-bit → Name: "Arknights Endfield"

# 2. Advanced Settings → Graphics:

# - Backend: DXMT (or D3DMetal)

# - DLSS/MetalFX: ON

# - MSync: ON

# - High Resolution Mode: OFF (causes white screen)

```text

### Environment Variables (cxbottle.conf)

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
"ROSETTA_ADVERTISE_AVX" = "1"
```text

### Per-Game Overrides (FineWine App)

In FineWine's program editor for `Endfield.exe`:
- **Graphics Backend:** DXMT
- **Direct3D 11:** Enabled (forces `-force-d3d11`)
- **DLSS through MetalFX:** ON (if using fixed DXMT or D3DMetal)
- **Render Scale:** 70–80% (if memory constrained)
- **MetalFX Upscaling:** Automatic
- **Game Mode:** ON
- **Report NVIDIA GPU:** ON (for DLSS)

---

## Troubleshooting Graphics Issues

### White/Blank Screen After Game Update

**Cause:** Game reset renderer to DirectX 12.
**Fix:** Gryphline launcher → "Launch with DirectX 11" dropdown.

### DXMT: DLSS Enables → Black Screen

**Cause:** Stock DXMT 0.80 NGX bug.
**Fix:** Use TAAU or AMD FSR3; or install DXMT with NGX fix.

### DXMT: White After Resolution/V-Sync Change

**Cause:** Wine 11.0 leaves old client surface on swapchain recreation.
**Fix:** Use "Full

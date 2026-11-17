# Graphics & Performance

> **Last updated:** 2026-11-15
> **Target audience:** Endfield FineWine users who want to maximize frame rates, visual quality, and stability on Apple Silicon Macs.

---

## Table of Contents

1. [Overview](#overview)
2. [Graphics Backends](#graphics-backends)
3. [Performance by Hardware Tier](#performance-by-hardware-tier)
4. [Recommended Settings](#recommended-settings)
5. [In-Game Graphics Settings](#in-game-graphics-settings)
6. [DLSS, TAAU, and FSR3](#dlss-taau-and-fsr3)
7. [Memory Management](#memory-management)
8. [Thermal and Power Considerations](#thermal-and-power-considerations)
9. [Troubleshooting Performance Issues](#troubleshooting-performance-issues)
10. [Related Documentation](#related-documentation)

---

## Overview

Arknights: Endfield uses Unity IL2CPP with a custom renderer that supports multiple graphics APIs. On macOS through CrossOver Wine, the game's DirectX calls are translated to Metal through several possible backend paths. Choosing the right combination of backend, upscaling method, and in-game settings is critical for getting smooth performance on Apple Silicon.

> **Key takeaway:** For most users, the **DXMT backend with DirectX 11** (`-force-d3d11`) provides the best balance of performance, visual quality, and stability. GPTK4 is optional and primarily benefits the D3DMetal backend.

---

## Graphics Backends

CrossOver provides several graphics backends that translate DirectX to Metal. Each has different characteristics:

### Backend Comparison

| Backend | API Translation | Performance | Visual Quality | Mod Support | Recommended For |
|---------|----------------|-------------|----------------|-------------|-----------------|
| **DXMT** | D3D11 → Metal (direct) | ⭐⭐⭐⭐⭐ Best | ✅ Full 3D | ✅ Working | **Most users — recommended** |
| **D3DMetal** | D3D11/D3D12 → Metal (GPTK) | ⭐⭐⭐ Good | ✅ Full 3D | ✅ Working | Users wanting DLSS via MetalFX |
| **DXVK** | D3D11 → Vulkan → MoltenVK | ⭐⭐ Slower | ⚠️ Partial | ❌ Fails | Fallback only |
| **WineD3D** | D3D11 → Vulkan → MoltenVK | ⭐ Slow | ⚠️ Limited | ❌ | Last resort |

### Setting the Backend

The backend is configured per-bottle in CrossOver's settings:

**Via GUI:**
1. Open `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Click **Advanced Settings** → **Graphics**
4. Choose **DXMT** from the backend dropdown
5. Enable **MSync** for better synchronization
6. Enable **DLSS (MetalFX)** if using DXMT with the NGX fix

**Via `cxbottle.conf` (direct edit):**
```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```bash

**Via command line when creating a bottle:**
```bash
BACKEND=dxmt MSYNC=1 DLSS=1 ./scripts/create-bottle.sh
```bash

### Backend Selection Flowchart

```sql
Start → What matters most?

"Best performance" ──→ DXMT + DirectX 11 + TAAU/FSR3
                        (GPTK4 not required)

"DLSS upscaling" ────→ DXMT + DirectX 11 + DLSS (needs NGX fix)
                     OR D3DMetal + DirectX 11 + DLSS (needs GPTK4)

"Mod compatibility" ─→ DXMT + DirectX 11
                      (EFMI/3DMigoto chain works best here)

"Lowest system requirements" → DXMT + DirectX 11 + FSR3 Performance
```yaml

---

## Performance by Hardware Tier

### Tested Configurations

| Hardware | macOS | CrossOver | RAM | Max Settings FPS | Recommended Settings |
|----------|-------|-----------|-----|------------------|---------------------|
| **M4 Pro (12-core)** | 27.0 | 26.3 | 24 GB | ~120 FPS | Max + TAAU |
| **M3 Pro** | 26.5 | 26.3 | 24 GB | ~90-100 FPS | High + TAAU |
| **M3 (8-core)** | 27.2 | 26.3 | 24 GB | ~45-60 FPS | Medium + FSR3 |
| **M4 (base)** | 27.0 | 26.2 | 16 GB | ~45-60 FPS | Low/Medium + FSR3 |
| **M5 (base)** | 27.3 | 26.3 | 32 GB | ~70 FPS (Vulkan) | Vulkan + FSR3 |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling causes severe thermal throttling. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### M4 Pro Reference Configuration (24 GB)

This is the gold-standard configuration that achieves the best results:

```yaml
Backend:         DXMT (CX_GRAPHICS_BACKEND=dxmt)
Renderer:        DirectX 11 (-force-d3d11)
Upscaling:      TAAU (stock DXMT) or DLSS (with NGX fix)
GPTK4:           Optional — does not affect DXMT path
MSync:           Enabled
Expected FPS:    120 FPS at Max settings
RAM Usage:       8-12 GB
```yaml

### M3 / Base M-Series Configuration

For less powerful chips, the following adjustments yield the best experience:

```yaml
Backend:         DXMT
Renderer:        DirectX 11
Upscaling:      AMD FSR3 (Performance mode)
Frame Cap:       60 FPS (in-game)
Render Scale:    70-80%
Texture Quality: Medium (main memory lever)
Volumetric Fog:  Off or Low
Expected FPS:    45-60 FPS
```yaml

---

## Recommended Settings

### Quick Start Configuration

Follow these steps for the best out-of-the-box experience:

#### Step 1: Configure the Bottle

```bash

# Create or update the bottle with optimal settings

BACKEND=dxmt MSYNC=1 UPDATE=1 ./scripts/create-bottle.sh
```bash

Or via the GUI:
- Backend: **DXMT**
- MSync: **On**
- DLSS (MetalFX): **On** (if using a DXMT build with the NGX fix)

#### Step 2: Set the Renderer

Launch the game through the Gryphline launcher and select **Launch with DirectX 11** from the dropdown next to the Start button. This passes `-force-d3d11` to the game.

> **Important:** The game defaults to DirectX 12, which does not work under CrossOver. Always use DirectX 11.

#### Step 3: In-Game Settings

Based on your hardware tier, adjust these settings:

| Setting | High-End (M4 Pro+) | Mid-Range (M3/M4) | Low-End (16 GB) |
|---------|-------------------|-------------------|-----------------|
| Resolution | Native (2560×1600) | 1080p-class | 1080p |
| Render Scale | 100% | 80-90% | 70-80% |
| FPS Limit | 120 | 60 | 60 |
| Texture Quality | High | Medium | Low |
| Shadow Quality | High | Medium | Very Low |
| Volumetric Fog | High | Low | Off |
| Ambient Occlusion | Medium | Very Low | Off |
| Anti-Aliasing | TAAU/FSR3 | FSR3 | FSR3 |
| Upscaling | TAAU or DLSS | FSR3 | FSR3 Performance |

#### Step 4: Verify Your Configuration

After launching, verify the game is using your intended settings:

```bash

# Check the graphics backend in use

grep "graphics backend" ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxlog.txt

# Check the game's renderer

grep "force-d3d11" ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxlog.txt

# Monitor performance in real-time

# Enable Metal HUD for on-screen FPS and stats

METAL_HUD=1 ./scripts/create-bottle.sh
```text

---

## In-Game Graphics Settings

### Understanding Each Setting's Impact

Arknights: Endfield has a comprehensive graphics settings menu. Here's what each setting affects on macOS:

#### Quality Presets

- **Very Low:** Minimum resources, suitable for 16 GB Macs or integrated graphics
- **Low:** Balanced performance, good for base M-series Macs
- **Medium:** Recommended for most M3/M4 Macs
- **High:** For M3 Pro and above
- **Max:** For M4 Pro/Max with 24+ GB RAM

#### Individual Settings

| Setting | GPU Impact | RAM Impact | CPU Impact | Notes |
|---------|-----------|------------|------------|-------|
| **Resolution** | 🔴🔴🔴 High | 🔴🔴 Medium | 🟡 Low | Most important GPU lever |
| **Render Scale** | 🔴🔴🔴 High | 🔴🔴 Medium | 🟡 Low | Scales resolution internally |
| **FPS Limit** | 🟢 Low | 🟢 Low | 🟢 Low | Cap at 60 or 120 for stability |
| **Texture Quality** | 🟡 Low | 🔴🔴🔴 High | 🟢 Low | **Main memory lever on unified RAM** |
| **Shadow Quality** | 🔴🔴 High | 🟡 Medium | 🔴🔴 High | Adds draw calls |
| **Volumetric Fog** | 🔴🔴🔴 High | 🔴 Medium | 🟡 Medium | Most expensive effect |
| **Volumetric Cloud** | 🔴🔴🔴 High | 🟡 Medium | 🟡 Medium | Set Low or Off on weaker Macs |
| **Ambient Occlusion** | 🔴🔴 High | 🟡 Medium | 🟡 Medium | SSBO/AO affects performance |
| **Vegetation Density** | 🔴🔴 High | 🔴 Medium | 🔴🔴 High | Draw call heavy |
| **Scene Details** | 🔴🔴 High | 🔴 Medium | 🔴🔴 High | More objects = more draw calls |
| **Screen Space Reflections** | 🔴🔴 High | 🟡 Medium | 🟡 Medium | Can be disabled for FPS |
| **Anisotropic Filtering** | 🟢 Low | 🟢 Low | 🟢 Low | Minimal impact |
| **Chromatic Aberration** | 🟢 Low | 🟢 Low | 🟢 Low | Visual effect only — turn off for sharpness |

### Recommended Settings by Use Case

**For competitive gameplay (max FPS):**
```text
Quality Preset: Custom
Resolution: 1080p
Render Scale: 80%
FPS: 120 (uncapped if stable)
Texture Quality: Medium
Shadow Quality: Very Low
Volumetric Fog: Off
Volumetric Cloud: Very Low
AO: Very Low
Vegetation: Low
SSR: Off
Anisotropic: ×2
Upscaling: FSR3 Performance
```text

**For visual quality (M4 Pro+):**
```text
Quality Preset: Max
Resolution: Native
Render Scale: 100%
FPS: 120
Texture Quality: High
Shadow Quality: High
Volumetric Fog: High
Volumetric Cloud: High
AO: Medium
Vegetation: High
SSR: Medium
Anisotropic: ×8
Upscaling: TAAU or DLSS
```text

**For 16 GB Macs (memory-constrained):**
```text
Quality Preset: Very Low → Custom
Resolution: 1080p
Render Scale: 70-80%
FPS: 60
Texture Quality: Low (or Medium if stable)
Shadow Quality: Very Low
Volumetric Fog: Off
Volumetric Cloud: Very Low
AO: Very Low
Vegetation: Low
SSR: Off
Anisotropic: ×2
Upscaling: FSR3 Performance
```text

---

## DLSS, TAAU, and FSR3

### Upscaling Options Available

Arknights: Endfield supports three upscaling technologies, but their availability depends on your graphics backend:

| Upscaler | DXMT (stock) | DXMT (NGX fix) | D3DMetal | Vulkan |
|----------|-------------|----------------|----------|--------|
| **DLSS** | ❌ Black screen | ✅ Works | ✅ Works | ❌ |
| **TAAU** | ✅ Recommended | ✅ Works | ✅ Works | ✅ |
| **AMD FSR3** | ✅ Works | ✅ Works | ✅ Works | ✅ Works |

### DLSS via MetalFX

DLSS upscaling works through MetalFX when the DXMT build includes the NGX resource-parameter fix:

> **CrossOver 26.3's bundled DXMT 0.80 has a bug** that causes a black screen when DLSS is enabled. Use **TAAU** or **AMD FSR3** with the stock build.

To use DLSS with DXMT, you need a build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). FineWine 1.2.3 does not ship this fix — it preserves the source CrossOver app's DXMT modules.

**Enabling DLSS:**
1. Set `DXMT_ENABLE_NVEXT=1` in the bottle's `cxbottle.conf`
2. In the game's graphics settings, select **NVIDIA DLSS** under Image Enhancement
3. Choose **DLAA** (native resolution, best quality) or **DLSS Quality** (performance)

### TAAU (Temporal Anti-Aliasing Upscaling)

TAAU is the recommended upscaler for stock DXMT builds:
- Good visual quality
- No special backend requirements
- Works on all Apple Silicon Macs
- Select **TAAU** in the game's Image Enhancement settings

### AMD FSR3

FSR3 is a reliable fallback that works everywhere:
- **Native AA** mode looks best for Endfield
- Performance mode provides the highest frame rates
- No backend dependencies
- Select **AMD FSR3** in the game's Image Enhancement settings

---

## Memory Management

### Why Memory Matters on Apple Silicon

Apple Silicon uses **unified memory** — the GPU VRAM and system RAM come from the same pool. Endfield typically uses 5-6 GB for GPU allocations, leaving the rest for the OS and other apps. On a 16 GB Mac, this leaves very little headroom.

### Memory Usage by Backend

| Backend | Typical RAM Usage | Notes |
|---------|------------------|-------|
| **DXMT** | 8-12 GB | Best memory efficiency |
| **D3DMetal** | 14-16 GB | Higher overhead from translation layer |
| **Vulkan (MoltenVK)** | 8-10 GPU + 6-8 system | GPU memory is separate from system |

### Reducing Memory Pressure

1. **Close background apps** before launching — browsers, Discord, chat apps
2. **Use DXMT** instead of D3DMetal for better memory efficiency
3. **Lower texture quality** — this is the main memory lever
4. **Reduce render scale** — directly reduces GPU memory allocation
5. **Cap FPS at 60** if you're not hitting it anyway — reduces memory churn

### Recognizing Memory Pressure

Warning signs that you're running out of memory:
- Free memory near zero with swap climbing past 6 GB
- Game freezes while audio continues playing
- Stuttering that doesn't improve over time
- macOS "memory pressure" warnings

If you experience these:
1. Force-quit `Endfield.exe` (progress is saved server-side)
2. Close background applications
3. Lower texture quality and render scale

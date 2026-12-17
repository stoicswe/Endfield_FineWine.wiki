# FineWine Engineering Reference: Graphics Backends

## Overview

This page documents the graphics translation layers and backends available in FineWine, how they map to Endfield's renderers, and how to configure them for optimal performance. FineWine supports multiple graphics backends, each with different trade-offs in compatibility, performance, and feature support.

> **Status (2026-12-10):** All backends documented and tested. See [graphics-performance.md](../graphics-performance.md) for runtime-specific guidance and [technical.md](../technical.md) for architectural details.

## Backend Options

FineWine's bottle configuration supports the following Direct3D translation backends, selectable via the `CX_GRAPHICS_BACKEND` bottle setting or the Patcher's **Tools → Bottle Settings…** → **Graphics** page:

| Backend | Flag | Translates | Notes |
|---|---|---|---|
| **D3DMetal** | `-force-metal` / `-force-d3d11` | DirectX 11/12 → Metal | DLSS upscaling served by MetalFX. GPTK updates replace this backend's D3DMetal payload. |
| **DXMT** | `-force-d3d11` | DirectX 11 → Metal | Thin, direct D3D11 → Metal API mapping. Recommended for Endfield. |
| **DXVK** | `-force-d3d11` | DirectX 10/11 → Vulkan → MoltenVK | Extra hop; no DLSS. Shader compilation stutter possible. |
| **WineD3D** (default) | none | DirectX → OpenGL → Metal | Falls back to OpenGL path; lowest performance for 3D. |

### Backend Comparison (October 2026)

| Metric | D3DMetal | DXMT | DXVK |
|---|---|---|---|
| **RAM use** | ~16 GB | ~8–12 GB | ~14–16 GB |
| **Max-settings FPS** | Playable but lower | **120 FPS** | Lower (shader stutter) |
| **Mod support (EFMI)** | ✅ Working | ✅ Working | ❌ Fails |
| **Shader stutters** | Occasional | Occasional (less frequent) | Frequent |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS with NGX fix | None natively |

> **Recommendation:** For Endfield, **DXMT + `-force-d3d11`** is the recommended path. It offers the best performance, lowest memory use, and full mod compatibility.

## Configuration

### Setting the Backend

#### Via Bottle Settings (Patcher/Script)

```bash

# Script: set backend to DXMT with DLSS enabled

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Or via Patcher GUI: Tools → Bottle Settings… → Graphics → DXMT

```text

#### Via `cxbottle.conf`

The bottle's `[EnvironmentVariables]` section holds the backend key:

```ini
"CX_GRAPHICS_BACKEND" = "dxmt"
```bash

#### Via Environment Variable (per-launch override)

```bash
CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

### Backend-Specific Settings

| Setting | Backend | Effect |
|---|---|---|
| `DXMT_ENABLE_NVEXT=1` | DXMT | Enables DLSS through MetalFX (requires NGX fix) |
| `D3DM_ENABLE_METALFX=1` | D3DMetal | Enables MetalFX upscaling |
| `WINEMSYNC=1` | All | Enables MSync (mutex synchronization) |
| `FINEWINE_METALFX_AUTO=1` | All | Automatic MetalFX upscaling based on render size |

## Backend Details

### DXMT (Direct3D 11 → Metal)

**Recommended for Endfield.** DXMT maps D3D11 calls almost 1:1 to Metal, avoiding the heavier abstraction D3DMetal adds.

**Key characteristics:**
- Thinnest translation layer → best performance
- Lower RAM use (~8–12 GB vs ~16 GB for D3DMetal)
- Full mod (EFMI) compatibility
- DLSS through MetalFX requires the NGX resource-parameter fix (see below)
- Does not use GPTK4/D3DMetal 4

**DXMT + `-force-d3d11` performance (October 2026, M4 Pro):**
- 120 FPS on Max settings with TAAU
- ~8–12 GB RAM usage
- Shader stutters less frequent than D3DMetal

**DLSS under DXMT: stock and patched builds**

| DXMT build | What to use |
|---|---|
| **Stock CrossOver 26.3 / DXMT 0.80** | **TAAU** or **AMD FSR3**. The FineWine Patcher updates Wine and MoltenVK but keeps the source CrossOver's DXMT modules, so patching alone leaves this bug in place. |
| **DXMT with the NGX fix** | DLSS upscaling has been tested working in Endfield's D3D11 path. Turn on the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings. |

> **Note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield. Use **TAAU** or **AMD FSR3** with it. A DXMT build with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

### D3DMetal (DirectX → Metal)

**Apple's Game Porting Toolkit (GPTK) backend.** D3DMetal 3.0 is bundled with CrossOver 26.3; GPTK4 upgrades it to 4.0.

**Key characteristics:**
- Supports DirectX 11 and 12
- DLSS upscaling served by MetalFX
- GPTK4 (macOS 27-era software) upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame generation, HDR)
- Higher RAM use (~16 GB)
- Lower FPS than DXMT (noticeably slower)

**GPTK4 installation (optional):**
1. Download Apple's "Evaluation environment for Windows games 4.x" DMG from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Apply via Patcher's **GPTK4 / D3DMetal** step or manually:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```python

> **Important:** GPTK4 upgrades only the D3DMetal payload; DXMT doesn't use it. On macOS 26, stay on the bundled D3DMetal 3.0.

### DXVK (DirectX → Vulkan → MoltenVK)

**Fallback path.** DirectX 10/11 → Vulkan → MoltenVK.

**Key characteristics:**
- Extra translation hop → more shader compilation stutter
- No DLSS support natively
- Vulkan renderer through MoltenVK (1.4.2+ fixes swapchain recreation bug)
- Works with FSR3 frame generation

**Vulkan renderer notes:**
- Game's Vulkan renderer runs through MoltenVK, not the bottle's D3DMetal setting
- Patched MoltenVK 1.4.2 (bundled by Patcher) fixes black window on FPS/V-Sync changes
- First Vulkan launch compiles shaders for ~10 minutes; subsequent launches faster
- No DLSS under Vulkan; game offers TAAU and AMD FSR3 instead

## Performance Considerations

### Memory Usage

| Backend | Typical RAM Use | Notes |
|---|---|---|
| **DXMT** | 8–12 GB | Lower due to thinner translation layer |
| **D3DMetal** | ~16 GB | Higher due to Metal 3/4 overhead |
| **DXVK** | 14–16 GB | Vulkan layer overhead |

### Frame Rate Targets (M4 Pro, Max settings)

| Backend | Expected FPS | Notes |
|---|---|---|
| **DXMT + `-force-d3d11`** | **~120 FPS** | Recommended; smooth and fast |
| **D3DMetal + `-force-d3d11`** | ~60 FPS | Works but slower |
| **D3DMetal + `-force-metal`** | ~45–60 FPS | Lower FPS than DXMT path |

### Memory-Constrained Macs (16 GB)

For 16 GB Macs, see [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md):

- **DXMT** uses ~8–12 GB → viable on 16 GB machines
- **D3DMetal** uses ~16 GB → at the limit; may hit memory-pressure freeze
- **Quit background apps** before launching (browsers, Discord, etc.)
- **Lower texture quality** first if large areas hitch or freeze
- **Cap frame rate at 60 FPS** for steadier pacing

## Troubleshooting

### Common Issues

#### White/Blank Screen After Game Update

**Symptom:** Game update resets renderer to DirectX 12 → white screen.

**Fix:** Run game in DirectX 11.

- Start with launcher's **Launch with DirectX 11** (dropdown next to Start)
- Or launch Unity with `-force-d3d11`

> **Warning:** Do not overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies. That breaks `unityplayer.dll` init (Windows error 1114).

#### DXMT Turns White After Changing Resolution/D-VSync

**Symptom:** CrossOver 26.3's Wine 11.0 leaves older macOS client surface behind when Endfield recreates its swapchain.

**Fix:** Use **Fullscreen Window** and avoid changing V-Sync. If V-Sync was saved in broken state:

```bash

# Patcher: Tools → Bottle Settings… → Reset V-Sync to On

# Terminal:

wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f
```text

#### Enabling DLSS Turns Scene Black

**Symptom:** `NGX: missing evaluation parameter Color` error.

**Fix:** Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. A DXMT build with the [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix can enable DLSS through MetalFX.

#### Vulkan: Black Window on FPS/V-Sync Change

**Symptom:** CrossOver's stock MoltenVK 1.2.10 has swapchain-recreation bug.

**Fix:** Use patched MoltenVK 1.4.2 (bundled by Patcher) or delete stale pipeline cache:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

#### Vulkan: Stretched Polygons (Bushes/Grass)

**Symptom:** Stale Vulkan pipeline cache after MoltenVK change.

**Fix:** Delete pipeline cache (see above). Only Vulkan renderer affected.

#### `unityplayer.dll` "Missing or Corrupt" (Error 1114)

**Symptom:** DLL-init failure, usually from swapping graphics DLLs or direct `Endfield.exe` launch.

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll` and launch through Gryphline launcher.

### Debug Logging

```bash

# Launcher path (supported):

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe

# Direct launch (unsupported, reference only):

./scripts/launch-endfield.sh

# With debug channels:

DEBUG=light ./scripts/launch-endfield.sh  # Light log
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log (heavy)
```sql

## Related Documentation

| Page | What it covers |
|---|---|
| [graphics-performance.md](../graphics-performance.md) | Backend selection, GPTK4, DLSS, performance targets |
| [technical.md](../technical.md) | Full architecture: Rosetta fixes, anti-cheat, module swap, graphics paths |
| [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md) | Memory-constrained Macs, settings, freeze recognition |
| [06-graphics-and-gptk.md](../project-information/06-graphics-and-gptk.md) | Research background on backends and GPTK |
| [installation.md](../installation.md) | Build, deploy, bottle creation, launch steps |
| [troubleshooting.md](../troubleshooting.md) | Common failures and fixes |
| [notproton.md](../notproton.md) | Steam/NotProton integration |
| [performance.md](../performance.md) | FPS targets per Mac tier |

## Summary

For **Arknights: Endfield** on FineWine:

1. **Best backend:** `DXMT` + `-force-d3d11`
2. **Second choice:** `D3DMetal` (with or without GPTK4)
3. **Avoid:** `DXVK` unless Vulkan-specific features are needed
4. **Memory management:** Quit background apps; lower texture quality first
5. **DLSS:** Use TAAU/FSR3 on stock DXMT; DLSS via MetalFX with NGX fix on patched DXMT

The graphics backend choice significantly impacts performance, memory usage, and mod compatibility. DXMT + `-force-d3d11` is the recommended configuration for Endfield, offering the best balance of FPS, RAM efficiency, and feature support.

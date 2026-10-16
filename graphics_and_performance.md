# Graphics & Performance

> **Last updated:** October 2026
> **Tested on:** Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, base M4 (16 GB)

---

## Table of Contents

1. [Quick Overview](#quick-overview)
2. [Graphics Backends](#graphics-backends)
3. [Recommended Configuration](#recommended-configuration)
4. [Performance by Hardware Tier](#performance-by-hardware-tier)
5. [In-Game Graphics Settings](#in-game-graphics-settings)
6. [Optimization Tips](#optimization-tips)
7. [Troubleshooting Graphics Issues](#troubleshooting-graphics-issues)
8. [The Vulkan Renderer (Experimental)](#the-vulkan-renderer-experimental)
9. [GPTK4 Integration (Optional Upgrade)](#gptk4-integration-optional-upgrade)
10. [DLSS under DXMT](#dlss-under-dxmt)
11. [Related Documentation](#related-documentation)

---

## Quick Overview

Arknights: Endfield runs on Apple Silicon through CrossOver's Wine, which translates Windows DirectX calls to Apple's Metal API. The graphics performance depends on three key factors:

| Factor | Impact |
|---|---|
| **Graphics Backend** | D3DMetal, DXMT, or DXVK — determines how DirectX maps to Metal |
| **Game Renderer** | The game's own API choice (DirectX 11, DirectX 12, or Vulkan) |
| **Hardware** | CPU, RAM, and cooling capacity |

> **Bottom line:** Use **DXMT + `-force-d3d11`** for the best results. This combination delivers ~120 FPS on max settings with ~8–12 GB RAM usage on an M4 Pro.

---

## Graphics Backends

CrossOver offers four graphics backends. Each translates DirectX to Metal (or Vulkan) in a different way:

### Backend Comparison

| Backend | API | How It Works | Performance | Mod Support | Notes |
|---|---|---|---|---|---|
| **DXMT** | DirectX 11 → Metal | Direct D3D11→Metal mapping | ⭐ **Best** | ✅ Working | **Recommended.** Smooth, fast, with GPTK4 |
| **D3DMetal** | DirectX 11/12 → Metal | Apple's GPTK framework | 🔶 Slower | ✅ Working | Works but lower FPS than DXMT |
| **DXVK** | DirectX 10/11 → Vulkan → Metal | Two-hop translation | 🔴 Slow | ❌ Fails | Heavy shader compilation stutter |
| **Wine (wined3d)** | DirectX → OpenGL | Wine's built-in 3D | 🔴 Broken | ❌ N/A | Fallback only |

### Selecting a Backend

To change the backend for the `Arknights Endfield` bottle:

1. Open **CrossOver** → select the **Arknights Endfield** bottle
2. Go to **Advanced Settings** → **Graphics**
3. Choose from: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`

The setting is stored in the bottle's `cxbottle.conf`:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt
DXMT_ENABLE_NVEXT = 1    # Enable DLSS (MetalFX) for DXMT
WINEMSYNC = 1            # Enable MSync
```yaml

> **Note:** `CX_ACTIVE_GRAPHICS_BACKEND` is the "active" key; `CX_GRAPHICS_BACKEND` is the "configured" key. Both should match for the setting to take effect.

---

## Recommended Configuration

### Optimal Setup (October 2026)

| Setting | Value | Why |
|---|---|---|
| **CrossOver Backend** | `dxmt` | Fastest D3D11→Metal translation |
| **Game Renderer** | DirectX 11 (`-force-d3d11`) | Only renderer that works reliably |
| **GPTK4** | v4 (Game Porting Toolkit 4) | **Highly recommended** — improves Metal shader compilation |
| **Upscaling** | **TAAU** or **AMD FSR3** | Stock DXMT 0.80 has an NGX bug that breaks DLSS |
| **MSync** | Enabled | Reduces input latency |

### Launch Command

```bash

# Using the launcher script (recommended)

./scripts/launch-endfield.sh

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### In the Gryphline Launcher

1. Open the launcher via **`Arknights Endfield.app`** (double-clickable alias)
2. Click the dropdown next to **Start**
3. Select **"Launch with DirectX 11"**

> ⚠️ The plain **Start** button uses the default renderer (Vulkan/DX12), which does **not** work. You must select "Launch with DirectX 11" from the dropdown.

---

## Performance by Hardware Tier

### Measured Performance (October 2026)

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| **M4 Pro / M3 Pro** (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **Base M1 / M2 / M3 / M4** (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air** (any chip) | ❌ **Not recommended** | — |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS.** Use **TAAU** or **AMD FSR3** on that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling via MetalFX. FineWine 1.2.3 alone does not install this DXMT fix.

> [!IMPORTANT]
> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior.

### ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

---

## In-Game Graphics Settings

### Recommended Settings (16 GB M4)

A starting point that was very playable:

| Setting | Value |
|---|---|
| Graphics Quality | *Very Low* (then customize) |
| Resolution | 1800×1169 fullscreen |
| FPS | 120, V-Sync off |
| Global & Teammate Skill Effects | *Low* |
| Shadow Quality | *Very Low* |
| **Texture Quality** | ***Medium*** |
| Volumetric Fog | Off |
| Volumetric Cloud | *Very Low* |
| Anisotropic | ×4 |
| Ambient Occlusion | *Very Low* |
| Scene / Ambient Details | *Low* |
| Vegetation Density | *Low* |
| Screen Space Reflections | Off |
| Image Enhancement | **NVIDIA DLSS → DLAA** |
| Sharpening | 0 |
| NVIDIA Reflex | On |
| Contact Shadows | On |

### Settings That Matter Most

| Lever | Cost on a Mac | Recommendation |
|---|---|---|
| **Texture Quality** | Main *memory* lever — textures live in unified memory | Low or Medium on 16 GB; drop it first if large areas hitch or freeze |
| **Shadows, Scene Details, Vegetation Density** | Add draw calls → work for the main thread (already the bottleneck) | Keep these low |
| **Resolution / Anti-aliasing** | GPU work; the GPU has headroom | Higher is fine; DLAA looks sharpest |
| **Chromatic Aberration** | Deliberate color-fringe blur | Turn it off — sharpens the image for free |
| **Frame Cap** | 120 is fine if it holds; 60 gives steadier pacing when it doesn't | Use 60 for stability |

> **The in-game "Device Load: Hardware overloaded" warning can be ignored:** the game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread.

---

## Optimization Tips

### Before Launching

1. **Close background applications** — browsers, Discord, chat apps, Creative Cloud, AI assistants. With them open the machine was deep in swap before the game got going.
2. **Use `-force-d3d11`** (or select "Launch with DirectX 11" in the Gryphline launcher). Vulkan is experimental and may introduce additional overhead.
3. **Set in-game resolution to 1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure if you experience VRAM-induced stutters.
4. **Enable MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).

### During Gameplay

- **Monitor swap usage:** `sysctl vm.swapusage` — if swap climbs past ~6 GB with free memory near zero, you're approaching the memory-pressure freeze.
- **Monitor per-thread CPU:** `ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"` — one thread at ~100% is normal (the Unity main thread under Rosetta).
- **Monitor GPU utilization:** `ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'`

### macOS Display Settings

- **Use "Default" size** (1512×982 on a 14") instead of "More Space" (1800×1169). Default maps 2:1 onto the Retina panel while "More Space" is stretched 1.68×, which looks soft — and Default is ~30% fewer pixels.
- **Keep High Resolution Mode OFF** — it renders a white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) and would quadruple the pixel count.

---

## Troubleshooting Graphics Issues

### DXMT: DLSS turns the scene black

**Symptom:** `NGX: missing evaluation parameter Color`

**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Fix:** Use **TAAU** or **AMD FSR3** instead of DLSS. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

### White / Blank Screen (very common after a game update)

**Cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3.

- DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- Vulkan needs a newer MoltenVK than CrossOver ships

**Fix:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to Start), or
- Launch Unity with `-force-d3d11`

> ⚠️ Do **not** fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

### Vulkan Mode: Black screen after changing FPS or V-Sync

**Cause:** CrossOver's MoltenVK doesn't survive the game recreating its swapchain.

**Fix:** Stop the game with:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python
Then install MoltenVK 1.4.2 or the patched one, or play in DirectX 11.

### Vulkan Mode: Bushes/grass render as odd, stretched polygons

**Cause:** The game's Vulkan pipeline cache is stale.

**Fix:** Delete the cache and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not.

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode renders a white screen

**Fix:** Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

### Black screen on later launches

**Fix:** Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gphline\sdk_data\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

---

## The Vulkan Renderer (Experimental)

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

### MoltenVK Versions

| Version | Status |
|---|---|
| **CrossOver's bundled (1.2.10)** | Renders, but black screen after swapchain recreation |
| **Stock MoltenVK 1.4.2** | Fixes the black screen; some remaining issues |
| **This repo's patched MoltenVK** | Fixes teleport hang, TAAU/FSR3 artifacts, and stutter |

To build the patched MoltenVK yourself: `scripts/build-moltenvk.sh` (needs full Xcode), then `scripts/package.sh` and `scripts/apply-modules.sh`.

### Launching in Vulkan Mode

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

### Known Vulkan Issues

| Issue | Workaround |
|---|---|
| Teleporting to Snowy Forest hangs the GPU (macOS kills WindowServer) | Play that area in DirectX 11 |
| Bushes/grass render as odd, stretched polygons | Delete `vulkan_pso_cache.bin` |
| A few pipelines fail to compile (`sampler` attribute out of bounds) | Upstream MoltenVK limitation; visible with `MVK_CONFIG_LOG_LEVEL=3` |

---

## GPTK4 Integration (Optional Upgrade)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.**

### What GPTK4 Provides

- **D3DMetal 4** (upgrades CrossOver's bundled D3DMetal 3.0)
- DirectX 12 → **Metal 4** (Apple's newest graphics API)
- MetalFX frame-generation and HDR support
- Better shader compilation and resource management

### Requirements

- **macOS 27 (beta)** + Metal 4
- On **macOS 26**, stay on the bundled D3DMetal 3.0

### Installing GPTK4

**Scripted (recommended):**

1. Mount the *"Evaluation environment for Windows games …"* DMG from Apple
2. Run:
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts

# Graphics & PerformanceThis guide covers graphics backend selection, renderer configuration, optional GPTK4 installation, and performance optimization for running **Arknights: Endfield** on Apple Silicon through the FineWine-patched CrossOver.

---

## Quick Reference

| Setting | Recommended Value |
|---------|-------------------|
| **Renderer** | DirectX 11 (`-force-d3d11`) |
| **Graphics Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling (Stock DXMT)** | TAAU or AMD FSR3 |
| **Upscaling (Patched DXMT)** | DLSS via MetalFX |
| **MSync** | Enabled |
| **GPTK4** | Optional (macOS 27+) |

---

## Renderer: DirectX 11 (Recommended) or Vulkan

### Why DirectX 11?

Arknights: Endfield is a **Unity IL2CPP** game that defaults to **Vulkan/DirectX 12**. However:

- **DirectX 12 fails** under CrossOver 26.3 — `vkd3d` cannot compile the game's DXIL/SM6 shaders, resulting in a white screen with `Cannot load DXIL conversion library`
- **DirectX 11 works** through the mature D3DMetal/DXMT translation path
- **Vulkan works** through MoltenVK (Vulkan → Metal), but requires MoltenVK 1.4.2+ to avoid swapchain recreation bugs

> **The in-game graphics settings have no API selector.** The plain **Start** button in the Gryphline launcher uses the default renderer (Vulkan/DX12). You **must** select **Launch with DirectX 11** from the dropdown next to Start, which passes `-force-d3d11`.

### Setting the Renderer

1. Open the Gryphline launcher from the patched CrossOver bottle
2. Click the **dropdown arrow** next to the **Start** button
3. Select **Launch with DirectX 11**

This persists in the game's preferences (`HKCU\Software\Gryphline\Endfield`). A game update can reset the renderer back to DirectX 12 — this is the most common cause when the white screen "comes back" after an update.

---

## The Vulkan Renderer

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

### MoltenVK Version Requirements

| Version | Status | Notes |
|---------|--------|-------|
| **CrossOver Stock (1.2.10)** | ❌ Broken | Black window after swapchain recreation (FPS/V-Sync change) — [KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722) |
| **Stock 1.4.2** | ✅ Works | Fixes swapchain bug. Three known issues remain ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)): Snowy Forest GPU hang, TAAU/FSR3 artifacts near Recycling Stations, stutter until pipeline cache builds |
| **Patched (this repo)** | ✅ Best | Fixes the three issues above. Bundled in FineWine Patcher from 1.1.0+. Build with `scripts/build-moltenvk.sh` (needs full Xcode) |

### Launching with Vulkan

```bash

# Direct launch (unsupported — can stop at black window on recent builds)

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

### Pipeline Cache Management

**After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the Vulkan pipeline cache:**

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The cache is compiled by the previous MoltenVK build and will produce corrupted rendering (stretched polygons, odd meshes) if reused. The game rebuilds it on next launch.

### Vulkan Performance (16 GB M4, CrossOver 26.2, Stock MoltenVK 1.4.2)

| Metric | Value |
|--------|-------|
| First launch shader compile | ~10 minutes |
| Subsequent launches | ~3–4 minutes |
| Frame pacing | Smoother than DX11 |
| GPU memory usage | ~50% of DX11 |
| Upscaling options | TAAU, AMD FSR3 (no DLSS) |
| FSR3 Frame Generation | Makes it slower |

Best tested settings: **FSR3 Native AA**, 60 FPS cap, Texture Quality High, Volumetrics off.

---

## Pick the Graphics Backend

Configure in CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Direct D3D11→Metal. Smooth, fast, GPTK4 synergy |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXMT** | *(none)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Recommended Configuration (October 2026)

```bash

# Bottle settings (set via create-bottle.sh or CrossOver GUI)

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1          # Enable DLSS/MetalFX (requires patched DXMT)
WINEMSYNC=1                  # MSync enabled
```text

### Backend-Specific `cxbottle.conf` Keys

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` (absent = Auto) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

> **AVX2** needs no setting — CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` on macOS 15+.

---

## Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** This repo cannot bundle it.

### When You Need GPTK4

- **macOS 27 (beta) + Metal 4**: GPTK4 upgrades D3DMetal 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame generation, HDR)
- **macOS 26**: CrossOver 26.3 bundles **D3DMetal 3.0** (GPTK 3.0 equivalent) — no action needed
- **DXMT path**: GPTK4 does **not** affect DXMT — DXMT has its own D3D11→Metal implementation

### Method 1: FineWine Patcher.app (Easiest)

1. Download **"Evaluation environment for Windows games 4.x"** DMG from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
2. Mount the DMG
3. In Patcher.app, enable **GPTK4 / D3DMetal** step during Automated Setup
4. Point it at the mounted DMG — it reads `redist/lib/external/` and installs into the patched copy

### Method 2: Scripted (swap-into-crossover.sh)

```bash

# Copy DMG's redist/lib/external to a persistent location

mkdir -p ~/Downloads/GPTK_4/redist/lib/external
ditto /Volumes/<GPTK_VOLUME>/redist/lib/external/ ~/Downloads/GPTK_4/redist/lib/external/

# Rebuild patched app with GPTK4

GPTK_DIR=~/Downloads/GPTK_4/redist/lib/external ./scripts/swap-into-crossover.sh
```bash

### Method 3: Manual

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Method 4: CXPatcher / Procyon (Graphics Only)

- [CXPatcher](https://github.com/italomandara/CXPatcher) — drag CrossOver in, enable "Integrate D3DMetal (GPTK)", point at DMG
- [Procyon](https://github.com/italomandara/Procyon) — successor with GPTK4 support

> **Note:** These tools patch **graphics only**. You still need FineWine's Wine-module swap for anti-cheat. Apply both to the same CrossOver copy.

### Caveats

- GPTK4 requires **macOS 27 (beta)** + Metal 4. On macOS 26, stay on bundled D3DMetal 3.0
- Keep `-old` / `external.cxorig` backups — revert with `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh`
- Apple Silicon only; Rosetta 2 required

---

## DLSS Compatibility: Stock vs. Patched DXMT

### The Problem

CrossOver 26.3 bundles **DXMT 0.80**, which has an NGX resource-parameter bug:

- Game stores input textures via `SetVoidPointer`
- `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource*`
- Missing conversion in `castable()` → lookup fails → `NGX: missing evaluation parameter Color` → **black scene**

### Solutions

| DXMT Build | Upscaling Options |
|------------|-------------------|
| **Stock CrossOver 26.3 (DXMT 0.80)** | TAAU, AMD FSR3 only |
| **DXMT with [NGX fix](https://github.com/3Shain/dxmt/pull/235)** | DLSS via MetalFX ✅ |

> FineWine 1.2.3 **does not** ship the DXMT fix — it preserves the source CrossOver's DXMT modules. Follow upstream PR and CrossOver release notes for inclusion.

### Enabling DLSS (When Fixed)

1. Bottle: Enable **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`)
2. In-game: Select **DLSS** in graphics settings

---

## Performance Notes

### Reference Hardware (M4 Pro, 24 GB, macOS 27.0)

| Configuration | Expected FPS |
|---------------|--------------|
| **Max Settings, DXMT + `-force-d3d11` + TAAU** | **~120 FPS** |
| Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core), 24 GB, capped 60 FPS | 45–60 FPS |
| 16 GB Macs (any chip), Medium/Low, DXMT + TAAU | 45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — no active cooling |

### Bottleneck Analysis

Gameplay is **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — VMProtect obfuscation dramatically increases unique instruction blocks
2. **Unity IL2CPP single-threaded render dispatch** — main thread pegs at ~100% sustained
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes with OS/game for same RAM pool

### Thermal Behavior

- Expect **~90 °C** under sustained play on actively cooled machines (MacBook Pro, Mac Studio, Mac mini)
- Apple Silicon chips operate up to 100–105 °C before hard throttling
- **MacBook Air is OFF-LIMITS** — severe thermal throttling causes stuttering/freezes

### Optimization Tips

| Action | Impact |
|--------|--------|
| Close browsers, Discord, heavy apps | Frees unified memory, reduces swap pressure |
| Use `-force-d3d11` (Launch with DirectX 11) | Required for DX11 path |
| Set resolution to 1080p or 70–80% render scale | Reduces GPU memory pressure |
| Enable **MSync** in bottle settings | Already configured by `create-bottle.sh` |
| Cap FPS at 60 (in-game or `D3DM_MAX_FPS=60`) | Steadier pacing, lower heat on 8-core chips |

### 16 GB Macs: Memory Is the Limit

On 16 GB unified memory, the game's GPU allocations share the same pool as everything else. See **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** for:

- Measured memory/CPU/GPU behavior
- The **memory-pressure freeze** (swap >6 GB, free memory ~0, sound plays but picture freezes)
- Settings that play well (Texture Quality = main memory lever)
- Vulkan renderer as lower-memory alternative (~50% GPU memory of DX11)

---

## Troubleshooting Graphics Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen after game update** | Renderer reset to DirectX 12 | Select **Launch with DirectX 11** in launcher dropdown |
| **DLSS enabled → black screen, `NGX: missing evaluation parameter Color`** | Stock DXMT 0.80 NGX bug | Use TAAU/FSR3; wait for DXMT fix |
| **Vulkan: logged out after Snowy Forest teleport** | GPU hang kills WindowServer | Use patched MoltenVK (Patcher bundles it) or play area in DX11 |
| **Vulkan: bushes/grass as stretched polygons** | Stale `vulkan_pso_cache.bin` | Delete cache, let game rebuild |
| **`unityplayer.dll` error 1114 (missing/corrupt)** | Swapped D3D DLLs or direct launch without launcher | Restore stock `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher |
| **High Resolution Mode → white screen** | Known issue [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2) | Leave **High Resolution Mode OFF** |
| **Black screen on later launches** | Corrupted game registry/settings | Delete `HKCU\Software\Gryphline\Endfield` via `regedit` in bottle |

---

## Metal Performance HUD

View real-time FPS, frame timing,

# Graphics & Performance

## Overview

This page covers the graphics backends and performance optimization options for running **Arknights: Endfield** on Apple Silicon Macs through the patched CrossOver Wine environment.

## Recommended Configuration

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

> **Important:** GPTK4 is not a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

## Graphics Backends

CrossOver 26+ supports four different graphics backends for DirectX 11 applications:

### D3DMetal (Default)

- **Path:** DirectX 11/12 → Metal directly
- **Implementation:** Apple's D3DMetal framework (part of Game Porting Toolkit)
- **Pros:** Native Metal translation, good performance with GPTK4
- **Cons:** Higher CPU overhead, shim-based implementation

### DXMT (Recommended)

- **Path:** DirectX 11 → Metal directly
- **Implementation:** Open-source D3D11→Metal translation layer
- **Pros:** Thinner translation layer, better performance, full native implementation
- **Cons:** Requires `-force-d3d11` launch flag

### DXVK

- **Path:** DirectX 10/11 → Vulkan → MoltenVK → Metal
- **Implementation:** Vulkan-based translation
- **Pros:** Broad compatibility
- **Cons:** Extra translation hop, no DLSS support

### Wine (wined3d)

- **Path:** Software rendering through Wine's built-in implementation
- **Pros:** Always available fallback
- **Cons:** Significantly slower, not recommended for gaming

## Setting the Backend

In CrossOver:

1. Select the **Arknights Endfield** bottle
2. Go to **Advanced Settings → Graphics**
3. Choose your preferred backend from the dropdown

Or via command line:
```bash
export CX_GRAPHICS_BACKEND=dxmt
```bash

## DirectX 11 Requirement

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, which doesn't work well under CrossOver 26.3:

- **DX12** fails with `Cannot load DXIL conversion library` (shader compilation errors)
- **Vulkan** needs a newer MoltenVK than CrossOver ships

**Fix:** Launch with `-force-d3d11` flag or select "Launch with DirectX 11" in the Gryphline launcher's dropdown next to the Start button.

## Installing GPTK4 (Optional)

Apple's Game Porting Toolkit 4 upgrades D3DMetal from version 3.0 to 4.0, offering DirectX 12 → Metal 4 translation and HDR support.

### 1. Download from Apple

Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) and download "Evaluation environment for Windows games 4.x".

### 2. Apply to Your Patched CrossOver

**Scripted (Recommended):**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual:**
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Performance Optimization

### Hardware Requirements

- **Mac:** Apple Silicon (M-series)
- **macOS:** 15 (Sequoia) or newer
- **Cooling:** MacBook Air is OFF-LIMITS (no active cooling)

### Expected Performance

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45-60 FPS |

### Optimization Tips

1. **Close background applications** before launching
2. Use `-force-d3d11` launch flag
3. Set in-game resolution to 1080p or use 70-80% render scale
4. Enable **MSync** in bottle settings
5. Monitor thermal performance (expect ~90°C under load)

## DLSS Compatibility

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build.

For DLSS support, use DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).

## Vulkan Renderer (Experimental)

The game's Vulkan renderer runs through MoltenVK (Vulkan → Metal):

- **CrossOver's bundled MoltenVK (1.2.10)** has a swapchain recreation bug
- **Stock MoltenVK 1.4.2** fixes the black screen issue
- **Patched MoltenVK** from this project fixes additional issues

Launch with:
```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

## Troubleshooting Graphics Issues

### White/Blank Screen After Game Update

The game may reset its renderer to Vulkan or DirectX 12. **Fix:** Run in DirectX 11 mode with `-force-d3d11`.

### Vulkan Mode Black Screen After FPS/V-Sync Change

CrossOver's MoltenVK doesn't survive swapchain recreation. Stop with:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python

### Vulkan Pipeline Cache Issues

After updating patched MoltenVK, delete the pipeline cache:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### High Resolution Mode Issues

Leave High Resolution Mode off (causes white screen - see [Issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](technical.md) - Deep dive into graphics translation
- [Troubleshooting Guide](troubleshooting.md) - Common issues and solutions

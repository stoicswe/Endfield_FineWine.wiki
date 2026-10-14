# Graphics & Performance

## Overview

This document provides comprehensive guidance on graphics configuration and performance optimization for running **Arknights: Endfield** on Apple Silicon Macs through the patched CrossOver Wine environment.

## Running Endfield in DirectX 11

### Why DirectX 11?

Endfield defaults to Vulkan/DX12, which fails under CrossOver 26.3:
- **DX12** → `vkd3d` cannot compile the game's DXIL shaders → white screen
- **Vulkan** → requires a newer MoltenVK than CrossOver ships

**Solution:** Force DirectX 11 mode using the `-force-d3d11` launch flag.

### How to Enable DirectX 11

**From the Gryphline launcher (recommended):**
1. Open `CrossOver_Endfield_Patch`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the dropdown next to the Start button → **"Launch with DirectX 11"**

**Or launch `Endfield.exe` directly:**
```bash
./scripts/launch-endfield.sh
```bash

The script automatically adds the `-force-d3d11` flag.

## Graphics Backends

CrossOver supports multiple graphics backends. Choose based on your needs:

### Recommended: DXMT (DirectX Metal Translation)

**Best overall performance** for DirectX 11 titles.

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** |

### Alternative: D3DMetal (Game Porting Toolkit)

Apple's official DirectX-to-Metal translation layer.

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `d3dmetal` |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | DLSS via MetalFX (spoofed NVIDIA adapter) |

### Experimental: Vulkan Renderer

Requires patched MoltenVK. See [Experimental Vulkan Renderer](#experimental-the-vulkan-renderer) section.

## ⚠️ Critical: NVIDIA DLSS Causes Black Screen

**Do NOT enable NVIDIA DLSS** in the in-game graphics settings when using DXMT — it causes a complete black screen/broken 3D rendering.

**Safe upscaling options:**
- **TAAU** (Temporal Anti-Aliasing Upscaling) — built into the engine
- **AMD FSR3** (FidelityFX Super Resolution 3) — shader-based, works on any GPU

## Installing GPTK4 (Optional)

Apple's Game Porting Toolkit 4 upgrades the bundled D3DMetal 3.0 → 4.0.

### Requirements

- macOS 27 (beta) or newer
- Apple Developer account (free account typically sufficient)

### Download

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Download **"Evaluation environment for Windows games 4.x"**
3. Mount the DMG file

### Apply to Patched CrossOver

**Scripted (recommended):**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual method:**
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null
xattr -dr com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Performance Optimization Tips

### Memory Management

- Close browsers, Discord, and other heavy background apps before launching
- Endfield is **CPU and RAM bound**, not GPU bound
- Unified memory means GPU VRAM allocations (5-6 GB) compete with system RAM

### Frame Rate Targets

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45-60 FPS |

### MacBook Air Warning

**MacBook Air is OFF LIMITS** — no active cooling. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling.

## Experimental: The Vulkan Renderer

The game's Vulkan renderer runs through MoltenVK (Vulkan → Metal).

### Requirements

- Patched MoltenVK 1.4.2 or newer
- Launch with `GFXARGS=-force-vulkan`

### Launch Command

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

### Known Issues

- **Black screen after FPS/V-Sync changes** — force quit with:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python
- **GPU hang in Snowy Forest** — macOS may kill WindowServer
- **Pipeline cache corruption** — delete cache file:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

## Backend Selection in CrossOver

### Via GUI

1. Open CrossOver
2. Select the **Arknights Endfield** bottle
3. Go to **Advanced Settings → Graphics**
4. Choose backend: **D3DMetal**, **DXMT**, or **DXVK**

### Via Configuration File

Edit `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf`:
```ini
"CX_GRAPHICS_BACKEND" = "dxmt"
"CX_ACTIVE_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
```text

## Performance on 16 GB Macs

See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed measurements and settings that work well on memory-constrained systems.

## Troubleshooting Graphics Issues

### White / Blank Screen

- **Cause:** Game reset to Vulkan/DX12 after update
- **Fix:** Run in DirectX 11 mode (`-force-d3d11`)

### High Resolution Mode Issues

- **Symptom:** White screen
- **Fix:** Leave High Resolution Mode off (known issue #2)

### Black Screen on Later Launches

- **Workaround:** Delete game registry data and log in again:
  - `HKCU\Software\Gryphline\Endfield`
  - `HKCU\Software\Gryphline\sdk_data\...`

## Related Documentation

- [Installation & Setup](installation.md) — Complete setup guide
- [Troubleshooting](troubleshooting.md) — Common issues and solutions
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained optimization
- [Technical Architecture](technical.md) — Deep dive into the implementation

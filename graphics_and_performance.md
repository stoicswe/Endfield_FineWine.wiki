# Graphics & Performance

Optimizing Arknights: Endfield for the best visual experience and performance on Apple Silicon Macs through the patched CrossOver Wine setup.

> **Note:** The anti-cheat compatibility fixes get Endfield past ACE; this guide focuses on making it render well and run smoothly. For technical background on graphics backends and Endfield's engine, see [06-graphics-and-gptk.md](../06-graphics-and-gptk.md). For memory-constrained Mac specifics, see [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md).

## DirectX 11 is Required for Proper Rendering

**Critical:** Endfield must run in DirectX 11 mode. The game defaults to Vulkan/DirectX 12, which fail under CrossOver 26.3:

- **DirectX 12:** Fails with `vkd3d` errors (`Cannot load DXIL conversion library`) → white/blank screen
- **Vulkan (stock):** Renders initially but goes black after swapchain recreation (FPS/V-Sync changes)
- **DirectX 11:** Uses the mature D3DMetal/DXMT path → renders correctly

**To enable DirectX 11:**
1. Launch via Gryphline launcher → dropdown next to Start → **"Launch with DirectX 11"**
2. Or launch directly with `-force-d3d11` flag:
   ```bash
   ./scripts/launch-endfield.sh

# or

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Warning:** A game update can reset the renderer back to Vulkan/DX12 → white screen returns. Re-select DirectX 11 in launcher/graphics settings.

## Graphics Backend Selection

CrossOver Advanced Settings expose five per-bottle backends: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`

### Recommended: D3DMetal

- **Path:** DirectX 11/12 → Metal (direct translation)
- **Benefits:**
  - Lowest latency (no intermediate hops)
  - Supports DLSS-via-MetalFX frame generation
  - With GPTK4: DX12 → Metal 4 (fastest path)
- **Best for:** Most users seeking optimal performance and image quality

### Alternative: DXMT

- **Path:** DirectX 11 → Metal (open-source translation layer)
- **Benefits:**
  - Excellent DX11 performance
  - Supports DLSS/MetalFX toggle
  - Lower CPU overhead than D3DMetal for DX11 titles
- **Best for:** Users prioritizing DX11 compatibility with good performance

### Avoid: DXVK/Wine (wined3d)

- **DXVK Path:** DirectX 10/11 → Vulkan → MoltenVK → Metal
  - Extra hops increase latency
  - No DLSS support
  - Higher GPU memory usage
- **wined3d:** Software renderer → very poor performance (avoid entirely)

### Backend Configuration

The GUI stores settings in `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf`:

| GUI Setting | Config Key | Values |
|-------------|------------|--------|
| Graphics Backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` (absent = Auto) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

**Recommended configuration** (set via `create-bottle.sh` or manually):
```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal
D3DM_ENABLE_METALFX = 1
WINEMSYNC = 1
```python

## Installing GPTK4 (Optional Upgrade)

CrossOver 26.3 bundles D3DMetal 3.0 (equivalent to GPTK 3.0). Apple's Game Porting Toolkit 4 upgrades this to D3DMetal 4.0 with MetalFX frame generation and HDR support.

> **Important:** GPTK4 is evaluation-only software from Apple. You must download it yourself and cannot redistribute it.

### Installation Steps

1. **Download from Apple:**
  - Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Sign in with Apple ID (free Developer account sufficient)
  - Download **"Evaluation environment for Windows games 4.x"**
  - Mount the DMG (appears under `/Volumes/`)

2. **Apply to patched CrossOver copy:**
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
   
   For repeated use, copy the folder:
   ```bash
   cp -r "/Volumes/<mounted GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/

# Then:

   GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

3. **Verify installation:**
   ```bash
   codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app" && echo "patched app verifies"
```bash

### Caveats

- Requires macOS 27 (beta) or later + Metal 4
- On macOS 26, use bundled D3DMetal 3.0 (no action needed)
- Keep `-old` backups for easy revert: `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh`

## Performance Optimization

### General Tips

- **Close background apps:** Browsers, Discord, Creative Cloud, etc. consume unified memory
- **Use `-force-d3d11`:** Vulkan introduces additional overhead and instability
- **Enable MSync:** Reduces stutter via Mach-semaphore synchronization (enabled by default in bottle)
- **Monitor resources:** Use Activity Monitor or `top` to track memory/CPU usage

### Resolution & Quality Settings

| Setting | Recommendation | Impact |
|---------|----------------|--------|
| **Render Scale** | 70-80% (if experiencing stutters) | Reduces GPU memory pressure |
| **Resolution** | 1080p or native "More Space" | Balance clarity vs. performance |
| **Texture Quality** | Medium (16GB Macs), Low (8GB Macs) | Primary memory lever |
| **Shadow Quality** | Very Low/Low | Reduces draw calls (CPU-bound) |
| **Volumetric Effects** | Off/Very Low | Major memory saver |
| **DLSS** | Enabled (via MetalFX) | Upscales with minimal performance cost |
| **Frame Cap** | 60 FPS (if unstable), 120 FPS (if stable) | Prevents GPU spikes |

### Memory-Pressure Freeze (16GB Macs)

On memory-constrained systems:
- **Symptom:** Sound continues but画面 freezes during area transitions
- **Cause:** Unified memory exhaustion → swap pressure → main thread stall
- **Prevention:**
  1. Quit all non-essential apps before launching
  2. Start with Low/Very Low settings
  3. Gradually increase Texture Quality first (least CPU impact)
  4. Monitor swap usage: `sysctl vm.swapusage`
  5. If swap > 6GB with near-zero free memory → reduce settings immediately

## Experimental: Vulkan Renderer

Vulkan can work with newer MoltenVK versions but requires manual setup:

### Requirements

- MoltenVK 1.4.2+ (fixes swapchain recreation black screen)
- Patched MoltenVK from `patches/moltenvk` (fixes Snowy Forest GPU hang)

### Installation

```bash

# Build patched MoltenVK

./scripts/build-moltenvk.sh

# Install into patched CrossOver

./scripts/package.sh
./scripts/apply-modules.sh
```bash

### Launching

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

### Settings that Work Best (Vulkan)

- Graphics Quality: Custom
- Resolution: 1800×1169 fullscreen
- FPS: 60, V-Sync: off
- Texture Quality: High (Vulkan uses ~half GPU memory of DX11)
- Volumetric Cloud: Very Low
- Image Enhancement: AMD FSR3 → Native AA
- Frame Generation: Off (reduces performance)

> **Note:** Vulkan lacks DLSS; use FSR3 or native AA instead. Vulkan may feel smoother than DX11 but uses different memory characteristics.

## Troubleshooting Graphics Issues

| Symptom | Cause | Solution |
|---------|-------|----------|
| White/blank screen after launch | Game reset to Vulkan/DX12 | Select "Launch with DirectX 11" in launcher |
| Black screen after FPS/V-Sync change | Stock MoltenVK swapchain bug | Upgrade to MoltenVK 1.4.2+ or use DX11 |
| GPU hang in Snowy Forest | MoltenVK timeout issue | Use patched MoltenVK or play area in DX11 |
| `unityplayer.dll` error 1114 | Incorrect graphics DLL override | Restore stock `d3d11/d3d12/dxgi.dll`, launch via launcher |
| Stutter until pipeline cache built | First-time shader compilation | Wait 5-10 minutes; subsequent launches faster |
| Low FPS despite GPU headroom | CPU bottleneck (Rosetta + IL2CPP) | Lower settings affecting draw calls (Shadows, Scene Details) |

## Performance Benchmarks

Tested on Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3:

| Settings | Expected FPS | Notes |
|----------|--------------|-------|
| Medium, 100% render scale | ~60 FPS | CPU/RAM bound, not GPU limited |
| Low, 70% render scale | ~80 FPS | Good for 16GB Macs |
| Very Low, 60% render scale | ~100 FPS | Maximum achievable on M-series |

> **Important:** Performance is predominantly CPU and RAM bound due to Rosetta 2 translation overhead and Unity IL2CPP single-threaded render dispatch. GPU upgrades yield diminishing returns once basic settings are met.

## Related Documentation

- [Installation Guide](../installation.md) - Full setup instructions
- [Troubleshooting Guide](../troubleshooting.md) - Common issues and fixes
- [16GB Mac Performance](../14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Graphics Technical Background](../06-graphics-and-gptk.md) - Backend deep dive
- [Technical Architecture](../technical.md) - Under-the-hood explanation

*Last updated: September 2026*

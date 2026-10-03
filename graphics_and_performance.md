# Graphics & Performance

Understanding the graphics backends and performance characteristics is essential for getting the best experience running Arknights: Endfield on Apple Silicon Macs through the patched CrossOver Wine build.

## Graphics Backends Overview

Endfield can utilize several graphics translation paths through CrossOver, each with different performance characteristics and compatibility levels:

### DirectX 11 → D3DMetal (Recommended)

The most stable and performant path for Endfield on macOS. This route:
- Uses Apple's Game Porting Toolkit (GPTK) D3DMetal framework
- Provides direct translation of DirectX 11 calls to Metal
- Supports MetalFX upscaling (spoofed as NVIDIA DLSS)
- Maintains stable frame times with minimal overhead
- Works reliably with the patched Wine build

### DirectX 11 → DXMT

An alternative path using the open-source DXMT translation layer:
- Full native D3D11→Metal implementation
- Good compatibility with modding frameworks like ReShade
- May offer better performance in some scenarios
- Requires forcing DirectX 11 in-game

### DirectX 11 → DXVK → MoltenVK

A two-hop Vulkan-based path:
- DirectX 11 → Vulkan (DXVK) → Metal (MoltenVK)
- Introduces additional translation overhead
- No DLSS/MetalFX support
- Generally less performant than direct D3DMetal path

### Vulkan → MoltenVK (Experimental)

Direct Vulkan rendering through MoltenVK:
- Requires newer MoltenVK than CrossOver bundles by default
- Can offer smoother frame pacing in some cases
- Prone to swapchain recreation issues (black screen after FPS/V-Sync changes)
- No DLSS support
- See [Experimental Vulkan Renderer](#experimental-the-vulkan-renderer) for details

## ⚠️ Run Endfield in DirectX 11 (Mandatory for Stability)

**Critical:** Endfield must be forced to run in DirectX 11 mode regardless of which graphics backend you select in CrossOver. The game defaults to Vulkan/DirectX 12, which have significant issues under CrossOver:

- **DirectX 12:** Fails with `Cannot load DXIL conversion library` error (vkd3d can't compile game's DXIL/SM6 shaders)
- **Vulkan (stock):** Suffers from swapchain recreation bugs causing black screens after FPS/V-Sync changes
- **DirectX 11:** Uses the mature D3DMetal/DXMT path and renders correctly

To force DirectX 11:
1. **Recommended:** Use the Gryphline launcher's dropdown next to Start → **"Launch with DirectX 11"** (adds `-force-d3d11`)
2. **Alternative:** Launch `Endfield.exe` directly with `-force-d3d11` flag
3. **Script helper:** Use `./scripts/launch-endfield.sh` which automatically adds the flag

> **Note:** The plain Start button in the launcher uses the game's default Vulkan renderer and will result in a white/blank screen.

## Selecting a Graphics Backend in CrossOver

Configure your bottle's graphics backend through CrossOver's interface:

1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the **"Arknights Endfield"** bottle
3. Click **"Bottle Settings"** → **"Graphics"**
4. Choose from:
  - **D3DMetal** (recommended) - DirectX 11/12 → Metal
  - **DXMT** - DirectX 10/11 → Vulkan → MoltenVK
  - **DXVK** - DirectX 10/11 → Vulkan → MoltenVK
  - **Wine (wined3d)** - Software fallback (not recommended)

Also enable these performance-enhancing options:
- **DLSS (MetalFX)** - Available with D3DMetal and DXMT backends
- **MSync** - Mach-semaphore synchronization for reduced input lag

These settings correspond to the following keys in `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf`:
- `CX_GRAPHICS_BACKEND` - `d3dmetal`, `dxmt`, `dxvk`, or `wined3d`
- `D3DM_ENABLE_METALFX` - `1` to enable DLSS via MetalFX
- `DXMT_ENABLE_NVEXT` - `1` to enable DLSS via MetalFX (DXMT)
- `WINEMSYNC` - `1` to enable MSync

## Installing GPTK4 (Optional Performance Upgrade)

Apple's Game Porting Toolkit 4 (GPTK4) provides D3DMetal 4.0, offering:
- DirectX 12 → Metal 4 translation (vs. Metal 3 in bundled D3DMetal 3.0)
- MetalFX frame generation
- HDR support
- Potential performance improvements on newer Macs

> **Important:** GPTK4 is evaluation-only software from Apple. You must download it yourself and agree to Apple's terms. This project does not bundle or redistribute GPTK4.

### Manual Installation

1. Download GPTK4 from [Apple's developer site](https://developer.apple.com/games/game-porting-toolkit/)
  - Look for **"Evaluation environment for Windows games 4.x"** DMG
2. Mount the DMG and note the volume name
3. Apply GPTK4 to your patched CrossOver copy:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

4. The script will:
  - Replace D3DMetal.framework and libd3dshared.dylib in your patched app
  - Preserve Apple's original signatures
  - Re-seal the bundle with an ad-hoc signature
  - Verify the package before completion

### Using FineWine Patcher.app

The [FineWine Patcher.app](../patcher-app/README.md) can automate this process:
1. Mount the GPTK4 DMG
2. Launch FineWine Patcher.app
3. Enable the optional **"GPTK4 / D3DMetal"** step
4. The patcher will read from your mounted DMG and apply it to the patched app

> **Note:** GPTK4 requires macOS 27.0 or newer. On macOS 26.x, stick with the bundled D3DMetal 3.0.

## Performance Characteristics

### CPU-Bound Workload

Endfield performance on Apple Silicon is primarily limited by:
1. **Rosetta 2 JIT overhead** - Continuous translation of x86_64 to ARM64
2. **Unity IL2CPP single-threaded render dispatch** - Main thread saturation
3. **Unified memory pressure** - GPU and system RAM sharing the same pool

### Expected Performance (M4 Pro, 24GB RAM, macOS 27.0)

| Setting | Expected FPS | Notes |
|---------|--------------|-------|
| Medium, 100% render scale | ~60 FPS | Stable gameplay experience |
| Low, 100% render scale | ~75-85 FPS | For higher refresh rate monitors |
| Medium, 80% render scale | ~65-70 FPS | Reduces GPU memory pressure |

### Thermal Behavior

- Expect sustained CPU utilization near 100% on at least one core
- Temperatures typically reach ~90°C under load (normal for Apple Silicon)
- Active cooling is required - **MacBook Air is not suitable** due to lack of fans

### Memory Considerations

- Game allocates 5-6 GB for GPU VRAM
- Unified memory means this competes directly with system RAM
- On 16GB systems, memory pressure becomes the primary limiting factor
- See [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md) for 16GB-specific guidance

## Experimental: The Vulkan Renderer

While not recommended for general use, the Vulkan renderer can be enabled for testing:

### Requirements

- MoltenVK 1.4.2 or newer (to fix swapchain recreation issues)
- This repo's patched MoltenVK recommended for best stability
- Accept that this path is experimental and may have issues

### Installation

1. Build patched MoltenVK:
   ```bash
   ./scripts/build-moltenvk.sh
   ./scripts/package.sh
   ./scripts/apply-modules.sh
```bash
2. Or install stock MoltenVK 1.4.2+ manually

### Launching

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```javascript

### Known Issues & Workarounds

| Issue | Symptoms | Solution |
|-------|----------|----------|
| Black screen after FPS/V-Sync change | Window goes black, game unresponsive | Use MoltenVK 1.4.2+ or restart with `wineserver -k` |
| GPU hang in Snowy Forest | System logs you out, WindowServer restart | Play that area in DirectX 11 |
| Stretched polygons/bushes | Incorrect mesh rendering | Delete `vulkan_pso_cache.bin` and let game rebuild |
| Shader compilation errors | `sampler attribute parameter out of bounds` | Usually harmless; affects unused material permutations |

### Performance Notes (Vulkan)

- Often smoother frame pacing than DirectX 11
- Uses approximately half the GPU memory of D3DMetal path
- No DLSS/MetalFX support (uses TAAU/AMD FSR3 instead)
- FSR Frame Generation typically reduces performance
- Best settings: Texture Quality High, FPS 60, V-Sync off

## Troubleshooting Graphics Issues

### White/Blank Screen

**Cause:** Game reset to Vulkan/DirectX 12 renderer after update  
**Solution:** Force DirectX 11 via launcher dropdown or `-force-d3d11` flag

### Black Screen After Changing Settings (Vulkan)

**Cause:** MoltenVK swapchain recreation bug  
**Solution:**
1. Upgrade to MoltenVK 1.4.2+
2. Or use this recovery command:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
   CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

### Missing/Corrupt unityplayer.dll (Error 1114)

**Cause:** Manually overwriting CrossOver's graphics DLLs  
**Solution:**
1. Restore default DLLs from stock CrossOver:
   ```bash
   cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/

# Repeat for d3d12.dll and dxgi.dll as needed

```text
2. Always launch via Gryphline launcher, not Endfield.exe directly

### Poor Performance Despite Settings

**Cause:** Background applications consuming unified memory  
**Solution:**
1. Quit browsers, Discord, and other memory-intensive apps
2. Check memory pressure with `memory_pressure | tail -1`
3. Consider lowering Texture Quality first on 16GB systems

## Related Documentation

- [Installation Guide](../installation.md) - Complete setup instructions
- [Performance Specs](../performance.md) - Hardware specs and real-world benchmarks
- [16GB Mac Performance](../14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Troubleshooting Guide](../troubleshooting.md) - Common issues and solutions
- [Technical Architecture](../technical.md) - Deep dive into how it works under the hood
- [Launch Scripts](../scripts/README.md) - Reference for helper scripts

## Best Practices for Optimal Experience

1. **Always use DirectX 11** - Non-negotiable for stable rendering
2. **Enable MSync** - Reduces input lag without significant performance cost
3. **Use DLSS/MetalFX** - When available, provides excellent quality/performance balance
4. **Monitor memory pressure** - Especially important on 16GB systems
5. **Close background apps** - Free up unified memory for the game
6. **Keep your patched build updated** - Graphics improvements are frequently added
7. **Test different backends** - DXMT may work better for specific modding setups
8. **Adjust render scale** - Before lowering texture quality, try 80-90% render scale
9. **Use DLAA for sharpest image** - Native-resolution AA often looks best
10. **Monitor temperatures** - Ensure adequate cooling during extended sessions

By following these guidelines and understanding the graphics backend options, you can achieve the best possible balance of visual quality and performance when running Arknights: Endfield on your Apple Silicon Mac through the Endfield_FineWine patched CrossOver build.

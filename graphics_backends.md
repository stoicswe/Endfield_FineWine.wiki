# Graphics Backends

Endfield_FineWine supports multiple graphics backends for translating DirectX calls to Apple's Metal API on Apple Silicon Macs. Understanding the differences between these backends is crucial for optimizing performance, compatibility, and visual quality when running Arknights: Endfield.

## Overview

The project provides access to three primary graphics backends through CrossOver's bottle configuration:

1. **D3DMetal** - Apple's Game Porting Toolkit translation layer (DirectX → Metal)
2. **DXMT** - DirectX-to-Metal translation layer (3Shain/dxmt)
3. **DXVK** - DirectX-to-Vulkan translation layer, combined with MoltenVK (DirectX → Vulkan → Metal)

Each backend has distinct characteristics affecting performance, compatibility, and feature support. The optimal choice depends on your hardware, macOS version, and specific needs regarding upscaling technologies like DLSS.

## Backend Comparison

| Backend | Translation Path | DLSS Support | Performance | Memory Usage | Mod Compatibility | Notes |
|---------|------------------|--------------|-------------|--------------|-------------------|-------|
| **DXMT** | DirectX 11 → Metal | Via MetalFX (with NGX fix) | ⭐ Best | Low (8-12 GB) | ✅ Excellent | **Recommended** for most users |
| **D3DMetal** | DirectX 11/12 → Metal | Via MetalFX | 🔶 Good | High (~16 GB) | ✅ Good | Apple's official solution |
| **DXVK** | DirectX 11 → Vulkan → Metal | ❌ Not supported | 🔴 Poor | Medium | ❌ Limited | Primarily for troubleshooting |

### Key Differences

- **DXMT** provides the most direct translation path from DirectX 11 to Metal, resulting in lower overhead and better performance
- **D3DMetal** uses Apple's proprietary translation layer, which adds some CPU overhead but offers broader DirectX version support
- **DXVK** introduces an additional Vulkan translation step, increasing overhead and reducing performance

## Detailed Backend Information

### DXMT (DirectX-to-Metal)

DXMT is an open-source translation layer that converts DirectX 11/10 calls directly to Metal API calls. It's the recommended backend for Arknights: Endfield due to its performance characteristics and direct translation approach.

#### Characteristics

- **Translation Path**: DirectX 11 → Metal (single hop)
- **Performance**: Highest FPS, lowest CPU overhead
- **Memory Usage**: Significantly lower than D3DMetal (typically 8-12 GB vs 16 GB)
- **DLSS Support**: Available through MetalFX when the NGX resource-parameter fix is present
- **Upscaling Options**: TAAU, AMD FSR3, DLSS (with patched DXMT)
- **Shader Cache**: Warms up over time, reducing stutter after initial shader compilation

#### Configuration

To use DXMT:
1. Set the bottle's graphics backend to `dxmt` in CrossOver → Bottle → Advanced Settings → Graphics
2. Launch the game with `-force-d3d11` (via launcher dropdown or launch script)
3. For DLSS: Enable "DLSS (MetalFX)" in bottle settings and select DLSS in-game (requires NGX fix)

> [!NOTE]
> CrossOver 26.3's bundled DXMT 0.80 lacks the NGX resource-parameter fix, causing black screens with DLSS. Use TAAU or AMD FSR3 with this build. A patched DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS through MetalFX.

### D3DMetal (Game Porting Toolkit)

D3DMetal is Apple's proprietary translation layer that converts DirectX calls directly to Metal. It's included in CrossOver by default and can be upgraded with GPTK4 for DirectX 12 support.

#### Characteristics

- **Translation Path**: DirectX 11/12 → Metal (single hop)
- **Performance**: Good, but higher CPU overhead than DXMT
- **Memory Usage**: Higher (~16 GB) due to Apple's translation approach
- **DLSS Support**: Available through MetalFX
- **Upscaling Options**: TAAU, AMD FSR3, DLSS
- **Compatibility**: Broad DirectX version support (11 and 12)

#### Configuration

To use D3DMetal:
1. Set the bottle's graphics backend to `d3dmetal` in CrossOver → Bottle → Advanced Settings → Graphics
2. Launch the game with `-force-d3d11` (required for Endfield)
3. For GPTK4 upgrade: Point `swap-into-crossover.sh` at a mounted GPTK4 DMG's `redist/lib/external` directory

> [!IMPORTANT]
> GPTK4 upgrades the D3DMetal backend from version 3.0 to 4.0, adding DirectX 12 → Metal 4 support and MetalFX frame generation. However, for Endfield specifically (which runs best in DirectX 11), the performance gains come primarily from improved Metal shader compilation rather than DirectX 12 support.

### DXVK (DirectX-to-Vulkan)

DXVK translates DirectX calls to Vulkan, which is then converted to Metal by MoltenVK. This two-hop approach generally results in higher overhead.

#### Characteristics

- **Translation Path**: DirectX 11 → Vulkan → Metal (two hops)
- **Performance**: Lower due to additional translation layer
- **Memory Usage**: Medium
- **DLSS Support**: Not available (Vulkan path doesn't support NVIDIA NGX)
- **Upscaling Options**: TAAU, AMD FSR3
- **Known Issues**: Shader compilation stutter, EFMI mod injection failures

#### Configuration

To use DXVK:
1. Set the bottle's graphics backend to `dxvk` in CrossOver → Bottle → Advanced Settings → Graphics
2. Launch the game with `-force-d3d11` (Endfield requires DirectX 11 mode)
3. Consider using a newer MoltenVK version (1.4.2+) to avoid swapchain recreation issues

> [!WARNING]
> DXVK is not recommended for Endfield due to poor performance and mod compatibility issues. The Vulkan path introduces significant overhead and EFMI mods frequently fail to load correctly.

## Optimal Configuration for Endfield

Based on extensive testing and community feedback, the following configuration provides the best experience for most users:

```ini

# Graphics Backend

CX_GRAPHICS_BACKEND=dxmt

# Launch Parameters

-force-d3d11

# Upscaling (choose one based on your DXMT build)

# For stock DXMT 0.80 (CrossOver 26.3):

# TAAU or AMD FSR3

# For patched DXMT with NGX fix:

# DLSS (MetalFX) or TAAU or AMD FSR3

# Bottle Settings

WINEMSYNC=1          # Enable MSync for better frame pacing
DXMT_ENABLE_NVEXT=1  # Enable NVEXT for DLSS support (if using patched DXMT)
```yaml

### Why This Configuration Works Best

1. **DXMT + `-force-d3d11`** provides the most direct and efficient translation path
2. **MSync** reduces input lag and improves frame pacing by synchronizing with the display refresh rate
3. **TAAU/FSR3** (or DLSS with patched DXMT) provides upscaling without the black screen issues of stock DXMT
4. **DirectX 11 mode** is required as Endfield's Vulkan/DirectX 12 paths are problematic under CrossOver

## Performance Characteristics

### Memory Usage

- **DXMT**: 8-12 GB RAM (fluctuates with shader cache warming)
- **D3DMetal**: ~16 GB RAM
- **DXVK**: 12-14 GB RAM

The significant memory difference between DXMT and D3DMetal makes DXMT essential for 16 GB Macs, where unified memory pressure is the primary performance bottleneck.

### Frame Rate Expectations

| Hardware | Settings | Backend | Expected FPS |
|----------|----------|---------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings | DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium | D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium/Low | DXMT + `-force-d3d11` + TAAU | ~45-60 FPS |

### Thermal Behavior

- Expect sustained CPU utilization near 100% on at least one core due to Rosetta 2 translation overhead
- Temperatures typically reach ~90°C under sustained play on actively cooled machines
- **MacBook Air is NOT recommended** due to lack of active cooling leading to thermal throttling

## Switching Backends

You can switch graphics backends at any time without reinstalling the game:

### Using CrossOver GUI

1. Open CrossOver → Select your "Arknights Endfield" bottle
2. Click "Configure Bottle" → "Advanced Settings" → "Graphics"
3. Select your desired backend from the dropdown
4. Close the settings window
5. Launch the game (remember to use `-force-d3d11` for Endfield)

### Using Command Line

```bash

# To check current backend

defaults read ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf CX_GRAPHICS_BACKEND

# To set backend to DXMT

defaults write ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf CX_GRAPHICS_BACKEND -string "dxmt"

# To set backend to D3DMetal

defaults write ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf CX_GRAPHICS_BACKEND -string "d3dmetal"

# To set backend to DXVK

defaults write ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf CX_GRAPHICS_BACKEND -string "dxvk"
```bash

After changing the backend via command line, you must restart CrossOver for the change to take effect.

## Troubleshooting Graphics Issues

### Black Screen with DXMT and DLSS

**Symptom**: Game launches but screen goes black when DLSS is enabled
**Cause**: Stock DXMT 0.80 in CrossOver 26.3 has an NGX resource-parameter bug
**Solution**:
1. Use TAAU or AMD FSR3 instead of DLSS
2. Or install a patched DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)
3. With patched DXMT: Enable "DLSS (MetalFX)" in bottle settings and select DLSS in-game

### White/Blank Screen After Game Update

**Symptom**: Game launches but shows only a white or blank screen
**Cause**: Game updated to use Vulkan or DirectX 12 by default
**Solution**:
1. Launch via Gryphline launcher → "Launch with DirectX 11" (dropdown next to Start)
2. Or add `-force-d3d11` to your launch parameters
3. Verify the setting persists by checking `Software\\Gryphline\\Endfield` in the bottle's registry

### Vulkan Mode Issues

**Symptoms**: Black screen after changing FPS/V-Sync, GPU hangs, or missing textures
**Cause**: MoltenVK version incompatibility or pipeline cache issues
**Solutions**:
1. Upgrade to MoltenVK 1.4.2+ to fix swapchain recreation issues
2. Delete the Vulkan pipeline cache if experiencing texture artifacts:
   ```bash
   rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
3. For persistent issues, switch to DXMT + `-force-d3d11` configuration

### Shader Compilation Stutter

**Symptom**: Brief freezes when encountering new visual effects or areas
**Cause**: Normal behavior as shaders are compiled and cached
**Mitigation**:
1. Allow time for shader cache to warm up (stutter decreases over time)
2. Consider using DXMT which typically has less frequent stutter than D3DMetal
3. The stutter is most noticeable during first-time encounters with new effects

## Backend-Specific Notes

### DXMT-Specific

- **Shader Cache Location**: `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/Local/Temp/dxmt_shader_cache/`
- **NGX Fix Verification**: Check `dxmt.log` for `[NGX] Successfully patched resource pointer conversion`
- **MetalFX Verification**: Look for `redirect_nvngx_to_d3dmetal` in logs when DLSS is active

### D3DMetal-Specific

- **GPTK4 Verification**: Check for `using d3dmetal as the graphics backend` and `D3DMetal version 4` in logs
- **Frame Generation**: Available only with GPTK4 (D3DMetal 4.0) when enabled in bottle settings
- **HDR Support**: Requires GPTK4 and compatible display

### DXVK-Specific

- **MoltenVK Version**: Critical for stability - use 1.4.2+ to avoid black screen issues
- **Pipeline Cache**: Stored in `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin`
- **Vulkan Info**: Check `vulkaninfo` output for device and extension details

## Related Documentation

- [Installation Guide](../installation.md) - Complete setup instructions including graphics configuration
- [Performance Guide](../performance.md) - Hardware specs, real-world performance data, and optimization tips
- [Technical Architecture](../technical.md) - Deep dive into how graphics translation works under the hood
- [Graphics Performance](graphics-performance.md) - Detailed comparison of backends and performance characteristics
- [16GB Mac Performance](../14-performance-on-16gb-macs.md) - Specific guidance for memory-constrained systems
- [Troubleshooting](../troubleshooting.md) - Graphics-specific issues and solutions

## Frequently Asked Questions

### Do I need GPTK4 for DXMT to work well?

No. DXMT operates independently of the D3DMetal/GPTK payload. GPTK4 only affects the separate D3DMetal backend. However, GPTK4 is still recommended for overall system performance improvements even when using DXMT.

### Can I use DLSS with DXMT?

Yes, but only with a patched DXMT that includes the NGX resource-parameter fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)). Stock DXMT 0.80 in CrossOver 26.3 will produce a black screen with DLSS enabled.

### Why must I use `-force-d3d11` with Endfield?

Endfield defaults to Vulkan/DirectX 12 rendering, which is problematic under CrossOver:
- DirectX 12 → vkd3d fails to compile DXIL/SM6 shaders (white screen)
- Native Vulkan → MoltenVK has swapchain recreation issues (black screen after FPS/V-Sync changes)
- DirectX

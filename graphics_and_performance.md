# Graphics & Performance

Understanding the graphics backends and performance characteristics is essential for optimizing your Arknights: Endfield experience on Apple Silicon Macs. This guide covers the available rendering options, performance expectations, and configuration recommendations for achieving the best possible gameplay experience.

## Graphics Backend Overview

Endfield can run through several graphics translation layers in CrossOver, each with distinct performance characteristics and compatibility considerations:

| Backend | Technology | Performance | Mod Support | Recommended For |
|---------|------------|-------------|-------------|-----------------|
| **DXMT** | DirectX 11 → Metal (direct translation) | ⭐⭐⭐⭐⭐ Best | ✅ Excellent | Most users, optimal performance |
| **D3DMetal** | DirectX 11/12 → Metal (via GPTK) | ⭐⭐⭐ Good | ✅ Good | Users needing DLSS via MetalFX |
| **DXVK** | DirectX 11 → Vulkan → Metal | ⭐⭐ Fair | ⚠️ Limited | Experimental setups only |
| **Wined3d** | Wine's builtin DirectX 11 | ⭐ Poor | ✅ Basic | Troubleshooting only |

> **Note**: Endfield **must** be run in DirectX 11 mode (`-force-d3d11`) regardless of backend selection. The game's default Vulkan/DirectX 12 renderers do not work properly under CrossOver.

## Why DirectX 11 is Required

Endfield defaults to Vulkan/DirectX 12 rendering, but these paths encounter critical issues under CrossOver:

- **DirectX 12**: Fails with `Cannot load DXIL conversion library` as vkd3d cannot compile Endfield's DXIL/SM6 shaders
- **Vulkan**: Requires newer MoltenVK than CrossOver bundles; experiences black screens after swapchain recreation
- **DirectX 11**: Uses the mature D3DMetal/DXMT translation paths that render correctly

To force DirectX 11 mode:
1. Use the Gryphline launcher's **"Launch with DirectX 11"** option (dropdown next to Start button)
2. Or launch `Endfield.exe` directly with the `-force-d3d11` flag

## Recommended Configuration: DXMT + DirectX 11

For optimal performance and stability, we recommend:

```bash
CX_GRAPHICS_BACKEND=dxmt
-force-d3d11
TAAU or AMD FSR3 (upscaling)
```python

### Why This Combination Works Best

1. **Thin Translation Layer**: DXMT maps D3D11 API calls nearly 1:1 to Metal, avoiding heavier abstractions
2. **GPTK4 Synergy**: When installed, GPTK4 improves Metal shader compilation benefiting DXMT's direct pipeline
3. **Mod Compatibility**: EFMI's 3DMigoto `d3d11.dll` wrapper chains correctly through DXMT's implementation
4. **Stable Frame Pacing**: Minimizes shader compilation stutter unlike DXVK-based solutions
5. **Memory Efficiency**: Uses ~8-12 GB RAM vs D3DMetal's ~16 GB (up to 50% reduction)

## Backend Deep Dive

### DXMT (DirectX-to-Metal Translation Layer)

**Best for**: Maximum performance and stability
**How it works**: Direct D3D11 → Metal translation without Vulkan hop
**Key advantages**:
- Lowest CPU overhead among working backends
- Best frame timing consistency
- Full EFMI mod chain support
- Compatible with TAAU/FSR3 upscaling
**Limitations**:
- No native DLSS support (use TAAU/FSR3 instead)
- Experimental features like frame generation unavailable

### D3DMetal (Apple's Game Porting Toolkit)

**Best for**: Users wanting DLSS via MetalFX
**How it works**: DirectX 11/12 → Metal through Apple's translated framework
**Key advantages**:
- DLSS support via MetalFX frame generation
- Official Apple graphics translation
- Good compatibility with DirectX 12 titles
**Limitations**:
- Higher CPU overhead than DXMT
- Lower maximum FPS (~60 vs 120+ on DXMT)
- EFMI modding requires additional configuration
- MetalFX DLSS only works with DirectX 12 (not DirectX 11)

### DXVK (DirectX-to-Vulkan-to-Metal)

**Best for**: Experimental setups and troubleshooting
**How it works**: DirectX 11 → Vulkan (DXVK) → Metal (MoltenVK)
**Key advantages**:
- Good Vulkan ecosystem tooling
- Alternative when other backends fail
**Limitations**:
- Significant shader compilation stutter
- EFMI injection frequently fails
- Higher memory usage than DXMT
- No DLSS support

## Performance Characteristics

### Frame Rate Expectations

| Mac Configuration | Settings | Backend | Expected FPS |
|-------------------|----------|---------|--------------|
| M4 Pro / M3 Pro / M4 Max (24GB+) | Max Settings | DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | D3DMetal | ~60 FPS |
| Base M1/M2/M3/M4 (16GB) | Medium/Low | DXMT + `-force-d3d11` + TAAU | ~45-60 FPS |
| MacBook Air (any chip) | Not recommended | N/A | Unplayable due to thermal throttling |

### Memory Usage Patterns

| Backend | Typical RAM Usage | GPU Memory Pressure | Notes |
|---------|-------------------|---------------------|-------|
| DXMT | 8-12 GB (fluctuates) | Moderate | Most efficient unified memory usage |
| D3DMetal | ~16 GB | High | Significant swap pressure on 16GB systems |
| DXVK | 12-16 GB | High | Vulkan layer adds overhead |
| Wined3d | 14-18 GB | Very High | Least efficient, avoid for gameplay |

### Thermal and CPU Behavior

- **CPU Utilization**: Expect near-100% utilization on at least one core due to Rosetta 2 JIT translation overhead combined with Unity IL2CPP main thread
- **Temperatures**: Sustained gameplay typically reaches 85-95°C on actively cooled Macs (normal for Apple Silicon)
- **Swap Pressure**: Performance is primarily CPU and RAM bound; unified memory means GPU allocations compete directly with system resources
- **MacBook Air Warning**: Lack of active cooling causes severe thermal throttling; not recommended for extended gameplay sessions

## Configuration Guide

### Setting the Graphics Backend in CrossOver

1. Open `CrossOver_Endfield_Patch.app` (not the stock CrossOver)
2. Select your **Arknights Endfield** bottle
3. Click **"Configure"** → **"Control Panel"** → **"Windows" tab** → **"Graphics Settings"**
4. Choose your preferred backend from the dropdown:
  - **DXMT** (recommended for best performance)
  - **D3DMetal** (for DLSS via MetalFX)
  - **DXVK** (experimental only)
  - **Wined3d** (troubleshooting only)
5. Configure backend-specific options:
  - For DXMT: Enable `DXMT_ENABLE_NVEXT` if experimenting with MetalFX features
  - For D3DMetal: Enable `D3DM_ENABLE_METALFX` for DLSS support
  - For all backends: Consider enabling `WINEMSYNC` (MSync) for reduced input lag
6. Click **"Apply"** and restart the bottle

### Launching with DirectX 11

**Method 1: Gryphline Launcher (Recommended)**
1. Launch `CrossOver_Endfield_Patch.app`
2. Select your **Arknights Endfield** bottle
3. Click the dropdown arrow next to the **Start** button
4. Select **"Launch with DirectX 11"**
5. The game will start with `-force-d3d11` automatically applied

**Method 2: Direct Launch**
```bash

# Using the helper script (recommended)

./scripts/launch-endfield.sh

# Or manually

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Upscaling Options

| Option | Technology | Works With | Image Quality | Performance Impact |
|--------|------------|------------|---------------|---------------------|
| **TAAU** | Temporal Anti-Aliasing Upscaling | All backends | Good | Low |
| **AMD FSR3** | FidelityFX Super Resolution 3 | All backends | Very Good | Low-Medium |
| **NVIDIA DLSS** | Deep Learning Super Sampling | D3DMetal only (MetalFX) | Excellent | Medium |
| **Native Resolution** | No upscaling | All backends | Best | Highest |

> **⚠️ Critical Warning**: Do **not** enable NVIDIA DLSS in-game when using DXMT backend - it causes a complete black screen. Use TAAU or FSR3 instead for upscaling with DXMT.

## Mod Compatibility (EFMI/XXMI)

Endfield modding through XXMI Launcher and EFMI requires specific configuration to work properly with our patched CrossOver build:

### Required Configuration for Mods

1. **Backend Selection**: DXMT provides the best mod compatibility
2. **DirectX 11 Mode**: `-force-d3d11` is mandatory (EFMI is DX11-only)
3. **Chain Loading Setup**: Configure EFMI to use CrossOver's backend `d3d11.dll` as the proxy

### Setting Up EFMI Chain Loading

The EFMI mod loader needs to know where to find the "real" D3D11 implementation to chain to:

#### Automatic Method (Recommended)

Use our integrated mod-chain support:
```bash

# Enable mod chain during CrossOver patching

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash
Or through the FineWine Patcher.app GUI under the "Mod chain (EFMI)" section.

#### Manual Method

1. Locate your EFMI folder (typically `~/Library/Application Support/XXMI Launcher/EFMI`)
2. Edit `d3dx.ini` in the `[System]` section:
   ```ini
   [System]
   ; For DXMT backend:
   proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib\dxmt\x86_64-windows\d3d11.dll
   
   ; For D3DMetal backend:
   proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib64\apple_gptk\wine\x86_64-windows\d3d11.dll
   
   load_library_redirect=2  ; Keep this unchanged
```html
3. Add a marker line for tracking:
   ```ini
   ; FineWine chain: dxmt <hash8> <date>
```html
4. Launch Endfield through XXMI and verify in `EFMI/d3d11_log.txt`:
```yaml
   Proxy loading active, Forcing load_library_redirect=0
```python

### Troubleshooting Mod Issues

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| Mods don't load | Missing or incorrect `proxy_d3d11` | Verify chain target path and EFMI configuration |
| Black screen with mods | Incorrect backend selection | Ensure using DXMT or properly configured D3DMetal |
| Shader compilation stutters | First-time mod shader compilation | Play through initial load; stutters decrease over time |
| Texture issues | Outdated pipeline cache | Delete `vulkan_pso_cache.bin` (Vulkan only) or restart |

## Performance Optimization Tips

### General Recommendations

1. **Close Background Applications**: Quit browsers, Discord, Creative Cloud, and other memory-intensive apps before launching
2. **Use 1080p Resolution or Lower Render Scale**: Reduces GPU memory pressure if experiencing VRAM-induced stutters
3. **Enable MSync**: Already configured by `create-bottle.sh`; helps reduce input lag
4. **Monitor Memory Usage**: Use Activity Monitor to check for swap pressure; quit apps if swap exceeds 6GB
5. **Keep System Updated**: Ensure you're on the latest macOS version for optimal Rosetta 2 performance

### Settings by Mac Tier

#### High-End Systems (M4 Pro/Max, M3 Pro, 24GB+ RAM)

- Graphics Quality: Maximum
- Resolution: Native or 1440p
- Render Scale: 100%
- Upscaling: TAAU or FSR3 Quality
- FPS Limit: 120
- Texture Quality: High
- Shadow Quality: High
- Volumetric Effects: Medium-High

#### Mid-Range Systems (M4/M3/M2/M1 Pro, 16-24GB RAM)

- Graphics Quality: High-Medium
- Resolution: 1080p or "More Space"
- Render Scale: 80-90%
- Upscaling: TAAU Balanced or FSR3 Balanced
- FPS Limit: 90-100
- Texture Quality: Medium
- Shadow Quality: Medium
- Volumetric Effects: Medium

#### Entry-Level Systems (Base M1/M2/M3/M4, 16GB RAM)

- Graphics Quality: Medium-Low
- Resolution: 1080p or lower
- Render Scale: 70-80%
- Upscaling: TAAU Performance or FSR3 Performance
- FPS Limit: 60-75
- Texture Quality: Low-Medium
- Shadow Quality: Low
- Volumetric Effects: Low

## Thermal Management

### Monitoring Temperatures

```bash

# Check CPU temperature

sudo powermetrics --samplers smc | grep -i "cpu die temperature"

# Check GPU temperature

ioreg -r -c "AppleGPU" | grep -i "temperature"
```bash

### Cooling Recommendations

1. **Use on Hard Surfaces**: Ensure proper airflow under the laptop
2. **Consider a Cooling Stand**: Active cooling solutions help maintain performance
3. **Undervolt if Experienced**: Advanced users can safely undervolt for better thermains
4. **Take Breaks**: Allow system to cool during extended sessions

### Thermal Throttling Signs

- Sudden FPS drops during consistent gameplay
- Increased fan noise without performance improvement
- System feeling excessively hot to touch
- Benchmark scores significantly lower than expected

## Troubleshooting Graphics Issues

### Common Problems and Solutions

#### White/Blank Screen After Game Update

**Cause**: Game updated to default Vulkan/DirectX 12 renderer
**Solution**:
1. Launch via Gryphline launcher dropdown → "Launch with DirectX

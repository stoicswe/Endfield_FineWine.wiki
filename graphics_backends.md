# Graphics Backends — Endfield_FineWine Engineering Reference

## Overview

This page provides comprehensive documentation about the graphics backends available for running **Arknights: Endfield** on Apple Silicon macOS through CrossOver Wine. Understanding the graphics backend options is crucial for achieving optimal performance and compatibility.

## Supported Graphics Backends

### 1. DirectX Metal (D3DMetal)

**Recommended for:** Best compatibility with minimal setup

**Description:** Apple's native DirectX-to-Metal translation layer bundled with CrossOver. This backend provides the most mature support for Endfield and is the default option for most users.

**Key Features:**
- Native Apple Silicon integration
- DirectX 11/12 → Metal translation
- MetalFX upscaling support
- Optimized for Apple Silicon GPUs

**Performance Characteristics:**
- **Pros:** Most stable, best compatibility, lower driver overhead
- **Cons:** Higher CPU usage due to Metal abstraction layer
- **Typical FPS:** 60-90 FPS on M4 Pro with medium settings

**Setup Instructions:**
```bash

# Create bottle with D3DMetal backend

./scripts/create-bottle.sh --backend d3dmetal

# Or configure manually in bottle settings

# CX_GRAPHICS_BACKEND=d3dmetal

```yaml

### 2. DXMT (DirectX to Metal Translation)

**Recommended for:** Best performance on modern hardware

**Description:** An open-source DirectX 11→Metal translation layer that provides superior performance compared to D3DMetal. Requires `-force-d3d11` launch flag.

**Key Features:**
- Thin translation layer with minimal overhead
- Direct D3D11→Metal API mapping
- Better performance on newer Apple Silicon
- Supports MetalFX DLSS when properly configured

**Performance Characteristics:**
- **Pros:** Highest FPS, lower memory usage, better shader compilation
- **Cons:** Requires `-force-d3d11` flag, newer technology
- **Typical FPS:** 90-120 FPS on M4 Pro with max settings

**Setup Instructions:**
```bash

# Create bottle with DXMT backend

./scripts/create-bottle.sh --backend dxmt

# Launch with DirectX 11 flag

./scripts/launch-endfield.sh -force-d3d11

# Or configure bottle settings

# CX_GRAPHICS_BACKEND=dxmt

```yaml

### 3: DXVK (DirectX to Vulkan)

**Recommended for:** Vulkan compatibility, older hardware

**Description:** DirectX 10/11→Vulkan translation layer that runs through MoltenVK on Apple Silicon. Provides good compatibility but with additional overhead.

**Key Features:**
- Broad DirectX version support
- Vulkan→MoltenVK translation
- Works with existing Vulkan drivers

**Performance Characteristics:**
- **Pros:** Good compatibility, works on older hardware
- **Cons:** Additional translation hop, higher driver overhead
- **Typical FPS:** 45-70 FPS on M4 Pro

**Setup Instructions:**
```bash

# Create bottle with DXVK backend

./scripts/create-bottle.sh --backend dxvk

# Configure bottle settings

# CX_GRAPHICS_BACKEND=dxvk

```yaml

## Backend Selection Guide

### When to Choose D3DMetal

**Use D3DMetal when:**
- You need maximum compatibility
- Running on older Apple Silicon (M1-M3)
- You want the most stable experience out of the box
- Using GPTK4 (Game Porting Toolkit 4)

**Configuration:**
```bash

# Bottle settings

CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1  # Enable DLSS/MetalFX
WINEMSYNC=1           # Enable Metal Performance Sync
```text

### When to Choose DXMT

**Use DXMT when:**
- You want the best performance on modern hardware
- You're comfortable with `-force-d3d11` launch flag
- You want lower memory usage
- You're running on M4 Pro or newer

**Configuration:**
```bash

# Bottle settings

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1   # Enable DLSS (requires NGX fix)

# Launch with DirectX 11

./scripts/launch-endfield.sh -force-d3d11
```text

### When to Choose DXVK

**Use DXVK when:**
- You need maximum DirectX version support
- Running on hardware where Metal performance is suboptimal
- You want to test Vulkan compatibility
- Using older games that require DirectX 10

**Configuration:**
```bash

# Bottle settings

CX_GRAPHICS_BACKEND=dxvk

# Launch with Vulkan (if supported)

./scripts/launch-endfield.sh -force-vulkan
```python

## Advanced Configuration

### DLSS/MetalFX Setup

**Important:** DLSS support varies by backend and DXMT version:

```bash

# D3DMetal DLSS (requires GPTK4)

D3DM_ENABLE_METALFX=1

# DXMT DLSS (requires NGX fix)

DXMT_ENABLE_NVEXT=1

# Note: Stock CrossOver 26.3 DXMT 0.80 has NGX resource-parameter bug

# Use TAAU or AMD FSR3 with stock DXMT

```bash

### Performance Optimization

**For Maximum FPS:**
```bash

# Use DXMT with GPTK4 for best performance

CX_GRAPHICS_BACKEND=dxmt
D3DM_ENABLE_METALFX=1  # GPTK4 upgrade
WINEMSYNC=1           # Metal Performance Sync

# Launch with DirectX 11

./scripts/launch-endfield.sh -force-d3d11
```bash

**For Compatibility:**
```bash

# Use D3DMetal for stability

CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
WINEMSYNC=1

# Use launcher\'s DirectX 11 option

# (Gryphline launcher → Launch with DirectX 11)

```text

## Troubleshooting

### Common Issues and Solutions

#### Issue: Black Screen with DXMT

**Cause:** Stock CrossOver 26.3 DXMT 0.80 has NGX resource-parameter bug

**Solution:**
```bash

# Use TAAU or AMD FSR3 instead of DLSS

# Or install DXMT with NGX fix (see technical docs)

```bash

#### Issue: White Screen with D3DMetal

**Cause:** GPTK4 framework/DLL mismatch

**Solution:**
```bash

# Ensure GPTK4 framework and DLLs match

# Use patcher\'s GPTK4 installation step

# Or revert to D3DMetal 3.0

```bash

#### Issue: Poor Performance with DXVK

**Cause:** Additional Vulkan→MoltenVK translation overhead

**Solution:**
```bash

# Switch to DXMT or D3DMetal for better performance

# Or use Vulkan renderer directly with MoltenVK

```bash

### Debug Commands

```bash

# Check current backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Enable debug logging

./scripts/launch-endfield.sh --debugmsg err+all

# Check graphics backend in process

ps aux | grep Endfield.exe | grep wineserver
```text

## Backend Comparison Table

| Backend | Performance | Compatibility | Memory Usage | Setup Complexity |
|---------|-------------|---------------|--------------|------------------|
| **D3DMetal** | Medium | High | Medium | Low |
| **DXMT** | High | Medium | Low | Medium |
| **DXVK** | Low | High | High | Low |
| **Vulkan** | Medium | Medium | Medium | Low |

## Best Practices

### 1. Start with D3DMetal

**Recommendation:** Begin with D3DMetal for the most stable experience, then optimize to DXMT if needed.

### 2. Use Launcher for Consistency

**Always use the Gryphline launcher** rather than direct launches for consistent behavior and proper graphics settings.

### 3. Monitor Performance

**Use Metal Performance HUD:**
```bash

# Enable Metal Performance HUD

METAL_HUD=1 ./scripts/create-bottle.sh
```bash

### 4. Test Different Settings

**Iterative approach:**
1. Start with D3DMetal + default settings
2. If performance is poor, try DXMT + `-force-d3d11`
3. If compatibility issues arise, switch back to D3DMetal

## Related Documentation

- [Installation Guide](installation.md) - Setup and configuration
- [Graphics Performance](graphics-performance.md) - Performance optimization
- [Technical Architecture](technical.md) - Deep dive into graphics translation
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [NotProton Integration](notproton.md) - Running through Steam

## Additional Resources

### DXMT Development

For the latest DXMT NGX fix and development:
- [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) - NGX resource-parameter fix
- [DXMT Documentation](https://github.com/3Shain/dxmt/wiki)

### GPTK4 Integration

For GPTK4 installation and troubleshooting:
- [GPTK4 Documentation](graphics-performance.md#installing-gptk4-optional)
- [Patcher App README](patcher-app/README.md) - GUI GPTK4 integration

## Conclusion

Choosing the right graphics backend depends on your priorities:
- **Stability & Compatibility:** D3DMetal
- **Performance:** DXMT (with `-force-d3d11`)
- **Compatibility:** DXVK
- **Vulkan Support:** Vulkan renderer

Start with D3DMetal for the most reliable experience, then optimize to DXMT if you need better performance. Always use the Gryphline launcher for consistent behavior and proper graphics settings.

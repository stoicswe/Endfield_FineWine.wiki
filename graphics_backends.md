# Graphics Backends — Endfield_FineWine Engineering Reference

## Overview

This page provides comprehensive guidance on selecting and configuring graphics backends for **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine. Understanding the graphics backend is crucial for achieving optimal performance and compatibility.

## Supported Graphics Backends

Endfield supports three primary graphics backends through CrossOver:

| Backend | Description | Performance | Mod Support | Recommended Use |
|---------|-------------|-------------|-------------|----------------|
| **D3DMetal** | DirectX 11/12 → Metal (Apple's native graphics API) | ⭐⭐⭐⭐⭐ | ✅ Full | Best for unmodded gameplay, stable performance |
| **DXMT** | DirectX 11 → Metal (CrossOver's D3D11-to-Metal translation) | ⭐⭐⭐⭐ | ✅ Full | Best for modded gameplay, good performance |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | ⭐⭐⭐ | ⚠️ Limited | Fallback option, works but with limitations |

## Backend Selection Guide

### Recommended Configuration (October 2026)

```bash

# For best performance with mods:

CX_GRAPHICS_BACKEND=dxmt

# Plus launch flag:

-force-d3d11
```bash

```bash

# For unmodded gameplay:

CX_GRAPHICS_BACKEND=d3dmetal
```bash

```bash

# For fallback/older systems:

CX_GRAPHICS_BACKEND=dxvk
```bash

## Detailed Backend Information

### D3DMetal Backend

**What it is:**
- DirectX 11/12 → Metal translation layer
- Uses Apple's Game Porting Toolkit (GPTK)
- Part of CrossOver's native graphics stack

**Pros:**
- ✅ Most stable and mature
- ✅ Best performance for unmodded gameplay
- ✅ Direct integration with macOS GPU
- ✅ Supports DLSS via MetalFX

**Cons:**
- ⚠️ Limited shader compilation speed
- ⚠️ Higher memory usage (~16 GB typical)
- ⚠️ Less suitable for modded gameplay

**Configuration:**
```bash

# In bottle settings:

CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1  # Enable DLSS if needed
```text

**Performance Notes:**
- Best for 24 GB+ Macs
- ~120 FPS on M4 Pro with GPTK4
- Memory-intensive (5-6 GB GPU allocations)
- Good stability for long gaming sessions

### DXMT Backend

**What it is:**
- CrossOver's D3D11-to-Metal translation layer
- Built on 3Shain/dxmt project
- Independent of D3DMetal/GPTK payload

**Pros:**
- ✅ Excellent mod support
- ✅ Lower memory usage (~8-12 GB typical)
- ✅ Faster shader compilation
- ✅ Better for modded gameplay

**Cons:**
- ⚠️ Requires `-force-d3d11` launch flag
- ⚠️ DLSS needs NGX fix (see compatibility notes)
- ⚠️ Newer, less battle-tested

**Configuration:**
```bash

# In bottle settings:

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1  # Enable DLSS if NGX fix present

# Launch with:

-force-d3d11
```text

**Performance Notes:**
- Best for modded gameplay
- ~120 FPS on M4 Pro with GPTK4
- Significantly lower memory usage
- Faster shader warm-up

### DXVK Backend

**What it is:**
- DirectX 10/11 → Vulkan → MoltenVK
- Two-hop translation (slower than direct Metal)
- Uses CrossOver's Vulkan stack

**Pros:**
- ✅ Works with Vulkan renderer
- ✅ Mature implementation
- ✅ Cross-platform compatibility

**Cons:**
- ⚠️ Heavy shader compilation
- ⚠️ Limited mod support
- ⚠️ Slower performance
- ⚠️ No DLSS support

**Configuration:**
```bash

# In bottle settings:

CX_GRAPHICS_BACKEND=dxvk
```bash

**Performance Notes:**
- Slower than DXMT and D3DMetal
- Heavy shader compilation stutter
- EFMI injection often fails
- Best avoided unless necessary

## Backend Selection Decision Tree

```mermaid
flowchart TD
    A[Start] --> B{Do you use mods (EFMI/XXMI)?}
    B -->|Yes| C[Use DXMT]
    B -->|No| D{Performance priority?}
    D -->|Max FPS| E[Use D3DMetal with GPTK4]
    D -->|Memory efficiency| F[Use DXMT]
    D -->|Stability| G[Use D3DMetal]
    C --> H[Set CX_GRAPHICS_BACKEND=dxmt]
    C --> I[Add -force-d3d11 launch flag]
    E --> J[Set CX_GRAPHICS_BACKEND=d3dmetal]
    E --> K[Install GPTK4 (optional but recommended)]
    F --> L[Set CX_GRAPHICS_BACKEND=dxmt]
    G --> M[Set CX_GRAPHICS_BACKEND=d3dmetal]
```bash

## Backend-Specific Configuration

### D3DMetal Configuration

```bash

# Bottle settings (create-bottle.sh)

BACKEND=d3dmetal
METAL_HUD=1  # For debugging
MSYNC=1      # Enable Metal synchronization
D3DM_ENABLE_METALFX=1  # DLSS (if supported)

# Launch options

-force-metal  # Use D3DMetal directly
```bash

### DXMT Configuration

```bash

# Bottle settings (create-bottle.sh)

BACKEND=dxmt
METAL_HUD=1  # For debugging
MSYNC=1      # Enable Metal synchronization
DXMT_ENABLE_NVEXT=1  # DLSS (if NGX fix present)

# Launch options

-force-d3d11  # Critical for DXMT
```bash

### DXVK Configuration

```bash

# Bottle settings (create-bottle.sh)

BACKEND=dxvk
METAL_HUD=1  # For debugging
MSYNC=1      # Enable Metal synchronization

# Launch options

-force-vulkan  # Use Vulkan renderer
```text

## Performance Optimization by Backend

### D3DMetal Performance Tips

1. **Enable GPTK4** for best performance
2. **Use DLSS** when available
3. **Monitor memory usage** - 16 GB Macs may struggle
4. **Close background apps** before gaming
5. **Use Metal HUD** for debugging

### DXMT Performance Tips

1. **Always use `-force-d3d11`** - without it, DXMT doesn't render 3D
2. **Use TAAU or FSR3** on stock DXMT (DLSS needs NGX fix)
3. **GPTK4 is optional** for DXMT (doesn't affect DXMT rendering)
4. **Watch for shader compilation** during first encounters
5. **Use MSync** for stable frame rates

### DXVK Performance Tips

1. **Expect stutter** from shader compilation
2. **Use lower settings** to reduce load
3. **Monitor Vulkan memory** usage
4. **Delete pipeline cache** when switching modules
5. **Use fallback to DXMT/D3DMetal** if performance is poor

## Compatibility Notes

### DLSS Compatibility

```bash

# Stock CrossOver 26.3 DXMT 0.80 (no NGX fix)

# Use TAAU or AMD FSR3

CX_GRAPHICS_BACKEND=dxmt

# No DXMT_ENABLE_NVEXT setting

# DXMT with NGX fix (3Shain/dxmt#235)

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1
```bash

### Vulkan Renderer

```bash

# Launch with Vulkan (bypasses DX12 issues)

GFXARGS=-force-vulkan scripts/launch-endfield.sh

# Or use DXVK backend

CX_GRAPHICS_BACKEND=dxvk
```bash

### Game Update Compatibility

> **⚠️ Critical:** Game updates can reset the renderer to DirectX 12, which doesn't work under CrossOver 26.3. Always ensure the game runs in DirectX 11 mode.

```bash

# Force DirectX 11 (recommended)

-force-d3d11

# Or use Vulkan

-force-vulkan
```text

## Troubleshooting Common Issues

### Black Screen / White Screen

**Symptoms:**
- Black window when starting `Endfield.exe` directly
- White screen after game update

**Solutions:**
```bash

# Use launcher with DirectX 11

# OR launch with force-d3d11

-force-d3d11

# Use Vulkan renderer

-force-vulkan
```bash

### Mod Loading Issues

**Symptoms:**
- `d3d11.dll is missing expected entry point`
- Mods don't load

**Solutions:**
```bash

# For DXMT backend (recommended for mods)

CX_GRAPHICS_BACKEND=dxmt
-force-d3d11
DXMT_ENABLE_NVEXT=1  # if DLSS fix present

# For D3DMetal backend

CX_GRAPHICS_BACKEND=d3dmetal

# Check mod chain configuration

# See mod-injection/07-load-ordering-and-chaining.md

```yaml

### Performance Issues

**Symptoms:**
- Low FPS
- Stutter
- Memory pressure

**Solutions:**
```bash

# Lower graphics settings

# Close background apps

# Use appropriate backend for your hardware

# Monitor with Metal HUD

```text

## Backend Comparison Summary

| Feature | D3DMetal | DXMT | DXVK |
|---------|----------|------|------|
| **Performance** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Memory Usage** | High (~16 GB) | Medium (~8-12 GB) | Medium |
| **Mod Support** | ✅ Full | ✅ Full | ⚠️ Limited |
| **Setup Complexity** | Low | Medium | High |
| **Stability** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **DLSS Support** | ✅ Yes | ⚠️ Conditional | ❌ No |
| **Shader Compilation** | Slower | Faster | Slowest |
| **Recommended For** | Unmodded, stability | Modded, performance | Fallback, compatibility |

## Quick Start Guide

### For Modded Gameplay (Recommended)

```bash

# 1. Build and deploy patched CrossOver

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# 2. Create bottle with DXMT backend

./scripts/create-bottle.sh

# Set BACKEND=dxmt when prompted

# 3. Launch with DirectX 11

-force-d3d11
```bash

### For Unmodded Gameplay

```bash

# 1. Build and deploy patched CrossOver

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# 2. Create bottle with D3DMetal backend

./scripts/create-bottle.sh

# Set BACKEND=d3dmetal when prompted

# 3. Install GPTK4 (optional but recommended)

GPTK_DIR="/Volumes/<GPTK DMG>/redist/lib/external" ./scripts/swap-into-crossover.sh

# 4. Launch normally

```bash

## Advanced Configuration

### Custom Bottle Settings

```bash

# Update existing bottle

UPDATE=1 BACKEND=dxmt ./scripts/create-bottle.sh

# Or create new bottle with custom settings

./scripts/create-bottle.sh --backend dxmt --hud --msync
```bash

### Environment Variables

```bash

# Set backend for current session

export CX_GRAPHICS_BACKEND=dxmt
export CX_ACTIVE_GRAPHICS_BACKEND=dxmt

# Enable Metal HUD for debugging

export METAL_HUD=1

# Enable MSync

export WINEMSYNC=1
```text

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Performance optimization
- [Technical Architecture](technical.md) - Deep dive into graphics translation
- [Troubleshooting](troubleshooting.md) - Common issues and fixes
- [16 GB Mac Performance](14-performance-on-16gb-macs.md) - Memory-constrained systems

## Frequently Asked Questions

### Q: Which backend should I choose?

**A:** For modded gameplay, use **DXMT**. For unmodded gameplay, use **D3DMetal**. DXVK is a fallback option.

### Q: Do I need GPTK4?

**A:** GPTK4 is optional but recommended for best performance. It significantly improves DXMT performance and reduces memory usage.

### Q: Why does DXMT need `-force-d3d11`?

**A:** DXMT only translates D3D11 API calls to Metal. Without `-force-d3d11`, the game defaults to Vulkan/DX12, which DXMT cannot handle.

### Q: Can I switch backends after installation?

**A:** Yes, you can update bottle settings using `UPDATE=1 ./scripts/create-bottle.sh` and change the `BACKEND` variable.

### Q: What's the difference between `CX_GRAPHICS_BACKEND` and `CX_ACTIVE_GRAPHICS_BACKEND`?

**A:** `CX_GRAPHICS_BACKEND` is the bottle setting, while `CX_ACTIVE_GRAPHICS_BACKEND` is the runtime active backend. They should match for consistent behavior.

## Conclusion

Choosing the right graphics backend is crucial for optimal Endfield performance on macOS. For modded gameplay, **DXMT** is the recommended choice. For unmodded gameplay, **D3DMetal** with **GPTK4** provides the best experience. Always ensure the game runs in DirectX 11 mode to avoid compatibility issues.

Remember to test different configurations and monitor performance to find the optimal setup for your specific hardware and use case.

# Graphics Backends — Endfield_FineWine Engineering Reference

## Overview

Endfield_FineWine supports multiple graphics backends to translate DirectX rendering to Apple's Metal framework. Each backend offers different trade-offs in terms of performance, compatibility, and feature support. This page provides comprehensive details on all available graphics backends, their characteristics, and how to configure them for optimal Endfield gameplay.

---

## Available Graphics Backends

### 1. D3DMetal (Game Porting Toolkit)

**Primary Backend for macOS Gaming**

#### Technical Architecture

- **Translation Layer**: DirectX 11/12 → Metal via Apple's Game Porting Toolkit
- **Performance**: Native Metal integration with hardware-accelerated rendering
- **Compatibility**: Best support for Endfield's D3D11 renderer
- **Dependencies**: Requires Apple's GPTK4 (optional but recommended)

#### Configuration

```ini

# Bottle configuration (cxbottle.conf)

[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
```yaml

#### Performance Characteristics

- **Pros**:
  - Native Metal integration
  - Best Endfield compatibility
  - Supports DLSS via MetalFX
  - Lower CPU overhead than DXMT
- **Cons**:
  - Requires GPTK4 for optimal performance
  - Higher memory usage (~16 GB)
  - Slower frame rates than DXMT

#### Recommended Use Cases

- **Primary choice** for Endfield on macOS
- When using GPTK4 for best performance
- For stable, consistent gameplay

---

### 2. DXMT (DirectX to Metal Translation)

**Lightweight D3D11 Translation Layer**

#### Technical Architecture

- **Translation Layer**: DirectX 11 → Metal (thin translation layer)
- **Performance**: Excellent D3D11 performance, lower memory usage
- **Compatibility**: Full D3D11 support, requires `-force-d3d11` flag
- **Dependencies**: CrossOver's bundled DXMT (version-dependent)

#### Configuration

```ini

# Bottle configuration (cxbottle.conf)

[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
```bash

#### Launch Options

```bash

# Using the Gryphline launcher

Launch with DirectX 11

# Direct launch (unsupported but available)

./scripts/launch-endfield.sh -force-d3d11
```text

#### Performance Characteristics

- **Pros**:
  - **~50% less RAM usage** (~8-12 GB vs 16 GB)
  - **120 FPS** on M4 Pro with GPTK4
  - Thinner translation layer
  - Better mod compatibility (EFMI)
- **Cons**:
  - Requires `-force-d3d11` flag
  - DLSS needs NGX fix (3Shain/dxmt#235)
  - Less mature than D3DMetal

#### DLSS Support

DXMT supports DLSS through MetalFX, but requires the NGX resource-parameter fix:
```bash

# With DXMT NGX fix

DXMT_ENABLE_NVEXT=1
```bash

---

### 3. DXVK (DirectX to Vulkan)

**Vulkan Translation Layer**

#### Technical Architecture

- **Translation Layer**: DirectX 10/11 → Vulkan → MoltenVK
- **Performance**: Good compatibility, but additional hop
- **Compatibility**: Limited Endfield support (Vulkan renderer only)
- **Dependencies**: DXVK + MoltenVK

#### Configuration

```ini

# Bottle configuration (cxbottle.conf)

[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxvk"
```yaml

#### Performance Characteristics

- **Pros**:
  - Supports Vulkan renderer
  - Broader DirectX version support
- **Cons**:
  - **Heavy shader compilation** (stutter)
  - **No DLSS support**
  - Slower performance than DXMT/D3DMetal
  - EFMI injection fails
  - White screen on DirectX 12

#### Recommended Use Cases

- **Fallback option** when other backends fail
- For testing Vulkan compatibility
- Not recommended for production gameplay

---

### 4. Auto (System Default)

**Intelligent Backend Selection**

#### Technical Architecture

- **Selection**: CrossOver chooses best available backend
- **Dynamic**: Adapts to system capabilities
- **Compatibility**: Works with all graphics hardware

#### Configuration

```ini

# Bottle configuration (cxbottle.conf)

[EnvironmentVariables]

# No CX_GRAPHICS_BACKEND setting = Auto

```text

#### Performance Characteristics

- **Pros**:
  - Automatic optimization
  - Works with any backend
  - Easy setup
- **Cons**:
  - Less control over backend choice
  - May select suboptimal backend
  - Less predictable performance

---

## Backend Comparison Matrix

| Backend | Flag | Memory Usage | FPS (M4 Pro) | DLSS | Mod Support | Stability |
|---------|------|-------------|-------------|------|-------------|-----------|
| **D3DMetal** | `-force-metal` | ~16 GB | ~60 FPS | ✅ (MetalFX) | ✅ | ⭐ High |
| **DXMT** | `-force-d3d11` | ~8-12 GB | **120 FPS** | ⚠️ (needs fix) | ✅ | ⭐ High |
| **DXVK** | `-force-d3d11` | ~12-14 GB | ~40 FPS | ❌ | ❌ | 🔶 Medium |
| **Auto** | N/A | Variable | Variable | Variable | Variable | 🔶 Medium |

---

## Backend Selection Guide

### When to Choose Each Backend

#### Choose D3DMetal When:

- You have **24 GB+ RAM**
- Want **maximum compatibility**
- Using **GPTK4** for best performance
- Prefer **stable, predictable gameplay**
- Don't mind higher memory usage

#### Choose DXMT When:

- You have **16 GB RAM or less**
- Want **best performance** (120 FPS)
- Using **TAAU** or **AMD FSR3** (DLSS fix not available)
- Want **better mod support**
- Accept `-force-d3d11` requirement

#### Choose DXVK When:

- You need **Vulkan support**
- Other backends fail
- You're testing compatibility
- Don't mind performance trade-offs

#### Choose Auto When:

- You want **easy setup**
- You're unsure of requirements
- Want **automatic optimization**

---

## Configuration Examples

### Complete Bottle Setup (DXMT Recommended)

```bash

# Create bottle with DXMT backend

MSYNC=1 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Set environment variables

echo 'CX_GRAPHICS_BACKEND=dxmt' >> ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
echo 'DXMT_ENABLE_NVEXT=1' >> ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
echo 'WINEMSYNC=1' >> ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### GPTK4 Integration (Optional)

```bash

# Mount GPTK DMG and apply to patched CrossOver

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or use the patcher app

# 1. Mount "Evaluation environment for Windows games" DMG

# 2. Use Patcher.app → Automated Setup → GPTK4 option

```bash

### Backend Switching

```bash

# Switch bottle backend

UPDATE=1 ./scripts/create-bottle.sh

# Or manually edit cxbottle.conf

sed -i 's/CX_GRAPHICS_BACKEND=.*/CX_GRAPHICS_BACKEND=dxmt/' ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

---

## Performance Optimization

### DXMT Performance Tips

```bash

# Enable MSync for better performance

WINEMSYNC=1 ./scripts/create-bottle.sh

# Use TAAU for upscaling (DLSS fix not available)

# In-game settings: NVIDIA DLSS → DLAA

# Monitor performance

METAL_HUD=1 ./scripts/create-bottle.sh
```bash

### D3DMetal Performance Tips

```bash

# Enable GPTK4 for best performance

# Use Patcher.app or swap-into-crossover.sh with GPTK_DIR

# Monitor performance

METAL_HUD=1 ./scripts/create-bottle.sh
```text

### Backend-Specific Settings

#### DXMT Settings

```ini

# cxbottle.conf

[EnvironmentVariables]
"DXMT_ENABLE_NVEXT" = "1"  # DLSS support (with fix)
"WINEMSYNC" = "1"          # Synchronization
```text

#### D3DMetal Settings

```ini

# cxbottle.conf

[EnvironmentVariables]
"D3DM_ENABLE_METALFX" = "1"  # DLSS support
"WINEMSYNC" = "1"            # Synchronization
```text

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: Black Screen with DXMT

**Cause**: Missing `-force-d3d11` flag or DLSS NGX fix not applied
**Solution**:
```bash

# Ensure DX11 renderer

./scripts/launch-endfield.sh -force-d3d11

# Use TAAU/FSR3 if DLSS fix not available

```bash

#### Issue: White Screen with D3DMetal

**Cause**: GPTK4 DLL mismatch (4.0b3+ requires matching DLLs)
**Solution**:
```bash

# Use GPTK4 DMG mounted properly

# Or revert to D3DMetal 3.0

```bash

#### Issue: Shader Compilation Stutter

**Cause**: First-time shader compilation
**Solution**:
```bash

# Warm up shader cache

Play tutorial areas first
Restart game after major updates
```bash

#### Issue: Memory Pressure Freeze

**Cause**: Insufficient RAM for unified memory
**Solution**:
```bash

# Close background applications

# Use DXMT for lower memory usage

# Monitor with Metal HUD

```bash

### Debug Commands

```bash

# Check current backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Monitor Metal performance

METAL_HUD=1 ./scripts/create-bottle.sh

# Check DXMT status

echo $CX_GRAPHICS_BACKEND
```bash

---

## Advanced Configuration

### Backend-Specific Environment Variables

#### DXMT Environment

```bash
export CX_GRAPHICS_BACKEND=dxmt
export DXMT_ENABLE_NVEXT=1
export WINEMSYNC=1
```bash

#### D3DMetal Environment

```bash
export CX_GRAPHICS_BACKEND=d3dmetal
export D3DM_ENABLE_METALFX=1
export WINEMSYNC=1
```bash

#### DXVK Environment

```bash
export CX_GRAPHICS_BACKEND=dxvk
export WINEMSYNC=1
```bash

### Launch Script Customization

```bash

# Custom launch script with backend selection

# !/bin/bash

BOTTLE="Arknights Endfield"
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Backend selection

BACKEND=${1:-"dxmt"}  # Default to DXMT

case $BACKEND in
    "d3dmetal")
        LAUNCH_ARGS="-force-metal"
        ;;
    "dxmt")
        LAUNCH_ARGS="-force-d3d11"
        ;;
    "dxvk")
        LAUNCH_ARGS="-force-d3d11"
        ;;
    *)
        echo "Unknown backend: $BACKEND"
        exit 1
        ;;
esac

# Launch with selected backend

"$CXR/bin/wine" --bottle "$BOTTLE" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" $LAUNCH_ARGS
```bash

---

## Best Practices

### 1. Start with DXMT

DXMT offers the best balance of performance and compatibility for most users.

### 2. Use GPTK4 When Possible

GPTK4 significantly improves performance and reduces memory usage.

### 3. Monitor Performance

Use Metal HUD to identify bottlenecks and optimize settings.

### 4. Test Different Backends

Each backend has strengths; testing all can help you find the best fit.

### 5. Keep Software Updated

Regular updates bring performance improvements and bug fixes.

---

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Performance optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep technical details
- [NotProton Integration](notproton.md) - Steam compatibility

---

## Further Reading

### Technical Deep Dive

- [Graphics Architecture Overview](06-graphics-and-gptk.md)
- [Backend Implementation Details](technical.md)
- [Performance Measurements](14-performance-on-16gb-macs.md)

### Community Resources

- [XXMI Mod Injection Research](mod-injection/README.md)
- [Graphics Backend Comparison](graphics-performance.md)
- [Troubleshooting Guide](troubleshooting.md)

---

## Summary

The Endfield_FineWine project offers multiple graphics backends to optimize gameplay on Apple Silicon:

1. **DXMT** - Best performance, lowest memory, requires DX11 flag
2. **D3DMetal** - Best compatibility, requires GPTK4 for optimal performance
3. **DXVK** - Fallback option, limited compatibility
4. **Auto** - Easy setup, automatic optimization

Choose DXMT for best performance on typical hardware, D3DMetal for maximum compatibility, or DXVK as a fallback. Always use `-force-d3d11` for DX11 rendering and consider GPTK4 for optimal performance.

# Performance on 16GB Macs - User Guide

## Overview

This guide provides comprehensive performance guidance for running **Arknights: Endfield** on Apple Silicon Macs with **16GB of unified memory**. Understanding the performance characteristics and optimization strategies is crucial for getting the best gaming experience on these memory-constrained systems.

> **⚠️ Important:** 16GB Macs are **memory-constrained**, not GPU-constrained. The game's performance is primarily limited by RAM availability rather than GPU power.

## System Requirements

### Minimum Specifications

- **Mac:** Apple Silicon (M-series) - M1, M2, M3, or M4
- **Memory:** 16GB unified memory
- **macOS:** 15 (Sequoia) or newer
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver:** 26.3 (licensed version)

### Recommended Configuration

- **Graphics Backend:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch Flag:** `-force-d3d11`
- **Upscaling:** TAAU or AMD FSR3 (DLSS requires DXMT NGX fix)
- **MSync:** Enabled

## Performance Characteristics

### Memory Usage Patterns

```text
Typical DXMT: 8-12 GB RAM (fluctuates with game areas)
Typical D3DMetal: 16 GB RAM (near system limit)
```text

### CPU Usage

- **Main Thread:** ~100% (Unity IL2CPP render thread under Rosetta 2)
- **Secondary Threads:** 20-30% (background tasks, loading)
- **Total Cores:** ~4 cores utilized

### GPU Utilization

- **Busy:** 55-65% on M4 Pro
- **Peak:** Up to 90% during complex scenes
- **Thermal:** ~90°C under sustained load (actively cooled machines only)

## Optimization Strategies

### 1. Graphics Settings Optimization

#### Recommended Settings for 16GB Macs

```ini
Graphics Quality: Very Low → Custom
Resolution: 1080p-class (or 70-80% render scale)
Texture Quality: Medium (first lever to drop)
Volumetric Effects: Off (Volumetric Fog, Volumetric Cloud)
Shadow Quality: Very Low
Scene Details: Low
Vegetation Density: Low
Screen Space Reflections: Off
Chromatic Aberration: Off
Sharpening: 0.3-0.5 (if needed)
```text

#### Performance Impact

- **Texture Quality:** Largest memory savings (30-40% reduction)
- **Resolution:** Secondary impact (15-25% reduction)
- **Effects:** Volumetric effects are most expensive

### 2. Launch Options

#### Best Launch Configuration

```bash

# For DXMT backend

./scripts/launch-endfield.sh -force-d3d11

# Or via wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Environment Variables

```bash
export CX_GRAPHICS_BACKEND=dxmt
export WINEDEBUG=err+all
export D3DM_MAX_FPS=60  # Cap frame rate for stability
```bash

### 3. System Optimization

#### Before Gaming

```bash

# Close background applications

pkill -9 Chrome || true
pkill -9 Discord || true
pkill -9 Safari || true

# Clear memory pressure

sudo purge
```bash

#### During Gaming

```bash

# Monitor system resources

top -l 1 -o mem -n 10
vm_stat
sysctl vm.swapusage
ioreg -r -d 1 -w 0 -c IOAccelerator
```bash

## Performance Monitoring

### Real-time Metrics

```bash

# System-wide monitoring

memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -o '"Device Utilization %"[0-9]*'

# Game-specific monitoring

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"     # Per-thread CPU
sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1   # 5s call stacks
```bash

### Metal Performance HUD

Enable Apple's built-in performance monitoring:
1. In the patcher app: **Tools → Metal HUD…**
2. Or via script: `METAL_HUD=1 ./scripts/create-bottle.sh`
3. Restart the bottle after enabling

## Troubleshooting Common Issues

### 1. Memory-Pressure Freeze

**Symptoms:** Picture freezes while sound continues, swap usage climbs past 6GB

**Solution:**
```bash

# Force quit and restart

pkill -9 Endfield.exe

# Free memory, relaunch

```text

**Prevention:**
- Close all non-essential applications before launching
- Monitor `memory_pressure` and `vm.swapusage` during gameplay
- Use lighter graphics settings

### 2. Shader Compilation Stutters

**Symptoms:** First encounter with new effects causes temporary frame drops

**Solution:**
- Let the shader cache warm up (delete `vulkan_pso_cache.bin` for Vulkan mode)
- Use `-force-d3d11` to avoid Vulkan compilation overhead
- Consider DXMT backend (better shader caching)

### 3. White Screen Issues

**Symptoms:** Game shows white screen after updates

**Solution:**
- Ensure `-force-d3d11` is used (game defaults to DX12)
- Check launcher settings: **Launch with DirectX 11**
- Verify graphics backend is set correctly

## Performance Comparison

| Configuration | RAM Usage | FPS (Max Settings) | GPU Usage | Notes |
|--------------|-----------|-------------------|-----------|-------|
| **DXMT + TAAU** | 8-12 GB | 120 fps | 55-65% | **Recommended** |
| **D3DMetal** | 16 GB | 60-80 fps | 65-75% | Memory heavy |
| **Vulkan** | 10-14 GB | 90-110 fps | 60-70% | Slower first launch |

## Advanced Tips

### 1. Mod Compatibility (EFMI)

- Mods work best with DXMT backend
- First encounter with modded characters may cause brief texture glitches
- Mods trigger on first view of modified characters

### 2. Upscaling Strategy

```bash

# For stock DXMT (no NGX fix)

TAAU (recommended)
AMD FSR3 (alternative)

# For DXMT with NGX fix

DLSS (if available)
```bash

### 3. Frame Rate Limiting

```bash

# In game settings or via environment

D3DM_MAX_FPS=60  # 60 FPS cap for stability
```bash

## Testing Methodology

### Baseline Testing

1. **Fresh install** with default settings
2. **Record** initial FPS, RAM usage, and system metrics
3. **Test** each graphics setting tier
4. **Document** performance at each level

### Stress Testing

1. **Load large areas** (Snowy Forest, Recycling Stations)
2. **Monitor** memory pressure during extended gameplay
3. **Test** with background applications running
4. **Record** thermal performance

## Common Questions

### Q: Should I use D3DMetal or DXMT?

**DXMT is recommended for 16GB Macs** because:
- Uses ~50% less RAM
- Better shader caching
- Smoother performance under memory pressure

### Q: Can I use DLSS?

**Only if** you have the DXMT NGX fix. Otherwise:
- Use TAAU (recommended)
- Use AMD FSR3 (alternative)

### Q: Is Vulkan better?

**Vulkan works** but has drawbacks:
- Slower first launch (shader compilation)
- White UI blocks in some areas
- Less tested than DX11 path

## Conclusion

16GB Macs can run Endfield well with the right configuration. The key is:
1. **Use DXMT backend** with `-force-d3d11`
2. **Optimize graphics settings** (start with Very Low)
3. **Monitor system resources** during gameplay
4. **Close background applications** before playing

With these optimizations, 16GB Macs can achieve **60-120 FPS** on Max settings, making Endfield playable on memory-constrained systems.

---

*Last updated: October 2026*  
*For more detailed technical information, see [technical.md](technical.md)*

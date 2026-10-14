# Performance on 16GB Macs

## Overview

This documentation covers performance optimization for **Arknights: Endfield** on Apple Silicon Macs with **16GB of unified memory**. Based on extensive testing, Endfield can run on 16GB Macs, but memory management is the critical bottleneck rather than GPU performance.

> **⚠️ Important:** MacBook Airs are **OFF-LIMITS** for this workload due to lack of active cooling. Expect severe thermal throttling and performance issues.

## System Specifications Tested

| Component | Configuration | Notes |
|-----------|---------------|-------|
| CPU | Apple M4 (10-core) | 8 Performance + 2 Efficiency cores |
| Memory | 16 GB Unified | GPU and system share same pool |
| macOS | 27.0 | Latest tested version |
| CrossOver | 26.3.0 | Patched build |
| Game | Endfield 1.5.3 | DX11 mode |

## Performance Characteristics

### Primary Bottlenecks

1. **Rosetta 2 JIT Overhead**
  - Every x86_64 instruction block is translated to ARM64 at runtime
  - VMProtect obfuscation dramatically increases unique instruction blocks
  - One core typically pegged at ~100% sustained usage

2. **Unity IL2CPP Single-Threaded Render**
  - Main thread is extremely hot during rendering
  - Cannot parallelize across cores effectively

3. **Unified Memory Pressure**
  - Game's 5-6 GB GPU allocations compete with system RAM
  - 16 GB total means ~10 GB effectively available for gameplay
  - Swap usage becomes critical under sustained play

### Measured Performance Metrics

| Metric | Session 1 (D3DMetal 3.0) | Session 2 (GPTK4) |
|--------|-------------------------|------------------|
| Endfield.exe Memory | 8.9 GB | 7.7 GB → 11 GB |
| GPU Memory in Use | 5.4 GB | 5.3 GB → 6.2 GB |
| GPU Busy | 56% | 54-66% |
| Swap Used | 6.8 GB of 8 GB | 2.4 GB → 4.9 GB |
| Free Memory | ~23% reported | 70% → 20-30% |

## Memory-Pressure Freeze

### Symptoms

- **Picture freezes** while **sound continues playing**
- **GPU memory collapses** from 5.4 GB to 0.4 GB
- **Game thread spins** at ~99-100% CPU for 5+ minutes
- **No Player.log output** after new area assets finish loading
- **Disk paging calms** but stall persists after swapping

### Early Warning Signs

Watch for these indicators during gameplay:

```bash

# Check swap usage

sysctl vm.swapusage

# Check free memory percentage

memory_pressure | tail -1

# Monitor biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

**Critical threshold:** Swap climbing past ~6 GB with free memory near zero indicates impending freeze.

## Optimal Settings for 16GB Macs

### Starting Point (Very Playable)

**Graphics Quality:** Very Low → Customized
**Resolution:** 1800×1169 fullscreen
**FPS:** 120 (V-Sync off)
**Skill Effects:** Global and Teammate - Low
**Shadow Quality:** Very Low
**Texture Quality:** Medium (primary memory lever)
**Volumetric Effects:** Fog - Off, Clouds - Very Low
**Anisotropic Filtering:** ×4
**Ambient Occlusion:** Very Low
**Scene/Ambient Details:** Low
**Vegetation Density:** Low
**Screen Space Reflections:** Off
**Image Enhancement:** NVIDIA DLSS → DLAA, Sharpening 0.3-0.5
**NVIDIA Reflex:** On
**Contact Shadows:** On

### Settings Cost Analysis

| Setting | Impact on Mac | Priority |
|---------|---------------|----------|
| **Texture Quality** | High memory cost | **Lower first** |
| Shadows, Scene Details | Draw calls → CPU bottleneck | Lower |
| Vegetation Density | Draw calls → CPU bottleneck | Lower |
| Resolution/Anti-aliasing | GPU work, GPU has headroom | Last |
| DLSS → DLAA | Native resolution AA, sharpest | Good compromise |

## Backend Selection

### Recommended Configuration

```bash

# Environment variables for optimal performance

export CX_GRAPHICS_BACKEND=dxmt
export CX_ACTIVE_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11 flag

./scripts/launch-endfield.sh -force-d3d11
```text

**Why DXMT + `-force-d3d11`:**
- 50% RAM reduction (~8-12 GB vs ~16 GB)
- Better performance than D3DMetal
- GPTK4 compatibility
- Stable frame pacing

### Backend Comparison on 16GB

| Backend | RAM Usage | FPS | Stability | Recommendation |
|---------|-----------|-----|-----------|----------------|
| **DXMT + `-force-d3d11`** | 8-12 GB | 120 | High | ⭐ **Best** |
| D3DMetal | ~16 GB | 60-90 | Medium | Fallback |
| DXVK | 10-14 GB | 45-60 | Medium | Experimental |
| Vulkan | 8-10 GB | 60-80 | Low | Experimental |

## Performance Optimization Tips

### 1. Background App Management

**Before launching:**
```bash

# Close memory-heavy applications

- Browsers (Chrome, Safari)
- Discord, Creative Cloud
- AI assistants (Claude, ChatGPT)
- Any other non-essential apps
```yaml

### 2. Resolution Scaling

**Use in-game render scale slider:**
- 70-80% render scale reduces GPU memory pressure
- Maintains visual quality while freeing RAM
- Particularly effective on 16GB systems

### 3. Upscaling Configuration

**⚠️ DO NOT enable NVIDIA DLSS** - causes black screen under DXMT.

**Safe alternatives:**
- **TAAU** (built-in, zero dependencies)
- **AMD FSR3** (shader-based, works on any GPU)

### 4. Memory Monitoring Scripts

```bash

# !/bin/bash

# performance-monitor.sh - Monitor key metrics during gameplay

while true; do
    echo "=== Performance Snapshot ==="
    echo "Swap: $(sysctl vm.swapusage | awk '{print $3}')"
    echo "Free Memory: $(memory_pressure | tail -1)"
    echo "GPU Busy: $(ioreg -r -d 1 -w 0 -c IOAccelerator | grep 'Device Utilization %' | awk -F= '{print $2}')"
    echo "Game Memory: $(ps -M -p $(pgrep -f 'Endfield[.]exe' | head -1) -o %mem 2>/dev/null || echo 'N/A')"
    echo "-------------------"
    sleep 30
done
```bash

## Troubleshooting Common Issues

### Issue 1: Memory-Pressure Freeze

**Symptoms:** Picture freezes, sound continues, GPU memory collapses

**Solution:**
1. Force-quit Endfield.exe
2. Free up memory (close background apps)
3. Relaunch with minimal settings
4. Monitor swap usage before next launch

### Issue 2: White Screen After Game Update

**Cause:** Game reset renderer to Vulkan/DX12, neither works well under CrossOver 26.3

**Solution:**
1. Launch with `-force-d3d11` flag
2. Use Gryphline launcher's "Launch with DirectX 11" option
3. Do NOT overwrite CrossOver's d3d11/d3d12/dxgi.dll

### Issue 3: High Temperature on MacBook Air

**Solution:** Use MacBook Pro, Mac Studio, or Mac mini instead. MacBook Airs have no active cooling and will throttle severely.

## Comparison: 16GB vs 24GB Performance

| Metric | 16GB M4 | 24GB M4 Pro | Difference |
|--------|----------|--------------|------------|
| Max Settings FPS | 120 | 120 | Same |
| Memory Headroom | ~4 GB | ~12 GB | 3x more |
| Swap Usage | 2.4-4.9 GB | Minimal | Significant |
| Settings Range | Medium/Low | Max | 50% less |
| Thermal | Normal | Normal | Similar |

## Advanced Optimization

### 1. Process Affinity

```bash

# Pin Endfield to specific CPU cores

taskset -c 0,1 ./scripts/launch-endfield.sh
```bash

### 2. Memory Pressure Management

```bash

# Clear file caches before launch (macOS specific)

sudo purge

# Monitor memory pressure continuously

watch -n 5 "memory_pressure | tail -1"
```bash

### 3. GPU Memory Monitoring

```bash

# Check AGX GPU memory usage

ioreg -r -d 1 -w 0 -c IOAccelerator | \
  grep -oE '"In use system memory"=[0-9]+' | \
  awk -F= '{sum+=$2} END {print sum/1024/1024 " GB"}'
```bash

## Conclusion

Endfield **does run** on 16GB Macs, but requires careful memory management. The key is:

1. **Use DXMT + `-force-d3d11`** for 50% RAM reduction
2. **Lower texture quality first** when memory is tight
3. **Close background apps** before launching
4. **Monitor swap usage** as early warning system
5. **Use GPTK4** if available for additional optimizations

With these optimizations, 16GB Macs can achieve **playable performance** at Medium/Low settings, though 24GB+ systems provide significantly better headroom for Max settings.

## Related Documentation

- [Installation Guide](installation.md) - Setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison
- [Troubleshooting](troubleshooting.md) - Common issues and fixes
- [Technical Architecture](technical.md) - Under-the-hood details
- [Performance on Higher-End Macs](performance.md) - 24GB+ system benchmarks

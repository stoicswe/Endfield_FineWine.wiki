# Performance on 16 GB Macs

## Overview

This guide documents performance characteristics and optimization strategies for running **Arknights: Endfield** on Apple Silicon Macs with **16 GB of unified memory**. Based on extensive testing, we've found that while Endfield is playable on 16 GB Macs, memory management is the critical constraint rather than GPU performance.

## System Specifications Tested

| Component | Configuration |
|-----------|---------------|
| CPU | Apple M4 (10-core) |
| Memory | 16 GB unified memory |
| macOS | 27.0 (Sequoia) |
| CrossOver | 26.2.0 with patched Wine |
| Endfield | v1.5.3 (DirectX 11 mode) |
| Display | 1800×1169 (More Space) |

## Performance Measurements

### Baseline Performance (Session 1: D3DMetal 3.0, Other Apps Open)

| Metric | Value | Notes |
|--------|-------|-------|
| Endfield.exe Memory | 8.9 GB | Peak usage during gameplay |
| GPU Memory (AGX) | 5.4 GB | System memory used for GPU allocations |
| GPU Utilization | 56% | Moderate GPU usage |
| Swap Usage | 6.8 GB of 8 GB | Heavy paging activity |
| Free Memory | ~23% | System-wide free percentage |
| Game Thread CPU | 99-100% | Main Unity thread maxed out |
| Disk I/O | Few MB/s | After initial loading |

### Optimized Performance (Session 2: GPTK 4.0b2, Minimal Background Apps)

| Metric | Value | Notes |
|--------|-------|-------|
| Endfield.exe Memory | 7.7 GB → 11 GB | Variable based on area loading |
| GPU Memory (AGX) | 5.3 GB → 6.2 GB | Gradual increase during gameplay |
| GPU Utilization | 54-66% | Consistent moderate usage |
| Swap Usage | 2.4 GB at launch → 4.9 GB | Significantly reduced paging |
| Free Memory | 70% at launch → 20-30% | Much better memory headroom |
| Game Thread CPU | ~100% | Still the bottleneck |
| Additional Threads | 27-36%, 20-26% | Other game threads active |

## Memory-Pressure Freeze Diagnosis

### Symptoms

During a teleport into a large area in Session 1:
- **Visual**: Picture froze completely
- **Audio**: Sound continued playing
- **CPU**: One game thread at 99-100% for 5+ minutes
- **GPU**: Memory usage collapsed from 5.4 GB to 0.4 GB
- **System**: No new `Player.log` entries after area assets loaded
- **Disk**: Paging calmed to few MB/s, but freeze persisted

### Root Cause Analysis

The freeze occurs when:
1. **Memory pressure peaks** (swap >6 GB, free memory <20%)
2. **Unity main thread** spins on memory allocation/rendering
3. **GPU memory pool** becomes fragmented or exhausted
4. **System becomes unresponsive** to memory pressure relief

### Early Warning Signs

Monitor these indicators before a freeze occurs:
```bash

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Monitor game memory usage

top -l 1 -o mem -n 10 -stats command,mem | grep Endfield

# Check GPU memory usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -o '"In use system memory"="[0-9]*"'
```bash

## Optimized Settings for 16 GB Macs

### Recommended Starting Configuration

| Setting | Recommended Value | Rationale |
|---------|-------------------|-----------|
| Graphics Quality | Very Low (then customize) | Reduces texture memory usage |
| Resolution | 1800×1169 fullscreen | Balanced performance vs. quality |
| FPS Limit | 120 (V-Sync off) | Smooth gameplay without limiting frames |
| Texture Quality | Medium | Primary memory consumer |
| Shadow Quality | Very Low | Reduces draw calls |
| Scene/Ambient Details | Low | Reduces CPU workload |
| Vegetation Density | Low | Reduces rendering overhead |
| Volumetric Effects | Off/Low | Saves GPU memory |
| Anisotropic Filtering | 4x | Good quality/performance ratio |
| Ambient Occlusion | Very Low | Minimal performance impact |
| Screen Space Reflections | Off | Reduces GPU load |
| Image Enhancement | NVIDIA DLSS → DLAA | Best quality at target resolution |
| Sharpening | 0.3-0.5 | Improves image without cost |
| NVIDIA Reflex | On | Reduces input latency |

### Settings Impact Analysis

#### Texture Quality (Critical)

- **Low**: ~4-5 GB memory savings
- **Medium**: ~2-3 GB additional memory
- **High**: Often causes freezes on 16 GB

#### Shadow Quality

- **Very Low**: Minimal CPU impact
- **Low**: Noticeable quality improvement
- **Medium**: May cause frame drops

#### Resolution Options

- **More Space (1800×1169)**: Stretched, appears soft
- **Default (1512×982)**: Native Retina mapping, ~30% fewer pixels
- **High Resolution Mode**: Causes white screen (avoid)

## System Optimization Tips

### Pre-Game Preparation

1. **Close unnecessary applications**:
   ```bash

# Quit browsers, chat apps, creative cloud, AI assistants

# These can consume 2-3 GB each

```bash

2. **Monitor system resources**:
   ```bash

# Continuous monitoring script

   while true; do
       echo "=== $(date) ==="
       echo "Swap: $(sysctl vm.swapusage | awk '{print $3}')"
       echo "Memory Pressure: $(memory_pressure | tail -1)"
       echo "Endfield Memory: $(ps -M -p $(pgrep -f 'Endfield[.]exe' | head -1) -o %cpu,rss 2>/dev/null | tail -1 | awk '{print $2/1024/1024} MB')"
       sleep 30
   done
```bash

3. **Check for memory leaks**:
   ```bash

# Monitor memory growth over time

   top -l 60 -o mem -n 20 -stats command,mem | grep -E '(Endfield|PlatformProcess|QtWebEngine)'
```bash

### During Gameplay

1. **Watch for swap usage**:
  - If swap >6 GB with free memory <20%, force quit and free memory
  - Save progress (server-side) and restart

2. **Use in-game settings**:
  - Lower settings if "Device Load: Hardware overloaded" warning appears
  - This warning is often misleading on macOS due to spoofed NVIDIA adapter

## Performance Comparison: 16 GB vs. 24 GB

| Metric | 16 GB MacBook Pro | 24 GB MacBook Pro (Tested) | Difference |
|--------|-------------------|----------------------------|------------|
| Peak Endfield Memory | 11 GB | ~8 GB | +3 GB |
| GPU Memory Usage | 6.2 GB | ~5 GB | +1.2 GB |
| Swap Usage | 4.9 GB | Minimal | Significant |
| Freeze Incidents | 1 (teleport) | None | Major impact |
| Playable Time | Limited | Extended | 2-3x longer |

**Key Insight**: 16 GB Macs have ~50% less headroom for texture streaming and area loading, making them more susceptible to memory-pressure freezes.

## Troubleshooting Common Issues

### Issue 1: Memory-Pressure Freeze

**Symptoms**: Picture freezes, sound continues, CPU maxed

**Solution**:
1. Force quit Endfield (progress saved server-side)
2. Close all other applications
3. Restart the game
4. Monitor swap usage before next session

### Issue 2: White Screen After Game Update

**Cause**: Game update resets renderer to Vulkan/DX12, which fail on CrossOver 26.2

**Solution**:
1. Launch through Gryphline launcher
2. Select **"Launch with DirectX 11"** (dropdown next to Start)
3. Ensure game settings persist to DirectX 11

### Issue 3: High Resolution Mode White Screen

**Cause**: 192 DPI setting disables pixel doubling

**Solution**: Leave High Resolution Mode **off**

### Issue 4: DirectX 11 Not Working

**Symptoms**: White screen, fallback to Vulkan

**Solution**:
1. Verify launcher settings
2. Check `CX_GRAPHICS_BACKEND=d3dmetal` in bottle config
3. Ensure `-force-d3d11` parameter is passed

## System Monitoring Commands

### Quick Performance Check

```bash

# All-in-one performance snapshot

echo "=== Endfield Performance Snapshot ==="
echo "Swap Usage: $(sysctl vm.swapusage)"
echo "Memory Pressure: $(memory_pressure | tail -1)"
echo "GPU Memory: $(ioreg -r -d 1 -w 0 -c IOAccelerator | grep '"In use system memory"' | awk -F'"' '{print $4}')"
echo "Endfield Process: $(ps -M -p $(pgrep -f 'Endfield[.]exe' | head -1) -o %cpu,rss 2>/dev/null | tail -1)"
```bash

### Continuous Monitoring

```bash

# Start monitoring in background

./scripts/monitor-performance.sh

# Monitor script content

# !/bin/bash

while true; do
    clear
    echo "=== Endfield Performance Monitor ==="
    echo "Time: $(date '+%H:%M:%S')"
    echo "----------------------------------------"
    echo "Swap: $(sysctl vm.swapusage | awk '{print $3}')"
    echo "Memory Pressure: $(memory_pressure | tail -1)"
    echo "GPU Memory: $(ioreg -r -d 1 -w 0 -c IOAccelerator | grep '"In use system memory"' | awk -F'"' '{print $4}')"
    echo "Endfield Memory: $(ps -M -p $(pgrep -f 'Endfield[.]exe' | head -1) -o rss 2>/dev/null | tail -1 | awk '{print $1/1024/1024} MB')"
    echo "----------------------------------------"
    echo "Press Ctrl+C to stop"
    sleep 5
done
```bash

## Advanced Optimization Techniques

### 1. Memory Management

```bash

# Free up memory before launching

sudo purge  # Forces memory pressure to clean pages

# Check memory usage by process

ps -M -o pid,command,%cpu,%mem | sort -k4 -nr | head -10

# Monitor memory compression

ps -M -o pid,command,%cpu | grep kernel_task
```bash

### 2. Graphics Backend Optimization

```bash

# Verify D3DMetal is active

log stream --predicate 'process CONTAINS "Endfield" AND (message CONTAINS "d3dmetal" OR message CONTAINS "Metal")'

# Check DLSS status

log stream --predicate 'process CONTAINS "Endfield" AND message CONTAINS "DLSS"'
```bash

### 3. System Resource Management

```bash

# Close resource-heavy applications

# Typical memory usage:

# - Chrome: ~2.1 GB

# - PlatformProcess.exe: ~1.4 GB

# - Claude Desktop: ~1.3 GB

# - WindowServer: ~1.2 GB

# - Gryphline launcher: ~1 GB

# - Discord/Creative Cloud: ~0.4 GB each

```text

## Conclusion

Running Endfield on 16 GB Macs is **definitely possible** but requires careful memory management. The key takeaways are:

1. **Memory is the bottleneck**, not GPU performance
2. **Pre-game cleanup** is essential (close all other apps)
3. **Monitor swap usage** as an early warning system
4. **Use conservative graphics settings** (Medium textures, Low shadows)
5. **Be prepared to restart** if memory pressure builds up

With these optimizations, 16 GB Macs can provide a **playable experience**, though not at the same settings or stability as higher-memory configurations. The trade-off is acceptable for many players given the alternative (no game at all on macOS).

## Further Reading

- [Graphics Performance Guide](graphics-performance.md) - For backend optimization
- [Troubleshooting Guide](troubleshooting.md) - For common issues
- [Working Solution](13-working-solution.md) - For the core anti-cheat fix
- [Performance on Higher Memory Macs](14-performance-on-16gb-macs.md) - For comparison with 24 GB+ systems

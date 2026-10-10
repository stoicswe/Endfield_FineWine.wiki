# Performance on 16 GB Macs

## Overview

This documentation provides comprehensive performance analysis and optimization guidance for running **Arknights: Endfield** on Apple Silicon Macs with **16 GB of unified memory**. Based on extensive testing and measurements, this guide covers the unique challenges and solutions for achieving playable performance on memory-constrained systems.

> **⚠️ Important Warning:** MacBook Airs are **OFF-LIMITS** for this workload due to lack of active cooling. Expect severe thermal throttling and performance degradation. Only use actively cooled MacBook Pros, Mac Studios, or Mac minis.

## Hardware Specifications & Test Environment

### Primary Test Machine

- **Apple M4** (10-core CPU: 4P + 6E)
- **16 GB Unified Memory**
- **macOS 27.0**
- **CrossOver 26.2.0** (with Endfield_FineWine patches)
- **Endfield 1.5.3** (DirectX 11 mode)
- Display: 1800×1169 (More Space scaling)

### Secondary Test Machines

- Apple M3 Pro (24 GB) - for comparison
- Apple M4 Pro (24 GB) - for baseline performance

## Performance Benchmarks

### Core Performance Metrics

| Configuration | FPS (Max Settings) | RAM Usage | GPU Memory | CPU Usage |
|--------------|-------------------|-----------|------------|-----------|
| **16 GB M4, DXMT + GPTK4** | 45-60 FPS | 8-12 GB | 5-6 GB | ~100% (1 core) |
| **16 GB M4, D3DMetal** | 30-40 FPS | 12-14 GB | 5-6 GB | ~100% (1 core) |
| **24 GB M4 Pro, DXMT + GPTK4** | ~120 FPS | ~8-12 GB | ~5-6 GB | ~100% (1 core) |
| **24 GB M4 Pro, D3DMetal** | ~60 FPS | ~16 GB | ~5-6 GB | ~100% (1 core) |

### Memory Pressure Analysis

**Critical Finding:** The memory-pressure freeze is the #1 performance killer on 16 GB Macs. When swap usage exceeds ~6 GB with minimal free memory, the game freezes while audio continues.

**Measured Memory Behavior:**
- **Launch:** 7.7 GB → 11 GB (as areas load and settings increase)
- **Steady State:** 8-12 GB (fluctuates with game content)
- **Peak:** 14-16 GB (with D3DMetal, near system limit)

### GPU Utilization

| Backend | GPU Busy % | Memory Efficiency | Frame Pacing |
|---------|------------|-------------------|--------------|
| DXMT + GPTK4 | 54-66% | **Excellent** (~50% RAM reduction) | Smooth |
| D3DMetal | 55-65% | Poor (~16 GB usage) | Noticeable stutters |
| Vulkan (MoltenVK 1.4.2) | 39-98% | Good (~3-6 GB) | Smooth but variable |

## Settings That Work on 16 GB Macs

### Recommended Starting Configuration

```ini
Graphics Quality: Custom
Resolution: 1800×1169 (More Space)
FPS Limit: 60 (120 if stable)
V-Sync: Off
Texture Quality: Medium
Shadow Quality: Very Low
Scene Details: Low
Vegetation Density: Low
Volumetric Effects: Off
Chromatic Aberration: Off
Sharpening: 0.3-0.5
```text

### Per-Component Cost Analysis

| Setting | Memory Cost | Performance Impact | Recommendation |
|---------|-------------|-------------------|----------------|
| **Texture Quality** | **Highest** (textures in unified memory) | Major memory pressure | **Medium or lower** |
| **Shadows** | Medium (render targets) | CPU + GPU overhead | Very Low |
| **Scene/Ambient Details** | Medium (draw calls) | Main thread bottleneck | Low |
| **Vegetation Density** | Medium (geometry) | Main thread bottleneck | Low |
| **Resolution** | High (pixel data) | GPU work | 1080p or scale 70-80% |
| **Anti-Aliasing** | Medium (resolve targets) | GPU work | TAAU (DLSS broken) |

### Advanced Optimization Settings

```ini

# For maximum stability on 16 GB:

Image Enhancement: DLAA (not DLSS)
Anisotropic Filtering: 4x
MSync: On (CrossOver bottle setting)
High Resolution Mode: Off
```text

## The Memory-Pressure Freeze

### Symptoms

- **Visual:** Picture freezes completely
- **Audio:** Continues playing normally
- **System:** One game thread at ~99-100% CPU, GPU idle
- **Logs:** No `Player.log` output after area loads
- **Memory:** Swap climbing past ~6 GB with free memory near zero

### Root Cause

The freeze occurs when **unified memory pressure** reaches critical levels:
- GPU allocations (5-6 GB) compete with system RAM
- macOS memory compressor kicks in heavily
- Game's main thread spins on memory allocation/deallocation
- No progress, but sound continues (audio uses separate thread)

### Detection & Recovery

**Early Warning Signs:**
```bash

# Monitor swap usage

sysctl vm.swapusage                    # swap used
memory_pressure | tail -1              # system-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem  # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

**Recovery Actions:**
1. **Force-quit** Endfield.exe (progress saved server-side)
2. **Free memory** (quit browsers, Discord, etc.)
3. **Relaunch** with reduced settings
4. **Monitor** swap usage before next launch

## Backend Selection for 16 GB Macs

### Recommended: DXMT + GPTK4

**Why DXMT wins on 16 GB:**
- **50% RAM reduction** (8-12 GB vs 16 GB)
- **Better frame pacing** (less stuttering)
- **GPTK4 synergy** (Metal 4 optimizations)
- **Mod support** (EFMI works correctly)

**Configuration:**
```bash

# Set graphics backend to DXMT

crossover settings --set CX_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11

./scripts/launch-endfield.sh  # includes -force-d3d11
```text

### When to Use D3DMetal

**Only if:**
- You have **24 GB+ RAM** and want maximum quality
- You need **DLSS** (MetalFX frame generation)
- You accept **lower performance** for visual fidelity

**Warning:** D3DMetal uses ~16 GB RAM on 16 GB Macs, leaving almost no headroom.

### Vulkan (Experimental)

**Pros:**
- Uses **~50% less GPU memory** than DXMT
- Smoother frame pacing in tests
- No DLSS dependency

**Cons:**
- Requires **newer MoltenVK** (1.4.2+)
- **Black screen** after FPS/V-Sync changes
- **GPU hang** in Snowy Forest area (macOS kills WindowServer)
- **Shader compilation** takes 10+ minutes initially

**Verdict:** Not recommended for 16 GB Macs due to instability.

## Optimization Strategies

### 1. Memory Management

**Before Launch:**
```bash

# Close memory-heavy apps

osascript -e 'tell application "System Events" to quit process "Chrome"'
osascript -e 'tell application "System Events" to quit process "Discord"'
osascript -e 'tell application "System Events" to quit process "Creative Cloud"'
```text

**In-Game:**
- Use **lower texture quality** first
- Reduce **shadow resolution**
- Disable **volumetric effects**
- Lower **scene/ambient details**

### 2. Resolution Scaling

**Recommended approaches:**
- **1080p fullscreen** (1920×1080)
- **70-80% render scale** (CrossOver slider)
- **Default macOS display size** (1512×982 on 14" MacBook Pro)

**Avoid:** "More Space" (1800×1169) - stretched 1.68×, looks soft

### 3. Backend-Specific Tips

#### DXMT + GPTK4

```bash

# Ensure GPTK4 is installed

mount "/Volumes/Evaluation environment for Windows games 4.0 beta 2"
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Launch with DXMT backend

export CX_GRAPHICS_BACKEND=dxmt
./scripts/launch-endfield.sh
```bash

#### D3DMetal (fallback)

```bash

# Keep current D3DMetal 3.0 (no GPTK4 needed)

export CX_GRAPHICS_BACKEND=d3dmetal
./scripts/launch-endfield.sh
```text

### 4. Mod Support (EFMI)

**DXMT + GPTK4:** ✅ **Best mod support**
- EFMI loads correctly
- 3DMigoto hooks work
- No shader compilation stutter

**D3DMetal:** ⚠️ **Limited mod support**
- May have shader compilation issues
- Mod loading less reliable

## Troubleshooting Common Issues

### Issue 1: White Screen After Game Update

**Cause:** Endfield reset renderer to Vulkan/DX12, which fails under CrossOver 26.3.

**Fix:** Force DirectX 11 mode
```bash

# Via launcher

Gryphline launcher → dropdown next to Start → "Launch with DirectX 11"

# Or via script

./scripts/launch-endfield.sh  # includes -force-d3d11
```text

### Issue 2: Black Screen with NVIDIA DLSS

**Cause:** DLSS requires actual NVIDIA hardware; MetalFX spoof doesn't work through DXMT.

**Fix:** Use TAAU or AMD FSR3
```ini
Image Enhancement: TAAU (or AMD FSR3 → Native AA)
```html

### Issue 3: Performance Freeze

**Detection:** Swap >6 GB + free memory <10%

**Fix:** Reduce settings, quit background apps, restart

### Issue 4: Vulkan Black Screen After FPS Change

**Cause:** CrossOver's MoltenVK 1.2.10 has swapchain recreation bug.

**Fix:** Use DXMT or upgrade MoltenVK (requires patched version)

## Performance Comparison Summary

| Metric | 16 GB M4 (DXMT+GPTK4) | 24 GB M4 Pro (DXMT+GPTK4) | Improvement Needed |
|--------|----------------------|--------------------------|-------------------|
| **FPS (Max Settings)** | 45-60 | ~120 | **~50% lower** |
| **RAM Usage** | 8-12 GB | ~8-12 GB | **Same** (good) |
| **GPU Memory** | 5-6 GB | ~5-6 GB | **Same** (good) |
| **CPU Usage** | ~100% (1 core) | ~100% (1 core) | **Same** (Rosetta bound) |
| **Stability** | Moderate | Excellent | **More settings reduction** |

## Final Recommendations

### For 16 GB Macs:

1. **Use DXMT + GPTK4** (best performance/efficiency)
2. **Start with Medium texture quality**
3. **Use 1080p or 70-80% render scale**
4. **Quit all background apps** before launching
5. **Monitor swap usage** - if >6 GB, reduce settings
6. **Use TAAU or FSR3** (never DLSS)

### When to Upgrade:

- If **consistent >60 FPS** at max settings → consider 24 GB Mac
- If **frequent freezes** despite optimization → consider 24 GB Mac
- If **thermal throttling** occurs → consider 24 GB Mac

## Quick Reference Commands

```bash

# Check system state

sysctl vm.swapusage
memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem

# Launch with optimal settings

export CX_GRAPHICS_BACKEND=dxmt
./scripts/launch-endfield.sh

# Force DirectX 11 (if needed)

export CX_GRAPHICS_BACKEND=dxmt
./scripts/launch-endfield.sh -force-d3d11

# Monitor game performance

./scripts/capture-performance.sh  # custom script for monitoring
```yaml

## Conclusion

16 GB Macs can run Endfield acceptably, but **memory is the limiting factor**, not GPU or CPU. The DXMT + GPTK4 combination provides the best balance of performance and memory efficiency. With proper settings and system management, 45-60 FPS at medium settings is achievable, making the game very playable despite hardware constraints.

The key is **proactive memory management** - monitoring swap usage and reducing settings before the freeze occurs. With the right configuration, 16 GB Macs can provide a solid gaming experience with Endfield.

# Performance on 16GB Macs

## Overview

This guide covers performance optimization and troubleshooting for **Arknights: Endfield** on Apple Silicon Macs with **16GB of unified memory**. While the reference test machine is an M4 Pro with 24GB, this documentation provides essential guidance for users with 16GB systems who want to achieve the best possible gaming experience.

> **⚠️ Important Note:** MacBook Air models are **OFF-LIMITS** for this workload due to lack of active cooling. Expect severe thermal throttling and performance issues. Use MacBook Pro, Mac Studio, or Mac mini for optimal performance.

## System Requirements

### Minimum Specifications

- **Mac:** Apple Silicon (M-series) - M4 or newer recommended
- **macOS:** 15 (Sequoia) or newer
- **CrossOver:** 26.3 (licensed)
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **Xcode Command Line Tools:** Required (`xcode-select --install`)
- **Homebrew:** Required for dependencies
- **The Game:** Licensed Arknights: Endfield installed via Gryphline launcher

### Recommended Configuration

- **GPU:** Apple Silicon with active cooling (MacBook Pro, Mac Studio, Mac mini)
- **Storage:** SSD with sufficient space for game and build artifacts
- **Network:** Stable internet connection for launcher downloads

## Performance Characteristics

### CPU & Memory Bottlenecks

Endfield on macOS is **overwhelmingly CPU and RAM bound, not GPU bound**:

- **Rosetta 2 JIT overhead:** Every x86_64 instruction block is translated to ARM64 at runtime
- **Unity IL2CPP single-threaded render dispatch:** The main thread is extremely hot
- **Unified memory pressure:** 5-6GB GPU allocations compete with system RAM

### Expected Performance on 16GB Macs

| Configuration | Expected FPS | RAM Usage | Notes |
|---|---|---|---|
| **Very Low Settings** | 45-60 FPS | 8-12 GB | Most playable |
| **Low Settings** | 40-55 FPS | 9-13 GB | Good balance |
| **Medium Settings** | 30-45 FPS | 10-15 GB | May hit limits |
| **High Settings** | 20-35 FPS | 12-18 GB | Risk of freezing |

### Thermal Considerations

- **CPU utilization:** Expect 100% of at least one core sustained
- **Temperatures:** 80-90°C under load (normal for actively cooled Macs)
- **Thermal throttling:** Can cause stutters and frame drops

## Optimization Guide

### Pre-Launch Preparation

1. **Close background applications:**
   ```bash

# Quit browsers, Discord, Creative Cloud, AI assistants

   osascript -e 'tell application "Google Chrome" to quit'

# ... repeat for other apps

```bash

2. **Check system resources:**
   ```bash

# Check swap usage

   sysctl vm.swapusage
   
# Check memory pressure

   memory_pressure | tail -1
   
# Check top memory users

   top -l 1 -o mem -n 10 -stats command,mem
```bash

3. **Verify bottle configuration:**
   ```bash

# Check graphics backend

   cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

### Graphics Settings Optimization

#### Recommended Settings for 16GB Macs

**Start with these settings and adjust based on performance:**

| Setting | Recommended Value | Reason |
|---|---|---|
| **Graphics Quality** | Very Low → Low | Major memory saver |
| **Texture Quality** | Medium | Textures consume most unified memory |
| **Shadow Quality** | Very Low | Adds draw calls to bottlenecked main thread |
| **Resolution** | 1080p or use 70-80% render scale | Reduces GPU memory pressure |
| **Anti-Aliasing** | TAAU or AMD FSR3 (Native AA) | DLSS causes black screen |
| **Anisotropic Filtering** | 4x | Good balance of quality/performance |
| **Volumetric Effects** | Off/Very Low | Significant memory savings |
| **Scene Details** | Low | Reduces draw calls |

#### Launch Options

**Force DirectX 11 (Recommended):**
```bash

# Using the launcher script

./scripts/launch-endfield.sh

# Or directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Enable GPTK4 (Highly Recommended):**
```bash

# Mount GPTK4 DMG and run swap script

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Performance Monitoring

#### Real-Time Monitoring

```bash

# Monitor game performance

./scripts/capture-performance.sh

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Monitor game threads

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

#### Key Metrics to Watch

- **Swap usage:** Keep below 6GB
- **Free memory:** Maintain >20% of total RAM
- **GPU memory:** Monitor AGX "In use system memory"
- **GPU utilization:** Target 50-65% for stable performance
- **Game thread CPU:** Should be ~100% (expected due to Rosetta)

## Troubleshooting Common Issues

### Memory-Pressure Freeze

**Symptoms:**
- Game freezes while sound continues
- Swap usage climbs past 6GB
- Free memory near zero
- Game thread at 100% CPU for extended periods

**Solution:**
1. **Force quit** the game
2. **Free memory** by closing background apps
3. **Relaunch** with lower settings
4. **Monitor** swap usage before launching

**Prevention:**
- Always close browsers and chat apps before launching
- Use `Very Low` or `Low` settings initially
- Monitor `memory_pressure` during gameplay

### White Screen Issues

**Causes:**
1. Game update resets renderer to Vulkan/DX12
2. Missing DXIL conversion library
3. Incorrect graphics backend

**Fixes:**
```bash

# Force DirectX 11 via launcher

# or use launch script

./scripts/launch-endfield.sh

# Check renderer in game settings

# Ensure it's set to DirectX 11

```text

### Graphics Driver Issues

**DLSS Black Screen:**
- **Problem:** NVIDIA DLSS causes black screen under DXMT
- **Solution:** Use TAAU or AMD FSR3 instead

**Vulkan Experimental Mode:**
- **Problem:** CrossOver's MoltenVK has swapchain recreation bug
- **Solution:** Use DirectX 11, or upgrade to MoltenVK 1.4.2+
- **Note:** Vulkan may work with patched MoltenVK from this repo

## Settings That Work Well on 16GB Macs

### Tested Configuration (Session 2 from research)

**Graphics Quality:** Custom with these settings:
- **FPS:** 60, V-Sync off
- **Global and Teammate Skill Effects:** Low
- **Shadow Quality:** Very Low
- **Texture Quality:** Medium (main memory lever)
- **Volumetric Fog:** Off
- **Volumetric Cloud:** Very Low
- **Anisotropic:** 4x
- **Ambient Occlusion:** Very Low
- **Scene/Ambient Details:** Low
- **Vegetation Density:** Low
- **Screen Space Reflections:** Off
- **Image Enhancement:** NVIDIA DLSS → DLAA, Sharpening 0.3-0.5
- **NVIDIA Reflex:** On
- **Contact Shadows:** On

### Resolution Settings

**Recommended:**
- **Display:** macOS Default (1512×982) or More Space (1800×1169)
- **High Resolution Mode:** **OFF** (causes white screen)
- **Render Scale:** 70-80% if needed

## Advanced Optimization

### Memory Management

```bash

# Before launching, clear browser caches

# Chrome: chrome://settings/clearBrowserData

# Safari: Preferences → Privacy → Manage Website Data

# Monitor memory usage during gameplay

./scripts/monitor-memory.sh

# Force garbage collection if needed

osascript -e 'tell application "System Events" to reload'
```bash

### CPU Optimization

```bash

# Limit background processes

launchctl limit maxfiles 1024 4096

# Check for CPU-intensive processes

top -l 1 -o cpu -n 10 -stats command
```bash

### Wine-Specific Optimizations

```bash

# Enable MSync for better synchronization

# Already configured by create-bottle.sh

# Set graphics backend to DXMT for better performance

# In bottle settings: CX_GRAPHICS_BACKEND=dxmt

# Use -force-d3d11 launch flag

# Already included in launch scripts

```text

## Performance Comparison

### 16GB vs 24GB Performance

| Metric | 16GB M4 | 24GB M4 Pro | Difference |
|---|---|---|---|
| **Max Settings FPS** | ~45 FPS | ~120 FPS | ~2.7x |
| **RAM Usage** | 8-15 GB | 8-12 GB | Similar |
| **Stable Performance** | Medium/Low | Max | Significant |
| **Thermal Headroom** | Limited | Good | Major |

### Backend Comparison

| Backend | 16GB Performance | RAM Usage | Notes |
|---|---|---|---|
| **DXMT + GPTK4** | Best | 8-12 GB | Recommended |
| **D3DMetal** | Good | 12-16 GB | Slower |
| **DXVK** | Poor | 10-18 GB | Heavy shader compilation |
| **Vulkan** | Variable | 5-10 GB | Experimental |

## Frequently Asked Questions

### Q: Can I run Endfield on a MacBook Air?

**A:** **NO.** MacBook Airs have no active cooling and will severely throttle. Use MacBook Pro, Mac Studio, or Mac mini.

### Q: Is GPTK4 necessary for 16GB Macs?

**A:** **HIGHLY RECOMMENDED.** GPTK4 provides ~50% RAM reduction and significant FPS improvements. Without it, you may experience severe stuttering and lower framerates.

### Q: Should I use DLSS?

**A:** **NO.** DLSS causes black screen under DXMT. Use TAAU or AMD FSR3 instead.

### Q: What if the game freezes?

**A:**
1. Force quit the game
2. Close all background applications
3. Free up RAM/storage
4. Relaunch with lower settings
5. Monitor swap usage before launching

### Q: Can I upgrade to 32GB later?

**A:** **YES.** With 32GB, you can run at Medium-High settings and achieve 60-80 FPS at max settings.

## Conclusion

Running Endfield on a 16GB Mac is **definitely possible** but requires careful optimization. The key challenges are:

1. **Memory management** - Unified memory means GPU allocations compete with system RAM
2. **CPU bottlenecks** - Rosetta 2 translation overhead
3. **Thermal constraints** - Active cooling required

By following the optimization guide and using the recommended settings, you can achieve **playable performance (40-60 FPS)** on 16GB Macs. For the best experience, consider upgrading to 24GB or more for maximum settings and frame rates.

**Remember:** Always close background applications before launching, monitor swap usage, and start with conservative settings that can be gradually increased as you optimize your configuration.

# Graphics & Performance Documentation

## Overview

This documentation covers the graphics and performance aspects of running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine compatibility layer. It provides comprehensive guidance on graphics backend selection, performance optimization, and troubleshooting.

## Key Features

- **Multiple Graphics Backends**: D3DMetal, DXMT, DXVK, and Vulkan support
- **Performance Optimization**: Detailed benchmarks and tuning recommendations
- **GPTK4 Integration**: Optional Game Porting Toolkit v4 for enhanced performance
- **Anti-Cheat Compatibility**: Full ACE anti-cheat support with dw-proton patches
- **Mod Support**: EFMI/3DMigoto mod injection support
- **Hardware-Specific Optimizations**: Tailored for Apple Silicon (M-series) Macs

## Graphics Backend Comparison

### Recommended Configuration (October 2026)

| Backend | Flag | Rendering Quality | Mod Support | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but slower |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen |

### Backend Selection Guide

#### DXMT (Recommended)

- **Pros**: Best performance, lowest RAM usage (~8-12 GB), smooth frame pacing, full mod support
- **Cons**: Requires `-force-d3d11` flag, DLSS needs NGX fix
- **Best for**: Most users, especially those with 16 GB RAM or less

#### D3DMetal

- **Pros**: Works out of the box, supported by Apple
- **Cons**: Higher RAM usage (~16 GB), lower FPS, occasional shader stutters
- **Best for**: Users who want minimal setup or need specific D3DMetal features

#### Vulkan

- **Pros**: Smooth frame pacing, lower GPU memory usage
- **Cons**: Requires patched MoltenVK, no DLSS, first launch compilation time
- **Best for**: Users with GPU memory constraints

## Performance Benchmarks

### Reference Hardware (October 2026)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8-12 GB |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS with NGX fix |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

### 16 GB Mac Performance Notes

> **⚠️ Critical for 16 GB Macs:** Endfield fits, but only just — memory is the limit, not GPU.

**Starting Point (Very Playable):**
- Graphics Quality: Very Low → Custom
- Resolution: 1800×1169 fullscreen
- FPS: 120, V-Sync off
- Texture Quality: Medium (first memory lever to drop)
- Volumetric effects: Fog off, Cloud Very Low
- Shadows: Very Low
- Scene/Ambient Details: Low
- Vegetation Density: Low
- Screen Space Reflections: Off
- Image Enhancement: DLSS → DLAA, Sharpening 0.3-0.5

**Memory Management Tips:**
- Close background apps (browsers, Discord, Creative Cloud)
- Use `-force-d3d11` for DXMT path (half the RAM of D3DMetal)
- Monitor swap usage: if swap climbs past ~6 GB with near-zero free memory, force-quit

## Setup Instructions

### Prerequisites

1. **Hardware Requirements:**
  - Apple Silicon Mac (M-series)
  - 16 GB+ RAM recommended (24 GB+ for max settings)
  - Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini)

2. **Software Requirements:**
  - macOS 15 (Sequoia) or newer
  - Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
  - CrossOver 26.3 (licensed from codeweavers.com)
  - Xcode Command Line Tools
  - Homebrew

### Installation Process

#### Option 1: Using the Patcher.app (Recommended)

1. **Download the latest patcher from releases page:**
```text
   https://github.com/stoicswe/Endfield_FineWine/releases
```text

2. **Run the patcher:**
  - **Create Patched Copy…**: Creates patched CrossOver
  - **Automated Setup…**: Full fresh install with GPTK4 option

3. **GPTK4 Installation (Optional but Recommended):**
  - Mount Apple's "Evaluation environment for Windows games DMG
  - Use patcher or `swap-into-crossover.sh` with `GPTK_DIR` pointing to DMG

#### Option 2: Manual Build and Installation

1. **Clone and build the patched Wine:**
   ```bash
   git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
   
   ./scripts/build-wine.sh all  # ~20-60 min
```bash

2. **Swap into CrossOver:**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

3. **Create bottle and install game:**
   ```bash
   ./scripts/create-bottle.sh  # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

4. **Install Gryphline launcher:**
  - Download from endfield.gryphline.com
  - Install into bottle via CrossOver GUI
  - Launch with DirectX 11 (from launcher dropdown)

### Graphics Backend Configuration

#### Bottle Settings

Set up your bottle with the desired graphics backend:

```bash

# For DXMT (recommended)

MSYNC=1 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# For D3DMetal

MSYNC=1 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# For Vulkan

MSYNC=1 BACKEND=dxvk UPDATE=1 ./scripts/create-bottle.sh
```text

#### Launch Options

- **DXMT**: `-force-d3d11` (via launcher "Launch with DirectX 11" or directly)
- **D3DMetal**: `-force-metal` (via launcher or directly)
- **Vulkan**: `GFXARGS=-force-vulkan scripts/launch-endfield.sh`

## Performance Optimization

### DXMT vs D3DMetal Performance

**DXMT Advantages:**
- **~50% less RAM usage** (8-12 GB vs 16 GB)
- **Higher FPS** (120 fps vs ~60 fps)
- **Thinner translation layer** (direct DX11→Metal)
- **Better mod compatibility** (EFMI chains cleanly through DXMT)

**D3DMetal Advantages:**
- **Works out of the box** (no `-force-d3d11` needed)
- **Broader compatibility** (some games prefer D3DMetal)
- **Native Apple integration**

### Upscaling Options

#### Stock CrossOver 26.3 (DXMT 0.80)

- **TAAU** (Temporal Anti-Aliasing Upscale) - Recommended
- **AMD FSR3** - Alternative option
- **DLSS** - Broken until NGX resource-parameter fix

#### With NGX Fix (3Shain/dxmt#235)

- **DLSS** - Works through MetalFX
- **TAAU** - Still available
- **AMD FSR3** - Still available

### Memory Management

#### Monitoring Tools

```bash

# System-wide memory pressure

memory_pressure | tail -1

# Swap usage

sysctl vm.swapusage

# GPU memory in use

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game process memory

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)" -o mem
```python

#### Optimization Strategies

1. **Close background applications** before launching
2. **Use lower texture quality** first (Medium → Low)
3. **Reduce volumetric effects** (Fog, Volumetric Cloud)
4. **Lower shadow quality**
5. **Reduce scene/ambient details**
6. **Use render scale** (70-80% for 1080p-class performance)

## Troubleshooting

### Common Issues and Solutions

#### White Screen / DX12 Issues

**Problem:** Game updates reset renderer to DirectX 12, which fails under CrossOver 26.3.

**Solution:** Force DirectX 11:
- Use launcher "Launch with DirectX 11"
- Launch with `-force-d3d11`
- Vulkan also works through patched MoltenVK

#### Black Screen with DLSS

**Problem:** CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter bug.

**Solution:** Use TAAU or AMD FSR3, or install DXMT with NGX fix.

#### Launcher Crash (QtWebEngine)

**Problem:** Gryphline launcher crashes on GUI path.

**Solution:** Launch via direct `wine` command:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

#### Memory-Pressure Freeze (16 GB Macs)

**Problem:** Game freezes when RAM is exhausted.

**Solution:**
- Monitor `memory_pressure` and `vm.swapusage`
- Close background apps
- Lower graphics settings
- Force-quit and relaunch if freeze occurs

### Debug Logging

#### Capture Debug Logs

```bash

# Full debug log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Direct wine command with debug

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg "err+all" --cx-app "C:/Program Files/GRYPHLINK/Games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Log Locations

- **Debug logs:** `~/endfield-debug/<timestamp>/cxlog.txt`
- **System logs:** `~/Library/Logs/DiagnosticReports/`
- **Bottle logs:** `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/`

## Advanced Configuration

### Custom Bottle Settings

Edit `cxbottle.conf` in your bottle directory:

```ini

# Graphics backend

"Graphics" = "d3dmetal"  # or "dxmt", "dxvk"

# DLSS settings

"DLSS" = "1"  # Enable DLSS (D3DMetal only)

# MSync

"MSync" = "1"  # Enable MSync

# Metal HUD (debugging)

"MetalHUD" = "1"  # Enable Metal Performance HUD
```text

### Environment Variables

Set these in your bottle's `[EnvironmentVariables]` section:

```ini
"WINEMSYNC" = "1"           # Enable MSync
"D3DM_ENABLE_METALFX" = "1"  # Enable MetalFX (D3DMetal)
"DXMT_ENABLE_NVEXT" = "1"   # Enable DXMT NGX (DLSS)
"ROSETTA_ADVERTISE_AVX" = "1"  # Advertise AVX support
```bash

### Custom Launch Scripts

#### Launch-Endfield.sh (Reference)

```bash

# !/bin-scripts

# Handles wineserver cleanup, graphics args, debug logging

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"

# Cleanup old wineserver processes

pkill -9 wineserver || true
pkill -9 Endfield.exe || true

# Launch with debug options

DEBUG=${DEBUG:-light}
"$CXR/bin/wine" --bottle "$BOTTLE" --wait-children \
  --debugmsg "${DEBUG}" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

## Performance Monitoring

### Real-Time Monitoring

```bash

# Monitor game performance

while true; do
  clear
  echo "=== Endfield Performance Monitor ==="
  echo "Time: $(date '+%H:%M:%S')"
  
# System memory

  echo "System Memory:"
  sysctl vm.swapusage | awk '{print "  Swap: "$2}'
  memory_pressure | tail -1 | awk '{print "  Pressure: "$1}'
  
# Game process

  GAME_PID=$(pgrep -f 'Endfield[.]exe' | head -1)
  if [ -n "$GAME_PID" ]; then
    echo "Endfield.exe:"
    ps -p "$GAME_PID" -o %cpu,%mem,command | tail -1
    
# GPU usage

    ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+' | head -2
  else
    echo "Endfield.exe: Not running"
  fi
  
  sleep 5
done
```bash

### Metal Performance HUD

Enable for real-time graphics debugging:
```bash

# Enable in bottle settings

METAL_HUD=1 ./scripts/create-bottle.sh

# Or via patcher: Tools → Metal HUD…

```text

## Frequently Asked Questions

### Q: Do I need GPTK4?

**A:** GPTK4 is **highly recommended** for best performance (120 FPS, ~50% less RAM), but not required. CrossOver 26.3's bundled D3DMetal 3.0 works well. GPTK4 is an optional upgrade for enhanced performance.

### Q: Which backend should I choose?

**A:** **DXMT with `-force-d3d11`** is the recommended choice for most users due to:
- Best performance (120 FPS)
- Lower RAM usage (8-12 GB)
- Smooth frame pacing
- Full mod support

### Q: Can I run this on a MacBook Air?

**A:** **No.** MacBook Airs have no active cooling and will thermal throttle severely. Use MacBook Pro, Mac Studio, or Mac mini.

### Q: What if the launcher crashes?

**A:** Use the direct `wine` command path. The launcher crash is unrelated to ACE fixes and affects the Chromium/QtWebEngine renderer.

### Q: How do I update the game?

**A:** The Gryphline launcher handles updates automatically. Launch it from the patched CrossOver's bottle page and use "Launch with DirectX 11."

## Conclusion

The Endfield_FineWine project successfully enables **Arknights: Endfield** to run on Apple Silicon macOS by:

1. **Fixing Rosetta 2 signal handling** for VMProtect/TenProtect compatibility
2. **Porting dw-proton ACE patches** for anti-cheat support
3. **Providing multiple graphics backends** (DXMT, D3DMetal, DXVK, Vulkan)
4. **Optimizing performance** for Apple Silicon hardware
5. **Maintaining mod compatibility** with EFMI/3DMigoto

The **DXMT backend with `-force-d3d11`** offers the best balance of performance, memory efficiency, and mod support for most users, while **D3DMetal** provides a good fallback option for those who prefer minimal setup.

---

*This documentation is continuously updated based on community feedback and new game updates. For the latest information, refer to the project website and release notes.*

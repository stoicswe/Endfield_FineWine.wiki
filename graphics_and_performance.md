# Graphics and Performance Guide

## Overview

This comprehensive guide covers everything you need to know about running **Arknights: Endfield** on Apple Silicon macOS with optimal graphics performance. It builds upon the compatibility foundation established by the Endfield_FineWine project, focusing specifically on graphics rendering, performance optimization, and troubleshooting.

## System Requirements

### Minimum Requirements

- **Apple Silicon Mac** (M-series, MacBook Pro recommended)
- **macOS 15 Sequoia** or newer (tested on 27.0)
- **24 GB Unified Memory** (16 GB minimum, but performance limited)
- **CrossOver 26.3** (licensed version from CodeWeavers)
- **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)

### Recommended Hardware

- **Apple M4 Pro or M3 Pro** for best performance
- **24 GB+ Unified Memory** for smooth gameplay
- **Actively cooled Mac** (MacBook Pro, Mac Studio, or Mac mini)

> **⚠️ MacBook Air is OFF-LIMITS** - No active cooling means severe thermal throttling during sustained gameplay.

## Graphics Backends Overview

### Recommended Configuration (October 2026)

| Backend | Launch Flag | Performance | Memory Usage | Mod Support |
|---------|-------------|-------------|--------------|-------------|
| **DXMT** | `-force-d3d11` | ⭐⭐⭐⭐⭐ Best | ~8-12 GB | ✅ Full |
| **D3DMetal** | `-force-metal` | ⭐⭐⭐ Good | ~16 GB | ✅ Full |
| **DXVK** | Default | ⭐⭐ Fair | ~12 GB | ⚠️ Limited |

### Backend Selection Guide

#### 1. DXMT (Recommended)

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Pros:**
- Best performance (~120 FPS on M4 Pro)
- Lower memory usage (50% reduction vs D3DMetal)
- Smooth frame pacing
- Full mod support

**Cons:**
- Requires `-force-d3d11` flag
- DLSS needs NGX fix (use TAAU or FSR3 on stock DXMT)

#### 2. D3DMetal (GPTK4 Optional)

```bash

# With GPTK4 (optional but recommended)

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh

# Launch with D3DMetal backend

# Set in CrossOver → Arknights Endfield → Advanced Settings → Graphics → D3DMetal

```text

**Pros:**
- Works out of the box
- Good compatibility
- Supports DLSS via MetalFX

**Cons:**
- Higher memory usage
- Slightly lower FPS than DXMT
- GPTK4 requires manual download from Apple

#### 3. DXVK (Fallback)

```bash

# Launch with Vulkan renderer

GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

**Pros:**
- Works with Vulkan renderer
- Broader compatibility

**Cons:**
- Heavier shader compilation
- No DLSS support
- Slower performance

## Performance Optimization

### 1. Graphics Settings Optimization

#### Recommended Settings for 24 GB M4 Pro

```ini

# In-game graphics settings

Graphics Quality: Custom
Resolution: 2560x1600 (or native display size)
FPS Limit: 120
V-Sync: Off

# Specific optimizations

Texture Quality: Medium    # Main memory lever
Shadow Quality: Very Low
Volumetric Fog: Off
Volumetric Cloud: Very Low
Anisotropic Filtering: 4x
Ambient Occlusion: Very Low
Screen Space Reflections: Off
```text

#### Settings for 16 GB Macs

```ini

# More aggressive memory management

Texture Quality: Low
Shadow Quality: Very Low
Volumetric Effects: Off
Resolution: 1800x1169 (or 70-80% render scale)
FPS Limit: 60
```bash

### 2. CrossOver Bottle Configuration

Create/configure the bottle with these settings:

```bash

# Create bottle with optimal settings

./scripts/create-bottle.sh

# Or update existing bottle

MSYNC=1 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh
```text

**Bottle Settings:**
- **Graphics Backend:** DXMT (recommended) or D3DMetal
- **DLSS:** Enabled (if using DXMT with NGX fix)
- **MSync:** Enabled (Mach semaphore sync)
- **High Resolution Mode:** Off (causes white screen)

### 3. Launch Options

#### DXMT with `-force-d3d11`

```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

#### D3DMetal Backend

```bash

# Set backend in bottle

# CrossOver → Arknights Endfield → Advanced Settings → Graphics → D3DMetal

# Or use GPTK4 for better performance

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh
```text

### 4. System-Level Optimizations

#### Close Background Applications

Before launching, close:
- Browsers (Chrome, Safari, Firefox)
- Discord, Slack, other chat apps
- Creative Cloud applications
- AI assistants (ChatGPT, Claude, etc.)
- Any large applications

**Why:** Unified memory means GPU allocations compete with system RAM. Freeing memory reduces swap pressure.

#### Monitor System Resources

```bash

# Check system status during gameplay

sysctl vm.swapusage                    # Swap used
memory_pressure | tail -1              # System-wide free %
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"     # Per-thread CPU of the game
```bash

## Hardware Performance Specifications

### Tested Configurations

#### M4 Pro (24 GB) - Reference Machine

| Metric | Value | Notes |
|--------|-------|-------|
| **FPS (Max Settings, DXMT)** | ~120 FPS | Occasional minor stutters |
| **RAM Usage (DXMT)** | 8-12 GB | 50% less than D3DMetal |
| **RAM Usage (D3DMetal)** | ~16 GB | GPTK4 optional |
| **GPU Memory** | ~5-6 GB | Unified memory |
| **CPU Usage** | 265-352% | Rosetta-bound main thread |
| **Temperatures** | ~90°C | Normal for sustained play |

#### M3 (8-core, 24 GB) - Measured

| Metric | Value | Notes |
|--------|-------|-------|
| **GPU Utilization** | 67-99% | Heavy GPU workload |
| **GPU Memory** | ~6.2 GB | |
| **Endfield.exe Memory** | ~11.8 GB | |
| **Free Memory** | ~32-151 MB | Compressor holding 9.3 GB |
| **Page-ins** | ~1,300/s sustained | |

#### 16 GB Mac - Performance Limits

| Metric | Value | Impact |
|--------|-------|--------|
| **Endfield.exe Memory** | 7.7-11 GB | Near limit |
| **GPU Memory** | 5.3-6.2 GB | Competes with system |
| **Swap Usage** | 2.4-4.9 GB | Performance degradation |
| **Free Memory** | 20-30% | Limited headroom |

### Performance Bottlenecks

#### 1. Rosetta 2 JIT Overhead

- Every x86_64 instruction block is translated to ARM64 at runtime
- VMProtect obfuscation dramatically increases unique instruction blocks
- **Result:** CPU completely maxed out

#### 2. Unity IL2CPP Single-Threaded Render Dispatch

- The game\'s main thread is extremely hot
- **Result:** At least one core at ~100% sustained

#### 3. Unified Memory Pressure

- 5-6 GB GPU VRAM competes with OS and game for same physical RAM
- **Result:** Even M4 Pro experiences significant swap pressure

## Troubleshooting Common Issues

### 1. White Screen / Black Screen

#### Causes & Solutions

**DX12 White Screen:**
```bash

# Game reset to DX12 after update

# Fix: force DirectX 11

./scripts/launch-endfield.sh  # Includes -force-d3d11
```bash

**DLSS Black Screen (CrossOver 26.3):**
```bash

# Use TAAU or AMD FSR3 instead

# In game settings: Image Enhancement → TAAU or AMD FSR3

```bash

**High Resolution Mode White Screen:**
```bash

# Keep High Resolution Mode OFF

# Causes white screen (#2)

```bash

### 2. Graphics Driver Issues

#### Error 1114 - "Missing or corrupt unityplayer.dll"

```bash

# Restore CrossOver defaults

# Do NOT overwrite d3d11/d3d12/dxgi.dll with apple_gptk copies

# Launch via Gryphline launcher

```bash

### 3. Mod Loading Issues

#### XXMI/EFMI Mod Chain Setup

```bash

# Apply mod chain to bottle

MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" ./scripts/swap-into-crossover.sh

# Verify chain target

# Check EFMI/d3d11_log.txt for "Proxy loading active, Forcing load_library_redirect=0"

```bash

### 4. Performance Issues

#### Memory-Pressure Freeze

```bash

# Warning signs:

# - Swap climbing past ~6 GB with free memory near zero

# - Picture freezes while sound keeps playing

# Solutions:

# 1. Quit background apps

# 2. Lower texture quality on 16 GB Macs

# 3. Use DXMT backend (half the RAM of D3DMetal)

# 4. Cap frame rate to 60 FPS

```bash

## Advanced Configuration

### 1. Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=dxmt

# Enable debug logging

export DEBUG=light

# Force D3D11

export GFXARGS="-force-d3d11"

# MSync settings

export WINEMSYNC=1
```yaml

### 2. Bottle Configuration File

Edit `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf`:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt
D3DM_ENABLE_METALFX = 1
WINEMSYNC = 1
```bash

### 3. Custom Launch Script

Create `custom-launch.sh`:

```bash

# !/bin/bash

# Custom launch script with optimizations

BOTTLE="Arknights Endfield"
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch with DXMT and debug

"$CXR/bin/wine" --bottle "$BOTTLE" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg err+all

# Or use the provided script

./scripts/launch-endfield.sh
```text

## Frequently Asked Questions

### Q: Should I use GPTK4?

**A:** GPTK4 is **highly recommended** for best performance (120 FPS, 50% less RAM), but it requires:
1. macOS 27+ (or macOS 26 with manual integration)
2. Downloading Apple\'s Game Porting Toolkit 4 yourself
3. Manual installation into the patched CrossOver

**If you\'re on macOS 26**, CrossOver\'s bundled D3DMetal 3.0 works well.

### Q: Which backend should I choose?

**A:**
- **DXMT** - Best performance, lowest memory, recommended
- **D3DMetal** - Good compatibility, higher memory
- **DXVK** - Fallback, slower, no DLSS

### Q: How do I install mods?

**A:** Use XXMI Launcher with EFMI:
1. Install XXMI Launcher into your bottle
2. Download EFMI from `endfield.gryphline.com`
3. Apply the mod chain using the patcher tools
4. Launch via XXMI or use the direct wine path

### Q: Can I run this on a MacBook Air?

**A:** **NO** - MacBook Airs have no active cooling and will severely thermal throttle. Use MacBook Pro, Mac Studio, or Mac mini.

## References

### Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Troubleshooting](troubleshooting.md) - Common issues and fixes
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](technical.md) - Deep dive into the compatibility layer

### External Resources

- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [CodeWeavers CrossOver](https://www.codeweavers.com/crossover)
- [Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)
- [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) - Rosetta VMProtect problem

## Quick Start Summary

```bash

# 1. Build the patched Wine

git clone <repo> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Install the game via Gryphline launcher

# 5. Launch with optimal settings

./scripts/launch-endfield.sh  # DXMT + -force-d3d11
```text

This guide provides everything needed to get **Arknights: Endfield** running at near-native performance on Apple Silicon macOS. For the most up-to-date information and troubleshooting, refer to the linked documentation throughout this guide.

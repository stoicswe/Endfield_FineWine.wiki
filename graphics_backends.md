# Graphics Backends - Engineering Reference

## Overview

Endfield on Apple Silicon macOS uses CrossOver Wine to translate Windows graphics APIs to Apple's native Metal framework. This page documents the available graphics backends, their characteristics, configuration methods, and performance considerations for running Arknights: Endfield on macOS.

## Available Graphics Backends

### D3DMetal (Recommended)

**What it is:** Apple's Game Porting Toolkit (GPTK) translates DirectX 11/12 directly to Metal, bypassing the Vulkan layer.

**Pros:**
- Native performance (direct DX→Metal translation)
- Supports MetalFX DLSS upscaling
- Mature implementation in CrossOver 26+
- Best overall performance for Endfield

**Cons:**
- Higher CPU overhead due to GPU synchronization
- Requires macOS 15+ for optimal performance
- Limited to DirectX 11/12 paths

**Configuration:**
```bash

# In CrossOver bottle settings:

# Graphics → D3DMetal

# DLSS → Enabled (MetalFX)

# MSync → Enabled

```bash

**Launch with DirectX 11:**
```bash

# Using the launcher

# Select "Launch with DirectX 11" from dropdown

# Or direct launch

./scripts/launch-endfield.sh -force-d3d11

# Or via wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### DXMT (DirectX to Metal Translator)

**What it is:** Open-source DXMT (3Shain/dxmt) translates DirectX 11/10 to Metal using LLVM.

**Pros:**
- Good performance for DirectX 11 titles
- Open source (can be modified)
- Lower CPU overhead than D3DMetal

**Cons:**
- Only supports DirectX 11/10 (not DX12)
- Newer implementation, may have stability issues
- Requires manual compilation

**Configuration:**
```bash

# In CrossOver bottle settings:

# Graphics → DXMT

# DLSS → Enabled (if supported)

```bash

**Build from source:**
```bash

# Clone DXMT

git clone https://github.com/3Shain/dxmt.git
cd dxmt

# Build with CMake

mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(sysctl -n hw.ncpu)

# Install

sudo make install
```bash

### DXVK (DirectX to Vulkan)

**What it is:** Translates DirectX 9/10/11 to Vulkan, which then uses MoltenVK to reach Metal.

**Pros:**
- Broad DirectX version support
- Well-established implementation
- Good compatibility with many games

**Cons:**
- Two-hop translation (DX→Vulkan→Metal)
- Performance overhead from additional layer
- Requires newer MoltenVK for optimal performance

**Configuration:**
```bash

# In CrossOver bottle settings:

# Graphics → DXVK

```json

### Vulkan (DirectX → Vulkan → MoltenVK)

**What it is:** Endfield's default renderer translates DirectX to Vulkan, then uses MoltenVK.

**Pros:**
- Modern graphics API
- Good performance on newer hardware
- Can leverage newer Vulkan features

**Cons:**
- Requires newer MoltenVK (1.4.2+)
- Swapchain recreation bugs in older versions
- Experimental stability

**Configuration:**
```bash

# Force Vulkan renderer

./scripts/launch-endfield.sh -force-vulkan

# Or via wine command

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-vulkan
```bash

## Backend Selection Guide

### When to Choose Each Backend

| Situation | Recommended Backend | Reason |
|-----------|-------------------|--------|
| **Standard gameplay** | **D3DMetal** | Best overall performance, supports DLSS |
| **16 GB Mac** | **DXMT** | Lower CPU overhead, better memory usage |
| **Older macOS (<15)** | **DXVK** | More compatible with older systems |
| **Maximum compatibility** | **Vulkan** | Endfield's default, but experimental |
| **NVIDIA GPU** | **D3DMetal** | MetalFX DLSS works best |

### Performance Comparison

Based on testing on M4 Pro (24 GB):

| Backend | FPS (Medium) | GPU Memory | CPU Usage | Stability |
|---------|--------------|------------|-----------|-----------|
| D3DMetal | ~60 | 5-6 GB | High (Rosetta) | Excellent |
| DXMT | ~55 | 4-5 GB | Medium | Good |
| DXVK | ~50 | 3-4 GB | Medium | Good |
| Vulkan | ~45 | 2-3 GB | Low | Experimental |

## Configuration via cxbottle.conf

CrossOver stores graphics settings in the bottle configuration file:

```bash

# View current settings

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Common settings to modify

# Graphics backend

CX_GRAPHICS_BACKEND=d3dmetal

# DLSS (MetalFX)

D3DM_ENABLE_METALFX=1

# MSync (Mach semaphore sync)

WINEMSYNC=1

# High Resolution Mode (192 DPI)

# CX_HIGH_RESOLUTION_MODE=1

```bash

## Step-by-Step Backend Setup

### 1. Create/Update Bottle

```bash

# Create bottle with D3DMetal settings

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```sql

### 2. Install Game

1. Download Gryphline launcher from endfield.gryphline.com
2. In CrossOver GUI:
  - Select "Arknights Endfield" bottle
  - "Install Application into Bottle"
  - Choose launcher executable

### 3. Configure Graphics Backend

**Method A: GUI (Recommended)**
1. Open `CrossOver_Endfield_Patch.app`
2. Select "Arknights Endfield" bottle
3. Right-click → Advanced Settings → Graphics
4. Choose desired backend
5. Enable DLSS and MSync if desired

**Method B: Command Line**
```bash

# Set backend to D3DMetal

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --set-graphics-backend d3dmetal
```bash

### 4. Launch with Correct Renderer

**For D3DMetal (Recommended):**
```bash

# Using launcher (preferred)

# In Gryphline launcher: dropdown next to Start → "Launch with DirectX 11"

# Or direct launch

./scripts/launch-endfield.sh -force-d3d11
```bash

**For Vulkan (Experimental):**
```bash
./scripts/launch-endfield.sh -force-vulkan
```bash

## Advanced Configuration

### Custom Environment Variables

```bash

# Set environment variables before launching

export CX_GRAPHICS_BACKEND=d3dmetal
export D3DM_ENABLE_METALFX=1
export WINEMSYNC=1

# Launch game

./scripts/launch-endfield.sh
```bash

### Bottle-Specific Settings

```bash

# Edit cxbottle.conf directly

cat >> ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf << EOF

[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
WINEMSYNC=1
EOF
```text

## Troubleshooting

### Common Issues

#### 1. White Screen / Blank Screen

**Cause:** Game update reset renderer to Vulkan/DX12, which don't work well under CrossOver 26.3.

**Solution:**
```bash

# Force DirectX 11

./scripts/launch-endfield.sh -force-d3d11

# Or use launcher dropdown

```bash

#### 2. Vulkan Black Screen After Settings Change

**Cause:** CrossOver's MoltenVK doesn't survive swapchain recreation.

**Solution:**
```bash

# Upgrade MoltenVK

./scripts/build-moltenvk.sh

# Or use DirectX 11

./scripts/launch-endfield.sh -force-d3d11
```bash

#### 3. Error 1114 - unityplayer.dll Missing/ Corrupt

**Cause:** Wrong graphics DLLs loaded.

**Solution:**
```bash

# Restore default CrossOver graphics DLLs

# (Do not replace with apple_gptk copies)

```text

#### 4. High Resolution Mode White Screen

**Cause:** Known issue with 192 DPI mode.

**Solution:** Leave High Resolution Mode OFF.

### Debug Logging

```bash

# Light debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Specific channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+process" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Performance Optimization

### For 16 GB Macs

```bash

# Settings that work well on 16 GB

# In game: Very Low quality, Medium textures

# In CrossOver: D3DMetal, DLSS enabled, MSync enabled

# Launch: -force-d3d11

```bash

### Memory Management

```bash

# Close background apps before playing

# Browsers, Discord, Creative Cloud, AI assistants

# Monitor memory usage

top -l 1 -o mem -n 10 -stats command,mem

# Check swap usage

sysctl vm.swapusage
memory_pressure | tail -1
```text

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Detailed performance analysis
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](technical.md) - Under-the-hood details

## Quick Reference

```bash

# Recommended setup commands

git clone <repo> Endfield_FineWine && cd Endfield_FineWine

# Build patched Wine

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch with DirectX 11 (recommended)

./scripts/launch-endfield.sh -force-d3d11

# Launch with Vulkan (experimental)

./scripts/launch-endfield.sh -force-vulkan
```text

## Conclusion

For the best Endfield experience on Apple Silicon macOS:

1. **Use D3DMetal** with DirectX 11
2. **Enable DLSS** and **MSync**
3. **Keep High Resolution Mode OFF**
4. **Use the Gryphline launcher** (not direct launch)
5. **Close background apps** to reduce memory pressure

The D3DMetal backend provides the best balance of performance, stability, and features for Endfield on macOS. Vulkan is experimental but shows promise for future versions.

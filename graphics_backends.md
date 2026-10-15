# Graphics Backends

## Overview

This page documents the graphics translation pipeline that enables **Arknights: Endfield** to render correctly on Apple Silicon macOS through CrossOver Wine. Understanding the available backends is crucial for achieving optimal performance and compatibility.

## The Graphics Translation Pipeline

Endfield's Unity IL2CPP engine defaults to Vulkan/DX12, but these renderers fail under CrossOver 26.3. The solution requires forcing DirectX 11 mode, which then routes through one of several available translation backends:

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
Graphics Backend (D3DMetal / DXMT / DXVK)
       │
       ▼
Metal Framework / Apple Silicon GPU
```text

## Available Graphics Backends

CrossOver 26.x provides four distinct graphics backends, each with different characteristics:

### 1. D3DMetal (Recommended for DX12)

**What it is:** DirectX 11/12 → Metal translation layer provided by Apple's Game Porting Toolkit.

**Characteristics:**
- DirectX 12 → Metal 4 (with GPTK4)
- DirectX 11 → Metal 3 (fallback)
- Supports DLSS via MetalFX frame generation
- Highest performance for DX12 titles
- Bundled with CrossOver 26.3 (D3DMetal 3.0)

**Configuration:**
```yaml
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1  # For DLSS support
```yaml

### 2. DXMT (Recommended for DX11)

**What it is:** Open-source DirectX 11 → Metal translation layer developed by 3Shain.

**Characteristics:**
- DirectX 11 → Metal (direct translation)
- Independent of D3DMetal/GPTK
- Excellent performance for DX11 titles
- Full native D3D11 implementation (4.7 MB)
- Supports MetalFX via DLSS toggle

**Configuration:**
```yaml
CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1  # For MetalFX/DLSS support
```yaml

### 3. DXVK (Fallback Option)

**What it is:** DirectX 10/11 → Vulkan → MoltenVK translation stack.

**Characteristics:**
- Two-hop translation (DX11 → Vulkan → Metal)
- Broad D3D9/10/11 support
- Extra overhead from Vulkan layer
- No DLSS support
- Useful for compatibility testing

**Configuration:**
```yaml
CX_GRAPHICS_BACKEND=dxvk
```yaml

### 4. WineD3D (Default Fallback)

**What it is:** Wine's built-in software-based DirectX implementation.

**Characteristics:**
- Pure software rendering
- Slowest performance
- Limited feature support
- Only used when no backend is selected

**Configuration:**
```yaml

# No backend setting required (default)

```yaml

## Backend Selection in CrossOver

### Via GUI

1. Open CrossOver
2. Navigate to your bottle: **Arknights Endfield**
3. Click **Advanced Settings**
4. Under **Graphics**, select your preferred backend:
  - **D3DMetal** - DirectX 11/12 → Metal
  - **DXMT** - DirectX 11 → Metal
  - **DXVK** - DirectX 10/11 → Vulkan → Metal
  - **Auto** - Let CrossOver decide

### Via Configuration File

The bottle's `cxbottle.conf` file controls backend selection:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```bash

### Via Scripts

Use environment variables with the launch scripts:

```bash

# Force DXMT backend

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# Enable MetalFX for DLSS

CX_GRAPHICS_BACKEND=d3dmetal D3DM_ENABLE_METALFX=1 ./scripts/launch-endfield.sh
```text

## Critical: Run Endfield in DirectX 11 Mode

**Endfield must run in DirectX 11 mode regardless of backend choice.** The game defaults to Vulkan/DX12, which fail under CrossOver:

- **DX12 → vkd3d** fails with `Cannot load DXIL conversion library`
- **Vulkan** needs newer MoltenVK than CrossOver ships

### How to Force DirectX 11

**Option 1: Via Gryphline Launcher**
1. Open the launcher through `Arknights Endfield.app`
2. Click the dropdown next to the **Start** button
3. Select **Launch with DirectX 11**

**Option 2: Direct Launch**
```bash
./scripts/launch-endfield.sh

# Or manually:

CX_ROOT="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CX_ROOT/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## GPTK4 / D3DMetal 4 Installation (Optional)

Apple's Game Porting Toolkit 4 provides significant performance improvements. While not required for DXMT, it's highly recommended for D3DMetal.

### Requirements

- macOS 27 (Sequoia) or newer
- Apple Silicon (M-series)
- Evaluation license from Apple Developer

### Installation Steps

1. **Download GPTK4**
   ```bash

# Download from Apple Developer portal

# Look for "Evaluation environment for Windows games 4.x"

```bash

2. **Apply to Patched CrossOver**
   ```bash

# Scripted approach (recommended)

   GPTK_DIR="/Volumes/Evaluation environment for Windows games 4.x/redist/lib/external" \
     ./scripts/swap-into-crossover.sh
   
# Manual approach

   GPTK_VOL="/Volumes/Evaluation environment for Windows games 4.x"
   APP="/Applications/CrossOver_Endfield_Patch.app"
   
   cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
   mv D3DMetal.framework D3DMetal.framework-old
   mv libd3dshared.dylib libd3dshared.dylib-old
   ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
   
# Re-sign the bundle

   codesign --force --sign - --preserve-metadata=entitlements "$APP"
   codesign --verify --deep --strict "$APP"
```bash

### Using CXPatcher or Procyon

For easier GPTK4 integration:
1. Download CXPatcher or Procyon
2. Mount the GPTK4 DMG
3. Drag CrossOver into the tool
4. Enable "Integrate D3DMetal (GPTK)"
5. Apply to your patched CrossOver copy

## Performance Comparison

| Backend | RAM Usage | Max Settings FPS | Shader Stutters | Upscaling | Mod Support |
|---------|-----------|------------------|-----------------|-----------|-------------|
| **DXMT** | ~8-12 GB | **120 fps** | Occasional | TAAU/FSR3 | ✅ Working |
| **D3DMetal** | ~16 GB | ~60 fps | Occasional | DLSS (MetalFX) | ✅ Working |
| **DXVK** | ~10-14 GB | ~45-60 fps | Frequent | TAAU/FSR3 | ⚠️ Limited |
| **WineD3D** | ~12-16 GB | <30 fps | Constant | None | ❌ Broken |

## NVIDIA DLSS Warning

**Do NOT enable NVIDIA DLSS in the in-game graphics settings when using DXMT.** This causes a complete black screen due to DLSS requiring actual NVIDIA hardware tensor cores.

### Recommended Upscalers

| Backend | Recommended Upscaler |
|---------|---------------------|
| **DXMT** | TAAU or AMD FSR3 |
| **D3DMetal** | DLSS (via MetalFX) or TAAU |
| **DXVK** | TAAU or AMD FSR3 |

## Vulkan Renderer (Experimental)

The game's Vulkan renderer can work with a patched MoltenVK:

### Requirements

- MoltenVK 1.4.2 or patched version
- Launch with `-force-vulkan` flag

### Known Issues

- Screen goes black after changing FPS or V-Sync settings
- GPU hangs in certain areas (Snowy Forest teleport)
- Pipeline cache invalidation after module updates

### Launch Command

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

## Troubleshooting Graphics Issues

### White / Blank Screen

**Cause:** Game reset to Vulkan/DX12 renderer

**Solution:**
1. Force DirectX 11 mode (see above)
2. Verify backend selection in bottle settings
3. Check that `-force-d3d11` flag is being passed

### Black Screen with Vulkan

**Cause:** MoltenVK swapchain recreation bug

**Solution:**
```bash

# Kill the game process

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

Then restart in DX11 mode or update MoltenVK.

### Shader Compilation Stutter

**Cause:** Cold shader cache

**Solution:**
- Play for 10-15 minutes to warm up shaders
- Vulkan users: delete pipeline cache to force rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### High Memory Usage

**Cause:** Unified memory pressure on 16GB Macs

**Solution:**
- Close background applications
- Reduce texture quality settings
- Use lower resolution or render scale
- See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed optimization

## Related Documentation

- [Graphics Performance](graphics-performance.md) - Detailed performance metrics and optimization tips
- [Installation Guide](installation.md) - Complete setup instructions
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](technical.md) - Deep dive into the translation pipeline

## Quick Reference

```bash

# Recommended DXMT setup

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# D3DMetal with GPTK4

CX_GRAPHICS_BACKEND=d3dmetal D3DM_ENABLE_METALFX=1 ./scripts/launch-endfield.sh

# Vulkan (experimental)

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh

# Disable MSync if experiencing issues

MSYNC=0 CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```text

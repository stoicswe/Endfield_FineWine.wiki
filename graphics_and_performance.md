# Graphics & Performance

> **Guide for optimizing Arknights: Endfield rendering on Apple Silicon through patched CrossOver Wine.**

## Table of Contents

1. [Graphics Architecture Overview](#graphics-architecture-overview)
2. [Renderer Selection](#renderer-selection)
3. [Graphics Backends](#graphics-backends)
4. [GPTK4 Integration](#gptk4-integration)
5. [Performance Optimization](#performance-optimization)
6. [Configuration Reference](#configuration-reference)
7. [Troubleshooting Graphics Issues](#troubleshooting-graphics-issues)

---

## Graphics Architecture Overview

Arknights: Endfield runs on Unity IL2CPP with a custom renderer. On macOS through CrossOver, the graphics pipeline involves multiple translation layers:

```python
Endfield Engine (DirectX 11/Vulkan)
       │
       ▼
CrossOver Graphics Backend (D3DMetal/DXMT/DXVK)
       │
       ▼
Metal Framework / Apple Silicon GPU
```json

### Key Components

| Component | Purpose |
|-----------|---------|
| **Renderer** | The API the game uses (DX11, Vulkan, DX12) |
| **Backend** | How CrossOver translates that API to Metal |
| **Upscaler** | Image upscaling technology (DLSS, TAAU, FSR3) |
| **GPTK** | Apple's Game Porting Toolkit (optional D3DMetal upgrade) |

> **Note:** The renderer and backend are independent choices. The game must run in DirectX 11 or Vulkan (not DX12), and the CrossOver backend determines how that gets translated to Metal.

---

## Renderer Selection

### DirectX 11 (Recommended)

DirectX 11 is the most tested and reliable renderer for Endfield on macOS.

**Why DX11:**
- Mature D3DMetal/DXMT translation path
- Best performance on Apple Silicon
- Required for mod support (EFMI/XXMI)
- Avoids vkd3d DXIL compilation issues

**Enable DX11:**

```bash

# Via Gryphline launcher

# Click the dropdown next to Start → "Launch with DirectX 11"

# Via direct launch

./scripts/launch-endfield.sh

# Or manually with wine

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Vulkan

Vulkan works through MoltenVK (Vulkan → Metal translation). The patched CrossOver bundles a patched MoltenVK that fixes known issues.

**Enable Vulkan:**

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

**Vulkan Considerations:**
- No DLSS support (TAAU and AMD FSR3 available instead)
- Requires pipeline cache deletion after MoltenVK updates
- May have GPU hang issues in certain areas (see [Troubleshooting](#troubleshooting-graphics-issues))

### DirectX 12 (Not Recommended)

DirectX 12 **does not work** under CrossOver 26.3. The game will show a white/blank screen because `vkd3d` cannot compile the game's DXIL/SM6 shaders.

**If the game updates reset to DX12:**
- Re-select DirectX 11 in the launcher
- Or launch with `-force-d3d11`

---

## Graphics Backends

CrossOver offers four graphics backends, selectable per bottle:

### Backend Comparison

| Backend | Flag | Rendering | Performance | Mod Support | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | ✅ Working | **Recommended.** Direct DX11→Metal |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | 🔶 Good | ✅ Working | GPTK-upgradable, DLSS via MetalFX |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | ❌ Fails | Extra Vulkan hop, shader stutter |
| **WineD3D** | (default) | ⚠️ 2D only | 🔴 Poor | ❌ N/A | Fallback, no 3D rendering |

### Selecting a Backend

**Via CrossOver GUI:**
1. Open `CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Click **Advanced Settings** → **Graphics**
4. Choose backend: `DXMT`, `D3DMetal`, `DXVK`, or `Wine (wined3d)`

**Via configuration file:**

```bash

# Edit the bottle's cxbottle.conf

BOTTLE_CONF="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# Set backend

sed -i 's/"CX_GRAPHICS_BACKEND".*/"CX_GRAPHICS_BACKEND" = "dxmt"/' "$BOTTLE_CONF"
```bash

**Via environment variable:**

```bash
CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

### Backend-Specific Settings

#### DXMT Configuration

```ini

# In cxbottle.conf [EnvironmentVariables] section

"DXMT_ENABLE_NVEXT" = "1"    # Enable DLSS (MetalFX) if DXMT build supports it
```yaml

#### D3DMetal Configuration

```ini

# In cxbottle.conf [EnvironmentVariables] section

"D3DM_ENABLE_METALFX" = "1"  # Enable DLSS via MetalFX
```text

#### MSync (All Backends)

```ini
"WINEMSYNC" = "1"            # Enable MSync for better frame pacing
```text

### DLSS Under DXMT

DLSS upscaling through MetalFX depends on the DXMT build:

**Stock CrossOver 26.3 (DXMT 0.80):**
- ❌ **DLSS broken** — causes black screen with `NGX: missing evaluation parameter Color`
- ✅ Use **TAAU** or **AMD FSR3** instead

**With patched DXMT (3Shain/dxmt#235):**
- ✅ DLSS works through MetalFX
- The fix adds NGX resource-parameter conversion for `SetVoidPointer` textures

```bash

# Check your DXMT version

ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/dxmt/"
```bash

---

## GPTK4 Integration

### What is GPTK4?

Apple's **Game Porting Toolkit 4** upgrades the bundled D3DMetal from version 3.0 to 4.0, providing:
- DirectX 12 → Metal 4 translation
- MetalFX frame generation
- HDR support
- Improved shader compilation

### When to Install GPTK4

- **macOS 27+**: GPTK4 recommended
- **macOS 26**: Use bundled D3DMetal 3.0 (GPTK4 requires macOS 27)

### Downloading GPTK4

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with an Apple ID
3. Download **"Evaluation environment for Windows games 4.x"**
4. Mount the DMG

### Installing GPTK4 (Scripted)

```bash

# Mount the GPTK4 DMG (note the volume name)

# Then run:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Installing GPTK4 (Manual)

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Backup existing D3DMetal

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4 files

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Re-seal the bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### GPTK4 Caveats

- **macOS 27 era software** — requires macOS 27 (beta) or newer
- **Apple Silicon only** — Rosetta 2 required
- **Not bundled** — you must download it yourself from Apple
- **DXMT unaffected** — GPTK4 only upgrades the D3DMetal backend, not DXMT

---

## Performance Optimization

### Recommended Settings (M4 Pro / High-End)

| Setting | Value |
|---------|-------|
| **Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Renderer** | DirectX 11 (`-force-d3d11`) |
| **Upscaler** | TAAU or AMD FSR3 (stock DXMT) |
| **GPTK** | v4 (recommended) |
| **MSync** | Enabled |
| **Expected FPS** | ~120 FPS on Max settings |

### Recommended Settings (16 GB / Base M-series)

| Setting | Value |
|---------|-------|
| **Graphics Quality** | Very Low / Custom |
| **Resolution** | 1080p-class or 70-80% render scale |
| **Texture Quality** | Medium (main memory lever) |
| **FPS Cap** | 60 FPS |
| **Volumetric Fog/Cloud** | Off or Very Low |
| **Upscaler** | DLAA or DLSS (D3DMetal) / Native AA (Vulkan) |
| **Expected FPS** | ~45-60 FPS |

### Performance Tuning Tips

1. **Close background apps** — browsers, Discord, and other heavy apps consume unified memory
2. **Cap the frame rate** — reduces GPU memory pressure and thermal throttling
3. **Lower texture quality first** — textures are the main memory lever
4. **Disable volumetric effects** — most expensive GPU effects
5. **Use DXMT for memory headroom** — uses ~50% less RAM than D3DMetal

### Monitoring Performance

```bash

# Check swap pressure

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Monitor GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Monitor game CPU usage

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Sample call stacks (look for MTLCompiler/AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

---

## Configuration Reference

### Complete Bottle Configuration

```ini

# ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf

[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"D3DM_ENABLE_METALFX" = "1"
"WINEMSYNC" = "1"
"ROSETTA_ADVERTISE_AVX" = "1"
```bash

### Launch Script Configuration

```bash

# scripts/launch-endfield.sh supports these environment variables:

# Graphics backend: d3dmetal, dxmt, dxvk, wined3d

BACKEND=dxmt

# Game renderer: -force-d3d11, -force-vulkan

GFXARGS=-force-d3d11

# Debug logging: light (errors only), 1 (full CrossOver log)

DEBUG=light

# Launch!

./scripts/launch-endfield.sh
```text

### In-Game Settings (Recommended)

| Setting | Recommended Value |
|---------|-------------------|
| Resolution | 1080p or 70-80% render scale |
| FPS Limit | 60 (or 120 if stable) |
| V-Sync | Off |
| Texture Quality | Medium (16 GB) / High (24 GB+) |
| Shadow Quality | Very Low |
| Volumetric Fog | Off |
| Volumetric Cloud | Very Low |
| Ambient Occlusion | Very Low |
| Screen Space Reflections | Off |
| Chromatic Aberration | Off |
| Image Enhancement | DLSS Quality / TAAU / FSR3 Native AA |
| Sharpening | 0.3-0.5 |

---

## Troubleshooting Graphics Issues

### White/Blank Screen

**Cause:** Game updated to DirectX 12, which doesn't work under CrossOver 26.3.

**Fix:**
```bash

# Force DirectX 11

./scripts/launch-endfield.sh

# Or via launcher: dropdown next to Start → "Launch with DirectX 11"

```text

**Do NOT** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with GPTK copies — this breaks `unityplayer.dll` init (error 1114).

### DLSS Black Screen

**Cause:** Stock DXMT 0.80 has NGX resource-parameter bug.

**Fix:** Use TAAU or AMD FSR3 instead of DLSS.

### Vulkan: Black Screen After FPS Change

**Cause:** CrossOver's stock MoltenVK 1.2.10 has swapchain recreation bug.

**Fix:** The patched MoltenVK 1.4.2 (bundled with patched CrossOver) fixes this.

### Vulkan: GPU Hang in Snowy Forest

**Cause:** Known MoltenVK issue with certain areas.

**Fix:** Play that area in DirectX 11 mode.

### Vulkan: Stretched Polygons (Bushes/Grass)

**Cause:** Stale Vulkan pipeline cache after MoltenVK update.

**Fix:**
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### High Resolution Mode White Screen

**Cause:** Known issue with bottle's Advanced Settings.

**Fix:** Leave High Resolution Mode off.

### Error 1114 (unityplayer.dll missing or corrupt)

**Cause:** Overwriting graphics DLLs or launching without proper working directory.

**Fix:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`
2. Launch via Gryphline launcher (not direct `Endfield.exe`)

### Memory Pressure Freeze (16 GB Macs)

**Symptoms:** Game freezes while sound continues playing, swap climbs to several GB.

**Fix:**
1. Force-quit `Endfield.exe`
2. Close background applications
3. Lower texture quality and resolution
4. Relaunch

### Shader Compilation Stutter

**Cause:** First-time encounter with new effects/shaders.

**Fix:** Wait for shader cache to warm up. Stutters diminish over time.

---

## Related Documentation

- [Installation Guide](installation.md) — Full setup and deployment
- [Troubleshooting Guide](troubleshooting.md) — Common failures and fixes
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained configurations
- [Technical Architecture](technical.md) — Under-the-hood details
- [ACE-CORE Regression](14-ace-core-regression.md) — Anti-cheat compatibility

---

## References

- [DXMT Project](https://github.com/3Shain/dxmt)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [MoltenVK](https://github.com/KhronosGroup/MoltenVK)
- [CrossOver Advanced Settings](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26)
- [CodeWeavers Compatibility: Endfield](https://www.codeweavers.com/compatibility/crossover/arknights-endfield)

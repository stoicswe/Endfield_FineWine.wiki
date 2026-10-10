# GPTK4 Upgrade Guide

## Overview

The **Apple Game Porting Toolkit 4 (GPTK4)** is Apple's latest graphics translation layer that upgrades DirectX 11/12 to Metal 4, enabling significant performance improvements for Windows games running on macOS. This guide covers the GPTK4 upgrade process for Endfield_FineWine, including installation, configuration, and performance considerations.

> **Note:** GPTK4 is evaluation-only software that must be downloaded from Apple's developer website. This repository does not bundle or redistribute GPTK4 — you must supply your own copy.

## Prerequisites

Before upgrading to GPTK4, ensure you have:

- **CrossOver 26.3** or later installed
- **Apple Silicon Mac** (M-series chip)
- **macOS 27** (GPTK4 requires macOS 27 / Sequoia beta)
- **Licensed copy of Arknights: Endfield**
- **GPTK4 DMG** downloaded from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/)

## Installation Methods

### Scripted Installation (Recommended)

The FineWine Patcher and `swap-into-crossover.sh` script can automate the GPTK4 installation:

```bash

# Mount the GPTK4 DMG first, then:

GPTK_DIR="/Volumes/<GPTK4 volume name>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```html

This will:
1. Replace the bundled D3DMetal 3.0 with GPTK4's D3DMetal 4.0
2. Re-sign the CrossOver bundle with ad-hoc signatures
3. Verify the patched app
4. Move it to `/Applications/CrossOver_Endfield_Patch.app`

### Manual Installation

If you prefer manual control, follow these steps:

```bash

# 1. Mount the GPTK4 DMG

# 2. Navigate to the redist/lib/external folder

GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"

# 3. Replace D3DMetal libraries in your patched CrossOver copy

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move originals aside as backups

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy new GPTK4 libraries

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Re-sign the bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Using FineWine Patcher.app

The graphical FineWine Patcher.app can also install GPTK4:

1. Mount the GPTK4 DMG
2. Open FineWine Patcher.app
3. Navigate to the "GPTK4 / D3DMetal" step
4. The patcher will read the DMG and install D3DMetal 4 into the created copy
5. No redistribution occurs — only the libraries from your DMG are used

## Performance Benefits

GPTK4 provides several significant improvements:

| Metric | D3DMetal 3.0 (CrossOver 26) | D3DMetal 4.0 (GPTK4) |
|---|---|---|
| **FPS (Max Settings)** | ~60-80 FPS | ~120 FPS |
| **RAM Usage** | ~16 GB | ~8-12 GB (~50% reduction) |
| **Shader Compilation** | More frequent stutters | Improved caching |
| **Frame Generation** | Not available | MetalFX frame generation support |

> **Important:** The 120 FPS benchmark and ~50% RAM reduction were achieved with GPTK4 installed on an M4 Pro with 24 GB unified memory.

## Configuration After Installation

### Setting the Graphics Backend

After installing GPTK4, configure CrossOver to use the new backend:

1. Open **CrossOver_Endfield_Patch.app**
2. Select the **Arknights Endfield** bottle
3. Go to **Advanced Settings → Graphics**
4. Choose **D3DMetal** (this now uses GPTK4's Metal 4 translator)
5. Enable **DLSS (MetalFX)** if desired (note: NVIDIA DLSS in-game settings causes black screen; use TAAU or AMD FSR3 instead)
6. Enable **MSync** for better synchronization

### Launch Options

When launching the game, use one of these methods:

**From the Gryphline launcher:**
- Open CrossOver_Endfield_Patch.app
- Select the Arknights Endfield bottle
- Double-click GRYPHLINK
- Use the dropdown next to "Start" → "Launch with DirectX 11"
- This passes `-force-d3d11` flag

**Direct launch:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### GPTK4 + DXMT Configuration

For optimal performance with GPTK4:

```bash

# Set environment variable for DXMT backend

export CX_GRAPHICS_BACKEND=dxmt

# Launch with GPTK4 D3DMetal

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" -force-d3d11
```bash

> **Note:** GPTK4 upgrades the bundled D3DMetal from 3.0 to 4.0, but you can still choose between DXMT (D3D11→Metal) and D3DMetal (D3D12→Metal 4) backends depending on your needs.

## Troubleshooting

### Common Issues

1. **Black screen after GPTK4 installation**
  - Ensure you're using `-force-d3d11` launch flag
  - Verify GPTK4 DMG was mounted correctly
  - Check that the app was re-signed properly

2. **Performance regression after upgrade**
  - Confirm GPTK4 is actually installed (check `CX_ACTIVE_GRAPHICS_BACKEND`)
  - Verify you're using the correct backend (D3DMetal vs DXMT)
  - Check that in-game settings use TAAU or FSR3, not NVIDIA DLSS

3. **"Operation not permitted" error**
  - Use the scripted path (`swap-into-crossover.sh`) instead of manual
  - The script builds a fresh copy, avoiding App Management restrictions
  - Or use FineWine Patcher.app which handles signing automatically

4. **Game resets renderer to Vulkan/DX12 after update**
  - Re-select DirectX 11 in the launcher
  - Or use the launcher's "Launch with DirectX 11" dropdown
  - Game updates can reset the renderer; re-apply the setting

### Verifying GPTK4 Installation

To confirm GPTK4 is active:

```bash

# Check the graphics backend

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process \
  -force-d3d11 2>&1 | grep -i "graphics backend"

# Should show: "set_graphics_backend using d3dmetal as the graphics backend"

# With GPTK4, this indicates D3DMetal 4.0 is active

```text

## Backend Comparison

| Backend | GPTK4 Status | Performance | Notes |
|---|---|---|---|
| **D3DMetal** | ✅ GPTK4 4.0 | ⭐ Best with GPTK4 | DirectX 12 → Metal 4, frame generation |
| **DXMT** | ✅ Compatible | 🔶 Good | D3D11 → Metal, no DLSS under DXMT |
| **DXVK** | ⚠️ Experimental | 🔄 Via Vulkan → MoltenVK | No DLSS, extra hop |
| **Wine wined3d** | ❌ Not recommended | ❌ Poor | Falls back to software rendering |

> **Recommendation:** Use **D3DMetal** with GPTK4 for the best performance, especially if you want DLSS-via-MetalFX frame generation.

## GPTK4 Caveats

### macOS Version Requirement

- GPTK4 requires **macOS 27 (Sequoia beta)** or later
- On macOS 26, stay with the bundled D3DMetal 3.0
- CrossOver 26.3 with GPTK4 runs on macOS 27 successfully (verified 2026-09-23)

### DLSS Limitations

- ⚠️ **Do NOT enable NVIDIA DLSS** in in-game settings under DXMT
- DLSS causes black screen under DXMT path
- Use **TAAU** or **AMD FSR3** for upscaling instead
- GPTK4's MetalFX provides a DLSS "spoof" but only works through D3DMetal path

### GPTK4 is Evaluation-Only

- Download from Apple Developer website (free Apple ID sufficient)
- Never bundled or redistributed by this project
- Only `lib64/apple_gptk/external/` libraries are swapped — never the entire GPTK
- You must supply your own licensed copy

## Related Documentation

- **[graphics-performance.md](graphics-performance.md)** — Full breakdown of backends, performance numbers, and tuning tips
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Performance measurements on memory-constrained Macs
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes
- **[installation.md](installation.md)** — Full build and deployment instructions
- **[technical.md](technical.md)** — Under-the-hood architecture deep dive
- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** — Graphics and GPTK overview

## Quick Reference Commands

```bash

# Scripted GPTK4 install (with DMG mounted)

GPTK_DIR="/Volumes/GPTK4_27/redist/lib/external" ./scripts/swap-into-crossover.sh

# Manual GPTK4 install

GPTK_VOL="/Volumes/GPTK4_27"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"

# Verify installation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" -force-d3d11 2>&1 | grep -i "graphics backend"

# Launch with GPTK4 + DX11

./scripts/launch-endfield.sh  # or manual launch with -force-d3d11
```bash

## Conclusion

The GPTK4 upgrade provides substantial performance improvements for Arknights: Endfield on Apple Silicon Macs, including up to 120 FPS on Max settings and ~50% RAM reduction. By following this guide, you can install GPTK4, configure the proper graphics backend, and enjoy a near-native macOS gaming experience.

Remember that GPTK4 requires macOS 27 and must be downloaded from Apple's developer website. The upgrade is optional if you're satisfied with D3DMetal 3.0 performance, but highly recommended for the best possible experience.

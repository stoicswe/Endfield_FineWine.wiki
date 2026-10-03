# Graphics Backends

This page documents the graphics translation architecture, available backends, and configuration options for running Arknights: Endfield on Apple Silicon through the patched CrossOver Wine.

## Overview

Endfield's Unity IL2CPP engine supports three native renderers: **Vulkan** (default), **DirectX 12**, and **DirectX 11**. Under CrossOver on Apple Silicon, these map to different translation paths with varying levels of support:

| Renderer | Translation Path | Status |
|---|---|---|
| DirectX 11 | D3DMetal (GPTK) / DXMT / DXVK | ✅ Working |
| DirectX 12 | vkd3d → Vulkan → MoltenVK | ❌ White screen (DXIL compile failure) |
| Vulkan | MoltenVK → Metal | ⚠️ Experimental (swapchain bug) |

> **Key insight:** GPTK/D3DMetal translates DirectX **straight to Metal**. Vulkan on Apple GPUs comes from **MoltenVK** (Vulkan → Metal), which CrossOver bundles. These are two fundamentally different graphics families.

## The Working Path: DirectX 11 → D3DMetal

### Why DirectX 11 is Required

Endfield defaults to Vulkan/DX12, but both fail under CrossOver 26.3:

- **DX12** fails because `vkd3d` cannot compile the game's DXIL/Shader Model 6 shaders, producing `Cannot load DXIL conversion library` and a white screen.
- **Vulkan** (via stock MoltenVK) crashes when the game recreates its swapchain (changing FPS or V-Sync).

**DirectX 11** routes directly into Apple D3DMetal with zero intermediate hops, rendering correctly with stable frame times.

### Forcing DirectX 11

The game must be explicitly launched in DX11 mode:

**Via Gryphlink launcher (recommended):**
1. Open `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

**Via command line:**
```bash
./scripts/launch-endfield.sh          # includes -force-d3d11 by default

# or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **⚠️ Important:** Setting the CrossOver backend to D3DMetal (`CX_GRAPHICS_BACKEND=d3dmetal`) does **not** reroute the game's DX12 off `vkd3d`. The game itself must run in DirectX 11. A game update can reset the renderer back to Vulkan/DX12 — if the white screen returns, re-select DirectX 11 in the launcher.

## Available Backends

CrossOver → Select the **Arknights Endfield** bottle → **Advanced Settings → Graphics** exposes:

### D3DMetal (Recommended)

- **Translation:** DirectX 11/12 → Metal
- **Path:** `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` (114 KB shim → `D3DMetal.framework`)
- **Features:** Supports DLSS-via-MetalFX frame generation (spoofed as NVIDIA), HDR
- **Note:** With GPTK4, DX12 → Metal 4 is fastest, but Endfield must still be forced to DX11 for stability

### DXMT

- **Translation:** DirectX 11 → Metal (full native implementation)
- **Path:** `lib/dxmt/x86_64-windows/d3d11.dll` (4.7 MB)
- **Features:** Supports DLSS/MetalFX toggle; closest structural match to Linux DXVK setups
- **Use case:** Alternative to D3DMetal; independently reported working with ReShade on macOS

### DXVK

- **Translation:** DirectX 11 → Vulkan → MoltenVK → Metal
- **Path:** `lib/dxvk/x86_64-windows/d3d11.dll` (3.2 MB)
- **Features:** Fallback option; extra hop means no DLSS
- **Use case:** When D3DMetal/DXMT fail; structurally similar to Linux Proton setups

### Wine (wined3d)

- **Translation:** DirectX 11 → Software/WineD3D
- **Status:** Avoid for Endfield — missing `d3dcompiler_47` causes flat meshes, and performance is poor

## GPTK4 Integration (Optional)

Apple's Game Porting Toolkit 4 upgrades D3DMetal 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR). This is **macOS 27-era software** and requires manual integration.

### Installing GPTK4

**Prerequisites:** macOS 27 (beta) + the patched CrossOver app

1. Download the *"Evaluation environment for Windows games 4.x"* DMG from [Apple's developer site](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG and note the volume name
3. Apply to the patched app:

```bash

# Scripted (recommended)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manually

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "/Volumes/<GPTK volume>/redist/lib/external/" .
cd - >/dev/null
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

> **⚠️ Licensing:** GPTK is evaluation-only software. Do not redistribute the DMG or its contents. The patcher.app reads the DMG you supply and never bundles it.

### GPTK4 Caveats

- On **macOS 26**, stay on bundled D3DMetal 3.0 — GPTK4 requires Metal 4
- Keep the `-old` backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh`)
- CrossOver 27 / Procyon may provide smoother GPTK4 integration

## Vulkan Renderer (Experimental)

The Vulkan renderer runs through MoltenVK and is **not** controlled by the bottle's D3DMetal setting.

### Requirements

- **MoltenVK 1.4.2+** (stock CrossOver ships 1.2.10, which has a swapchain recreation bug)
- The patched MoltenVK from `patches/moltenvk` fixes known issues (black screen after FPS change, GPU hang on Snowy Forest teleport)

### Launching Vulkan

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

### Known Vulkan Issues

| Issue | Cause | Fix |
|---|---|---|
| Black screen after FPS/V-Sync change | MoltenVK swapchain recreation bug | Upgrade to MoltenVK 1.4.2+ |
| GPU hang on Snowy Forest teleport | macOS kills WindowServer | Use DX11 instead, or apply patched MoltenVK |
| Stretched polygons/bushes | Stale pipeline cache | Delete `vulkan_pso_cache.bin` manually |
| Pipeline compile failures (>16 samplers) | Metal descriptor limit | Usually unused material permutations; ignore if invisible |

### Pipeline Cache Management

After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the stale cache:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch will recompile pipelines (slower initially, same as shader warm-up).

## Backend Selection Guide

| Scenario | Recommended Backend | Renderer |
|---|---|---|
| Standard play (M4 Pro, 24 GB) | D3DMetal 3.0 | DirectX 11 |
| Best performance (macOS 27 + GPTK4) | D3DMetal 4.0 | DirectX 11 (force DX12 for full GPTK4 benefit) |
| 16 GB Mac (memory constrained) | D3DMetal 3.0 | DirectX 11 + DLAA |
| Experimental/Vulkan testing | DXVK or DXMT | Vulkan (with MoltenVK 1.4.2+) |
| Modding with EFMI/XXMI | DXMT | DirectX 11 (see mod-injection docs) |

## Configuration Keys

The bottle's `cxbottle.conf` stores backend settings:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
DXMT_ENABLE_NVEXT=1
WINEMSYNC=1
```html

| GUI Setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

> **Note:** `scripts/create-bottle.sh` sets these automatically. To modify an existing bottle, edit `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf`.

## Performance Considerations

### CPU vs GPU Bound

On Apple Silicon, Endfield is **CPU and RAM bound**, not GPU:

- Rosetta 2 x86_64 JIT translation overhead pegs at least one core at ~100%
- Unity IL2CPP main render thread is single-threaded
- Unified memory means GPU VRAM (5–6 GB) competes with system RAM

### 16 GB Mac Specifics

- Use **Very Low** graphics quality as baseline
- **Texture Quality** is the main memory lever — keep at Low/Medium
- **DLSS** works via MetalFX (spoofed NVIDIA adapter); use DLAA for sharpness, Quality mode for frames
- Monitor swap usage: `sysctl vm.swapusage` — if swap climbs past 6 GB with free memory near zero, expect freezes

### Thermal Behaviour

- Expect ~90 °C under sustained play on actively cooled Macs
- MacBook Air is **not recommended** (no active cooling → thermal throttling → stuttering)

## Troubleshooting

### White/Blank Screen

- **Cause:** Game reset to Vulkan/DX12 after update
- **Fix:** Launch with "Launch with DirectX 11" or `-force-d3d11`
- **Do NOT** overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — this breaks `unityplayer.dll` (error 1114)

### `unityplayer.dll` "Missing or Corrupt" (Error 1114)

- Caused by swapping graphics DLLs manually or launching `Endfield.exe` without the launcher's working directory
- Restore CrossOver's default DLLs and launch via Gryphlink

### Two Copies Running

- If direct `launch-endfield.sh` + launcher both run, they fight over files
- Quit both and start one

### High Resolution Mode White Screen

- Leave High Resolution Mode off (known issue [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

### Black Screen on Later Launches

- Delete game registry data via CrossOver → Run Command → `regedit`:
  - `HKCU\Software\Gryphline\Endfield`
  - `HKCU\Software\Gryphline\sdk_data`
- This resets in-game settings

## Related Documentation

- **[Installation](installation.md)** — Full setup guide including bottle creation
- **[Technical Architecture](technical.md)** — Deep dive into the graphics translation pipeline
- **[Performance](performance.md)** — Per-chip FPS targets and thermal behaviour
- **[14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** — Measured numbers and settings
- **[Troubleshooting](troubleshooting.md)** — Common failures and fixes
- **[Mod Injection Research](../mod-injection/README.md)** — Backend considerations for EFMI/XXMI modding

## Debug Logging

To capture graphics-related debug logs:

```bash

# Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Specific graphics channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+d3d11,+d3d,+moltenvk" ...
```bash

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.

# graphics_and_performance

> **User Guide:** Graphics configuration and performance optimization for Arknights: Endfield on Apple Silicon macOS with CrossOver Wine.

This page covers the graphics backends, performance targets, and optimization settings for running Arknights: Endfield through the patched CrossOver Wine build. For the full engineering background, see the [technical architecture documentation](technical.md) and [performance measurements](14-performance-on-16gb-macs.md).

## 📊 Quick Performance Overview

| Mac Tier | Configuration | Expected FPS |
|----------|--------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

> **⚠️ Critical:** MacBook Airs have no active cooling fans. Sustained Rosetta 2 translation generates intense heat, causing severe thermal throttling. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

## 🎮 Graphics Backend Selection

CrossOver 26 exposes **five per-bottle backends** in Advanced Settings:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **Wine (wined3d)** | Auto | ⚠️ 2D only | N/A | N/A | Black/grey screen — no 3D without flag |

### How to Select a Backend

1. Open CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics**
2. Select your desired backend:
  - **DXMT** — DirectX 11 → Metal translation (thin, direct API mapping)
  - **D3DMetal** — DirectX 11/12 → Metal (Apple's Game Porting Toolkit)
  - **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (extra hop, no DLSS)
3. Enable **MSync** (Mach-semaphore sync) for stability
4. Enable **DLSS (MetalFX)** only if using DXMT with the NGX resource-parameter fix, or use **TAAU** or **AMD FSR3** with stock DXMT 0.80

> **⚠️ Important:** Endfield **must run in DirectX 11 mode**. It defaults to Vulkan/DX12, and under CrossOver 26.3 both fail → white/blank screen. Set the renderer to **DirectX 11** in the launcher's/graphics settings (persists in `Software\\Gryphline\\Endfield`). A game update can reset the renderer back to Vulkan/DX12 — re-select DirectX 11.

## 📦 Installing GPTK4 (Optional but Highly Recommended)

> **Apple's GPTK is evaluation-only software — download it yourself.** This repo cannot bundle it.

GPTK4 upgrades the bundled D3DMetal **3.0 → 4.0** (DirectX 12 → Metal 4, MetalFX frame-generation, HDR) for the newest/fastest path. Without GPTK4, you may see significantly worse performance and shader translation issues.

### Prerequisites

- macOS 27 (beta) or newer
- Apple ID (free Apple Developer account historically sufficient)
- CrossOver 26.3 patched app (`CrossOver_Endfield_Patch.app`)

### Scripted Installation (Recommended)

```bash

# Point the swap script at the GPTK DMG's redist/lib/external folder

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

### Manual Installation

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **⚠️ Caveats:**
> - GPTK4 wants macOS 27 (beta) + Metal 4. On macOS 26, stay on the bundled D3DMetal 3.0.
> - GPTK4 in CrossOver 26.3: D3DMetal **4.0b2** runs Endfield in DX11 mode on M4/macOS 27.0 (verified 2026-09-23).
> - Keep the `-old` / `external.cxorig` backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock 3.0).

## 📈 Performance Targets & Real-World Numbers

### Reference Machine: Apple M4 Pro (12-core, 24 GB Unified Memory), macOS 27.0, CrossOver 26.3

| Metric | DXMT (`-force-d3d11`) | D3DMetal (`-force-metal`) |
|--------|----------------------|--------------------------|
| **RAM Usage** | ~8–12 GB (fluctuates) | ~16 GB |
| **Max Settings FPS** | **120 fps** | Playable but lower |
| **Shader Stutters** | Occasional (less frequent) | Occasional |
| **Upscaling** | TAAU / FSR3; DLSS via MetalFX with NGX fix | DLSS via MetalFX |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

> **💡 Tip:** Occasional shader compilation stutters may occur during first-time encounters with new effects or areas. These diminish over time as DXMT's shader cache warms up.

### 16 GB Mac Performance (Measured on M4 10-core)

- **Memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB GPU allocations share the same pool as the OS and other apps.
- **Quit other apps** before playing (browsers, chat, Creative Cloud, AI assistants).
- **Frame-rate limit** is the Unity main thread under Rosetta (~100% of one core); GPU sits at 55–65% busy.
- **Settings that play well** on 16 GB:
  - Graphics Quality: Very Low → customize
  - Resolution: 1800×1169 fullscreen
  - FPS: 120, V-Sync off
  - Global/Teammate Skill Effects: Low
  - Shadow Quality: Very Low
  - **Texture Quality: Medium** (main memory lever)
  - Volumetric Fog: off, Volumetric Cloud: Very Low
  - Anisotropic: ×4
  - Ambient Occlusion: Very Low
  - Scene/Ambient Details and Vegetation Density: Low
  - Screen Space Reflections: off
  - Image Enhancement: **DLAA** (native-resolution AA) or **AMD FSR3 → Native AA**
  - Sharpening: 0–0.3
  - NVIDIA Reflex: on
  - Contact Shadows: on

> **⚠️ Memory-Pressure Freeze:** On 16 GB machines, teleporting into large areas can freeze the picture while sound keeps playing. One game thread hits ~99–100% CPU for 5+ minutes. **Force-quit, free memory, and relaunch.** Swap climbing past ~6 GB with free memory near zero is an early warning sign.

## 🔧 Optimization Tips

### Close Background Applications

- Browsers (Chrome, Safari)
- Discord, Slack, Teams
- Creative Cloud, AI assistants
- Any heavy CPU/RAM consumers

### Use `-force-d3d11` Launch Flag

```bash

# Via launch-endfield.sh (recommended):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Enable MSync in Bottle Settings

Already configured by `create-bottle.sh`, but verify:
```bash

# Check cxbottle.conf

grep "WINEMSYNC" ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Should show: "WINEMSYNC" = "1"

```text

### Texture Quality is the Main Memory Lever

Textures live in unified memory. On 16 GB Macs:
- **Low** or **Medium** texture quality
- Drop to Low if large areas hitch or freeze

### Resolution & Anti-Aliasing

- Resolution / anti-aliasing is GPU work; the GPU has headroom
- **DLSS works** under D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX
- **DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames
- **Chromatic Aberration** is a deliberate colour-fringe blur — turning it off sharpens the image for free
- **Sharpening** (0.3–0.5) helps with DLSS

### Frame Cap

- **120 FPS** is fine if it holds
- A **60 FPS cap** gives steadier pacing when 120 doesn't hold

### High Resolution Mode

- **Keep High Resolution Mode off** (white screen issue, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); it would also quadruple the pixel count)
- "More Space" (1800×1169) is stretched 1.68×, which looks soft
- **macOS Displays → Default** (1512×982 on a 14") maps 2:1 onto the Retina panel — fewer pixels, sharper image

## 🛠️ Troubleshooting Graphics Issues

### White/Blank Screen After Game Update

**Cause:** Game update resets renderer to Vulkan/DX12.
**Fix:** Re-select DirectX 11:
- Launchers's **Launch with DirectX 11** dropdown (next to Start button), or
- Launch `Endfield.exe` with `-force-d3d11`

> **Do NOT** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

### Vulkan Mode: Black Screen After FPS/V-Sync Change

**Cause:** CrossOver's bundled MoltenVK doesn't survive swapchain recreation.
**Fix:**
```bash

# Kill wineserver and reinstall newer MoltenVK

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python
Then install MoltenVK 1.4.2 or the patched one, or play in DirectX 11.

### Vulkan Mode: Bushes/Grass as Odd Stretched Polygons

**Cause:** Stale Vulkan pipeline cache compiled under previous module build.
**Fix (manual):**
```bash
rm "$HOME/Library/Application Support/CrossOver/Bott

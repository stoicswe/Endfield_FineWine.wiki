# Graphics & Performance

## Overview

This page covers the graphics configuration, backend selection, and performance optimization for **Arknights: Endfield** running on Apple Silicon macOS via the patched CrossOver Wine build. After successfully launching the game (past the VMProtect/TenProtect protector and ACE anti-cheat), proper graphics configuration is essential for achieving playable frame rates and stability.

> **Note:** Graphics configuration is a **downstream** concern. The anti-cheat is the primary launch blocker; graphics only matters *after* the game gets past ACE. See [13-working-solution.md](13-working-solution.md) for the launch solution.

## Renderer: DirectX 11 (recommended) or Vulkan

**For Endfield specifically, DirectX 11 is the most-tested renderer.** The game defaults to Vulkan/DX12. **Vulkan works** through MoltenVK — the patched app bundles a patched MoltenVK — while **DirectX 12 fails** under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → white screen).

### Setting the Renderer

- **Via Gryphline launcher:** Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start. This passes `-force-d3d11`.
- **Via launch script:** Launch `Endfield.exe` with `-force-d3d11` flag (`scripts/launch-endfield.sh`).
- **Via NotProton:** When using Steam/NotProton, add `-force-d3d11` to launch options.

> **⚠️ Critical:** The in-game graphics settings have no API option, and the plain Start button uses the default renderer. A game update can reset the renderer back to DirectX 12 — that's the usual cause when the white screen "comes back." Always verify the launch flag is set.

### The Vulkan renderer

The game's Vulkan renderer runs through MoltenVK (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles the patched MoltenVK, so **Vulkan works out of the box**:

- **CrossOver's stock MoltenVK (1.2.10):** Also renders, but once the game recreates its swapchain (changing FPS or V-Sync) the window stays black and the game has to be force-closed ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/issues/2722)). `swap-into-crossover.sh` downloads 1.4.2 by default, which includes the fix.
- **Stock MoltenVK 1.4.2:** Fixes the black screen. Remaining issues (teleporting to Snowy Forest can hang GPU, TAAU/FSR3 artifacts near Recycling Stations, stutter until Metal pipeline cache is built) are documented in [issue #22](https://github.com/stoicswe/Endfield_FineWine/issues/22).
- **This repo's patched MoltenVK** (`patches/x64/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) is meant to fix those three problems. The FineWine Patcher ships it from 1.1.0 on (nightlies included), so you don't need to build it yourself.

> **⚠️ Pipeline cache warning:** After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache — `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` was compiled by the previous module build and can be reused with wrong shader/descriptor data (e.g. bushes/grass as odd, stretched polygons). Delete it manually and let the game rebuild it.

Launch with: `GFXARGS=-force-vulkan scripts/launch-endfield.sh`. This uses the direct launch, which is not supported and can stop at a black window on recent game builds.

## Pick the graphics backend

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Enable MSync

Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`). This improves synchronization stability.

### DLSS upscaling

- **DXMT + GPTK4 + NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.
- **Stock CrossOver 26.3 / DXMT 0.80:** Use **TAAU** or **AMD FSR3**. FineWine 1.2.3 alone does not install the DXMT NGX fix.
- **DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235):** DLSS upscaling works through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

## Installing GPTK4 (optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

### Via FineWine Patcher.app

1. Mount the *"Evaluation environment for Windows games …"* DMG from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Use the patcher's optional **GPTK4 / D3DMetal** step — it installs it into the copy it creates (`lib64/apple_gptk/external/`, plus the D3DMetal DLLs from the DMG's `redist/lib/wine/`). It is never bundled or redistributed — the app reads the DMG you supplied.

### Manual installation

1. Download GPTK4 from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) → the file **"Evaluation environment for Windows games 4.x"**.
2. Mount the `.dmg` (appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name).
3. Apply to your **patched** CrossOver copy:

**Scripted (recommended):**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual:**
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"; done
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Caveats:**
> - **GPTK4 wants macOS 27 (beta)** + Metal 4. On **macOS 26**, stay on the bundled D3DMetal 3.0.
> - **D3DMetal 4.0b3 and later** must be installed with their own DLLs. CrossOver 26.3's D3DMetal 3.0 DLLs pass garbage to the 4.0b3+ framework, causing crashes.
> - Apple Silicon only; Rosetta 2 required.

## Performance notes

### Frame rate & quality settings

> **Optimal DX11 setup:** **DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`**. DXMT is independent of the D3DMetal/GPTK payload, so GPTK4 is not required for this path. TAAU is the recommended first upscaler on stock DXMT.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom; D3DMetal or DXMT — **cap 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — see below | — |

> **⚠️ CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS.** Use **TAAU** or **AMD FSR3** on that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling via MetalFX.

### Base M3 / 8-core Macs (measured)

> **Measured on:** MacBook Pro 14" (Mac15,3), Apple **M3** — **8-core CPU (4 P + 4 E)**, 10-core GPU, **24 GB** unified memory, macOS 27.2, patched CrossOver 26.3 with **GPTK 4 (D3DMetal backend)**, 2026-10-16. The game was rendering at **2560×1600**, Custom quality, Volumetric Fog/Cloud high.

| Metric (observed in play) | Value |
|---|---|
| GPU utilisation (`ioreg` "Device Utilization %") | **67–99 %** |
| GPU memory in use | ~6.2 GB |
| `Endfield.exe` physical footprint | **~11.8 GB** |
| Free memory / compressor | **~32–151 MB free**, **~9.3 GB** compressed |
| Page-ins | ~1,300/s sustained |
| Load average | **13–16** on 8 cores |
| Game CPU (`ps`) | 265–352 % |
| `MTLCompilerService` | **126–218 % CPU, continuous** |

**What helps, in order of impact:**

1. **Cap the frame rate.** Set in-game **60 FPS**; with the D3DMetal backend you can also export `D3DM_MAX_FPS=60`. At 67–99 % GPU utilisation a capped frame loop paces far more evenly than an uncapped, GPU-s

# graphics_and_performance

## Overview

This page covers the graphics backends and performance considerations for running Arknights: Endfield on Apple Silicon Macs using FineWine. It integrates graphics configuration options with measurable performance data to help users optimize their setup.

> [!WARNING]
> Both FineWine (standalone) and the FineWine Patcher are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

## Graphics Backends

FineWine supports multiple graphics translation layers, each with different performance characteristics and compatibility profiles.

### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---|---|---|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Direct3D 11 → Metal translation layer |
| **Launch flag** | `-force-d3d11` (launcher's **Launch with DirectX 11**) | Selects DirectX 11 renderer |
| **GPTK4** | Optional; upgrades D3DMetal backend only | DXMT doesn't use GPTK4 |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix | DLSS broken on CrossOver 26.3's DXMT 0.80 |
| **Mods (EFMI)** | ✅ Loads and works | Mod compatibility varies by backend |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth and fast |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works, but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Works, but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader-compilation stutter |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen (`Cannot load DXIL conversion library`) |

### DLSS Under DXMT: Stock and Patched Builds

| DXMT build | What to use |
|---|---|
| **Stock CrossOver 26.3 / DXMT 0.80** | **TAAU** or **AMD FSR3**. The FineWine Patcher updates Wine and MoltenVK but keeps the source CrossOver's DXMT modules, so patching alone leaves this bug in place. |
| **DXMT with the NGX fix** | DLSS upscaling has been tested working in Endfield's D3D11 path. Turn on the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings. |

## Performance Data

### Measured Performance by Mac Tier

| Mac tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)**, 14" MBP, 24 GB | Custom; D3DMetal or DXMT, **cap at 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | **Not recommended** (see below) | — |

### Performance Notes

- **RAM use**: DXMT uses ~8–12 GB of RAM against D3DMetal's ~16 GB, up to a **50% reduction**, which makes the game viable on 16 GB machines.
- **Shader stutters**: Occasional shader-compilation stutters can occur the first time new effects or areas appear. They become rarer as the shader cache warms up.
- **Frame cap**: 120 FPS is fine if it holds; a 60 cap gives steadier pacing when it doesn't.
- **Memory is the limit, not the GPU**: Unified memory means the game's 5–6 GB of GPU allocations come out of the same pool as everything else.

### 16 GB Macs: Specific Considerations

- **Quit other apps before playing**: browsers, chat, Creative Cloud, AI assistants. With them open the machine was deep in swap before the game got going.
- **The frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.
- **Texture Quality**: The main *memory* lever. Low or Medium on 16 GB; drop it first if large areas hitch or freeze.
- **Resolution / anti-aliasing**: GPU work, and the GPU has headroom. **DLSS works**: D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX.
- **Frame cap**: 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't.

### Vulkan Renderer

The game's Vulkan renderer runs through MoltenVK (Vulkan → Metal), not the bottle's D3DMetal setting. The Patcher bundles a patched MoltenVK, so **Vulkan works out of the box**.

| MoltenVK build | Behaviour |
|---|---|
| **CrossOver's stock 1.2.10** | Renders, but once the game recreates its swapchain (changing FPS or V-Sync does) the window stays black and the game has to be force-closed. |
| **Stock 1.4.2** | Fixes the black window. `swap-into-crossover.sh` downloads it by default. |
| **This repo's patched 1.4.2** | Fixes three remaining problems: teleporting to Snowy Forest can hang the GPU, TAAU/FSR3 artifacts near Recycling Stations, and stutter until Metal's pipeline cache is built. |

**Measured on a 16 GB M4 (CrossOver 26.2, stock MoltenVK 1.4.2):**
- The first Vulkan launch compiled shaders for ~10 minutes (~3–4 the next time).
- Frame pacing felt smoother than DX11, and it used about half the GPU memory.
- There's no DLSS under Vulkan; the game offers TAAU and AMD FSR3 instead.

### GPTK4 (Optional Upgrade)

GPTK4 upgrades the D3DMetal backend from 3.0 → 4 (DirectX 12 → Metal 4, MetalFX frame generation, HDR). It's **macOS 27-era software**, so treat it as an **optional, advanced upgrade**.

- **Probably not needed**: CrossOver 26.3 already bundles D3DMetal 3.0 (= GPTK 3.0), and that's what Endfield renders on out of the box.
- **16 GB Macs**: Endfield fits, but only just. The game's GPU allocations share unified memory with everything else, so memory, not the GPU, is the limit.
- **On "Vulkan"**: GPTK/D3DMetal does **not** provide Vulkan; it translates DirectX straight to Metal. Vulkan on Apple GPUs comes from **MoltenVK** (Vulkan → Metal), which CrossOver bundles and CXPatcher/Procyon upgrade.

## Performance Tuning

### Tips to Improve Performance

1. **Close browsers, Discord and other heavy background apps before launching.**
2. **Run DirectX 11**: choose **Launch with DirectX 11** in the Gryphline launcher (it passes `-force-d3d11`).
3. **Set the in-game resolution to 1080p**, or use the **70–80 % render scale** slider, to reduce GPU memory pressure if you see stutters.
4. **Keep MSync on** in the bottle settings (`create-bottle.sh` and Automated Setup turn it on by default).
5. **Lower settings that add memory pressure first**: Texture Quality, Shadows, Scene Details, Vegetation Density.
6. **Use MetalFX upscaling**: DXMT has it; MoltenVK has no automatic equivalent.

### Diagnosing Performance Issues

```bash
sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # system-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE \'"(Device Utilization %|In use system memory)"=[0-9]+\'
ps -M -p "$(pgrep -f \'Endfield[.]exe\' | head -1)"     # per-thread CPU of the game
sample "$(pgrep -f \'Endfield[.]exe\' | head -1)" 5 1   # 5 s of call stacks (look for MTLCompiler / AGXMetal)
```

### Metal Performance HUD

- **Patcher**: **Tools → Metal HUD…**
- **Script**: `UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh` for an existing bottle

Restart the bottle after toggling it.

## Troubleshooting Graphics Issues

### White or Blank Screen (Very Common After a Game Update)

The update reset the game's renderer to **DirectX 12**, which does not work under CrossOver 26.3: `vkd3d` can't compile the game's DXIL/SM6 shaders.

**Fix**: Run the game in DirectX 11.

- Start it with the launcher's **Launch with DirectX 11** (the dropdown next to Start; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`.
- **Vulkan also works**, through the patched MoltenVK the Patcher bundles.

### DXMT Turns White After Changing Resolution, Display Mode or V-Sync

CrossOver 26.3's Wine 11.0 can leave an older macOS client surface behind when Endfield recreates its Vulkan/DXGI swapchain. The Wine backport `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch` keeps and reuses that surface; rebuild and reapply the patched Wine modules (or re-patch with a current Patcher) to get the fix.

Until then, use **Fullscreen Window** and avoid changing V-Sync.

### DXMT: Enabling DLSS Turns the Scene Black

CrossOver 26.3's bundled DXMT 0.80 can't read textures stored through NGX's `SetVoidPointer` as D3D resource pointers. Use **TAAU** or **AMD FSR3** with that build.

### Vulkan: Logged Out with Every App Closed After Teleporting to Snowy Forest

A GPU hang that makes macOS kill WindowServer. The patched MoltenVK bundled by the Patcher fixes this; with an older or stock MoltenVK, play that area in DirectX 11.

### Vulkan: Bushes and Grass Render as Odd, Stretched Polygons After Updating MoltenVK

The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the pipelines MoltenVK compiled under the *previous* module build. Once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match and draw meshes with wrong shader or descriptor data.

**Fix**: Quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected. This project deliberately does **not** delete the cache automatically.

### Unityplayer.dll "Missing or Corrupt" (Error 1114)

A DLL-init failure, usually from swapping graphics DLLs (see above) or from launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch through the Gryphline launcher.

### White Screen with High Resolution Mode On

High Resolution Mode (the bottle's Advanced Settings) renders a white screen. Leave it off.

### Black Screen on Later Launches
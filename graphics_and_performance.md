# Graphics & Performance — User Guide

This page covers everything you need to get **Arknights: Endfield** rendering well on Apple Silicon macOS: graphics backends, renderer selection, upscaling (DLSS/TAAU/FSR3), the optional GPTK4 upgrade, launch options, and real-world performance expectations.

> **Scope:** Graphics is a *downstream* concern. The anti-cheat patches must be installed and working before any of this matters. If the game does not launch, see [installation.md](installation.md) and [troubleshooting.md](troubleshooting.md) first.

---

## Table of Contents

1. [Prerequisites & Hardware](#prerequisites--hardware)
2. [Graphics Renderers & Backends](#graphics-renderers--backends)
3. [Choosing a Backend in CrossOver](#choosing-a-backend-in-crossover)
4. [Upscaling: DLSS, TAAU & FSR3](#upscaling-dlss-taau--fsr3)
5. [Installing GPTK4 (Optional)](#installing-gptk4-optional)
6. [Launch Options & Scripts](#launch-options--scripts)
7. [Performance Expectations](#performance-expectations)
8. [Thermal & CPU Behaviour](#thermal--cpu-behaviour)
9. [Optimization Tips](#optimization-tips)
10. [16 GB Macs & Memory Pressure](#16-gb-macs--memory-pressure)
11. [Troubleshooting (Graphics)](#troubleshooting-graphics)
12. [Related Documentation](#related-documentation)

---

## Prerequisites & Hardware

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Patched build** | `CrossOver_Endfield_Patch.app` created via `scripts/swap-into-crossover.sh` or the FineWine Patcher.app |
| **Disk / time** | ~5 GB for the build tree; build ~10–60 min depending on chip |

> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Graphics Renderers & Backends

Endfield is a **Unity IL2CPP** title (not Unreal Engine 5). It offers three renderers, but only two work reliably under CrossOver:

| Renderer | Translation Path | Status | Recommendation |
|----------|------------------|--------|----------------|
| **DirectX 11** (`-force-d3d11`) | DXMT or D3DMetal → Metal | ✅ Works | **Recommended** — most tested, best compatibility |
| **Vulkan** | MoltenVK → Metal | ⚠️ Works | Playable, but DX11 is preferred for mod/DXMT setups |
| **DirectX 12** | vkd3d → Vulkan → MoltenVK | ❌ Broken | `vkd3d` cannot compile DXIL/SM6 shaders → white screen |

### DirectX 11 (Recommended)

Start the game with `-force-d3d11`. This is the most-tested path and works with both **DXMT** and **D3DMetal** backends.

- Use the Gryphline launcher's **"Launch with DirectX 11"** dropdown (next to Start), **or**
- Launch `Endfield.exe` with `-force-d3d11` yourself ([`scripts/launch-endfield.sh`](../scripts/launch-endfield.sh) does this automatically).

The in-game graphics settings have no API option, and the plain **Start** button uses the default renderer (Vulkan/DX12). A game update can reset the renderer back to DirectX 12 — that is the usual cause when a white screen "comes back."

### Vulkan

The Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK.

- **CrossOver's stock MoltenVK 1.2.10** renders, but once the game recreates its swapchain (changing FPS or V-Sync) the window stays black and the game must be force-closed ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).
- **MoltenVK 1.4.2+** fixes the black screen. `swap-into-crossover.sh` downloads 1.4.2 by default (`MVK_VER` to pin another release).
- **This repo's patched MoltenVK** (`patches/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) fixes additional issues: GPU hangs on teleport to Snowy Forest, TAAU/FSR3 artifacts near Recycling Stations, and stutter until Metal's pipeline cache is built.

Launch Vulkan with:
```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```python

> **After swapping MoltenVK** (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache:
> `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin`
> It is not cleared automatically; delete it manually and let the game rebuild it.

### DirectX 12 — Do Not Use

DirectX 12 fails under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL shaders → white screen). Setting the CrossOver backend to D3DMetal is **not** enough to reroute DX12 off vkd3d — the game itself must run in DirectX 11 or Vulkan.

---

## Choosing a Backend in CrossOver

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, lower RAM |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `Cannot load DXIL conversion library` |

### `cxbottle.conf` Keys

The GUI stores backend settings in the bottle's `[EnvironmentVariables]` section (`~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`). [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) writes them for you:

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Enable **MSync** in the bottle settings (already configured by `create-bottle.sh`).

To re-apply settings to an existing bottle:
```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

To disable MSync for a bottle (e.g. if the launcher crashes under Rosetta):
```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

To enable Apple's Metal Performance HUD overlay:
```bash
METAL_HUD=1 ./scripts/create-bottle.sh
```bash
Or toggle it in the patcher app under **Tools → Metal HUD…**. Restart the bottle after toggling.

---

## Upscaling: DLSS, TAAU & FSR3

### DLSS Under DXMT: Stock vs Patched Builds

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion causes `NGX: missing evaluation parameter Color` and a black scene.

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions. It addresses [3Shain/dxmt#233](https://github.com/3Shain/dxmt/issues/233).

| Build | DLSS Status | Recommended Upscaler |
|-------|-------------|----------------------|
| CrossOver 26.3 stock DXMT 0.80 | ❌ Broken (black screen) | **TAAU** or **AMD FSR3** |
| DXMT with NGX fix (#235) | ✅ Working via MetalFX | **DLSS (MetalFX)** |
| FineWine 1.2.3 | ⚠️ Retains source app's DXMT modules | Use TAAU/FSR3 unless you apply the DXMT fix separately |

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

### TAAU & FSR3

On stock DXMT 0.80, use **TAAU** or **AMD FSR3**. FSR3 *Native AA* often looks best; FSR Frame Generation can make performance slower.

### MetalFX / DLSS with D3DMetal

For DLSS upscaling with D3DMetal, enable **DLSS (MetalFX)** (`D3DM_ENABLE_METALFX=1`) and select DLSS in the game's graphics settings.

---

## Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it.

CrossOver 26.3 already bundles **D3DMetal 3.0** (= GPTK 3.0), and Endfield renders well on it out of the box. Apple's **Game Porting Toolkit 4** upgrades that bundled D3DMetal **3.0 → 4** (DirectX 12 → Metal 4, MetalFX frame-generation, HDR) for the newest/fastest path — but GPTK4 is **macOS 27-era software**, so treat it as an **optional, advanced** upgrade.

> **You may not need GPTK4.** On the reference M4 Pro / macOS 27.0 setup, Endfield runs well at default D3DMetal 3.0 with DX11 (120 FPS on Max settings).

### 1. Download from Apple

[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → Downloads list. Sign in with an Apple ID (a free Apple Developer account has historically been enough). The file you want is **"Evaluation environment for Windows games 4.x"** — its DMG holds the D3DMetal redistributable in `redist/lib/external/`.

Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name).

### 2. Apply to Your Patched CrossOver Copy

Apply it to the patched copy, so you keep both the anti-cheat fixes **and** GPTK4.

**Scripted (recommended):**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Copy that folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up

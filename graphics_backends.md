# Graphics Backends

This page documents the graphics backend architecture for running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine. It covers the available DirectX-to-Metal translation layers, how to select and configure them, and the performance characteristics of each.

## Overview

Endfield is a **Unity IL2CPP** game that renders through DirectX. On macOS, CrossOver translates DirectX calls to Apple's **Metal** framework via one of several backend layers. The choice of backend significantly impacts performance, memory usage, and compatibility — especially when combined with mod loaders like EFMI/3DMigoto.

> **⚠️ Critical:** Endfield must run in **DirectX 11** mode. It defaults to Vulkan/DX12, which fail under CrossOver 26.3. See [Run Endfield in DirectX 11](#run-endfield-in-directx-11) below.

## Available Graphics Backends

CrossOver 26.x provides four D3D11 implementations, each with different characteristics:

| Backend | Description | Size | Notes |
|---------|-------------|------|-------|
| **D3DMetal** | Apple's Game Porting Toolkit DirectX-to-Metal translator | 114 KB (shim) | Bundled with CrossOver 26.3 (D3DMetal 3.0). Thin forwarder to `D3DMetal.framework`. |
| **DXMT** | Open-source D3D11-to-Metal translation layer (3Shain/dxmt) | 4.7 MB | Full native implementation. Best performance for D3D11 titles. |
| **DXVK** | DirectX 10/11-to-Vulkan translation layer | 3.1 MB | Routes through MoltenVK (Vulkan-to-Metal). Extra hop, no DLSS. |
| **WineD3D (wined3d)** | Wine's built-in software/emulated D3D implementation | 425 KB | Fallback only. Poor performance. |

### Backend Selection

The active backend is determined per-process by `cxcompatdb.so`, which reads the bottle's `CX_GRAPHICS_BACKEND` setting. You can configure this via:

- **GUI:** CrossOver → select bottle → Advanced Settings → Graphics
- **Config file:** Edit `cxbottle.conf` in the bottle directory
- **Environment variable:** `CX_GRAPHICS_BACKEND=<backend>`

```ini

# In cxbottle.conf

[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt
```text

## Run Endfield in DirectX 11

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, which fail under CrossOver:

- **DX12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen
- **Vulkan** → requires a newer MoltenVK than CrossOver ships → black screen after swapchain recreation

### How to Force DirectX 11

**Method 1 — Gryphline Launcher (recommended):**
Use the dropdown next to the Start button → **"Launch with DirectX 11"**

**Method 2 — Launch flag:**
```bash
./scripts/launch-endfield.sh  # automatically appends -force-d3d11
```bash

**Method 3 — Direct wine invocation:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **⚠️ Do NOT enable NVIDIA DLSS** in the in-game graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

## Recommended Configuration

### Optimal Setup (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **DLSS** | ❌ Do NOT enable |

### Performance Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

## Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.**

### When to Use GPTK4

- **macOS 27 (Tahoe)** or newer
- **Apple Silicon** Mac (M-series)
- **Rosetta 2** required

> **On macOS 26 (Tahoe), stay on the bundled D3DMetal 3.0.** GPTK4 is macOS 27-era software.

### Installation Steps

#### 1. Download from Apple

Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) and download the **"Evaluation environment for Windows games 4.x"** DMG. Mount it and note the volume name.

#### 2. Apply to Your Patched CrossOver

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
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Caveats

- **GPTK4 wants macOS 27 (beta) + Metal 4.** On **macOS 26, stay on the bundled D3DMetal 3.0.**
- Keep the `-old` / `external.cxorig` backups and be ready to revert: `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock 3.0.

## Performance Notes

### Reference Hardware

Tested on Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.2.0 / 26.3.0.

### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool

### Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher)
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`)

## Experimental: Vulkan Renderer

The game's Vulkan renderer runs through MoltenVK (Vulkan → Metal), not the bottle's D3DMetal setting.

### MoltenVK Versions

| Version | Status | Notes |
|---------|--------|-------|
| CrossOver's bundled (1.2.10) | ❌ Black screen after swapchain recreation | `swap-into-crossover.sh` downloads 1.4.1 by default |
| Stock MoltenVK 1.4.2 | ✅ Fixes black screen | Some remaining issues (GPU hangs, artifacts) |
| This repo's patched MoltenVK | ✅ Fixes remaining issues | Ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield) |

### Vulkan Launch

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```python

### Post-Swap Cache Cleanup

After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not.

## Troubleshooting

### White / Blank Screen

**Most common cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**.

**Fix:** Run the game in **DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button), or launch Unity with `-force-d3d11`.

### Black Screen on Later Launches

Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2). The reporter's workaround was to delete the game's registry data:

```bash

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# Delete: HKCU\Software\Gryphline\sdk_data\…

```text

This resets the in-game settings.

### unityplayer.dll "Missing or Corrupt" (Error 1114)

A DLL-init failure, usually from swapping graphics DLLs. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode Renders White Screen

Leave it off. See [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

## Related Documentation

- [Installation & Setup](installation.md) — Full build and deployment guide
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained optimization
- [Technical Architecture](technical.md) — Deep dive into the compatibility layer
- [Working Solution](13-working-solution.md) — The complete fix that makes Endfield run

## Backend Selection in CrossOver 26

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

- **D3DMetal** *(recommended)* — DirectX 11/12 → Metal. With GPTK4, DX12 → Metal 4 is fastest, and it's the only path with **DLSS-via-MetalFX** frame generation. Force the game into **DirectX 12** mode for the full benefit.
- **DXMT** — good for DirectX 11 titles; also supports the DLSS/MetalFX toggle.
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS).

Also enable **DLSS (MetalFX)** and **MSync** — or let [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) set the backend and both toggles.

### cxbottle.conf Keys

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

AVX2 (from Rosetta 2 on macOS 15+, not from GPTK) needs no setting: CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`.

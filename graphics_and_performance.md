# Endfield_FineWine — Graphics & Performance Guide

## Overview

This guide covers the graphics and performance aspects of running **Arknights: Endfield** on Apple Silicon Macs through the patched CrossOver Wine environment. It provides comprehensive information about graphics backends, performance optimization, and troubleshooting common issues.

## Hardware Requirements & Performance Expectations

### Minimum System Specifications

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Memory** | 16 GB minimum | 24 GB+ recommended for max settings |
| **Storage** | 5 GB+ for build | Additional space for game installation |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |

### Real-World Performance Benchmarks

> **Tested on:** Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3

#### Performance Matrix

| Mac Tier | Configuration | Expected FPS | Notes |
|----------|---------------|--------------|-------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** | Occasional minor stutters |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100% render scale, D3DMetal | ~60 FPS | Lower performance due to Metal overhead |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS | Memory-constrained performance |
| **MacBook Air (any chip)** | ❌ **Not recommended** | — | No active cooling, thermal throttling |

> ⚠️ **MacBook Air — OFF LIMITS**  
> MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling, stuttering, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

## Graphics Backend Selection

### Recommended Configuration (October 2026)

| Setting | Value | Reason |
|---------|-------|--------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance, mature DX11→Metal translation |
| **Launch Flag** | `-force-d3d11` | Forces DirectX 11 renderer (required for mods) |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) | Highly recommended for performance gains |
| **Upscaling** | **TAAU** or **AMD FSR3** | Safe alternatives to NVIDIA DLSS |
| **Mods (EFMI)** | ✅ Loads and works | Full compatibility with 3DMigoto |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|-------|------------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

> ⚠️ **Critical: NVIDIA DLSS Causes Black Screen**  
> Do NOT enable NVIDIA DLSS in the in-game graphics settings. Selecting NVIDIA DLSS as the upscaling method completely breaks 3D rendering under DXMT, resulting in a full black screen. This is because DLSS requires actual NVIDIA hardware tensor cores — the MetalFX "spoof" that D3DMetal provides is not available through the DXMT code path.

## Quick Start Guide

### Using the Patcher.app

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Releases also ship **`Arknights.Endfield.app.zip`** — the double-clickable launcher alias
3. Drop the launcher next to the patched app

### Manual Build and Installation

#### Step 1: Clone and Build Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

#### Step 3: Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it using CrossOver's GUI or command line.

#### Step 4: Run the Game

**Double-click `Arknights Endfield.app`** — the installer creates it next to the patched CrossOver. It opens the Gryphline launcher through the direct wine path.

**Or start the game directly** (once installed):
```bash
./scripts/launch-endfield.sh
```bash

## Performance Optimization

### Memory Management

#### Memory Pressure Warning

Endfield performance is **overwhelmingly CPU and RAM bound, not GPU**:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

#### Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching.
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher). Vulkan is experimental and may introduce additional overhead.
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure if you experience VRAM-induced stutters.
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).
- Quit other apps before playing — browsers, chat, Creative Cloud, AI assistants.

### 16 GB Mac Optimization

For 16 GB machines, Endfield fits but only just — the game's GPU allocations share unified memory with everything else. Memory, not the GPU, is the limit.

#### Starting Point That Was Very Playable

A starting point that was very playable on a 16 GB M4 (CrossOver 26.2, GPTK 4.0b2, browsers/chat closed):

- Graphics Quality *Very Low*, then customised
- Resolution 1800×1169 fullscreen
- FPS 120, V-Sync off
- Global and Teammate Skill Effects *Low*
- Shadow Quality *Very Low*
- **Texture Quality *Medium*** (main memory lever)
- Volumetric Fog off, Volumetric Cloud *Very Low*
- Anisotropic ×4
- Ambient Occlusion *Very Low*
- Scene / Ambient Details and Vegetation Density *Low*
- Screen Space Reflections off
- Image Enhancement **NVIDIA DLSS → DLAA**, Sharpening 0
- NVIDIA Reflex on
- Contact Shadows on

#### Performance Measurement Commands

```bash
sysctl vm.swapusage                                   # swap used
memory_pressure | tail -1                             # system-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"     # per-thread CPU of the game
```bash

## Graphics Backend Details

### D3DMetal vs DXMT Performance

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|--------|---------------------------|-----------------------|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS spoof (MetalFX) | TAAU / FSR3 only |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

### Vulkan Renderer (Experimental)

Vulkan now renders via MoltenVK when using MoltenVK **1.4.2+** (see [KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/issues/2722)). CrossOver 26.2's bundled MoltenVK 1.2.10 has a swapchain recreation bug that causes a black window after an FPS change — upgrading to 1.4.2 (as `swap-into-crossover.sh` now does by default) resolves this. Treat Vulkan as **experimental**.

Launch it with:
```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

## Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

### 1. Download from Apple

[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → the Downloads list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)). Sign in with an Apple ID (a free Apple Developer account has historically been enough). The file you want is **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x") — its DMG holds the D3DMetal redistributable in `redist/lib/external/`. Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name).

### 2. Apply it to your **patched** CrossOver copy

Apply it to the patched copy, so you keep both the anti-cheat fixes **and** GPTK4.

**Scripted (recommended)** — point the swap script at the DMG's `redist/lib/external` and it rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual** — replace the two D3DMetal libraries (keep the `-old` backups), then re-seal the bundle:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"   # editing the app broke its seal
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Troubleshooting Common Issues

### White / Blank Screen (Very Common After a Game Update)

The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3 (DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`; Vulkan needs a newer MoltenVK, see below). **Fix: run the game in DirectX 11** — start it with the Gryphline launcher's **Launch with DirectX 11** (in the dropdown next to Start), which passes `-force-d3d11`, **or** launch `Endfield.exe` with `-force-d3d11` yourself (`scripts/launch-endfield.sh` does).

### Vulkan Mode: Screen Goes Black After FPS or V-Sync Change

CrossOver's MoltenVK doesn't survive the game recreating its swapchain. The game keeps running but won't close normally; stop it with:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python

### Vulkan Mode: Pipeline Cache Issues

The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match and draw meshes with wrong shader/descriptor data. **Fix (manual):** quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### unityplayer.dll "missing or corrupt" (error 1114)

A DLL-init failure, usually from swapping graphics DLLs (see above) or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode

The bottle's Advanced Settings renders a white screen — leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

### Black Screen on Later Launches

Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter's workaround was to delete the game's registry data (`HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

## Advanced Configuration

### Selecting Graphics Backend in CrossOver

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

- **D3DMetal** *(recommended)* — DirectX 11/12 → Metal. With GPTK4, DX12 → Metal 4 is fastest, and it's the only path with **DLSS-via-MetalFX** frame generation. Force the game into **DirectX 12** mode for the full benefit.
- **DXMT** — good for DirectX 11 titles; also supports the DLSS/MetalFX toggle.
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS).

Enable **MSync**. Enable **DLSS (MetalFX)** only for the D3DMetal backend; with DXMT, leave NVIDIA DLSS disabled and use the in-game **TAAU** or AMD FSR3 upscaler instead.

### Backend-Specific Settings

| Backend | Recommended Settings | Notes |
|---------|---------------------|-------|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | Best performance, full mod support |
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` + `-force-d3d11` | Works but slower than DXMT |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` + `-force-d3d11` | Experimental, heavy shader compilation |

### Performance Monitoring Scripts

```bash

# Check system resources during gameplay

./scripts/performance-monitor.sh

# Capture debug logs

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log

# Check memory usage

./scripts/check-memory-usage.sh

# Monitor GPU utilization

./scripts/check-gpu-usage.sh
```html

## Frequently Asked Questions

### Q: Do I need GPTK4?

> **GPTK4 is highly recommended.** The performance gains documented here (120fps, 50% RAM reduction) were achieved

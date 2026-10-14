# Graphics & Performance

**Arknights: Endfield** on Apple Silicon macOS requires specific graphics configuration to achieve playable framerates. This guide covers backend selection, the optional GPTK4 upgrade, renderer requirements, and performance tuning for different Mac configurations.

---

## Table of Contents

1. [Quick Summary](#quick-summary)
2. [The DirectX 11 Requirement](#the-directx-11-requirement)
3. [Graphics Backends](#graphics-backends)
4. [Installing GPTK4 (Optional Upgrade)](#installing-gptk4-optional-upgrade)
5. [Performance by Hardware Tier](#performance-by-hardware-tier)
6. [Thermal & Memory Behaviour](#thermal--memory-behaviour)
7. [Performance Tuning Tips](#performance-tuning-tips)
8. [The Vulkan Renderer (Experimental)](#the-vulkan-renderer-experimental)
9. [Troubleshooting](#troubleshooting)

---

## Quick Summary

| Setting | Recommendation |
|---|---|
| **Game renderer** | DirectX 11 (`-force-d3d11`) |
| **CrossOver backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) |
| **GPTK4** | Highly recommended |
| **Upscaling** | TAAU or AMD FSR3 |
| **DLSS** | ❌ Do NOT enable (causes black screen under DXMT) |

> **Bottom line:** Use **DXMT + DirectX 11 + GPTK4** for the best experience. This configuration achieves ~120 FPS on max settings with ~50% less RAM usage compared to the default D3DMetal path.

---

## The DirectX 11 Requirement

Endfield defaults to **Vulkan** or **DirectX 12**, neither of which works well under CrossOver 26.3:

- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders, resulting in a white screen with the error `Cannot load DXIL conversion library`.
- **Vulkan** → Requires a newer MoltenVK than CrossOver ships (see [The Vulkan Renderer](#the-vulkan-renderer-experimental)).

**You must run the game in DirectX 11 mode.** This uses the mature D3DMetal/DXMT translation path and renders correctly.

### How to set DirectX 11

**Option 1: Gryphline Launcher (recommended)**

Open the **Arknights Endfield** bottle in `CrossOver_Endfield_Patch.app`, select **GRYPHLINK**, then use the dropdown next to the Start button and choose **"Launch with DirectX 11"**. This passes the `-force-d3d11` flag automatically.

**Option 2: Launch script**

```bash
./scripts/launch-endfield.sh
```bash

The script handles wineserver cleanup, graphics arguments, and debug logging. Override the graphics args with the `GFXARGS` environment variable if needed:

```bash
GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```bash

**Option 3: Direct wine invocation**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

> ⚠️ **Important:** A game update can reset the renderer back to Vulkan/DX12, causing the white screen to return. If this happens, re-select DirectX 11 in the launcher.

---

## Graphics Backends

CrossOver offers four graphics backends. Select them via: **CrossOver → Arknights Endfield bottle → Advanced Settings → Graphics**

### Backend Comparison

| Backend | Flag | Rendering | Mod Support | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | **Recommended.** Smooth, fast, with GPTK4 |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter |
| **Wined3D** | *(no backend)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering |

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces.
2. **GPTK4 synergy:** The Game Porting Toolkit v4 patch improves Metal shader compilation and resource management, benefiting DXMT's direct pipeline.
3. **Dramatically lower memory usage:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to a **50% reduction** — making the game viable on 16 GB machines.
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK), and frame times are consistent.

### Setting the Backend

Configure the backend in the bottle's `cxbottle.conf` or via the CrossOver GUI:

| GUI Setting | `cxbottle.conf` Key | Value |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `dxmt`, `d3dmetal`, `dxvk`, or `wined3d` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| MSync | `WINEMSYNC` | `1` |

The `create-bottle.sh` script configures these automatically:

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

---

## Installing GPTK4 (Optional Upgrade)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** This repo cannot bundle it.

### What GPTK4 Provides

CrossOver 26.3 already bundles **D3DMetal 3.0** (= GPTK 3.0), which runs Endfield well out of the box. Apple's **Game Porting Toolkit 4** upgrades the bundled D3DMetal **3.0 → 4** (DirectX 12 → **Metal 4**, MetalFX frame-generation, HDR) for the newest/fastest path.

**GPTK4 is highly recommended** for the best performance (120 FPS benchmark, ~50% RAM reduction).

### Requirements

- macOS 27 (beta) or newer for full GPTK4 support
- On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version — no action needed

### Download GPTK4

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with an Apple ID (a free Apple Developer account is sufficient)
3. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
4. Mount the `.dmg`

### Apply GPTK4 to Your Patched CrossOver

**Scripted (recommended):**

```bash

# Copy the GPTK4 folder to your Downloads (or use the DMG directly)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

Or copy the folder first:

```bash
cp -r "/Volumes/GPTK4/redist/lib/external" ~/Downloads/GPTK_4/

# Then run the swap script — it picks up ~/Downloads/GPTK_4/redist/lib/external by default

./scripts/swap-into-crossover.sh
```bash

**Manual:**

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move existing D3DMetal aside as backup

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's D3DMetal in

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Re-seal the bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Using FineWine Patcher.app:**

Mount the DMG and the patcher's optional **GPTK4 / D3DMetal** step installs it automatically. It is never bundled or redistributed — the app reads the DMG you supply.

**Using CXPatcher / Procyon:**

[CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically. Its successor [Procyon](https://github.com/italomandara/Procyon) has GPTK4 support (pre-release). These tools patch graphics only — you still need this project's Wine-module swap for the anti-cheat.

### GPTK4 Caveats

- **GPTK4 wants macOS 27 (beta) + Metal 4.** On macOS 26, stay on the bundled D3DMetal 3.0.
- Apple Silicon only; Rosetta 2 required.
- Keep the `-old` backups and be ready to revert:
  ```bash
  SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

---

## Performance by Hardware Tier

> **Tested Machine:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.3.0. Also tested on M3 / macOS 26.5.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — see below | — |

> [!WARNING]
> **Do NOT enable NVIDIA DLSS** in the in-game settings when using DXMT — it causes a complete black screen / broken 3D rendering. Use **TAAU** or **AMD FSR3** instead.

---

## Thermal & Memory Behaviour

### CPU Utilization

Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.

### Temperatures

Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal — Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.

### Swap Pressure

Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. Unified memory means GPU VRAM allocations (5–6 GB) and system RAM share the same pool. Even an M4 Pro experiences significant swap pressure under sustained play.

**Quit background applications** (browsers, Discord, heavy apps) before launching.

---

## ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

---

## Performance Tuning Tips

### In-Game Settings

| Setting | Recommendation | Why |
|---|---|---|
| **Resolution** | 1080p or 70–80% render scale | Reduces GPU memory pressure |
| **Upscaling** | **TAAU** or **AMD FSR3** | Works on any GPU; DLSS breaks under DXMT |
| **Texture Quality** | Medium (on 16 GB) | Main memory lever — textures live in unified memory |
| **Shadows** | Low / Very Low | Adds draw calls → main thread work |
| **Volumetric Fog** | Off | Reduces fill rate |
| **Anisotropic** | ×4 | Minimal performance impact |
| **Ambient Occlusion** | Very Low | Expensive post-processing |
| **Reflections** | Off | Screen Space Reflections are costly |
| **DLSS** | ❌ OFF | Causes black screen under DXMT |

### System-Level

- Close browsers, Discord, and other heavy background apps before launching
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher)
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`)
- Keep **High Resolution Mode** off in CrossOver (renders a white screen — [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

### On 16 GB Macs

See the full breakdown: **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)**

Key points:
- Endfield fits, but only just — memory is the limit, not the GPU
- Texture Quality is the main memory lever — drop it first if large areas hitch
- The memory-pressure freeze (picture freezes, sound keeps playing) indicates severe swap pressure
- Force-quit, free memory, and relaunch if you experience this

---

## The Vulkan Renderer (Experimental)

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

### MoltenVK Versions

| MoltenVK | Status |
|---|---|
| **CrossOver's bundled (1.2.10)** | Renders, but goes black after swapchain recreation (FPS/V-Sync change) |
| **Stock MoltenVK 1.4.2** | Fixes the black screen. Three known issues remain (see below) |
| **This repo's patched MoltenVK** | Addresses the three remaining issues. Shipped in FineWine Patcher from 1.1.0 on |

### Known Issues with Stock MoltenVK 1.4.2

1. **Snowy Forest GPU hang** — teleporting to Snowy Forest can hang the GPU, causing macOS to kill WindowServer and log you out ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22))
2. **TAAU/FSR3 artifacts** near Recycling Stations
3. **Stutter** until Metal's pipeline cache is built

### Launching Vulkan Mode

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

### Pipeline Cache Management

After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), **delete the game's pipeline cache**:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not.

### Shader Compilation Limitation

> **`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`**

MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit. These are usually unused material permutations. This is an upstream MoltenVK limitation.

---

## Troubleshooting

### White / Blank Screen (after a game update)

The most common issue. A game update resets the renderer to **Vulkan or DirectX 12**, neither of which works well under CrossOver 26.3.

**Fix:** Run the

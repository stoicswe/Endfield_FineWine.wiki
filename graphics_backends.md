# Graphics Backends

> **Section:** Engineering Reference  
> **Last updated:** 2026-09-23  
> **Related docs:** [installation.md](installation.md) · [technical.md](technical.md) · [performance.md](performance.md) · [troubleshooting.md](troubleshooting.md)

This page documents the **graphics backend architecture** for running *Arknights: Endfield* on Apple Silicon macOS through the patched CrossOver Wine. It covers the available backends, how to select and configure them, the role of Apple's Game Porting Toolkit (GPTK4), and the performance characteristics of each path.

---

## Overview

Endfield is a **Unity IL2CPP** game that defaults to **Vulkan** or **DirectX 12**. Under CrossOver 26.3, neither of those default renderers works reliably:

- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen.
- **Vulkan** → CrossOver's bundled MoltenVK has a swapchain recreation bug → black screen after FPS/V-Sync changes (fixed in MoltenVK 1.4.2+).

The **recommended and most stable path** is to force the game into **DirectX 11** mode and use either **DXMT** or **D3DMetal** as the backend.

---

## Available Graphics Backends

CrossOver 26 exposes **five per-bottle graphics backends** via the Advanced Settings UI. These are stored in the bottle's `cxbottle.conf` file:

| Backend | Description | DirectX Support | Notes |
|---|---|---|---|
| **Auto** | CrossOver chooses automatically | All | Not recommended for Endfield |
| **DXMT** | DirectX 11 → Metal (3Shain/dxmt) | DX11 only | Best performance with `-force-d3d11` |
| **D3DMetal** | DirectX 11/12 → Metal (Apple GPTK) | DX11, DX12 | Apple's official translation layer |
| **DXVK** | DirectX 10/11 → Vulkan → Metal (MoltenVK) | DX10, DX11 | Fallback; extra hop, no DLSS |
| **Wine (wined3d)** | Wine's built-in software rasterizer | All | Slow; not recommended |

### Configuration Keys

The backend is selected via the following keys in `cxbottle.conf`:

```ini
"CX_GRAPHICS_BACKEND" = "dxmt"        # or "d3dmetal", "dxvk", "wined3d"
"CX_ACTIVE_GRAPHICS_BACKEND" = "dxmt"
```yaml

Additional toggles:

| Feature | Key | Values |
|---|---|---|
| DLSS (MetalFX) | `D3DM_ENABLE_METALFX` | `1` (D3DMetal + DXMT only) |
| MSync | `WINEMSYNC` | `1` |

> **Note:** `ROSETTA_ADVERTISE_AVX=1` is set automatically by CrossOver's `bin/wine` wrapper — no manual configuration needed.

---

## Recommended Configuration

### Primary Path: DXMT + `-force-d3d11`

This is the **highest-performance** and most stable configuration:

| Setting | Value |
|---|---|
| **Bottle Backend** | `dxmt` |
| **Game Renderer** | DirectX 11 (`-force-d3d11`) |
| **Upscaling** | TAAU or AMD FSR3 |
| **DLSS** | ❌ Disabled (causes black screen under DXMT) |
| **MSync** | ✅ Enabled |

**Performance:** ~120 FPS on Max settings (M4 Pro, 24 GB RAM).

### Alternative: D3DMetal + `-force-d3d11`

A functional fallback with slightly lower performance:

| Setting | Value |
|---|---|
| **Bottle Backend** | `d3dmetal` |
| **Game Renderer** | DirectX 11 (`-force-d3d11`) |
| **Upscaling** | TAAU, AMD FSR3, or NVIDIA DLSS (via MetalFX) |
| **MSync** | ✅ Enabled |

---

## Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.**

GPTK4 upgrades the bundled **D3DMetal 3.0** to **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR). It is **macOS 27-era software** and is **optional** — the game runs well on D3DMetal 3.0 alone.

### 1. Download from Apple

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
3. Mount the `.dmg` file.

### 2. Apply to Your Patched CrossOver

Apply GPTK4 to the **patched** CrossOver copy (not the original), so you keep both the anti-cheat fixes and GPTK4.

#### Scripted (Recommended)

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Manual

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

- **GPTK4 requires macOS 27 (beta) + Metal 4.** On **macOS 26**, stay on the bundled D3DMetal 3.0.
- Apple Silicon only; Rosetta 2 required.

---

## Experimental: The Vulkan Renderer

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

### Requirements

- **MoltenVK 1.4.2+** (fixes a swapchain recreation bug that causes a black screen after FPS/V-Sync changes).
- `scripts/swap-into-crossover.sh` downloads MoltenVK 1.4.2 by default.

### Launching

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```javascript

### Known Issues

| Issue | Solution |
|---|---|
| Black screen after changing FPS/V-Sync | Upgrade to MoltenVK 1.4.2+ |
| GPU hang after teleporting to Snowy Forest (logs you out) | Use the patched MoltenVK from `patches/moltenvk` |
| Stretched polygons after MoltenVK update | Delete `vulkan_pso_cache.bin` and let it rebuild |
| `sampler` attribute out of bounds | Unused material permutation; upstream MoltenVK limitation |

### Pipeline Cache

After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the game's pipeline cache:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

---

## Performance Notes

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

### Measured Performance (M4 Pro, 24 GB RAM)

| Configuration | Expected FPS |
|---|---|
| Max Settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| Medium, D3DMetal | ~60 FPS |
| Base M1/M2/M3/M4 (16 GB), DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |

### 16 GB Macs

Endfield fits on 16 GB Macs, but only just. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed measurements, settings that play well, and how to recognize the memory-pressure freeze.

### ⚠️ MacBook Air

**OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Troubleshooting

### White / Blank Screen

**Most common cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**.

**Fix:** Run the game in **DirectX 11**:
- Use the launcher's **Launch with DirectX 11** (dropdown next to the Start button), or
- Launch with `-force-d3d11`.

> **Do NOT fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies** — that breaks `unityplayer.dll` init (Windows error 1114).

### Black Screen with NVIDIA DLSS

**Cause:** NVIDIA DLSS causes a complete black screen under DXMT.

**Fix:** Use **TAAU** or **AMD FSR3** instead.

### High Resolution Mode

Causes a white screen. Leave it off.

### Black Screen on Later Launches

Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2). The workaround is to delete the game's registry data:

```bash

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# Delete: HKCU\Software\Gryphline\sdk_data\…

```text

This resets the in-game settings.

---

## Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen |

---

## See Also

- [installation.md](installation.md) — Full installation and setup guide
- [technical.md](technical.md) — Technical architecture deep dive
- [performance.md](performance.md) — Hardware specs and real-world performance
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Performance on memory-constrained Macs

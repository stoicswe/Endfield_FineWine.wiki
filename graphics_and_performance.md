# Graphics & Performance — User Guide

This page covers everything you need to know about graphics backends, rendering settings, upscaling, and real-world performance when running **Arknights: Endfield** on Apple Silicon macOS with Endfield_FineWine.

It applies to both project variants:

| Variant | What it is | Graphics control |
|---|---|---|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (DXMT, FEX, MoltenVK) | Prefix settings inside FineWine.app |
| **FineWine Patcher** | Patches a licensed copy of CrossOver 26.3 | CrossOver Advanced Settings per bottle |

> [!NOTE]
> Graphics tuning only matters **after** the game gets past the VMProtect protector and the ACE anti-cheat. If the game will not launch at all, see [installation.md](installation.md) and [troubleshooting.md](troubleshooting.md) first.

---

## Quick Reference: Recommended Setup

| Setting | Recommended Value |
|---|---|
| **Renderer** | DirectX 11 (`-force-d3d11`) |
| **Graphics backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT 0.80); DLSS via MetalFX only with the NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **High Resolution Mode** | Off |
| **Frame cap** | 60 FPS (16 GB Macs) / 120 FPS (M4 Pro, 24 GB+) |
| **GPTK4** | Optional, macOS 27+ only; highly recommended on M4 Pro |

---

## 1. Graphics Backends

CrossOver and FineWine expose several DirectX-to-Metal translation layers. Not all of them work equally well with Endfield.

### Available backends

| Backend | What it does | Best for |
|---|---|---|
| **DXMT** | DirectX 10/11 → Metal (direct, thin translation) | **Endfield's recommended path** |
| **D3DMetal** | DirectX 11/12 → Metal (via D3DMetal.framework / GPTK) | Works, but slower than DXMT on Endfield |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK → Metal | Fallback; extra translation hop, no DLSS |
| **Vulkan** | Native Vulkan → MoltenVK → Metal | Works; uses less GPU memory than DX11 on some Macs |
| **DirectX 12** | DirectX 12 → vkd3d → Vulkan → Metal | **Broken** under CrossOver 26.3 (white screen) |

### Backend comparison (measured)

| Backend | Launch flag | 3D rendering | EFMI mods | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full | ✅ Working | ⭐ Best | Recommended. Smooth, fast, lowest RAM usage |
| **D3DMetal** | `-force-metal` | ✅ Full | ✅ Working | 🔶 Slower | Noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full | ✅ Working | 🔶 OK | Functional, but DXMT outperforms it |
| **DXMT** | *(none)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` → white screen |

### Choosing a backend in CrossOver

Open the patched app, select the **Arknights Endfield** bottle, then:

**Advanced Settings → Graphics**

- Set **Graphics backend** to `DXMT` (recommended) or `D3DMetal`.
- Enable **MSync**.
- For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal, or with a DXMT build containing the NGX resource-parameter fix.

These settings are stored in the bottle's `cxbottle.conf` under `[EnvironmentVariables]`:

| GUI setting | `cxbottle.conf` key | Values |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` (absent = Auto) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

You can also apply these from the shell:

```bash

# Example: set DXMT backend, enable MSync and DXMT DLSS toggle

CX_GRAPHICS_BACKEND=dxmt WINEMSYNC=1 DXMT_ENABLE_NVEXT=1 \
  ./scripts/create-bottle.sh
```bash

Or re-apply to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

### Launch flags

Endfield defaults to **Vulkan/DirectX 12**. For the most stable experience, force DirectX 11:

- **Recommended:** Use the Gryphline launcher → **Launch with DirectX 11** (dropdown next to Start). This passes `-force-d3d11`.
- **Manual:** Launch `Endfield.exe` with `-force-d3d11` (see [installation.md §5](installation.md#5-run-the-game)). Direct launches are unsupported and can stop at a black window on recent game builds.
- **Vulkan:** Launch with `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (unsupported direct path).

> [!WARNING]
> **Do not force DirectX 12.** Endfield's DX12 path uses `vkd3d`, which cannot compile the game's DXIL/SM6 shaders under CrossOver 26.3 → white screen. Setting the CrossOver backend to D3DMetal does **not** reroute DX12 away from vkd3d; the game itself must run in DirectX 11 or Vulkan.

---

## 2. Renderer: DirectX 11 vs Vulkan vs DirectX 12

### Why DirectX 11 is recommended

DirectX 11 is the most-tested renderer for Endfield on macOS. It uses the mature D3DMetal/DXMT path, has the best mod compatibility (EFMI/3DMigoto chains cleanly through DXMT's D3D11 implementation), and avoids the shader-compilation stutter of DXVK.

### DirectX 12 — broken

Endfield defaults to Vulkan/DX12. Under CrossOver 26.3, DX12 fails because `vkd3d` cannot compile the game's DXIL shaders. Symptom: white/blank screen immediately after launch.

**Fix:** Re-select DirectX 11 in the launcher or in-game settings. A game update can reset the renderer back to DX12 — this is the usual cause when a previously working setup suddenly shows a white screen.

### Vulkan renderer

Endfield's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

- The patched app bundles a patched MoltenVK 1.4.2, which fixes a swapchain-recreation bug in CrossOver's stock 1.2.10 (black window after changing FPS or V-Sync).
- Vulkan uses about half the GPU memory of DX11 on some Macs, which can help on 16 GB machines.
- There is **no DLSS under Vulkan**; the game offers TAAU and AMD FSR3 instead.

Launch Vulkan (unsupported direct path):

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```python

> [!TIP]
> After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the game's pipeline cache or meshes may render with wrong shader data:
> ```bash
> rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
> ```

---

## 3. Upscaling & Image Quality

### DLSS (MetalFX)

DXMT's `nvngx.dll` implements DLSS upscaling through MetalFX Temporal.

- **CrossOver 26.3 stock DXMT 0.80:** Has an NGX parameter-conversion bug (`NGX: missing evaluation parameter Color` → black scene). Use **TAAU** or **AMD FSR3** instead.
- **DXMT with the NGX fix** ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)): DLSS upscaling tested working. Enable the bottle's **DLSS (Metal

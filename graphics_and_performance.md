# Graphics & Performance (D3DMetal, DX11, GPTK4)

The anti-cheat fixes get **Arknights: Endfield** past ACE; this page is about making it *render well*. It covers renderer selection, graphics backends, upscaling/DLSS, the optional GPTK4 upgrade, real-world performance numbers, and graphics-specific troubleshooting.

> **Scope:** Graphics is a downstream concern. The game must already launch past ACE before any of this matters. Nothing here unblocks the launch itself.

---

## Quick Reference

| Item | Recommendation |
|------|----------------|
| **Renderer** | **DirectX 11** (`-force-d3d11` / "Launch with DirectX 11") |
| **Backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) — best FPS and memory usage |
| **Upscaler** | **TAAU** or **AMD FSR3** on stock DXMT 0.80; **DLSS via MetalFX** only with the DXMT NGX fix |
| **GPTK4** | Optional. Upgrades the separate D3DMetal backend; not required for DXMT |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **Tested reference** | Apple M4 Pro, 24 GB RAM, macOS 27.0, CrossOver 26.3 — **~120 FPS Max settings** |

---

## 1. Renderer Selection: DirectX 11 vs Vulkan vs DirectX 12

Endfield is a **Unity IL2CPP** title (not Unreal Engine 5). It offers three renderers, but only two work reliably under CrossOver on Apple Silicon:

### DirectX 11 — Recommended

This is the most-tested path. It uses the mature D3DMetal/DXMT translation layers and is the configuration the project validates.

**How to force it:**
- Start the game from the **Gryphline launcher** and choose **Launch with DirectX 11** from the dropdown next to Start. This passes `-force-d3d11`.
- Alternatively, launch `Endfield.exe` directly with `-force-d3d11` (see `scripts/launch-endfield.sh`), though direct launch is **not supported** and can stop at a black window on recent game builds.

> **Game updates can reset the renderer.** A game update may switch Endfield back to its default (Vulkan/DX12), causing the familiar white/blank screen to return. Re-select DirectX 11 in the launcher or in-game settings.

### Vulkan — Works, but secondary

Vulkan runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK, so Vulkan works out of the box.

- **CrossOver's stock MoltenVK 1.2.10** has a swapchain recreation bug: changing FPS or V-Sync turns the window black ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).
- **MoltenVK 1.4.2** fixes the black screen. The repo's patched MoltenVK (ported from mary-ext's fork) additionally targets GPU hangs on teleport, TAAU/FSR3 artifacts, and pipeline-cache stutter.
- **After swapping MoltenVK** (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
  The next launch recompiles pipelines (slower cold start), then performance returns.

Launch Vulkan with:
```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```python
This uses the unsupported direct launch path.

### DirectX 12 — Broken

DirectX 12 fails under CrossOver 26.3 because `vkd3d` cannot compile the game's DXIL/SM6 shaders, producing a **white/blank screen** (`Cannot load DXIL conversion library`). Setting the CrossOver backend to D3DMetal does **not** reroute DX12 off `vkd3d` — the game itself must run in DirectX 11 or Vulkan.

---

## 2. Graphics Backends

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Thin D3D11→Metal mapping, lowest RAM |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Extra hop (DX11→Vulkan→Metal), heavy shader stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `vkd3d` DXIL failure |

### 2.1 DXMT (Recommended)

**DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) is CrossOver's D3D11→Metal translation layer. It is **independent of the D3DMetal/GPTK payload**, so GPTK4 is not required for this path.

- Maps D3D11 API calls almost 1:1 to Metal — thinner than D3DMetal.
- Uses roughly **half the RAM** of D3DMetal (~8–12 GB vs ~16 GB), making it viable on 16 GB Macs.
- Stable frame pacing; no DXVK-style shader compilation stutter.
- EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT.

> **DLSS on stock DXMT 0.80 is broken.** CrossOver 26.3 bundles DXMT 0.80, which has an NGX resource-parameter bug causing a black screen with DLSS. Use **TAAU** or **AMD FSR3** until the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) is included. FineWine 1.2.3 does not ship that DXMT fix.

### 2.2 D3DMetal

**D3DMetal** translates DirectX 11/12 directly to Metal. It is the backend that GPTK4 upgrades (D3DMetal 3.0 → 4).

- Works out of the box on CrossOver 26.3 (bundled D3DMetal 3.0 = GPTK 3.0).
- Higher CPU sync overhead than DXMT, especially for modern D3D12 pipelines.
- Supports DLSS upscaling via MetalFX when the bottle's **DLSS (MetalFX)** toggle is enabled (`D3DM_ENABLE_METALFX=1`).

### 2.3 DXVK

**DXVK** translates DirectX 10/11 → Vulkan → MoltenVK. It is a fallback with an extra translation hop.

- No DLSS.
- Heavy shader compilation stutter.
- EFMI injection fails under this path.
- Not recommended for Endfield.

### 2.4 Selecting a Backend in CrossOver 26

CrossOver 26's Advanced Settings expose five per-bottle backends: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`. The GUI stores these in the bottle's `cxbottle.conf` under `[EnvironmentVariables]`:

| GUI setting | `cxbottle.conf` key | Values |
|-------------|---------------------|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

`scripts/create-bottle.sh` writes these keys for you. `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings to an existing bottle.

> **AVX2:** No setting needed. CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` on macOS 15+.

---

## 3. Upscaling & DLSS

### DLSS Under DXMT: Stock vs

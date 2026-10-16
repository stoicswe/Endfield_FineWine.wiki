# Graphics Backends — Engineering Reference

**Endfield_FineWine** — Arknights: Endfield on Apple Silicon

> **Status:** ✅ Working. Verified on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

This page documents the graphics backend landscape for Arknights: Endfield under CrossOver Wine on Apple Silicon. It covers the available backends, their configuration, performance characteristics, and practical usage guidance.

---

## 1. Overview

Endfield's renderer defaults to **Vulkan**, but under CrossOver 26.x on macOS, Vulkan/DX12 both fail to render correctly. The mature translation path is **DirectX 11 → Metal**, with two primary implementations:

- **D3DMetal** — Apple's Game Porting Toolkit (GPTK) D3D→Metal translator (bundled in CrossOver 26 as D3DMetal 3.0)
- **DXMT** — 3Shain's D3D11→Metal translation layer (open source, CodeWeavers-funded)

A third path, **DXVK**, routes through Vulkan→MoltenVK and is experimental.

> **Critical:** The game *must* run in DirectX 11 mode (`-force-d3d11`). Endfield defaults to Vulkan/DX12, and under CrossOver 26.3 both fail → white/blank screen. See [troubleshooting.md → In-game graphics](troubleshooting.md#in-game-graphics) for details.

---

## 2. Backend Comparison Table

| Backend | Flag / Setting | Rendering | Mod Support (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Smooth, fast, with GPTK4 patch. Lower RAM usage (~8–12 GB). |
| **D3DMetal** | `-force-metal` or backend `d3dmetal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path. |
| **D3DMetal** | `-force-d3d11` + backend `d3dmetal` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it. |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` + `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter. EFMI injection fails. |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` → white screen. |
| **Vulkan (native)** | `GFXARGS=-force-vulkan` | ⚠️ Experimental | ⚠️ Works (with caveats) | 🔶 Variable | Requires MoltenVK 1.4.2+. Swapchain recreation bug; playable in Snowy Forest with patched MoltenVK. |

> **DLSS under DXMT:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing black screen with DLSS. Use **TAAU** or **AMD FSR3** on that build. DLSS via MetalFX works only with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). FineWine 1.2.3 alone does not include this fix.

---

## 3. Selecting a Backend in CrossOver

### 3.1 GUI Method

1. Open CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics**
2. Choose from the dropdown:
  - `Auto` (default — uses bottle's `CX_GRAPHICS_BACKEND` setting)
  - `D3DMetal`
  - `DXMT`
  - `DXVK`
  - `Wine (wined3d)`

### 3.2 Configuration File (`cxbottle.conf`)

The bottle's `cxbottle.conf` stores the active backend:

```ini
"CX_GRAPHICS_BACKEND" = "dxmt"
"CX_ACTIVE_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
"D3DM_ENABLE_METALFX" = "1"   # only for d3dmetal backend
"DXMT_ENABLE_NVEXT" = "1"     # only for dxmt backend
```bash

### 3.3 Command-Line Launch

```bash

# DXMT (recommended)

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# D3DMetal

CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh

# DXVK

CX_GRAPHICS_BACKEND=dxvk ./scripts/launch-endfield.sh
```text

### 3.4 Launch Flags

| Flag | Effect |
|---|---|
| `-force-d3d11` | Forces DirectX 11 renderer (required). Passed by Gryphline launcher automatically. |
| `-force-metal` | Forces D3DMetal backend (equivalent to `CX_GRAPHICS_BACKEND=d3dmetal`). |
| `MSYNC=0` | Disable Mach semaphore sync (use if launcher crashes with leftover Wine processes). |

---

## 4. Recommended Configuration (October 2026)

```bash

# Full command (DXMT + TAAU)

CX_GRAPHICS_BACKEND=dxmt \
GFXARGS="-force-d3d11" \
./scripts/launch-endfield.sh
```python

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces.
2. **GPTK4 synergy:** The Game Porting Toolkit v4 patch improves Metal shader compilation and resource management, which benefits DXMT's direct pipeline more than D3DMetal's internal pipeline.
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT's D3D11 implementation, meaning the proxy → real-d3d11 handoff works cleanly.
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK), and frame times are consistent.
5. **Dramatically lower memory usage:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to a **50% reduction** — making the game viable on 16 GB machines with headroom to spare.

---

## 5. Backend-Specific Details

### 5.1 DXMT (D3D11 → Metal)

- **Full native D3D11→Metal implementation** (3Shain/dxmt)
- Ships with CrossOver 26.3 as the default DX11 backend
- Carries sibling DLLs: `d3d10core.dll`, `dxgi.dll`, `nvapi64.dll`, `nvngx.dll`, `winemetal.dll`
- **DLSS:** Requires the NGX resource-parameter fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) for MetalFX upscaling. Without it, use TAAU or FSR3.
- **ReShade precedent:** Independently reported working on macOS under CrossOver with DXMT + DX11 path.

### 5.2 D3DMetal (Apple GPTK)

- **Thin forwarder shim** (~114 KB) that hands off to `D3DMetal.framework`
- Bundled in CrossOver 26 as D3DMetal 3.0 (= GPTK 3.0)
- **GPTK4** upgrades this to D3DMetal 4.0 (DX12 → Metal 4, MetalFX frame-generation, HDR)
- GPTK4 is **macOS 27-era software** — optional advanced upgrade. On macOS 26, stay on bundled D3DMetal 3.0.
- **Performance trade-off:** D3DMetal's GPU-sync model adds CPU overhead, worst for modern D3D12 pipelines.
- **Chain-loading:** 3DMigoto's `[System] proxy_d3d11` can chain to D3DMetal's shim, but whether hooks survive the shim→framework boundary is unmeasured.

### 5.3 DXVK + MoltenVK

- **Two-hop:** D3D11 → Vulkan (DXVK) → Metal (MoltenVK)
- CrossOver 26 bundles MoltenVK 1.2.10 (swapchain recreation bug → black screen after FPS/V-Sync change)
- **1.4.2** fixes the black screen (downloaded by `swap-into-crossover.sh` by default)
- **Vulkan 1.4.2** still has remaining issues: GPU hang on teleport to Snowy Forest (macOS kills WindowServer), TAAU/FSR3 artifacts near Recycling Stations
- **This repo's patched MoltenVK** (`patches/moltenvk`) targets those three remaining issues
- **No DLSS** under Vulkan; game offers TAAU and AMD FSR3 instead

### 5.4 Vulkan (native)

- **Experimental only.** Requires MoltenVK 1.4.2+ (patched or stock).
- First launch compiles shaders for ~10 minutes; subsequent launches ~3–4 minutes.
- Frame pacing felt smoother than DX11 in measurements; GPU busier, uses ~half the GPU memory.
- **No DLSS** — game offers TAAU and AMD FSR3 (FSR3 Native AA looked best; FSR Frame Generation made it slower).
- **Pipeline cache staleness:** Changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` or swapping MoltenVK requires deleting `vulkan_pso_cache.bin` and letting the game rebuild.

---

## 6. GPTK4 Installation (Optional, Advanced)

> **Apple's GPTK is evaluation-only software — download it yourself.** This repo cannot bundle it.

### 6.1 Via FineWine Patcher.app (Recommended)

1. Download GPTK4 from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the *"Evaluation environment for Windows games …"* DMG
3. In FineWine Patcher.app, use the optional **GPTK4 / D3DMetal**

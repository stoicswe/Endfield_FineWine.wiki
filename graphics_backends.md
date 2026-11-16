# Graphics Backends — Engineering Reference

**Endfield_FineWine** · Arknights: Endfield on Apple Silicon  
**Section:** Engineering Reference  
**Status:** Stable · Tested on CrossOver 26.2 / 26.3, macOS 26.5 / 27.0

---

## Overview

Arknights: Endfield is a **Unity IL2CPP** title that offers three renderers: **Vulkan (default)**, **DirectX 12**, and **DirectX 11**. On Apple Silicon under CrossOver Wine, the game must run through a translation layer to reach Apple's **Metal** graphics API. The choice of graphics backend determines:

- How DirectX calls are translated to Metal
- VRAM / unified memory usage
- Upscaling options (DLSS, TAAU, FSR3)
- Mod compatibility (EFMI / 3DMigoto)
- Frame pacing and shader compilation behavior

> **Graphics is a downstream concern.** The anti-cheat (ACE) fixes get the game past the launcher and into the login screen; graphics backends only matter once the game launches. Nothing in this section unblocks the initial launch — see [installation.md](../installation.md) and [13-working-solution.md](../project-information/13-working-solution.md) for the anti-cheat work.

---

## Available Graphics Backends

CrossOver 26 exposes five per-bottle backends through Advanced Settings → Graphics:

| Backend | `CX_GRAPHICS_BACKEND` | Translation Path | DLSS | Best For |
|---|---|---|---|---|
| **DXMT** | `dxmt` | DirectX 11 → Metal (direct) | Yes (with NGX fix) | **Recommended for Endfield** |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal (via GPTK) | Yes (MetalFX) | Fallback, GPTK4 upgrades |
| **DXVK** | `dxvk` | DirectX 10/11 → Vulkan → MoltenVK → Metal | No | Not recommended |
| **Vulkan** | *(game renderer)* | Vulkan → MoltenVK → Metal | No | Alternative renderer |
| **WineD3D** | `wined3d` | DirectX → OpenGL (software) | No | Legacy / broken |

### DXMT (DirectX to Metal Translation)

DXMT is a **native D3D11→Metal implementation** (3Shain/dxmt). It maps D3D11 API calls almost 1:1 to Metal, making it the thinnest translation layer available.

- **File:** `lib/dxmt/x86_64-windows/d3d11.dll` (~4.7 MB full implementation)
- **Launch flag:** `-force-d3d11` (or "Launch with DirectX 11" in the Gryphline launcher)
- **Upscaling:** TAAU, AMD FSR3, and DLSS via MetalFX (requires the NGX resource-parameter fix)
- **Memory:** ~8–12 GB on M4 Pro (up to 50% less than D3DMetal)

> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### D3DMetal (Apple Game Porting Toolkit)

D3DMetal is Apple's proprietary DirectX→Metal translator, distributed through the Game Porting Toolkit (GPTK). CrossOver 26 bundles **D3DMetal 3.0** (= GPTK 3.0).

- **File:** `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` (~114 KB shim → `D3DMetal.framework`)
- **Launch flag:** `-force-metal` (D3DMetal backend) or `-force-d3d11` (DX11 renderer through D3DMetal)
- **Upscaling:** DLSS via MetalFX
- **Memory:** ~16 GB on M4 Pro
- **GPTK4:** Can upgrade D3DMetal 3.0 → 4.0 (optional, macOS 27-era software)

### DXVK (DirectX to Vulkan)

DXVK translates DirectX 10/11 to Vulkan, which MoltenVK then translates to Metal.

- **File:** `lib/dxvk/x86_64-windows/d3d11.dll` (~3.1 MB)
- **Extra hop:** DX11 → Vulkan → Metal adds overhead
- **Issues:** Heavy shader compilation stutter, EFMI mod injection fails, no DLSS
- **Verdict:** Not recommended for Endfield

### Vulkan (via MoltenVK)

Endfield's default renderer is Vulkan. Under CrossOver it runs through **MoltenVK** (Vulkan→Metal), not through the bottle's D3DMetal setting.

- **File:** Bundled MoltenVK (patched 1.4.2 recommended; stock 1.2.10 has a swapchain bug)
- **Launch:** Leave the game on its default Vulkan renderer (do **not** force DX11)
- **Upscaling:** TAAU, AMD FSR3 (no DLSS)
- **Memory:** ~2.8–3.6 GB GPU memory (lower than DX11 paths)

### DirectX 12

**Not supported.** Endfield's DX12 path goes through `vkd3d`, which cannot compile the game's DXIL/SM6 shaders under CrossOver 26.3, producing:

```yaml
Cannot load DXIL conversion library
```yaml

Result: white/blank screen. A game update can reset the renderer to DX12 — this is the most common cause of a "white screen returns" issue.

---

## Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Game Renderer** | DirectX 11 (`-force-d3d11`) |
| **Launch Method** | Gryphline launcher → "Launch with DirectX 11" |
| **GPTK4** | Optional (DXMT does not use it) |
| **Upscaling** | TAAU or FSR3 on stock DXMT; DLSS via MetalFX with the NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 calls nearly 1:1 to Metal, avoiding D3DMetal's heavier abstraction.
2. **Lower memory:** ~8–12 GB vs ~16 GB for D3DMetal — critical on 16 GB unified memory Macs.
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT's D3D11 implementation.
4. **Stable frame pacing:** No DXVK-style shader compilation stutter; frame times are consistent.
5. **GPTK4 synergy:** GPTK4 improves Metal shader compilation, which benefits DXMT's direct pipeline.

---

## Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

---

## Selecting a Backend

### Via CrossOver GUI

1. Open `CrossOver_Endfield_Patch.app` (not the stock app).
2. Select the **Arknights Endfield** bottle.
3. Go to **Advanced Settings → Graphics**.
4. Choose the backend from the dropdown.
5. Toggle **DLSS (MetalFX)** and **MSync** as desired.
6. Apply changes and restart the bottle.

### Via `cxbottle.conf`

Backend settings live in the bottle's `[EnvironmentVariables]` section:

```text
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```yaml

| GUI Setting | Key | Values |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Example (recommended DXMT configuration):

```yaml
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```bash

### Via `create-bottle.sh`

The repository's bottle script can set the backend and toggles automatically:

```bash

# Create bottle with DXMT backend, DLSS, and MSync

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Custom backend override

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for a problematic bottle

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal Performance HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh
```python

> **Important:** Create the bottle with the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), after patching. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the stock app.

---

## Upscaling & DLSS

### DLSS Under DXMT: Stock vs Patched Builds

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. However, CrossOver 26.3's bundled DXMT 0.80 has a parameter-conversion bug:

- The game stores input textures through NGX's `SetVoidPointer`
- `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`
- The missing conversion in `castable()` makes that lookup fail
- Result: `NGX: missing evaluation parameter Color` and a black scene

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions, addressing [3Shain/dxmt#233](https://github.com/3Shain/dxmt/issues/233).

| Build | DLSS Status | Recommended Upscaling |
|---|---|---|
| CrossOver 26.3 stock DXMT 0.80 | ❌ Broken (black screen) | **TAAU** or **AMD FSR3** |
| DXMT with 3Shain/dxmt#235 fix | ✅ Working via MetalFX | DLSS (Quality/Balanced/Performance) |
| FineWine 1.2.3 | ⚠️ Retains source app's DXMT modules | TAAU or FSR3 until DX

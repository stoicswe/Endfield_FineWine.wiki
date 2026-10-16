# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference (`docs/`)  
> **Page:** `graphics_backends`  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Stable — verified on CrossOver 26.3 / Wine 11.0, macOS 26.5–27.0, Apple Silicon (M-series)

This page is the definitive engineering reference for the graphics backends available to Arknights: Endfield under the patched CrossOver build. It covers backend selection, configuration, performance characteristics, DLSS/upscaling behavior, and troubleshooting for each rendering path.

---

## 1. Overview

Arknights: Endfield is a **Unity 2021.3.34f5 IL2CPP** title with a heavily customized renderer. It offers three renderers internally — **Vulkan (default)**, **DirectX 12**, and **DirectX 11** — but under CrossOver only the **DirectX 11** path is reliably playable. The graphics backend determines how those DirectX calls are translated to Apple Silicon's Metal GPU API.

There are two fundamentally different translation families:

| Family | Backends | Translation path | Notes |
|--------|----------|------------------|-------|
| **Direct → Metal** | D3DMetal, DXMT | DirectX → Metal (single hop) | Faster, lower CPU overhead; where GPTK/DXMT live |
| **Indirect → Metal** | DXVK, Vulkan+MoltenVK | DirectX → Vulkan → Metal (two hops) | Extra abstraction layer; more shader compilation |

> [!IMPORTANT]  
> **Endfield must run in DirectX 11 mode** (`-force-d3d11`) regardless of which bottle backend you select. The game defaults to Vulkan/DX12, both of which fail or white-screen under CrossOver 26.3. Setting the bottle backend alone does **not** reroute the game's renderer — the game-side DX11 setting is required.

---

## 2. Supported Backends

CrossOver 26.3 exposes five per-bottle graphics backends in Advanced Settings: `Auto`, `D3DMetal`, `DXMT`, `DXVK`, and `Wine (wined3d)`. Four are practical for Endfield:

### 2.1 DXMT (Recommended)

**DXMT** (`3Shain/dxmt`) is a native D3D11→Metal translation layer. It is the fastest and most memory-efficient path for Endfield.

- **File:** `lib/dxmt/x86_64-windows/d3d11.dll` (~4.7 MB, full native implementation)
- **Launch flag:** `-force-d3d11`
- **Bottle key:** `CX_GRAPHICS_BACKEND=dxmt`
- **Best for:** Daily play, maximum FPS, lowest unified-memory pressure, DLSS via MetalFX (with the NGX fix)

### 2.2 D3DMetal (GPTK)

**D3DMetal** is Apple's Game Porting Toolkit translator, bundled with CrossOver as **D3DMetal 3.0** (GPTK 3.0). It translates DirectX 11/12 directly to Metal.

- **File:** `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` (~114 KB, thin forwarder/shim into `D3DMetal.framework`)
- **Launch flag:** `-force-d3d11` (or `-force-metal` for DX12)
- **Bottle key:** `CX_GRAPHICS_BACKEND=d3dmetal`
- **Best for:** DirectX 12 titles, GPTK4 features (Metal 4, MetalFX frame generation, HDR); not the fastest for Endfield's DX11 path

### 2.3 DXVK

**DXVK** translates DirectX 10/11 → Vulkan → MoltenVK → Metal.

- **File:** `lib/dxvk/x86_64-windows/d3d11.dll` (~3.1 MB)
- **Launch flag:** `-force-d3d11`
- **Bottle key:** `CX_GRAPHICS_BACKEND=dxvk`
- **Best for:** Fallback only; extra hop means more shader compilation stutter and no DLSS

### 2.4 Vulkan (MoltenVK) — Experimental

Endfield's native Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), independent of the bottle's D3DMetal/DXMT setting.

- **Requires:** MoltenVK 1.4.2+ (CrossOver 26.2 bundles 1.2.10, which has a swapchain-recreation bug)
- **Launch flag:** `-force-vulkan` (via `GFXARGS=-force-vulkan scripts/launch-endfield.sh`)
- **Best for:** Experimental testing; not recommended for daily play

### 2.5 wined3d (Not Recommended)

Wine's builtin software/OpenGL D3D11 implementation. No hardware acceleration on Apple Silicon. Do not use for Endfield.

---

## 3. Backend Comparison

| Backend | Bottle key | Launch flag | Rendering | Mods (EFMI) | Performance | Memory | DLSS | Notes |
|---------|-----------|-------------|-----------|-------------|-------------|--------|------|-------|
| **DXMT** | `dxmt` | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | ~8–12 GB | Via MetalFX (with NGX fix) | **Recommended** |
| **D3DMetal** | `d3dmetal` | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | ~16 GB | Via MetalFX | GPTK 3.0 bundled; GPTK4 optional |
| **D3DMetal** | `d3dmetal` | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | ~16 GB | Via MetalFX | DX12 path; higher CPU sync overhead |
| **DXVK** | `dxvk` | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | High | ❌ No | Extra Vulkan hop; EFMI injection fails |
| **Vulkan** | N/A | `-force-vulkan` | ⚠️ Partial | ⚠️ Limited | 🔶 Variable | ~5–6 GB GPU | ❌ No | MoltenVK 1.4.2+ required; experimental |
| **wined3d** | `wined3d` | N/A | ❌ No | ❌ No | 🔴 Unplayable | N/A | ❌ No | No GPU acceleration |

---

## 4. Configuration

### 4.1 Via CrossOver GUI

1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Click **Advanced Settings → Graphics**
4. Choose the backend from the dropdown:
  - `DXMT` (recommended)
  - `D3DMetal`
  - `DXVK`
5. Toggle **DLSS (MetalFX)** if using D3DMetal or a patched DXMT build
6. Toggle **MSync** on (recommended for this title)
7. Leave **High Resolution Mode** off (causes white screen in Endfield)

### 4.2 Via `cxbottle.conf`

The GUI writes to the bottle's environment configuration:

```yaml
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```yaml

Relevant keys (verified against CrossOver 26.3):

| GUI setting | Key | Values |
|-------------|-----|--------|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Example `cxbottle.conf` snippet for the recommended setup:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```bash

### 4.3 Via `scripts/create-bottle.sh`

The repository's bottle script applies backend settings automatically:

```bash

# Recommended: DXMT backend with DLSS toggle enabled

./scripts/create-bottle.sh

# Override backend and flags

BACKEND=dxmt ./scripts/create-bottle.sh
BACKEND=d3dmetal MSYNC=1 ./scripts/create-bottle.sh
```bash

See `scripts/README.md` for all supported environment variables.

### 4.4 Launch Flag: `-force-d3d11`

This is **mandatory** for Endfield on every backend. It forces Unity's renderer to DirectX 11 so the bottle backend can translate it to Metal.

```bash

# Via the helper script (recommended)

./scripts/launch-endfield.sh

# Direct invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> [!TIP]  
> The Gryphline launcher has a **"Launch with DirectX 11"** dropdown next to the Start button. Use it if launching through the launcher. The plain Start button uses the game's default renderer (Vulkan/DX12) and will white-screen.

---

## 5. DXMT Deep Dive

DXMT is the recommended backend for Endfield. It maps D3D11 API calls nearly 1:1 to Metal, avoiding the heavier abstraction of D3DMetal.

### 5.1 Why DXMT Wins for Endfield

| Factor | DXMT | D3DMetal |
|--------|------|----------|
| Translation layer | Thin, near 1:1 D3D11→Metal | Thicker shim into `D3DMetal.framework` |
| Implementation size | ~4.7 MB full native PE | ~114 KB forwarder |
| Max Settings FPS (M4 Pro) | ~120 FPS | Playable but lower |
| Unified memory | ~8–12 GB | ~16 GB |
| Shader stutter | Occasional, diminishes as cache warms | Occasional |
| EFMI mod compatibility | ✅ Clean proxy→real handoff | ✅ Working |

### 5.2 Upscaling Options on DXMT

| Upscaler | Stock DXMT 0.80 (CX 26.3) | DXMT with NGX fix (3Shain/dxmt#235) |
|----------|---------------------------|--------------------------------------|
| **TAAU** | ✅ Recommended default | ✅ Works |
| **AMD FSR3** | ✅ Works | ✅ Works |
| **DLSS (MetalFX)** | ❌ Black screen (`NGX: missing evaluation parameter Color`) | ✅ Works |

### 5.3 DLSS Under DXMT: Stock vs. Patched Builds

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield stores input textures through `SetVoidPointer`, while `NV

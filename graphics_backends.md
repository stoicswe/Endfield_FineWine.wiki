# Graphics Backends — Endfield_FineWine Engineering Reference

> **Page:** `graphics_backends` — Engineering Reference section
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon
> **Last Updated:** October 2026
> **Related:** [installation.md](installation.md), [graphics-performance.md](graphics-performance.md), [troubleshooting.md](troubleshooting.md), [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

## 1. Overview

This document provides a comprehensive reference for the graphics backends available when running **Arknights: Endfield** through the patched CrossOver Wine build. The choice of backend significantly impacts performance, compatibility, and feature support (especially DLSS/upscaling).

> **Key principle:** Endfield defaults to **Vulkan**, but Vulkan on macOS runs through **MoltenVK** (Vulkan → Metal), which has known swapchain recreation bugs. The most-tested and recommended path is **DirectX 11** with either the **DXMT** or **D3DMetal** backend.

> **Two independent dials:** The game's renderer (DX11 vs DX12/Vulkan) and the bottle's graphics backend (`CX_GRAPHICS_BACKEND`) are separate settings. `-force-d3d11` (or the launcher's "Launch with DirectX 11") is required regardless of backend choice.

---

## 2. Backend Options

CrossOver 26.x exposes four per-bottle graphics backends, selectable in the bottle's **Advanced Settings → Graphics** or via the `CX_GRAPHICS_BACKEND` environment variable in `cxbottle.conf`.

| Backend | Abbreviation | Description | Default Key |
|---|---|---|---|
| **D3DMetal** | `d3dmetal` | Apple's Game Porting Toolkit D3D11/D3D12 → Metal translation (GPTK 3.0 bundled with CrossOver 26) | `CX_GRAPHICS_BACKEND=d3dmetal` |
| **DXMT** | `dxmt` | CrossOver's own D3D11 → Metal translation layer (3Shain/dxmt) | `CX_GRAPHICS_BACKEND=dxmt` |
| **DXVK** | `dxvk` | DirectX 9/10/11 → Vulkan → MoltenVK → Metal (two-hop path) | `CX_GRAPHICS_BACKEND=dxvk` |
| **wined3d (Auto)** | `wined3d` | Stock Wine D3D11 implementation; falls back to Vulkan renderer if D3DMetal/DXMT not available | absent / `Auto` |

> **Note:** The GUI labels these as `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`. The `Auto` setting lets CrossOver's `cxcompatdb.so` choose based on bottle configuration; explicitly setting a backend overrides this.

### 2.1 D3DMetal (GPTK 3.0)

- **Included:** Bundled with CrossOver 26.2+/27.0 as `D3DMetal.framework` (v3.0).
- **How it works:** Translates Direct3D 11/12 API calls directly to Apple Metal, skipping the Vulkan layer.
- **Performance:** Moderate FPS; higher CPU sync overhead than DXMT. On the reference M4 Pro: ~60 FPS on Max settings.
- **DLSS:** DLSS upscaling works through **MetalFX** when GPTK4 is installed (see §5). Stock GPTK 3.0 supports TAAU/FSR3 only.
- **GPTK4 upgrade:** Upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame-generation, HDR). See §4.
- **Best for:** Users who want the simplest setup (no extra DLLs), who have 16+ GB RAM, and who can use TAAU/FSR3 for upscaling.

### 2.2 DXMT (D3D11 → Metal)

- **Included:** Patched Wine modules + `lib/dxmt/` directory in the CrossOver app bundle.
- **How it works:** A dedicated D3D11 → Metal translation layer (3Shain/dxmt). Maps D3D11 API calls almost 1:1 to Metal.
- **Performance:** **Best FPS** on Apple Silicon. Reference M4 Pro: **120 FPS on Max settings** with `-force-d3d11`.
- **RAM usage:** ~8–12 GB vs D3DMetal's ~16 GB — up to **50% reduction**, making it viable on 16 GB Macs.
- **DLSS:** Broken on CrossOver 26.3's bundled DXMT 0.80 due to an NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** with that build. DLSS works with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).
- **Mod support:** EFMI/3DMigoto mods work via the proxy → real-d3d11 handoff (see [07-load-ordering-and-chaining.md](07-load-ordering-and-chaining.md)).
- **Best for:** Maximum FPS, memory-constrained Macs, and mod users. Requires `-force-d3d11` launch flag.

### 2.3 DXVK (D3D11 → Vulkan → MoltenVK → Metal)

- **Included:** Patched MoltenVK (1.4.2+ by default) + `lib/dxvk/` in the CrossOver app.
- **How it works:** D3D11 → Vulkan (DXVK) → Metal (MoltenVK). Two-hop translation.
- **Performance:** Good FPS but lower than DXMT. Shader compilation stutter on first encounter of new effects. Frame pacing felt smoother than DX11 on some chips (per [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).
- **DLSS:** **No DLSS** under Vulkan. Game offers TAAU and AMD FSR3 only.
- **Vulkan swapchain bug:** CrossOver 26.2's bundled MoltenVK 1.2.10 has a swapchain recreation bug causing a black window after FPS changes. `swap-into-crossover.sh` downloads **1.4.2** by default (fixes this).
- **Best for:** Users who prefer Vulkan pipeline, who want FSR3/TAAU upscaling without DLSS dependency, or as a fallback when DXMT/D3DMetal misbehave.

### 2.4 wined3d (Auto / Default)

- **Included:** Stock Wine D3D11 implementation.
- **How it used:** Selected automatically by `cxcompatdb.so` when no explicit backend is set, or when the bottle's `CX_GRAPHICS_BACKEND` key is absent.
- **Performance:** Worst of the four. Falls back to Vulkan renderer (MoltenVK) for D3D11 apps, which may produce a black screen after swapchain recreation (stock 1.2.10) or work with 1.4.2.
- **When to use:** Only as a last resort or for debugging. Not recommended for regular gameplay.

---

## 3. Backend Selection

### 3.1 Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended for max FPS and RAM efficiency |
| **Launch Flag** | `-force-d3d11` | Required; selects DirectX 11 renderer |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **optional** | Upgrades D3DMetal only; does not affect DXMT |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT 0.80; **DLSS via MetalFX** with NGX fix | See §6 |
| **MSync** | `1` (enabled by `create-bottle.sh`) | Mach semaphore sync; keep on unless experiencing crashes |

> **> [!IMPORTANT]**
> GPTK4 is **not** a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### 3.2 Backend Comparison Table

| Backend | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | N/A | Black/grey screen — no 3D rendering without `-force-d3d11` |
| **DXVK** | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### 3.3 How to Set the Backend

**Via GUI (CrossOver app):**
1. Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`).
2. Select the **Arknights Endfield** bottle.
3. Click **Advanced Settings** → **Graphics**.
4. Choose the desired backend from the dropdown.
5. Toggle **DLSS (MetalFX)** on/off (affects only D3DMetal + GPTK4).
6. Ensure **MSync** is on (default).

**Via `cxbottle.conf` (manual):**
```ini

# Edit the bottle's cxbottle.conf

CX_GRAPHICS_BACKEND = dxmt
```bash
The file lives at:
```bash
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```bash

**Via command line (scripts):**
```bash

# create-bottle.sh accepts --backend flag

UPDATE=1 ./scripts/create-bottle.sh --backend dxmt

# Or set the env var and re-apply

UPDATE=1 CX_GRAPHICS_BACKEND=dxmt ./scripts/create-bottle.sh
```html

---

## 4. GPTK4 Integration (Optional Upgrade)

> **⚠️ GPTK4 is evaluation-only software — download it yourself; you may not redistribute it.** This repo cannot bundle it.

### 4.1 Why Upgrade to GPTK4?

- **Performance gains:** 120 FPS, ~50% less RAM were achieved on M4 Pro with GPTK4 + D3DMetal 4.0b2.
- **Metal 4 support:** Enables frame-generation and HDR.
- **DX12 → Metal 4:** GPTK4's D3DMetal 4 translates DirectX 12 → Metal 4, whereas CrossOver 26 bundles D3DMetal 3.0 (Metal 3).

### 4.2 How to Install GPTK4

**Prerequisite:** Apple ID (free Developer account historically sufficient). Download **"Evaluation environment for Windows games 4.x"** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).

**Scripted (recommended) — via `swap-into-crossover.sh`:**
```bash

# Point the script at the mounted GPTK DMG's redist/lib/external

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
This rebuilds the patched app with D3DMetal 4.0b2+ and the DLLs from the DMG (`redist/lib/wine/x86_64-windows/`). The DMG is never bundled or redistributed.

**Manual steps:**
```bash

# 1. Mount the GPTK DMG, e.g. /Volumes/GPTK_4

GPTK_VOL="/Volumes/GPTK_4"

# 2. Replace D3DMetal.framework and libd3dshared.dylib in the patched app

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 3. Replace wine directories (keep -old backups)

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x

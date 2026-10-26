# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference  
> **Project:** Endfield_FineWine  
> **Last Updated:** 2026-10-15  
> **Applies To:** CrossOver 26.3+, macOS 15+ (Sequoia), Apple Silicon (M-series)

---

## Overview

This document provides a comprehensive technical reference for the graphics translation backends available in CrossOver Wine on Apple Silicon, specifically as they apply to **Arknights: Endfield**. The choice of backend fundamentally determines how DirectX/Vulkan commands are translated to Apple's Metal API, affecting performance, compatibility, anti-cheat interaction, and mod support.

> **Key Principle:** The graphics backend is selected **per-process** by CrossOver's `cxcompatdb.so` at runtime, not by overwriting DLLs in the bottle. The bottle's `system32/d3d11.dll` remains the stock WineD3D implementation regardless of backend setting.

---

## Backend Architecture

```sql
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ENDFIELD.EXE (Unity IL2CPP)                          │
│                         DirectX 11 / Vulkan / DX12                          │
└─────────────────────────────────┬───────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CROSSOVER BACKEND SELECTION (cxcompatdb.so)              │
│         Reads: CX_GRAPHICS_BACKEND, CX_ACTIVE_GRAPHICS_BACKEND              │
└─────────────────────────────────┬───────────────────────────────────────────┘
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
┌───────────────┐         ┌───────────────┐         ┌───────────────┐
│   D3DMetal    │         │     DXMT      │         │     DXVK      │
│  (GPTK/D3DMetal)        │  (3Shain/dxmt)│         │  (DXVK+MoltenVK)│
│  DX11/12→Metal          │  DX11→Metal   │         │  DX11→Vulkan→Metal│
└───────┬───────┘         └───────┬───────┘         └───────┬───────┘
        │                         │                         │
        ▼                         ▼                         ▼
┌───────────────┐         ┌───────────────┐         ┌───────────────┐
│ D3DMetal.fwk  │         │  Metal API    │         │  MoltenVK     │
│ (Apple, closed)           │  (direct)     │         │  (Vulkan→Metal)│
└───────────────┘         └───────────────┘         └───────────────┘
```json

---

## Backend Comparison Matrix

| Feature | **D3DMetal** | **DXMT** | **DXVK** | **WineD3D** |
|---------|--------------|----------|----------|-------------|
| **Translation** | DX11/12 → Metal (direct) | DX11 → Metal (direct) | DX11 → Vulkan → Metal | DX11 → Vulkan (software) |
| **DX12 Support** | ✅ Native (via D3DMetal 4) | ❌ No | ❌ No (uses vkd3d) | ❌ No |
| **DX11 Support** | ✅ Full | ✅ Full (best) | ✅ Full | ✅ Full |
| **Vulkan Support** | ❌ No | ❌ No | ✅ Native | ❌ No |
| **DLSS/MetalFX** | ✅ D3DMetal 3.0+ | ✅ With NGX fix | ❌ No | ❌ No |
| **FSR3/TAAU** | ✅ | ✅ | ✅ | ✅ |
| **Mod Support (EFMI)** | ⚠️ Shim only | ✅ Full impl | ✅ Full impl | ✅ Full impl |
| **Shader Compile Stutter** | Moderate | Low | High (first run) | High |
| **RAM Usage (Endfield)** | ~16 GB | ~8–12 GB | ~8–10 GB | ~16+ GB |
| **Max FPS (M4 Pro)** | ~60 FPS | **~120 FPS** | ~45–60 FPS | ~30 FPS |
| **GPTK4 Required** | For DX12/Metal 4 | No (independent) | No | No |
| **CrossOver Version** | 26.0+ (3.0 bundled) | 26.0+ (0.72 bundled) | 26.0+ | All |

---

## Detailed Backend Specifications

### 1. D3DMetal (Apple Game Porting Toolkit)

**Path:** `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` (114 KB shim)  
**Framework:** `D3DMetal.framework` (~134 MB)  
**Backend Key:** `d3dmetal`

#### Characteristics

- **DirectX 11 & 12 → Metal** translation (bypasses Vulkan entirely)
- **Closed source** — Apple's Game Porting Toolkit (GPTK)
- **Shim architecture** — the `d3d11.dll` is a thin forwarder to `D3DMetal.framework`
- **GPU sync model** adds CPU overhead, especially for modern D3D12 pipelines
- **DLSS via MetalFX** supported on D3DMetal 3.0+ (CrossOver 26 bundles 3.0)

#### GPTK Versions

| GPTK Version | D3DMetal Version | Metal Version | CrossOver Bundled | Notes |
|--------------|------------------|---------------|-------------------|-------|
| GPTK 3.0 | 3.0 | Metal 3 | ✅ CrossOver 26.3 | Stable, DX11/12→Metal 3 |
| GPTK 4.0 | 4.0 | Metal 4 | ❌ Manual install | DX12→Metal 4, MetalFX frame-gen, HDR |

#### Installation (GPTK4)

```bash

# Mount Apple's "Evaluation environment for Windows games 4.x" DMG

# Then apply to patched CrossOver copy:

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh
```yaml
> **Critical:** GPTK4 requires **macOS 27 (beta)**. On macOS 26, stay on bundled D3DMetal 3.0.

#### Configuration (`cxbottle.conf`)

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"
"D3DM_ENABLE_METALFX" = "1"          # DLSS via MetalFX
"WINEMSYNC" = "1"                     # MSync (recommended)
```text

#### Known Issues

- **White screen on DX12** — Endfield's DX12 shaders fail to compile (`Cannot load DXIL conversion library`)
- **High Resolution Mode** causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))
- **Mod chaining** — the shim forwards to framework; hook behavior unmeasured

---

### 2. DXMT (DirectX 11 to Metal Translation)

**Path:** `lib/dxmt/x86_64-windows/d3d11.dll` (4.7 MB full implementation)  
**Source:** [3Shain/dxmt](https://github.com/3Shain/dxmt) (CodeWeavers-funded, open source)  
**Backend Key:** `dxmt`

#### Characteristics

- **DirectX 11.1 feature level** → Metal (direct, thin mapping)
- **Shader converter:** `airconv` (DXBC → LLVM IR / Apple AIR)
- **No D3D12 support** (experimental `d3d12` directory exists but not shipped)
- **DLSS via MetalFX** implemented in `nvngx.dll` — **requires NGX resource-parameter fix**
- **Best mod compatibility** — full native D3D11 implementation matches Linux/Proton DXVK shape

#### Version History

| Version | Date | CrossOver | Notes |
|---------|------|-----------|-------|
| 0.50 | 2025-04-26 | — | First release |
| 0.72 | 2025-12 | 26.0 | Bundled in CrossOver 26 |
| 0.80 | 2026-04-23 | 26.3 | Current bundled; has NGX bug |

#### Critical: DLSS on Stock DXMT 0.80

CrossOver 26.3's bundled DXMT 0.80 has a **parameter-conversion bug** in `nvngx.dll`:
- Game stores input textures via `SetVoidPointer`
- `NVSDK_NGX_D3D11_EvaluateFeature` retrieves as `ID3D11Resource*`
- Missing conversion in `castable()` → `NGX: missing evaluation parameter Color` → **black screen**

**Workaround:** Use **TAAU** or **AMD FSR3** on stock DXMT 0.80.  
**Fix:** [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) adds resource-pointer conversions. Not included in FineWine 1.2.3.

#### Configuration (`cxbottle.conf`)

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"CX_ACTIVE_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"             # Enable DLSS/MetalFX (needs fixed DXMT)
"WINEMSYNC" = "1"
```bash

#### Launch Flag Required

```bash

# Game MUST be forced to DirectX 11

-force-d3d11
```python
> Without `-force-d3d11`, Endfield defaults to Vulkan/DX12 and DXMT is not used.

#### Why DXMT + `-force-d3d11` Wins for Endfield

1. **Thinner translation** — near 1:1 D3D11→Metal API mapping
2. **GPTK4 synergy** — Metal shader compilation improvements benefit DXMT's direct pipeline
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` chains correctly through DXMT
4. **Stable frame pacing** — no shader compilation stutter (unlike DXVK)
5. **50% RAM reduction** — ~8–12 GB vs D3DMetal's ~16 GB

---

### 3. DXVK (DirectX → Vulkan → MoltenVK)

**Path:** `lib/dxvk/x86_64-windows/d3d11.dll` (3.1 MB)  
**Components:** DXVK (DX11→Vulkan) + MoltenVK (Vulkan→Metal)  
**Backend Key:** `dxvk`

#### Characteristics

- **Two-hop translation** — adds latency and shader compilation overhead
- **No DLSS** — MetalFX not accessible through Vulkan path
- **MoltenVK version critical** — CrossOver 26.2 bundles 1.2.10 (swapchain bug); 1.4.2+ required
- **EFMI injection fails** — mod loader cannot hook through this path reliably

#### MoltenVK Requirements

| MoltenVK Version | Status | Notes |
|------------------|--------|-------|
| 1.2.10 (bundled) | ❌ Broken | Black screen after swapchain recreation ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)) |
| 1.4.2+ | ✅ Working | Fixes swapchain bug; `swap-into-crossover.sh` downloads by default |
| Patched (this repo) | ✅ Best | Fixes GPU hang (Snowy Forest), TAAU artifacts, pipeline cache stutter |

#### Configuration (`cxbottle.conf`)

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxvk"
"CX_ACTIVE_GRAPHICS_BACKEND" = "dxvk"
"WINEMSYNC" = "1"
```python

#### Launch

```bash
-force-d3d11  # or -force-vulkan for native Vulkan path
```python

#### Pipeline Cache Management

After MoltenVK updates, **delete the Vulkan pipeline cache**:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
Stale cache causes stretched/blocky geometry (bushes, grass).

---

### 4. WineD3D (Software Fallback)

**Path:** `lib/wine/x86_64-windows/d3d11.dll` (425 KB)  
**Backend Key:** `wined3d` (or unset = Auto)

#### Characteristics

- **Pure software/CPU rendering** via Wine's built-in D3D11 implementation
- **No GPU acceleration** — unusable for gaming
- **Fallback** when backend selection fails (e.g., missing `cxcompatdb.so` rpath)
- **Reference implementation** for debugging

---

## Backend Selection Mechanics

### How CrossOver Chooses the Backend

1. **Per-process** via `cxcompatdb.so` (loaded by `ntdll.so` at process start)
2. **Reads bottle configuration** from `cxbottle.conf`:
  - `CX_GRAPHICS_BACKEND` — user setting
  - `CX_ACTIVE_GRAPHICS_BACKEND` — resolved/active backend
3. **Applies DLL load redirects** — intercepts `LoadLibrary("d3d11.dll")` and returns backend's implementation
4. **Logs:** `set_graphics_backend using <backend> as the graphics backend` (visible with `--debugmsg +process`)

### Critical: `ntdll.so` rpath Requirement

The patched `ntdll.so` **must** have `@loader_path/../../../lib64` in its `LC_RPATH` for `cxcompatdb.so` to load:

```bash

# Verified in swap-into-crossover.sh

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

Without this, `cxcompatdb.so` fails to load (`Library not loaded: @rpath/libgnutls.30.dylib`), backend falls back to WineD3D, and DX11 device creation fails with `80004005`.

---

## Configuration Reference

### `cxbottle.conf` Keys (Verified CrossOver 26.3)

| GUI Setting | Config Key | Values | Backend |
|-------------|------------|--------|---------|
|
